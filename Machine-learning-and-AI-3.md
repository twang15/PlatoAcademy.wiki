### [Model Stability](https://www.quora.com/What-is-stability-in-the-context-of-machine-learning)
Stability of a learning algorithm refers to the changes in the output of the system when we change the training dataset.

A learning algorithm is said to be stable if the learned model doesn’t change much when the training dataset is modified. It’s important to notice the word “much” in this definition. That’s the part about putting an upper bound. A model changes when you change the training set. That’s just how it is! But it shouldn’t change more than a certain threshold regardless of what subset you choose for training. If it satisfies this condition, it’s said to be “stable”.

Mathematically speaking, there are many ways of determining the stability of a learning algorithm. Some of the common methods include hypothesis stability, error stability, leave-one-out cross-validation stability, and a few more. The goal of all these different metrics is to put a bound on the generalization error. 

### [Over-fitting](https://prateekvjoshi.com/2013/06/09/overfitting-in-machine-learning/)
overfitting occurs when our model tries to memorize the training data as opposed to try to generalize from patterns observed in the training data.

For example, let’s say if the number of parameters in our model is greater than the number of datapoints in our training dataset. In this case, a learning model can predict the output for training data by simply memorizing the entire training dataset.


### [Variations on Cross-Validation](https://machinelearningmastery.com/k-fold-cross-validation/)
There are a number of variations on the k-fold cross validation procedure.

**Train/Test Split**: Taken to one extreme, k may be set to 2 (not 1) such that a single train/test split is created to evaluate the model.

**LOOCV**: Taken to another extreme, k may be set to the total number of observations in the dataset such that each observation is given a chance to be the held out of the dataset. This is called leave-one-out cross-validation, or LOOCV for short.

**Stratified**: The splitting of data into folds may be governed by criteria such as ensuring that each fold has the same proportion of observations with a given categorical value, such as the class outcome value. This is called stratified cross-validation.

