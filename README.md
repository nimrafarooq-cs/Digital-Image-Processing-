# Digital Image Processing (DIP): Python Implementations

A collection of my Digital Image Processing coursework, implemented in Python. Each assignment turns a concept from the lectures into working code, so that I understand how the algorithm works and not only how to call a library function.

> **Status:** Active learning project. The topics below are what I have covered so far, and the [Roadmap](#roadmap) shows what I am planning to learn next.

---

## Table of Contents

- [Topics Covered](#topics-covered)
- [Concepts at a Glance](#concepts-at-a-glance)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [Roadmap](#roadmap)
- [What I Learned](#what-i-learned)
- [Author](#author)

---

## Topics Covered

| # | Topic | What it covers |
|---|-------|----------------|
| 1 | **RGB channel manipulation** | Splitting, isolating, swapping and merging the R, G and B channels |
| 2 | **Image subtraction** | Finding differences between two images (change detection) |
| 3 | **Thresholding** | Converting grayscale images to binary using a threshold value |
| 4 | **Downsampling** | Reducing image resolution and observing the effect on quality |
| 5 | **Quantization** | Reducing the number of gray levels or intensity levels |
| 6 | **Dithering** | Keeping the look of tones when only a few levels are available |
| 7 | **Histogram processing** | Computing, plotting and equalizing histograms |
| 8 | **Contrast enhancement** | Contrast stretching, negative, log and gamma transforms |
| 9 | **Edge detection** | Gradient-based edge detectors such as Sobel and Prewitt |
| 10 | **Spatial filtering** | Smoothing and sharpening with convolution kernels |
| 11 | **Laplacian** | Second-derivative filtering for edges and sharpening |
| 12 | **Camera model** | Pinhole camera and perspective projection |
| 13 | **Hue, Saturation, Intensity (HSI)** | Colour model that separates colour from brightness |
| 14 | **Erosion** | Morphological operation that shrinks foreground objects |

---

## Concepts at a Glance

A short summary of the idea behind each topic.

### 1. RGB Channel Manipulation
A colour image is a stack of three 2-D arrays (Red, Green, Blue). Working on each channel separately shows how much each colour contributes to the picture. Swapping or zeroing channels changes the colours in a predictable way.

### 2. Image Subtraction
`g(x, y) = |f₁(x, y) − f₂(x, y)|`
Pixels that are the same in both images become close to 0. Pixels that changed stay bright, which makes this useful for detecting motion or differences.

### 3. Thresholding
`g(x, y) = 255 if f(x, y) > T else 0`
This is the simplest form of segmentation. The choice of `T` decides which pixels count as foreground.

### 4. Downsampling
Reducing the number of pixels (for example, keeping every 2nd row and column). It shows the trade-off between size and detail, and how **aliasing** appears when an image is shrunk without smoothing first.

### 5. Quantization
An image with `L = 2^k` gray levels uses `k` bits per pixel. Lowering `k` reduces the file size but produces visible **false contouring** (banding).

### 6. Dithering
A way to give the illusion of more tones when few levels are available. **Error diffusion** (Floyd-Steinberg) spreads each pixel's quantization error to its neighbours with weights 7/16, 3/16, 5/16 and 1/16, and **ordered dithering** uses a threshold matrix.

### 7. Histogram Processing
The histogram `h(r_k) = n_k` counts the pixels at each intensity level. **Histogram equalization** spreads the intensities more evenly using the cumulative distribution:
`s_k = (L − 1) · Σ p(r_j)`

### 8. Contrast Enhancement
Point operations that remap intensities `s = T(r)`:
- Negative: `s = (L − 1) − r`
- Log transform: `s = c · log(1 + r)` (brightens dark regions)
- Power-law (gamma): `s = c · r^γ`
- Contrast stretching: expands a narrow intensity range to the full range

### 9. Edge Detection
Edges are places where intensity changes quickly. Sobel and Prewitt kernels estimate the gradient in the x and y directions, and the edge strength is the gradient magnitude `√(Gx² + Gy²)`.

### 10. Spatial Filtering
A kernel slides over the image and each output pixel is a weighted sum of its neighbourhood.
- **Smoothing** (average, Gaussian) reduces noise and blurs the image.
- **Sharpening** emphasizes edges and fine detail.

### 11. Laplacian
A second-derivative operator that responds to rapid intensity changes in all directions:
```
 0  1  0
 1 -4  1
 0  1  0
```
It highlights edges and, when subtracted from the original (`g = f − ∇²f`), sharpens the image.

### 12. Camera Model
The pinhole camera model describes how a 3-D point `(X, Y, Z)` is projected onto the 2-D image plane:
`x = f · X / Z,  y = f · Y / Z`
This explains perspective effects such as why distant objects look smaller.

### 13. Hue, Saturation, Intensity (HSI)
A colour model closer to human perception than RGB:
- **Hue:** the colour type (the angle around the colour wheel)
- **Saturation:** how pure or washed-out the colour is
- **Intensity:** the brightness, `I = (R + G + B) / 3`

Separating intensity from colour makes it possible to process brightness without changing the colours.

### 14. Erosion (Morphology)
`A ⊖ B = { z | (B)z ⊆ A }`
A structuring element slides over a binary image, and a pixel stays white only if the whole element fits inside the foreground. Erosion shrinks objects, removes small noise and separates touching objects.

---

## Tech Stack

- **Python 3**
- **NumPy** for array and matrix operations
- **OpenCV** for image input/output and reference comparisons
- **Matplotlib** for displaying images and plotting histograms
- **Jupyter Notebook / Google Colab** for running and presenting the code

---

## Repository Structure

> Adjust the names below to match the folders in this repository.

```
dip-assignments/
├── assignment-01/        # e.g. RGB channels, image subtraction,dithering, histogram processing
├── assignment-02/        # e.g. thresholding, downsampling, quantization
├── assignment-03/        # e.g. contrast enhancement, spatial filtering
├── assignment-04/        # e.g. edge detection, Laplacian, erosion        
└── README.md
```

---

## Getting Started

### Option 1: Run on Google Colab
1. Upload the notebook and the images to your Google Drive.
2. Open the notebook in [Google Colab](https://colab.research.google.com/).
3. Mount Drive and set the image path at the top of the notebook.
4. Run all cells.

### Option 2: Run locally
```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<your-repo-name>.git
cd <your-repo-name>

# 2. (Optional) create a virtual environment
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install the dependencies
pip install numpy opencv-python matplotlib jupyter

# 4. Start Jupyter and open an assignment
jupyter notebook
```

---

## Roadmap

Topics I plan to learn and implement next:

- [ ] Morphological operations: dilation, opening, closing, boundary extraction
- [ ] Canny edge detector and Laplacian of Gaussian (LoG)
- [ ] Frequency domain: Fourier transform and low-pass / high-pass filters
- [ ] Image segmentation: Otsu thresholding, region growing, watershed
- [ ] Image restoration and noise models (Gaussian, salt-and-pepper)
- [ ] Geometric transformations and interpolation methods
- [ ] Image compression basics (DCT, JPEG)
- [ ] Hough transform for lines and circles
- [ ] Deep learning for image classification (CNNs and transfer learning)

---

## What I Learned

- Moving from using a library function to **understanding the math behind it** and writing it myself.
- How **small changes in a kernel or threshold** change the result.
- Why **order matters**: smoothing before edge detection, and filtering before downsampling.
- How to **compare my own implementation with OpenCV's** result to check that it is correct.

---

## Author

** Nimra Farooq **
Student, Digital Image Processing (CS406)


Feedback and suggestions are welcome. Feel free to open an issue.
