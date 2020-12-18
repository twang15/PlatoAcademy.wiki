### [Paired t Test](https://libguides.library.kent.edu/SPSS/PairedSamplestTest)
1. Aliases:
* Dependent t Test
* Paired t Test
* Repeated Measures t Test
2. Test Variable: Dependent variable, or test variable (continuous), measured at two different times or for two related conditions or units
3. The purpose of the test is to determine whether there is statistical evidence that the mean difference between paired observations on a particular outcome is significantly different from zero.
4. Assumptions:
* Dependent variable that is continuous (i.e., interval or ratio level)
* * Note: The paired measurements must be recorded in two separate variables.
* Related samples/groups (i.e., dependent observations)
* * The subjects in each sample, or group, are the same. This means that the subjects in the first group are also in the second group.
* Random sample of data from the population
* **Normal distribution (approximately) of the difference** between the paired values
* * When testing assumptions related to normality and outliers, you must use a variable that represents the difference between the paired values - not the original variables themselves
* **No outliers in the difference** between the two related groups
5. Non-parametric equivalent: When one or more of the assumptions for the Paired Samples t Test are not met, you may want to run the nonparametric **Wilcoxon Signed-Ranks Test** instead.
* **W/O normality**: To compare paired means for continuous data that are not normally distributed, choose the nonparametric Wilcoxon Signed-Ranks Test.
* **Ordinal data**: To compare paired means for ranked data, choose the nonparametric Wilcoxon Signed-Ranks Test.

