![Test Statistics](https://sites.nicholas.duke.edu/statsreview/files/2013/06/teststat2.png)

[In the case of two independent samples, our estimate is the difference between the two sample means.](https://sites.nicholas.duke.edu/statsreview/means/welch/)  The hypothesized value is the difference we hypothesize between the two true population means—this is often zero (to test whether there IS a difference or not between the means of the two populations).

![t-statistics](https://sites.nicholas.duke.edu/statsreview/files/2013/06/twosample.png)

***Assumptions of a Two Independent Sample Comparison of Means Test with Unequal Variance (Welch’s t-test)***
In a two independent sample comparison of mean test (with unequal variance), we assume the following:
1.  Populations of concern are normally distributed.
2.  Observations are independent within and between samples.

### [T-Test Assumptions](https://www.investopedia.com/ask/answers/073115/what-assumptions-are-made-when-conducting-ttest.asp)
1. Continuous or ordinal :the scale of measurement applied to the data collected follows a continuous or ordinal scale
2. Random sampling: that the data is collected from a representative, randomly selected portion of the total populatio
3. The third assumption is the data, when plotted, results in a normal distribution, bell-shaped distribution curve. When a normal distribution is assumed, one can specify a level of probability (alpha level, level of significance, p) as a criterion for acceptance. In most cases, a 5% value can be assumed.
4. The fourth assumption is a reasonably large sample size is used. A larger sample size means the distribution of results should approach a normal bell-shaped curve.
5. The final assumption is homogeneity of variance. Homogeneous, or equal, variance exists when the standard deviations of samples are approximately equal.

### [Welch's Test v.s Student t-test](https://www.statisticshowto.com/welchs-test-for-unequal-variances/)

1. The null hypothesis for the test is that the means are equal.
2. The alternate hypothesis for the test is that means are not equal.

Welch’s t-test, unlike Student’s t-test, **does not have the assumption of equal variance** (however, both tests have the assumption of normality). When two groups have equal sample sizes and variances, Welch’s tends to give the same result as Student’s. However, when sample sizes and variances are unequal, Student’s t-test is quite unreliable; Welch’s tends perform better.

Welch’s t-test returns the same result as the t-test even if the variances are equal (this however, is not true for small sample sizes, where Welch’s performance is questionable)

[***Welch's t-test performs better than Student's t-test whenever sample sizes and variances are unequal between groups, and gives the same result when sample sizes and variances are equal***.](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html)

Welch's test (AKA, Satterwaite’s test, or the Smith/Welch/Satterwaite test, or the Aspin-Welch test, or the unequal variances t-test)

### [***one sample t-test***](http://kokminglee.125mb.com/math/ttest1.html#up)
Assumptions 
1. The variable X is continuous. 
2. X is distributed normally with mean μ and variance σ2.
3. The variance is unknown.
4. The sample size n is small and this is often taken to be less than 30 observations or data points.

![T-statistics](http://kokminglee.125mb.com/picture/ttestformula.gif)

When the population mean X is replaced by its sample mean x and the unknown variance with sn-1 then we usually write the statistic in (1) above with a small t as follow: (estimator – parameter of interest) / (estimated standard deviation of the estimator). The idea of this t-test is that when the difference between the estimator and the parameter of interest is large when compared to the standard deviation of the estimator then the estimator is more likely to be different from the parameter of interest. If our difference of interest is no larger than the estimate of the errors involved then the difference is not meaningful. In another word, the null hypothesis of no difference is more likely to be rejected when the t statistic is large.

![t-statistics for sample](http://kokminglee.125mb.com/picture/ttestformula2.gif)

###  Two-sample t-test

### [Linear Regression terms](http://kokminglee.125mb.com/math/linearreg.html)
1. Line of best fit (trend line): we can use it to predict or estimate missing values. Thus, we can use the equation for **interpolation** (estimating inside the range of the sample). **Extrapolation** will not always give us reliable results especially when the given x and y are "far away" from your sample.
2. regression coefficient: b is known as the regression coefficient of y on x, y-intercept
3. covariance, variance, standard deviation
4. Independent variable (input feature, feature variables, control variables), Dependent variable (target variable)


### [Measure of Central tendency: mean, median, and mode](http://kokminglee.125mb.com/math/mmmean.html)

1. Type of Variable	Best measure of central tendency
2. Nominal	Mode
3. Ordinal	Median
4. Interval/Ratio (not skewed)	Mean
5. Interval/Ratio (skewed)	Median

### tests of normality
### z-statistic