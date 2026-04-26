# Capstone_Experiments_DeepLearning
Deep Learning Experiments (TensorFlow/Keras)

This repository contains three core deep learning experiments implemented using TensorFlow/Keras. The experiments demonstrate practical implementation of:

Feedforward Neural Networks (FNN)
Convolutional Neural Networks (CNN)
Long Short-Term Memory Networks (LSTM)

These notebooks focus on model building, preprocessing, training, evaluation, and visualization of performance metrics.

Project Structure
.
├── Experiment_1.ipynb   # FNN on Breast Cancer Dataset
├── Experiment_2.ipynb   # CNN on Fashion-MNIST Dataset
├── Experiment_3.ipynb   # LSTM for Time-Series Prediction
└── README.md
Experiment 1: Feedforward Neural Network (FNN)
Objective

Classify tumors as malignant or benign using a fully connected neural network.

Dataset
Breast Cancer Dataset (Scikit-learn)
Binary classification problem
Steps Performed
Dataset loading
Feature normalization using StandardScaler
Train-test split
Model creation using Dense layers
Dropout for regularization
Training and validation
Accuracy and loss visualization
Model Architecture
Dense (Hidden Layer)
Dropout
Dense (Output Layer – Sigmoid)
Output
Training accuracy graph
Validation accuracy graph
Loss vs Epoch visualization
Experiment 2: Convolutional Neural Network (CNN)
Objective

Classify grayscale fashion images into clothing categories using CNN.

Dataset

Fashion-MNIST Dataset

Contains:

60,000 training images
10,000 testing images
10 clothing classes
Steps Performed
Dataset normalization
Image reshaping
CNN model construction
MaxPooling for feature extraction
Dropout for overfitting control
Model training and evaluation
Performance visualization
Model Architecture
Conv2D
MaxPooling2D
Flatten
Dense
Dropout
Output Dense layer (Softmax)
Output
Accuracy vs Epoch graph
Loss vs Epoch graph
Classification performance
Experiment 3: LSTM for Time-Series Prediction
Objective

Predict sequential values from a generated sine wave dataset using LSTM.

Dataset

Synthetic sine wave time-series data

Used to demonstrate sequence learning capability of LSTM networks.

Steps Performed
Generate sine wave dataset
Prepare sequential input windows
Train-test split
LSTM model construction
EarlyStopping callback
Prediction visualization
Model Architecture
LSTM layer
Dropout
Dense output layer
Output
Predicted vs actual signal comparison
Model learning visualization
Technologies Used
Python
TensorFlow / Keras
NumPy
Matplotlib
Scikit-learn
Installation

Install dependencies before running notebooks:

pip install tensorflow numpy matplotlib scikit-learn
How to Run

Open Jupyter Notebook and execute:

jupyter notebook

Then run:

Experiment_1.ipynb
Experiment_2.ipynb
Experiment_3.ipynb

Run cells sequentially.

Learning Outcomes 🎯

After completing these experiments, you understand:

How FNN handles structured tabular data
How CNN extracts spatial image features
How LSTM models sequential time-series patterns
Model training workflow in TensorFlow/Keras
Accuracy and loss interpretation