### [Unpaired-t test](https://libguides.library.kent.edu/spss/independentttest)
0. This is just for knowledge per se; in practice, [**Always use Welch's t-test instead of Student's t-test, regardless whether homogeneous variances hold**](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html). Paper: Why psychologists should by default use Welch’s t-test instead of Student’s t-test.
1. [Aliases to unpaired t-test](https://libguides.library.kent.edu/spss/independentttest)
* Independent t Test
* Independent Measures t Test
* Independent Two-sample t Test
* Student t Test
* Two-Sample t Test
* Uncorrelated Scores t Test
* Unpaired t Test
* Unrelated t Test
2. The variables used in unpaired t-test are known as:
* Dependent variable, or test variable
* Independent variable, or grouping variable
3. [Unpaired t-test Assumptions](https://libguides.library.kent.edu/spss/independentttest)
* Dependent variable that is continuous (i.e., interval or ratio level)
* Independent variable that is categorical (i.e., two or more groups)
* Cases that have values on both the dependent and independent variables
* Independent samples/groups (i.e., independence of observations)
* * There is no relationship between the subjects in each sample. This means that:
* * Subjects in the first group cannot also be in the second group
* * No subject in either group can influence subjects in the other group
* * No group can influence the other group
* * Violation of this assumption will yield an inaccurate p value
* Random sample of data from the population
* Normal distribution (approximately) of the dependent variable for each group
* * Non-normal population distributions, especially those that are thick-tailed or heavily skewed, considerably reduce the power of the test
* * Among moderate or large samples, a violation of normality may still yield accurate p values
* Homogeneity of variances (i.e., variances approximately equal across groups)
* * When this assumption is violated and the sample sizes for each group differ, the p value is not trustworthy. However, the Independent Samples t Test output also includes an approximate t statistic that is not based on assuming equal population variances. This alternative statistic, called the **Welch t Test statistic, may be used when equal variances among populations cannot be assumed**. The Welch t Test is also known an **Unequal Variance t Test** or **Separate Variances t Test**.
* No outliers
4. Always Use Welch t-test w/o assumption of Homogeneity of variances but w/ normality (normal distribution of dependent variable); when normality does not hold, use Mann-Whitney U Test (assure the shape of dependent variables are the same by plot).
5. Practices in python:
* [Unpaired Two sample t-test](https://www.statology.org/two-sample-t-test-python/), Welch t-test w/o Homogeneity of variances but w/ normality
* [Mann Whitney Two sample t-test](https://www.statology.org/mann-whitney-u-test-python/), non-parametric but w/ same shape (inspect by plot)
* [Paired Two sample t-test](https://www.statology.org/paired-samples-t-test-python/)
* [one sample t-test](https://www.statology.org/one-sample-t-test-python/)

### [Paired t-test vs. Unpaired t-test](https://www.technologynetworks.com/informatics/articles/paired-vs-unpaired-t-test-differences-assumptions-and-hypotheses-330826)
0. As for unpaired t-test, this is just for a knowledge per se; in practice, [**Always use Welch's t-test instead of Student's t-test**](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html). Paper: Why psychologists should by default use Welch’s t-test instead of Student’s t-test.
1. **Two-sample t-tests** are statistical tests used to compare the means of two populations. Also known as **Student’s t-tests**, their results are used to determine if there is **a significant difference between the mean of two samples** that is unlikely to be due to sampling error or random chance.
2. **A paired t-test** (also known as a **dependent or correlated t-test**) is a statistical test that compares the averages/means and standard deviations of two related groups to determine if there is a significant difference between the two groups. **Paired t-tests are considered more powerful than unpaired t-tests** because using the same participants or item eliminates variation between the samples that could be caused by anything other than what’s being tested.
3. assumptions of a paired t-test:
* The dependent variable is normally distributed ([the normality test should be done on the difference of the two group](https://libguides.library.kent.edu/SPSS/PairedSamplestTest))
* The observations are sampled independently
* The dependent variable is measured on an incremental level, such as ratios or intervals.
* The independent variables must consist of two related groups or matched pairs.
4. **Paired t-test** are used when **the same item or group is tested twice**, which is known as a repeated measures t-test.
5. **An unpaired t-test** (also known as an **independent t-test**) is a statistical procedure that compares the averages/means of two independent or unrelated groups to determine if there is a significant difference between the two.
6. Assumption of unpaired t-test:
* The dependent variable is normally distributed
* The observations are sampled independently
* The dependent variable is measured on an incremental level, such as ratios or intervals.
* The variance of data is the same between groups, meaning that they have the same standard deviation. [***Welch's t-test performs better than Student's t-test, i.e, unpaired t-test, whenever sample sizes and variances are unequal between groups, and gives the same result when sample sizes and variances are equal***.](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html)
* **The independent variables must consist of two independent groups**.
7. **An unpaired t-test is used to compare the mean between two independent groups**. You use an unpaired t-test when you are comparing two separate groups with equal variance.


### [Parametric Test and Non-parametric test](https://www.healthknowledge.org.uk/public-health-textbook/research-methods/1b-statistical-methods/parametric-nonparametric-tests)
1. **Parametric tests** are those that make assumptions about the parameters of the population distribution from which the sample is drawn. This is often the assumption that the population data are normally distributed.
2. **Non-parametric tests** are “distribution-free” and, as such, can be used for non-Normal variables. For Parametric test, first check their assumptions. If any of them does not hold, find a non-parametric equivalent.

**Table 1: Parametric and Non-parametric tests for comparing two or more groups**

![parametric and non-parametric test](https://www.healthknowledge.org.uk/sites/default/files/documents/publichealthtextbook/statistics/parametric3.png)

3. Non-parametric tests are valid for both non-Normally distributed data and Normally distributed data, **so why not use them all the time?**
* We are rarely interested in a significance test alone; we would like to say something about the population from which the samples came, and this is best done with estimates of parameters and confidence intervals.
* It is difficult to do flexible modelling with non-parametric tests, for example allowing for confounding factors using multiple regression.
* Parametric tests usually have more statistical power than their non-parametric equivalents. In other words, one is more likely to detect significant differences when they truly exist.

### [Choosing Statistical Test](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2881615/)
Two Questions for selection of Test
*  Q1: is the data paired or unpaired (independent)? Analysis should reflect the experiment design, and so a matched design should be followed by a matched analysis.
*  Q2: what types of data are being measured?


**Table 2: Choice of statistical test from paired or matched observation**

![paired test](https://www.healthknowledge.org.uk/sites/default/files/documents/publichealthtextbook/statistics/parametric1.png)

**Table 3: Choice of statistical test for independent observations**

![choose statistical test](https://www.healthknowledge.org.uk/sites/default/files/documents/publichealthtextbook/statistics/parametric2.png)

a. If data are censored. 
b. The **Kruskal-Wallis test** is used for comparing ordinal or non-Normal variables for more than two groups, and is a generalization of the **Mann-Whitney U test** 
c. Analysis of variance is a general technique, and one version (one way analysis of variance) is used to compare Normally distributed variables for more than two groups, and is the parametric equivalent of the Kruskal-Wallis test. 
d. **If the outcome variable is the dependent variable, then provided the residuals** (the differences between the observed values and the predicted responses from regression) **are plausibly Normally distributed, then the distribution of the independent variable is not important.** 
e. There are a number of more advanced techniques, such as **Poisson regression**, for dealing with these situations. However, they require certain assumptions and it is often easier to either dichotomise/binarize the outcome variable or treat it as continuous.

### [Mann–Whitney U test](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC2881615/#R3)
1. Mann–Whitney U test: also know as **Wilcoxon’s rank sum test** or **unpaired Wilcoxon rank sum test**
2. Test for ordinal or continuous data, and can be used for **both paired and unpaired data**
3. Non-parametric: does not require the data to be normally distributed.
4. Assumptions:
* Ordinal or continuous: **One dependent variable** that is measured at the continuous (interval or ratio) or ordinal level.
* Two groups: **one independent variable** that consists of two categorical, independent groups (i.e., a dichotomous variable)
* Unpaired data: **independence of observations**, which means that there is no relationship between the observations in each group of the independent variable or between the groups themselves. For example, there must be different participants in each group with no participant being in more than one group. If your study fails this assumption, you will need to use another statistical test instead of the Mann-Whitney U test (e.g., a **Wilcoxon signed-rank test**)
* [If to be a test of medians, the distributions of values for both the groups have to be of similar shape and spread.](https://www.marsja.se/how-to-perform-mann-whitney-u-test-in-python-with-scipy-and-pingouin/) (see 5 for more information)
5. Interpretation: [If the two distributions have a **different shape**, the Mann-Whitney U test is used to determine whether there are differences in the distributions of your two groups. However, if the two distributions are the **same shape**, the Mann-Whitney U test is used to determine whether there are differences in the medians of your two groups.](https://statistics.laerd.com/statistical-guides/mann-whitney-u-test-assumptions.php). The latter case is usually used as an alternative to the unpaired (aka independent-samples) t-test (i.e., both would then use a measure of central tendency: the 'mean' for the independent-samples t-test and the 'median' for the Mann-Whitney U test).

### **More information about paired t-test and welch t-test**: correlation and confidence Interval for 2-sample paired or welch t-test
Derived by Tao on the examples from above tutorials of paired t-test and welch t-test
0. p-value of paired t-test or welch t-test only says whether the means of the two group variables are significant different from 0. **If test result is significant, a **point estimate** and **confidence interval** offers more details how the means of the two groups differ.** 
1. [**Correlation measure how strongly the two variables are associated with one another,** especially when the variables being compared are pre-test/post-test measures](https://libguides.library.kent.edu/SPSS/PairedSamplestTest)
2. p-value of correlation test only shows whether the correlation coefficient significantly differs from 0, while the coefficient itself shows the direction and strength of the correlation.

### Variance and data spread on plot
[If the variances were indeed equal, we would expect the total length of the boxplots to be about the same for both groups.](https://libguides.library.kent.edu/SPSS/IndependentTTest)

### 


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

### paired T test, unpaired T test, Welch T Test
### ANOVA
### Chi-square Test
### Parametric v.s Non-parametric Tests