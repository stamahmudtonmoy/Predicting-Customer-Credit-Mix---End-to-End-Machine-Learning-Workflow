# Predicting Customer Credit Mix

## Project Overview

This project provides an end-to-end machine learning workflow to predict a customer's Credit_Mix category ("Good," "Standard," or "Poor") based on their financial and behavioral data. The goal is to build a robust predictive model and extract actionable insights that can help financial institutions and customers improve credit health.

The workflow is broken down into eight key steps, from initial data cleaning to providing business-oriented recommendations.

### The Machine Learning Workflow

#### 1. Data Preprocessing

This stage focuses on preparing the raw data for modeling. The key steps include:

* ##### Handling Missing Values: Missing values in critical columns like Monthly_Inhand_Salary and Num_Credit_Inquiries were addressed by converting them to a numeric type and then filling them with the median value. The Credit_History_Age column, which was in a string format, was also converted to a numerical value in months.

* ##### Encoding Categorical Variables: Categorical features such as Occupation and Type_of_Loan were converted into a numerical format using LabelEncoder.

* ##### Scaling Numerical Features: All numerical columns were scaled using StandardScaler to ensure they have a consistent range and do not disproportionately influence the model's training.

* ##### Outlier Treatment: Outliers in numerical features were detected and capped using the Interquartile Range (IQR) method to enhance model stability.

#### 2. Exploratory Data Analysis (EDA)

EDA was performed to gain a deeper understanding of the data's distribution and relationships.

* ##### Descriptive Statistics: A statistical summary of numerical features was generated to understand their central tendency and spread.

* ##### Visualizations: Bar plots were used to visualize the distribution of the target variable and its relationship with key features like Annual_Income.

* ##### Correlation Analysis: A heatmap was generated to identify the correlations between different features, providing a clear visual of multicollinearity.

#### 3. Model Building

Multiple machine learning models were trained to evaluate which one performs best on this classification task.

* ##### Models Used:

* Random Forest Classifier

* Logistic Regression

* Decision Tree Classifier

* Support Vector Machine (SVM)

* ##### Training: The preprocessed data was split into training and testing sets, and each model was trained on the training data.

#### 4. Model Evaluation (Initial)

The initial performance of each model was evaluated using a suite of standard classification metrics.

* ##### Metrics: Accuracy, Precision, Recall, and F1-Score were computed for all models.

* ##### ROC Curves: Receiver Operating Characteristic (ROC) curves were plotted for each model to visualize their performance and compare their ability to distinguish between classes.

#### 5. Hyperparameter Tuning

To optimize model performance, hyperparameter tuning was performed on all four models.

* ##### Methodology: GridSearchCV was used to systematically search for the best combination of hyperparameters for each model.

* ##### Result: This step identified the optimal configuration for each model, ensuring they are trained to their full potential.

#### 6. Retrain Models

All models were automatically retrained with their optimal hyperparameters during the GridSearchCV process. This ensures that the final models are using the best possible configurations.

#### 7. Final Performance and Cross-Validation

The final, tuned models were rigorously evaluated to confirm their robustness and generalization ability.

* ##### Final Performance: The tuned models' performance was evaluated on the unseen test data.

* ##### Cross-Validation: Stratified k-fold cross-validation was used to provide a more reliable estimate of the models' performance by training and testing them on different subsets of the data.

#### 8. Suggestions

Based on the analysis, actionable insights and recommendations were generated.

* ##### Feature Importance: A feature importance analysis was conducted on the best-performing model to identify the most influential factors in predicting the Credit_Mix.

* ##### Recommendations: Recommendations were provided to guide customers on improving their credit health by focusing on key factors such as ```Outstanding_Debt```, ```Credit_Utilization_Ratio```, and ```Credit_History_Age```.