**Repeated**: [This is where the k-fold cross-validation procedure is repeated n times, where importantly, the data sample is shuffled prior to each repetition, which results in a different split of the sample.](https://machinelearningmastery.com/repeated-k-fold-cross-validation-with-python/)
* * [**Repeated stratified 10-fold cross-validation is a best practice for classification.**](https://machinelearningmastery.com/data-preparation-without-data-leakage/)
* * The approach is suited for small- to modestly-sized datasets and/or models that are not too computationally costly to fit and evaluate. This suggests that the approach may be appropriate for linear models and not appropriate for slow-to-fit models like deep learning neural networks.
* * Importantly, each repeat of the k-fold cross-validation process must be performed on the same dataset split into different folds.
* * The estimate of model performance via single run k-fold cross-validation can be noisy.
* * The outer CV is to accurately evaluate the performance of the learned model, so that it is reliable to compare different models (i.e., to conclude which model (decision tree or random forest or SVM or logistic regression) performs the best. Outer CV is equivalent to evaluate the performance of a learned model (trained on training set) on the testing set for train-test split, but it performs multiple times instead of once.
* * The inner CV is to accurately evaluate the performance of different hyper-parameters (or/and feature selection) with multiple tests, so as to select the optimal <hyper-parameters, feature sets> combinations reliably. Not just evaluate the performance of a configuration (hyper-parameter + feature set) once, but instead multiple times and calculate the average the performance numbers as the estimated performance.

**Nested**: [This is where k-fold cross-validation is performed within each fold of cross-validation, often to perform hyperparameter tuning during model evaluation. This is called nested cross-validation or double cross-validation.](https://machinelearningmastery.com/nested-cross-validation-for-machine-learning-with-python/)
* How the final model is configured w/ Nested CV?
* 1. An algorithm is selected based on its performance on the outer loop of nested cross-validation.
* 2. Then the inner-procedure is applied to the entire dataset.
* 3. The hyperparameters found during this final search are then used to configure a final model.
* 4. The final model is fit on the entire dataset.

### [Relationship between Hyper-parameter tuning, Feature selection, and Cross-validation](https://stats.stackexchange.com/questions/264533/how-should-feature-selection-and-hyperparameter-optimization-be-ordered-in-the-m)
1. In practice that may not really be feasible though. In general, if you cannot afford to evaluate all the possible combinations, I'd recommend:
* Very loosely optimize hyperparameters, just to make sure you don't assign extremely bad values to some hyperparameters. This can often just be done by hand if you have a good intuitive understanding of your hyperparameters, or done with a very brief hyperparameter optimization procedure using just a bunch of features that you know to be decently good otherwise.
* Feature selection, with hyperparameters that are maybe not 100% optimized but at least not extremely terrible either. If you have at least a somewhat decently configured machine learning algorithm already, having good features will be significantly more important for your performance than micro-optimizing hyperparameters. Extreme examples: If you have no features, you can't predict anything. If you have a cheating feature that contains the class label, you can perfectly classify everything.
* Optimize hyperparameters with the features selected in the step above. This should be a good feature set now, where it actually may be worth optimizing hyperparams a bit.
2. To address the additional question that Nikolas posted in the comments, concering how all these things (feature selection, hyperparameter optimization) interact with k-fold cross validation: I'd say it depends. Whenever you use data in one of the folds for anything at all, and then evaluate performance on that same fold, you get a biased estimate of your performance (you'll overestimate performance). So, if you use data in all the folds for the feature selection step, and then evaluate performance on each of those folds, you'll get biased estimates of performance for each of them (which is not good). Similarly, if you have data-driven hyperparameter optimization and use data from certain folds (or all folds), and then evaluate on those same folds, you'll again get biased estimates of performance. Possible solutions are:
* Repeat the complete pipeline within every fold separately (e.g. within each fold, do feature selection + hyperparameter optimization and training model). Doing this means that k-fold cross validation gives you unbiased estimates of the performance of this complete pipeline.
* Split your initial dataset into a ''preprocessing dataset'' and a ''train/test dataset''. You can do your feature selection + hyperparameter optimization on the ''preprocessing dataset''. Then, you fix your selected features and hyperparameters, and do k-fold cross validation on the ''train/test dataset''. Doing this means that k-fold cross validation gives you unbiased estimates of the performance of your ML algorithm given the fixed feature-set and hyperparameter values.
* Note how the two solutions result in slightly different estimates of performance. Which one is more interesting depends on your use-case, depends on how you plan to deploy your machine learning solutions in practice. If you're, for example, a company that intends to have the complete pipeline of feature selection + hyperparameter optimization + training running automatically every day/week/month/year/whatever, you'll also be interested in the performance of that complete pipeline, and you'll want the first solution. If, on the other hand, you can only afford to do the feature selection + hyperparameter optimization a single time in your life, and afterwards only somewhat regularly re-train your algorithm (with feature-set and hyperparam values fixed), then the performance of only that step will be what you're interested in, and you should go for the second solution
* Final model: CV is generally used just to get a good estimate of performance. You typically wouldn't directly start using any of the models trained in one of the sets of 𝐾−1 folds. If you find the performance as estimated through CV to be satisfactory, you'd run the complete pipeline once more on the full training dataset (including, again, feature selection and hyperparam tuning). The feature set + hyperparams + model you get from that is what you'd put "in production".

3. [Feature selection should be done after data splitting](https://stackoverflow.com/questions/56308116/should-feature-selection-be-done-before-train-test-split-or-after)

### [Feature selection and Multicollinearity](https://stats.stackexchange.com/questions/422692/are-feature-selection-methods-prone-to-multicollinearity)
1. At first, please remember, that multicollinearity is not a binary thing, therefore it can not be handled or not-handled as 0 and 1. Every method used to handle multicollinearity will handle it to some extent - better or worse - often risking removing of important variables, when the filter is stronger or just by bad luck. One may think about it as of a trade-off and every cure at some point might be worse than disease. This is the reason of such articles as Performance of some variable selection methods when multicollinearity is present, which give more complex, but better-than-general answers. **The main conclusion from their existence is that different methods may perform differently in different contexts.**
2. **PRACTICAL NOTE**: Sometimes is much easier just to run some things and then look how they performed. (Tao: use VIF to check multicollinearity after each RFE iteration)

### Odds, Odds ratio, log Odds ratio
![def](https://miro.medium.com/max/1006/0*VFWSY8ueFZYeyPwJ.png)

### SMOTE
1. What is SMOTE: **SMOTE is an over-sampling method and stands for Synthetic Minority Over-sampling Technique** . What it does is, it creates synthetic (not duplicate) samples of the minority class. Hence making the minority class equal to the majority class. SMOTE does this by selecting similar records and altering that record one column at a time by a random amount within the difference to the neighbouring records.
2. **SMOTE should be only applied to the training data.** Because by oversampling only on the training data, none of the information in the test data is being used to create synthetic observations, therefore, no information will bleed from test data into the model training.
3. **Do not use SMOTE before using feature selection methods.** Performing variable selection after using SMOTE should be done with some care because most variable selection methods assume that the samples are independent.
4. [Five SMOTE Techniques](https://towardsdatascience.com/5-smote-techniques-for-oversampling-your-imbalance-data-b8155bdbe2b5)
**SMOTE**
**SMOTE-NC**
**Borderline-SMOTE**
**SVM-SMOTE**
**ADASYN**

### Generalized Linear Model
1. Logistic Regression
2. Linear Regression
* Simple Linear Regression
* Multiple Linear Regression
3. Other models

### Linear models for t-test and ANOVA
### Saturated model, null model,
1. Deviance: the Null and Residual Deviance are very frequently reported. In contrast, the LL(proposed model) and LL(Null model) are not always reported.
* Residual Deviance: 2*(LL(Saturated Model) - LL(Proposed Model)). For this Chi-square test to work correctly, the Proposed Model and Saturated Model have to be **nested**.
* Null Deviance: 2*(LL(Saturated Model) - LL(Null Model)). The "2 times" makes the difference in these log-likelihoods have a Chi-squared distribution with degrees of freedom equal to the difference in the number of parameters.
* Difference in deviance: **Null deviance - Residual deviance**
* * can be used to calculate the p-value for the log-likehood R^2.
* * it is a Chi-square value with degrees of freedom equal to the difference in the number of parameters for the Proposed model and the null Model.
* Alternatively, we can calculate the significance of the R^2 directly by comparing the Proposed model to the Null Model, since the Null model is nested with the Proposed Model
* * 2*( LL(proposed model) - LL (Null model) ), the "2 times" part makes the difference in these log-likehood have a Chi-squared distribution with degrees of freedom equal to the difference in the number of model parameters.
* Why Saturated model can be ignored entirely when we do Logistic Regression:
* * [LL(Saturated model) is zero for Logistic regression](https://www.youtube.com/watch?v=9T0wlKdew6I)
2. For Generalized Linear Models, R^2 is the **effect size** and p-value is the statistical significance (whether it is by chance) for this **effect size**.
* R^2 = ( LL(Null model) - LL(Proposed Model) ) / ( LL(Null model) - LL(Saturated model) )
* Chi-square statistics for the p-value of R^2: Null deviance - Residual deviance = 2*(LL(Saturated Model) - LL(Null Model)) - 2*(LL(Saturated Model) - LL(Proposed Model)) = 2*( LL(proposed model) - LL (Null model) ), the "2 times" part makes the difference in these log-likehood have a Chi-squared distribution with degrees of freedom equal to the difference in the number of model parameters
3. Deviance Residual: Square root of "2* (LL(Saturated model, x_i) - LL (Saturated model, x_i) ), [**the deviance residuals represent the square root of the contribution that each data point has to the overall Residual Deviance**](https://www.youtube.com/watch?v=JC56jS2gVUE)
* Deviance Residuals are analogous to the residuals in ordinary least squares.
* Use deviance residual to identify outliers. 

### [Statistical Power](https://www.youtube.com/watch?v=Rsc5znwR5FA)
1. **Power: is the probability that we will correctly reject the null hypothesis**, namely, power is the probability that we will get a small p-value ( < 0.05 or less)
* when there is a lot overlap between the two distributions and we have a small sample size, we have relatively low power. We can increase Power by increasing the number of measurements we collect.
* Power analysis will tell us how many measurements we need to collect to have a good amount of power.

### [Power analysis](https://www.youtube.com/watch?v=VX_M3tIyiYk)
1. **We do a Power Analysis to avoid p-hacking**.
2. **A power analysis determines what sample size will ensure a high probability that we correctly reject the null hypothesis that there is no difference between the two groups.** In other words, if we use the Sample size recommended by the power analysis, we will know that, regardless of the p-value, we used enough data to make a good decision.
3. Power is affected by two main factors:
* How much overlap there is between the two distributions we want to identify with our study.
* The sample size: the number of measurements we collect from each group.
* a power of 0.8, meaning that we have at least 80% chance of correctly rejecting the null hypothesis.
4. Determine sample size by power analysis steps:
* Determine the power, a value between 0 and 1, usually 0.8
* Determine alpha (significance level), a value between 0 and 1, usually 0.05
* Determine the overlap, measure by d (effect size) = The estimated difference in the means / Pooled estimated standard deviations: affected by both population mean and standard deviation
* * one way to pool the estimated standard deviations, sqrt((s1^2 + s2^2) / 2) or sqrt ( (s1^2*(n1-1) + s2^2 *(n2-1)) / (n1-1 + n2 -1))
* * in general, the mean and the standard deviations can be estimated with prior data, a literature search, or in a worst case scenario, an educated guess.
* Use "Statistical power calculator" and inputs with the power, alpha, d, to obtain the recommended sample size.
