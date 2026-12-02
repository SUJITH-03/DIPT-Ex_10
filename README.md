# Ex.No:10-IMPLEMENTATION OF OPENING AND CLOSING

## Aim :
To implement morphological operations such as Opening and Closing on an image using OpenCV and Python.

### Developed By : SUJITH A
### Register Number : 212224230278

## Procedure :
* Import the required libraries: OpenCV, NumPy, and Matplotlib.
* Create a blank image of size 500 × 500 pixels.
* Add text to the image using the cv2.putText() function.
* Create a 3 × 3 kernel using NumPy.
* Display the input image using Matplotlib.
* Perform the Opening operation using cv2.MORPH_OPEN (erosion followed by dilation).
* Display the resulting image.
* Perform the Closing operation using cv2.MORPH_CLOSE (dilation followed by erosion).
* Display the final output image.

## Program :
```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Create a blank image
image = np.zeros((500, 500, 3), dtype=np.uint8)
# Add text on the image using cv2.putText
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(image, 'SUJITH A', (150, 250), font, 1, (255, 255, 255), 2, cv2.LINE_AA)
# Create a simple square kernel (3x3)
kernel = np.ones((3, 3), np.uint8)
# Display the input image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB for displaying
plt.title("Input Image with Text")
plt.axis('on')

# Opening is erosion followed by dilation
opened_image = cv2.morphologyEx(image, cv2.MORPH_OPEN, kernel)
# Display the result of Opening
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Opening Operation")
plt.axis('on')
# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)# Closing is dilation followed by erosion
closed_image = cv2.morphologyEx(image, cv2.MORPH_CLOSE, kernel)plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))  # Convert BGR to RGB
plt.title("Closing Operation")
plt.axis('on')
```

## Ouput :

### Input image with Text
<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/51bca8f1-d787-4ab2-8fdf-abbe420f8ff3" />

### Opening Operation
<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/a376b9c1-1769-43ca-ac66-14100776e34f" />

### Closing Operation

<img width="389" height="410" alt="download" src="https://github.com/user-attachments/assets/2c7cd80a-6046-43fd-82f4-75c75524b83c" />

## Result :
Thus, the morphological operations Opening and Closing were successfully implemented using OpenCV and Python. The input image and the outputs of both operations were displayed successfully.
