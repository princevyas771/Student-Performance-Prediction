# Student Performance Prediction – Experimental Results

## 1. Project Overview

This project focuses on predicting students' final academic grades using Machine Learning regression techniques.

The primary objective is to train and evaluate different regression models using student-related academic and demographic information.

**Target Variable:** `G3` (Final Grade)

**Dataset Source:** UCI Machine Learning Repository

Dataset Link: https://archive.ics.uci.edu/dataset/320/student+performance

## 2. Dataset Information

Two datasets from the UCI Student Performance collection were used.

| Dataset | Records | Features |
|---|---:|---:|
| Mathematics | 395 | 32 input features |
| Portuguese | 649 | 32 input features |

The Mathematics dataset was initially used for model training and evaluation. The Portuguese dataset was used for cross-subject testing and the improvement experiment.

## 3. Machine Learning Models

The following models were implemented:

1. Dummy Regressor – Mean Baseline
2. Decision Tree Regressor
3. Random Forest Regressor

The Random Forest model used 200 estimators, a maximum depth of 10 and a fixed random state of 42.

The Decision Tree model used a maximum depth of 5.

## 4. Initial Model Evaluation

The Mathematics dataset was divided into 80% training data and 20% testing data using `random_state=42`.

Mean Absolute Error (MAE) and R² Score were used to evaluate model performance.

A lower MAE indicates smaller average prediction errors, while a higher R² score generally indicates better explanatory performance.

| Model | Test MAE | R² Score |
|---|---:|---:|
| Baseline (Mean) | 3.646 | -0.010 |
| Decision Tree | 1.462 | 0.657 |
| Random Forest | 1.191 | 0.801 |

### Initial Evaluation Analysis

The Random Forest model achieved the best performance among the three models, with the lowest MAE of 1.191 and the highest R² score of 0.801.

The Decision Tree also performed better than the baseline model.

The baseline model produced a negative R² score (-0.010), indicating that it performed slightly worse than predicting the average target value for every test sample.

These results show that the Random Forest model was the strongest model in the initial Mathematics dataset evaluation.

## 5. Feature Importance Analysis

Permutation importance was used to investigate which input features contributed most to the Random Forest model's predictive performance.

The top five features from the experiment were:

| Feature | Importance |
|---|---:|
| G2 | 3.407089 |
| absences | 0.333572 |
| studytime | 0.024252 |
| age | 0.016330 |
| G1 | 0.013316 |

The previous period grade (`G2`) had the highest importance by a considerable margin. Absences ranked second.

These results describe the model's predictive dependence on the available features and do not establish causal relationships.

## 6. Prediction Error Analysis

The ten predictions with the largest absolute errors were examined.

Some of the largest errors included:

| Actual Grade | Predicted Grade | Absolute Error |
|---:|---:|---:|
| 0 | 7.498505 | 7.498505 |
| 8 | 0.855000 | 7.145000 |
| 8 | 1.015000 | 6.985000 |
| 0 | 6.822897 | 6.822897 |
| 0 | 6.235000 | 6.235000 |
| 10 | 3.777769 | 6.222231 |

The analysis showed that the model struggled with some individual cases, particularly students whose actual final grades were zero.

This demonstrates why examining prediction errors is important in addition to reporting overall evaluation metrics.

## 7. Cross-Subject Testing

The original Random Forest model trained on Mathematics data was tested on the Portuguese dataset.

The Portuguese dataset contained 649 records.

The following results were obtained:

| Evaluation | MAE |
|---|---:|
| Mathematics-trained Baseline | 2.736 |
| Original Random Forest | 1.024 |

**Random Forest R² Score:** 0.776

The original model achieved a lower MAE than the baseline on this Portuguese dataset.

This experiment investigated cross-subject generalisation. Both datasets belong to the same UCI collection, so this should not be interpreted as validation on a completely independent external population.

## 8. Model Improvement Experiment

An improvement experiment was conducted by combining Mathematics and Portuguese training examples while keeping the Random Forest architecture unchanged.

Both reserved test sets were kept separate from the combined training data.

The before-and-after MAE results were:

| Dataset | Before MAE | After MAE |
|---|---:|---:|
| Mathematics | 1.191 | 1.256 |
| Portuguese | 0.902 | 0.726 |

### Improvement Analysis

**Mathematics:** MAE increased from 1.191 to 1.256, indicating a slight decrease in performance.

**Portuguese:** MAE decreased from 0.902 to 0.726, representing approximately 19.5% improvement.

The experiment showed that combining training data improved performance on the Portuguese test set but did not improve the Mathematics test result.

The results demonstrate that additional training data does not necessarily improve performance equally across different datasets.

## 9. Limitations

- The model's predictions are not guaranteed to be accurate for every student.
- The model depends on the quality and distribution of the training data.
- Cross-subject performance may be affected by differences between Mathematics and Portuguese data.
- Feature importance indicates predictive contribution, not causation.
- Further evaluation using independent datasets would be useful.

## 10. Conclusion

The project demonstrated a complete introductory Machine Learning workflow involving dataset preparation, regression model training, evaluation, feature importance analysis, prediction error inspection, cross-subject testing and model improvement.

The Random Forest model achieved the best initial Mathematics test performance, with an MAE of 1.191 and an R² score of 0.801.

The Random Forest model achieved a Portuguese cross-subject MAE of 1.024 compared with a baseline MAE of 2.736.

The combined training experiment improved Portuguese test MAE from 0.902 to 0.726, while Mathematics test MAE changed from 1.191 to 1.256.

These findings highlight the importance of evaluating models across different datasets rather than relying on a single performance score.

---

**Project:** Student Performance Prediction using Machine Learning

**Programming Language:** Python

**Environment:** Google Colab

**Libraries:** Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn

**Author:** Prince Vyas

**Project Status:** Model implementation, initial evaluation, feature analysis, prediction error analysis, cross-subject testing and improvement experiments completed.
