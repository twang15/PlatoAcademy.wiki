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

### [Multiple Linear regression](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487551&idx=1&sn=c35532354910b3ca175897159f38d215&chksm=eae1d5fedd965ce87fea9047ca025aba6b22d97d5633359acea68e2071692ad838b3dc4a8761&scene=21#wechat_redirect)
[多重线性回归假设](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487551&idx=1&sn=c35532354910b3ca175897159f38d215&chksm=eae1d5fedd965ce87fea9047ca025aba6b22d97d5633359acea68e2071692ad838b3dc4a8761&scene=21#wechat_redirect)
* 假设1：因变量是连续变量
* 假设2：自变量不少于2个（连续变量或分类变量都可以）
* 假设3：具有相互独立的观测值: 观测值之间相互独立是多重线性回归的基本假设之一，主要检验的是1st-order autocorrelation，即邻近的观测值之间没有相关性, w/ Durbin-Watson test. Durbin-Watson检验可以检测出第一位受试者和第二位受试者之间的相关性。但是如果我们乱序录入数据，将第一位受试者和可能与他存在自相关的第二位受试者离得很远，Durbin-Watson检验的结果就不准确了。其实，观测值是否相互独立与研究设计有关。如果研究者确信观测值不会相互影响，我们甚至可以不进行Durbin-Watson检验，直接认定研究满足假设3. 一般来说，Durbin-Watson检验值分布在0-4之间，越接近2，观测值相互独立的可能性越大。
* 假设4：自变量和因变量之间存在线性关系. 多重线性回归不仅要求因变量与所有自变量存在线性关系，还要求因变量与每一个自变量之间存在线性关系. 一般来说，如果未标化预测值（PRE_1）和学生化残差（SRE_1）的散点图呈水平带状，就说明多重线性回归中因变量与所有自变量之间存在线性关系。为检验因变量与每一个自变量之间是否存在线性关系，我们需要分别绘制每个自变量与因变量的散点图。当然，这是针对连续型自变量而言的，我们可以忽略分类型自变量（如性别）与因变量之间的线性关系。
* 假设5：等方差性: 等方差性也可以通过学生化残差（SRE_1）与未标化预测值（PRE_1）之间的散点图进行检验. 当然，如果研究结果提示不满足等方差性假设，我们也可以通过一些统计手段进行矫正。比如，采用**加权最小二乘法回归方程**，改用**更加稳健的回归或者有稳健标准差结果的回归以及对自变量进行转换**等。
* 假设6：不存在多重共线性: 当回归中存在2个或多个自变量高度相关时，就会出现多重共线。它不仅可以影响自变量对因变量变异的解释能力，还可以影响整个多重线性回归模型的拟合。为了检验假设6，我们主要关注相关系数（correlation coefficients）和容忍度/方差膨胀因子（Tolerance/**VIF** ）两类指标。**一般来说，如果自变量之间的相关系数大于0.7，我们就会怀疑可能存在多重共线性。** 方差膨胀因子是容忍度的倒数（1/容忍度），我们只需要判断其中一个指标即可。如果容忍度小于0.1，方差膨胀因子大于10，提示数据存在多重共线性。
* 假设7：不存在显著的异常值: 根据作用方式的不同，多重线性回归异常值主要分为离群值（**outliers**）、强杠杆点（**leverage points**）和影响点（**influential points**）3类。[Deleted residual, Studentized residual, and outlier detection](https://online.stat.psu.edu/stat462/node/247/).  If an observation has a studentized residual that is larger than 3 (in absolute value) we can call it an outlier.
* 假设8：残差近似正态分布: 
* * (1) 根据标化残差绘制的带正态曲线的柱状图或P-P图: 一般来说，均值越接近于0，标准差越接近于1，回归的标化残差越倾向于正态分布。P-P图上各点的分布离对角线越近，提示数据越接近于正态分布；如果各点都刚好落在对角线上，数据就是完全的正态分布。**其实，是否正态分布对多重线性回归结果的影响较小，一般我们认为只要残差近似于正态分布即可。**
* *（2）根据学生化残差绘制的正态Q-Q图: 与P-P图相似，Q-Q图上各点的分布离对角线越近，也提示数据越接近于正态分布。
* 多重线性回归可以得到3个主要结果：
* * (1) 自变量解释因变量变异的比例: 多重线性回归模型的拟合程度-> 
* * * 多重相关系数（Multiple correlation coefficient，R）, 相当于多重线性回归预测值和因变量实际值的Pearson相关系数。它是判断两者之间线性关系的重要指标，也反映了回归的拟合程度。**多重线性回归的结果解释一般并不关注R值，而关注R2 和adjusted R2 值。**
* * * R squared, Adjusted R squared: R2 是基于样本数据计算出来的，会夸大自变量对因变量变异的解释程度。而另一个指标adjusted R2 的计算方法不受纳入模型自变量个数的限制，相较于R2 准确性更好。**adjusted R2 更能代表自变量对因变量变异的解释程度**。当然，如果能同时汇报adjusted R2 和R2 值更好。
* * * SST (Sum of Squared Total, 总变异) = SSE（Sum of Squared Error） + SSR (Sum of Squared of Regression)
* * * 模型的统计学意义: F-test, 这个检验的零假设是多重相关系数R=0。如果P<0.05，就说明多重线性回归模型中至少有一个自变量的系数不为零。同时，回归模型有统计学意义也说明相较于空模型，**提示因变量和自变量之间存在线性相关, 纳入自变量有助于预测因变量；或说明该模型优于空模型。**
* * (2) 根据新增的自变量信息预测因变量： 进行多重线性回归分析的主要目的之一就是通过自变量预测因变量。在本研究中，研究者之所以建立最大携氧能力与年龄、体重、心率和性别的回归模型，是**希望通过这些自变量预测最大携氧能力，以代替昂贵、复杂的检测手段**。预测值有两种含义：
* * * population mean: 第一，如果我们调查了目标人群中所有的30岁男性（体重80kg、心率133 bpm），他们最大携氧能力的**平均值**应为49.59 ml/min/kg。
* * * sample mean estimate: 第二，如果某位受调查者符合30岁、男性、体重80kg以及心率133 bpm的条件，那么49.59 ml/min/kg是其最大携氧能力的**最佳估计值**。第二种含义比较难理解，在此具体说明一下。大家都知道，即使两个人上述各指标都相同，他们实际的最大携氧能力也可能不同。我们用平均值描述他们的情况比用某一个人的实际值好，即预测平均值更能代表群体情况。
* * * **预测平均值的置信区间 v.s 单个预测值的置信区间**: 个体预测的预测区间与样本预测的置信区间不同. 如果我们希望根据某个受试者的年龄、体重、心率和性别预测最大携氧能力，可以使用回归方程进行计算，但是得到的区间估计不是置信区间，而是预测区间。**由于个体观测值的不稳定性，预测区间往往比置信区间大**。
* * (3) 自变量改变一个单位，因变量的变化情况: 回归系数
* * * 回归的截距指标: 它是指当自变量值都为0时，因变量的值。 P<0.001，提示该研究的截距与0之间的差异有统计学意义。**我们不是十分关注这个指标**。我们主要的关注指标是回归的斜率
* * * 斜率：斜率代表的是自变量每改变一个单位因变量的变化值， 斜率的P值为0.010（在报告中应记为P=0.010），提示斜率值与0的差异有统计学意义。如果斜率的P值大于0.05，证明斜率没有统计学意义，即斜率值与0的差异没有统计学意义，说明因变量和自变量之间不存在线性关系。 95%置信区间与P值之间是有一定联系的。如果95%置信区间中不包含0（如0.018～0.056），斜率一般是具有统计学意义，即P<0.05。如果95%置信区间中包含0（如-1～3），斜率没有统计学意义，即P>0.05。**但值得注意的是，当自变量是分类变量时，我们就不能再按照连续变量的方法解释**。以本研究中的性别变量为例，它的斜率是指不同类别之间的差异。在录入数据时，我们将女性录入为0，男性录入为1。SPSS自动默认是以0组为参照，将1组与0组进行对比，即将男性与女性进行对比。**该研究中性别变量的斜率是指这两个性别之间最大携氧能力预测值的差异**， 同时，我们也可以按照连续变量的分析方法，解释性别变量的95%置信区间和P值。
* 研究报告：[Report: include both assumption and regression results](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487551&idx=1&sn=c35532354910b3ca175897159f38d215&chksm=eae1d5fedd965ce87fea9047ca025aba6b22d97d5633359acea68e2071692ad838b3dc4a8761&scene=21#wechat_redirect)

### AIC and BIC

### Simple linear regression
1. Confidence interval
* [Formula 1](https://online.stat.psu.edu/stat501/lesson/3/3.2)
* [Formula 2](https://www.real-statistics.com/regression/confidence-and-prediction-intervals/)
2. Prediction interval
* [Formula 1](https://online.stat.psu.edu/stat501/lesson/3/3.3)
* [Formula 2](https://www.real-statistics.com/regression/confidence-and-prediction-intervals/)

### Multiple linear regression: Confidence interval and Prediction interval
0. [Formulas for confidence interval and prediction interval](https://www.real-statistics.com/multiple-regression/confidence-and-prediction-intervals/)
* [Formula for confidence interval](https://online.stat.psu.edu/stat501/lesson/7/7.1)
* [Formula prediction interval](https://online.stat.psu.edu/stat501/lesson/7/7.2)
1. Prediction interval: [The range that likely contains the value of the dependent variable for a single new observation given specific values of the independent variables, is the prediction interval.](https://towardsdatascience.com/how-confidence-and-prediction-intervals-work-4592019576d8#:~:text=The%20prediction%20interval%20predicts%20in,such%20as%20the%20population%20mean.)
2. [A prediction interval is always wider than the confidence interval.](https://online.stat.psu.edu/stat501/lesson/7/7.2)
3. [The prediction interval predicts in what range a **future individual observation** will fall, while a confidence interval shows the likely range of values associated with some **statistical parameter of the data**, such as the population mean.](https://towardsdatascience.com/how-confidence-and-prediction-intervals-work-4592019576d8#:~:text=The%20prediction%20interval%20predicts%20in,such%20as%20the%20population%20mean.)

### [Standardized coefficient](https://www.statisticshowto.com/standardized-beta-coefficient/)
1. Standardized beta coefficients are also called:
* Betas.
* Beta Coefficients.
* Beta Weights.
* Standardized Coefficients.
2. A regression carried out on original (unstandardized) variables produces **unstandardized coefficients**. A regression carried out on standardized variables produces **standardized coefficients**.
3. [Two ways for Standardized coefficient calculation](https://en.wikipedia.org/wiki/Standardized_coefficient): 
* Values for standardized and unstandardized coefficients can also be re-scaled to one another subsequent to either type of analysis. beta_i = b_i*Sx_i/Sy, Sx_i is standard deviation for independent variable x_i, Sy is the standard deviation of dependent y.
* standardization is done only with respect to the standard deviation of the regressor (the independent variable x), [see this](https://www.listendata.com/2015/04/standardized-vs-unstandardized.html): Standardize both dependent and independent variables and use the standardized variables in the regression model to get standardized estimates. By 'standardize', i mean subtract the mean from each observation and divide that by the standard deviation. It is also called z-score. It would make mean 0 and standard deviation 1.
4. [Standardization in R for linear regression and logistic regression](https://www.listendata.com/2015/04/standardized-vs-unstandardized.html)

### Outlier, high leverage point, influential point
1. [An outlier is a data point whose response y does not follow the general trend of the rest of the data.](https://online.stat.psu.edu/stat501/lesson/11/11.1)
2. A data point has **high leverage** if it has "extreme" predictor x values. With a single predictor, an extreme x value is simply one that is particularly high or low. With multiple predictors, extreme x values may be particularly high or low for one or more predictors, or may be "unusual" combinations of predictor values
3. A data point is **influential** if it unduly influences any part of a regression analysis, such as the predicted responses, the estimated slope coefficients, or the hypothesis test results. **Outliers and high leverage data points have the potential to be influential**, but we generally have to investigate further to determine whether or not they are actually influential.
4. standard error of b1 depends on the mean squared error MSE, which quantifies the difference between the observed and predicted responses.
5. outlier detection:
* [标化残差（Casewise Diagnostics检验）](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487551&idx=1&sn=c35532354910b3ca175897159f38d215&chksm=eae1d5fedd965ce87fea9047ca025aba6b22d97d5633359acea68e2071692ad838b3dc4a8761&scene=21#wechat_redirect): 上下3倍标准差
* 学生化删除残差 (Studentized deleted residual): https://online.stat.psu.edu/stat462/node/247/, 比Casewise Diagnostics检验更加稳定. 大于/小于 上/下3倍标准差就认为是离群值
6. High leverage detection
* 杠杆值小于0.2，我们就认为数据安全。但如果杠杆值位于0.2-0.5之间，我们就认为对应数据可能是强杠杆点；若杠杆值大于0.5，数据就很可能是强杠杆点了。
7. Influential point detection:
* 强影响点主要通过Cook距离进行检测, 如果Cook距离大于1，对应的数据就可能是强影响点。

### [Correlation and VIF: variance inflation Factor](https://ebrary.net/1025/economics/measuring_degree_multicollinearity)
0. [correlation matrix, the Variance Inflation Factor (VIF), and the tolerance measure](https://ebrary.net/1025/economics/measuring_degree_multicollinearity): All statistical measures have their limitations, and therefore it is always useful to use several measures when investigating the statistical properties of a data set.
* **One should observe that even though the pair-wise correlations are relatively low, their multiple-regression correlation is much higher, which emphasize the shortcomings of only looking at pair-wise correlations.**
* **tolerance measure**: is the denominator of the VIF expression. how much of the variation that is left unique for the specific variable and could be used to explain the dependent variable.

1. The squared multiple-correlation coefficient for a specific parameter is **a measure of the linear strength between a variable X and the rest of the variables** included in the model. The squared multiple-correlation coefficient is nothing else than the coefficient of determination received from a auxiliary regression made for each variable against the other variables in the model

![VIF formula](https://ebrary.net/imag/bef/tan_ekonom/image280.jpg)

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
4. [**Semipartial Correlation**](http://faculty.cas.usf.edu/mbrannick/regression/Partial.html): A semipartial is computed between one residual and another raw or unresidualized variable.
5. [**Partial correlation**](http://faculty.cas.usf.edu/mbrannick/regression/Partial.html): is computed between two residuals. The partial correlation is going to be larger in absolute value than the semipartial. This will be true except when the controlling or partialling variable is uncorrelated with the variable to be controlled or residualized; this is a trivial case.
6. [Partial and semi-partial correlation in python](https://pingouin-stats.org/generated/pingouin.partial_corr.html)


### Logistic regression and OR (Odds ratio)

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