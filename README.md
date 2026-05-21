# Fashion MNIST Classification - MLP with PyTorch

A neural network that classifies grayscale images of clothing items 
from the Fashion MNIST dataset using a Multilayer Perceptron built 
in PyTorch.

## Task

Classify 28x28 pixel images into one of 10 clothing categories:
T-shirt, Trouser, Pullover, Dress, Coat, Sandal, Shirt, Sneaker, 
Bag, and Ankle boot.

## Results

- Test Accuracy: 88.24%
- Precision: 88.32%
- Recall: 88.24%
- F1-score: 88.16%

## Model

Three fully connected layers with ReLU activation. Trained with the 
Adam optimiser at a learning rate of 0.001 over 10 epochs.

## Hyperparameter Tuning

Learning rate was tested at 0.0001, 0.001, and 0.01. The value 0.001 
gave the best result — lower rates converged too slowly and higher 
rates overshot.

## Requirements

- Python 3.x
- torch, torchvision, scikit-learn, numpy
