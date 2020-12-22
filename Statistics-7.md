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

### Fisher’s exact test
1. Most of the p-values we calculate are based on an assumption that our test statistic meets some distribution. These distributions are generally a good way to calculate p-values as long as assumptions are met. [Rather than come up with a theoretical probability based on a distribution, exact tests calculate a p-value empirically.](https://www.theanalysisfactor.com/what-is-an-exact-test/?utm_source=feedburner&utm_medium=email&utm_campaign=Feed%3A+theanalysisfactor+%28The+Analysis+Factor+Blog+Posts%29)
2. Exact tests calculate the empirical probability of getting an outcome as different or more from the null hypothesis as the outcome you observed in your data. That is the exact p-value.
3. [A general recommendation is to use Fisher’s exact test- instead of the chi-squared test - whenever more than 20 % of cells in a contingency table have expected frequencies < 5](https://towardsdatascience.com/fishers-exact-test-from-scratch-with-python-2b907f29e593)
4. Assumptions:
* The row and column totals are fixed, not random.
* Each observation is mutually exclusive - in other words each observation can only be classified in one cell.
5. Null hypothesis: the two categorical variables are independent. This could be translated equivalently into many formal or informal forms:
* The key is to understand what the independence means. Many are informal:
* * [The null hypothesis is that these two classifications are not different.](https://www.statsdirect.com/help/exact_tests_on_counts/fisher_exact.htm)
* * [The null hypothesis is that the relative proportions of one variable are independent of the second variable; in other words, the proportions at one variable are the same for different values of the second variable.](http://www.biostathandbook.com/fishers.html)
* * Knowing an observation is in a specific level of one category does not provide any information about its level in another category.
* * Knowing the outcome of a subject does not help to infer its exposure level.
* * The ratios/proportions of outcome is the same for exposure.
* [**the hypergeometric distribution is a result of both the assumption and null hypothesis.**](http://people.musc.edu/~bandyopd/bmtry711.11/lecture_07.pdf)
* [how assumptions and null hypothesis is used in the derivation of hypergeometric distribution of the test statistics, Video 11-15 min](https://www.youtube.com/watch?v=ooXQlYAdTI8)
* [how assumptions and null hypothesis is used in the derivation of hypergeometric distribution of the test statistics 2, Video 5-6 min](https://www.youtube.com/watch?v=risYGTzuL4Q)


### Mutual exclusion, correlation, independence
1. [The statistical independence means that the joint probabilities are equal to the product of the marginal probabilities](https://online.stat.psu.edu/stat504/node/83/): πij=P(Y=i,Z=j)=P(Y=i)P(Z=j) , i.e., πij=πi. * π.j , for all pairs of i, j. If the data are independent and we know the marginal totals, then we can determine the exact probabilities for each of the cells. **Independence may be expressed in other forms also, but for now we will use this definition.** Intuitively, independence means that the behavior of one variable, say Y, will not be impacted by the behavior of Z. In the Vitamin C example, independence will imply that whether or not a skier has vitamin C, will have nothing to do with whether or not he/she has cold.
* The two variable are independent
* The two variable does not have relationship.
* There is no relationship between the two variable
* There is no association between the two variable
* There is no difference in proportion between two exposure/treatment groups.
* There is no difference in outcome proportion between two exposure/treatment groups (levels of one factor).
2. [**Measure of association** (effect size)](https://online.stat.psu.edu/stat504/node/75/): When the null hypothesis of independence is rejected, the nature of dependence - **its direction and magnitude - needs to be measured.** A statistic that measures the direction and magnitude of the relationship between two variables is called an effect size or a measure of association. **Each of them has point estimate, confidence interval and hypothesis test** (equivalent to test of independence with chi-square).
* [**Difference in proportion**](https://online.stat.psu.edu/stat504/node/77/): One of the most intuitive measure of association is the difference in proportions which compares the relative frequency of important characteristic between two groups. δ=P(Z=1|Y=1)−P(Z=1|Y=2),
For diagnostic tests, the conditional probability that the diagnostic test is positive given that the subject has a disease is called **sensitivity**. The conditional probability that the diagnostic test is negative given that the subject does NOT have a disease is called **specificity**. **If variables are independent, difference of proportions equals 0.** The null hypothesis H0 : δ = 0 is equivalent to saying that two variables are independent. 
* Relative risk: a better measure of association than the difference in proportions when cell probabilities are close to 0 and 1. [**Relative risk has far more application in medical literature and epidemiology than difference of proportions.**](https://online.stat.psu.edu/stat504/node/78/). Testing H0 : ρ = 1 is equivalent to testing for independence in a 2 × 2 table.
* [Odds ratio: **Testing H0 : θ = 1 is equivalent to testing independence in 2 × 2 tables.**](https://online.stat.psu.edu/stat504/node/79/)
3. [Odds ratio, prospective study and retrospective study](https://online.stat.psu.edu/stat504/node/80/)
* A study is called **case-control** when **'cases' or diseased subjects** and '**controls' or comparable non-diseased subjects** are sampled from respective populations and then assessed on their risk-factor exposure status. Case-control study could be either retrospective or prospective. Both are observational study (but not experiment) and can only derive association but not causal relationship.
4. Comparison of correlation and independence
* Correlation: E[XY]=E[X]E[Y]
* Independence: pX,Y(x,y)= pX(x)pY(y) <=> pY|X(y|x)= pY(y). If X and Y are not independent, then they are dependent. If, in particular, Y is a function of X, then they always dependent. 
* If Y is a function of X, then they are not independent.
* If X and Y are independent, then they are also uncorrelated.
* In general, if X and Y are uncorrelated, then they can still be dependent. However, when the joint distribution of X and Y is Gaussian and they are uncorrelated, then X and Y are independent.
* Technically, [association refers to any relationship between two variables, whereas correlation is often used to refer only to a linear relationship between two variables.](https://analyse-it.com/docs/user-guide/multivariate/correlation)
* non-linear correlations (ordinal data): [Spearman's correlation and Kendall's tau-b. They are correlation statistics that do not assume linearity](https://stats.stackexchange.com/questions/49272/is-correlation-equivalent-to-association). They can be interpreted as indicating a monotonically increasing or decreasing bivariate pattern or, a correlation of the ranks.
* linear correlations (interval/ratio data): Pearson correlation, a measure of the strength of of the linear relationship between two random variables.
