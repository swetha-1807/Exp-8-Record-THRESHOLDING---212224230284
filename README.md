# Exp-8-Record-THRESHOLDING---212224230284

## NAME : SWETHA K
## REGISTER NUMBER : 212224230284

## Aim
To segment the image using global thresholding, adaptive thresholding and Otsu's thresholding using python and OpenCV.

## Software Used

Anaconda – Python 3.7

Jupyter Notebook / VS Code

OpenCV (cv2)

NumPy

Matplotlib

## Algorithm

Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

Step 2:
Load the input image using OpenCV.

Step 3:
Convert the input image into grayscale format.

Step 4: Global Thresholding
Select a fixed threshold value.

Apply thresholding to separate foreground and background pixels.

Display the thresholded image.

Step 5: Adaptive Thresholding
Compute threshold values for small regions of the image.

Apply Adaptive Mean Thresholding.

Apply Adaptive Gaussian Thresholding.

Display the segmented images.

Step 6: Otsu's Thresholding
Automatically determine the optimal threshold value.

Apply Otsu's thresholding technique.

Display the segmented image.

Step 7:
Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

### Program
```
import cv2
import numpy as np
import matplotlib.pyplot as plt

image = cv2.imread(r"C:\Users\admin\Downloads\my photo dipt.jpeg")

gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

plt.subplot(2, 2, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  
plt.title("Original Image")
plt.axis('off')

_, global_thresholded = cv2.threshold(gray_image, 127, 255, cv2.THRESH_BINARY)

adaptive_thresholded = cv2.adaptiveThreshold(gray_image, 255, cv2.ADAPTIVE_THRESH_GAUSSIAN_C, cv2.THRESH_BINARY, 11, 2)

_, otsu_thresholded = cv2.threshold(gray_image, 0, 255, cv2.THRESH_BINARY + cv2.THRESH_OTSU)

# Global Thresholding
plt.subplot(2, 2, 2)
plt.imshow(global_thresholded, cmap='gray')
plt.title("Global Thresholding")
plt.axis('off')

# Adaptive Thresholding
plt.subplot(2, 2, 3)
plt.imshow(adaptive_thresholded, cmap='gray')
plt.title("Adaptive Thresholding")
plt.axis('off')

# Otsu's Method
plt.subplot(2, 2, 4)
plt.imshow(otsu_thresholded, cmap='gray')
plt.title("Otsu's Method")
plt.axis('off')

# Show the plot
plt.tight_layout()
plt.show()

```

### Output

### Original Image

<img width="292" height="310" alt="image" src="https://github.com/user-attachments/assets/7587a9ce-3bee-4dc8-ab80-d6f75978ede1" />


### Global Thresholding

<img width="807" height="326" alt="image" src="https://github.com/user-attachments/assets/35734cfd-ed27-456e-93a7-96ee228d0d14" />


### Adaptive Thresholding

<img width="312" height="337" alt="image" src="https://github.com/user-attachments/assets/88dcca8b-c9f2-4017-9f07-42d34ed03df0" />


### Otsu's Thresholding

<img width="262" height="317" alt="image" src="https://github.com/user-attachments/assets/6e5b949e-0b7e-4dca-8b71-84db6b6809d2" />

### Result
Thus, image segmentation is successfully performed using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques in OpenCV.

