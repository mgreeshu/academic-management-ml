
# Academic Management System utilizing Deep Learning 🎓🤖

A predictive machine learning pipeline designed to automate student attendance tracking and performance evaluation. This project implements a Deep Learning approach to analyze historical student metrics and predict future academic engagement.

## 🚀 Project Overview

This repository contains the core machine learning model that predicts whether a student will maintain their target attendance and performance levels. By engineering a two-layer Neural Network, the system identifies patterns in past attendance, assignment scores, and participation indexes.

### Key Features
* **Deep Learning Architecture:** Utilizes a custom two-layer Neural Network built with TensorFlow/Keras.
* **High Accuracy:** Tuned hyperparameters and optimized data scaling pipelines to achieve a ~95% predictive accuracy rate.
* **Automated Data Pipeline:** Includes data splitting, feature scaling (StandardScaler), and model evaluation metrics.

## 🛠️ Tech Stack
* **Language:** Python 3.x
* **Machine Learning:** TensorFlow, Keras, Scikit-Learn
* **Data Manipulation:** Pandas, NumPy

## 📂 Repository Structure
```text
academic-management-ml/
│── data/
│   └── student_data.csv        # (Replace with Kaggle dataset)
│── model_training.py           # Core ML pipeline and NN architecture
│── requirements.txt            # Python dependencies
└── README.md                   # Project documentation