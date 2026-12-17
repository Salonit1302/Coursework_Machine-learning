# Predicting Pedestrian Head Orientation (Machine Learning Coursework)

Dataset: UCI "Pedestrians in Traffic" (4,759 records, tracks.csv).
Goal: predict pedestrian head yaw from position and time.
Methods: missing-value handling, feature scaling, Random Forest, Gradient Boosting
and Decision Tree regressors, compared on MSE and R-squared.
Result: Gradient Boosting performed best (see table). [update after rerun]
Limitations: more than half of the head_yaw values are missing; models were
trained on [available rows only]; split by [pedestrian/time].
