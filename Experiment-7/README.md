# EXPERIMENT 7 : LANE DETECTION USING HOUGH TRANSFORM

## NAME : Hari Prasath E

## REG NO : 212225040107

## AIM:

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

## LEARNING OBJECTIVE:

- Understand each stage of image processing.
- Learn how to build a complete computer vision pipeline.
- Practice writing code in guided sections.

## SOFTWARE REQUIRED:

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## ALGORITHM:

### Step 1:
Import OpenCV, NumPy and Matplotlib libraries and read the input image.

### Step 2:
Convert the image into grayscale and apply thresholding.

### Step 3:
Define the Region of Interest (ROI) and apply Canny edge detection.

### Step 4:
Apply Gaussian Blur and Hough Transform to detect lane lines.

### Step 5:
Draw the detected lane lines on the original image and display the final output.

## PROCEDURE:

1. Import OpenCV, NumPy and Matplotlib libraries.
2. Read the input image and convert it into RGB format.
3. Convert the image into grayscale.
4. Apply thresholding to the grayscale image.
5. Define the Region of Interest (ROI) and apply the mask.
6. Perform Canny edge detection.
7. Apply Gaussian Blur to smooth the edge image.
8. Apply Hough Transform to detect lane lines.
9. Draw the detected lines on the original image.
10. Display all intermediate images and the final lane detection output.

## CODE:

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('lane.jpg')
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)

gray = cv2.cvtColor(img, cv2.COLOR_RGB2GRAY)

plt.figure(figsize=(10,5))
plt.subplot(1,2,1)
plt.imshow(img)
plt.title('Original Image')

plt.subplot(1,2,2)
plt.imshow(gray, cmap='gray')
plt.title('Grayscale Image')
plt.show()

threshold = 150
_, thresh = cv2.threshold(gray, threshold, 255, cv2.THRESH_BINARY)

height, width = gray.shape
mask = np.zeros_like(gray)
polygon = np.array([[
    (0, height),
    (width, height),
    (width, height//2),
    (0, height//2)
]])
cv2.fillPoly(mask, polygon, 255)
roi = cv2.bitwise_and(thresh, mask)

edges = cv2.Canny(roi, 50, 150)

blur = cv2.GaussianBlur(edges, (5,5), 0)

lines = cv2.HoughLinesP(
    blur, 1, np.pi/180, 50,
    minLineLength=50, maxLineGap=100
)

line_img = np.zeros_like(img)

if lines is not None:
    lines = np.array(lines).reshape(-1, 4)

    for line in lines:
        x1, y1, x2, y2 = line
        cv2.line(line_img, (x1,y1), (x2,y2), (255,0,0), 5)

output = cv2.addWeighted(img, 0.8, line_img, 1, 0)

plt.figure(figsize=(12,8))

images = [img, gray, thresh, roi, edges, blur, line_img, output]
titles = ['Original', 'Grayscale', 'Threshold',
          'ROI', 'Edges', 'Blur', 'Detected Lines', 'Final Output']

for i in range(8):
    plt.subplot(2,4,i+1)
    plt.imshow(images[i], cmap='gray' if i in [1,2,3,4,5] else None)
    plt.title(titles[i])
    plt.axis('off')

plt.tight_layout()
plt.show()
```

## WORKFLOW:

```text
Load Image
    ↓
Convert to RGB
    ↓
Convert to Grayscale
    ↓
Apply Thresholding
    ↓
Define Region of Interest (ROI)
    ↓
Apply Canny Edge Detection
    ↓
Apply Gaussian Blur
    ↓
Apply Hough Transform
    ↓
Draw Detected Lane Lines
    ↓
Display Final Output
```

## OUTPUT:

- Original image
- Grayscale image
- Thresholded image
- ROI masked image
- Edge detected image
- Smoothed image
- Detected lines
- Final lane detection output

<img width="1642" height="345" alt="image" src="https://github.com/user-attachments/assets/098568d3-2c06-4baf-a9a4-47b6a1a10345" />

<img width="1688" height="360" alt="image" src="https://github.com/user-attachments/assets/bd3866c1-5131-4a12-992a-f8f1667eed16" />

## RESULT:

Thus, the lane detection pipeline is successfully implemented using OpenCV by completing the required code sections. The system detects and highlights lane lines effectively.
