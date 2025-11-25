
---

# Delivery Time Prediction (PyTorch)

This project predicts delivery times using a PyTorch regression model. It includes data preprocessing, feature engineering, model training, and performance evaluation.

## 📌 Features

* End-to-end delivery time prediction workflow
* PyTorch model for regression
* Preprocessed dataset (`data_with_features.csv`)
* Utility functions in `helper_utils.py` for cleaner code
* Jupyter Notebook for training and analysis

## 🛠️ Setup Instructions

1. Clone the repository:

   ```bash
   git clone https://github.com/LakshithaSenavirathna/Delivery_Time_Prediction_pytorch.git
   ```
2. Install the required Python libraries manually:

   ```bash
   pip install torch pandas numpy matplotlib scikit-learn
   ```
3. Open and run the notebook:

   ```
   Delivery_Time_Prediction.ipynb
   ```

## 📂 Project Structure

```
Delivery_Time_Prediction_pytorch/
├── Delivery_Time_Prediction.ipynb   # Main training notebook
├── data_with_features.csv           # Dataset with features
├── helper_utils.py                  # Helper functions for visualizing/preprocessing/models
├── README.md                        # Project documentation
```

## 🎯 What the Model Does

* Loads and processes numerical + categorical features
* Trains a neural network regression model in PyTorch
* Evaluates model accuracy using standard metrics
* Produces prediction plots and visual summaries

---
