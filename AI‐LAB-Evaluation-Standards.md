The following metrics are calculated using [ACRConnect AI-LAB Evaluation Metrics](https://github.com/ACRCode/acrconnect-ai-lab-evaluation-metrics), an open source, python repo that is frequently updated with new features. 

Assumptions:
1. Algorithms are supervised
2. Predicted values are directly compared to ground-truth values
3. If the model has multiple outputs, each output will have it’s own evaluation

## Evaluation metrics by element type

### 1. Classification element metrics
1. Default metrics
   1. Confusion matrix
   2. Linear Kappa score
   3. AUROC, sensitivity, specificity (for binary classification)
2. Optional metrics
   1. AUPRC, precision, recall, F1 score
   2. Weighted quadratic Kappa score

### 2. Continuous element metrics
1. Default metrics
   1. Mean squared error
   2. Mean absolute error
   3. Scatter plot of ground truth vs. prediction with x=y line as reference
2. Optional metrics
   1. Root-mean-squared error
   2. R squared

### 3. Bounding box element metrics
1. Default metrics
   1. Mean dice coefficient
   2. Scatter plot of ground truth vs. prediction volumes with x=y line as reference
   3. Mean intersection over union
   4. Mean average precision
2. Optional metrics
   1. Histogram of dice coefficients

### 4. Segmentation element metrics
1. Default metrics
   1. Mean dice coefficient
   2. Scatter plot of ground truth vs. prediction volumes with x=y line as reference
   3. Hausdorff distance
2. Optional metrics
   1. Histogram of dice coefficients
   2. Mean intersection over union
   3. Bland-Altman plot of predicted vs. ground truth volume
   4. Histogram of volumes for missed vs. detected segmentations
