# CIFAR-10 Image Classifier (TensorFlow)

A simple Convolutional Neural Network (CNN) built with **TensorFlow/Keras** to classify images from the **CIFAR-10 dataset**.  
This project demonstrates loading image data, building a CNN, training the model, evaluating accuracy, and saving the trained model.

---

## 📂 Project Overview

This notebook trains a CNN on the CIFAR-10 dataset, which contains **60,000 color images (32×32 px)** across 10 classes:

- airplane  
- automobile  
- bird  
- cat  
- deer  
- dog  
- frog  
- horse  
- ship  
- truck  

The model is trained using TensorFlow’s high-level Keras API.

---

## 🧠 Features

- Load and preprocess the CIFAR-10 dataset  
- Build a CNN using `Conv2D`, `MaxPooling2D`, and dense layers  
- Train using the Adam optimizer  
- Evaluate test accuracy  
- Save and reload model using `.h5`

---

## 📦 Requirements

Install required libraries:

```bash
pip install tensorflow matplotlib
