# Digital Image Processing – Lab 1

## 📘 Course Information
**Course:** Digital Image Processing  
**Instructor:** Dr. Uzma Jamil  
**Lab:** Lab 1  
**Topic:** Uploading, Reading, and Displaying Images in Google Colab  

---

## 🎯 Objective

The objective of this lab was to understand the fundamentals of image handling using Python in Google Colab.  

This includes:
- Uploading images
- Reading images using OpenCV
- Displaying images using Matplotlib
- Understanding image properties
- Performing basic image transformations

---

## 🛠 Tools & Technologies Used

- Python
- OpenCV (cv2)
- Matplotlib
- Google Colab
- OS module

---

## 🧠 Concepts Covered

### 1️⃣ Uploading and Reading Images
Used Google Colab's file uploader to upload images and read them using OpenCV.

### 2️⃣ BGR to RGB Conversion
Since OpenCV reads images in BGR format, images were converted to RGB format for correct display in Matplotlib.

### 3️⃣ Displaying Images
Images were displayed using `matplotlib.pyplot`.

### 4️⃣ Handling Multiple Images (Dataset)
- Created a folder named `dataset`
- Uploaded multiple images
- Read and displayed each image using a loop

### 5️⃣ Image Properties
Extracted:
- Height
- Width
- Number of Channels
- Data Type

### 6️⃣ Grayscale Conversion
Converted colored images into grayscale using:
```python
cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
```

### 7️⃣ Image Resizing
Resized images using:
```python
cv2.resize()
```

### 8️⃣ Image Rotation
Rotated images using:
```python
cv2.rotate()
```

---

## 📊 Key Observations

- Image resizing significantly changes image clarity.
- Different colormaps (gray, hot, jet) affect image perception.
- Grayscale images contain only one channel.
- Image rotation changes orientation but may crop content depending on transformation.

---

## 📂 Repository Structure

```
Digital-Image-Processing-Lab1/
│
├── DIP_Lab1.ipynb
└── README.md
```

---

## 🚀 Learning Outcome

This lab helped build a foundational understanding of how digital images are represented and manipulated programmatically using Python and OpenCV.

It strengthened practical knowledge of image formats, channels, and transformations.

---

## 👩‍💻 Author

Yumna Arif  
BS Computer Science 
