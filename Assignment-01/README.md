# Digital Image Processing – Assignment 01

## Overview

This assignment focuses on RGB colour-channel manipulation and basic image arithmetic using Python. It consists of 12 questions that explore how individual colour channels can be separated, combined, modified, and used to produce different image outputs.

The assignment also introduces image inversion, grayscale conversion, image subtraction, and weighted image blending.

The main purpose is to understand how digital images are represented using Red, Green, and Blue (RGB) colour channels and how manipulating these channels changes the appearance and information contained in an image.

## Objectives

- Understand the RGB colour model.
- Extract and display individual Red, Green, and Blue channels.
- Understand how setting individual colour channels to zero affects an image.
- Combine different RGB channels to generate new colour representations.
- Perform image negative transformation.
- Convert RGB images into grayscale.
- Perform image subtraction to identify differences between images.
- Combine image contributions from different sources.
- Understand weighted image blending and its effect on the final output.

---

## Questions and Their Implementations

### Q1. Extract the Red Channel

In this question, the Red channel is retained while the Green and Blue channels are set to zero.

- Red channel: Retained.
- Green channel: Set to 0.
- Blue channel: Set to 0.

**Purpose:** To understand how the red component contributes to the appearance of an RGB image.

**Expected Result:** The output displays the red information from the original image.

### Q2. Extract the Green Channel

The Green channel is retained, while the Red and Blue channels are set to zero.

- Red channel: Set to 0.
- Green channel: Retained.
- Blue channel: Set to 0.

**Purpose:** To observe the green component independently.

**Expected Result:** The output displays the green information from the original image.

### Q3. Extract the Blue Channel

The Blue channel is retained, while the Red and Green channels are set to zero.

- Red channel: Set to 0.
- Green channel: Set to 0.
- Blue channel: Retained.

**Purpose:** To understand the contribution of the blue channel to an RGB image.

**Expected Result:** The output displays the blue information from the original image.

### Q4. Combine Red and Green Channels

In this question, the Red and Green channels are retained, while the Blue channel is removed.

- Red channel: Retained.
- Green channel: Retained.
- Blue channel: Set to 0.

**Purpose:** To understand how combining two RGB channels creates a different colour representation.

**Expected Result:** The resulting image contains red and green information without the blue component.

### Q5. Combine Red and Blue Channels

The Red and Blue channels are retained, while the Green channel is set to zero.

- Red channel: Retained.
- Green channel: Set to 0.
- Blue channel: Retained.

**Purpose:** To observe how red and blue components contribute together to an image.

**Expected Result:** The output contains red and blue information without the green component.

### Q6. Combine Green and Blue Channels

The Green and Blue channels are retained, while the Red channel is set to zero.

- Red channel: Set to 0.
- Green channel: Retained.
- Blue channel: Retained.

**Purpose:** To understand the effect of combining green and blue colour components.

**Expected Result:** The output displays green and blue information without the red component.

### Q7. Image Negative Transformation

This question applies the negative transformation to an image by subtracting each pixel intensity value from 255.

**Formula:**

\[
s = 255-r
\]

Where:

- \(r\) = Original pixel intensity.
- \(s\) = Resulting pixel intensity.

**Purpose:** To understand intensity inversion and how it changes the appearance of an image.

**Expected Result:** Dark regions become bright, and bright regions become dark.

### Q8. RGB to Grayscale Conversion

This question converts an RGB image into a grayscale image using a weighted average of its three colour channels.

**Formula:**

\[
Gray=0.3R+0.59G+0.11B
\]

Where:

- R = Red channel value.
- G = Green channel value.
- B = Blue channel value.

**Purpose:** To understand how colour information can be converted into a single intensity value.

**Expected Result:** The output is a grayscale image containing different shades between black and white.

### Q9. Calculate Left Image Contribution

This question calculates the contribution of the left image by subtracting the ambient image from the left image.

**Formula:**

