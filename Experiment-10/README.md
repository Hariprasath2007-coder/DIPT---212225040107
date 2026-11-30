
# EXPERIMENT 10 : IMPLEMENTATION OF OPENING AND CLOSING USING OPENCV

## NAME : Hari Prasath E

## REG NO : 212225040107

## AIM:

To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

## SOFTWARE REQUIRED:

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## ALGORITHM:

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Create or load an input image containing foreground objects.

### Step 3:
Display the original image.

### Step 4:
Create a structuring element (kernel) of suitable size.

### Step 5: Opening Operation
- Apply the Opening operation using the structuring element.
- Opening consists of Erosion followed by Dilation.
- Remove small foreground noises while preserving the shape of larger objects.
- Display the opened image.

### Step 6: Closing Operation
- Apply the Closing operation using the structuring element.
- Closing consists of Dilation followed by Erosion.
- Fill small holes and gaps within foreground objects.
- Display the closed image.

### Step 7:
Compare the original, opened, and closed images.

## PROCEDURE:

1. Import OpenCV, NumPy, and Matplotlib libraries.
2. Create a blank image using NumPy.
3. Insert text into the image using OpenCV.
4. Create a 5 × 5 structuring element.
5. Perform the Opening operation using `cv2.morphologyEx()`.
6. Perform the Closing operation using `cv2.morphologyEx()`.
7. Display the original, opened, and closed images using Matplotlib.

## CODE:

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

img = np.zeros((300, 500), dtype=np.uint8)

cv2.putText(img, 'OPENCV', (50, 150),
            cv2.FONT_HERSHEY_SIMPLEX, 2, 255, 5)

kernel = np.ones((5, 5), np.uint8)

opening = cv2.morphologyEx(img, cv2.MORPH_OPEN, kernel)
closing = cv2.morphologyEx(img, cv2.MORPH_CLOSE, kernel)

plt.figure(figsize=(10, 4))

plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(opening, cmap='gray')
plt.title('Opening')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(closing, cmap='gray')
plt.title('Closing')
plt.axis('off')

plt.show()
```

## WORKFLOW:

```text
Start
  |
Import Libraries
  |
Create Blank Image
  |
Insert Text into Image
  |
Create Structuring Element (Kernel)
  |
Perform Opening Operation
  |
Perform Closing Operation
  |
Display Original, Opening and Closing
  |
Stop
```

## OUTPUT:

<img width="1234" height="275" alt="image" src="https://github.com/user-attachments/assets/5f3ea3be-d67f-4edc-8d80-65764ae5ae2d" />

### Original Image

- The input image is displayed.
- The image serves as the source for morphological processing.

### Opening Operation

- Original image is displayed.
- Opened image is displayed.
- Small foreground noise is removed.
- Thin protrusions and isolated pixels are eliminated.
- Object boundaries become smoother.

### Closing Operation

- Original image is displayed.
- Closed image is displayed.
- Small holes and gaps inside objects are filled.
- Broken regions are connected.
- Object boundaries become more continuous.

## APPLICATIONS:

### Opening
- Noise removal in binary images.
- Separation of connected objects.
- Preprocessing for object detection.
- Removes unwanted foreground noise.
- Preserves major object structures.
- Improves segmentation quality.

### Closing
- Filling small holes in objects.
- Connecting nearby components.
- Enhancing segmented regions.
- Restores object continuity.
- Eliminates small background gaps.
- Improves object representation.

## RESULT:

Thus, the morphological operations Opening and Closing are successfully implemented using OpenCV.
