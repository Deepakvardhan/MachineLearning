Student Performance Prediction 🎓
Multiple Linear Regression Analysis


This project aims to predict a student's Exam Score based on 19 different academic, socioeconomic, and personal factors.
By leveraging Multiple Linear Regression, the model identifies the most influential variables that contribute to 
student success, providing a data-driven approach to educational outcomes.

Model Performance
The model was evaluated using standard regression metrics, showing high precision and reliability:
R-Squared ($R^2$): 0.744 (The model explains ~74% of the variance in exam scores)
Adjusted R^2: 0.743 (Confirms that all 16+ features are statistically significant)
Mean Absolute Error (MAE): 0.598 (On average, predictions are off by less than 1 point)
Root Mean Squared Error (RMSE): 2.008

The model analyzes the following features to predict the Exam_Score:

Academic: Hours Studied, Attendance, Previous Scores, Tutoring Sessions.

Socioeconomic: Family Income, Parental Education Level, Access to Resources, Internet Access.

Personal/Social: Motivation Level, Peer Influence, Physical Activity, Learning Disabilities, Sleep Hours.

School/Environment: Teacher Quality, School Type, Distance from Home.

Install Requirements:
pip install pandas numpy matplotlib seaborn scikit-learn

Run the Notebook:
Open Student_performace.ipynb in Jupyter Notebook or VS Code to view the analysis and training steps.

Implementation Highlights:-

Data Cleaning: Handled missing values in Teacher_Quality, Parental_Education_Level, and Distance_from_Home using mode imputation.

Categorical Encoding: Converted text-based features (e.g., 'Low', 'Medium', 'High') into numerical values for the regression model.

Interactive Prediction: Includes a Convert() function that allows users to input their own data to receive a predicted exam score.

Visualizations:-

The project features several insights through:

ploting pairplot to understand how the features are changing with respective to the exam_score

Distribution Pie Charts for all the Categorical data to identify the data in particular columns

The analysis confirms that Attendance and Previous Scores are the strongest predictors of final results.
The minimal gap between R^2 and Adjusted $R^2$ proves the model is robust and not overfitted despite the high number of input features.
