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

### Binary Logistic regression (**Binomial** logistic regression) and OR (Odds ratio)
0. [二分类Logistic回归分析的结果有两个目的：①观察自变量对因变量的影响是否有统计学意义；②观察二分类Logistic回归模型预测因变量的效果。观察各个分类自变量是否存在某一类观测数过少的情况，此时不利于二分类Logistic回归分析。](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487734&idx=1&sn=c156b87b76bedcb6aac7b7313b3ceebf&chksm=eae1d537dd965c217a8976f6bf7e0af9ce5ea0cbf72822a73f7523c8a4716acdb69be3ea9858&scene=178&cur_album_id=1412210414729134080#rd)
1. Feature selection:
* 在进行二分类Logistic回归（包括其它Logistic回归）分析前，如果样本不多而变量较多，建议**先通过单变量分析（t检验、卡方检验等）考察所有自变量与因变量之间的关系，筛掉一些可能无意义的变量，再进行多因素分析**，这样可以保证结果更加可靠。经过单因素分析后，应当考虑应该将哪些自变量纳入Logistic回归模型。一般情况下，建议纳入的变量有：1）单因素分析差异有统计学意义的变量（此时，最好将P值放宽一些，比如0.1或0.15等，避免漏掉一些重要因素）；2）单因素分析时，没有发现差异有统计学意义，但是临床上认为与因变量关系密切的自变量。
* [对于连续变量，如果仅仅是为了调整该变量带来的混杂（不关心该变量的OR值），则可以直接将改变量纳入Logistic回归模型；如果关心该变量对因变量的影响程度（关心该变量的OR值），一般不直接将该连续变量纳入模型，而是将连续变量转化为有序多分类变量后纳入模型。 这是因为，在Logistic回归中直接纳入连续变量，那么对于该变量的OR值的意义为：该变量每升高一个单位，发生结局事件的风险变化（比如年龄每增加1岁，患肺癌的风险增加1.02倍）。这种解释在临床上大多数是没有意义的。](https://mp.weixin.qq.com/s/PybwtUwLTB0NDJ70CHVziA)
2. 哑变量处理: multicollinearity trap
3. Assumptions: 使用**二分类Logistic模型**前，需判断是否满足以下8项假设。
* 假设1：因变量（结局）是二分类变量。
* 假设2：有至少1个自变量，自变量可以是连续变量，也可以是分类变量。
* 假设3：每条观测间相互独立。分类变量（包括因变量和自变量）的分类必须全面且每一个分类间互斥。
* 假设4：最小样本量要求为自变量数目的15倍，但一些研究者认为样本量应达到自变量数目的50倍。
* 假设5：连续的自变量与因变量的logit转换值之间存在线性关系: 用logitP和自变量画散点图，看是否存在线性关系；也可以通过Box-Tidwell方法，即将连续自变量与它们的自然对数值的交互作用项纳入回归方程中。如果一个及以上连续自变量与因变量的logit转换值间不存在线性关系，建议将该变量转换为有序分类变量。如果一个及以上连续自变量与因变量的logit转换值间不存在线性关系，可以对其进行数据转换以满足线性假设，需注意以下几点：
* * 1) 数据转换针对原始的连续自变量，如年龄（age）。
* * 2) **只需转换不满足线性假设的连续自变量，不需要转换满足假设的连续变量和不需要线性假设的分类自变量。**
* * 3) 如果可以进行数据转换，需要重新检验是否存在线性关系。
* * 如果采用以上方法仍不满足线性假设，则需要将该变量转换为有序分类变量。
* 假设6：自变量之间无多重共线性: VIF
* 假设7：没有明显的离群点、杠杆点和强影响点: 可以通过各种残差如标准化残差、学生化残差或者学生化删除残差来检查离群点。studentized residual, 学生化残差大于2.5倍标准差的观测需要研究者进一步观察决定这些观测是否是离群点，如有必要甚至可以从分析中剔除这些观测:  研究者需要查看该观测为离群点的原因，决定是否删除该观测并报告。本研究考虑不删除该观测，并在结果中报告“纳入分析的观测中有一项观测的学生化残差为3.349”。
* Assumption 8: Independence of errors (residuals) or no significant autocorrelation. The residuals should not be correlated with each other. This can be tested using the Durbin-Watson test.
3. Quality evaluation: 
* Hosmer-Lemeshow goodness-of-fit: 是检验模型的拟合优度。当P值不小于检验水准时（即P>0.05），认为当前数据中的信息已经被充分提取，模型拟合优度较高， [**检验评价模型预测因变量的能力**。](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487734&idx=1&sn=c156b87b76bedcb6aac7b7313b3ceebf&chksm=eae1d537dd965c217a8976f6bf7e0af9ce5ea0cbf72822a73f7523c8a4716acdb69be3ea9858&scene=178&cur_album_id=1412210414729134080#rd), 如果该模型检验结果有统计学意义则提示模型拟合较差。本例中Hosmer and Lemeshow goodness of fit test检验没有统计学意义（P=0.871），提示模型拟合良好。
* Omnibus Tests of Model Coefficients: 模型系数的综合检验 (与不纳入任何自变量的模型相比)。其中Model一行输出了Logistic回归模型中所有参数是否均为0的似然比检验结果。P<0.05表示本次拟合的模型中，纳入的变量中，至少有一个变量的OR值有统计学意义，即模型总体有意义。
* The fitted model can be evaluated using the goodness-of-fit index **pseudo R-squared (McFadden’s R2 index)** which measures improvement in model likelihood over the null model (unlike OLS R-squared, which measures the proportion of explained variance). The pseudo R-squared value close to 1 suggests a better fitted model. However, it should be interpreted cautiously and other measures should also be considered for model evaluation. pseudo R-squared would be more useful when comparing the different models for similar datasets predicting the same outcome.
* **Cox & Snell R Square和Nagelkerke R Square，这两种方法都可以解释因变量的变异（与多元回归分析计算方法略有不同）**。这两种R2有时被称为伪R2，在多元回归分析中伪R2小于R2。这些伪R2与R2解释的方法相同，但需要更谨慎。因此，本研究中因变量可被解释的变异比例在24.0-33.0%间，具体数值取决于Cox & Snell R2和Nagelkerke R2。Nagelkerke R2在Cox & Snell R2基础上改进，但Cox & Snell R2不能达到1（其中Cox&snell R2计算公式：R2C&S = 1 – (L0 / LM)2/n，L0是没有自变量时的似然函数值，LM是有自变量时的似然函数值，n是样本量）。因此，[**最好报告Nagelkerke R2**。](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487734&idx=1&sn=c156b87b76bedcb6aac7b7313b3ceebf&chksm=eae1d537dd965c217a8976f6bf7e0af9ce5ea0cbf72822a73f7523c8a4716acdb69be3ea9858&scene=178&cur_album_id=1412210414729134080#rd)
* 各变量coefficient及其检验：Wald检验（“Wald”一列）用于检验每个自变量是否有统计学意义
* * [**系数B（“B”一列）用于预测事件（因变量）发生的概率，代表在其他自变量为常数时自变量每变化一个单位，比值比（事件发生概率与不发生概率的比值）的log值的变化。**](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487734&idx=1&sn=c156b87b76bedcb6aac7b7313b3ceebf&chksm=eae1d537dd965c217a8976f6bf7e0af9ce5ea0cbf72822a73f7523c8a4716acdb69be3ea9858&scene=178&cur_album_id=1412210414729134080#rd), 但用系数B解释结果的不够直观, “Exp（B）”一列中提供每个自变量的比值比, “Exp（B）”大于1代表自变量每增加一个单位发生结局的风险是不增加时的倍数。本例中，男性患心脏病的风险是女性的7.03倍。Exp（B）小于1.0则提示自变量每增加一个单位发生结局的风险是不增加时的倍数。有时为了解释方便，可以将比值比倒置（如对VO2max，1/0.906=1.10）。此时可解释为自变量每减小一个单位发生结局的风险是不减小时的倍数，如VO2max减少一个单位，患心脏病风险是不减小时的1.10倍，即风险增加了10%。如果采用这种表述方式，置信区间也应该相应地倒置。
* * 对于sex, smoke这两个二分类变量，OR值的含义为：相对于赋值较低的研究对象（sex赋值为“0”的为女性；smoke赋值为“0”的为不吸烟），赋值较高的研究对象（男性、吸烟者）发生肺癌的风险为是多少（2.308倍、3.446倍）。
* * 对于多分类变量COPD，设置中以“0”组作为参照，则得到的结果是“1”组、“2”组分别对应于“0”组的OR值。在Logistic回归中，设置过哑变量的多分类变量是同进同出的，即只要有一组相对于参照组的OR值有统计学意义，则该变量的全部分组均纳入模型。
* * COPD变量的第一行没有OR值，其P值代表该变量总体检验的差异有统计学意义（即至少有一组相对于参照组的OR值有统计学意义）。
* * Constant为回归方程的截距，在模型中一般没有实际意义，大家可不必关注。
* 观察分类自变量是否存在某一类观测数过少的情况，如果某项分类较少，可能不利于二项Logistic回归分析。
* percentage accuracy in classification（正确分类百分比）诊断试验中的一致率, i.e., accuracy = (TP+TN)/(TP+FP+TN+FN)。预测为“是”的观测数占实际为“是”的观测数的比例即灵敏度, TPR = TP/(TP+FN); 预测为“否”的观测数占实际为“否”的观测数的比例即特异度, TNR = TN/(FP+TN); 阳性预测值 = TP/(TP+FP)，阴性预测值 = TN/(TN+FN)。 [不考虑自变量、假设所有观测“没有”心脏病时，模型能够将65.0%的观测能够正确分类。当纳入自变量时，模型能够将71.0%的观测正确分类（查看Overall Percentage一行），即纳入这些自变量能够能够提高预测能力。该指标常被称作**percentage accuracy in classification**（正确分类百分比）。](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487734&idx=1&sn=c156b87b76bedcb6aac7b7313b3ceebf&chksm=eae1d537dd965c217a8976f6bf7e0af9ce5ea0cbf72822a73f7523c8a4716acdb69be3ea9858&scene=178&cur_album_id=1412210414729134080#rd)
4. [Exp (B)和95% CI for EXP (B)表示相应变量的OR值和其95%可信区间。**对于分类变量，OR值的含义为：相对于赋值较低的研究对象（gender赋值为“0”的为女性），赋值较高的研究对象（男性）患心脏病的风险是多少（7.026倍）。对于连续变量，OR值的含义为：自变量每增加一个单位（年龄每增加1岁），发生结局的风险增加的倍数（1.089倍）。**](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247490365&idx=1&sn=df936b880cc7f02b4590b21fa681748a&chksm=eae1defcdd9657ea24714a14684d3c554113d32864a446479588b96c1bea8efcb00c63924b00&scene=178&cur_album_id=1412210414729134080#rd)
5. [Experiment report 模版](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247487734&idx=1&sn=c156b87b76bedcb6aac7b7313b3ceebf&chksm=eae1d537dd965c217a8976f6bf7e0af9ce5ea0cbf72822a73f7523c8a4716acdb69be3ea9858&scene=178&cur_album_id=1412210414729134080#rd)

### [Logistics regression for Ordinal multiple categories (ordinal logistic regression, 有序多分类Logistic回归)](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247485197&idx=1&sn=d834c3a859639dfbb78639773e50804d&chksm=eae1c2ccdd964bda74c3dcccd5309e85c2bc7f94a00aff020dea48c8fec3ff880460d8979b68&scene=178&cur_album_id=1412210414729134080#rd)
1. 有序多分类Logistic回归的假设是，拆分后的几个二元Logistic回归的自变量系数相等，仅常数项不等。其结果也只输出一组自变量的系数。有序多分类的Logistic回归模型中，必须对自变量系数相等的假设进行检验（又称平行线检验）。如果不满足平行线假设，则考虑使用无序多分类Logistic回归或其他统计方法。假设1-2都是对研究设计的假设，需要研究者根据研究设计进行判断，所以这里主要对数据的假设3-4进行检验。
* 假设1：因变量唯一，且为有序多分类变量，如城市综合竞争力等级可以分为高、中、低；某病的治疗效果分为痊愈、有效、无效等。
* 假设2：存在一个或多个自变量，可为连续、有序多分类或无序分类变量。
* 假设3：自变量之间无多重共线性。
* 假设4：模型满足“比例优势”假设。意思是无论因变量的分割点在什么位置，模型中各个自变量对因变量的影响不变，也就是自变量对因变量的回归系数与分割点无关。[The null hypothesis states that the location parameters (slope coefficients) are the same across response categories.](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247489919&idx=1&sn=8f24c094818e8859baf5486313a375fa&chksm=eae1dcbedd9655a8befe5fbbd2a92483ca86d66b46d0ae275156be2a0ecf69575e3eb71cf762&scene=178&cur_album_id=1412210414729134080#rd) 如果平行线假设不能满足，可以考虑一下两种方法进行处理：
* * ①进行无序多分类Logistic回归，而非有序Logistic回归，并能接受因变量失去有序的属性；
* * ② 用不同的分割点将因变量变为二分类变量，分别进行二项Logistic回归。但是，当样本量过大时，平行线检验会过于敏感。即当比例优势存在时，也会显示P<0.05。此时，可以尝试将因变量设置为哑变量，并拟合多个二分类Logistic回归模型，通过观察自变量对各哑变量的OR值是否近似来判断。
2. Evaluation:
* 假设4的检验结果：当平行性假设成立，即各回归方程相互平行，可以使用有序Logistic过程进行分析. 平行线假设检验（Test of Parallel Lines）： the null hypothesis states that the location parameters are the same across response categories.
* 单元格：协变量模式（**covariate pattern**）”的概念。协变量模式是指数据中自变量数值的组合，与因变量无关。“单元格模式（**cell pattern**）”，它是指自变量和因变量数值的组合，与协变量模式相似，但加上了因变量。对于同一个协变量模式，如果协变量模式能对应因变量所有值，就没有“缺失”的单元格。
* 伪决定系数（Pseudo R-Square）: 对于分类数据的统计分析，一般情况下伪决定系数都不会很高，**可以ignore**, [三个伪决定系数：Cox and Snell，Nagelkerke和McFadden，这三种方法是最常用的计算伪决定系数的方法。由于三种方法并没有得到广泛的应用，所以我们也不用关注该结果。](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247489919&idx=1&sn=8f24c094818e8859baf5486313a375fa&chksm=eae1dcbedd9655a8befe5fbbd2a92483ca86d66b46d0ae275156be2a0ecf69575e3eb71cf762&scene=178&cur_album_id=1412210414729134080#rd)
* Goodness of fit: 拟合优度检验的结果，分别为Pearson和Deviance两种拟合优度检验。[频数为0的单元格非常多，这两个统计量不一定服从卡方分布，而基于卡方分布计算的P值也不可信，所以本例中这两个检验结果都不可信。](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247489919&idx=1&sn=8f24c094818e8859baf5486313a375fa&chksm=eae1dcbedd9655a8befe5fbbd2a92483ca86d66b46d0ae275156be2a0ecf69575e3eb71cf762&scene=178&cur_album_id=1412210414729134080#rd)
* 模型整体fitting information：似然比检验
* 模型预测准确度: sensitivity, specificity, accuracy, 阳性预测值 = TP/(TP+FP)，阴性预测值 = TN/(TN+FN)
* 参数估计（Parameter Estimates）：Income=1系数估计值（Estimate）为-1.617意味着，在调整性别变量的情况下，Income=1（即收入水平最低）的组，相比于Income=4（收入水平最高）的组，初诊胃癌分期至少高一个等级的可能性是exp(-1.617)=0.198倍。 **Sex变量系数无统计学意义（P=0.428），如果没有其他证据证明不同性别的初诊胃癌分期有区别，那么从模型精简的角度考虑，应当将Sex变量从模型中去掉再次进行回归，得到收入水平的参数估计值。如果研究者比较肯定不同性别初诊胃癌分期会产生区别，那么即使在本研究中其系数无统计学意义也应保留在模型中（因为无统计学意义有可能是因为样本量小造成的，并不能说明该变量不产生影响）。** 效应值 (coefficient) 和OR值 (Odds ratio) ？[**SPSS做有序Logistic回归时，给出预测模型的方程时，需要将除了截距外的效应值前加上负号；结果解释时，可以不给效应值加负号，但需要以因变量的最低等级为参照。**](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247490720&idx=1&sn=af6c9bf2bb3e4455a62858f44bca93a4&chksm=eae1d961dd96507740bc52644cc47cf3085ce04508a4ba6843be1197c299006b1a51b53c59bb&scene=178&cur_album_id=1412210414729134080#rd)

### 无序多分类 (Multinomial Logistic)
0. 因变量为分类变量，分类大于两个，且各分类之间并无次序关系: **可以把无序多分类Logistic回归看作是多个二分类Logistic回归的同时实现。**
1. Evaluation:
* 似然比检验（Likelihood Ratio Tests）结果显示这种模型的改善是有统计学意义的（P<0.001）
2. [covariate vs. factor: 实际应用中可能也需要调整一些混杂因素变量，若变量为分类型变量则放入因子位置，若为连续型变量则放入协变量位置，其分析和解释与要分析的暴露变量是一致的。](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247485634&idx=2&sn=f1b518ea3689c6849ab1e121ef93932d&chksm=eae1cd03dd96441529fc59cd1531d823c5b962cb41422a210b37a4ae4c8fb6359f66c6e7d7d9&scene=178&cur_album_id=1412210414729134080#rd)

### 配对logistic regression
### [分层Cox回归](https://mp.weixin.qq.com/s?__biz=MzI2OTQyMzc5MA==&mid=2247485656&idx=2&sn=9ca23ed2e47e7b8cbf0831db5fbeac92&chksm=eae1cd19dd96440fb69337710ff7e2dfcd133a30c369983ddc6d04dba2232871bc4325769512&scene=178&cur_album_id=1412210414729134080#rd)
* 1：m的病例对照研究
* n：m的病例对照研究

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