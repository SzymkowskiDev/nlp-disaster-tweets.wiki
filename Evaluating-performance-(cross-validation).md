![cross-validation](https://github.com/SzymkowskiDev/nlp-disaster-tweets/blob/master/assets/cross-validation.PNG?raw=true)

# Performance metrics

We use 4 metrics to evaluate the quality of classification:
1. [🚀 How to run](#-How-to-run)
2. [👨‍💻 Contributing](#-Contributing)
3. [📂 Directory Structure](#-Directory-Structure)
4. [🔗 Related Projects](#-Related-Projects)

## 🚀 How to run

## 👨‍💻 Contributing

## 📂 Directory Structure

## 🔗 Related Projects





1. [Accuracy](#-Accuracy)
1. [Accuracy](#-Accuracy)
1. [Precision](#-Precision)
1. [recall](##-Recall-(also known as Sensitivity))
1. [F1](##-F1)

Additionally, we take advantage of [ROC]() and [confusion-matrix]().

# Accuracy
Accuracy is simply the number of correct predictions divided by the total number of predictions. Values of accurace range from 0 to 1, where 1 would indicate a perfect model.

![](https://miro.medium.com/max/545/1*zAyIjJJ731KMfASmw6Y3xw.gif)

‼️ Warning, accuracy is a poor metric to assess classyfication results, when input data is imbalanced. Imbalanced data is one where one class is much larger than the other.

# Precision
Precision measures how good the model is at correctly identifying the positive class. In other words, out of all predictions for the positive class how many were actually correct? Using alone this metric for optimising a model we would be minimising the false positives.

![](https://miro.medium.com/max/644/1*BVEMuMJjgKvRb7k_2FCiYQ.png)

## Recall (also known as Sensitivity)
Recall tell us how good the model is at correctly predicting all the positive observations in the dataset. However, it does not include information about the false positives.

## F1
The F1 score is the harmonic mean of precision and recall. The F1 score will give a number between 0 and 1. If the F1 score is 1.0 this indicates perfect precision and recall. If the F1 score is 0 this means that either the precision or the recall is 0.

![f1](https://miro.medium.com/max/963/1*sr3qpeQwSmb6DZ2OEwiBOg.png)


## ROC & AUC
# ROC
The ROC (Receiver Operating Characteristics) curve is a plot of the performance of the model (a plot of the true positive rate and the false positive rate) at all classification thresholds.

# AUC
The AUC is the measurement of the entire two-dimensional area under the curve and as such is a measure of the performance of the model at all possible classification thresholds.

![roc and auc](https://github.com/SzymkowskiDev/nlp-disaster-tweets/blob/master/assets/ROC.PNG?raw=true)


## Confusion matrix
A confusion matrix is an extremely useful tool to observe in which way the model is wrong (or right!). It is a matrix that compares the number of predictions for each class that are correct and those that are incorrect. 

In a confusion matrix, there are 4 numbers to pay attention to:
* True positives: The number of positive observations the model correctly predicted as positive.
* False-positive: The number of negative observations the model incorrectly predicted as positive.
* True negative: The number of negative observations the model correctly predicted as negative.
* False-negative: The number of positive observations the model incorrectly predicted as negative.

![confusion matrix](https://github.com/SzymkowskiDev/nlp-disaster-tweets/blob/master/assets/confusion_matrix.PNG?raw=true)

