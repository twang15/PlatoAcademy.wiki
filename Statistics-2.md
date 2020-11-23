![Test Statistics](https://sites.nicholas.duke.edu/statsreview/files/2013/06/teststat2.png)

[In the case of two independent samples, our estimate is the difference between the two sample means.](https://sites.nicholas.duke.edu/statsreview/means/welch/)  The hypothesized value is the difference we hypothesize between the two true population means—this is often zero (to test whether there IS a difference or not between the means of the two populations).

![t-statistics](https://sites.nicholas.duke.edu/statsreview/files/2013/06/twosample.png)

***Assumptions of a Two Independent Sample Comparison of Means Test with Unequal Variance (Welch’s t-test)***
In a two independent sample comparison of mean test (with unequal variance), we assume the following:
1.  Populations of concern are normally distributed.
2.  Observations are independent within and between samples.

### [Welch's Test v.s Student t-test](https://www.statisticshowto.com/welchs-test-for-unequal-variances/)

1. The null hypothesis for the test is that the means are equal.
2. The alternate hypothesis for the test is that means are not equal.

Welch’s t-test, unlike Student’s t-test, **does not have the assumption of equal variance** (however, both tests have the assumption of normality). When two groups have equal sample sizes and variances, Welch’s tends to give the same result as Student’s. However, when sample sizes and variances are unequal, Student’s t-test is quite unreliable; Welch’s tends perform better.

Welch’s t-test returns the same result as the t-test even if the variances are equal (this however, is not true for small sample sizes, where Welch’s performance is questionable)

[Welch's t-test performs better than Student's t-test whenever sample sizes and variances are unequal between groups, and gives the same result when sample sizes and variances are equal.](http://daniellakens.blogspot.com/2015/01/always-use-welchs-t-test-instead-of.html)

Welch's test (AKA, Satterwaite’s test, or the Smith/Welch/Satterwaite test, or the Aspin-Welch test, or the unequal variances t-test)

### z-statistic