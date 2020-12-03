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
5. R2 = Explained Variation of the model / Total variation of the model, **One problem with this R²** is that it cannot decrease as you add more independent variables to your model, it will continue increasing as you make the model more complex, even if these variables don’t add anything to your predictions (like the example of the number of siblings). For this reason, the **adjusted R²** is probably better to look at if you are adding more than one variable to the model, since it only increases if it reduces the overall error of the predictions.
6. [Quality of fit: adjusted R², RMSE, Residuals and Residual Normality test, Trend line, p-values](https://www.datacamp.com/community/tutorials/linear-regression-R)
7. [Linear regression in R ](https://www.datacamp.com/community/tutorials/linear-regression-R)
8. [Cook distance, outliers, influential data points](https://stats.stackexchange.com/questions/164099/removing-outliers-based-on-cooks-distance-in-r-language)
9. [Cook distance's cut-off value](https://stats.stackexchange.com/questions/87962/cooks-distance-cut-off-value):  In other words, use whichever threshold you like—you are only refitting the model as a check, not as the 'true' version. If you think that other people will be sufficiently concerned about the potential outliers, you could report both model fits.
10. [**Control for variables and residual confounding**](https://stats.stackexchange.com/questions/17336/how-exactly-does-one-control-for-other-variables): a concern in most observational studies - that we have controlled imperfectly, and our answer, while close to right, isn't exact.
11. [Partialling-out (regress out) w/ an example in R](https://stats.stackexchange.com/questions/17336/how-exactly-does-one-control-for-other-variables)
12. [Reverse Causality, Residual Confounding](https://sphweb.bumc.bu.edu/otlt/MPH-Modules/BS/BS704-EP713_Confounding-EM/BS704-EP713_Confounding-EM4.html#:~:text=Residual%20confounding%20is%20the%20distortion,or%20analysis%20of%20a%20study.)
13. [F-test for linear regression](http://facweb.cs.depaul.edu/sjost/csc423/documents/f-test-reg.htm)

### Interpretation of Linear Regression
1. [R-squared, P-value, t-value, standard Error](https://dss.princeton.edu/online_help/analysis/interpreting_regression.htm)
2. [Quality of fit: adjusted R², RMSE, Residuals and Residual Normality test, Trend line, p-values](https://www.datacamp.com/community/tutorials/linear-regression-R)

### [Measure of Central tendency: mean, median, and mode](http://kokminglee.125mb.com/math/mmmean.html)

1. Type of Variable	Best measure of central tendency
2. Nominal	Mode
3. Ordinal	Median
4. Interval/Ratio (not skewed)	Mean
5. Interval/Ratio (skewed)	Median

### [Research and Variable: measure, manipulate and control](https://statistics.laerd.com/statistical-guides/types-of-variable.php)
1. **Independent variable**: predictor variable, feature variable, experimental variable
2. **Dependent variable**: outcome variable, target variable
3. **Experimental research**: In experimental research, the aim is to manipulate an independent variable(s) and then examine the effect that this change has on a dependent variable(s). Since it is possible to manipulate the independent variable(s), experimental research has the advantage of enabling a researcher to identify a **cause and effect** between variables.
4. **Non-experimental research**: In non-experimental research, the researcher does not manipulate the independent variable(s). This is not to say that it is impossible to do so, but it will either be impractical or unethical to do so. Whilst it is not possible to identify the cause and effect between the variables, we can still examine the **association or relationship** between them.
5. **Categorical variables** (also known as discrete or qualitative variables): **Nominal variable**s are variables that have two or more categories, but which do not have an intrinsic order; **Dichotomous variables** are nominal variables which have only two categories or levels; **Ordinal variables** are variables that have two or more categories just like nominal variables only the categories can also be ordered or ranked.
6. **Continuous variables** (also known as quantitative variables): **Interval variables** are variables for which their central characteristic is that they can be measured along a continuum and they have a numerical value, So **the difference between 20°C and 30°C is the same as 30°C to 40°C**. However, temperature measured in degrees Celsius or Fahrenheit is NOT a ratio variable; **Ratio variables** are interval variables, but with the added condition that **0 (zero) of the measurement indicates that there is none of that variable**. So, temperature measured in degrees Celsius or Fahrenheit is not a ratio variable because 0°C does not mean there is no temperature. However, temperature measured in Kelvin is a ratio variable as 0 Kelvin (often called absolute zero) indicates that there is no temperature whatsoever. Other examples of ratio variables include height, mass, distance and many more. **The name "ratio" reflects the fact that you can use the ratio of measurements**. So, for example, a distance of ten metres is twice the distance of 5 metres.