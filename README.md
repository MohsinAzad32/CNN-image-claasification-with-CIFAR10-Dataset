# 🖼️ CNN Image Classification on CIFAR-10

A convolutional neural network (CNN) built with PyTorch to classify images from the CIFAR-10 dataset. This is a practice project for learning deep learning fundamentals and CNN architecture design.

---

## 📌 Project Overview

This project implements a multi-layer CNN from scratch using PyTorch to classify images into 10 categories. The model is trained and evaluated on the CIFAR-10 benchmark dataset.

**Achieved Accuracy: ~74.4% on the test set**

---

## 📂 Dataset

**CIFAR-10** consists of 60,000 color images (32×32 pixels) across 10 classes:

| Label | Class      |
|-------|------------|
| 0     | Airplane   |
| 1     | Automobile |
| 2     | Bird       |
| 3     | Cat        |
| 4     | Deer       |
| 5     | Dog        |
| 6     | Frog       |
| 7     | Horse      |
| 8     | Ship       |
| 9     | Truck      |

- **Training samples:** 50,000  
- **Test samples:** 10,000  

---

## 🧠 Model Architecture

```
Input (3 × 32 × 32)
        │
        ▼
Conv2d(3 → 32, 3×3) + ReLU + MaxPool(2×2)   →  32 × 16 × 16
        │
        ▼
Conv2d(32 → 64, 3×3) + ReLU + MaxPool(2×2)  →  64 × 8 × 8
        │
        ▼
Conv2d(64 → 128, 3×3) + ReLU + MaxPool(2×2) →  128 × 4 × 4
        │
        ▼
Flatten  →  2048
        │
        ▼
Linear(2048 → 256) + ReLU
        │
        ▼
Linear(256 → 10)
        │
        ▼
Output (10 classes)
```

---

## ⚙️ Training Details

| Hyperparameter   | Value              |
|------------------|--------------------|
| Optimizer        | Adam               |
| Loss Function    | CrossEntropyLoss   |
| Epochs           | 10                 |
| Batch Size       | 64                 |
| Normalization    | Mean=0.5, Std=0.5  |

---

## 🚀 Getting Started

### Prerequisites

```bash
pip install torch torchvision
```

### Run the Notebook

1. Clone the repository:
```bash
[git clone https://github.com/your-username/cnn-cifar10.git](https://github.com/MohsinAzad32/CNN-image-claasification-with-CIFAR10-Dataset.git)
cd cnn-cifar10
```

2. Open the notebook:
```bash
jupyter notebook CNN_for_image_classification.ipynb
```

> Alternatively, open directly in [Google Colab](https://colab.research.google.com/).

The CIFAR-10 dataset will be **automatically downloaded** when you run the data loading cell.

---

## 📊 Results

| Metric         | Value   |
|----------------|---------|
| Test Accuracy  | ~74.4%  |

---

## 🛠️ Tech Stack

- **Python 3**
- **PyTorch**
- **Torchvision**
- **Google Colab**

---

## 📁 Project Structure

```
cnn-cifar10/
│
├── CNN_for_image_classification.ipynb   # Main notebook
├── README.md                            # Project documentation
└── data/                                # CIFAR-10 dataset (auto-downloaded)
```

---

## 🎯 Purpose

This is a **minor practice project** built to strengthen understanding of:
- CNN architecture design (Conv → ReLU → Pooling blocks)
- Training loops in PyTorch
- Image preprocessing and normalization
- Model evaluation on a benchmark dataset

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).
