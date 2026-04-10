# Deepfake Identifier

## 📌 Overview
Deepfake Identifier is a deep learning-based system that detects and classifies faces in images and videos as real or fake using computer vision techniques. The project enables real-time deepfake detection through webcam input, making it a practical application of AI in media authentication.

---

## 🚀 Features
- Real-time deepfake detection using webcam
- Face detection using MediaPipe
- Preprocessing and extraction of facial regions
- Classification using a pretrained CNN model
- Bounding box visualization for detected faces
- Supports both images and video input

---

## 🛠️ Tech Stack
- Python
- TensorFlow / Keras
- OpenCV
- MediaPipe
- NumPy

---

## ⚙️ How It Works
1. Detects faces in input images or video frames using MediaPipe  
2. Extracts and preprocesses facial regions  
3. Passes processed data to a pretrained CNN model (`last_model.h5`)  
4. Classifies faces as **Real** or **Fake**  
5. Displays results with bounding boxes in real-time  

---

## ▶️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/HAGARWALJI/Deepfake-Identifier.git
