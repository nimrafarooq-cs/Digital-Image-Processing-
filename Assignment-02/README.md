# Assignment 02 — Digital Image Processing

This assignment focuses on two fundamental Digital Image Processing techniques: image subtraction for detecting changes in a scene and image downsampling for reducing spatial resolution.

The implementations demonstrate how pixel-level operations can be used to identify changes between images and modify image dimensions through sampling.

## Assignment Objectives

The main objectives of this assignment are:

- Understand and implement image subtraction.
- Detect removed objects by comparing original and modified images.
- Understand pixel-level differences and threshold-based change detection.
- Implement image downsampling by removing alternate rows and columns.
- Analyze the effect of downsampling on image dimensions, resolution, and file size.

## Question 01 — Anti-Theft Software Using Image Subtraction

### Objective

Develop a basic image-processing approach to identify objects removed from a scene by comparing an original image with an image captured after the removal of one or more objects.

### Concept: Image Subtraction

Image subtraction is a pixel-wise operation in which corresponding pixel values from two images are subtracted to identify differences between them.

The absolute difference between the original and modified images can be represented as:

\[
D(x,y)=|I_1(x,y)-I_2(x,y)|
\]

Where:

- \(I_1(x,y)\) represents the original image.
- \(I_2(x,y)\) represents the modified image.
- \(D(x,y)\) represents the resulting difference image.

### Working Principle

1. Read the original image and the modified image.
2. Compare corresponding pixel values.
3. Perform image subtraction to generate a difference image.
4. Identify regions with significant pixel differences.
5. Apply thresholding where required to distinguish changed regions.
6. Generate an output highlighting the regions corresponding to removed objects.

### Purpose

The purpose of this implementation is to demonstrate how image subtraction can be used for basic object-removal detection and scene change analysis.

### Expected Results

- When an object is removed, its previous region produces noticeable differences.
- When multiple objects are removed, the difference image can highlight multiple changed regions.
- Thresholding helps distinguish significant changes from smaller pixel variations.

### Limitations

The approach assumes that the original and modified images are properly aligned and that background conditions remain reasonably consistent. Changes in illumination, shadows, or camera position can also produce differences.

## Question 02 — Image Downsampling

### Objective

Reduce the spatial dimensions of an image by a factor of 2 horizontally and vertically by removing alternate columns and rows.

### Concept: Image Downsampling

Image downsampling, also known as image subsampling, reduces the spatial resolution of an image by decreasing the number of pixels.

In this assignment, downsampling is performed through two operations:

**1. Horizontal Downsampling**

Alternate columns are removed, reducing the image width by half.

**2. Vertical Downsampling**

Alternate rows are removed, reducing the image height by half.

### Working Principle

1. Read the input RGB image.
2. Remove alternate columns to reduce the width.
3. Remove alternate rows to reduce the height.
4. Generate the downsampled image.
5. Save the resulting image using the `_ds2` suffix.
6. Compare the original and downsampled image dimensions.
7. Report and compare their file sizes.

### Example

Original image dimensions:

3456 × 4608 × 3

Downsampled image dimensions:

1728 × 2304 × 3

The height and width are each reduced by half, resulting in one-quarter of the original pixel count.

### Purpose

The purpose is to understand how spatial resolution can be reduced through pixel sampling and how this affects image dimensions, visual details, and storage requirements.

### Expected Results

- The output image has half the original height and width.
- The total number of pixels decreases by 75%.
- Fine image details may be lost due to the removal of pixels.
- The output file size is generally reduced, depending on the image format and encoding.

## Technologies Used

- Python
- NumPy
- Matplotlib
- OpenCV
- Google Colab
- Jupyter Notebook

## Repository Contents

This repository contains the implementation notebooks, assignment documentation, and relevant output images.

## Learning Outcomes

Through this assignment, I explored:

- Pixel-wise image subtraction.
- Basic image change detection.
- Threshold-based difference identification.
- Spatial resolution and image sampling.
- Image dimension and file-size comparison.
- The relationship between image resolution and visual information.

---

*Academic coursework completed as part of Digital Image Processing.*
