**OpenCV Assessment - README
Overview**

This repository contains the solutions for the OpenCV Assessment, covering a range of fundamental computer vision 
tasks using Python and OpenCV. The assessment includes image processing, feature detection, geometric transformations,
filtering, thresholding, object detection, video processing, and camera calibration. All tasks were performed using 
images and videos captured with the same mobile phone camera.

**Technologies Used**
Python 3.x
OpenCV (cv2)
NumPy
Matplotlib

**Tasks Completed**
**Task 1** – Color Space Conversion
Loaded the low-light image using OpenCV.
Converted the image to:
Grayscale
RGB
HSV
Displayed all versions side by side.
Compared the HSV channels and identified that the Value (V) channel preserved the most detail in dark regions.

**Task 2** – ORB Feature Matching and Image Alignment
Detected ORB keypoints and descriptors on the normal-light and low-light images.
Matched features using a Brute Force Matcher.
Estimated a homography using RANSAC.
Warped the low-light image onto the normal-light image.
Blended the aligned images using different weight combinations with cv2.addWeighted().
Evaluated the alignment quality based on the number of good matches.

**Task 3** – Geometric Transformations

Using the reference number 80:

Rotation Angle = 240°
Scale Factor = 1.0

Applied:

Translation
Rotation
Scaling
Affine Transformation

on the objects image.

**Task 4** – Image Noise and Filtering
Added Gaussian noise (Mean = 0, Sigma = 25) to the text image.
Applied:
Mean Filter
Gaussian Filter
Median Filter
Bilateral Filter
Compared the filtering results.
Observed that the Bilateral Filter preserved text edges the best while reducing noise.

**Task 5** – Edge Detection and Object Counting
Applied Canny Edge Detection.
Tuned edge detection thresholds.
Detected object contours using cv2.findContours().
Counted the objects automatically.
Fixed contour detection by adjusting the minimum contour area.
Successfully detected all 4 objects.

**Task 6** – Thresholding and Morphological Operations
Applied Otsu's Thresholding.
Performed Morphological Closing.
Compared a cropped word before and after processing.
Determined that a 3×3 kernel produced the best balance between connecting broken text and preserving character shapes.

**Task 7** – ORB Feature Matching from Different Viewpoints
Captured another objects image from a different viewing angle.
Detected ORB keypoints.
Matched descriptors between the two images.
Evaluated the strongest feature matches among the objects.

**Task 8** – Haar Cascade Face Detection
Applied Haar Cascade face detection on the normal-light image.
Successfully detected the face.
Investigated a false positive around the nose region.
Explained how lighting, shadows, and contrast contributed to the false detection.

**Task 9** – Video Processing
Read a short video frame by frame.
Applied real-time Canny Edge Detection.
Displayed the processed frames.
Saved the processed video using cv2.VideoWriter().
Fixed a grayscale VideoWriter configuration issue encountered during implementation.

**Task 10** – Camera Calibration and Image Undistortion
Generated a 9×6 checkerboard calibration pattern.
Captured calibration images using the same camera.
Detected checkerboard corners with:
cv2.findChessboardCorners()
cv2.cornerSubPix()
Estimated camera parameters using cv2.calibrateCamera().
Computed:
Camera Matrix
Distortion Coefficients
Reprojection Error
Undistorted a new scene image using cv2.undistort().
Compared the original and corrected images.

**Calibration Results:**

fx: 1016.39
fy: 1015.88
cx: 644.37
cy: 355.35
Reprojection Error: 0.0335 pixels

**Learning Outcomes**

This assessment provided practical experience with:

Image loading and visualization
Color space conversions
Image transformations
Feature detection and matching
Homography estimation
Image blending
Noise generation and filtering
Edge detection
Contour analysis
Morphological operations
Thresholding techniques
Face detection
Video processing
Camera calibration
Lens distortion correction

**Conclusion**

This OpenCV assessment demonstrates the implementation of core computer vision techniques using Python and OpenCV. 
The tasks cover image enhancement, feature extraction, object detection, video analysis, and camera calibration, 
providing hands-on experience with essential image processing and computer vision concepts.
