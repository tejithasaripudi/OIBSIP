
# Email Spam Detection Using Machine Learning

## Objective
To build a machine learning model that classifies SMS messages as Spam or Ham (Not Spam).

## Dataset
SMS Spam Collection Dataset  
Source: [Kaggle – SMS Spam Collection Dataset](https://www.kaggle.com/datasets/uciml/sms-spam-collection-dataset)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Workflow
1. Data Loading
2. Data Exploration
3. Data Cleaning
4. Text Preprocessing
5. Exploratory Data Analysis
6. TF-IDF Vectorization
7. Model Training
8. Model Evaluation
9. Spam Prediction

## Machine Learning Models
- Multinomial Naive Bayes
- Logistic Regression

## Results

| Model | Accuracy |
|---|---:|
| Multinomial Naive Bayes | 96.71% |
| Logistic Regression | 95.07% |

Multinomial Naive Bayes performed better on the test dataset.

## Sample Predictions
- Promotional message → Spam
- Normal conversation → Ham
- Prize-winning message → Spam

## Conclusion
The project demonstrates how machine learning and natural language processing can be used to identify unwanted spam messages.
