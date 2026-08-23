# Iris Flower Classification

## Objective
The goal was to predict the species using its features and learn Exploratory Data Analysis (EDA).

## Dataset
The dataset was obtained from the sklearn library where it is built-in. It has 150 rows, 4 feature columns (sepal length, sepal width, petal length, petal width), and 3 species (setosa, versicolor, virginica) as the target.

## Steps Performed
- **EDA**: Explored the shape, data types, and checked for null values.
- **Visualization**: Created a pairplot and boxplot to find clear separation and identify the most effective features.
- **Train/Test Split**: Split the data into training and testing sets — 80% for training, 20% for testing.
- **2 Models**: Chose two models for training — Logistic Regression and KNN. Both performed well on this clean dataset and gave 100% accuracy.
- **Evaluation**: Used evaluation metrics such as accuracy, confusion matrix, and classification report to analyze the results in depth.

## Results
Both models performed well on this dataset and achieved 100% accuracy.

## Best Model & Justification
In my opinion KNN is better as it is simple to understand and implement. Its internal working is also very easy to understand — the majority voting rule it follows.

## Tools Used
Python, pandas, sklearn, seaborn, matplotlib