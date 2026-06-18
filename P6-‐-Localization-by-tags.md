# AprilTag-Based Robot Localization System

This project implements a mobile robot localization system that combines vision-based pose estimation using AprilTags with odometric dead reckoning when visual information is unavailable. The system operates in real time and continuously estimates the robot's pose in a known global reference frame.

---

## 1. Visual Pose Estimation Using AprilTags

### 1.1 AprilTag Detection

AprilTags are detected in grayscale images using the `pyapriltags` library. When multiple tags are present in the image, the system selects the closest one by computing the area of the polygon formed by its detected corners in the image plane. The tag with the largest area is assumed to be the closest to the camera and therefore the most reliable for pose estimation.

---
### 1.2 Perspective-n-Point (PnP) Problem

After selecting the closest tag, the Perspective-n-Point (PnP) problem is solved to estimate the relative pose between the camera and the detected tag.

- **2D image points** correspond to the detected pixel coordinates of the tag corners.
- **3D object points** are defined in the tag coordinate frame, assuming a planar square marker with known size.

The OpenCV function `cv2.solvePnP` is used with the `SOLVEPNP_IPPE_SQUARE` flag, which is well-suited for planar square markers. This function returns:
- A rotation vector (`rvec`)
- A translation vector (`tvec`)

The rotation vector is converted into a rotation matrix using the Rodrigues transformation.

---

### 1.3 Camera–Tag Transformation

From the PnP output, a homogeneous transformation matrix $T_{\mathrm{camera\_tag}}$ is constructed, representing the pose of the tag with respect to the camera. To obtain the camera pose in the tag reference frame, this matrix is inverted:

$$
T_{\mathrm{tag\_camera}} = T_{\mathrm{camera\_tag}}^{-1}
$$



This transformation provides the relative position and orientation of the camera with respect to the detected tag.

---

## 2. Transformation from Tag Frame to World Frame

### 2.1 Known Tag Poses

The global poses of all AprilTags are stored in a YAML configuration file. Each tag pose is defined by a position $(x_w, y_w, z_w)$ and a yaw angle representing its orientation in the world frame.

Using this information, a homogeneous transformation matrix $T_{\mathrm{world\_tag}}$ is constructed using standard planar rotation:

$$
R(\mathrm{yaw}) =
\begin{bmatrix}
\cos(\mathrm{yaw}) & -\sin(\mathrm{yaw}) & 0 \\
\sin(\mathrm{yaw}) & \cos(\mathrm{yaw}) & 0 \\
0 & 0 & 1
\end{bmatrix}
$$

---

### 2.2 Coordinate Frame Alignment

Due to differences in coordinate conventions between the camera, AprilTag detection system, and the world reference frame, an additional fixed rotation matrix is applied to ensure consistent axis alignement across all frames.

---

### 2.3 World-to-Camera Transformation

The camera pose in the world reference frame is obtained by composing the transformations:

$$
T_{\mathrm{world\_camera}} = T_{\mathrm{world\_tag}} \cdot T_{\mathrm{tag\_camera}}
$$


A translation offset based on the known world position of the tag is applied. From the resulting transformation matrix, the robot's global position $(x, y)$ and yaw angle are extracted.

---

## 3. Odometry-Based Pose Propagation

When no AprilTag is detected, the system relies on odometry to estimate the robot's pose. The pose is propagated using a unicycle kinematic model by integrating linear velocity $v$, angular velocity $w$, and a time step $dt$.

Two motion cases are considered:
- **Non-zero angular velocity**, modeled as motion along a circular arc
- **Zero angular velocity**, corresponding to straight-line motion

This odometric estimation provides a short-term pose prediction until visual measurements become available again.

In this project, the previous pose, the odometry-based estimate, and the vision-based estimate are stored, and a fusion strategy is applied to reduce the error when odometry drifts.

---

## 4. Obstacle-Aware Random Motion Strategy

### 4.1 Laser Scan Preprocessing

Laser range measurements are preprocessed to replace invalid values (such as `inf` or `NaN`) with the maximum sensor range. This ensures robust obstacle detection.

---

### 4.2 Motion Control Policy

The robot follows a simple reactive navigation strategy:
- If an obstacle is detected within a predefined distance in front of the robot, it performs a turning maneuver toward the direction with more free space.

- If an obstacle is detected in front of the robot and both sides have similar distances to obstacles, the robot stops its linear motion and performs only an angular movement.

- If no obstacle is detected in front of the robot, it moves forward while applying a small random angular velocity to encourage exploration.

- If no obstacle is detected in the front of the robot but it is in any side of the robot, the robot moves forward while applying angular velocity to encourage exploration.

The computed linear and angular velocities are sent to the robot through the HAL interface.

---

## 5. Pose Estimation and Visualization

The robot's pose estimate is continuously updated using:
- **Vision-based localization** when AprilTags are detected
- **Odometry-based estimation** when no visual landmarks are available

The estimated pose $(x, y, \theta)$ is displayed in real time using the WebGUI interface, allowing visual evaluation of localization performance.

---

## 6. Conclusion

This project implements a hybrid localization approach that combines absolute pose estimation from AprilTags with relative pose estimation from odometry. By fusing visual and proprioceptive information, the system achieves robust and continuous localization in structured indoor environments where fiducial markers are available.

## 7. Video:
https://youtu.be/cskvXx8NTMg