\[
LeftContribution=I_{left}-I_{ambient}
\]

**Purpose:** To identify the image information contributed by the left image relative to the ambient image.

**Expected Result:** A difference image representing changes between the left image and the ambient image.

### Q10. Calculate Right Image Contribution

This question calculates the contribution of the right image by subtracting the ambient image from the right image.

**Formula:**

\[
RightContribution=I_{right}-I_{ambient}
\]

**Purpose:** To identify the image information contributed by the right image relative to the ambient image.

**Expected Result:** A difference image showing the contribution of the right image compared with the ambient image.

### Q11. Combine Left and Right Image Contributions

This question combines the Red channel from the left image contribution and the Green channel from the right image contribution.

The resulting image is saved as:

`redLeftGreenRightContribution.ppm`

**Channel arrangement:**

- Red channel: Taken from LeftContribution.
- Green channel: Taken from RightContribution.
- Blue channel: Set to 0.

**Purpose:** To visualize the contributions of the left and right images together using different RGB channels.

**Expected Result:** A combined colour image that represents the left contribution in red and the right contribution in green.

### Q12. Weighted Image Blending

This question combines two images using different weighting values to observe how the contribution of each image affects the final output.

**Formula:**

\[
I_t=wI_a+(1-w)I_b
\]

Where:

- \(I_t\) = Resulting blended image.
- \(I_a\) = Right image (\(I_{right}\)).
- \(I_b\) = Left image (\(I_{left}\)).
- \(w\) = Weight assigned to the right image.
- \(1-w\) = Weight assigned to the left image.

The weight value changes from 0.0 to 1.0 in increments of 0.1, producing 11 output images.

**Purpose:** To understand how weighted averaging combines two images and how changing the weights affects their visibility in the final result.

**Expected Result:**

- At \(w=0.0\), the output contains only the left image.
- At \(w=0.5\), both images contribute equally.
- At \(w=1.0\), the output contains only the right image.
- Intermediate values produce different combinations of both images.

---

## Input Images

The assignment uses the following PPM image files:

| Image | Description |
|---|---|
| `Iambient.ppm` | Ambient/reference image |
| `Ileft.ppm` | Left image |
| `Iright.ppm` | Right image |

These images are used in the image subtraction, contribution extraction, and weighted blending questions.

## Concepts Covered

| Concept | Questions |
|---|---|
| RGB colour-channel extraction | Q1–Q3 |
| RGB channel combination | Q4–Q6 |
| Image negative transformation | Q7 |
| Grayscale conversion | Q8 |
| Image subtraction | Q9–Q10 |
| RGB channel-based image combination | Q11 |
| Weighted image blending | Q12 |

## Technologies and Tools Used

- **Python:** Programming language used for implementation.
- **NumPy:** Used for numerical calculations and pixel manipulation.
- **Matplotlib:** Used to display and compare images.
- **Google Colab:** Environment for writing and executing the code.
- **PPM Image Format:** Used for the input and output image files.

## Learning Outcomes

After completing this assignment, I gained practical understanding of:

- How RGB images are represented using three separate colour channels.
- How individual channels can be extracted by setting other channels to zero.
- How combining RGB channels produces different colour outputs.
- How image negative transformation inverts pixel intensity values.
- How grayscale conversion uses weighted RGB values.
- How image subtraction can identify differences between images.
- How different image contributions can be represented using separate colour channels.
- How weighted blending combines two images using different coefficients.

## Conclusion

This assignment provided practical experience with RGB colour representation and fundamental image arithmetic operations.

Through 12 questions, different techniques were implemented to extract and combine colour channels, invert image intensities, convert colour images into grayscale, calculate image contributions through subtraction, and blend images using weighted averages.

Overall, the assignment helped develop an understanding of how individual pixel values and colour channels can be manipulated to produce different image-processing results.

---

**Course:** Digital Image Processing (DIP)  
**Assignment:** 01  
**Student:** Nimra Farooq  
