### Confidence interval and hypothesis test
1. [Video: Z-statistics as an example](https://www.youtube.com/watch?v=k1at8VukIbw)
2. 

### ANOVA Test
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
6. homogeneity of variances: You can test this assumption in SPSS Statistics using **Levene's test** for homogeneity of variances. If your data fails this assumption, you will need to not only carry out a **Welch ANOVA** instead of a one-way ANOVA.

### tests of normality
1. [Q-Q plot](https://www.statisticshowto.com/q-q-plots/)
2. [Kolmogorov-Smirnov test](http://webspace.ship.edu/pgmarr/Geo441/Lectures/Lec%205%20-%20Normality%20Testing.pdf), Statistical tests for normality are more precise since actual probabilities are calculated. Tests for normality calculate the probability that the sample was drawn from a normal population. The hypotheses used are: Ho: The sample data are not significantly different than a normal population; Ha: The sample data are significantly different than a normal population.

### z-statistic

### Parametric v.s Non-parametric Tests