# Digital Image Processing – Assignment 02

## Overview

This assignment focuses on different Digital Image Processing techniques used to modify, enhance, and analyze digital images. The main objective is to understand how pixel intensity values can be manipulated to improve image quality, reduce the number of intensity levels, and highlight important image features.

The assignment covers **Image Quantization, Dithering, Mean Squared Error (MSE), Histogram Equalization, Contrast Stretching, and Laplacian Sharpening** using Python.

## Objectives

- Understand how image intensity levels can be reduced through quantization.
- Implement dithering to improve the visual appearance of quantized images.
- Calculate Mean Squared Error (MSE) to evaluate image reconstruction quality.
- Apply histogram equalization to improve image contrast.
- Perform contrast stretching to enhance the intensity range of an image.
- Apply Laplacian sharpening to emphasize edges and fine details.
- Compare original and processed images to understand the effects of different techniques.

---

## 1. Image Quantization

### What is Quantization?

Image quantization is the process of reducing the number of intensity levels used to represent an image.

A grayscale image normally contains 256 possible intensity values, ranging from 0 (black) to 255 (white). Quantization reduces these intensity values to a smaller number of levels.

### Why is it used?

- Reduces the number of intensity levels required to represent an image.
- Helps understand image compression and intensity representation.
- Demonstrates how reducing gray levels affects image quality.
- Makes it possible to study the loss of image information.

### How does it work?

In this assignment, the grayscale image is quantized into **8 intensity levels**.

The intensity range is divided into intervals, and the original pixel values are mapped to representative quantized values.

As a result, the processed image contains fewer gray shades than the original image.

### Expected Result

The quantized image has fewer intensity levels. It may appear less smooth than the original image, with visible transitions between different gray regions.

---

## 2. Image Dithering

### What is Dithering?

Dithering is a technique used to reduce the visual effects of quantization by introducing a controlled pattern of variations into pixel values.

It helps create the appearance of additional shades when an image is represented using a limited number of intensity levels.

### Why is it used?

- Reduces the appearance of harsh transitions between intensity levels.
- Helps preserve visual details in images with fewer gray levels.
- Improves the perceived appearance of quantized images.
- Demonstrates how pixel variations can influence visual quality.

### How does it work?

Dithering modifies pixel values before or during the quantization process. The resulting pixel patterns create an approximation of intermediate shades that cannot be directly represented by the available intensity levels.

### Expected Result

The dithered image may show patterns or small variations in pixel intensity. Although these patterns can increase numerical error, they can sometimes make the image appear visually smoother.

---

## 3. Mean Squared Error (MSE)

### What is MSE?

Mean Squared Error is a mathematical measurement used to calculate the difference between an original image and its processed version.

It helps evaluate how much information has changed after applying an image processing technique.

### Formula

\[
MSE = \frac{1}{MN}\sum_{i=1}^{M}\sum_{j=1}^{N}
[I(i,j)-K(i,j)]^2
\]

Where:

- \(M\) = Number of image rows.
- \(N\) = Number of image columns.
- \(I(i,j)\) = Original image pixel value.
- \(K(i,j)\) = Processed image pixel value.

### Why is it used?

MSE helps compare the numerical difference between the original image and its processed version.

- Lower MSE indicates a smaller average squared pixel difference.
- Higher MSE indicates a larger average squared pixel difference.

### How does it work?

The original and processed images are compared pixel by pixel. The difference between corresponding pixels is squared, and the average of all squared differences is calculated.

MSE is used to evaluate the effects of quantization and dithering.

**Important:** A lower MSE does not always mean that an image looks better to the human eye. Visual quality and numerical error are not exactly the same.

---

## 4. Histogram Equalization

### What is Histogram Equalization?

Histogram equalization is an image enhancement technique that improves image contrast by redistributing pixel intensity values.

It uses the cumulative distribution function (CDF) of the image histogram to calculate new intensity values.

### Why is it used?

- Improves contrast in images with a limited intensity range.
- Makes hidden details more visible.
- Helps distinguish objects and regions with similar intensity values.
- Enhances the overall appearance of low-contrast images.

### How does it work?

1. Calculate the histogram of the grayscale image.
2. Calculate the cumulative distribution function (CDF).
3. Normalize the CDF.
4. Map the original intensity values to new intensity values using the normalized CDF.
5. Generate the enhanced image.

### Expected Result

The output image should have improved contrast, making certain details more visible than in the original image.

---

## 5. Contrast Stretching

### What is Contrast Stretching?

Contrast stretching is an image enhancement technique that expands the range of pixel intensity values.

It maps a narrow intensity range to a wider range, helping improve the visibility of image details.

### Why is it used?

- Enhances images with poor contrast.
- Expands the range of gray levels.
- Makes dark and bright regions easier to distinguish.
- Improves the visual appearance of an image.

### How does it work?

The minimum and maximum intensity values of the original image are identified. The pixel values are then mapped to a wider intensity range, usually from 0 to 255.

### Expected Result

The processed image should have a wider intensity range and improved contrast compared with the original image.

---

## 6. Laplacian Sharpening

### What is Laplacian Sharpening?

Laplacian sharpening is an image enhancement technique that emphasizes edges and fine details using the Laplacian operator.

The Laplacian is a second-order derivative operator that detects rapid changes in image intensity.

### Why is it used?

- Highlights edges and boundaries.
- Enhances fine details.
- Makes image structures more prominent.
- Improves the sharpness of an image.

### How does it work?

The Laplacian operator is applied to the original image to identify regions where intensity changes rapidly.

The resulting Laplacian image is then combined with the original image to produce a sharpened image.

A general sharpening expression is:

\[
g(x,y)=f(x,y)-\nabla^2 f(x,y)
\]

Where:

- \(f(x,y)\) = Original image.
- \(\nabla^2 f(x,y)\) = Laplacian of the image.
- \(g(x,y)\) = Sharpened image.

The exact addition or subtraction depends on the sign convention of the Laplacian mask used.

### Expected Result

The sharpened image should show more prominent edges and enhanced fine details compared with the original image.

---

## Technologies and Tools Used

- **Python:** Main programming language.
- **Google Colab:** Environment for writing and executing Python code.
- **NumPy:** Numerical operations and pixel intensity manipulation.
- **Matplotlib:** Displaying images and visual comparisons.
- **OpenCV / PIL:** Image loading and processing, where required.

## Repository Structure

```text
digital-image-processing/
│
└── Assignment-03/
    ├── Assignment-03.ipynb
    ├── Assignment-03-Report.docx
    │
    └── outputs/
        ├── quantization/
        ├── dithering/
        ├── histogram_equalization/
        ├── contrast_stretching/
        └── laplacian_sharpening/
```

*The folder structure above is a suggested organization. Include only the output folders and files actually created in the assignment.*

## Learning Outcomes

After completing this assignment, I gained practical understanding of:

- Reducing image intensity levels through quantization.
- Understanding the role of dithering in limited-level image representation.
- Evaluating image differences using Mean Squared Error.
- Enhancing image contrast using histogram equalization and contrast stretching.
- Improving image sharpness using the Laplacian operator.
- Comparing original and processed images to analyze the effects of image processing techniques.

## Conclusion

This assignment provided practical experience with important Digital Image Processing techniques. It demonstrated how image intensity values can be reduced, redistributed, and modified to achieve different processing objectives.

By implementing quantization, dithering, MSE, histogram equalization, contrast stretching, and Laplacian sharpening, the assignment helped develop a better understanding of image representation, enhancement, and quality evaluation.

---

**Course:** Digital Image Processing (DIP)  
**Assignment:** 02  
**Student:** Nimra Farooq  
