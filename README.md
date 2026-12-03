House Price Prediction Using Machine Learning
About the Project
This project is about predicting house prices using Machine Learning. I used Linear Regression to train a model that predicts the estimated price of a house based on details such as bedrooms, bathrooms, living area, location, and other property features.

I also built a simple web application using Flask where users can enter the house details and get a predicted price.

Technologies Used
Python
Pandas
NumPy
Scikit-learn
Flask
HTML and CSS
Pickle
Features Used
The model takes the following 14 inputs:

Bedrooms
Bathrooms
Living Area (sqft)
Lot Area (sqft)
Floors
Waterfront
View
Condition
Area Above Ground (sqft)
Basement Area (sqft)
Year Built
Year Renovated
City
Country
How I Built It
Here is the process I followed while building this project:

Loaded the housing dataset using Pandas.
Explored the data to understand the available columns and values.
Prepared the data for training.
Converted city and country names into numerical values.
Separated the input features and target price.
Split the dataset into training and testing data.
Trained a Linear Regression model using Scikit-learn.
Saved the trained model using Pickle.
Created a Flask application to connect the model with the website.
Designed an HTML page to collect house details and display the predicted price.
Project Structure
House-Price-Prediction/
│
├── app.py
├── House_prediciton.pkl
├── templates/
│   └── index.html
├── README.md
└── requirements.txt
How to Run
1. Clone the repository

git clone YOUR_GITHUB_REPOSITORY_URL
2. Open the project folder

cd House-Price-Prediction
3. Install the required libraries

pip install -r requirements.txt
4. Run the application

python app.py
5. Open the application

Go to the following address in your browser:

http://127.0.0.1:5000/
Enter the required house details and click the prediction button to see the estimated house price.

What I Learned
While working on this project, I got practical experience with:

Working with a housing dataset using Pandas.
Handling categorical values and converting them into numbers.
Understanding how Linear Regression works.
Splitting data into training and testing sets.
Training and saving a Machine Learning model.
Using a trained model inside a Flask application.
Connecting a Python backend with an HTML page.
Future Improvements
Try other Machine Learning algorithms and compare their results.
Improve the model's prediction performance.
Add visualizations to understand the housing data.
Make the website more interactive and user-friendly.
If you find this project useful, feel free to explore the repository!# House-Price-Multi_Linear_Regression
