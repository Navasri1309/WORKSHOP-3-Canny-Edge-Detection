# WORKSHOP-3-Canny-Edge-Detection

### Name : NAVASRI B
### Reg No : 212225230196

## 1. Aim
To implement the Canny Edge Detection algorithm on a sample image using Python and OpenCV to identify the edges and boundaries of objects.

## 2. Technologies Used
- Python
- OpenCV
- NumPy
- Matplotlib

## 3. Algorithm / Procedure
1. Import the required libraries.
2. Read the input image.
3. Convert the image into grayscale.
4. Apply Gaussian Blur to remove noise.
5. Apply the Canny Edge Detection algorithm.
6. Display and save the detected edges.
7. Compare the results using different threshold values.

## 4. Python Code
```
import cv2
import matplotlib.pyplot as plt
```
```
img = cv2.imread('bush.jpeg',cv2.IMREAD_GRAYSCALE)
```
```
blurred =cv2.GaussianBlur(img, (5,5),0)
```
```
edges = cv2.Canny(blurred, 50, 150)
```
```
plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt.title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt.title('Detected Edges'), plt.axis('off')
plt.show()
```

## 5. Output
The output displays:

<img width="742" height="445" alt="image" src="https://github.com/user-attachments/assets/1e13b874-abca-4cda-b40a-37f9eddde42e" />

The Canny algorithm detects the boundaries of objects and displays the edges in white against a black background.


## 10. Conclusion
The Canny Edge Detection algorithm was successfully implemented using Python and OpenCV. It detects the edges and boundaries of objects effectively. Different threshold values affect the number of edges detected and the clarity of the output.
