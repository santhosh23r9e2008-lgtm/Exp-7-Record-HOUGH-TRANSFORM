# Exp-7-Record-HOUGH-TRANSFORM

## Name : SANTHOSH G
## Reg No : 212225100044

##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.


##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm & Explanation

---

###  Step 1: Import Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

---

###  Step 2: Read the Image

```python
# Step 2: Load the image using imread() from cv2 module
image = cv2.imread('image1.jpeg')  # Replace 'image.jpg' with your image path

```

---

###  Step 3: Convert to Grayscale

```python
# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')

plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
```

---

###  Step 4: Display Images

```python
# Step 4: Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150

# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
```

---

###  Step 5: Thresholding

```python
# Step 5: Using the HoughLinesP(), detect line coordinates for every point in the image
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)

```

---

###  Step 6: Region of Interest (ROI)

```python
# Step 6: Using a for loop, draw the lines on the original image using the detected coordinates
# The lines variable contains the endpoints of the detected lines

for line in lines:
    x1, y1, x2, y2 = line.reshape(4)  # Unpacking the line coordinates
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)  # Draw green lines with thickness of 2

# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')

```


##  Expected Output

* Original image
  
  <img width="505" height="274" alt="image" src="https://github.com/user-attachments/assets/fa7b2d75-5d9c-48b7-bd79-4071326a3e99" />

* Grayscale image
   
    <img width="462" height="276" alt="image" src="https://github.com/user-attachments/assets/88f6d428-6da4-4df1-be42-d605f9941cb7" />

* Canny Edge Detector

     <img width="398" height="278" alt="image" src="https://github.com/user-attachments/assets/b5e5507a-ab3a-42df-b97c-a45b16ff0c37" />

* Result of Hough Transform

   <img width="409" height="268" alt="image" src="https://github.com/user-attachments/assets/e455d41a-c860-436c-b1a6-195779138769" />

## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.
