### [Data leakage](https://machinelearningmastery.com/data-preparation-without-data-leakage/)
1. **Data leakage** refers to a problem where information about the holdout dataset, such as a test or validation dataset, is made available to the model in the training dataset. This leakage is often small and subtle but can have a marked effect on performance.
2. Solution
* 1. Split Data.
* 2. Fit Data Preparation on Training Dataset.
* 3. Apply Data Preparation to Train and Test Datasets.
* 4. Evaluate Models.
3. More generally, the entire modeling pipeline must be prepared only on the training dataset to avoid data leakage. **This might include data transforms, but also other techniques such feature selection, dimensionality reduction, feature engineering and more. **This means so-called “model evaluation” should really be called “modeling pipeline evaluation”.

### [Sensitivity Analysis for number of folds k for K-fold CV](https://machinelearningmastery.com/how-to-configure-k-fold-cross-validation/)
1. [Using K-fold CV to evaluate and compare the performance of different algorithms](https://machinelearningmastery.com/how-to-configure-k-fold-cross-validation/)

### [Recursive Feature Elimination in Practice](https://machinelearningmastery.com/rfe-feature-selection-in-python/)
