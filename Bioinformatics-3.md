### [Feature selection: Filter method](https://www.upskillpoint.com/machine%20learning/2020/03/11/feature-selection-using-filter-method/)
1. Filter method applies a statistical measure to assign a scoring to each feature.Then we can decide to keep or remove those features based on those scores. **The methods are often univariate and consider the feature independently, or with regard to the dependent variable.**
2. Four approaches
* Missing Value Ratio Threshold: remove those features which are having missing values more than a threshold.
* Variance Threshold: [VarianceThreshold in sklearn](https://scikit-learn.org/stable/modules/feature_selection.html)
* Chi2 Test:
* Anova Test

### [Feature selection vs Dimensionality reduction?](https://www.upskillpoint.com/machine%20learning/2020/03/11/feature-selection-using-embedded-method/)
1. Feature selection isn’t like dimensionality reduction. Both methods are used to lessen the quantity of features/attributes in the dataset, however a dimensionality reduction technique accomplish that by way of developing new combos of features, where as feature selection techniques include and exclude features present within the dataset without changing them.
* Dimensionality reduction techniques : Principal Component Analysis, Singular Value Decomposition.
* Feature Selection techniques : Filter method, Wrapper method, Embedded method

### [Feature selection: Embedded method](https://www.upskillpoint.com/machine%20learning/2020/03/11/feature-selection-using-embedded-method/)
1. Embedded methods selects the important features while the model is being trained, You can say few model training algorithms already implements a feature selection process while getting trained with the data.
* Lasso Regression
* Ridge regression
* decision tree


### [**AIC** (Akaike Information Criterion)](https://www.youtube.com/watch?v=C4N3_XJJ-jU)
1. For logistic regression, it is just the Residual Deviance adjusted for the number of parameters in the model.
2. **AIC can be used to compare one model to another.**
3. Number of Fisher Scoring iterations: tells us how quickly the glm() function converged on the maximum likelihood estimates for the coefficients.

### Model Interpretability and Explainability
1. Logistic Regression: [Marginal Effects](https://clas.ucdenver.edu/marcelo-perraillon/sites/default/files/attached-files/perraillon_marginal_effects_lecture_lisbon_0.pdf)

### **McFadden's Pseudo R^2**

### Dispersion parameter

### [Chip-seq analysis](https://github.com/twang15/PlatoAcademy/issues/21)

### Sequencing depth
https://www.reneshbedre.com/blog/sequencing-coverage.html

### Bioinformatics
https://www.reneshbedre.com/tags/#bioinformatics

### Gene expression units explained: RPM, RPKM, FPKM, TPM, DESeq, TMM, SCnorm, GeTMM, and ComBat-Seq
https://www.reneshbedre.com/blog/expression_units.html

### Volcano plot: differential expression

### Enrichment Analysis w/ Fisher's Exact Test
### Motif analysis
### t-SNE plot
1. https://www.reneshbedre.com/blog/expression_units.html

### uMAP plot

### Interesting Research Questions
1. Opportunities for proteomics
* Which protein biomarkers are best suited for Therapeutic decision making?
* Are there equivalents of serum biomarkers that do not require biopsy?
* Can we develop predictive biomarkers to initiate therapies in patients who will respond?
2. Enabling pathway analyses in single cells in "real-time" through FNA (Fine needle aspiration) analysis
3. Identifying new immune cells through sc transcriptomics/proteomics
4. Plasma exosome analysis (liquid biopsy)

### WGCNA and correlations