### [One sample t-test](https://libguides.library.kent.edu/SPSS/OneSampletTest)
0. The One Sample t Test determines whether the sample mean is statistically different from a known or hypothesized population mean. The One Sample t Test is a parametric test.
1. Alias: Single Sample t Test
2. Common uses:
* Statistical difference between a sample mean and a known or hypothesized value of the mean in the population.
* Statistical difference between the sample mean and the sample midpoint of the test variable.
* Statistical difference between the sample mean of the test variable and chance.
* * This approach involves first calculating the chance level on the test variable. The chance level is then used as the test value against which the sample mean of the test variable is compared.
* Statistical difference between a change score and zero.
* * This approach involves creating a change score from two variables, and then comparing the mean change score to zero, which will indicate whether any change occurred between the two time points for the original measures. If the mean change score is not significantly different from zero, no significant change occurred.
3. Limitation: The One Sample t Test can only compare a single sample mean to a specified constant. It can not compare sample means between two or more groups. 
4. Assumptions:
* Test variable that is continuous (i.e., interval or ratio level)
* Scores on the test variable are independent (i.e., independence of observations)
* * There is no relationship between scores on the test variable
* * Violation of this assumption will yield an inaccurate p value
* Random sample of data from the population
* Normal distribution (approximately) of the sample and population on the test variable
* * Non-normal population distributions, especially those that are thick-tailed or heavily skewed, considerably reduce the power of the test
* * Among moderate or large samples, a violation of normality may still yield accurate p values
* **Homogeneity of variances** (i.e., variances approximately equal in both the sample and population)
* No outliers
5. Hypothesis: The null hypothesis (H0) and (two-tailed) alternative hypothesis (H1) of the one sample T test can be expressed as:
* H0: µ = x_bar  ("the sample mean is equal to the [proposed] population mean")
* H1: µ ≠ x_bar  ("the sample mean is not equal to the [proposed] population mean"), where µ is a constant proposed for the population mean and x_bar is the sample mean.
6. Report:
* p-value: There is a significant difference in mean height between the sample and the overall adult population (p < .001).
* CI: The average height of the sample is about 1.5 inches taller than the overall adult population average.

### [One-Way ANOVA](https://libguides.library.kent.edu/SPSS/OneWayANOVA)
1. One-Way ANOVA ("analysis of variance") compares the means of two or more independent groups in order to determine whether there is statistical evidence that the associated population means are significantly different. One-Way ANOVA is a parametric test.
2. Aliases
* One-Factor ANOVA
* One-Way Analysis of Variance
* Between Subjects ANOVA
3. The variables used in this test are known as:
* Dependent variable
* Independent variable (also known as the grouping variable, or factor)
* * This variable divides cases into two or more mutually exclusive levels, or groups
4. Common Uses
* Statistical differences among the means of two or more groups
* Statistical differences among the means of two or more interventions
* Statistical differences among the means of two or more change scores
5. Assumptions:
* Dependent variable that is continuous (i.e., interval or ratio level)
* Independent variable that is categorical (i.e., two or more groups)
* Cases that have values on both the dependent and independent variables
* Independent samples/groups (i.e., independence of observations)
* * There is no relationship between the subjects in each sample. This means that:
* * subjects in the first group cannot also be in the second group
* * no subject in either group can influence subjects in the other group
* * no group can influence the other group
* Random sample of data from the population
* Normal distribution (approximately) of the dependent variable for each group (i.e., for each level of the factor)
* * Non-normal population distributions, especially those that are thick-tailed or heavily skewed, considerably reduce the power of the test
* * Among moderate or large samples, a violation of normality may yield fairly accurate p values
* Homogeneity of variances (i.e., variances approximately equal across groups)
* * When this assumption is violated and the sample sizes differ among groups, the p value for the overall F test is not trustworthy. These conditions warrant using alternative statistics that do not assume equal variances among populations, such as the **Browne-Forsythe or Welch statistics**. When the normality, homogeneity of variances, or outliers assumptions for One-Way ANOVA are not met, you may want to run the **nonparametric Kruskal-Wallis** test instead.
* * When this assumption is violated, regardless of whether the group sample sizes are fairly equal, the results may not be trustworthy for post hoc tests. When variances are unequal, post hoc tests that do not assume equal variances should be used (e.g., **Dunnett’s C**).
* No outliers
6. Researchers often follow several **rules of thumb for one-way ANOVA**:
* Each group should have at least 6 subjects (ideally more; inferences for the population will be more tenuous with too few subjects)
* **Balanced designs** (i.e., same number of subjects in each group) are ideal; extremely unbalanced designs increase the possibility that violating any of the requirements/assumptions will threaten the validity of the ANOVA F test
7. Hypothesis: The null and alternative hypotheses of one-way ANOVA can be expressed as:

