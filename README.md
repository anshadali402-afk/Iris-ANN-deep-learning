# Iris Flower Classification using Artificial Neural Network (ANN)

## Project Overview

This project builds an Artificial Neural Network (ANN) using TensorFlow/Keras to classify Iris flowers into three species:

- Setosa
- Versicolor
- Virginica

The model is trained using the Iris dataset from Scikit-Learn and demonstrates the complete deep learning workflow, including data preprocessing, model training, evaluation, and prediction.

## Dataset

The Iris dataset contains 150 samples with 4 input features:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target Classes:

- 0 – Setosa
- 1 – Versicolor
- 2 – Virginica

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn
- TensorFlow / Keras
- Joblib

## Project Workflow

### 1. Import Required Libraries

Libraries for data manipulation, visualization, preprocessing, and deep learning are imported.

### 2. Load Dataset

The Iris dataset is loaded using Scikit-Learn and converted into a Pandas DataFrame.

### 3. Data Preprocessing

The following checks are performed:

- Missing value detection
- Duplicate value detection
- Dataset shape analysis
- Dataset information review

### 4. Feature and Target Separation

- Input Features (X)
- Target Variable (y)

### 5. Label Encoding and One-Hot Encoding

Target values are encoded and converted into categorical format for multiclass classification.

### 6. Feature Scaling

StandardScaler is used to normalize the input features.

### 7. Train-Test Split

Dataset is divided into:

- Training Data: 80%
- Testing Data: 20%

### 8. ANN Model Architecture

| Layer | Neurons | Activation |
|---------|----------|------------|
| Input Layer | 4 Features | - |
| Hidden Layer 1 | 10 | ReLU |
| Hidden Layer 2 | 8 | ReLU |
| Output Layer | 3 | Softmax |

### 9. Model Compilation

Configuration:

- Optimizer: Adam
- Loss Function: Categorical Crossentropy
- Metric: Accuracy

### 10. Model Training

Training Parameters:

- Epochs: 50
- Batch Size: 8
- Validation Split: 20%

### 11. Model Evaluation

The model is evaluated using:

- Test Loss
- Test Accuracy

### 12. Predictions

Predictions are generated for test samples and compared with actual class labels.

### 13. Performance Metrics

The following metrics are calculated:

- Accuracy Score
- Classification Report
- Confusion Matrix

### 14. Visualization

Training performance is visualized using:

- Training vs Validation Accuracy
- Training vs Validation Loss

## Results

The ANN model successfully classifies Iris flower species with high accuracy on the test dataset.

## How to Run

### Install Required Packages

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow joblib
Run the Notebook
jupyter notebook

Open:

iris ANN deep learning.ipynb

Run all cells sequentially.

Project Structure
├── iris ANN deep learning.ipynb
├── README.md
└── requirements.txt
Author

Anshad Kanniyan
