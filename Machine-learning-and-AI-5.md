### [Bias and Variance](https://www.youtube.com/watch?v=EuBBz3bI-aA)
1. The inability for a machine learning method to model the true relationship is called bias, eg. using linear regression to model a non-linear relationship. 
- The ideal algorithm should perform well in both the training set (low bias) and perform similarly/consistently on both training and many testing sets (low variability)
- The trade-off between low bias and low variability (the sweet spot) with complex models (usually low bias) vs. simple models (usually low variability) can be achieved by several approaches
* * regularization
* * bagging
* * boosting
2. The difference in performance between datasets for the same model is called variance. High variability means performance varies a lot across datasets. Low variability means that performance is more consistent across datasets.
3. If a model fits the training dataset better than testing sets, it is called over-fitting on the training set, or simply over-fit.

### [Ridge regression](https://www.youtube.com/watch?v=Q81RR3yKn30)
1. By introducing a small amount of bias into the fitted model, Ridge regression can provide better long-term predictions (lower variance)
2. minimize: the sum of square residuals + lambda*(the slope)^2
* can be used to continuous input, continuous output
* can also be used to discrete (categorical) input to continuous output
* logistic regression: optimize the sum of the likelihoods + lambda*(slope)^2
* In general, Ridge Regression Penalty contains all of the parameters except for the y-intercept
3. Ridge Regression helps reduce variance by shrinking parameters and making our predictions less sensitive to them
* when the sample sizes are relatively small, the Ridge Regression can improve predictions made from new data (i.e., reduce variance) by making the predictions less sensitive to the Training Data
* The Ridge Regression Penalty is Lambda$*the sum of all squared parameters, except for the y-intercept
* Lambda is determined using Cross-validation
* Even when there isn't enough data to find the Least Squares parameter estimates, Ridge Regression can still find a solution with Cross validation and Ridge Regression Penalty.
* The Ridge regression is more biased compared to least square fit, but has much lower variance

### LASSO Regression
1. Penalty term: Lambda * |the slope|
* Lambda is any value greater than 0, and is determined using cross validation
* Like Ridge regression, LASSO Regression results in a line with a little bit of Bias but less variance than least squares
* Both Ridge and LASSO regression can be applied to complicated models that combine different types of data.
* Just like Ridge regression, LASSO regression penalty contains all of the estimated parameters except for the y-intercept.
* When Ridge and Lasso regression shrink parameters, they don't have to shrink them all equally.
2. Differences between Ridge and LASSO
* Ridge can only shrink the slope asymptotically close to 0 while LASSO Regression can shrink the slope all the way to 0.
* since LASSO can exclude useless variables from equations, it is a little better than Ridge at reducing the variance in models that contain a lot of useless variables. In contrast, Ridge Regression tends to do a little better when most variables are useful.
* Ridge regression shrinks the parameters (coefficients) but will not remove any of them. Works better when most variables are useful

