
# EXPERIMENT 9 : IMPLEMENTATION OF EROSION AND DILATION USING OPENCV

## NAME : Hari Prasath E

## REG NO : 212225040107

## AIM:

To write a Python program using OpenCV to perform morphological operations such as Erosion and Dilation on an image.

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
Create a blank image using NumPy.

### Step 3:
Insert text onto the image using OpenCV's text drawing function.

### Step 4:
Display the original image.

### Step 5:
Create a structuring element (kernel) of suitable size.

### Step 6: Image Erosion
- Apply the erosion operation using the created kernel.
- Remove pixels from the boundaries of foreground objects.
- Display the eroded image.

### Step 7: Image Dilation
- Apply the dilation operation using the same kernel.
- Add pixels to the boundaries of foreground objects.
- Display the dilated image.

### Step 8:
Compare the original, eroded, and dilated images.

## PROCEDURE:

1. Import OpenCV, NumPy, and Matplotlib libraries.
2. Create a blank image using NumPy.
3. Insert text onto the blank image using OpenCV.
4. Create a 5 × 5 structuring element.
5. Perform Erosion on the image.
6. Perform Dilation on the image.
7. Display the original, eroded, and dilated images using Matplotlib.

## CODE:

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

img = np.zeros((300, 500), dtype=np.uint8)

cv2.putText(img, 'EROSION', (50, 140),
            cv2.FONT_HERSHEY_SIMPLEX, 2, 255, 5)

kernel = np.ones((5, 5), np.uint8)

erosion = cv2.erode(img, kernel, iterations=1)
dilation = cv2.dilate(img, kernel, iterations=1)

plt.figure(figsize=(10, 4))

plt.subplot(1, 3, 1)
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(1, 3, 2)
plt.imshow(erosion, cmap='gray')
plt.title('Erosion')
plt.axis('off')

plt.subplot(1, 3, 3)
plt.imshow(dilation, cmap='gray')
plt.title('Dilation')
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
Perform Erosion
  |
Perform Dilation
  |
Display Original, Erosion and Dilation
  |
Stop
```

## OUTPUT:

<img width="1256" height="281" alt="image" src="https://github.com/user-attachments/assets/01eca050-11bd-4f56-9d0a-9143fa73cd60" />

### Original Image

- A text image containing characters is displayed.
- The image serves as the input for morphological processing.

### Erosion

- Original image is displayed.
- Eroded image is displayed.
- The thickness of the characters is reduced.
- Object boundaries shrink inward.

### Dilation

- Original image is displayed.
- Dilated image is displayed.
- The thickness of the characters increases.
- Object boundaries expand outward.

## RESULT:

Thus, the morphological operations Erosion and Dilation are successfully implemented using OpenCV.
