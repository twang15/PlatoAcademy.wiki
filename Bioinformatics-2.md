### From R programming language to Statistics, Machine Learning, and Plotting
1. [vector, list, matrix, data frame](https://swcarpentry.github.io/r-novice-inflammation/13-supp-data-structures/)
2. [Control flows](https://data-flair.training/blogs/r-control-structures/)

### [Principle Component Analysis](https://scentellegher.github.io/machine-learning/2020/01/27/pca-loadings-sklearn.html#:~:text=PCA%20loadings%20are%20the%20coefficients,components%20(PCs)%20are%20constructed.)
1. [StatQuest Video on PCA](https://www.youtube.com/watch?v=FgakZw6K1QQ&list=PLblh5JKOoLUJo2Q6xK4tZElbIvAACEykp&index=3)

### [Power analysis: statistics power calculator](https://www.youtube.com/watch?v=VX_M3tIyiYk&feature=youtu.be)
0. A power analysis: is **performed before doing an experiment** and tells us how many replicates we need in order to have a relative high probability of correctly rejecting the null hypothesis.
1. Effect size (d): = The estimated difference in the means / Pooled estimated standard deviations
2. Power: between 0 and 1, usually 0.8, meaning that there are 80% chances for us to correctly reject the null hypothesis.
3. Threshold for significance level (alpha): usually 0.05
4. **when you have a high probability that we will correctly reject the Null Hypothesis, you have high Power**.

### [RNA-seq metric](https://rna-seqblog.com/rpkm-fpkm-and-tpm-clearly-explained/)
1. RPKM (Reads Per Kilobase Million): **RPKM was made for single-end RNA-seq, where every read corresponded to a single fragment that was sequenced. **
* * Count up the total reads in a sample and divide that number by 1,000,000 – this is our “per million” scaling factor.
* * Divide the read counts by the “per million” scaling factor. This normalizes for sequencing depth, giving you reads per million (RPM)
* * Divide the RPM values by the length of the gene, in kilobases. This gives you RPKM.
2. FPKM (Fragments Per Kilobase Million): **FPKM was made for paired-end RNA-seq.** With paired-end RNA-seq, two reads can correspond to a single fragment, or, if one read in the pair did not map, one read can correspond to a single fragment. **The only difference between RPKM and FPKM is that FPKM takes into account that two reads can map to one fragment (and so it doesn’t count this fragment twice).**
3. TPM: Transcript Per Million, **when calculating TPM, the only difference is that you normalize for gene length first, and then normalize for sequencing depth second.** However, the effects of this difference are quite profound.
* Divide the read counts by the length of each gene in kilobases. This gives you reads per kilobase (RPK).
* Count up all the RPK values in a sample and divide this number by 1,000,000. This is your “per million” scaling factor.
* Divide the RPK values by the “per million” scaling factor. This gives you TPM.
4. Both TPM and RPKM (or FPKM) correct for biases in gene length and sequencing depth. **TPM is more appropriate since RNA-seq is all about comparing relative proportions of reads.**. When you use **TPM, the sum of all TPMs in each sample are the same. This makes it easier to compare the proportion of reads that mapped to a gene in each sample**. In contrast, with RPKM and FPKM, the sum of the normalized reads in each sample may be different, and this makes it harder to compare samples directly.

### [Multidimensional Scaling (MDS) and Principle Coordinate Analysis (PCoA)](https://www.youtube.com/watch?v=GEn-_dAyYME&list=PLblh5JKOoLUJo2Q6xK4tZElbIvAACEykp&index=7)
1. Two types of MDS: Classic (or Metric) and Non-Metric. **Classical MDS is also called Principle Coordinate Analysis (PCoA)**.
2. MDS and PCoA are very similar to PCA, except that instead of converting correlations into a 2D graph, they convert distances among the samples into a 2D graph.
* If the distance is based on Euclidean distance, MDS would be the same to PCA, i.e., minimizing the linear distance is the same maximizing the linear correlations.
3. Dimension reduction techniques: PCA, Heatmaps, t-SNE Plots, MDS.
* PCA converted correlations among samples into a 2-D plot. **Highly correlated samples form clusters**.

### t-SNE

### Hierarchical clustering
1. z-score scale the data locally or globally
2. Choose distance metric and clustering method

### Differential Gene Expression: [DESeq2](https://www.youtube.com/watch?v=UFB993xufUU&list=PLblh5JKOoLUJo2Q6xK4tZElbIvAACEykp&index=12) and edgeR
1. library depth (read depth/length): adjustment method includes RPKM, FPKM, CPM, TPM
2. library composition: it could be that there are a lot of liver specific genes transcribed in liver but not in spleen. You could also imagine seeing differences in library composition in the same tissue type if you knock-out a transcription factor or sth else that regulates gene transcription.
* RNA-seq (and other high-throughput sequencing) is often used to compare one tissue type to another. For example, liver vs. spleen
3. Avoid extreme genes from swaying the value too much in one direction. Gene with huge difference in expression have no more influence on the median than genes with minor differences.
* Logs eliminate all genes that are only transcribed in one sample type (liver vs. spleen). They also help smooth over outlier read counts (via geometric mean: Averages calculated with logs are called "Geometric Averages")
* The median further downplays genes that soak up a lot of the reads, putting more emphasis on moderately expressed genes.
4. DESeq2 Library normalization
* Take the log of all the values
* Average each row
* Filter out Genes with Infinity values
* Subtract the average log value from the log(counts)
* Calculate the median of the ratios of each sample
* Convert the medians to "normal numbers" by raising e to their powers, to get the final scaling factors for each sample
* Divide the original read counts by the scaling factors
5. [edgeR Library normalization](https://www.youtube.com/watch?v=Wdt6jdi-NQo&list=PLblh5JKOoLUJo2Q6xK4tZElbIvAACEykp&index=13)
* Remove all untranscribed genes (remove genes with 0 read counts in all samples)
* Pick one sample to be the "reference sample"
* * Scale each sample by its total read counts
* * For each sample, determine the value such that 75% of the scaled data are equal to smaller than it.
* * Average the 75th quantiles
* * The "reference sample" is the one whose 75th quantile is closest to the average.
* Select the genes for calculating the scaling factors for each gene. This is done separately for each sample relative to the "reference sample".
* * edgeR filters out biased genes by looking at log fold differences.
* * log2(Reference/sample) to identify biased genes, then sort and filter out top-30% and bottom-30% biases genes
* * Mean of log2 to identify genes that are highly and lowly transcribed, then sort and filter top-5% and bottom-5% highly and lowly transcribed
* * Genes that are still in both lists are used to calculate the scaling factors
* Calculate the weighted average of the remaining log2 ratios (weighted trimmed mean of the log2 ratios)
* Converted the weighted average of log2 values to "normal numbers": 2^(weighted average of Sample #2 log ratios) = a raw scaling factor
* Center the scaling factors around 1: the centering is done by dividing each raw scaling factors by their geometric mean
6. Filtering out genes with low read counts (Independent Filtering or Mitigating the multiple testing problem)
* FDR is doing a great job limiting the number of false positives in "significant results", but it is not awesome at keeping the true positives.
* * Bothe edgeR and DESeq2 have methods to filter bogus tests. The general idea is that genes with super low read counts are not informative, thus, they can be removed from the dataset. In other words, even if those genes are biologically interesting, it is hard to get accurate read counts if there are only 1 or 2 transcripts in one sample type and 3 or 4 in the other sample type.
* * CPM: Counts Per Million (Reads for Gene X in Sample Y / (total reads of all genes*10^6) ). Before doing anything, edgeR recommends removing all genes except those with > 1 CPM in 2 or more samples
* * Try different CPM cut-offs (default = 1) after you have calculated the p-values.
7. edge R: keep genes with more than the minimum CPM (the threshold) in 2 or more samples
* If you use edgeR, figure out the CPM cutoff after you calculate the p-values. It is easier to apply DESeq2's method to find the optimal CPM to edgeR's gene selection criteria.
8. [DESeq2: if you use DESeq2, be careful of outliers when there are only 2 samples per category](https://www.youtube.com/watch?v=Gi0JdrxRq5s&list=PLblh5JKOoLUJo2Q6xK4tZElbIvAACEykp&index=14)
* Keep genes with Average(CPM) more than minimum CPM
* Plot "Significant Genes" vs Quantiles
* Fit curves
* threshold = max - noise 

### Fold change and log fold change
### Odds and log of odds, and odds ratio
1. Odds can be calculated by #success:#nosuccess, or P(success)/P(no-success) = P(success)/[1 - P(success)]
2. The log of the ratio of the probabilities, i.e., log P/(1-P), is called the **logit function** and forms the basis for logistic regression.
3. Odds ratio: ratio of Odds, log(Odds ratio) is to make Odds ratio symmetric to 1
4. **Odds ratio is the effect size of Independence Test**, while the p-value can be obtained as:
* Fisher's Exact Test: p-value
* Chi-square test: p-value, w/ or w/o continuity
* [Wald test](https://www.youtube.com/watch?v=8nm0G-1uJzA): Confidence Interval and p-value, commonly used to **determine the significance of odds ratios in logistic regression and to calculate confidence intervals**.

### [Fitting a curve to data (LOWESS Smoothing or LOESS Smoothing)](https://www.youtube.com/watch?v=Vf7oJ6z2LCc&feature=youtu.be)
0. Tackling non-linearity for a single predictor (i.e., like simple linear regression)
1. Lowess() in R only fits a line while Loess() in R can fit a line or a parabola (default).
2. Confidence interval: Loess() in R also supports a confidence interval around the fitting curve.
3. Window size (**Choice 1**): a parameter can be specified in terms of proportion of the total number of data points. Large span gives smooth estimate but usually with high bias (under-fitting) but less variance because the estimate is smoother, small span gives noisy estimate because the estimate jumps around(low bias but high variance, overfitting, i.e., with different sets of training data, the estimate curve could be very different.)
4. Weight functions/scheme (**Choice 2**): weights for distance along the x-axis vs. weights for y-axis distance between old and new points. They could be tri-cubic or uniform weighting (treating all points equally with a span). [**Weighting schemes are called kernels**](https://www.youtube.com/watch?v=0PQKHlwh49A)
5. **Balance between bias and variance**: [through adjusting the span, i.e., window size.](https://www.youtube.com/watch?v=b7oryuMP3r8)
6. Prediction: need access to full dataset since there is no closed-form formula like linear regression.
7. Extrapolation: more unreliable than linear regression.
8. Type of model (**Choice 3**): **KNN (K-nearest neighbour) is a special case for localized regression.** The localized regression could be zeroth degree (take the local means for a span while using a uniform weighting function, KNN), first degree (linear regression), second degree (Degree 2 polynomial, local quadratic regression) or third degree (Degree 3 polynomial, local cubic regression).
9. LOESS: LOcally Estimated Scatter plot Smoothing

### [K-means and Fuzzy c-mean clustering](http://www.cleartheconcepts.com/fuzzy-c-means/)

### [**GAM: Generalized Additive Model**](https://www.youtube.com/watch?v=0PQKHlwh49A)
1. Multiple linear regression has multiple linear terms / predicators while GAM replaces all the linear terms with arbitrary functions for each term ( log, sqrt, exponential, polynomial, local regression, nature cubic spline representation)
2. GAM are popular for their interpretability

### [ATAC-seq for open chromatin](https://www.youtube.com/watch?v=K7IBMunFrZ4)
1. Quickly determine if epicgenetics is involved in response (esp, if specific candidate histone modifications are unknown)
2. Infer which histone modifications are of interest based on correlation of open chromatin regions to genomic annotations
3. Identify what transcription factors are driving cell fate, disease and response
4. Mechanic insight into how your pathway/cell response/disease is regulated.

### scATAC-seq
1. Classify different cell populations in a heterogenous population
2. Understand the tumor microenvironment
* What cell populations are present?
* What populations are driving drug response?
3. Examine cell differentiation and cell trajectories during development
4. Identify gene regulatory networks involved in development or disease


### Feature selection Techniques
1. Percent missing values
2. Amount of variation: if a feature has little variation, it usually contributes little to learning
3. Pairwise correlation
4. Multicolinearity
5. PCA
6. Cluster Analysis
7. Correlation (w/ the target)
8. [**mlxtend**, Forward selection, 9. Backward elimination, 10. Step-wise selection](http://rasbt.github.io/mlxtend/user_guide/feature_selection/SequentialFeatureSelector/)
11. Lasso
12 Tree-based selection
13. Relation between feature selection and dimensionality reduction: The difference is that [**feature selection select features to keep or remove from the dataset, whereas dimensionality reduction create a projection of the data resulting in entirely new input features.**](https://machinelearningmastery.com/feature-selection-with-real-and-categorical-data/) As such, dimensionality reduction is an alternate to feature selection rather than a type of feature selection.
14. Feature selection and Dimensionality reduction 
* Feature Selection: Select a subset of input features from the dataset.
* * Unsupervised: Do not use the target variable (e.g. remove redundant variables).
* * * Correlation
* * Supervised: Use the target variable (e.g. remove irrelevant variables).
* * * Wrapper: Search for well-performing subsets of features.
* * * * RFE
* * * Filter: Select subsets of features based on their relationship with the target.
* * * * Statistical Methods
* * * * Feature Importance Methods
* * * Intrinsic: Algorithms that perform automatic feature selection during training.
* * * * Decision Trees
* Dimensionality Reduction: Project input data into a lower-dimensional feature space.

![Overview](https://machinelearningmastery.com/wp-content/uploads/2019/11/Overview-of-Feature-Selection-Techniques3.png)

![Variables](https://machinelearningmastery.com/wp-content/uploads/2020/06/Overview-of-Data-Variable-Types2.png)

![feature selection method](https://michael-fuchs-python.netlify.app/post/2019-09-27-wrapper-methods_files/p20s1.png)
0. [One way to think about feature selection methods are in terms of **supervised and unsupervised** methods. An important distinction to be made in feature selection is that of supervised and unsupervised methods. When the outcome is ignored during the elimination of predictors, the technique is unsupervised.](https://machinelearningmastery.com/feature-selection-with-real-and-categorical-data/). 
* Unsupervised feature selection techniques ignores the target variable, such as methods that remove redundant variables using correlation. Supervised feature selection techniques use the target variable, such as methods that remove irrelevant variables.
1. [Filter Methods deals with the following features]:(https://michael-fuchs-python.netlify.app/2019/09/27/wrapper-methods/#recursive-feature-elimination-rfe): Filter feature selection methods use statistical techniques to evaluate the relationship between each input variable and the target variable, and these scores are used as the basis to choose (filter) those input variables that will be used in the model.
* **intrinsic feature selection method**: there are some machine learning algorithms that perform feature selection automatically as part of learning the model.
* * LASSO
* * Decision Tree
* * Tree-based method: e.g., RandomForest
* * Rule-based method: MARS
* ![filter method](https://michael-fuchs-python.netlify.app/post/2019-09-27-wrapper-methods_files/p20s2.png)
* “Highly correlated features”
* “Constant features”
* “Duplicate features”
* **Filter method is Statistical-based feature selection**: involve evaluating the relationship between each input variable and the target variable using statistics and selecting those input variables that have the strongest relationship with the target variable. These methods can be fast and effective, although the choice of statistical measures depends on the data type of both the input and output variables.
* Univariate feature selection: The statistical measures used in filter-based feature selection are generally calculated one input variable at a time with the target variable. As such, they are referred to as univariate statistical measures. This may mean that any interaction between input variables is not considered in the filtering process. Most of these techniques are univariate, meaning that they evaluate each predictor in isolation. In this case, the existence of correlated predictors makes it possible to select important, but redundant, predictors. The obvious consequences of this issue are that too many predictors are chosen and, as a result, collinearity problems arise.

**univariate statistical measures** that can be used for filter-based feature selection

![univariate statistical measures that can be used for filter-based feature selection](https://machinelearningmastery.com/wp-content/uploads/2019/11/How-to-Choose-Feature-Selection-Methods-For-Machine-Learning.png)

* The scikit-learn library provides an implementation of most of the useful statistical measures.
* * Pearson’s Correlation Coefficient: f_regression()
* * ANOVA: f_classif()
* * Chi-Squared: chi2()
* * Mutual Information: mutual_info_classif() and mutual_info_regression()
* The SciPy library provides an implementation of many more statistics, such as **Kendall’s tau** (kendalltau) and **Spearman’s rank correlation** (spearmanr).

* The scikit-learn library also provides many different filtering methods once statistics have been calculated for each input variable with the target.
* * Select the top k variables: **SelectKBest**
* * Select the top percentile variables: **SelectPercentile**
* Transformations to perform for trying more methods
* * Binning: from numerical to categorical
* * Nominal to Ordinal
* * **Some statistical measures assume properties of the variables, such as Pearson’s that assumes a Gaussian probability distribution to the observations and a linear relationship.** You can transform the data to meet the expectations of the test and try the test regardless of the expectations and compare results
2. Wrapper method (iterative): the feature selection process is based on a specific machine learning algorithm that is to be applied to a particular record. It follows a **greedy search approach by evaluating all possible combinations** of features based on the evaluation criterion.
* ![Fig](https://michael-fuchs-python.netlify.app/post/2019-09-27-wrapper-methods_files/p20s3.png)
3. Differences between filter method and wrapper method
* Filter methods do not incorporate a machine learning model in order to determine if a feature is good or bad whereas wrapper methods use a machine learning model and train it the feature to decide if it is essential for the final model or not.
* Filter methods are much faster compared to wrapper methods as they do not involve training the models. On the other hand, wrapper methods are computationally costly, and in the case of massive datasets, wrapper methods are probably not the most effective feature selection method to consider.
* Filter methods may fail to find the best subset of features in situations when there is not enough data to model the statistical correlation of the features, but wrapper methods can always provide the best subset of features because of their exhaustive nature.
* Using features from wrapper methods in your final machine learning model can lead to overfitting as wrapper methods already train machine learning models with the features and it affects the true power of learning.
4. Wrapper method:
* **SelectKBest**: Select features according to the k highest scores. Other alternatives are **[SelectFpr/SelectFwe/SelectFDR/SelectPercentiles](https://scikit-learn.org/stable/modules/generated/sklearn.feature_selection.SelectFpr.html#sklearn.feature_selection.SelectFpr)**, [SelectFpr details](https://stats.stackexchange.com/questions/328358/fpr-fdr-and-fwe-for-feature-selection). [These are wrapper APIs for Univariate feature selection: Univariate feature selection works by selecting the best features based on univariate statistical tests.](https://scikit-learn.org/stable/modules/feature_selection.html#univariate-feature-selection)
* * Classification task: [f_classif (ANOVA F-value between label/feature for classification tasks), mutual_info_classif (Mutual information for a discrete target), chi2(Chi-squared stats of non-negative features for classification tasks)](https://scikit-learn.org/stable/modules/generated/sklearn.feature_selection.SelectKBest.html#sklearn.feature_selection.SelectKBest)
* * Regression task: f_regression (F-value between label/feature for regression tasks), mutual_info_regression (Mutual information for a continuous target)
* **Forward Selection**: The procedure starts with an empty set of features. The best of the original features is determined and added to the reduced set. At each subsequent iteration, the best of the remaining original attributes is added to the set.
* **Backward Elimination**: The procedure starts with the full set of features. At each step, it removes the worst attribute remaining in the set.
* **Recursive Feature Elimination**: The procedure is almost the same as in the case of backward elimination. Almost … The advantage of RFE is that it works much faster. [RFECV performs RFE in a cross-validation loop to find the optimal number of features.](https://scikit-learn.org/stable/modules/feature_selection.html#feature-selection-using-selectfrommodel), Given an external estimator that assigns weights to features (e.g., the coefficients of a linear model), the goal of recursive feature elimination (RFE) is to select features by recursively considering smaller and smaller sets of features. First, the estimator is trained on the initial set of features and the importance of each feature is obtained either through any specific attribute (such as coef_, feature_importances_) or callable. Then, the least important features are pruned from current set of features. That procedure is recursively repeated on the pruned set until the desired number of features to select is eventually reached.
* * RFE is a wrapper-style feature selection algorithm that also uses filter-based feature selection internally.
* * The algorithm must provide a way to calculate important scores, such as a decision tree. [**The algorithm used in RFE does not have to be the algorithm that is fit on the selected features; different algorithms can be used.**](https://machinelearningmastery.com/rfe-feature-selection-in-python/)
* * When using **cross-validation**, it is **good practice to perform data transforms like RFE as part of a Pipeline to avoid data leakage.**
* * [RFE with Repeated Stratified K-fold cross validation](https://machinelearningmastery.com/rfe-feature-selection-in-python/)
* * RFE hyperparameter: **An important hyperparameter for the RFE algorithm is the number of features to select.** In practice, we cannot know the best number of features to select with RFE; instead, it is good practice to test different values.
* * Automatically Select the Number of Features: This can be achieved by performing cross-validation evaluation of different numbers of features and **automatically selecting the number of features that resulted in the best mean score**, [sklearn RFECV implements this](https://scikit-learn.org/stable/modules/generated/sklearn.feature_selection.RFECV.html)
* **SelectFromModel** which is based on feature importance, and **SequentialFeatureSelection** which relies on a greedy approach. [SelectFromModel is significantly faster than SFS. Indeed, SelectFromModel only needs to fit a model once, while SFS needs to cross-validate many different models for each of the iterations. SFS however works with any model, while SelectFromModel requires the underlying estimator to expose a coef_ attribute or a feature_importances_ attribute. The forward SFS is faster than the backward SFS because it only needs to perform n_features_to_select = 2 iterations, while the backward SFS needs to perform n_features - n_features_to_select = 8 iterations.](https://scikit-learn.org/stable/auto_examples/feature_selection/plot_select_from_model_diabetes.html#sphx-glr-auto-examples-feature-selection-plot-select-from-model-diabetes-py). [**Compared to univariate feature selection, model-based feature selection consider all feature at once, thus can capture interactions. The model used for the feature selection doesn’t need to be the same model for the training later**.](https://towardsdatascience.com/feature-selection-using-python-for-classification-problem-b5f00a1c7028)
* * L1-based feature selection: linear model with L1 penalty can eliminate some of the features, thus can act as a feature selection method before using another model to fit the data. [sparse estimators useful for this purpose are the Lasso for regression, and the lasso of LogisticRegression and LinearSVC, i.e., penalty='l1', for classification. ](https://scikit-learn.org/stable/modules/feature_selection.html#feature-selection-using-selectfrommodel)
* * Tree-based feature selection: [Tree-based estimators (see the sklearn.tree module and forest of trees in the sklearn.ensemble module) can be used to compute impurity-based feature importances, which in turn can be used to discard irrelevant features (when coupled with the SelectFromModel meta-transformer)](https://scikit-learn.org/stable/modules/feature_selection.html#feature-selection-using-selectfrommodel)
5. Differences between RFE, SelectFromModel, and Sequential feature selection
* **SFS differs from RFE and SelectFromModel in that it does not require the underlying model to expose a coef_ or feature_importances_ attribute**. [It may however be slower considering that more models need to be evaluated, compared to the other approaches. For example in backward selection, the iteration going from m features to m - 1 features using k-fold cross-validation requires fitting m * k models, while RFE would require only a single fit, and SelectFromModel always just does a single fit and requires no iterations.](https://scikit-learn.org/stable/modules/feature_selection.html#feature-selection)

### [Feature importance](https://machinelearningmastery.com/calculate-feature-importance-with-python/)
1. many types and sources of feature importance scores
* statistical correlation scores, 
* coefficients calculated as part of linear models, 
* decision trees
* permutation importance scores
2. Importance of Feature importance
* **Feature importance scores can provide insight into the dataset.** The relative scores can highlight which features may be most relevant to the target, and the converse, which features are the least relevant. This may be interpreted by a domain expert and could be used as the basis for gathering more or different data.
* * provide guidelines to data acquisition: which features to collect
* **Feature importance scores can provide insight into the model.** Most importance scores are calculated by a predictive model that has been fit on the dataset. Inspecting the importance score provides insight into that specific model and which features are the most important and least important to the model when making a prediction. This is a type of model interpretation that can be performed for those models that support it.
* * help interpretation of the final model, esp. by domain experts
* **Feature importance can be used to improve a predictive model.** This can be achieved by using the importance scores to select those features to delete (lowest scores) or those features to keep (highest scores). This is a type of feature selection and can simplify the problem that is being modeled, speed up the modeling process (deleting features is called dimensionality reduction), and in some cases, improve the performance of the model.
* * speed up model training
* * improve model performance with feature selection
* * improve model interpretability
3. **Coefficients** as feature importance for classification and regression: Linear machine learning models
* logistic regression
* linear regression
* logistic/linear with regularization, such as LASSO, Ridge regression, and elastic net
* These coefficients can provide the basis for a crude feature importance score. **This assumes that the input variables have the same scale or have been scaled prior to fitting a model.**
4. Decision tree algorithms like classification and regression trees (CART) offer importance scores based on the reduction in the criterion used to select split points, like **Gini or entropy**
* Decision Tree
* ensembles of decision trees
* * random forest
* * stochastic gradient boosting algorithms
* * bagging and extra trees algorithms
5. XGBoost Feature Importance: XGBoost is a library that provides an efficient and effective implementation of the stochastic gradient boosting algorithm. This algorithm can be used with scikit-learn via the **XGBRegressor** and **XGBClassifier** classes.
* GradientBoostingClassifier
* GradientBoostingRegressor
6. Permutation Feature Importance: a technique for calculating relative importance scores that is independent of the model used.
First, a model is fit on the dataset, such as a model that does not support native feature importance scores. Then the model is used to make predictions on a dataset, although the values of a feature (column) in the dataset are scrambled. This is repeated for each feature in the dataset. Then this whole process is repeated 3, 5, 10 or more times. The result is a mean importance score for each input feature (and distribution of scores given the repeats). This approach can be used for regression or classification and requires that a performance metric be chosen as the basis of the importance score, such as the mean squared error for regression and accuracy for classification.
* KNeighborsRegressor: does not support feature selection natively
* KNeighborsClassifier
7. Feature Selection with Importance
* LogisticRegress using RandomForest to select top features

### [Ensemble learning: a machine learning paradigm where multiple models (often called “weak learners”) are trained to solve the same problem and combined to get better results. The main hypothesis is that when weak models are correctly combined we can obtain more accurate and/or robust models](https://towardsdatascience.com/ensemble-methods-bagging-boosting-and-stacking-c9214a10a205)
![bias, variance and test error](https://miro.medium.com/max/1120/1*kISLC1Udq0m6g5kwHhMuJg@2x.png)
0. **weak learners** (or base models) models that can be used as building blocks for designing more complex models by combining several of them. Characteristics of weak learners:
* high bias: low degree of freedom
* high variance: two much degree of freedom

**the idea of ensemble methods** is to try reducing bias and/or variance of such weak learners by combining several of them together in order to create a strong learner (or ensemble model) that achieves better performances. One important point is that **our choice of weak learners should be coherent with the way we aggregate these models. ** If we choose base models with low bias but high variance, it should be with an aggregating method that tends to reduce variance whereas if we choose base models with low variance but high bias, it should be with an aggregating method that tends to reduce bias
* homogenous ensemble model: the same weak models as the building block
* heterogeneous ensembles model: different weak models as the building block

1. Three major kinds of meta-algorithms that aims at combining weak learners:
* **bagging**, that often considers homogeneous weak learners, learns them independently from each other in parallel and combines them following some kind of deterministic averaging process
* **boosting**, that often considers homogeneous weak learners, learns them sequentially in a very adaptative way (a base model depends on the previous ones) and combines them following a deterministic strategy
* **stacking**, that often considers heterogeneous weak learners, learns them in parallel and combines them by training a meta-model to output a prediction based on the different weak models predictions
* Very roughly, we can say that **bagging** will mainly focus at getting an ensemble model with less variance than its components whereas boosting and stacking will mainly try to produce strong models less biased than their components (even if variance can also be reduced).
2. bagging: bootstrap aggregating, aims at producing an ensemble model that is more robust than the individual models composing it.

* boosting
* * adaptative boosting (adaboost)
* * gradient boosting
* stacking
* bootstrapping
* random forest
1. 


### XGBoost
1. [How to Develop Your First XGBoost Model in Python](https://machinelearningmastery.com/develop-first-xgboost-model-python-scikit-learn/)
2. [Data Preparation for Gradient Boosting with XGBoost in Python](https://machinelearningmastery.com/data-preparation-gradient-boosting-xgboost-python/)
3. [Avoid Overfitting By Early Stopping With XGBoost In Python](https://machinelearningmastery.com/avoid-overfitting-by-early-stopping-with-xgboost-in-python/)
* **Early stopping** is an approach to training complex machine learning models to avoid overfitting.
* It works by monitoring the performance of the model that is being trained on a separate test dataset and stopping the training procedure once the performance on the test dataset has not improved after a fixed number of training iterations.
* It avoids overfitting by attempting to automatically select the inflection point where performance on the test dataset starts to decrease while performance on the training dataset continues to improve as the model starts to overfit.
* The performance measure may be the loss function that is being optimized to train the model (such as logarithmic loss), or an external metric of interest to the problem in general (such as classification accuracy)
* It is generally a good idea to select the early_stopping_rounds as a reasonable function of the total number of training epochs (10% in this case) or attempt to correspond to the period of inflection points as might be observed on plots of learning curves.
4. [A Gentle Introduction to the Gradient Boosting Algorithm for Machine Learning](https://machinelearningmastery.com/gentle-introduction-gradient-boosting-algorithm-machine-learning/)
* The weak learners in AdaBoost are decision trees with a single split, called decision stumps for their shortness.
* AdaBoost works by weighting the observations, putting more weight on difficult to classify instances and less on those already handled well. New weak learners are added sequentially that focus their training on the more difficult patterns.
* Predictions are made by majority vote of the weak learners’ predictions, weighted by their individual accuracy. The most successful form of the AdaBoost algorithm was for binary classification problems and was called AdaBoost.M1.

### Adaboost and Gradient Boosting
Generalization of AdaBoost as Gradient Boosting
1. Gradient boosting involves three elements:
* A loss function to be optimized: regression may use a squared error and classification may use logarithmic loss
* A weak learner to make predictions: Decision trees are used as the weak learner in gradient boosting.
* An additive model to add weak learners to minimize the loss function: Trees are added one at a time, and existing trees in the model are not changed. A gradient descent procedure is used to minimize the loss when adding trees.
2. 4 enhancements to basic gradient boosting:
* Tree Constraints
* Shrinkage
* Random sampling
* Penalized Learning
3. [Many resources on Gradient Boosting](https://machinelearningmastery.com/gentle-introduction-gradient-boosting-algorithm-machine-learning/)

### L1/L2 regularization

### [Manipulation of Confusion Matrix](https://www.youtube.com/watch?v=85dtiMz9tSo)
0. [Null accuracy](https://github.com/justmarkham/scikit-learn-videos/blob/master/09_classification_metrics.ipynb)
1. [Confusion matrix](https://github.com/justmarkham/scikit-learn-videos/blob/master/09_classification_metrics.ipynb)
2. [Code for various model performance metrics in Scikit-learn](https://github.com/justmarkham/scikit-learn-videos/blob/master/09_classification_metrics.ipynb)
3. [scikit-learn and machine learning basics](https://github.com/justmarkham/scikit-learn-videos)

### [Decision Tree](https://www.youtube.com/watch?v=wpNl-JwwplA&feature=youtu.be)
1. Requiring each split to make a large reduction in impurity helps a tree from being over fit.

### [Transcription Factors (TF)](https://www.nature.com/scitable/definition/transcription-factor-transcription-factors-167/#:~:text=Transcription%20factors%20are%20proteins%20involved,regulate%20the%20transcription%20of%20genes.)
Transcription factors are proteins involved in the process of converting, or transcribing, DNA into RNA. Transcription factors include a wide number of proteins, excluding RNA polymerase, that initiate and regulate the transcription of genes. 