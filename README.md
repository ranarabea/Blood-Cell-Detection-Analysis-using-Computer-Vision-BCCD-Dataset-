🩸 Blood Cell Detection and Analysis Using Image Processing
Overview
This project presents a Blood Cell Detection and Analysis System developed using classical Computer Vision and Image Processing techniques.
The main objective is to process microscopic blood images and automatically detect and count:
Red Blood Cells (RBCs)
White Blood Cells (WBCs)
The notebook implements and compares multiple detection approaches, evaluates their results against ground-truth annotations, and calculates detection errors to analyze the performance of each method.
Project Objectives
The main goals of this project are to:
Detect and count RBCs and WBCs from microscopic blood images.
Apply different image preprocessing and segmentation techniques.
Compare multiple blood-cell detection approaches.
Parse XML annotation files to obtain ground-truth cell counts.
Evaluate detection performance using counting errors.
Compare different thresholding techniques.
Visualize and analyze the performance of the implemented methods.
Detection Methods
The notebook contains several image-processing approaches for blood-cell detection.
1. Original Detector
The original detection pipeline combines multiple segmentation techniques, including:
HSV color-space processing
Gaussian Blur
Grayscale conversion
Color-based masking
Otsu Thresholding
Adaptive Thresholding
Morphological operations
Distance Transform
LAB color-space processing
The method is designed to detect both RBCs and WBCs using their visual and color characteristics.
2. Advanced Detector
The Advanced Detector uses a different approach based mainly on:
CLAHE contrast enhancement
Median filtering
Hough Circle Transform
Color validation using HSV
LAB B-channel analysis for WBC detection
The Hough Circle Transform is used to identify circular RBC candidates, while color validation helps remove incorrect detections.
3. Enhanced Detector
The Enhanced Detector introduces frequency-domain and segmentation techniques, including:
Fast Fourier Transform (FFT)
Frequency filtering
Otsu Thresholding
Morphological cleaning
Distance Transform
Connected Components Analysis
This approach attempts to isolate relevant blood-cell structures before counting detected regions.
4. Canny-Based Detector
An additional detection technique based on:
Grayscale conversion
Canny Edge Detection
Contour extraction
Contour-area filtering
Detected contours with sufficient area are considered potential RBC candidates.
5. K-Means-Based Detector
Another experimental approach uses K-Means clustering for image segmentation.
The pipeline includes:
Pixel clustering using K-Means (K = 3)
Image reconstruction from clusters
Grayscale conversion
Otsu Thresholding
Contour detection
Area-based contour filtering
This method explores color-based clustering as an alternative segmentation strategy.
Thresholding Comparison
The notebook also compares two important thresholding techniques:
Adaptive Thresholding
Adaptive Thresholding calculates thresholds locally, making it useful when illumination varies across the image.
Otsu Thresholding
Otsu's method automatically determines a global threshold based on the intensity distribution of the image.
The notebook generates visual comparisons between:
Original Image
Adaptive Threshold Result
Otsu Threshold Result
Ground Truth Annotations
Ground-truth information is extracted from XML annotation files.
For each image, the annotation parser counts objects labeled as:
RBC
WBC
These values are then used as reference counts when evaluating the detection algorithms.
Evaluation
The main detection methods evaluated in the notebook are:
Original Detector
Advanced Detector
Enhanced Detector
For every image, the notebook compares the predicted RBC and WBC counts against the corresponding ground-truth values.
The following errors are calculated:
RBC Error = |Detected RBC Count - Ground Truth RBC Count|

WBC Error = |Detected WBC Count - Ground Truth WBC Count|
