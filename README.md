Handwritten Digit Recognition using MLP (MNIST)
Project Description

This project implements a Multi-Layer Perceptron (MLP) using PyTorch to classify handwritten digits from the MNIST dataset. Two activation functions were compared:

ReLU
Tanh

The model with the highest validation accuracy was selected and evaluated on the test set.

Dataset

MNIST Dataset
Dataset Source: TorchVision MNIST Dataset

Training Images: 60,000
Testing Images: 10,000
Image Size: 28 × 28 grayscale
Number of Classes: 10 (digits 0–9)

The training set was split into:

80% Training Set
20% Validation Set
Model Architecture
Input Layer:      784 neurons (28 × 28)
Hidden Layer 1:   256 neurons
BatchNorm1d
Activation (ReLU or Tanh)
Dropout (0.3)

Hidden Layer 2:   128 neurons
BatchNorm1d
Activation (ReLU or Tanh)
Dropout (0.3)

Output Layer:     10 neurons
Training Configuration
Loss Function: CrossEntropyLoss
Optimizer: Adam
Learning Rate: 0.001
Batch Size: 128
Epochs: 10
Device Used: CPU
Experiments
Model	Activation Function
Model A	ReLU
Model B	Tanh
Validation Results
ReLU
Epoch	Validation Accuracy
1	95.78%
5	97.52%
9	97.98%
10	97.95%
Tanh
Epoch	Validation Accuracy
1	93.28%
5	96.43%
9	96.83%
10	96.94%
Best Model

ReLU achieved the highest validation accuracy.

BEST MODEL: ReLU
Test Result
Test Accuracy: 0.9798

Final Test Accuracy: 97.98%

Conclusion

The ReLU activation function outperformed Tanh in this project.

Higher validation accuracy
Lower loss
Faster convergence

The final model achieved approximately 98% accuracy on the MNIST test set.

Visualizations

The project generates the following plots:

Training Loss Curve
Validation Loss Curve
Training Accuracy Curve
Validation Accuracy Curve
Technologies Used
Python
PyTorch
NumPy
Matplotlib
scikit-learn
How to Run

Install the required libraries:

pip install torch torchvision matplotlib numpy scikit-learn

Run the project:

python mnist_mlp_final.py
Author

Final Project for the Neural Networks Course.
