# 📌 Traffic Signs Recognition

> A deep learning computer vision system that classifies 43 different types of traffic signs using convolutional neural networks for autonomous driving and traffic management applications.

---

## ✨ Features

- Recognizes 43 different traffic sign categories with high accuracy
- Deep convolutional neural network with batch normalization and dropout for robust performance
- Automatic resizing to 48x48 pixels with normalization for consistent input format
- Save and load trained models for deployment and future use
- Optimized architecture suitable for real-time traffic sign detection systems

---

## 🛠 Tech Stack

- **Languages:** Python
- **Frameworks/Libraries:** TensorFlow/Keras, OpenCV (cv2), NumPy, scikit-learn  
- **Tools:** Git, VS Code

---

## 🧠 Neural Network Architecture

**Sophisticated CNN Design:**
- **Input Layer:** 48×48×3 RGB images
- **Convolutional Blocks:** 
  - 2×32 filters → BatchNorm → MaxPool
  - 2×64 filters → BatchNorm → MaxPool → Dropout(0.3)
  - 2×128 filters → BatchNorm → GlobalAvgPool
- **Dense Layers:** 256 units → Dropout(0.5) → 43 output classes
- **Activation:** ReLU for hidden layers, Softmax for classification

---

## 📊 Training Configuration

- **Image Size:** 48×48 pixels
- **Categories:** 43 traffic sign classes
- **Train/Test Split:** 60/40
- **Epochs:** 10 (configurable)
- **Optimizer:** Adam
- **Loss Function:** Categorical Crossentropy
