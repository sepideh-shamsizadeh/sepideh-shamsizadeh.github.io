---
layout: technical-article
title: "Teaching my robot to see: from camera geometry to infrared interference"
date: 2026-12-08
permalink: /blog/tishtar-calibration-journal/
excerpt: "My TISHTAR calibration diary: why a homography has eight degrees of freedom, how SVD helps recover camera geometry, and what 900 real camera frames taught me about LiDAR interference and timing."
topic: "robotics · engineering journal"
image: /images/blog/tishtar-calibration-cover.svg
image_alt: "Checkerboard and schematic sensor acquisition timing"
cover: /images/blog/tishtar-calibration-cover.svg
cover_alt: "Checkerboard and schematic sensor acquisition timing"
cover_caption: "An illustration of the two parts of this experiment: geometry and acquisition timing."
categories: [Robotics]
tags: [TISHTAR, Calibration, Computer Vision, LiDAR]
toc: true
---

*Workbench journal · 3–8 December 2026 · Part 1 of the calibration journey*

I started with a fairly simple plan: calibrate the camera on TISHTAR, my four-wheeled mobile robot, then calibrate its TFmini range sensor and eventually bring the IMU into the same sensing system. I expected to spend most of my time on geometry. Instead, I also ended up investigating how the sensors affect each other before an image even reaches a calibration algorithm.

This is a record of what I learned, including the questions that interrupted my reading, the experiment I actually ran, and the things I still cannot claim to have solved.

{% include article/figure.html src="/images/projects/tishtar.webp" alt="TISHTAR mobile robot project illustration" caption="TISHTAR project image from my existing website; not a photograph of the calibration bench or evidence of this experiment." %}

## December 3 — Before calling OpenCV

