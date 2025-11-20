# **Face Mask Detection System**

A real-time face mask detection system built using **Deep Learning**, **OpenCV**, and **MobileNetV2**, capable of identifying whether a person is wearing a mask using webcam input or CCTV camera feeds. The system uses a CNN model trained on a publicly available dataset.

---

## 📌 **Features**

* Real-time detection using OpenCV
* Mask vs. No-Mask classification using a CNN (MobileNetV2 backbone)
* Works with webcam, CCTV, and video streams
* Lightweight model suitable for real-time usage
* Clean and modular Python code

---

## 📂 **Project Structure**

```
facemaskdetector.py      # Main inference script  
Face_detection.py        # Face detection helper module  
model.ipynb              # Jupyter notebook for model training  
README.md                # Project documentation  
```

---

## 🎯 **Problem Statement**

During the COVID-19 pandemic, wearing masks became essential for controlling virus transmission. This project aims to build a system that automatically detects whether a person is wearing a mask in real time using computer vision and deep learning.

---

## 🧠 **Dataset**

The dataset used for training was sourced from the **Kaggle Repository**.

It already contained:

* **Training images (masked & unmasked)**
* **Validation images**
* **Testing images**

These images were pre-organized, allowing direct use for CNN training.

---

## 🔧 **Technologies Used**

### **Programming & Libraries**

* Python
* TensorFlow & Keras
* OpenCV
* NumPy
* SciPy
* Pillow

### **Model Architecture**

* **MobileNetV2** (lightweight CNN for mobile and edge devices)

---

## 🏗️ **Implementation Overview**

### **1. Dataset Preparation**

* Kaggle dataset loaded and split into Training, Validation, and Testing sets.

### **2. Face Detection**

* Used **OpenCV’s Caffe model** (`deploy.prototxt` & `.caffemodel`)
* Extracted face regions from video frames.

### **3. Mask Classification**

* Trained a CNN based on **MobileNetV2**
* Optimized using **Adam optimizer**
* Achieved high accuracy on both masked and unmasked classes.

### **4. Real-Time Detection**

* WebCam -> Face Detection -> CNN Prediction -> Display label + accuracy
* Output box with color-coded labels:

  * **Green** = Mask
  * **Red** = No Mask

---

## 🚀 **How to Run the Project**

### **1. Install required libraries**

```sh
pip install tensorflow keras opencv-python imutils numpy pillow scipy
```

### **2. Run face mask detection**

```sh
python facemaskdetector.py
```

### **3. For training (optional)**

Open the notebook:

```
model.ipynb
```

---

## 📊 **Results**

The model achieved:

* **Very high accuracy (~99%)** in identifying masked/unmasked individuals
* Strong performance in real-time scenarios
* Reliable detection in varying lighting conditions

---

## 🔮 **Future Scope**

* Integrate with IoT devices for automated gate entry
* Deploy on embedded systems (Raspberry Pi, Jetson Nano)
* Add temperature detection for enhanced COVID-19 safety
* Use Reinforcement Learning for continuous improvement
* Implement face recognition + mask detection combined

---

## ⭐ **Advantages**

* Helps enforce mask-wearing in public spaces
* Useful for industries, offices, hospitals, and traffic monitoring
* Fast and lightweight
* Improves safety during outbreaks like COVID-19

---

## 📚 **References**

Sources cited in the original academic project, including:

* Research papers on face mask detection
* MobileNetV2 architecture references
* Kaggle dataset
  *(Full list available in the academic project report)*

---

