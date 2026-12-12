# Iris Flower Classification

## Project Overview
This project focuses on classifying Iris flowers into three species using Machine Learning algorithms. The dataset is obtained from the Scikit-learn library.

## Dataset
The Iris dataset contains:
- 150 flower samples
- 4 input features:
  - Sepal Length
  - Sepal Width
  - Petal Length
  - Petal Width
- 3 flower species:
  - Setosa
  - Versicolor
  - Virginica

## Technologies Used
- Python
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow
1. Imported and loaded the Iris dataset.
2. Performed Exploratory Data Analysis (EDA).
3. Visualized the data using pairplots and boxplots.
4. Analyzed important features.
5. Divided the dataset into training and testing sets (80:20).
6. Trained Logistic Regression and K-Nearest Neighbors (KNN) models.
7. Evaluated model performance using accuracy, precision, recall, F1-score, and confusion matrices.
8. Compared both models to identify the better-performing model.

## Model Performance

| Model | Accuracy |
|---|---:|
| Logistic Regression | 96.67% |
| KNN | 100% |

KNN achieved the highest accuracy on the selected test dataset.

## Conclusion
The project demonstrates how Machine Learning algorithms can classify Iris flowers based on their measurements. KNN performed better than Logistic Regression on this particular test split.

## Project File
- `Iris_Flower_Classification.ipynb` – Contains the complete Python code, visualizations, and evaluation results.
