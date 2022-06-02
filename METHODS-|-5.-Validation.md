<!-- vscode-markdown-toc -->
* 1. [[5. 1. Cross Validation](https://scikit-learn.org/stable/modules/cross_validation.html)](#5.1.CrossValidationhttps:scikit-learn.orgstablemodulescross_validation.html)
* 2. [[5. 2. Scores](https://scikit-learn.org/stable/modules/model_evaluation.html)](#5.2.Scoreshttps:scikit-learn.orgstablemodulesmodel_evaluation.html)
	* 2.1. [[5. 2. 1. ROC AUC Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html#sklearn.metrics.roc_auc_score)](#5.2.1.ROCAUCScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.roc_auc_score.htmlsklearn.metrics.roc_auc_score)
	* 2.2. [[5. 2. 2. PR AUC Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_recall_curve.html)](#5.2.2.PRAUCScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.precision_recall_curve.html)
	* 2.3. [[5. 2. 3. Precision Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html#sklearn.metrics.precision_score)](#5.2.3.PrecisionScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.precision_score.htmlsklearn.metrics.precision_score)
	* 2.4. [[5. 2. 5. Recall Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.recall_score.html#sklearn.metrics.recall_score)](#5.2.5.RecallScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.recall_score.htmlsklearn.metrics.recall_score)
	* 2.5. [[5. 2. 5. F1 Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html#sklearn.metrics.f1_score)](#5.2.5.F1Scorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.f1_score.htmlsklearn.metrics.f1_score)
	* 2.6. [[5. 2. 6. Balanced Accuracy Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.balanced_accuracy_score.html#sklearn.metrics.balanced_accuracy_score)](#5.2.6.BalancedAccuracyScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.balanced_accuracy_score.htmlsklearn.metrics.balanced_accuracy_score)
	* 2.7. [5. 2. 7. Confusion Matrix](#ConfusionMatrix)

<!-- vscode-markdown-toc-config
	numbering=true
	autoSave=true
	/vscode-markdown-toc-config -->
<!-- /vscode-markdown-toc -->
##  1. <a name='5.1.CrossValidationhttps:scikit-learn.orgstablemodulescross_validation.html'></a>[5. 1. Cross Validation](https://scikit-learn.org/stable/modules/cross_validation.html)

In order to evaluate the performance of a Machine Learning (ML) model, we can employ several methods. One commonly used method that can be universally applied is to train on a subset of the data and predict and evaluate on the remainder. This is used to investigate the performance of the model on previously unseen data. Generally speaking, one wants the model to generalize well, referring to the idea that a machine learning model should be able to capture the trend of the data. If this is not possible because the model is too simple, we refer to this as `underfitting`. Contrary to that, a model that is too complex could `overfit` and starts to capture sample-specific noise and thus will not be able to maintain accuracy when using another dataset.

For a typical approach, one would split all available data into train, validation, and test (holdout) set. Here, the train and validation sets are used to optimize a Machine Learning method, and the test set is used for a final test on unseen data. As OmicLearn is intended to be an exploratory tool to assess the performance of algorithms when applying to specific data rather than having a classification model for production, no holdout set is used and the performance metrics have to be interpreted accordingly. This is also so that repeated analysis of the same dataset and choosing the same holdout set could lead to an unconscious selection bias and false confidence assessment.

One way to get an estimate on how a model would generalize while still trying to use all available data is Cross-Validation (CV). Here, data is repeatedly split into train and validation sets. Note that the missing value imputation and feature selection will be applied to each split of the dataset during the cross-vacation phase and not on all data in the beginning. This is to avoid potential information leakage and overfitting the dataset.

OmicLearn is using a stratified-k-fold split, meaning that the original class ratio will be preserved for the splits.
Also, it is possible to shuffle the data and repeatedly shuffle the data and splitting it. The average of multiple splits gives a more robust estimate of the model performance.  The number of splits and the number of repeats can be changed with `cv_splits` and `cv_repeats`.

Also, within OmicLearn, [StratifiedKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedKFold.html) and [StratifiedShuffleSplit](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedShuffleSplit.html) methods might be used in addition to [RepeatedStratifiedKFold](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.RepeatedStratifiedKFold.html).

##  2. <a name='5.2.Scoreshttps:scikit-learn.orgstablemodulesmodel_evaluation.html'></a>[5. 2. Scores](https://scikit-learn.org/stable/modules/model_evaluation.html)
In ML, there are several metrics to be employed for measuring the performance of the model, and for evaluating the quality of predictions.

###  2.1. <a name='5.2.1.ROCAUCScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.roc_auc_score.htmlsklearn.metrics.roc_auc_score'></a>[5. 2. 1. ROC AUC Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.roc_auc_score.html#sklearn.metrics.roc_auc_score)
This score reflects the computation of Area Under the Curve (`AUC`) of Receiver Operating Characteristics (`ROC`). It is also known as Area Under the Receiver Operating Characteristics (AUROC).

A good brief introduction for understanding the `ROC` can be found [here](https://www.datasciencecentral.com/profiles/blogs/roc-curve-explained-in-one-picture).

###  2.2. <a name='5.2.2.PRAUCScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.precision_recall_curve.html'></a>[5. 2. 2. PR AUC Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_recall_curve.html)
This `Precision-Recall Curve` (or `PR Curve`) is a plot of the `precision` on the y-axis and the `recall` on the x-axis at different thresholds.

Also, the `PR AUC Score` is the calculation of Area Under the Curve (`AUC`) of `Precision-Recall Curve` (`PR Curve`).

> For imbalanced datasets, `PR Curve` might be a better choice.

A detailed explanation for `PR Curve` can be found [here](https://acutecaretesting.org/en/articles/precision-recall-curves-what-are-they-and-how-are-they-used).

###  2.3. <a name='5.2.3.PrecisionScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.precision_score.htmlsklearn.metrics.precision_score'></a>[5. 2. 3. Precision Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.precision_score.html#sklearn.metrics.precision_score)

Precision refers to a ratio of correctly classified positive samples to the total classified positive samples.

###  2.4. <a name='5.2.5.RecallScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.recall_score.htmlsklearn.metrics.recall_score'></a>[5. 2. 5. Recall Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.recall_score.html#sklearn.metrics.recall_score)
`Recall` score is also known as `Sensitivity`.  This metric computes the fraction of true positive results out of all positively predicted results.

###  2.5. <a name='5.2.5.F1Scorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.f1_score.htmlsklearn.metrics.f1_score'></a>[5. 2. 5. F1 Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.f1_score.html#sklearn.metrics.f1_score)
`F1 Score` is the weighted average of both `Precision` and `Recall`.

###  2.6. <a name='5.2.6.BalancedAccuracyScorehttps:scikit-learn.orgstablemodulesgeneratedsklearn.metrics.balanced_accuracy_score.htmlsklearn.metrics.balanced_accuracy_score'></a>[5. 2. 6. Balanced Accuracy Score](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.balanced_accuracy_score.html#sklearn.metrics.balanced_accuracy_score)
The balanced accuracy calculates the average `Recall` for each class.

###  2.7. <a name='ConfusionMatrix'></a>5. 2. 7. Confusion Matrix
`Confusion matrix` is a table with 4 different combinations of predicted and actual values.
