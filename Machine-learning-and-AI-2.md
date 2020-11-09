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

The problem with residual evaluations is that they do not give an indication of how well the learner will do when it is asked to make new predictions for data it has not already seen.