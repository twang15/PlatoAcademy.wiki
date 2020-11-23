### [Welch's Test v.s Student t-test](https://www.statisticshowto.com/welchs-test-for-unequal-variances/)

1. The null hypothesis for the test is that the means are equal.
2. The alternate hypothesis for the test is that means are not equal.

Welch’s t-test, unlike Student’s t-test, **does not have the assumption of equal variance** (however, both tests have the assumption of normality). When two groups have equal sample sizes and variances, Welch’s tends to give the same result as Student’s. However, when sample sizes and variances are unequal, Student’s t-test is quite unreliable; Welch’s tends perform better.

Welch’s t-test returns the same result as the t-test even if the variances are equal (this however, is not true for small sample sizes, where Welch’s performance is questionable)

[Welch's t-test performs better than Student's t-test whenever sample sizes and variances are unequal between groups, and gives the same result when sample sizes and variances are equal.](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html)

Welch's test (AKA, Satterwaite’s test, or the Smith/Welch/Satterwaite test, or the Aspin-Welch test, or the unequal variances t-test)

### z-statistic