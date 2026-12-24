# Assignment 09: Ensemble Methods & Hyperparameter Tuning

Student Name: Md Tanjimul Islam  
Instructor: Fahd  
Dataset: Employee Attrition Benchmark (ensemble_tuning_benchmark.csv)

## Files
- Assignment_09_Ensemble_Methods_and_Hyperparameter_Tuning.ipynb: Complete notebook comparing Default Random Forest, Random-Search Tuned Random Forest, and Tuned Gradient Boosting, with ROC curves, confusion matrices, efficiency analysis, and an Engineering ROI Report.
- ensemble_tuning_benchmark.csv: Employee Attrition benchmark dataset (1,000 rows, 9 columns).

## Summary Results (250 Test Employees)
| Model | Accuracy | Precision | Recall | ROC-AUC | Fit Time (s) |
|---|---:|---:|---:|---:|---:|
| Default Random Forest | 0.6400 | 0.6515 | 0.6615 | 0.7069 | 0.1221 |
| Tuned Random Forest | 0.6760 | 0.6738 | 0.7308 | 0.7297 | 6.5789 |
| Tuned Gradient Boosting | 0.6560 | 0.6528 | 0.7231 | 0.7264 | 2.5548 |
