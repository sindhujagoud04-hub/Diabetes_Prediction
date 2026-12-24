# 🩺 Diabetes Prediction Using Machine Learning

## 📌 Project Overview
This project uses Machine Learning to predict whether a person is diabetic or non-diabetic based on medical information.

The model uses the **Support Vector Machine (SVM)** algorithm to classify patients into two categories:
- `0` – Non-Diabetic
- `1` – Diabetic

## 🎯 Objectives
- Analyze diabetes-related medical data.
- Perform data preprocessing and standardization.
- Train a Machine Learning classification model.
- Evaluate model performance using accuracy.
- Predict diabetes outcomes for new input data.

## 📂 Dataset
The project uses the Pima Indians Diabetes Dataset.

- Total records: 768
- Total columns: 9
- Input features: 8
- Target column: Outcome

### Input Features
1. Pregnancies
2. Glucose
3. BloodPressure
4. SkinThickness
5. Insulin
6. BMI
7. DiabetesPedigreeFunction
8. Age

## 🛠️ Technologies Used
- Python
- NumPy
- Pandas
- Scikit-learn
- Google Colab
- Jupyter Notebook

## ⚙️ Machine Learning Workflow
1. Import required libraries.
2. Load the diabetes dataset.
3. Perform data analysis.
4. Separate input features and output labels.
5. Split the dataset into training and testing sets.
6. Standardize the input features using StandardScaler.
7. Train the SVM classifier.
8. Evaluate the model using accuracy score.
9. Predict outcomes for new input data.

## 🤖 Algorithm Used
**Support Vector Machine (SVM)**

SVM is a supervised Machine Learning algorithm used for classification. It identifies a decision boundary that separates different classes.

## 📊 Model Evaluation
The model is evaluated using:
- Training Accuracy
- Testing Accuracy

## 🔮 Prediction
The trained model accepts eight medical input values and predicts:

- 0 – The person is predicted as Non-Diabetic.
- 1 – The person is predicted as Diabetic.

## 🚀 How to Run the Project

1. Clone this repository:
   ```bash
   git clone YOUR_GITHUB_REPOSITORY_URL
   ```

2. Install the required libraries:
   ```bash
   pip install numpy pandas scikit-learn
   ```

3. Open the notebook using Google Colab or Jupyter Notebook.

4. Upload `diabetes.csv` to the appropriate location.

5. Run all notebook cells.

## 📁 Project Structure

```text
Diabetes_Prediction/
│
├── Diabetes Prediction.ipynb
├── diabetes.csv
└── README.md
```

## ⚠️ Disclaimer
This project is developed for educational purposes only. Its predictions are not a substitute for professional medical diagnosis or advice.

