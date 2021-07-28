### [sample size vs. effective sample size](https://www.youtube.com/watch?v=67zCIqdeXpo)
1. effective sample size = the number of samples / [1 + (the number of samples - 1) * the correlation]
2. if we want to report about **the accuracy of a method**, the sample size is the number of
technical replicates.
3. if we want to report about **the targets (homogeneous)**, then the sample size is the number of measured targets (biological replicates).
* if we want to report about all kinds of targets (not homogeneous), we need to **take correlations into account when calculating sample size.**

### [sampling distribution](http://homepage.stat.uiowa.edu/~rdecook/stat1010/notes/Section_8.1_8.2_sampling_distributions_x-bar.pptx.pdf)
1. x-bar ~ N(mu, sigma^2/sqrt(n)), n is the sample size, according to central limit theorem. 
* mu (population mean) is usually estimated by sample mean
* sigma^2 (population variance) is usually estimated by sample variance (s^2)
* and sigma (population standard deviation) is usually estimated by sqrt(sample variance) = s
* thus, x-bar roughly ~ N(x-bar, s/sqrt(n))
* 95% confidence interval [x-bar - 2*s/sqrt(n), x-bar + 2*s/sqrt(n)]
* s/sqrt(n) is called standard error. It is the standard deviation of sample mean (of sample size n)
2. **for any given statistics, boot-strapping can be used for its estimation.**

### [Boot-strapping](https://www.youtube.com/watch?v=Xz0x-8-cgaQ)
1. Instead of replicate an experiment a bunch of times physically, we can use boot-strapping to simulate multiple experiments.
* A Boot-straped dataset has the same sample size as that of the original sample.
* A Boot-straped dataset is created via random sampling with replacement.

### [Logistic Regression](https://reneshbedre.github.io/blog/logit.html)
1. Feature selection, etc. Multicollinearity can be an issue and reduce the performance of the fitted model. These spurious variables can be detected and dropped using various methods such the 
* multicollinearity (VIF), 
* dimension reduction by PCA, 
* recursive feature elimination (RFE), 
* fitting models with all variables and removing insignificant variables, 
* Chi-squared test etc.
2. https://lulab1.gitbook.io/training/part-ii.-machine-learning-skills/2.feature-selection

### Likelihood

### Experimental Design
### Decision Theory

### Forest plot
### Hierarchical Clustering and Correlation HeatMap
### Gaussian mixture models
### Survival analysis
Cox Model
### LASSO regression
### Ridge regression
### Cox Regression
### AIC and BIC

### LASSO regression
### [Bivariate analysis](https://hotcubator.com.au/research/what-is-univariate-bivariate-and-multivariate-analysis/)
* Linear regression
* Simple regression
* Polynomial regression
* General linear model
* Discrete choice
* Binomial regression
* Binary regression
* Logistic regression

### [Multivariate analysis](https://hotcubator.com.au/research/what-is-univariate-bivariate-and-multivariate-analysis/)
* Factor Analysis
* Cluster Analysis
* Variance Analysis
* Discriminant Analysis
* Multidimensional Scaling
* Principal Component Analysis
* Redundancy Analysis
[Another version](https://www.modernanalyst.com/Careers/InterviewQuestions/tabid/128/ID/4904/Describe-the-difference-between-univariate-bivariate-and-multivariate-analysis.aspx)
* Additive Tree
* Canonical Correlation Analysis
* Cluster Analysis
* Correspondence Analysis / Multiple Correspondence Analysis
* Factor Analysis
* Generalized Procrustean Analysis
* MANOVA
* Multidimensional Scaling
* Multiple Regression Analysis
* Partial Least Square Regression
* Principal Component Analysis / Regression / PARAFAC
* Redundancy Analysis.

### Maximum likelihood

### Univariate Cox hazard analysis
[不仅仅单因素线性回归的结果与t检验、方差分析的结果是一致的，单因素logistic回归的结果和卡方检验的结果也是等价的。在logistic回归中，对于整个模型和回归系数的检验采用的是似然比检验(LR)、Wald检验及Score检验，三者输出的统计量均服从卡方分布。](https://m.medsci.cn/article/show_article.do?id=eafb19522630)

### Step-wise multivariate Cox Hazard analysis

### AUC and its confidence interval
1. [Video: AUC and logistic regression](https://www.youtube.com/watch?v=4jRBRDbJemM). AUC tells us which classification method is better than the other and which threshold is better than another.
2. 


### PCA
https://www.youtube.com/watch?v=FgakZw6K1QQ

### disease, exposure, treatment

### Chi-square test goodness of fit

### Multivariate Linear Regression
1. Feature selection, Confounding variables, Variance Inflation, Correlation Coefficient and Covariance
* [Chi-square test of independence used in feature selection](https://machinelearningmastery.com/chi-squared-test-for-machine-learning/)
2. #feature variables and overfitting
3. categorical feature variable
4. ANOVA and Regression relationship

### [Prospective study, cross-section study, case-control study](http://people.musc.edu/~bandyopd/bmtry711.11/lecture_07.pdf)
1. A prospective study (rows margins fixed) we further condition on the column margins
2. A case-control study (column margins fixed) we further condition on the rows margins
3. A cross sectional (total fixed) we condition on both row and column margins.

### [Monte Carlo Simulation](https://www.youtube.com/watch?v=OgO1gpXSUzU)
http://jpktd.blogspot.com/2013/04/debugging-multiple-testing-p-value.html
### Bayesian Neural Network