* H0: µ1 = µ2 = µ3  = ...   = µk   ("all k population means are equal")
* H1: At least one µi different  ("at least one of the k population means is not equal to the others"), where µi is the population mean of the ith group (i = 1, 2, ..., k)
8. Test Statistic: [F and calculation formula](https://libguides.library.kent.edu/SPSS/OneWayANOVA)

### [Descriptive statistics for continuous variables](https://libguides.library.kent.edu/SPSS/ExploringData)
1. Descriptive statistics
* * How many observations were there? How many cases had missing values? (N valid; N missing)
* * Where is the "center" of the data? (Mean, median)
* * Where are the "benchmarks" of the data? (Quartiles, percentiles)
* * How spread out is the data? (Standard deviation/variance)
* * What are the extremes of the data? (Minimum, maximum; Outliers)
* * What is the "shape" of the distribution? Is it symmetric or asymmetric? Are the values mostly clustered about the mean, or are there many values in the "tails" of the distribution? (Skewness, kurtosis)
2. [Test of Normality](https://libguides.library.kent.edu/SPSS/Explore)
* **Kolmogorov-Smirnov (K-S)** is a **nonparametric** test. It technically can be used to test if the data come from a known, specific distribution (not just the normal distribution). Its **null hypothesis** is that the data come from the specified distribution; the alternative hypothesis is that the data do not come from the specified distribution.
* **Shapiro-Wilk is a parametric test**. Its null hypothesis is that the sample was drawn from a normal distribution; its alternative hypothesis is that the sample was not drawn from a normal distribution.
3. Interpretation of p-value: To emphasize, a sufficiently small p-value **implies**,** but does not prove**, that the data is not normally distributed. Conversely, a large p-value **does not prove** that the data is normally distributed. It only tells us that there's not enough evidence to convince us that the data is non-normal.
4. **In general, you should never rely on the results of these hypothesis tests alone; you should always use other sources (especially graphs) to support or refute a claim of normality.** You should also consider your sample size and any scientific background about your problem that is relevant. Keep in mind that the Shapiro-Wilk test is very sensitive to even trivial deviations in normality when the sample size is large. That is, if your sample size is very large, it is quite possible that the Shapiro-Wilk test may come back significant, even if the deviations from normality are very small.
5. Plots to help:
* **Normal Q-Q** (or Quantile-Quantile) Plot compares the observed quantiles of the data (depicted as dots/circles) with the quantiles that we would expect to see if the data were normally distributed (depicted as a solid line). If the data is approximately normally distributed, the points will be on or close to the line. When looking at a Q-Q plot, you should look for points that stray far from the line of expected values, as well as trends in the observed values.
* **Boxplots** will give you a better look at outliers and the location of your quantiles; 
* **histograms** allow you to easily visualize the distribution of your data. Both tools can help you decide if there are departures from normality in your data, and if they are severe enough to warrant concern.
6. **z-score** is simply an observation that has been centered about its mean and scaled to its standard deviation. The end result is a standardized version of the variable, whose units are now in terms of "standard deviation units". (A Z score of 1 means that it is one standard deviation above the mean; a Z score of -1 means that it is one standard deviation below the mean.)
7. Example:
* ![QQ plot](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_explore_normality_q-q-plot-example.PNG)
* ![Box plot grouped by levels of the factor](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_v23_explore_boxplots_dependents-together_2-numeric_1-factor.png)
* ![Histogram with Normal Overlay](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_frequencies_continuous_example_histogram_normal-overlay-1.PNG)
* ![no layer](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_compare-means_example-1_report.PNG)
* ![one layer](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_compare-means_example-2_report.PNG)
* ![two layers](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_compare-means_example-3_report.PNG)

### [Descriptive statistics for categorical variables](https://libguides.library.kent.edu/SPSS/ExploringData)
1. Questions
* * How many cases were in each category? (Counts)
* * What proportion of the cases were in each category? (Percentage, valid percent, cumulative percent)
* * What was the most frequently occurring category (i.e., the category with the most observations)? (Mode)
2. Plots
* To describe a **single categorical variable**, we use frequency tables.
* * ![Frequency table](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_frequencies_categorical_example_table.PNG)
* * ![bar chart](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_frequencies_categorical_example_bar-chart.PNG)
* [To describe the relationship between **two categorical variables**](https://libguides.library.kent.edu/SPSS/Crosstabs), we use a special type of table called a cross-tabulation (or "crosstab" for short or Two-way table or Contingency table)
* * ![Square table](https://lgimages.s3.amazonaws.com/data/imagemanager/68594/spss_crosstabs_genderalcohol_opt.png)
* * ![Long table](https://lgimages.s3.amazonaws.com/data/imagemanager/68594/spss_crosstabs_classgender_opt.png)
* * ![wide table](https://lgimages.s3.amazonaws.com/data/imagemanager/68594/spss_crosstabs_gendersmoke_opt.png)
* * ![simple](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_crosstabs_example-1_crosstabulation.PNG)
* * ![CROSSTABS WITH LAYER VARIABLE](https://s3.amazonaws.com/libapps/accounts/2515/images/spss_crosstabs_example-3_results.PNG)


### 

### Mutual exclusion, correlation, independence


### Fisher’s exact test
### correlation vs. independence

### Bayesian Neural Network



### Chi-square test goodness of fit
### [Chi-square test of independence used in feature selection](https://machinelearningmastery.com/chi-squared-test-for-machine-learning/)

Comparisons between two groups were performed by 2-samplet test or Mann–Whitney U test with respect to data distribution in measurement data, and χ2 test in enumeration data

### P-value and Non parametric test
### Forest plot
### Hierarchical Clustering and Correlation HeatMap
### AUC and its confidence interval

### [Logistic Regression](https://reneshbedre.github.io/blog/logit.html)
1. Feature selection, etc
2. https://lulab1.gitbook.io/training/part-ii.-machine-learning-skills/2.feature-selection

### [Monte Carlo Simulation](https://www.youtube.com/watch?v=OgO1gpXSUzU)

### Variance Inflation, Correlation Coefficient and Covariance
### Independence and Correlation
### ANOVA and Regression relationship

### z-statistic
### Monte Carlo Simulation
http://jpktd.blogspot.com/2013/04/debugging-multiple-testing-p-value.html

### ANOVA