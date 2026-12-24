# Student Performance Prediction using Machine Learning

## Project Overview

This project uses Machine Learning techniques to predict students' final academic grades based on academic, demographic, and social attributes.

The objective is to explore how data-driven models can analyse student performance and predict final grades.

## Dataset

- Source: UCI Machine Learning Repository
- Dataset: Student Performance Dataset
- Subjects: Mathematics and Portuguese
- Target Variable: `G3` (Final Grade)
- Mathematics Records: 395
- Portuguese Records: 649

Dataset Link:  
https://archive.ics.uci.edu/dataset/320/student+performance

## Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Machine Learning Models

1. Dummy Regressor
2. Decision Tree Regressor
3. Random Forest Regressor

## Project Workflow

1. Dataset Loading
2. Data Exploration
3. Data Preprocessing
4. Model Training
5. Model Evaluation
6. Feature Importance Analysis
7. Prediction Error Analysis
8. Cross-Subject Testing
9. Model Improvement

## Model Performance

The models were initially evaluated using the Mathematics dataset with an 80:20 train-test split.

| Model | MAE | R² Score |
|---|---:|---:|
| Baseline | 3.646 | -0.010 |
| Decision Tree | 1.462 | 0.657 |
| Random Forest | 1.191 | 0.801 |

**Best Initial Model:** Random Forest Regressor

The Random Forest model achieved the lowest MAE and highest R² score among the three models.

## Cross-Subject Testing

The original Mathematics-trained Random Forest model was tested on the Portuguese dataset.

- Baseline MAE: 2.736
- Random Forest MAE: 1.024
- Random Forest R² Score: 0.776

## Model Improvement Experiment

A combined training experiment was conducted using Mathematics and Portuguese training data.

| Dataset | Before MAE | After MAE |
|---|---:|---:|
| Mathematics | 1.191 | 1.256 |
| Portuguese | 0.902 | 0.726 |

The combined training experiment improved Portuguese test performance, while Mathematics performance decreased slightly.

## Detailed Experimental Results

For complete experimental details, including feature importance, prediction error analysis, cross-subject testing, model improvement and limitations, see:

[View Detailed Experimental Results](results.md)

## Jupyter Notebook

[Open Student Performance Prediction Notebook](Student_Performance_Prediction.ipynb)

## How to Run

1. Download the notebook.
2. Open Google Colab.
3. Upload the notebook.
4. Run all cells.

## Project Author

**Prince Vyas**  
Computer Engineering Student

## Project Status

Model implementation, evaluation, feature analysis, prediction error analysis, cross-subject testing and improvement experiments completed.
