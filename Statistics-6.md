### [Paired t-test vs. Unpaired t-test](https://www.technologynetworks.com/informatics/articles/paired-vs-unpaired-t-test-differences-assumptions-and-hypotheses-330826)
0. This is just for a knowledge per se; in practice, [**Always use Welch's t-test instead of Student's t-test**](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html). Paper: Why psychologists should by default use Welch’s t-test instead of Student’s t-test.
1. **Two-sample t-tests** are statistical tests used to compare the means of two populations. Also known as **Student’s t-tests**, their results are used to determine if there is **a significant difference between the mean of two samples** that is unlikely to be due to sampling error or random chance.
2. **A paired t-test** (also known as a **dependent or correlated t-test**) is a statistical test that compares the averages/means and standard deviations of two related groups to determine if there is a significant difference between the two groups. **Paired t-tests are considered more powerful than unpaired t-tests** because using the same participants or item eliminates variation between the samples that could be caused by anything other than what’s being tested.
3. assumptions of a paired t-test:
* The dependent variable is normally distributed
* The observations are sampled independently
* The dependent variable is measured on an incremental level, such as ratios or intervals.
* The independent variables must consist of two related groups or matched pairs.
4. **Paired t-test**s are used when **the same item or group is tested twice**, which is known as a repeated measures t-test.
5. **An unpaired t-test** (also known as an **independent t-test**) is a statistical procedure that compares the averages/means of two independent or unrelated groups to determine if there is a significant difference between the two.
6. Assumption of unpaired t-test:
* The dependent variable is normally distributed
* The observations are sampled independently
* The dependent variable is measured on an incremental level, such as ratios or intervals.
* The variance of data is the same between groups, meaning that they have the same standard deviation. (Implied in paired t-test, need to be tested with anova? In the case of unequal variances, a **Welch’s test** should be used.) [***Welch's t-test performs better than Student's t-test whenever sample sizes and variances are unequal between groups, and gives the same result when sample sizes and variances are equal***.](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html)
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

### correlation vs. independence

### Bayesian Neural Network

### Mann–Whitney U test
### Fisher’s exact test
### Paired-t test v.s Unpaired-t test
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