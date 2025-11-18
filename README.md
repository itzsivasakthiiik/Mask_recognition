# Mask Recognition Project
📌 Overview

This project focuses on automated mask detection using deep learning and computer vision techniques. The system identifies whether a person is wearing a mask, not wearing one, or wearing it incorrectly. It can be used in surveillance systems, public safety monitoring, and access-control applications.

🎯 Project Goals

Detect face masks in real-time.

Classify mask usage into categories:

Mask On

Mask Off

Incorrect Mask Usage (optional)

Build a lightweight and efficient model suitable for deployment.

Build a lightweight and efficient model suitable for deployment.

🧠 Technologies Used

Python

TensorFlow / Keras

OpenCV

NumPy & Pandas

Matplotlib / Seaborn (for visualization)

🏗️ How It Works

Image Preprocessing

Images are resized (e.g., 224×224).

Normalized pixel values.

Data augmentation applied.

Model Training

A pre-trained CNN like MobileNetV2 is used for transfer learning.

Output layer predicts mask usage class.

Real-Time Detection

Face detection using OpenCV’s Haar Cascades or DNN face detector.

Mask classifier predicts mask status.

Bounding boxes drawn with labels.

▶️ Run the Project
1. Install Dependencies
pip install tensorflow opencv-python numpy pandas matplotlib
2. Train the Model
python training/train_mask_detector.py
3. Run Real-Time Mask Detection
python detection/detect_mask_video.py
