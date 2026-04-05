# AI-Powered-Image-Steganography-using-Deep-CNN 
# Dataset link: [(ImageNet + Binary CIFAR(For Watermarking Networks)](https://www.kaggle.com/datasets/sameer89/imagenet-binary-cifarfor-watermarking-networks)
## 📌 Project Overview

This project presents an advanced **Deep Learning-based Image Steganography system** designed to securely hide a secret image (watermark/mark) inside a cover image. Unlike traditional methods such as Least Significant Bit (LSB), this approach leverages a **Convolutional Encoder-Decoder architecture** to automatically learn optimal data hiding strategies.

The primary objective of this system is to achieve:

* **High Imperceptibility** (hidden data should not be visible)
* **Accurate Extraction** (hidden data should be recoverable with high precision)

The model is trained end-to-end, allowing it to intelligently embed and extract hidden information without manual intervention.

---

## 🧠 Technical Methodology

### 🔹 Model Architecture

The system is composed of two main neural networks:

**1. Encoder (Hiding Network)**

* Takes a **6-channel input** (3-channel Cover Image + 3-channel Mark Image)
* Learns to embed the secret image into the cover image
* Produces a visually similar **Stego Image**

**2. Decoder (Reveal Network)**

* Takes the Stego Image as input
* Extracts and reconstructs the hidden secret image
* Ensures high recovery accuracy

---

### 🔹 Data Pipeline

* **Cover Images:** ImageNet Dataset
* **Secret Images (Mark):** Binary CIFAR Dataset
* All images are resized to **128 × 128 pixels**
* Data is processed in batches for efficient GPU training

---

### 🔹 Optimization Strategy

A **Weighted Mean Squared Error (MSE) Loss Function** is used to balance two critical objectives:

* Maintain visual similarity between Cover and Stego images
* Accurately reconstruct the hidden Mark image

A higher weight (**50×**) is assigned to the cover image loss to prioritize invisibility and prevent visual distortion.

---

## 📊 Key Performance Metrics

The model performance is evaluated using standard image quality and classification metrics:

* **PSNR (Peak Signal-to-Noise Ratio):** 27.83 dB
  → Indicates high-quality stego images with minimal distortion

* **SSIM (Structural Similarity Index):** 0.9010
  → Shows that 90% of the structural information is preserved

* **Pixel Accuracy (Extraction):** 98%
  → High accuracy in recovering hidden data

* **AUC-ROC Score:** 1.00
  → Demonstrates near-perfect classification performance during extraction

---

## 🚀 Core Features

* **End-to-End Learning**
  Automatically learns optimal embedding and extraction without manual rules

* **Deep CNN-Based Steganography**
  Uses convolutional layers to capture complex patterns and features

* **High Imperceptibility**
  Stego images are visually indistinguishable from original cover images

* **Robust Extraction**
  Accurately recovers hidden binary patterns from encoded images

* **Custom Inference Pipeline**
  Supports embedding and extracting data from new image pairs

## 🎯 Conclusion

This project demonstrates the effectiveness of Deep Learning in modern steganography. By replacing traditional rule-based approaches with neural networks, the system achieves a powerful balance between **security, invisibility, and accuracy**, making it suitable for real-world secure communication applications.

---
