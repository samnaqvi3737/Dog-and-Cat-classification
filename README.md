# CNN-Based Image Classification: Feline & Canine Identification

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/Framework-TensorFlow/Keras-orange)](https://www.tensorflow.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This repository implements a high-performance **Convolutional Neural Network (CNN)** designed to solve the binary classification problem of identifying cats and dogs within images. By utilizing architectural optimizations such as **Batch Normalization** and **Dropout**, the model achieves high generalization accuracy on unseen data.

For a comprehensive breakdown of the methodology, please refer to the [Technical Report](Report.pdf).

---

## 🏗️ Model Architecture & Pipeline

The model follows a deep sequential architecture optimized for feature extraction and spatial hierarchy learning:

### 1. Feature Extraction (Convolutional Layers)
*   **Layer Stack:** 5 Convolutional layers using 3x3 filters.
*   **Filter Depths:** 32 → 64 → 96 → 96 → 64.
*   **Optimizations:** Integrated **Batch Normalization** after each convolution to accelerate training and stabilize learning.

### 2. Classification Head (Dense Layers)
*   **Fully Connected Stack:** 256 → 128 → 2 (Softmax/Sigmoid).
*   **Regularization:** Dropout layers (0.2 and 0.3) to prevent overfitting by reducing neuron co-dependency.

---

## 📊 Performance Analysis

The model was trained on a dataset of **18,000 images** with an 80/20 train-validation split.

### Training Metrics
| Metric | Value |
| :--- | :--- |
| **Epochs** | 15 |
| **Training Accuracy** | 97.59% |
| **Validation Accuracy** | 90.44% |
| **Training Loss** | 0.0638 |
| **Validation Loss** | 0.3255 |

### Evaluation
The model demonstrated robust performance on the `test1` dataset, yielding a prediction confidence interval between **97% and 99%** for standard input images.

---

## 📈 Visualizations

### Model Convergence
The following plots illustrate the accuracy and loss curves for both the 5,000-image and 18,000-image datasets, demonstrating the impact of data volume on model stability.

| Training Accuracy | Training Loss |
| :---: | :---: |
| ![Accuracy](./output/accuracy_18000images_15epochs.png) | ![Loss](./output/loss_18000images_15epochs.png) |

### Inference Samples
Below are representative predictions illustrating the model's ability to localize features and assign high-confidence class probabilities.

<p align="center">
  <img src="./output/cat_prediction1.PNG" width="45%" />
  <img src="./output/dog_prediction1.PNG" width="45%" />
</p>

> **📽️ Demo:** A video demonstration of the model's real-time prediction capabilities can be viewed [here](https://drive.google.com/file/d/1sFOQtDGLc8avs-w5c2NtjmG5i7AYdUk0/view?usp=sharing).

---

## 🚀 Getting Started

### Prerequisites
*   Python 3.8+
*   TensorFlow / Keras
*   NumPy / Matplotlib

### Setup & Dataset
1.  **Download the Data:** Obtain the [Input Dataset here](https://drive.google.com/file/d/19inwa0n1W4DZamjCOm5XAlztvqG_xkjP/view?usp=sharing).
2.  **Clone the Repository:**
    ```bash
    git clone https://github.com/samnaqvi3737/Dog-and-Cat-classification.git
    cd cnn-cat-dog-classifier
    ```

3.  **Install Dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

### Execution
To initiate the training and evaluation pipeline, navigate to the source directory and execute the main script:
```bash
cd Code/
python main.py
```

---

## 📄 License
This project is licensed under the MIT License - see the LICENSE file for details.