# EXPERIMENT 6 : EDGE DETECTION USING OPENCV

## NAME : Hari Prasath E

## REG NO : 212225040107

## AIM:

To perform edge detection using Sobel, Roberts, Prewitt, Laplacian, and Canny edge detectors.

## SOFTWARE REQUIRED:

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## ALGORITHM:

### Step 1:
Import all the necessary modules for the program.

### Step 2:
Load an image using `cv2.imread()`.

### Step 3:
Convert the image to grayscale.

### Step 4:
Apply Sobel operator using OpenCV to detect edges.

### Step 5:
Apply Prewitt operator using custom kernels.

### Step 6:
Apply Roberts operator using custom kernels.

### Step 7:
Apply Laplacian operator using OpenCV.

### Step 8:
Apply Canny edge detector using OpenCV.

### Step 9:
Display all edge-detected images for comparison.

## PROCEDURE:

1. Import OpenCV, NumPy and Matplotlib libraries.
2. Load the input image using `cv2.imread()`.
3. Convert the loaded image into grayscale.
4. Apply Sobel, Prewitt, Roberts, Laplacian and Canny edge detection techniques.
5. Display all the processed images using Matplotlib.
6. Compare the results of different edge detection techniques.

## CODE:

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread("img.jpg")
gray = cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)

sx = cv2.Sobel(gray, cv2.CV_64F, 1, 0, ksize=3)
sy = cv2.Sobel(gray, cv2.CV_64F, 0, 1, ksize=3)
sobel = cv2.convertScaleAbs(sx + sy)

kx = np.array([[-1, 0, 1], [-1, 0, 1], [-1, 0, 1]])
ky = np.array([[-1, -1, -1], [0, 0, 0], [1, 1, 1]])
px = cv2.filter2D(gray, -1, kx)
py = cv2.filter2D(gray, -1, ky)
prewitt = cv2.addWeighted(px, 0.5, py, 0.5, 0)

rx = np.array([[1, 0], [0, -1]])
ry = np.array([[0, 1], [-1, 0]])
roberts_x = cv2.filter2D(gray, -1, rx)
roberts_y = cv2.filter2D(gray, -1, ry)
roberts = cv2.addWeighted(roberts_x, 0.5, roberts_y, 0.5, 0)

laplacian = cv2.Laplacian(gray, cv2.CV_8U)

canny = cv2.Canny(gray, 100, 200)

images = [gray, sobel, prewitt, roberts, laplacian, canny]
titles = ["Grayscale", "Sobel", "Prewitt", "Roberts", "Laplacian", "Canny"]

plt.figure(figsize=(10, 7))

for i in range(6):
    plt.subplot(2, 3, i + 1)
    plt.imshow(images[i], cmap="gray")
    plt.title(titles[i])
    plt.axis("off")

plt.tight_layout()
plt.show()
```

## WORKFLOW:

```text
Load Image
    ↓
Convert to Grayscale
    ↓
Apply Sobel Operator
    ↓
Apply Prewitt Operator
    ↓
Apply Roberts Operator
    ↓
Apply Laplacian Operator
    ↓
Apply Canny Edge Detector
    ↓
Display All Results
```

## OUTPUT:

### Sobel Edge Detector
- Detects edges in horizontal and vertical directions.
- Produces gradient-based edge map.

### Prewitt Edge Detector
- Similar to Sobel but simpler kernel.
- Detects directional edges.

### Roberts Edge Detector
- Detects edges using diagonal gradients.
- Sensitive to noise.

### Laplacian Edge Detector
- Detects edges using second-order derivatives.
- Highlights rapid intensity changes.

### Canny Edge Detector
- Multi-stage edge detection.
- Produces clean and thin edges.

<img width="1526" height="333" alt="image" src="https://github.com/user-attachments/assets/eb324bfa-8b3a-477b-a040-3a934e4e3f37" />

<img width="1524" height="349" alt="image" src="https://github.com/user-attachments/assets/0e2e06f7-a8f0-4e1f-a287-71a81abb6606" />

## RESULT:

Thus, edges are successfully detected using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques. Each method highlights edges differently based on gradient and intensity variations, improving feature extraction and analysis.
