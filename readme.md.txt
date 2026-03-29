# MNIST Multi-Layer Perceptron from Scratch
**Author:** Ashhad  
**Roll No:** 24I-0129  
**University:** FAST NUCES  
**Course:** Multivariable Calculus / Artificial Intelligence  

## 📌 Project Overview
This project involves the complete implementation of a 3-layer Multi-Layer Perceptron (MLP) for handwritten digit recognition using the MNIST dataset. Unlike modern implementations that use high-level libraries, this project is built entirely from scratch using **NumPy** to understand the mathematical foundations of backpropagation and optimization.

## 🏗️ Network Architecture
- **Input Layer:** 784 neurons (28x28 pixel images)
- **Hidden Layer 1:** 128 neurons (Sigmoid activation)
- **Hidden Layer 2:** 64 neurons (Sigmoid activation)
- **Output Layer:** 10 neurons (One-hot encoded digits 0-9)
- **Loss Function:** Mean Squared Error (MSE)

## 🚀 Optimization Techniques
The project compares different gradient descent variants to observe convergence speeds:
1. **Stochastic Gradient Descent (SGD)**
2. **Momentum-based GD**
3. **Nesterov Accelerated Gradient (NAG)** - *Final model choice*

## 📊 Results
- **Training Epochs:** 20
- **Learning Rate:** 0.1
- **Final Test Accuracy:** [INSERT YOUR ACCURACY]% 

### Training Loss Curve
The model showed consistent convergence, with the MSE loss dropping significantly over 20 epochs.

## 📁 Repository Structure
- `src/`: Contains the Jupyter Notebook (`.ipynb`) with the full implementation.
- `data/`: Contains the `mnist.npz` dataset file.
- `report/`: Contains the final formal report (`MVC_Report_24I_0129.pdf`) formatted in Springer LNCS style, including 28 pages of manual mathematical derivations.

## 🛠️ Requirements
- Python 3.x
- NumPy
- Matplotlib (for visualization)