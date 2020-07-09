Assumptions:

Algorithms are supervised
Predicted values are directly compared to ground-truth values
If the model has multiple outputs, each output will have it’s own evaluation
1.    Classification
Confusion matrix

Kappa scores
 po= observed agreement,  pe = probability of chance agreement
Standard Kappa

Weighted kappa – treats disagreements differently
Assign a weight to cells off the diagonal
g. 1 off is x1, 2 off diagonal x2 etc.
AUC score, Precision, Recall
Good metric for 2 class
Multiclass: have to do it for each class, becomes 1 vs everything else, somewhat controversial
2.    Segmentation
Mean Dice coefficient

Histogram of dice
3.    Regression
Scatter plot with x=y line drawn

RMSE
Square root of mean square error, no set range
Can be normalized using the mean but it’s not consistent in literature
R2
Range from 0 to 1 so it is consistent
