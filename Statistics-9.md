### [Ordinary least square regression](https://www.xlstat.com/en/solutions/features/ordinary-least-squares-regression-ols)
1. Ordinary Least Squares regression (OLS) is more commonly named linear regression (**simple or multiple depending on the number of explanatory variables**)
2. y = X (X’DX)-1 X’Dy, w/ D being a matrix with the w/ weights on its diagonal. If all w_i is 1, it is not weighted; otherwise, it is a weighted regression.
3. An automatic selection of the variables is performed if the user selects a too high number of variables compared to the number of observations. **The theoretical limit is n-1, as with greater values the X’X matrix becomes non-invertible.**
4. [8 Assumptions](https://statisticsbyjim.com/regression/ols-linear-regression-assumptions/), see [statistics 8](https://github.com/twang15/PlatoAcademy/wiki/Statistics-8) for more details.

### How to convert p-value into Bayesian factor? and why?
### P-value should be reported with effect size (common in clinical trials and meta-analyses), confidence interval
### Why p-value makes little sense in assessment of diagnostic performance or choosing of predictors for prognostic models? Instead, confidence interval and effect size makes more sense.
### False discovery rate and Bayesian methods are preferred over p-value alone

### Linear regression: step-wise, backward, forward, subset optimal
1. step-wise: https://datascience.stackexchange.com/questions/937/does-scikit-learn-have-forward-selection-stepwise-regression-algorithm
2. [summary of linear regression w/ OLS](https://stackoverflow.com/questions/19068862/how-to-overplot-a-line-on-a-scatter-plot-in-python)

### [Fold of change](https://www.hunker.com/13414935/how-to-calculate-fold)
1. [log2 fold change in R](http://rstudio-pubs-static.s3.amazonaws.com/13988_bb11d85b79b2436280de434988558140.html)

### Logistic regression and OR (Odds ratio)
### [Logistic Regression](https://reneshbedre.github.io/blog/logit.html)
1. Feature selection, etc
2. https://lulab1.gitbook.io/training/part-ii.-machine-learning-skills/2.feature-selection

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