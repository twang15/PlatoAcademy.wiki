### Standard deviation and Standard Error
* subject: the object to measure or observe
* sample: a set of observations/measures of a subject
* SD: quantifies the variation within a set of measurements (sample)
* SE: Quantifies the variation in the means from multiple sets of measurements (several samples)
* The confusing thing is that SE can be estimated from a single set of measurements, even though it describes the means from multiple sets. Thus, even if you only have a single set of measurements, you are often given the option to plot the SE. In almost all cases, you should plot the SD, since graphs are usually intended to describe the data that you measured.

t-statistic is the ratio of the departure of the estimated value of a parameter from its hypothesized value to its standard error

### [The mean and SD of the sample mean](https://stats.libretexts.org/Bookshelves/Introductory_Statistics/Book%3A_Introductory_Statistics_(Shafer_and_Zhang)/06%3A_Sampling_Distributions/6.01%3A_The_Mean_and_Standard_Deviation_of_the_Sample_Mean)
* The sample mean is a random variable; as such it is written  𝑋¯ , and  𝑥¯  stands for individual values it takes.
* As a random variable the sample mean has a probability distribution, a mean  μ𝑋¯ , and a standard deviation  σ𝑋¯ .
* There are formulas that relate the mean and standard deviation of the sample mean to the mean and standard deviation of the population from which the sample is drawn.

### **Residual evaluation**: mean absolute residual error (MAE)
[Judging Model Quality by Residuals](https://www.cs.cmu.edu/~schneide/tut5/node41.html)
That means the model is fit using all the data points and the prediction for each data point is compared with its actual output. The absolute value of each error is taken and the mean of those values is computed to arrive at the mean absolute residual error. Models with lower values of this measure are deemed to be better.

### Cross-validation, holdout method, k-fold cross-validation, leave-one-out (LOO) cross-validation
[K-fold cross validation taken to its logical extreme, with K equal to N, the number of data points in the set. That means that N separate times, the function approximator is trained on all the data except for one point and a prediction is made for that point.](https://www.cs.cmu.edu/~schneide/tut5/node42.html)

**Cross validation is a model evaluation method that is better than residuals**. 

The problem with residual evaluations is that they do not give an indication of how well the learner will do when it is asked to make new predictions for data it has not already seen. **Cross Validation** is a very useful technique for assessing the effectiveness of your model, particularly in cases where you need **to mitigate overfitting**. It is also of use **in determining the hyper parameters** of your model, **in the sense that which parameters will result in lowest test error**. 


**Evaluation of Residual**: only gives us an idea about how well our model does on data used to train it. Now its possible that the model is underfitting or overfitting the data. So, the problem with this evaluation technique is that it does not give an indication of how well the learner will generalize to an independent/ unseen data set. 

**holdout method** suffers from issues of high variance. This is because it is not certain which data points will end up in the validation set and the result might be entirely different for different sets.

As there is never enough data to train your model, removing a part of it for validation poses a problem of **underfitting**. By reducing the training data, we risk losing important patterns/ trends in data set, which in turn increases error induced by **bias**. **K-Fold cross-validation**: **significantly reduces bias as we are using most of the data for fitting, and also significantly reduces variance as most of the data is also being used in validation set**. 

**Stratified K Fold**: a slight variation in the K Fold cross validation technique is made, such that each fold contains approximately the same percentage of samples of each target class as the complete set, or in case of prediction problems, the mean response value is approximately equal in all the folds. 

[Non-exhaustive cross validation method](https://towardsdatascience.com/cross-validation-in-machine-learning-72924a69872f): These (holdout, K-fold CV, Stratified K-Fold CV) do not compute all ways of splitting the original sample, i.e. you just have to decide how many subsets need to be made. 

**Leave-P-Out Cross Validation**: This approach leaves p data points out of training data, i.e. if there are n data points in the original sample then, n-p samples are used to train the model and p points are used as the validation set. This is repeated for all combinations in which original sample can be separated this way, and then the error is averaged for all trials, to give overall effectiveness. _This method is exhaustive in the sense that it needs to train and validate the model for all possible combinations, and for moderately large p, it can become computationally infeasible._

**Leave-One-Out Cross Validation**: A particular case of this method is when p = 1. This is known as Leave one out cross validation. This method is generally preferred over the previous one because it does not suffer from the intensive computation, as number of possible combinations is equal to number of data points in original sample or n.

### [K-fold CV implementation in Scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.LeaveOneOut.html)
LeaveOneOut() is equivalent to KFold(n_splits=n) and LeavePOut(p=1) where n is the number of samples. Due to the high number of test sets (which is the same as the number of samples) this cross-validation method can be very costly. For large datasets one should favor KFold, ShuffleSplit or StratifiedKFold.

### LOOCV for Evaluating Machine Learning Algorithms
[Given the improved estimate of model performance, LOOCV is appropriate when an accurate estimate of model performance is critical.](https://machinelearningmastery.com/loocv-for-evaluating-machine-learning-algorithms/) 
Once models have been evaluated using LOOCV and a final model and configuration chosen, a final model is then fit on all available data and used to make predictions on new data.

### Hyperparameters
Each machine learning algorithm includes one or more hyperparameters that allow the algorithm behavior to be tailored to a specific dataset.

[This highlights that the k-fold cross-validation procedure is used both in the selection of model hyperparameters to configure each model and in the selection of configured models.](https://machinelearningmastery.com/nested-cross-validation-for-machine-learning-with-python/)

### [How to Configure the Final Model?](https://machinelearningmastery.com/nested-cross-validation-for-machine-learning-with-python/)
1. An algorithm is selected based on its performance on the outer loop of nested cross-validation.
2. Then the inner-procedure is applied to the entire dataset.
3. The hyperparameters found during this final search are then used to configure a final model.
4. The final model is fit on the entire dataset.

### [Leave-pair-out and ROC curve for binary classification](https://towardsdatascience.com/understanding-8-types-of-cross-validation-80c935a4976d)
A variant of LpOCV with p=2 known as leave-pair-out cross-validation has been recommended as a nearly unbiased method for estimating the area under ROC curve of a binary classifier.

[Stratified k-fold cross-validation solved the problem of an imbalanced dataset](https://towardsdatascience.com/understanding-8-types-of-cross-validation-80c935a4976d)

[It is necessary to make it clear that, the aim of CV is not to get one or multiple trained models for inference, but to estimate an unbiased generalization performance.](https://weina.me/nested-cross-validation/) 

# Feature selection Methods
![feature selection](https://michael-fuchs-python.netlify.app/post/2019-09-27-wrapper-methods_files/p20s1.png)
