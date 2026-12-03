# 🏡 House Price Prediction Using Machine Learning

A Machine Learning web application that predicts house prices based on property characteristics using **Multiple Linear Regression**. Built with Python and Flask, the application allows users to enter property details and receive an estimated house price.

## 📌 Project Overview

The objective of this project is to develop a machine learning model that estimates residential property prices based on various housing features.

The model is trained using a housing dataset and integrated into a Flask web application, providing a simple interface for users to enter property information and obtain predictions.

## ✨ Features

- Predicts estimated house prices using Multiple Linear Regression.
- Accepts 14 property-related input features.
- Handles numerical and categorical data.
- Converts city and country information into numerical values.
- Integrates a trained ML model with a Flask application.
- Provides a user-friendly web interface.
- Displays predicted house prices based on user inputs.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | Machine Learning |
| Flask | Web application framework |
| HTML & CSS | Frontend development |
| Pickle | Model serialization |

## 📊 Input Features

The model uses the following 14 input features:

1. Bedrooms
2. Bathrooms
3. Living Area (sqft)
4. Lot Area (sqft)
5. Floors
6. Waterfront
7. View
8. Condition
9. Area Above Ground (sqft)
10. Basement Area (sqft)
11. Year Built
12. Year Renovated
13. City
14. Country

**Target Variable:** House Price

## ⚙️ Machine Learning Workflow

The project follows these steps:

1. **Data Loading:** Loaded the housing dataset using Pandas.
2. **Data Exploration:** Examined dataset columns, values, and features.
3. **Data Preprocessing:** Prepared the dataset for machine learning.
4. **Categorical Encoding:** Converted city and country values into numerical representations.
5. **Feature Selection:** Separated independent variables and the target variable.
6. **Data Splitting:** Divided the dataset into training and testing sets.
7. **Model Training:** Trained a Multiple Linear Regression model using Scikit-learn.
8. **Model Saving:** Saved the trained model using Pickle.
9. **Web Integration:** Connected the trained model to a Flask application.
10. **Prediction:** Accepted user inputs and generated estimated house prices.

## 📁 Project Structure

```text
Mini_Project-1/
│
├── templates/
│   └── index.html
│
├── app.py
├── MLR_MODEL (1).pkl
├── requirements.txt
├── Procfile
└── README.md
```

## 🚀 Installation and Setup

Follow these instructions to run the project locally.

### 1. Clone the Repository

```bash
git clone https://github.com/dakshraj-coder/Mini_Project-1.git
```

### 2. Navigate to the Project Directory

```bash
cd Mini_Project-1
```

### 3. Create a Virtual Environment (Recommended)

```bash
python -m venv venv
```

Activate it:

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

### 5. Run the Application

```bash
python app.py
```

### 6. Open in Your Browser

Visit:

```text
http://127.0.0.1:5000/
```

Enter the required property details and submit the form to receive the estimated house price.

## 📚 What I Learned

Through this project, I gained practical experience in:

- Understanding and implementing Multiple Linear Regression.
- Working with housing datasets using Pandas and NumPy.
- Performing basic data preprocessing.
- Handling categorical variables.
- Splitting datasets into training and testing sets.
- Training and saving machine learning models.
- Integrating machine learning models with Flask.
- Connecting a Python backend with an HTML frontend.
- Building a basic end-to-end machine learning application.

## 🔮 Future Improvements

- Experiment with additional regression algorithms.
- Improve prediction performance through feature engineering.
- Perform hyperparameter tuning.
- Add data visualizations and exploratory data analysis.
- Evaluate the model using appropriate regression metrics.
- Improve the user interface and user experience.
