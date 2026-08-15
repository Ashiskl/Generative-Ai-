# Neural Network Implementation from Scratch — MNIST Digit Classification

**Course:** Generative AI Lab
**Department:** CSE (AIML)
**Class:** T.Y. Tech
**Assignment:** Practice Lab Neural Network 1

**Student Name:** Ashis Kumar Lenka
**PRN Number:** 202401110068
**Batch:** CSE-Aiml
**Date of Submission:** 15-August-2026


---

## Objective

Implement a simple feedforward neural network **from scratch** in Python — without using any in-built deep learning libraries (no TensorFlow, PyTorch, or Keras) — covering the forward pass, backpropagation, and training via gradient descent.

## Dataset

- **Name:** MNIST Handwritten Digits
- **Source:** Loaded via `sklearn.datasets.fetch_openml('mnist_784')`, which downloads the full dataset (70,000 images, 28×28 = 784 pixels each) from OpenML: https://www.openml.org/d/554
- **Offline fallback:** If no internet connection is available, the notebook automatically falls back to scikit-learn's built-in **Digits dataset** (`sklearn.datasets.load_digits`) — 1,797 images at 8×8 = 64 pixels each, covering the same 10 digit classes. No code changes are needed; the notebook detects which dataset loaded and adapts automatically.
- **Classes:** 10 (digits 0–9)
- **Task:** Multi-class classification — predict the digit shown in each image.

## Model Architecture

| Layer  | Neurons     | Activation |
|--------|-------------|------------|
| Input  | 784 (or 64 in offline mode) | — |
| Hidden | 128         | ReLU       |
| Output | 10          | Softmax    |

- **Loss Function:** Categorical Cross-Entropy
- **Optimization:** Mini-batch Gradient Descent (batch size 64, learning rate 0.5, 30 epochs)
- **Weight Initialization:** He initialization (suited for ReLU layers)

## Repository / Notebook Contents

| File | Description |
|------|-------------|
| `FirstName_LastName_GenerativeAILabAssignment.ipynb` | Main notebook: data loading, preprocessing, from-scratch model implementation, training, evaluation, and visualizations |
| `README.md` | This file |
| `sample_digits.png` | Sample images from the dataset |
| `loss_curve.png` | Training loss curve over epochs |
| `confusion_matrix.png` | Confusion matrix heatmap on the test set |
| `sample_predictions.png` | Sample test predictions (predicted vs. actual labels) |

## How to Run

1. Clone this repository / open the notebook in Jupyter:
   ```bash
   jupyter notebook FirstName_LastName_GenerativeAILabAssignment.ipynb
   ```
2. Ensure the following packages are installed:
   ```bash
   pip install numpy matplotlib seaborn scikit-learn
   ```
3. Run all cells sequentially (**Kernel → Restart & Run All**). The notebook will attempt to download full MNIST; if there is no internet access, it automatically uses the offline Digits dataset instead.

## Results

| Metric | Value |
|--------|-------|
| Training Accuracy | *(see notebook output)* |
| Testing Accuracy | *(see notebook output)* |

Detailed per-class Precision, Recall, and F1-score, along with the confusion matrix and loss curve, are available in the notebook and in the corresponding `.png` files.

## Declaration

I, **[Your Name]**, confirm that the work submitted in this assignment is my own and has been completed following academic integrity guidelines.

**GitHub Repository Link:** [Insert GitHub Link]
**Signature:** [Add Full Name]
