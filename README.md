Student Grade Prediction using MLP (PyTorch)

## 📌 Problem Description
This project aims to predict students' final grade (G3) using a Multilayer Perceptron (MLP) neural network.  
The model is trained on academic and social features from the Student Performance dataset.

The task is formulated as a regression problem since the target variable (G3) is continuous.

---


 
 
 
 Dataset
The dataset used in this project is the Student Performance dataset.

🔗 Dataset Link:  
https://archive.ics.uci.edu/ml/datasets/student+performance

It contains information about students' academic performance, family background, and social factors.

---

 Data Preprocessing
The following preprocessing steps were applied:

- Handling categorical variables using One-Hot Encoding
- Feature scaling using StandardScaler
- Splitting dataset into:
  - Training set (60%)
  - Validation set (20%)
  - Test set (20%)

---

 Model Architecture
A Multilayer Perceptron (MLP) was implemented using PyTorch:

- Input Layer: based on number of features
- Hidden Layer 1: 64 neurons + ReLU + BatchNorm + Dropout
- Hidden Layer 2: 32 neurons + ReLU + BatchNorm + Dropout
- Output Layer: 1 neuron (Regression output)

---

 Training Setup
- Loss Function: Mean Squared Error (MSELoss)
- Optimizer: Adam
- Learning Rate: 0.001
- Scheduler: StepLR
- Early Stopping used to prevent overfitting

---


Since this is a regression task, the following metrics were used:

- Mean Squared Error (MSE)
- R² Score

Test evaluation was performed on unseen data.

---

 Results

| Experiment | Learning Rate | Architecture | Validation Loss          | R² Score |
|------------|--------------|--------------|---------------------------|
| Baseline   | 0.001        | 64 → 32      | Val Loss: 134.2104        | Train R2:-11.5243    |
| Experiment 2 | 0.0001     | 128 → 64 → 32 | XX.XVal Loss: 60.9105    | Train R2: -3.6285    |

*(Replace XX values with your actual results)*

---



