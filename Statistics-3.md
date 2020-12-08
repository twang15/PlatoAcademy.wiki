### Confidence interval and hypothesis test
1. [Video: Z-statistics as an example](https://www.youtube.com/watch?v=k1at8VukIbw)

### ANOVA Test
0. [Video: Anova Test](https://www.youtube.com/watch?v=fFnOD7KBSbw), [Computational Formulas for one-way and two-way Anova](https://userweb.ucs.louisiana.edu/~rmm2440/CompFormulasANOVA.pdf)
1. Levels of Independent variables (Factors)
2. [Combinations of factor levels are called **treatments**](https://www.statisticshowto.com/levels-in-statistics/)
3. [**One-way ANOVA** between groups](https://www.statisticshowto.com/probability-and-statistics/hypothesis-testing/anova/#OneWayANOVA): used when you want to test groups to see if there’s a difference between them. A one way ANOVA is used to compare two means from two independent (unrelated) groups using the F-distribution. The null hypothesis for the test is that the two means are equal. Therefore, a significant result means that the two means are unequal. **A one way ANOVA will tell you that at least two groups were different from each other. But it won’t tell you which groups were different.** If your test returns a significant f-statistic, you may need to run an ad hoc test (like the Least Significant Difference test) to tell you exactly which groups had a difference in means.
4. **Two way ANOVA without replication**: used when you have one group and you’re double-testing that same group. For example, you’re testing one set of individuals before and after they take a medication to see if it works or not.  With a Two Way ANOVA, there are two independents. Use a two way ANOVA when you have one measurement variable (i.e. a quantitative variable) and two nominal variables. **In other words, if your experiment has a quantitative outcome and you have two categorical explanatory variables, a two way ANOVA is appropriate.**
5. **Two way ANOVA with replication**: Two groups, and the members of those groups are doing more than one thing. For example, two groups of patients from different hospitals trying two different therapies.

### [ANOVA Test Assumptions and their tests](https://statistics.laerd.com/spss-tutorials/one-way-anova-using-spss-statistics.php)
1. Dependent variable's level of measurements: interval or ratio
2. Independent variable has three or more categorical, independent groups, but it can be used for just two groups (but an independent-samples t-test is more commonly used for two groups).
3. independence of observations: which means that there is no relationship between the observations in each group or between the groups themselves. This is more of a study design issue than something you can test for, but it is an important assumption of the one-way ANOVA. If your study fails this assumption, you will need to use another statistical test instead of the one-way ANOVA (e.g., a repeated measures design).
4. no significant outliers
5. Dependent variable should be approximately normally distributed for each category of the independent variable: Shapiro-Wilk test of normality
6. homogeneity of variances: You can test this assumption in SPSS Statistics using **Levene's test or Bartlett’s test** for homogeneity of variances. If your data fails this assumption, you will need to not only carry out a **Welch ANOVA** instead of a one-way ANOVA.

### [ANOVA Test in R](http://www.sthda.com/english/wiki/one-way-anova-test-in-r)
0. T-test: Always use Welch t-test to do paired t-test, [Welch's t-test performs better than Student's t-test whenever sample sizes and variances are unequal between groups, and gives the same result when sample sizes and variances are equal.](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html)
1. [One-way ANOVA Test in python](https://reneshbedre.github.io/blog/anova.html)
2. [TWO-way ANOVA Test in python](https://reneshbedre.github.io/blog/anova.html)
3. Welch one-way Test: does not require **homogeneity of variance**
4. Multiple pairwise-comparison between the means of groups: In one-way ANOVA test, a significant p-value indicates that some of the group means are different, but we don’t know which pairs of groups are different. It’s possible to perform multiple pairwise-comparison, to determine if the mean difference between specific pairs of group are statistically significant: **Tukey multiple pairwise-comparison** or **Multiple comparisons using multcomp package**, or [**Tukey’s honestly significantly differenced (HSD) **](https://reneshbedre.github.io/blog/anova.html)
5. MANOVA Test: Multivariate Analysis of Variance
6. Non-parametric Alternative to one-way Anova (Kruskall-Wallis Test): a non-parametric alternative to one-way ANOVA, used when ANNOVA assumptions are not met
7. **Balanced data** v.s **Unbalanced data**: [If you have unbalanced (unequal sample size for each group) data, you can perform similar steps as described for one-way ANOVA with balanced design (equal sample size for each group). If you have unbalanced (unequal sample size for each group) data, you can perform similar steps as described for two-way ANOVA with the balanced design but set typ=3. Type 3 sums of squares (SS) is recommended for an unbalanced design for multifactorial ANOVA.](https://reneshbedre.github.io/blog/anova.html)
8. [**Unbalanced data**](https://www.r-bloggers.com/2011/03/anova-%e2%80%93-type-iiiiii-ss-explained/): Anova – Type I/II/III SS explained. [The general advice is to use a Type II sums-of-squares model for unbalanced designs](https://stats.stackexchange.com/questions/345684/which-one-to-choose-type-i-type-ii-or-type-iii-anova). In a Type II model, each observation gets the same weight. In most situations (but not all!) the latter is more defensible.
9. [Normality test for ANOVA](https://www.theanalysisfactor.com/checking-normality-anova-model/#:~:text=So%20you%20have%20to%20use%20the%20residuals%20to%20check%20normality.&text=So%20you'll%20often%20see,the%20residuals%20are%20normally%20distributed.) **So in ANOVA, you actually have two options for testing normality.**  If there really are many values of Y for each value of X (each group), and there really are only a few groups (say, four or fewer), go ahead and check normality separately for each group. But if you have many groups (a 2x2x3 ANOVA has 12 groups) or if there are few observations per group (it’s hard to check normality on only 20 data points), it’s often easier to just use the residuals and check them all together. If you have a continuous covariate in the model as well, you’ve just lost option one, and residuals are the only way to go. All GLM procedures have an option to save residuals.   Once you do, run the same QQ plots to check normality as you would in regression.

### [ANOVA Test in Python](https://reneshbedre.github.io/blog/anova.html)

### [Anova group size](https://www.statisticssolutions.com/sample-size-calculation-for-one-way-anovas-in-dissertations-and-theses/#:~:text=Using%20the%20criteria%20above%2C%20the,the%20independent%20samples%20t%2Dtest.)
the sample size needed for the one-way ANOVA, testing for differences on one independent variable with two groups, is 128, the same as the independent samples t-test. The sample size will vary with the number of groups in the independent variable, but for the independent variable with 3 groups, you will need 156 or approximately 52/group

### tests of normality
1. [Q-Q plot](https://www.statisticshowto.com/q-q-plots/)
2. [Kolmogorov-Smirnov test](http://webspace.ship.edu/pgmarr/Geo441/Lectures/Lec%205%20-%20Normality%20Testing.pdf), Statistical tests for normality are more precise since actual probabilities are calculated. Tests for normality calculate the probability that the sample was drawn from a normal population. The hypotheses used are: Ho: The sample data are not significantly different than a normal population; Ha: The sample data are significantly different than a normal population.
3. Shapiro-Wilk normality test


### [FDR](https://www.statisticshowto.com/false-discovery-rate/)
1. The false discovery rate (**FDR**) is the expected proportion of type I errors.
2. **FDR** vs. **Bonferroni correction**: [**The FDR approach is used as an alternative to the Bonferroni correction** and controls for a low proportion of false positives, instead of guarding against making any false positive conclusion at all. The result is usually increased statistical power and fewer type I errors.](https://www.statisticshowto.com/false-discovery-rate/). [The False Discovery Rate approach is a more recent development. This approach also determines adjusted p-values for each test. However, it controls the number of false discoveries in those tests that result in a discovery (i.e. a significant result). Because of this, it is less conservative that the Bonferroni approach and has greater ability (i.e. power) to find truly significant results.](https://www.nonlinear.com/support/progenesis/comet/faq/v2.0/pq-values.aspx)
3. **FDR In medical testing**: the false discovery rate is when you get a “positive” test result but you don’t actually have the disease. It’s the complement of the Positive Predictive Value(PPV), which tells you the probability of a positive test result being accurate. 
4. **FDR In Hypothesis testing**: The implications for false discovery in hypothesis testing is that if you repeat a test enough times, you’re going to find an effect, but that effect may not actually exist.
5. False positive: **Type I error** is another name for incorrectly rejecting the null hypothesis (it is true, but you think it is false); False negative: **Type-II error**, incorrectly accepting the null hypothesis (It is false, but you think it is true). In terms of false positives and false negatives, a positive result corresponds to rejecting the null hypothesis, while a negative result corresponds to failing to reject the null hypothesis; "false" means the conclusion drawn is incorrect. Thus, a type I error is equivalent to a false positive, and a type II error is equivalent to a false negative.
6. [Multiple Testing Problem / Multiple Comparisons](https://www.statisticshowto.com/multiple-testing-problem/): If you repeat a test enough times, you will always get a number of false positives. **One of the goals of multiple testing is to control the FDR:** the proportion of these erroneous results, **The FDR Approach adjusts the p-value for a series of tests**. 
7. p-value and q-value: [A p-value gives you the probability of a false positive on a single test; **If you’re running hundreds or thousands of tests from small samples (which are common in fields like genomics), you should use q-values**. The False Discovery Rate approach to p-values assigns an adjusted p-value for each test: This is the “q-value.” **Q-values usually result in much smaller numbers of false positives, although this isn’t always the case..**](https://www.statisticshowto.com/false-discovery-rate/).  [Another way to look at the difference is that a p-value of 0.05 implies that 5% of all tests will result in false positives. An FDR adjusted p-value (or q-value) of 0.05 implies that 5% of significant tests will result in false positives. The latter will result in fewer false positives.](https://www.nonlinear.com/support/progenesis/comet/faq/v2.0/pq-values.aspx). **it is not always the case that q-values will result in less false positives, but what we can say is that they give a far more accurate indication of the level of false positives for a given cut-off value.**
8. FWER and Bonferroni correction: [Closely related to the FDR is the family-wise error rate (FWER). **The FWER is the probability of making at least one false conclusion (i.e. at least one Type I Error)**. In other words, it is the probability of making any Type I error at all. **The Bonferroni correction controls the FWER, guarding against making one or more false positives**. However, using this correction may be too strict for some fields and may lead to missed findings (Mailman School of Public Health, n.d.)](https://www.statisticshowto.com/false-discovery-rate/)

### Forest plot
### [Logistic Regression](https://reneshbedre.github.io/blog/logit.html)
1. Feature selection, etc

### AUC and its confidence interval

### z-statistic
### Monte Carlo
http://jpktd.blogspot.com/2013/04/debugging-multiple-testing-p-value.html

### Parametric v.s Non-parametric Tests