# Weather Prediction

This project focuses on developing a supervised machine learning model to predict weather conditions using historical Seattle weather data collected between 2012 and 2015.
The dataset contains 1,461 observations, including precipitation, maximum temperature, minimum temperature and wind speed. The model classifies weather conditions into five categories: rain, sun, fog, drizzle and snow.
The project demonstrates an end-to-end machine learning workflow, including exploratory data analysis, data preprocessing, feature selection, label encoding, feature scaling, model training, hyperparameter optimisation and performance evaluation.
An XGBoost Classifier is implemented alongside Random Oversampling to address class imbalance and improve the identification of minority weather categories. GridSearchCV and five-fold stratified cross-validation are used to optimise model performance.

# Key Features 
•	Exploratory data analysis and data visualisation.
•	Missing value detection.
•	Feature selection and label encoding.
•	Feature scaling using MaxAbsScaler.
•	Handling imbalanced data using RandomOverSampler.
•	Multi-class classification using XGBoost.
•	Hyperparameter tuning using GridSearchCV.
•	Model evaluation using accuracy, balanced accuracy, precision, recall and F1-score.
•	Confusion matrix visualisation.
•	Comparison of original and improved model recall scores.

# Technologies Used
Python, Pandas, Matplotlib, Scikit-learn, XGBoost, Imbalanced-learn and Jupyter Notebook.
