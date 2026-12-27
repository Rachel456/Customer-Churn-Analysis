**Assignment 1**: Customer Churn Analysis (35 marks)

**Problem statement**. A telecom company is losing customers. It wants to know who is likely to leave, what a customer’s monthly charge should be, and which natural customer groups exist.

**Dataset**. customer_churn.csv, 1,500 synthetic records. Columns: customer_id, age, tenure_months, plan, contract, data_usage_gb,support_calls, monthly_charge and churn (1 = left).

**Tasks**

1.Explore the data: missing values, class balance and at least four charts. (5 marks)

2.Impute missing values, encode categorical columns and scale numeric features. Split 80:20 with stratification, and fit all preprocessing on the training data only. (6 marks)

3.Predict monthly_charge using linear and polynomial regression. Use plan and data_usage_gb among the inputs, and report MAE, RMSE and R2. (6 marks)

4.Predict churn using logistic regression, k-nearest neighbours, decision tree and SVM. (8 marks)

5.Compare the classifiers on accuracy, precision, recall, F1 and ROC-AUC. Plot all ROC curves on one chart and show each confusion matrix. (8 marks)

6.Apply k-means to the customer features, leaving out churn and customer_id. Choose k with the elbow method and describe each group. (4 marks)

**Conclude with**: the model you would deploy, why, and two actions the company could take to reduce churn.
