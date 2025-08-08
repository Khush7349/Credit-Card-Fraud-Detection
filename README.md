# Credit-Card-Fraud-Detection
A data science project that builds and evaluates a machine learning model to detect fraudulent credit card transactions.
Credit Card Fraud Detection 💳
This project demonstrates a complete end-to-end data science workflow, from exploratory data analysis (EDA) and preprocessing to building and evaluating a machine learning model. The objective is to build a predictive model that can accurately detect fraudulent credit card transactions from a highly imbalanced dataset.

## 💾 Dataset
The dataset used in this project is the Credit Card Fraud Detection dataset, available on Kaggle. It contains anonymized credit card transactions, with a very small percentage of fraudulent ones, which presents a significant challenge for the predictive model.

Dataset Link: https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud

## 🚀 Key Highlights
Modular Workflow: The project is structured into three separate Kaggle Notebooks for a clean, professional, and reproducible pipeline.

Advanced Data Preprocessing: Explored, cleaned, and preprocessed the dataset, including feature scaling and engineering a new hour_of_day feature.

Model Comparison: Built a baseline Logistic Regression model and a more powerful Random Forest model to find the best approach for the problem.

Robust Evaluation: The model's performance was evaluated using appropriate metrics for imbalanced data, such as Precision, Recall, and the Confusion Matrix.

Final Dashboard: A dashboard of key visualizations was created to showcase the model's performance and explain the insights uncovered.

## 📈 Insights & Results
The project successfully built a Random Forest Classifier that was able to accurately detect fraudulent transactions. The model significantly outperformed a simple baseline model.

Final Recall: The model achieved a recall of 82%, meaning it correctly identified 82% of all actual fraudulent transactions. This is the most critical metric for a fraud detection system.

Final Precision: The model had a precision of 95%, indicating a very low number of false alarms.

## 🛠️ Tools & Technologies
Python: The core programming language used.

Pandas: For all data manipulation and cleaning tasks.

Scikit-learn: For machine learning, including model training, data splitting, and evaluation.

Matplotlib & Seaborn: For data visualization and the final dashboard.

Joblib: For saving and loading the trained machine learning model.

Kaggle Notebooks: The cloud platform used for development and execution.

## 📚 Kaggle Notebooks
This project is divided into three separate notebooks, each focused on a specific part of the data science workflow. You can view and run them on Kaggle:

Notebook 1: EDA & Preprocessing - This notebook covers initial data exploration, feature engineering, and preparing the final dataset.

Notebook 2: Model Training & Evaluation - This notebook focuses on building and evaluating the machine learning models and selecting the best one.

Notebook 3: Final Inference & Presentation - This notebook loads the final model and uses it to make predictions and generate the final project dashboard.

