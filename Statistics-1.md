### **RMSD/RMSE**
[The root-mean-square deviation (RMSD) or root-mean-square error (RMSE) is a frequently used measure of the differences between values (sample or population values) predicted by a model or an estimator and the values observed.](https://en.wikipedia.org/wiki/Root-mean-square_deviation)

### Residual, in-sample error, out-of-sample, error (prediction error)
These deviations are called residuals when the calculations are performed over the data sample that was used for estimation and are called errors (or prediction errors) when computed out-of-sample. 

RMSD is a measure of accuracy, to compare forecasting errors of different models for a particular dataset and not between datasets, as it is scale-dependent.[1]

RMSD is sensitive to outliers

### Coefficient of Determination (R^2) and Adjusted R2
[Adjusted R2 also indicates how well terms fit a curve or line, but adjusts for the number of terms in a model. ](https://www.statisticshowto.com/adjusted-r2/#:~:text=Adjusted%20R2%20is%20a,of%20terms%20in%20a%20model.)

![adjusted R2](https://www.statisticshowto.com/wp-content/uploads/2013/09/r-squared-adjusted.jpg)
one main difference between R2 and the adjusted R2: R2 assumes that every single variable explains the variation in the dependent variable. The adjusted R2 tells you the percentage of variation explained by only the independent variables that actually affect the dependent variable.

While values are usually positive, they can be negative as well. This could happen if your R2 is zero; After the adjustment, the value can dip below zero. This usually indicates that your model is a poor fit for your data. Other problems with your model can also cause sub-zero values, such as not putting a constant term in your model.

### Bias and Variance
[the variance in fitting the model tends to be higher if it is fitted to a small dataset, as it is more sensitive to any noise/sampling artifacts in the particular training sample used](https://stats.stackexchange.com/questions/154830/10-fold-cross-validation-vs-leave-one-out-cross-validation). This means that 10-fold cross-validation is likely to have a high variance (as well as a higher bias) if you only have a limited amount of data, as the size of the training set will be smaller than for LOOCV. Therefore, LOOCV is often better when the size of the dataset is small.

According to ISL, there is always a bias-variance trade-off between doing leave one out and k fold cross validation. In LOOCV(leave one out CV), you get estimates of test error with lower bias, and higher variance because each training set contains n-1 examples, which means that you are using almost the entire training set in each iteration. This leads to higher variance too, because there is a lot of overlap between training sets, and thus the test error estimates are highly correlated, which means that the mean value of the test error estimate will have higher variance.

The opposite is true with k-fold CV, because there is relatively less overlap between training sets, thus the test error estimates are less correlated, as a result of which the mean test error value won't have as much variance as LOOCV.

Leave-one-out cross-validation is approximately unbiased, because the difference in size between the training set used in each fold and the entire dataset is only a single pattern. 

### [population standard deviation and sample standard deviation](https://www.khanacademy.org/math/statistics-probability/summarizing-quantitative-data/variance-standard-deviation-population/a/calculating-standard-deviation-step-by-step#:~:text=Step%201%3A%20Find%20the%20mean,the%20number%20of%20data%20points.)
