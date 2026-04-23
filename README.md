# Explainable AI for Histopathology Classification

This repository features a deep learning framework designed for the classification of breast cancer histopathology images. By utilizing a **CNN-Vision Transformer (ViT) Hybrid Model**, the project aims to combine the local feature extraction strengths of CNNs with the global context capabilities of Transformers.

---

## 🚀 Key Features
* **Hybrid CNN-ViT Architecture:** A dual-stream approach to capture both micro-scale textures and macro-scale structural patterns.
* **Multi-Magnification Support:** Optimized for the **BreakHis** dataset across all four optical scales ($40\times, 100\times, 200\times, 400\times$).
* **Cross-Magnification Testing:** Robust evaluation of model generalization by testing across different zoom levels.
* **Explainable AI (XAI):** (In Progress) Implementation of Grad-CAM and Fusion Integrated Gradients (IG) for clinical interpretability.

---

## 📊 Dataset
The project utilizes the **Breast Cancer Histopathological Database (BreakHis)**.
- **Images:** 7,909 microscopic biopsy images.
- **Classes:** 2 (Benign and Malignant).
- **Subtypes:** Adenosis, Fibroadenoma, Phyllodes Tumor, and Tubular Adenoma (Benign); Carcinoma (Malignant).
- **Format:** RGB, 3-channel images.

---

## 🛠️ Methodology

### 1. Hybrid Model Design
The architecture leverages a convolutional backbone to process localized pixel data, which is then fed into a Transformer encoder. This allows the model to "attend" to distant relevant patches in the tissue sample, mimicking the way a pathologist scans a slide.

### 2. Cross-Magnification Evaluation
We perform rigorous testing to ensure the model remains accurate regardless of the magnification used during the biopsy. This validates that the learned features are scale-invariant.

### 3. XAI Integration (Planned)
To ensure the model is a "Transparent Box":
- **Grad-CAM:** Generating heatmaps to show which regions of the tissue led to a "Malignant" prediction.
- **Fusion IG:** Combining attribution maps to provide a higher-resolution understanding of feature importance.

---

## 📈 Project Status

- [x] **Data Preprocessing:** Normalization and augmentation of BreakHis data.
- [x] **Model Development:** Successful training of CNN-ViT Hybrid.
- [x] **Evaluation:** Completed Cross-Magnification testing.
- [ ] **XAI Module:** Implementing Grad-CAM.
- [ ] **XAI Module:** Integrating Fusion IG.

---
