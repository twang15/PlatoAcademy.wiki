### [XGBoost](https://www.youtube.com/watch?v=OtD8wVaFm6E)
1. Gradient Boost
2. Regularization
3. A unique regression tree (XGBoost Tree)
* In the beginning, all sample residuals are in the same leaf
* Calculate a quality score (similarity score) for the residuals: similarity score = [(sum of residuals)^2]/[number of residuals + lambda]
* **Tree complexity parameter**: gamma
* Tree Pruning: If the difference gain - gamma is positive, we will not remove a branch; otherwise, remove the branch. If a branch is not removed, neither its parent nodes. Setting gamma to zero does not turn off pruning.
* **Regularization parameter lambda**: default value 0, intended to reduce the prediction's sensitivity to individual observations. When lambda > 0, it results in more pruning leaves (combining more individual in the same leaf) because it shrinks the similarity scores and results in smaller Gain values, thus preventing over-fitting the training data. 
* **Tree output** = sum of residuals / (number of residuals + lambda)
* **Learning rate** (Eta): default value is 0.3
4. XGBoost for regression Algorithm:
* Start from an initial prediction 0.5 for all samples in training set
* Calculate the residual
* Calculate similarity scores and Gains to determine how to split the data: Gain = LeftSplit_similarity + RightSplit_similarity - Root_similarity, the goal is to maximize gain over different splits
* Prune the tree recursively by calculating the differences between user defined Tree complexity parameter (gamma): Gain - gamma, If the difference gain - gamma is positive, we will not remove a branch; otherwise, remove the branch and recursively pruning its parents. If a branch is not removed, neither its parent nodes. Setting gamma to zero does not turn off pruning.
* Calculate output values for the tree
* Make prediction for all samples with the most recently learned model
* Re-calculate their residuals
* Repeat until maximum number of trees is reached or pre-defined error measurement is met.
5. XGBoost for classification
* similarity score = (sum of residuals)^2 / {sum over i [Previous Probability_i * (1-Previous Probility_i)] + lambda}
* XGBoost also has minimum number of residuals in each leaf, determined by calculating something called Cover
* * for regression task, cover = number of residuals in a leaf.
* * for classification task, cover=  {sum over i [Previous Probability_i * (1-Previous Probility_i)] + lambda} - lambda = {sum over i [Previous Probability_i * (1-Previous Probility_i)]}
* * Cover (min_child_weight), Default to 1, i.e., having one residual per leaf. When we use default cover for regression, cover has no effect on how we grow the tree. Cover={sum over i [Previous Probability_i * (1-Previous Probility_i)]}
* leaf output value for classification = sum of residuals / cover + lambda = sum of residuals / {sum over i [Previous Probability_i * (1-Previous Probility_i)]} + lambda

![similarity-output](https://github.com/twang15/PlatoAcademy/blob/master/Figures/XGBoost-similarity-output.png)


4. Approximate Greedy Algorithm
5. Weighted Quantile Sketch
6. Sparsity-Aware Split Finding
7. Parallel Learning
8. Cache-aware Access
9. Blocks for out-of-core computation

### [One-hot Encoding](https://stackoverflow.com/questions/54345667/onehotencoder-categorical-features-deprecated-how-to-transform-specific-column)
### [Why logistic regression is a linear model?](https://homes.cs.washington.edu/~marcotcr/blog/linear-classifiers/)
### [Cox proportional hazards with XGBoost and Shapley values](https://slundberg.github.io/shap/notebooks/NHANES%20I%20Survival%20Model.html)
### L1/L2 regularization
### [ML Glossary](https://ml-cheatsheet.readthedocs.io/en/latest/index.html)
### Maximum Likelihood Estimation (MLE) vs Maximum A Posteriori (MAP)
1. https://www.cnblogs.com/rossiXYZ/p/12150015.html
2. https://wiseodd.github.io/techblog/2017/01/01/mle-vs-map/