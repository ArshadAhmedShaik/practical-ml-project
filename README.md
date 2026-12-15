# Practical Machine Learning – Course Project

Predicting how well barbell lifts are performed (`classe` A–E) from accelerometer data on the belt, forearm, arm and dumbbell of 6 participants.

## View the report
**Compiled HTML report:** https://<your-username>.github.io/practical-ml-project/

## Files
| File | Description |
|:-|:-|
| `index.Rmd` | R Markdown source with all the analysis code |
| `index.html` | Compiled HTML report |

## Summary
- **Cleaning:** removed columns that were more than 95% missing, the 7 identifier/timestamp columns, and near-zero-variance predictors (52 predictors remain).
- **Validation:** the training data was split 70/30 into training and validation sets.
- **Model:** random forest with 5-fold cross validation (`caret`, 200 trees).
- **Validation accuracy:** 99.32%, so the expected out-of-sample error is about **0.68%**.
- **Test predictions (20 cases):** `B A B A A E D B A A B C B A E E A B B B`

## Data source
Velloso, E.; Bulling, A.; Gellersen, H.; Ugulino, W.; Fuks, H. *Qualitative Activity Recognition of Weight Lifting Exercises.* Weight Lifting Exercise Dataset: http://groupware.les.inf.puc-rio.br/har
