### Forest plot
### Hierarchical Clustering and Correlation HeatMap
### Gaussian mixture models

### Survival analysis
Cox Model

### Cox Regression (Cox’s proportional hazards regression model)
* uni-variate
* multi-variate
* [传统单因素分析和单因素回归分析，有啥区别及联系？](https://m.medsci.cn/article/show_article.do?id=eafb19522630)
* [如何理解回归模型中的"调整"和"独立作用"](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247488135&idx=1&sn=ff3a13a6d3713f6866ae415af4ff0544&chksm=eae1d746dd965e50a5c5e15cf885c509c0157164e8d553a58d7420dfad9cabff62a8021248c5&scene=21#wechat_redirect)
* [那么多变量，我该选择哪些进入多因素分析呢？](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247486821&idx=1&sn=4538303ae57878c95b8b31548266e5cb&chksm=eae1c8a4dd9641b281c5460021e343051d108746f8c60e0c0519639f4947c2ebd00bb53027dc&scene=21#wechat_redirect), 在做单因素分析时，往往无法识别混杂因素的存在，而混杂因素很可能会干扰我们关注的变量与结局之间的关系。

* * step-wise logistic regression: begin with whole set, eliminate the variable with largest p-value, then redo the regression. Loop on this process until satisfied

* * LASSO: 

* * Exhaustive enumeration: goodness of fit, with AIC（Akaike Information Criterion）or BIC（Bayesian Information Criterion）as the model performance evaluation metric

* [图形比你想象得更有用！比如，帮助构建合适的疾病预测模型](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247486814&idx=1&sn=9003a0264a184aad91d78adbf44408a1&chksm=eae1c89fdd9641891e20a272d5d2418a240d46956fa9a22a26501474401749d26d9e2fb235f3&scene=21#wechat_redirect)
* * Weibull regression: 有删失选Cox回归和Weibull回归；无删失选Logistic回归模型。

* [观察性研究控制混杂因素第一弹：分层分析](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487787&idx=1&sn=1f3fb5df7f525fc004638de9ba437157&chksm=eae1d4eadd965dfc411401dd580278661bcf3f28144a6af12cd71a4d69b860f99189ef8dbe6e&scene=178&cur_album_id=1406462148343332864#rd), confounding, confounder, confounding factor, Residual Confounding, confounding bias
* * stratified analysis 
* * Multivariable risk adjustment 
* * Propensity Score Analysis
* * Instrumnental Variable Analysis

[大量混杂因素要调整？这4种倾向性分析方法你值得了解](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247488020&idx=1&sn=3134b9dd4789c28af91c4ce5906516e6&chksm=eae1d7d5dd965ec3dbfa3625b45d8704e1b3f86d1d2c75bbc941d903eaf89409ee408c063281&scene=178&cur_album_id=1406462148343332864#rd)

[说到控制混杂因素，怎么能不提多因素分析！](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487918&idx=1&sn=604b4301dfb8143f79416d18018a752f&chksm=eae1d46fdd965d79d91177f413c9d02acd8db385cdd4aefafedac756afb45239a0b0735811ea&scene=178&cur_album_id=1397783380456210432#rd)

![regression comparison](https://mmbiz.qpic.cn/mmbiz_png/tI71YDhoIbGST2IM11n9MzdrEpZdC7FgicgBqPv0KElf58mJ446JVyXiaGgics7H4IlN0tp9w89qXBnlXdNMKlXpw/640?wx_fmt=gif&wxfrom=5&wx_lazy=1&wx_co=1)

孙振球主编《医学统计学》第4版中提到，对于多重线性回归模型，样本量应至少为5-10倍的自变量个数，而对于logistic回归和Cox回归，结局事件则应至少为15-20倍的自变量个数，供大家作为参考。

[单因素分析和多因素分析的结果不一致，怎么办？](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247499402&idx=1&sn=acd930538cd5f1ea3e8b80548f97d15a&chksm=eae23b4bdd95b25d69c6395761f48e86d3706c4857f6671253f45f30885a59fa288725b2fd33&scene=178&cur_album_id=1397783380456210432#rd)
multi-colinearity, confounding factors

[我该咋筛选变量进入多因素回归？先教你基础几招！](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247489238&idx=1&sn=8bc07d700cd13d9ffde934c36ff65808&chksm=eae1d317dd965a014d44f7f92cb85e6a410e120396b4a171ae7532b605c3e598c7c78b140b90&scene=178&cur_album_id=1397783380456210432#rd)
Feature selection for multivariate regression:
* Clinically relevant
* Univariate relationship with outcome
* 对于多重线性回归模型，样本量应至少为10-15倍的自变量个数，而对于logistic回归和Cox回归，结局事件则应至少为15-20倍的自变量个数。

[搞懂传统单因素分析和单因素回归分析的纠葛，有这篇文章就够了！](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247488201&idx=1&sn=d68a615300fac5151f26d36c015c153a&chksm=eae1d708dd965e1e57f598412baf60654dc1e230de007ac308564ed53a5aeb4f206bda926a62&scene=21#wechat_redirect)
* 在线性回归中，对于模型整体回归效应的检验方法为方差分析，对于模型偏回归系数的检验方法为t检验
* 方差分析与单因素线性回归的结果在一定程度上也是一致的。在方差分析中，由于分组变量一般超过2组，因此在进行单因素线性回归时我们需要先把分组变量转换为哑变量，然后将该哑变量作为自变量带入模型，待检验的变量作为因变量来构建回归模型。
* 不仅仅单因素线性回归的结果与t检验、方差分析的结果是一致的，单因素logistic回归的结果和卡方检验的结果也是等价的
* * 在logistic回归中，对于整个模型和回归系数的检验采用的是似然比检验(LR)、Wald检验及Score检验，三者输出的统计量均服从卡方分布。
* * Score检验的χ2值等于采用卡方检验所求得的Pearson χ2值，同样似然比检验的结果等于卡方检验中的似然比χ2值。

[多重线性回归假设](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487551&idx=1&sn=c35532354910b3ca175897159f38d215&chksm=eae1d5fedd965ce87fea9047ca025aba6b22d97d5633359acea68e2071692ad838b3dc4a8761&scene=21#wechat_redirect)
* 假设1：因变量是连续变量
* 假设2：自变量不少于2个（连续变量或分类变量都可以）
* 假设3：具有相互独立的观测值: 观测值之间相互独立是多重线性回归的基本假设之一，主要检验的是1st-order autocorrelation，即邻近的观测值之间没有相关性, w/ Durbin-Watson test. Durbin-Watson检验可以检测出第一位受试者和第二位受试者之间的相关性。但是如果我们乱序录入数据，将第一位受试者和可能与他存在自相关的第二位受试者离得很远，Durbin-Watson检验的结果就不准确了。其实，观测值是否相互独立与研究设计有关。如果研究者确信观测值不会相互影响，我们甚至可以不进行Durbin-Watson检验，直接认定研究满足假设3. 一般来说，Durbin-Watson检验值分布在0-4之间，越接近2，观测值相互独立的可能性越大。
* 假设4：自变量和因变量之间存在线性关系. 多重线性回归不仅要求因变量与所有自变量存在线性关系，还要求因变量与每一个自变量之间存在线性关系. 一般来说，如果未标化预测值（PRE_1）和学生化残差（SRE_1）的散点图呈水平带状，就说明多重线性回归中因变量与所有自变量之间存在线性关系。为检验因变量与每一个自变量之间是否存在线性关系，我们需要分别绘制每个自变量与因变量的散点图。当然，这是针对连续型自变量而言的，我们可以忽略分类型自变量（如性别）与因变量之间的线性关系。
* 假设5：等方差性: 等方差性也可以通过学生化残差（SRE_1）与未标化预测值（PRE_1）之间的散点图进行检验. 当然，如果研究结果提示不满足等方差性假设，我们也可以通过一些统计手段进行矫正。比如，采用**加权最小二乘法回归方程**，改用**更加稳健的回归或者有稳健标准差结果的回归以及对自变量进行转换**等。
* 假设6：不存在多重共线性: 当回归中存在2个或多个自变量高度相关时，就会出现多重共线。它不仅可以影响自变量对因变量变异的解释能力，还可以影响整个多重线性回归模型的拟合。为了检验假设6，我们主要关注相关系数（correlation coefficients）和容忍度/方差膨胀因子（Tolerance/**VIF** ）两类指标。**一般来说，如果自变量之间的相关系数大于0.7，我们就会怀疑可能存在多重共线性。** 方差膨胀因子是容忍度的倒数（1/容忍度），我们只需要判断其中一个指标即可。如果容忍度小于0.1，方差膨胀因子大于10，提示数据存在多重共线性。
* 假设7：不存在显著的异常值: 
* 假设8：残差近似正态分布: 

### [Correlation and VIF: variance inflation Factor](https://ebrary.net/1025/economics/measuring_degree_multicollinearity)
1. The squared multiple-correlation coefficient for a specific parameter is **a measure of the linear strength between a variable X and the rest of the variables** included in the model. The squared multiple-correlation coefficient is nothing else than the coefficient of determination received from a auxiliary regression made for each variable against the other variables in the model
2. [Perfect multi-collinearity, imperfect multi-collinearity, and solution](http://www.sfu.ca/~dsignori/buec333/lecture%2016.pdf)
* **The detection of Multi-collinearity**:
* * High Correlation Coefficients: Pairwise correlations among independent variables might be high (in absolute value).
Rule of thumb: If the correlation > 0.8 then severe multicollinearity may be present. 
* * High R^2 with low t-Statistic Values: Possible for individual regression coefficients to be insignificant but for the overall fit of
the equation to be high.
* * High Variance Inflation Factors (VIFs): A VIF measures the extent to which multicollinearity has increased the variance of an
estimated coefficient. It looks at the extent to which an explanatory variable can be explained by all the other explanatory variables in the equation. 
* **Remedies for Multicollinearity **
* * Do Nothing: Live with what you have.
* * Drop a Redundant Variable: If a variable is redundant, it should have never been included in the model in the first place. So dropping it actually is just correcting for a specification error.
* * Transform the Multicollinear Variables: Sometimes you can reduce multicollinearity by re-specifying the model, for instance, create a combination of the multicollinear variables. As an example, rather than including the variables GDP and population in the model, include
GDP/population (GDP per capita) instead.
* * Increase the Sample Size: Increasing the sample size improves the precision of an estimator and reduces the adverse effects of multicollinearity. Usually adding data though is not feasible.

### LASSO regression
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

### Variance Inflation and multi-collinearity

### [Logistic Regression](https://reneshbedre.github.io/blog/logit.html)
1. Feature selection, etc
2. https://lulab1.gitbook.io/training/part-ii.-machine-learning-skills/2.feature-selection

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