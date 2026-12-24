# Student Performance Prediction using Machine Learning

## 1. Project Overview

This project uses Machine Learning regression techniques to predict students' final academic grades based on academic, demographic, and social attributes.

The main objective is to analyse student-related data, train predictive models, evaluate their performance, and investigate how well models generalise across different subject datasets.

**Target Variable:** `G3` (Final Grade)

## 2. Dataset

The project uses the Student Performance Dataset from the UCI Machine Learning Repository.

**Dataset Source:** UCI Machine Learning Repository  
**Dataset Link:** https://archive.ics.uci.edu/dataset/320/student+performance

Two subject datasets were used:

| Dataset | Records | Input Features |
|---|---:|---:|
| Mathematics | 395 | 32 |
| Portuguese | 649 | 32 |

The Mathematics dataset was used for initial model training and evaluation. The Portuguese dataset was used for cross-subject testing and model improvement experiments.

## 3. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 4. Machine Learning Models

Three regression models were implemented:

1. Dummy Regressor – Mean Baseline
2. Decision Tree Regressor
3. Random Forest Regressor

The Random Forest model used 200 estimators and a maximum depth of 10. The Decision Tree model used a maximum depth of 5.

## 5. Project Workflow

1. Dataset Loading
2. Exploratory Data Analysis
3. Data Preprocessing
4. Model Training
5. Model Evaluation
6. Feature Importance Analysis
7. Prediction Error Analysis
8. Cross-Subject Testing
9. Model Improvement Experiment

## 6. Initial Model Performance

The Mathematics dataset was divided into 80% training data and 20% testing data using `random_state=42`.

The models were evaluated using Mean Absolute Error (MAE) and R² Score.

| Model | Test MAE | R² Score |
|---|---:|---:|
| Baseline (Mean) | 3.646 | -0.010 |
| Decision Tree | 1.462 | 0.657 |
| Random Forest | 1.191 | 0.801 |

**Best Initial Model:** Random Forest Regressor

The Random Forest model achieved the lowest MAE and highest R² score among the three models in the initial Mathematics evaluation.

## 7. Feature Importance Analysis

Permutation importance was used to analyse the contribution of input features to the Random Forest model's predictive performance.

Top five features:

| Feature | Importance |
|---|---:|
| G2 | 3.407089 |
| absences | 0.333572 |
| studytime | 0.024252 |
| age | 0.016330 |
| G1 | 0.013316 |

The previous period grade (`G2`) had the highest permutation importance. These values describe predictive dependence and do not establish causation.

## 8. Cross-Subject Testing

The original Random Forest model trained on Mathematics data was tested on the Portuguese dataset.

| Evaluation | MAE |
|---|---:|
| Baseline | 2.736 |
| Original Random Forest | 1.024 |

**Random Forest R² Score:** 0.776

The original Random Forest performed better than the baseline on this cross-subject test. Both datasets belong to the same UCI collection, so this is not independent external-population validation.

## 9. Model Improvement Experiment

A combined training experiment was conducted using Mathematics and Portuguese training examples while keeping the reserved test sets separate.

| Dataset | Before MAE | After MAE |
|---|---:|---:|
| Mathematics | 1.191 | 1.256 |
| Portuguese | 0.902 | 0.726 |

The combined training experiment improved Portuguese test MAE by approximately 19.5%. Mathematics test MAE increased slightly, indicating that the improvement was not uniform across both datasets.

## 10. Detailed Experimental Results

For detailed evaluation results, prediction error analysis, feature importance, cross-subject testing, model improvement experiments, and limitations, see:

[View Detailed Experimental Results](results.md)

## 11. Jupyter Notebook

The complete implementation and experiments are available in the Jupyter Notebook:

[Open Student Performance Prediction Notebook](Student_Performance_Prediction.ipynb)

## 12. How to Run the Project

1. Open the notebook using the link above.
2. Download the notebook or open it in Google Colab.
3. Upload the required dataset files if prompted.
4. Run the notebook cells in sequence.
5. Review the model evaluation results and experimental analysis.

## 13. Limitations

- Predictions are not guaranteed to be accurate for every student.
- Model performance depends on the quality and distribution of training data.
- Cross-subject performance may be affected by differences between datasets.
- Feature importance does not establish causal relationships.
- Further testing on independent datasets would strengthen generalisation evaluation.

## 14. Conclusion

This project demonstrates an end-to-end introductory Machine Learning workflow for student grade prediction.

The Random Forest model achieved the best initial Mathematics test performance, with an MAE of 1.191 and an R² score of 0.801.

Cross-subject testing and combined training experiments showed that model performance can vary across datasets. The combined training experiment improved Portuguese performance but slightly reduced Mathematics performance.

The project highlights the importance of model evaluation, error analysis, and testing across different data distributions.

---

## Project Information

**Project Title:** Student Performance Prediction using Machine Learning  
**Author:** Prince Vyas  
**Field:** Computer Engineering  
**Programming Language:** Python  
**Environment:** Google Colab  
**Project Status:** Implementation and experimental analysis completed.
