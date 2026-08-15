# Neural Network Implementation from Scratch — Iris Flower Classification

**Course:** Generative AI Lab
**Department:** CSE (AIML)
**Class:** T.Y. B.Tech
**Assignment:** Practice Lab Neural Network 1

**Student Name:** Amruta Sunil Kanase
**PRN Number:** 202401110042

---

## Objective

Implement a simple feedforward neural network **from scratch** in Python — without using any in-built deep learning libraries — covering the forward pass, backpropagation, and training via gradient descent.

## Dataset

- **Name:** Iris Flower Dataset
- **Samples:** 150, with 4 numerical input features (Sepal Length, Sepal Width, Petal Length, Petal Width)
- **Classes:** 3 (Iris Setosa, Iris Versicolor, Iris Virginica)
- **Preprocessing:** Features are standardized; data is split 80% training / 20% testing.
- **Task:** Multi-class classification — predict the Iris species from the 4 flower measurements.

## Model Architecture

| Layer  | Neurons | Activation |
|--------|---------|------------|
| Input  | 4       | —          |
| Hidden | 8       | Sigmoid    |
| Output | 3       | Softmax    |

The architecture flows **4 → 8 → 3**.

- **Forward Pass:** Weighted sums computed at the hidden layer, Sigmoid activation applied, passed to the output layer, weighted sum computed again, Softmax applied to produce class probabilities; the highest-probability class is the prediction.
- **Backpropagation:** Error between predicted and actual output is computed, gradients of the loss are calculated and propagated from the output layer back to the hidden layer (using the derivative of the Sigmoid function), and gradients for all weights/biases are used to update parameters.
- **Loss Function:** Cross-Entropy Loss — L = −(1/m) Σ y·log(ŷ), suited for multi-class classification.
- **Optimization:** Gradient Descent, learning rate **0.1**, trained for **1000 epochs**.

## Repository Contents

| File | Description |
|------|-------------|
| Jupyter notebook (`.ipynb`) | Data loading, preprocessing, from-scratch model implementation, training, evaluation, and visualizations |
| `README.md` | This file |
| Loss curve / confusion matrix images | Generated during training and evaluation |

## How to Run

1. Clone the repository and open the notebook in Jupyter.
2. Ensure the following packages are installed:
   ```bash
   pip install numpy matplotlib seaborn scikit-learn
   ```
3. Run all cells sequentially (**Kernel → Restart & Run All**).

## Results

| Metric | Value |
|--------|-------|
| Training Accuracy | *(fill in from notebook output)* |
| Testing Accuracy | *(fill in from notebook output)* |

## Declaration

I, **Amruta Kanase**, confirm that the work submitted in this assignment is my own and has been completed following academic integrity guidelines.

**GitHub Repository Link:** https://github.com/AmrutaKanse09/GenerativeAI-PracticeLab-Assignment1/tree/main
**Signature:** Amruta Sunil Kanase
