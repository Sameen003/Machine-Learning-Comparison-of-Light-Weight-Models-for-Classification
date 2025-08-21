# Machine-Learning-Comparison-of-Light-Weight-Models-for-Classification
Performance Comparison of NASNetMobile, EfficientNet-Lite, and MobileNetV2 in Tomato Leaf Disease Classification


# 🍅 Tomato Leaf Disease Classification using Lightweight CNNs  

This repository presents a **comparative analysis of NASNetMobile, EfficientNet-Lite, and MobileNetV2** for tomato leaf disease classification.  
The study leverages **transfer learning** on a publicly available Kaggle dataset containing **20,000+ labeled images across 11 classes** (10 diseases + healthy).  

---

## 📊 Project Overview
Tomato leaf diseases severely affect crop yield and quality. Early and accurate detection is essential for minimizing losses.  
Traditional methods rely on **manual inspection**, which is time-consuming and impractical for large-scale farming.  
This project explores **lightweight deep learning models** for automated, real-time detection that can run efficiently on **mobile and edge devices**.  

---

## 🚀 Models Used
- **NASNetMobile** – Neural Architecture Search optimized for mobile inference.  
- **MobileNetV2** – Inverted residual blocks with linear bottlenecks, optimized for speed.  
- **EfficientNet-Lite** – Scaled architecture providing the best trade-off between accuracy and efficiency.  

---

## 🛠️ Methodology
1. **Dataset** – Kaggle’s Tomato Leaves Dataset (20,000+ images, 11 classes).  
2. **Preprocessing** – Image resizing (224x224), normalization, augmentation (flip, rotation, zoom, shift).  
3. **Transfer Learning** – Pre-trained ImageNet weights, customized classification layers (GAP, Dense, Dropout, Softmax).  
4. **Training** – Adamax optimizer, categorical cross-entropy loss, 10 epochs.  
5. **Evaluation Metrics** – Accuracy, Precision, Recall, F1-score, AUC, Confusion Matrix.  

---

## 📦 Libraries & Tools Used
The project was built using **Python 3.x** and the following major libraries:

- **TensorFlow / Keras** → For model building, transfer learning, and training CNNs  
- **NumPy** → Numerical operations  
- **Pandas** → Data handling and preprocessing  
- **Matplotlib** → Visualization of accuracy/loss curves, confusion matrices  
- **Seaborn** → Heatmap visualization of classification reports  
- **Scikit-learn** → Evaluation metrics (precision, recall, F1-score, ROC, AUC)  
- **OpenCV / PIL** → Image preprocessing and augmentations  
- **Kaggle API** → Dataset retrieval  

---

## ⚙️ Installation & Setup
1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/tomato-leaf-disease-classification.git
   cd tomato-leaf-disease-classification
