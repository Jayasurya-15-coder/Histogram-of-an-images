# Histogram-of-an-images
## Aim
To obtain a histogram for finding the frequency of pixels in an Image with pixel values ranging from 0 to 255. Also write the code using OpenCV to perform histogram equalization.

## Software Required:
Anaconda - Python 3.7

## Algorithm:
### Step1:
Read the gray and color image using imread()

### Step2:
Print the image using imshow().



### Step3:
Use calcHist() function to mark the image in graph frequency for gray and color image.

### step4:
Use calcHist() function to mark the image in graph frequency for gray and color image.

### Step5:
The Histogram of gray scale image and color image is shown.


## Program:
```python
# Developed By: JAYASURYA B
# Register Number: 212224100026

import cv2
import numpy as np
import matplotlib.pyplot as plt

Read the image in grayscale format.

img = cv2.imread('parrot.jpg', cv2.IMREAD_GRAYSCALE)

# Display the images.
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.show()# Display the images.
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.show()

# Display the images
plt.hist(img.ravel(),256,range = [0, 256]);
plt.title('Original Image')
plt.show()

# Equalize histogram
img_eq = cv2.equalizeHist(img)# Equalize histogram
img_eq = cv2.equalizeHist(img)

# Display the images.
plt.hist(img_eq.ravel(), 256, range = [0, 256])
plt.title('Equalized Histogram')# Display the images.
plt.hist(img_eq.ravel(), 256, range = [0, 256])
plt.title('Equalized Histogram')

# Display the images.
plt.imshow(img_eq, cmap='gray')
plt.title('Original Image')
plt.show()

Histogram Equalization for Color Images
WORKFLOW
Tranform the image to HSV colorspace.
Perform histogram equalization only on the V channel.
Transform the image back to RGB colorspace.

# Read the color image.
img = cv2.imread('parrot.jpg', cv2.IMREAD_COLOR)

# Convert to HSV.
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)

# Perform histogram equalization only on the V channel, for value intensity.
img_hsv[:,:,2] = cv2.equalizeHist(img_hsv[:, :, 2])

# Convert back to BGR format.
img_eq = cv2.cvtColor(img_hsv, cv2.COLOR_HSV2BGR)

plt.imshow(img_eq[:,:,::-1]); plt.title('Equalized Image');plt.show()

plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized');plt.show()

# Display the images.
plt.figure(figsize = (20,10))
plt.subplot(221); plt.imshow(img[:, :, ::-1]); plt.title('Original Color Image')
plt.subplot(222); plt.imshow(img_eq[:, :, ::-1]); plt.title('Equalized Image')
plt.subplot(223); plt.hist(img.ravel(),256,range = [0, 256]); plt.title('Original Image')
plt.subplot(224); plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized');plt.show()

# Display the histograms.
plt.figure(figsize = [15,4])
plt.subplot(121); plt.hist(img.ravel(),256,range = [0, 256]); plt.title('Original Image')
plt.subplot(122); plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized')



```
## Output:
### Input Grayscale Image and Color Image

<img width="552" height="396" alt="download" src="https://github.com/user-attachments/assets/18249fa8-0451-49dd-9264-1975ba2e7eea" />


<img width="552" height="396" alt="download" src="https://github.com/user-attachments/assets/0b092074-efba-4ad8-b0a8-2c74718e14af" />


### Histogram of Grayscale Image and any channel of Color Image

<img width="578" height="435" alt="download" src="https://github.com/user-attachments/assets/100cb6db-2772-4cbf-9942-c660ae07f6bc" />

<img width="578" height="435" alt="download" src="https://github.com/user-attachments/assets/60404b8f-2611-481c-9e10-78fd9c4bf219" />


### Histogram Equalization of Grayscale Image.

<img width="578" height="435" alt="download" src="https://github.com/user-attachments/assets/103cf7c3-597b-497a-a3a3-064f4b8ac67e" />

<img width="552" height="396" alt="download" src="https://github.com/user-attachments/assets/28bdd60f-9352-4ff6-90c1-07967ca53616" />

<img width="1632" height="836" alt="download" src="https://github.com/user-attachments/assets/f47d963e-5d42-407e-a563-7497879fb5ac" />

<img width="1244" height="374" alt="download" src="https://github.com/user-attachments/assets/0f2bb724-d6f8-40af-bcf6-e172a6484261" />




## Result: 
Thus the histogram for finding the frequency of pixels in an image with pixel values ranging from 0 to 255 is obtained. Also,histogram equalization is done for the gray scale image using OpenCV.
