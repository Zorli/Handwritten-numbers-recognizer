# 🔢 Handwritten Digit Recognizer

A deep learning project focused on building, training, and deploying a neural network to classify handwritten digits (0–9) using the **MNIST dataset**. This project demonstrates an end-to-end machine learning pipeline, from raw pixel data to a real-world inference system.

## 🚀 Project Overview
This project addresses the foundational computer vision problem of identifying digits from pixel representations. It utilizes a **Multilayer Perceptron (MLP)** — a fully-connected feedforward neural network — to achieve high classification accuracy while maintaining fast training times and clear interpretability.

## 📊 Dataset
The project uses the **MNIST** (Modified National Institute of Standards and Technology) dataset:
* **Total Samples**: 70,000 images.
* **Training Set**: 60,000 images.
* **Test Set**: 10,000 images.
* **Input Format**: 28x28 grayscale images representing digits 0–9.

## 🏗️​ Architecture
The model is built using **TensorFlow/Keras** with the following layers:
1.  **Input Layer**: Flattens the 28x28 image into a 784-element vector.
2.  **Dense Layer (512 units)**: ReLU activation and Batch Normalization for stable gradient flow.
3.  **Dropout (0.2)**: Regularization to prevent overfitting.
4.  **Dense Layer (128 units)**: ReLU activation.
5.  **Output Layer (10 units)**: Softmax activation to provide class probabilities.

## 🔨​ Technical Features
* **Optimization**: Uses the **Adam** optimizer for efficient training.
* **Loss Function**: Sparse Categorical Cross-Entropy.
* **Regularization**: Implements **Dropout** and **Early Stopping** (patience=3) to ensure the model generalizes well to unseen data.
* **Data Pre-processing**: Normalizes pixel values from [0, 255] to [0, 1].

## 📈 Training & Performance
The model achieves near state-of-the-art performance for an MLP architecture:
* **Accuracy**: ~98.3% on the unseen test set.
* **Batch Size**: 64 images per mini-batch.
* **Epochs**: Up to 30 (monitored via Early Stopping).