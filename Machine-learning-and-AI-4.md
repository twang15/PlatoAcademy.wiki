### [Data leakage](https://machinelearningmastery.com/data-preparation-without-data-leakage/)
1. **Data leakage** refers to a problem where information about the holdout dataset, such as a test or validation dataset, is made available to the model in the training dataset. This leakage is often small and subtle but can have a marked effect on performance.
2. Solution
* 1. Split Data.
* 2. Fit Data Preparation on Training Dataset.
* 3. Apply Data Preparation to Train and Test Datasets.
* 4. Evaluate Models.
3. More generally, the entire modeling pipeline must be prepared only on the training dataset to avoid data leakage. **This might include data transforms, but also other techniques such feature selection, dimensionality reduction, feature engineering and more. **This means so-called “model evaluation” should really be called “modeling pipeline evaluation”.

### [Sensitivity Analysis for number of folds k for K-fold CV](https://machinelearningmastery.com/how-to-configure-k-fold-cross-validation/)
1. [Using K-fold CV to evaluate and compare the performance of different algorithms](https://machinelearningmastery.com/how-to-configure-k-fold-cross-validation/)

### [Recursive Feature Elimination in Practice](https://machinelearningmastery.com/rfe-feature-selection-in-python/)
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
3. Bootstrap sample criteria:
* Representativity: the size N of the initial dataset should be large enough to capture most of the complexity of the underlying distribution so that sampling from the dataset is a good approximation of sampling from the real distribution
* Independence: the size N of the dataset should be large enough compared to the size B of the bootstrap samples so that samples are not too much correlated


### XGBoost
1. [How to Develop Your First XGBoost Model in Python](https://machinelearningmastery.com/develop-first-xgboost-model-python-scikit-learn/)
* It is not necessarily a good problem for the XGBoost algorithm because it is a relatively small dataset and an easy problem to model.
* XGBoost sklearn APIs: https://xgboost.readthedocs.io/en/latest/python/python_api.html#module-xgboost.sklearn
* XGBoost parameters: https://xgboost.readthedocs.io/en/latest//parameter.html
2. [Data Preparation for Gradient Boosting with XGBoost in Python](https://machinelearningmastery.com/data-preparation-gradient-boosting-xgboost-python/)
* **XGBoost model is configured to automatically model the multiclass classification problem using the multi:softprob objective**, a variation on the softmax loss function to model class probabilities. This suggests that internally, that the output class is converted into a one hot type encoding automatically.
* **XGBoost framework chose the ‘binary:logistic‘ objective automatically, the right objective for this binary classification problem**.
* XGBoost can automatically learn how to best handle missing data
* * Missing value default should be set to 0 for XGBoost
* It is common to use a mean or a median for the column. We can easily impute the missing data using the **scikit-learn SimpleImputer class**.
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
5. [XGBoost dominates structured or tabular datasets on classification and regression predictive modeling problems.](https://machinelearningmastery.com/gentle-introduction-xgboost-applied-machine-learning/)
* The XGBoost library implements the gradient boosting decision tree algorithm.
* This algorithm goes by lots of different names such as **gradient boosting**, **multiple additive regression trees**, **stochastic gradient boosting** or **gradient boosting machines**
* **Boosting is an ensemble technique where new models are added to correct the errors made by existing models. Models are added sequentially until no further improvements can be made.** A popular example is the AdaBoost algorithm that weights data points that are hard to predict.
* **Gradient boosting is an approach where new models are created that predict the residuals or errors of prior models and then added together to make the final prediction.** It is called gradient boosting because it uses a gradient descent algorithm to minimize the loss when adding new models.
* Comparing XGBoost and **Spark Gradient Boosted Trees** using a single node is not the right comparison. Spark GBT is designed for multi-computer processing, if you add more nodes, the processing time dramatically drops while Spark manages the cluster. **XGBoost can be run on a distributed cluster, but on a Hadoop cluster**.
* **XGBoost and Gradient Boosted Trees are bias-based**. They reduce variance too, but not as good as variance-based models like Random Forest), so when you are dealing with Kaggle datasets XGBoost works well, **but when you are dealing with the real world and data streaming problem, Random Forest is a more stable model** (stability in terms of handling high variance data which happens a lot in streaming data)
* Like Adaboost does XGB also weigh each sample differently for subsequent models
6. [Feature Importance and Feature Selection With XGBoost in Python](https://machinelearningmastery.com/feature-importance-and-feature-selection-with-xgboost-in-python/)
* Importance is calculated for a single decision tree by the amount that each attribute split point improves the performance measure, weighted by the number of observations the node is responsible for. The performance measure may be the purity (Gini index) used to select the split points or another more specific error function.
7. [A Gentle Introduction to XGBoost for Applied Machine Learning](https://machinelearningmastery.com/gentle-introduction-xgboost-applied-machine-learning/)
* Many XGBoost resources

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
4. [Boosting and AdaBoost for Machine Learning](https://machinelearningmastery.com/boosting-and-adaboost-for-machine-learning/)

### [XGBoost + Shaply values: Interpretable Machine Learning with XGBoost](https://towardsdatascience.com/interpretable-machine-learning-with-xgboost-9ec80d148d27)
0. [Interpretable machine learning: the book](https://christophm.github.io/interpretable-ml-book/)
1. **Tree SHAP method**: is mathematically equivalent to averaging differences in predictions over all possible orderings of the features, rather than just the ordering specified by their position in the tree.
2. **Saabas**: The individualized Saabas method (used by the treeinterpreter package) calculates differences in predictions as we descend the tree, and so it also suffers from the same bias towards splits lower in the tree.
3. Three options for measuring feature importance in XGBoost:
* Weight. The number of times a feature is used to split the data across all trees.
* Cover. The number of times a feature is used to split the data across all trees weighted by the number of training data points that go through those splits.
* Gain. The average training loss reduction gained when using a feature for splitting.
4. Good feature attribution method should follow:
* **Consistency**. Whenever we change a model such that it relies more on a feature, then the attributed importance for that feature should not decrease.
* **Accuracy**. The sum of all the feature importances should sum up to the total importance of the model. (For example if importance is measured by the R² value then the attribution to each feature should sum to the R² of the full model)
5. Feature importance attribution methods:
* Tree SHAP. A new individualized method we are proposing. **Only Tree SHAP is both consistent and accurate**
* Saabas. An individualized heuristic feature attribution method.
* mean(|Tree SHAP|). A global attribution method based on the average magnitude of the individualized Tree SHAP attributions.
* Gain. The same method used above in XGBoost, and also equivalent to the Gini importance measure used in scikit-learn tree models.
* Split count. Represents both the closely related “weight” and “cover” methods in XGBoost, but is computed using the “weight” method.
* Permutation. The resulting drop in accuracy of the model when a single feature is randomly permuted in the test data set.
6. **the summary is that a proof from game theory on the fair allocation of profits leads to a uniqueness result for feature attribution methods in machine learning**. These unique values are called Shapley values, after Lloyd Shapley who derived them in the 1950’s. The SHAP values we use here result from a unification of several individualized model interpretation methods connected to Shapley values.
* **Tree SHAP is a fast algorithm that can exactly compute SHAP values** for trees in polynomial time instead of the classical exponential runtime 
* **The combination of a solid theoretical justification and a fast practical algorithm makes SHAP values a powerful tool for confidently interpreting tree models such as XGBoost’s gradient boosting machines.**
7. What SHAP package can do
* Feature importance (bar chart)
* Feature importance per customer (summary plot)
* SHAP dependence plot
* * Shap values (changes in log odds) vs. each of the features
* * show interaction effects (show two features simultaneously)
* force plot for each instance
* [force plot for all instance aggregated](https://github.com/slundberg/shap)
* [model agnostic SHAP value estimation](https://github.com/slundberg/shap)
* SHAP interaction values
* additional visualizations

### [Gradient Descent — Demystified](https://towardsdatascience.com/gradient-descent-demystified-bc30b26e432a)
1. **Gradient descent** is very useful when it is not possible to solve for where the derivative = 0 and it is the reason why Gradient Descent can be used in so many different situations.
2. **Learning Rate**: Gradient descent determines the Step size by multiplying the slope by a small number called **The Learning Rate**
* new intercept = old intercept - Step size = old intercept - learning rate * Slope
* GD stops when Step Size is very close to 0 <=> the slope is very close to 0. In practice, the Minimum Step Size is 0.001 or smaller.
* GD also includes a limit on the number of steps it will take before giving up. In practice, the Maximum Number of Steps >= 1000
* When you have multiple derivatives for different variables of the same function, they are call a Gradient.
* We use the Gradient to descend to lowest point in the loss function, this is why this algorithm is called Gradient Descent.
3. Steps
* 1. Take the derivatives (Gradient) of the Loss Function.
* 2. Pick random numbers for the parameters
* 3. Plug the parameter values into the derivatives (Gradient)
* 4. Calculate the step sizes: Step size = Slope * Learning Rate (Slope is the derivative)
* 5. Calculate the new parameters: New parameter = Old parameter - Step size. Go to Step 3 and repeat until step size is very small or we reach the maximum number of iterations.
4. **Stochastic Gradient Descent**: The calculation of New parameters could take very long to finish when there are a lots of samples in the training datasets. So there is a thing called **Stochastic Gradient Descent** that uses a randomly selected subset of the training dataset at every step rather than the full dataset.

### [Shapley value and Game Theory](https://www.analyticsvidhya.com/blog/2019/11/shapley-value-machine-learning-interpretability-game-theory/)
1. the Shapley value for each variable (payout) is basically trying to find the correct weight such that the sum of all Shapley values is the difference between the predictions and average value of the model. In other words, **Shapley values correspond to the contribution of each feature towards pushing the prediction away from the expected value**.
2. Shap library in python
* optimized functions for interpreting tree-based models
* a model agnostic explainer function for interpreting any black-box model for which the predictions are known.
3. In the model agnostic explainer, SHAP leverages Shapley values in the below manner. To get the importance of feature X{i}:
* Get all subsets of features S that do not contain X{i}
* Compute effect on our predictions of adding X{i} to all those subsets. For these subsets, SHAP does not go on and retrain the model for each subset. Instead, **for the removed or left out feature, it just replaces it with the average value of the feature and generates the predictions**.
* Aggregate all contributions to compute the marginal contribution of the feature
4. Visualization
* local interpretation for a single observation with force graph
* globe interpretation for all features and observations with summary plot
* dependence plot for single feature
* dependence plot for 2 features and their interactions
* others

# [LIME: another interpretation method for machine learning](https://www.analyticsvidhya.com/blog/2017/06/building-trust-in-machine-learning-models/?utm_source=blog&utm_medium=shapley-value-machine-learning-interpretability-game-theory)
1. There is always a trade-off between accuracy (performance) of models & its interpretability.
* In general, if accuracy has to be improved, data scientists have to resort to using complicated algorithms like Bagging, Boosting, Random Forests etc. which are “Blackbox” methods.
* On the other hand, in a business setting, simpler models that are more interpretable like Linear Regression, Logistic Regression, Decision Trees, etc. are used even if the predictions are less accurate.
* This situation has got to change – **the trade-off between accuracy & interpretability is not acceptable**. We need to find ways to use powerful black-box algorithms even in a business setting and still be able to explain the logic behind the predictions intuitively to a business user.
2. [LIME: Locally Interpretable Model-Agnostic Explanations](https://homes.cs.washington.edu/~marcotcr/blog/lime/)
* **Local refers to local fidelity** - i.e., we want the explanation to really reflect the behaviour of the classifier "around" the instance being predicted. This explanation is useless unless **it is interpretable - that is, unless a human can make sense** of it. Lime is able to explain any model without needing to 'peak' into it, so it is **model-agnostic**.
* an algorithm that can explain the predictions of any classifier or regressor in a faithful way, by approximating it locally with an interpretable model
* why shall we explain a model? The prediction is then explained by an “explainer” that highlights the symptoms that are most important to the model. With this information about the rationale behind the model, **the doctor is now empowered to trust the model—or not**.
* * **Having explanations lets you make an informed decision** about how much you trust the prediction or the model as a whole, and 
* * **provides insights that can be used to improve the model**
* * **Trust is crucial for effective human interaction with machine learning systems, and we think explaining individual predictions is an effective way of assessing trust**. LIME is an efficient tool to facilitate such trust for machine learning practitioners and a good choice to add to their tool belts
![how to explain](https://www.oreilly.com/content/wp-content/uploads/sites/2/2019/06/figure1-a9533a3fb9bb9ace6ee96b4cdc9b6bcb.jpg)
* understanding the model’s predictions can be an additional useful tool when deciding if a model is trustworthy or not, because humans often have good intuition and business intelligence that is hard to capture in evaluation metrics.
![how to make decision](https://www.oreilly.com/content/wp-content/uploads/sites/2/2019/06/figure2-802e0856e423b6bf8862843102243a8b.jpg)
* The key intuition behind LIME is that **it is much easier to approximate a black-box model by a simple model locally** (in the neighborhood of the prediction we want to explain), as opposed to trying to approximate a model globally. 
3. What are explanations?
* [**Intuitively, an explanation is a local linear approximation of the model's behavior**](https://github.com/marcotcr/lime). While the model may be very complex globally, it is easier to approximate it around the vicinity of a particular instance. While treating the model as a black box, we perturb the instance we want to explain and learn a sparse linear model around it, as an explanation.
4. [More tutorials on LIME](https://github.com/marcotcr/lime)
* [APIs documentation](https://lime-ml.readthedocs.io/en/latest/lime.html#module-lime.lime_tabular)
5. [LIME is model-agnostic, meaning that it can be applied to any machine learning model. The technique attempts to understand the model by perturbing the input of data samples and understanding how the predictions change.](https://towardsdatascience.com/understanding-model-predictions-with-lime-a582fdff3a3b). Model-specific approaches aim to understand the black model machine learning model by analysing the internal components and how they interact. **In deep learning models, it is e.g. possible to investigate activation units and to link internal activations back to the input.** This requires a thorough understanding of the network and doesn’t scale to other models.
* LIME provides local model interpretability. LIME modifies a single data sample by tweaking the feature values and observes the resulting impact on the output. Often, this is also related to what humans are interested in when observing the output of a model. The most common question is probably: **why was this prediction made or which variables caused the prediction?**
* Feature importance’s explain on a dataset level which features are important. **It allows you to verify hypotheses** and whether the model is overfitting to noise, but it is hard to diagnose specific model predictions.
* **The output of LIME is a list of explanations**, reflecting the contribution of each feature to the prediction of a data sample. This provides **local interpretability**, and it also allows to determine which feature changes will have most impact on the prediction.
* **An explanation is created by approximating the underlying model locally by an interpretable one**. Interpretable models are e.g. linear models with strong regularisation, decision tree’s
* * The interpretable models are trained on small perturbations of the original instance and should only provide a good local approximation. 
* * The ‘dataset’ is created by e.g. adding noise to continuous features, removing words or hiding parts of the image.
* * By only approximating the black-box locally (in the neighborhood of the data sample) the task is significantly simplified.
6. Limitations
* In the current implementation, only linear models are used to approximate local behaviour. To a certain extent, this assumption is correct when looking at a very small region around the data sample. By expanding this region however, it is possible that a linear model might not be powerful enough to explain the behavior of the original model.
* Non-linearity at local regions happens for those datasets that require complex, non-interpretable models. Not being able to apply LIME in these scenario’s is a significant pitfall.
* Secondly, the type of modifications that need to be performed on the data to get proper explanations are typically use case specific. Often, simple perturbations are not enough. **Ideally, the perturbations would be driven by the variation that is observed in the dataset.** Manually steering the perturbations on the other is probably not a great idea, as it most likely would introduce bias into the model explanations.
7. [Why interpretability of machine learning models?](https://towardsdatascience.com/interpretability-in-machine-learning-70c30694a05f)
* **The majority of machine learning successes boil down to large scale pattern recognition on the collected independent and identically distributed data.**


### [One-hot Encoding](https://stackoverflow.com/questions/54345667/onehotencoder-categorical-features-deprecated-how-to-transform-specific-column)

### [Stochastic Gradient Descent](https://www.youtube.com/watch?v=vMh0zPT0tLI)
### [Why logistic regression is a linear model?](https://homes.cs.washington.edu/~marcotcr/blog/linear-classifiers/)
### [Cox proportional hazards with XGBoost and Shapley values](https://slundberg.github.io/shap/notebooks/NHANES%20I%20Survival%20Model.html)
### L1/L2 regularization
### [ML Glossary](https://ml-cheatsheet.readthedocs.io/en/latest/index.html)