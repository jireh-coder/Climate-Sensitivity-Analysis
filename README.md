CLIMATE RISK AND HEALTH PREDICTION
Climate Sensitivity Data Science project

About the Project

This project is about exploring climate sensitivity data using Python and building machine learning models to make predictions from the data.

I worked on understanding the dataset, cleaning it, creating visualisations, identifying patterns and testing different machine learning models.

Dataset

The dataset contains 3,146 records and 13 original columns. It includes information such as age, gender, location, temperature, precipitation and climate sensitivity.

I also created a new column called temperature_range using the maximum and minimum temperature values.

Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Google Colab

What I Did

* Checked the dataset and its column types.
* Checked for missing values and duplicates.
* Cleaned text columns and converted the date column to datetime.
* Created charts to understand the data.
* Looked at patterns in age, gender, location and temperature.
* Created a new feature called temperature_range.
* Prepared the data for machine learning.
* Trained and tested Logistic Regression and Random Forest models.
* Used GridSearchCV to tune the Random Forest model.
* Compared the models using accuracy, precision, recall and F1-score.

Model Results

Model	Accuracy	F1-score
Logistic Regression	73.65%	81.47%
Random Forest	69.84%	78.31%
Optimised Random Forest	71.11%	79.96%

Logistic Regression gave the best overall results based on accuracy and F1-score.

What I Found

Age was the most important feature in the Random Forest model, followed by precipitation and temperature-related features.

The models were also better at identifying climate-sensitive records than non-climate-sensitive records.

These results show patterns in the dataset, but they do not prove that climate conditions caused the outcomes.

Project Notebook

The full code, analysis, charts and model results can be found in Climate_Sensitivity_Analysis.ipynb.
GROUP 134 PROJECT

Author: Felix Jireh Favour 
Contributor: Salam Qulzum Omodolapo