![compare](https://github.com/twang15/PlatoAcademy/blob/master/Figures/Ridge-vs-Lasso.png)

3. Ridge regression penalty (L2 penalty), LASSO regression penalty (absolute penalty)

### [Elastic-Net Regression](https://www.youtube.com/watch?v=1dKRdX9bfIo)
1. When you have millions of parameters, you need certain regularization to estimate them
* the variables in this situation might be useful or useless, but one do not know in advance. Ridge or LASSO to choose?
* You don't need to choose, instead, just use Elastic Net regression

![ElasticNet](https://github.com/twang15/PlatoAcademy/blob/master/Figures/ElasticNet.png)

* As a hybrid between LASSO and Ridge, Elastic-Net Regression is especially good at dealing with situations when there are correlations between parameters.
* * LASSO Regression tends to pick just one of the correlated terms and eliminates others
* * Ridge Regression tends to shrink all of the parameters for the correlated variables
* * Elastic-Net groups and shrinks the parameters associated with the correlated variables and leaves them in equation or removes them all at once

### [GLMnet in R](https://www.youtube.com/watch?v=ctmNq7FgbvI)
![glmnet](https://github.com/twang15/PlatoAcademy/blob/master/Figures/glmnet.png)

* alpha: [0, 1]
* Elastic-net penalty: combine the strength of Ridge and LASSO
* when alpha is in (0, 1), we get a mixture of the two penalties that does a better job shrinking correlated variables than either Ridge or LASSO does on their own.
* [**lambda.min** is the value of λ that gives minimum mean cross-validated error](https://web.stanford.edu/~hastie/glmnet/glmnet_alpha.html)
* The other λ saved is **lambda.1se**, which gives the most regularized model such that error is within one standard error of the minimum.
* * In a statistical sense, it is indistinguishable from lambda.min but it results in a model with fewer parameters.

### [Stochastic Gradient Descent](https://www.youtube.com/watch?v=vMh0zPT0tLI)
1. Schedule: The way the Learning Rate changes from relatively large to relatively small
2. Mini-batch: using a mini-batch for each step takes the best of both worlds between using just one sample and all of the data at each step.
* similar to using all of the data, using a mini-batch can result in more stable estimates of the parameters in fewer steps
* like using just one sample per step, using a mini-batch is much faster than using all of the data
* SGD is just like GD except it only looks at one sample per step or a small subset (mini-batch) for each step
* SGD is great when we have tons of data and a lot of parameters.
* incremental and continual improvement with new data points

### [Random Forest](https://www.youtube.com/watch?v=J4Wdy0Wc_xQ)
1. Using a bootstrapped sample and considering only a subset of variables at each step results in a wide variety of trees.
* The diversity is what makes random forest more effective than individual decision trees.
* Bootstrapping the data plus using the aggregate to make a decision is called **bagging**
* Typically, about 1/3 of the original data does not end up in the bootstrapped dataset. This subset of the data is called **Out-of-Bag** data.
* The proportion of Out-of-Bag samples that were incorrectly classified is the **Out-of-Bag Error**.
2. [Missing value handling for Missing data in the original dataset used to create the random forest](https://www.youtube.com/watch?v=sQ870aTKqiM)
* For categorical features, use the "most_frequent" to impute missing values; for numerical features, use "median" or "mean" to impute
* build a random forest with the imputed dataset
* run the data through all the trees in the random forest and calculate proximity matrix
* recalculate the missing values. For categorical, use max(frequency * proximity weight) to impute the missing value; for numerical, use sum(proximity weight * each numerical values)
* iterate the last 3 steps until convergence is reached
3. Missing value handling for Missing data a new sample that you want to classify

### [AdaBoost](https://www.youtube.com/watch?v=LsK-xG1cLYA)
1. In a forest of trees made with AdaBoost, the trees are usually just a node and two leaves (a stump).
* Weak learners: Stump can only use one variable to make a decision and is technically "weak learners". (in RF, no limit on each individual tree's depth)
* Weighted vote: Different stumps have different weights in the final decision. (in RF, the weights are equal among different trees)
* Order: The order of stumps to be generated matters (in RF, the order does not matter)
* * the errors that the first stump makes influence how the second stump is made, etc.
2. How to boost
* In the beginning, all samples get the same weight 1/N
* Train stumps with only one feature
* Calculate Stump's Amount of say = 1/2 * log[(1-Total Error)/Total Error] for each stump
* Select the stump with highest purity or gini indexes and adjust sample weights:
* * New sample weight for samples misclassified: old sample weight * e^(amount of say)
* * New sample weight for samples correctly classified: old sample weight * e^(-amount of say) 
* Normalize new sample weights
* Prepare a new dataset
* * draw a random number between (0, 1), and treat the sample weights as a distribution and pick the sample where the random number falls.
* * insert the sample into a new dataset until N samples have been picked
* Go to the beginning and Use new normalized weights to train the next stump
3. How to predict
* weighted vote wins

### [Gradient Boost](https://www.youtube.com/watch?v=3CC4N4z3GJc)
1. Adaboost vs Gradient Boost
* Like Adaboost, Gradient boost builds fixed sized trees based on the previous tree's error, 
* but unlike AdaBoost, each tree can be larger than a stump.
* Like Adaboost, GB scales the trees, but GB scales all trees by the same amount
2. How to Gradient Boost (for regression)
* First, take the mean of the dependent variable
* Calculate the residuals (Pseudo residual)
* Build a tree with all features to predict the residuals instead of the original dependent variable
* Scale the tree's contribution to the final Prediction with a **learning rate**
* Predict the weight for each sample in the training set with current model
* for samples in the same leaf, replace pseudo residual with the average of their residuals
* Repeat until the maximum number of trees is reached or adding additional trees does not significantly reduce the size of the residuals

![GB](https://github.com/twang15/PlatoAcademy/blob/master/Figures/gradient-boost.png)

* Algorithm
![GB-alg](https://github.com/twang15/PlatoAcademy/blob/master/Figures/gradient-boost-algorithm.png)

3. [GB for classification](https://www.youtube.com/watch?v=StWY5QWMXCw): the target is the log(odds), and need to be translate into probability with e^log(odds) / (1+e^log(odds)). The algorithm is the same except for the Loss function and technical details to take advantage of the characteristics of the Loss function.
* start with just a leaf: which makes one prediction for every individual
* * the initial Prediction for every individual is log(odds)
* Build a tree with the residuals (Observed - Predicted) as the dependent variables
* Calculate the output values for each leaf with a formula: sum(residuals belonging to one leaf) / sum[ p * (1-p)], p is the predicted probability of previous tree
* Scale the output values with a Learning Rate
* Make prediction for each observation to get a new Predicted value
* Repeat until the maximum number of trees is reached or adding additional tree does not significantly reduce the size of the residuals
4. Gradient Boost usually uses trees with between 8 and 32 leaves
* logistic regression predicts the log(odds) = log(P/(1-P)], and P = e^log(odds) / [1+e^log(odds)]
* when doing logistic regression, the goal is to maximize the log(likelihood)
* or minimize -log(likehood)
* log(odds) = log[p/1-p], log(1-P) = -log(1+e^log(odds)]
* Loss function: -log(likelihood) = -[observed*log(P) + (1-observed)*log(1-P)] = -observed*log(odds) + log[1+e^log(odds)]
* derivative: d(-observed*log(odds) + log[1+e^log(odds)]) / d(log(odds) = -observed + e^log(odds) / [1+e^log(odds)] = -observed + P

![log-likelihood](https://github.com/twang15/PlatoAcademy/blob/master/Figures/log-likelihood.png)

* Pseudo residual: observed - [e^log(odds) / [1+e^log(odds)] ] =  observed - P
5. 

### [One-hot Encoding](https://stackoverflow.com/questions/54345667/onehotencoder-categorical-features-deprecated-how-to-transform-specific-column)
### [Why logistic regression is a linear model?](https://homes.cs.washington.edu/~marcotcr/blog/linear-classifiers/)
### [Cox proportional hazards with XGBoost and Shapley values](https://slundberg.github.io/shap/notebooks/NHANES%20I%20Survival%20Model.html)
### L1/L2 regularization
### [ML Glossary](https://ml-cheatsheet.readthedocs.io/en/latest/index.html)