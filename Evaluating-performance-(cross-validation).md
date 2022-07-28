![cross-validation](https://github.com/SzymkowskiDev/nlp-disaster-tweets/blob/master/assets/cross-validation.PNG?raw=true)

# Performance metrics

We use 4 metrics to evaluate the quality of classification:
* accuracy
* precision
* recall
* F1

Additionally, we take advantage of ROC and confusion-matrix.

## Accuracy
Accuracy is simply the number of correct predictions divided by the total number of predictions. Values of accurace range from 0 to 1, where 1 would indicate a perfect model.

![](https://miro.medium.com/max/545/1*zAyIjJJ731KMfASmw6Y3xw.gif)

‼️ Warning, accuracy is a poor metric to assess classyfication results, when input data is imbalanced. Imbalanced data is one where one class is much larger than the other.

## Precision
Precision measures how good the model is at correctly identifying the positive class. In other words, out of all predictions for the positive class how many were actually correct? Using alone this metric for optimising a model we would be minimising the false positives.

![](https://miro.medium.com/max/644/1*BVEMuMJjgKvRb7k_2FCiYQ.png)

## Recall (also known as Sensitivity)
description here



## F1
The F1 score is the harmonic mean of precision and recall. The F1 score will give a number between 0 and 1. If the F1 score is 1.0 this indicates perfect precision and recall. If the F1 score is 0 this means that either the precision or the recall is 0.

![f1](https://miro.medium.com/max/963/1*sr3qpeQwSmb6DZ2OEwiBOg.png)


## ROC
description here

## Confusion matrix
description here

