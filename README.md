# Netflix Audience Rating Classification 🎬

## Project Overview

This project focuses on building a Machine Learning model that predicts the audience rating category of Netflix movies and TV shows using content-related attributes.

The project uses classification algorithms to analyze Netflix content information and predict ratings such as TV-MA, TV-14, PG-13, R, PG, and other categories.

## Objectives

- Analyze Netflix audience rating categories.
- Clean and preprocess the Netflix dataset.
- Build classification models.
- Optimize model performance using hyperparameter tuning.
- Evaluate model performance using classification metrics.

## Dataset

The dataset contains Netflix movies and TV shows with attributes such as:

- Show ID
- Type
- Title
- Director
- Country
- Date Added
- Release Year
- Rating
- Duration
- Listed In

**Target Variable:** `rating`

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Machine Learning Algorithms

1. Decision Tree Classifier
2. Random Forest Classifier

## Project Workflow

1. Rating Category Analysis
2. Data Cleaning and Preprocessing
3. Training and Testing Dataset Preparation
4. Classification Model Training
5. Hyperparameter Tuning using GridSearchCV
6. Model Evaluation and Comparison
7. Audience Rating Prediction

## Evaluation Metrics

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

## Project Structure

```text
Netflix-Audience-Rating-Classification/
│
├── Netflix_Audience_Rating_Classification.ipynb
├── dataset.csv
├── requirements.txt
├── netflix_rating_classifier.pkl
└── README.md
```

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/Netflix-Audience-Rating-Classification.git
```

2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Open the notebook using Google Colab or Jupyter Notebook.

4. Upload the dataset and execute the notebook cells step by step.

## Project Outcome

The project develops and compares Decision Tree and Random Forest classification models to predict Netflix audience rating categories.

The best-performing model is selected using evaluation metrics and saved for future predictions.

## Author

**Dhanashri Wakudkar**

AI & Machine Learning Engineering Student

## Acknowledgement

This project was developed as part of a Machine Learning task, with the objective of understanding classification algorithms, model evaluation, and hyperparameter optimization.
