### [Inter-quartile Range (IQR) and box-plot](http://makemeanalyst.com/explore-your-data-range-interquartile-range-and-box-plot/)
![box plot](https://i2.wp.com/makemeanalyst.com/wp-content/uploads/2017/05/simple.box_.defs_.gif?zoom=2&resize=540%2C370)
### [Z-score](http://makemeanalyst.com/explore-your-data-z-scores/)
![z-score](https://i0.wp.com/makemeanalyst.com/wp-content/uploads/2017/05/Z-score-formula.png?zoom=2&resize=230%2C99)

![z-score 2](https://i1.wp.com/makemeanalyst.com/wp-content/uploads/2017/05/Z-Score-and-Emperical-rule.png?zoom=2&resize=566%2C289)

If value of |Z| is greater than 2 then we can tell a distribution is unusual or exceptional.

### 
1. A **contingency table** is useful for **nominal** and **ordinal** variables, but not for quantitative variables. For quantitative variables, a scatterplot is more appropriate.: marginal proportion, conditional proportion

2. ![scatter](https://i1.wp.com/makemeanalyst.com/wp-content/uploads/2017/05/Scatter-Plot-2-1.png?zoom=2&resize=556%2C293)

* scatterplot shows at a glance the relationship between two quantitative variable graphically, while Pearson’s r is that it expresses the direction and strength of the linear correlation between two variables with a single number.

3. regression line: residual, least square error, ordinary least square regression: [choose the line that minimize the sum of squared residual –which is called least square error. This is call ordinary least square regression.](http://makemeanalyst.com/basics-of-regression/)
4. Coefficient of determination (R^2) is a measure of the amount of variance in the dependent variable explained by the independent variable(s). A value of one (1) means perfect explanation and is not encountered in reality due to ever present error. A value of .91 means that 91% of the variance in the dependent variable is explained by the independent variables. **The amount of variation explained by the regression model should be more than the variation explained by the mean. Thus, R2 should be greater than zero.** [R^2 is impacted by two facets of the data](researchgate.net/post/What_is_the_difference_between_Pearsons_correlation_coefficient_r_and_coefficient_of_determination#:~:text=Pearson's%20r%20is%20usually%20used%20to%20express%20the%20correlation%20between%20two%20quantities.&text=You%20could%20calculate%20Pearson's%20r,of%20a%20model%20on%20data.)
* the number of independent variables relative to the sample size. For this reason, analysts should use the adjusted coefficient of determination, which adjusts for inflation in R2 from overfitting the data.
* the number of independent variables included in the analysis. As you increase the number of independent variables in the model, you increase the R2 automatically because the sum of squared errors by regression begins to approach the sum of squared errors about the average.
5. Interpretation of R^2: [R^2 which tells us how much better a regression line predicts the value of a dependent variable than the mean of that variable.](http://makemeanalyst.com/basics-of-regression/)
* If R^2= 0.71. It’s  mean that prediction error is 71 % smaller than when you use mean.
* On the other way, it explains the amount of variance in your dependent variable (Y) that is explained by your independent variable X.

### [Regression Questions](http://makemeanalyst.com/basics-of-regression/)
1. is there a linear relationship between the two variables? (Scatter plot, graphical presentation of correlation)
2. what is the size of Pearson’s r correlation coefficient? (Quantitative measurement of correlation, and p-value)
3. what do the regression equation and the regression line look like? (Mathematical formula, and graphical presentation)
4. what is the size of r-squared of OLS? (Quality of fitting or coefficient of determination)
5. Power of other models?
6. RMSE (root mean square error), predicted value vs. observed value
7. RMSE differential analysis (t-test, p-value)
8. Outlier handling and explanation

### Interpretation of Probability
1. **Frequentist Interpretation of Probability**: The probability of an outcome is the proportion of times the outcome would occur if we observed the random process an infinite number of times. 
2. **Bayesian interpretation**: A Bayesian interprets probability as a subjective degree of belief. For same event two separate people may have different viewpoints and so assigned different probabilities to it. This interpretation allows for prior information to be integrated into inferential framework.  Largely popularized by revolutionary advance in computational technology and methods during the last twenty years.

### [Plots](http://makemeanalyst.com/statistics-with-r/data-basics-plotting/)
1. Boxplot: [To visualize the relationship between a numerical and categorical variable, we can use a boxplot.](http://makemeanalyst.com/statistics-with-r/data-basics-plotting/); we can use a single boxplot as an alternative to a histogram for visualizing a single numerical variable.
2. Histogram: When visualizing a single numerical variable, a histogram will be our go-to tool, which can be created in R using the hist() function
3. Barplot: A barplot can provide a visual summary of a categorical variable, or a numeric variable with a finite number of values, like a ranking from 1 to 10.
4. Scatterplot: To visualize the relationship between two numeric variables we will use a scatterplot. 

### [Statistics as a research tool](http://makemeanalyst.com/basic-statistics-for-data-analysis/)
**Statistical methods are mainly useful to ensure that your data are interpreted correctly. And that apparent relationships are really “significant” or meaningful and it is not simply happen by chance.** Actually,  the statistical analysis helps to find meaning to the meaningless numbers.
1. Decide on the objectives or Pose a Question
2. What to Measure and How to Measures
3. Data Collection
4. Data Cleaning
5. Summarizing and Visualizing Data
6. Data Modeling
7. Optimize and Repeat

### Variables
1. **Explanatory variable** is the one that may **cause** or **explain** the differences in the **response variable**
2. Confounding variable
* Has an effect on the response variable
* Is related to the explanatory variable
* Can’t separate the effect of the confounding and explanatory variables

### Study: observational study v.s Experiment
Does exercise prevent colds?

1. Observational study: data are observed and collected on each subject, [**NO manipulation of the subjects’ environment occurs**](https://www.csus.edu/indiv/n/norrisa/stat50/observational%20studies%20and%20experiments.pdf)
* randomly select a sample of subjects
* Record data for each subject on amount of exercise and number of colds last year.
* Compare the groups using statistical test
2. Randomized Experiment: Manipulate the subjects’ environment, then Measure the response variable
* Obtain a group of study participants (often volunteers)
* Manipulate: randomly assign the participants to the treatment (exercise) and control groups (no exercise).
* After a set amount of time, record amount of exercise and the number of colds for each person
* Compare the groups using statistical test
3. **An observational study may reveal correlation between two variables, but only a randomized experiment can prove cause‐and‐effect**
* Confounding may be present in observational studies
* **Random assignment to treatment and control groups in an experiment helps equalize the groups with respect to any confounding variables so any difference in the response is attributable to the explanatory variable**
4. ![Principles of Experiments](https://github.com/twang15/PlatoAcademy/blob/master/Figures/experiment_principles.pdf)

### [R and Python Tutorial](http://makemeanalyst.com/r-programming/overview-of-r/)

### P-value and Chi-square test
Comparisons between two groups were performed by 2-samplet test or Mann–Whitney U test with respect to data distribution in measurement data, and χ2 test in enumeration data

### P-value and Non parametric test

### Forest plot
### [Logistic Regression](https://reneshbedre.github.io/blog/logit.html)
1. Feature selection, etc

### [Monte Carlo Simulation](https://www.youtube.com/watch?v=OgO1gpXSUzU)

### Hierarchical Clustering and Correlation HeatMap
### Central Limit Theorem
### Big number Theorem
### AUC and its confidence interval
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