I could have started with OpenCV's camera calibration function. But I wanted to understand what the function estimates and why the mathematics works. I went back to Zhengyou Zhang's 2000 paper, [A Flexible New Technique for Camera Calibration](https://www.microsoft.com/en-us/research/publication/a-flexible-new-technique-for-camera-calibration/).

The camera intrinsic matrix describes the internal projection geometry:

$$
A=\begin{bmatrix} f_x&\gamma&c_x\\0&f_y&c_y\\0&0&1\end{bmatrix}.
$$

The rotation and translation describe the pose of the calibration plane relative to the camera. Moving TISHTAR's pan-tilt changes that pose, not necessarily its intrinsics, provided the imaging configuration remains fixed.

### Why eight degrees of freedom?

The first thing that confused me was a sentence in section 2.3: a homography has eight degrees of freedom. But it is a three-by-three matrix!

The missing detail was homogeneous coordinates. The vectors (2, 3, 1), (4, 6, 2) and (6, 9, 3) all represent the Cartesian point (2, 3). The common nonzero scale disappears when I divide by the last coordinate.

The same applies to a homography: $H$ and $sH$ describe the same projective mapping for any nonzero $s$. I can fix one nonzero element to remove that ambiguity. Nine entries minus one arbitrary scale gives eight independent parameters.

### How can I know H before knowing the camera?

This was my next question. The answer is that I do not need the camera parameters to estimate the planar mapping. I know the physical coordinates of the checkerboard corners and can detect their image coordinates.

For a planar target with $Z=0$,

$$
s\begin{bmatrix}u\\v\\1\end{bmatrix}=
H\begin{bmatrix}X\\Y\\1\end{bmatrix}.
$$

Eliminating the homogeneous scale gives two equations per correspondence:

$$
\begin{aligned}
Xh_{11}+Yh_{12}+h_{13}-uXh_{31}-uYh_{32}-uh_{33}&=0,\\
Xh_{21}+Yh_{22}+h_{23}-vXh_{31}-vYh_{32}-vh_{33}&=0.
\end{aligned}
$$

I stack the equations into $Lh=0$. My designed calibration target has 10 × 7 squares, 9 × 6 inner corners and nominal 25 mm squares. That means up to 54 correspondences and 108 equations per image. The printed dimensions and flatness must still be checked.

Four points in general position suffice in the ideal case; the extra observations help estimate the mapping in the presence of noise. Lens distortion also makes the initial homography approximate.

### The two equations that made me stop reading

Zhang writes $H=sA[r_1\ r_2\ t]$. I can rearrange the first two columns as $r_i=A^{-1}h_i/s$. Since the columns of a rotation matrix are orthonormal, $r_1^Tr_2=0$ and $r_1^Tr_1=r_2^Tr_2$.

Substituting and cancelling the common scale gives

$$
h_1^TA^{-T}A^{-1}h_2=0
$$

and

$$
h_1^TA^{-T}A^{-1}h_1=h_2^TA^{-T}A^{-1}h_2.
$$

This is the elegant part: the unknown rotation and scale disappear from the constraints. Each general planar view supplies two constraints on the five intrinsic parameters. At least three sufficiently diverse views are needed for the unconstrained five-parameter case; practical calibration needs more.

Introducing $B=A^{-T}A^{-1}$ makes these equations linear in the six distinct entries of a symmetric matrix. Since its estimated scale is arbitrary, there are five independent degrees of freedom. Stacking the constraints yields another homogeneous system, $Vb=0$.

### Revisiting SVD

Singular value decomposition separates a matrix into orthogonal transformations and scaling:

$$
L=U\Sigma V^T.
$$

For a right singular vector $v_i$, $Lv_i=\sigma_i u_i$. If the singular value is zero, that direction lies in the null space. With noisy data, I instead want the unit vector with the smallest residual:

$$
\min_{\|h\|_2=1}\|Lh\|_2^2.
$$

The smallest right singular direction solves this problem. It appears twice in Zhang's initialization: once for the homography and once for the intrinsic constraints. For the tall 108-by-9 homography system, the relevant NumPy operation is:

~~~python
_, singular_values, vt = np.linalg.svd(L, full_matrices=False)
H = vt[-1].reshape(3, 3)
~~~

This is an illustrative implementation fragment, not a benchmark of a finished calibration implementation. Normalized point coordinates improve numerical conditioning.

After recovering $A$ from $B$, I can recover each pose. With a scale $k$ chosen so that the target lies in front of the camera:

$$
r_1=kA^{-1}h_1,\quad r_2=kA^{-1}h_2,\quad
r_3=r_1\times r_2,\quad t=kA^{-1}h_3.
$$

The magnitude of $k$ is $1/\|A^{-1}h_1\|$ in the ideal case. Noise requires projecting the estimated rotation onto a valid rotation matrix. Finally, nonlinear refinement estimates distortion and minimizes image reprojection residuals.

That was the mathematical picture I wanted before moving on to physical measurements.

## December 8 — The camera and LiDAR are not independent

My camera and single-beam TFmini share a pan-tilt mechanism. Before trying to estimate their relative geometry, I wanted to know whether the active infrared sensor could disturb the camera images.

The setup uses a Raspberry Pi 4, an IMX219 camera with NoIR tuning, TFmini firmware 2.4.3, Ubuntu 24.04.3, and a custom libcamera 0.5.2 stack. For this experiment the base and pan-tilt remained stationary.

### Seeing the interference

The bright white-purple pattern is not just an abstract concern. In my camera frames, it is visible on the wall near the ceiling light and on the keyboard. A separate view of the wall shows no visible pattern. These are illustrative observations from the workbench, not a registered before-and-after pair; the framing differs and the individual acquisition metadata was not supplied with these three images.

{% include article/figure.html src="/images/blog/calibration/wall-ir.webp" alt="Camera view of a wall with a cluster of bright white-purple dots above a ceiling lamp" caption="Camera observation: a visible infrared-pattern artifact on the wall." %}

{% include article/figure.html src="/images/blog/calibration/keyboard-ir.webp" alt="Camera view of a keyboard with a bright purple-white spot on the keys" caption="Camera observation: a concentrated bright artifact on the keyboard." %}

{% include article/figure.html src="/images/blog/calibration/wall-no-visible-ir.webp" alt="Camera view of the wall and ceiling lamp without a visible dot pattern" caption="Separate wall view without a visible pattern. The camera frames are resized and compressed for display; quantitative analysis uses the saved raw dataset." %}

### Which solutions could work?

I considered an optical barrier to reduce direct coupling between the sensors, and a GPIO-controlled load switch to control TFmini power. These are design alternatives, not verified modifications; a barrier alone cannot prevent reflected infrared light from entering the camera, and power cycling would introduce startup and timing constraints.

{% include article/figure.html src="/images/blog/calibration/mounting-barrier.svg" alt="IMX219 and TFmini on a shared pan-tilt platform with a proposed optical barrier" caption="Concept sketch: an optical barrier between the two sensors." %}

{% include article/figure.html src="/images/blog/calibration/power-switch.svg" alt="Raspberry Pi GPIO controlling a load switch for the TFmini 5 V supply, with UART communication" caption="Concept sketch: switched sensor power, not the implemented bench solution." %}

Instead, I chose to investigate UART-controlled single measurements, so the camera and range acquisition could be sequenced without power cycling.

The first challenge was changing the range sensor from continuous streaming to a controlled, single-trigger mode. I kept the experimental interface separate from the existing ROS 2 range publisher and used a single UART owner.

{% include article/figure.html src="/images/blog/calibration/diagnostic-flow.svg" alt="Flow from continuous operation to zero-hertz mode and single-trigger measurements with image checks" caption="The diagnostic sequence: compare continuous, idle and triggered operation." %}

### Phase 2 — Is triggered acquisition reliable?

Before involving the camera, I benchmarked the triggered UART interface on the Pi at 115200 baud.

| Trials | Successful | Mean (ms) | p95 (ms) | p99 (ms) | Maximum (ms) |
|---:|---:|---:|---:|---:|---:|
| 100 | 100 | 11.877 | 12.346 | 12.469 | 12.731 |
| 1,000 | 1,000 | 11.884 | 12.332 | 12.444 | 18.737 |

The latency is measured from the host UART write start to receipt of a checksum-valid frame. It excludes the quiet interval before triggering and does not identify the physical instant of measurement or the end of optical emission. No failures were observed in these trials; that is not a guarantee of future reliability.

[Phase 2 benchmark and reproduction commands](https://github.com/sepideh-shamsizadeh/tishtar-robot/blob/feature/triggered-tfmini-calibration/docs/validation/calibration-phase-2.md).

### Phase 3 — Compare the camera images

I ran two stationary experiments, one underexposed and one with normal illumination. Each contained nine groups of 50 images: three 0 Hz control blocks, a continuous 100 Hz block, and five triggered blocks with requested guards of 0, 5, 10, 20 and 30 ms. The trigger guards were randomized.

I used a persistent headless Picamera2 stream, manual exposure and white balance, and compared each image against the median of the initial reference frames. The diagnostic counts pixels whose RGB values brighten or shift in colour by at least 24 digital numbers (DN). These counts are a diagnostic, not a direct measure of optical power or calibration error.

| Camera setting | Experiment A | Experiment B |
|---|---:|---:|
| Resolution | 640 × 480 | 640 × 480 |
| Requested exposure | 8,000 µs | 12,000 µs |
| Reported exposure | 7,996 µs | 11,984 µs |
| Analogue gain | 1.0 | 2.0 |

Experiment B used colour gains of (1.5, 1.5) and a reported frame duration of 33,326 µs, approximately 30 FPS. A separate exposure check reported mean intensity 92.12, p95 intensity 170 and zero saturated channels.

| Result | A: underexposed | B: normal light |
|---|---:|---:|
| Images acquired | 450/450 | 450/450 |
| Continuous median brightened pixels | 1,930 | 4,676 |
| Continuous median colour-shifted pixels | 1,940 | 4,498.5 |
| Triggered frames with detected artifacts | 0/250 | 0/250 |
| 0 Hz frames with detected artifacts | 0/150 | 0/150 |

{% include article/figure.html src="/images/blog/tishtar-ir-results.svg" alt="Measured continuous-mode brightening and colour-shift counts in both experiments; zero triggered frames with detected artifacts" caption="Chart drawn from the recorded Phase 3 results. The two experiments contain 900 images in total." %}

The continuous mode produced a detectable image change, while neither triggered run contained a frame classified as affected by the diagnostic. I also reviewed Experiment B visually.

This is encouraging, but it is not proof that triggered operation removes all possible interference. The threshold can miss weak features, and motion, reflectance, exposure, ambient flicker and the camera ISP may affect the metric. The original dataset PNGs remain on the Pi; the three workbench images above are display copies of supplied camera observations, and the quantitative charts visualize the recorded measurements.

### A delay in code is not a delay in the physical world

{% include article/figure.html src="/images/blog/calibration/trigger-timing.svg" alt="Conceptual timing diagram showing TFmini trigger events and separate camera exposures" caption="Intended sequential acquisition, shown schematically rather than as a measured electrical trace." %}

{% include article/figure.html src="/images/blog/calibration/frame-timing.svg" alt="Camera frame windows and TFmini acquisition events on a millisecond timeline" caption="Illustrative frame cadence and range events; actual timing must be checked using recorded metadata." %}

The next surprise was timing. I requested a guard after a valid UART response and accepted a camera frame only if its estimated first-row exposure started after that cutoff. Queued requests were rejected; queue reuse was disabled.

| Requested guard (ms) | A observed gap (ms) | B observed gap (ms) |
|---:|---:|---:|
| 0 | 12.975–21.439 | 2.327–33.083 |
| 5 | 9.574–21.546 | 5.218–38.215 |
| 10 | 13.736–41.967 | 10.004–43.298 |
| 20 | 20.072–53.073 | 36.392–48.006 |
| 30 | 42.403–59.923 | 31.271–62.117 |

{% include article/figure.html src="/images/blog/tishtar-timing.svg" alt="Measured minimum and maximum response-to-exposure intervals for five guards in both illumination experiments" caption="The requested delay and observed exposure gap are different quantities. The observed intervals overlap because of camera frame cadence and request timing." %}

On this camera stack, the first-row exposure start is estimated from the host frame timestamp minus exposure time. The IMX219 has a rolling shutter, so later rows expose at later times. I cannot infer the end of infrared emission from the UART response alone.

A 5 ms guard with the first-row exposure check is therefore a **provisional engineering choice**, not a proven minimum or optimal delay. It yielded no detected artifacts in 50 shots in each experiment, but a faster measured gap, a moving robot, or different lighting may change the result. Direct optical timing measurements would require independent instrumentation such as a photodiode.

[Phase 3 methodology, timing model, raw-data organization and reproduction commands](https://github.com/sepideh-shamsizadeh/tishtar-robot/blob/feature/triggered-tfmini-calibration/docs/validation/calibration-phase-3.md).

## The calibration tool I want to build next

The longer-term architecture separates a Mac calibration client from a persistent Raspberry Pi hardware server. The Pi owns the camera, servo and UART interfaces and schedules acquisition; the Mac provides the graphical interface, checkerboard detection, dataset handling and evaluation. This is the proposed architecture, not a claim that the full client-server system is already implemented.

{% include article/figure.html src="/images/blog/calibration/client-server.svg" alt="Proposed Mac calibration client connected to a Raspberry Pi acquisition scheduler controlling camera, pan-tilt and TFmini" caption="Planned calibration tool architecture." %}

## Where I stopped — and why

The main lesson from this session is that trustworthy perception begins before optimization. Valid UART frames do not establish range accuracy. Clean-looking images do not establish camera intrinsics. And sequential acquisition is not simultaneous hardware synchronization.

I have a working triggered acquisition and interference diagnostic under stationary bench conditions. I have not yet established intrinsic calibration accuracy, the TFmini range bias, the camera–LiDAR transform, or a calibrated IMU. Those are the next experiments.

I will use the geometry I studied on December 3 to estimate the camera parameters, validate them on separate observations, and then study range calibration, servo geometry and the relative sensor pose. I want to understand how those pieces affect visual odometry and mapping, rather than merely producing a configuration file.

For now, I am happy to have a more controlled way to collect measurements.

## Follow the experiment

- [TISHTAR project](/tishtar/)
- [Source code and validation notes](https://github.com/sepideh-shamsizadeh/tishtar-robot/tree/feature/triggered-tfmini-calibration)
- [Triggered-driver checkpoint](https://github.com/sepideh-shamsizadeh/tishtar-robot/commit/569b15d)
- [Infrared-diagnostic checkpoint](https://github.com/sepideh-shamsizadeh/tishtar-robot/commit/96c963d)
- [Calibration milestone](https://github.com/sepideh-shamsizadeh/tishtar-robot/issues/44)
- [Zhang's original paper](https://www.microsoft.com/en-us/research/publication/a-flexible-new-technique-for-camera-calibration/)
- [OpenCV camera calibration documentation](https://docs.opencv.org/4.x/dc/dbb/tutorial_py_calibration.html)

*To be continued — the final Medium article will come after the geometric calibration and evaluation are complete.*
