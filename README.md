# Clinical Trial Site Performance Prediction

This project predicts whether a clinical trial site is high or low performing using machine learning.

🛠️ Tools & Technologies

- Python
- Pandas & NumPy
- Scikit-learn
- Matplotlib & Seaborn
- Jupyter Notebook

## Features
- Recruitment rate
- Dropout rate
- Protocol deviation

## Model
Logistic Regression
🧠 Clinical Trial Site Performance Prediction

Clinical trials are conducted across multiple sites, but not all sites perform equally. Poor-performing sites can lead to delays, increased costs, and protocol issues.

This project uses machine learning to predict whether a clinical trial site will be high-performing or low-performing, helping optimize site selection and improve trial efficiency.

🎯 Objective

- Identify key factors affecting site performance
- Predict site performance using historical data
- Help stakeholders make data-driven decisions

📊 Dataset

- dataset of 500 samples using random values for factors like recruitment rate, enrollment time, dropout rate, protocol deviations, staff experience, past success rate, and query resolution time. A fixed random seed ensures the results are reproducible. It then defines a target variable called performance, where a value of 1 (good performance) is assigned only if three conditions are met: recruitment rate is above 2.5, dropout rate is below 0.3, and protocol deviations are fewer than 10; otherwise, it is 0 (poor performance). Finally, the first few rows of the dataset are displayed for inspection.

💡 Key Insights

- Higher recruitment rate → better performance
- Higher dropout rate → poor performance
- Fewer protocol deviations → higher efficiency
