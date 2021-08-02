### Ensemble learning: Stacking, Boosting, Bagging
1. [Bagging (voting)](https://machinelearningmastery.com/voting-ensembles-with-python/)
* **hard voting** ensemble involves summing the votes for crisp class labels from other models and predicting the class with the most votes. 
* **soft voting** ensemble involves summing the predicted probabilities for class labels and predicting the class label with the largest sum probability.
* Use voting ensembles when:
* * All models in the ensemble have generally the same good performance.
* * All models in the ensemble mostly already agree.
* Hard voting is for models that predict class labels.
* Soft voting is for models that predict class membership probabilities.
* **The voting ensemble is not guaranteed to provide better performance than any single model used in the ensemble**. If any given model used in the ensemble performs better than the voting ensemble, that model should probably be used instead of the voting ensemble.
* Use a voting ensemble if:
* * It results in better performance than any model used in the ensemble.
* * It results in a lower variance than any model used in the ensemble.
* Voting ensembles are most effective when:
* * Combining multiple fits of a model trained using stochastic learning algorithms.
* * Combining multiple fits of a model with different hyperparameters.
* **A limitation of the voting ensemble** is that it treats all models the same, meaning all models contribute equally to the prediction. This is a problem if some models are good in some situations and poor in others. Two improvements:
* * Weighted Average Ensemble (blending)
* * Stacked Generalization (stacking)

2. [Stacking](https://machinelearningmastery.com/stacking-ensemble-machine-learning-with-python/)
* [Stacking from Scratch in python](https://machinelearningmastery.com/implementing-stacking-scratch-python/)
* [Stacking Ensemble for Deep Learning Neural Networks in Python](https://machinelearningmastery.com/stacking-ensemble-for-deep-learning-neural-networks/)
3. [Super Learner Ensembles](https://machinelearningmastery.com/super-learner-ensemble-in-python/)

### Practices
1. Perceptron:
* [Perceptron Algorithm for Classification in Python](https://machinelearningmastery.com/perceptron-algorithm-for-classification-in-python/)
* [How To Implement The Perceptron Algorithm From Scratch In Python](https://machinelearningmastery.com/implement-perceptron-algorithm-scratch-python/)
2. [How to Implement Stacked Generalization (Stacking) From Scratch With Python](https://machinelearningmastery.com/implementing-stacking-scratch-python/)
3. [How to Develop a Weighted Average Ensemble for Deep Learning Neural Networks](https://machinelearningmastery.com/weighted-average-ensemble-for-deep-learning-neural-networks/)
4. [How to Develop a Stacking Ensemble for Deep Learning Neural Networks in Python With Keras](https://machinelearningmastery.com/stacking-ensemble-for-deep-learning-neural-networks/)
5. overfitting, under-fitting, and good fit 
* [How to use Learning Curves to Diagnose Machine Learning Model Performance](https://machinelearningmastery.com/learning-curves-for-diagnosing-machine-learning-model-performance/)
* [Overfitting and Underfitting With Machine Learning Algorithms](https://machinelearningmastery.com/overfitting-and-underfitting-with-machine-learning-algorithms/)
* [How to Avoid Overfitting in Deep Learning Neural Networks](https://machinelearningmastery.com/introduction-to-regularization-to-reduce-overfitting-and-improve-generalization-error/)

### Bias, Variance, and irreducible errors
1. [**High bias** usually stems from oversimplifying model assumptions, while **high variance** from overcomplex assumptions. **Irreducible error**, as the name suggests, is irrelevant of the underlying model and has to do with the inherent noise in the problem.](https://towardsdatascience.com/the-bias-variance-tradeoff-8818f41e39e9)
* When our model suffers from high bias, the average response of the model is far from the true value and we call this underfitting.
* When our model suffers from high variance, this is usually a result of its inability to generalize well beyond the training data and we call this overfitting.
2. [Variance: Generally, nonlinear machine learning algorithms that have a lot of flexibility have a high variance](https://machinelearningmastery.com/gentle-introduction-to-the-bias-variance-trade-off-in-machine-learning/)
* low-variance machine learning algorithms include: Linear Regression, Linear Discriminant Analysis and Logistic Regression.
* high-variance machine learning algorithms include: Decision Trees, k-Nearest Neighbors and Support Vector Machines.
3. [Generally, linear algorithms have a high bias making them fast to learn and easier to understand but generally less flexible.](https://machinelearningmastery.com/gentle-introduction-to-the-bias-variance-trade-off-in-machine-learning/) In turn, they have lower predictive performance on complex problems that fail to meet the simplifying assumptions of the algorithms bias.
* low-bias machine learning algorithms include: Decision Trees, k-Nearest Neighbors and Support Vector Machines.
* high-bias machine learning algorithms include: Linear Regression, Linear Discriminant Analysis and Logistic Regression.
* Linear machine learning algorithms often have a high bias but a low variance.
* Nonlinear machine learning algorithms often have a low bias but a high variance.
4. There is **no escaping the relationship between bias and variance in machine learning.**
* Increasing the bias will decrease the variance.
* Increasing the variance will decrease the bias.
5. Practices
* [Gentle Introduction to the Bias-Variance Trade-Off in Machine Learning](https://machinelearningmastery.com/gentle-introduction-to-the-bias-variance-trade-off-in-machine-learning/)
* [Calculate the Bias-Variance Trade-off with Python](https://machinelearningmastery.com/calculate-the-bias-variance-trade-off/)
* [How to Reduce Variance in a Final Machine Learning Model](https://machinelearningmastery.com/how-to-reduce-model-variance/)
* * two common sources of variance: The noise in the training data (incur **Training Data Variance**); The use of randomness in the machine learning algorithm (Choice of random split points in random forest, Random weight initialization in neural networks, Shuffling training data in stochastic gradient descent, incur **Algorithm Variance**)
* * Measure Algorithm Variance
* * Measure Training Data Variance
* * **Often, combined variance is estimated by running repeated k-fold cross-validation on a training dataset then calculating the variance or standard deviation of the model skill**.
* [How to train a final machine learning model](https://machinelearningmastery.com/train-final-machine-learning-model/)
* [A Gentle Introduction to the Law of Large Numbers in Machine Learning](https://machinelearningmastery.com/a-gentle-introduction-to-the-law-of-large-numbers-in-machine-learning/)
6. [Cross-validation error and Training error with respect to regularization](https://www.youtube.com/watch?v=4MKN-JkNGXY)
* small lambda (High variance): more freedom to fit the training dataset, lower training error but high cross-validation error (over-fitting)
* big lambda (High Bias): less freedom to fit the training dataset, high training error and high cross-validation error (under-fitting)
* at any give point, model_error = bias^2 + variance + e^2. But at different point, the sum is different and the trade-off (hyper-parameter tuning/regularization/learning) is to find a smallest sum (model error) and similar performance between training and cross-validation or training and testing datasets.
7. [Error with respect to training set size](https://www.youtube.com/watch?v=ISBGFY-gBug) 
* High bias: both training error and cross-validation error is large, but the gap is small. Getting more data is unlikely to help.
* High variance: the gap between training error and cross-validation (test) error is large. Getting more data is more likely to help.
8. [How to improve model performance](https://www.youtube.com/watch?v=yoYA1MFpYRg)
* Get more training examples (sensitivity analysis on training set size): fix high variance 
* Try fewer/more features (feature selection)
* * fewer features: fix high variance
* * more features: fix high bias
* Hyper-parameter tuning (intelligent search)
* * decreasing lambda: fix high bias
* * increasing lambda: fix high variance
* Change your model (model selection)

![bias-variance trade-off](https://miro.medium.com/max/1400/1*oO0KYF7Z84nePqfsJ9E0WQ.png)

9. Neural network: draw learning curve (error to number of parameters, error to epoch)
* small neural network, fewer parameters, prone to under-fitting
* larger neural network, more parameters, prone to over-fitting.
* * use random drop out rate to randomly drop some connections
* * use larger lambda
10. [Bias-Variance Tradeoff](https://towardsdatascience.com/the-bias-variance-tradeoff-8818f41e39e9)
* **The generalization (test) error**, which is the error in unseen data, can be decomposed in bias error (error from wrong model assumptions), variance (error from sensitivity to small fluctuations in training data) and irreducible error (inherent noise in the problem itself)
* **high bias**: the average response of the model is far from the true value and we call this **underfitting**
* **high variance**: a result of its inability to generalize well beyond the training data and we call this **overfitting**
* **Our goal is to build a model that achieves a balance between bias and variance so that the combined error of these two competing forces is minimum**
* Usually, traditional machine algorithms (e.g., regression algorithms, gradient boosting trees, SVMs, etc) suffer from the bias-variance tradeoff as model complexity increases. **Recent advances in deep learning though have questioned the established notion of increased variance with model complexity as long as there’s abundance of training data.**
* Model complexity can be reflected in the following terms. Each of them can be used as the x-axis for learning curve (y-axis is always error)
* * training set size
* * lambda
* * epoch for deep learning
* * number of parameters: e.g., number of layers/nodes/non-zero coefficient in neural network or any models
11. The API tool (python package) to decompose bias-variance for a given model on a test/train set
* mathematical proof: [boot-strapping bias-variance code example](https://towardsdatascience.com/the-bias-variance-tradeoff-8818f41e39e9)
* ad-hoc code example for Bias-variance Decomposition: [boot-strapping bias-variance code example](https://towardsdatascience.com/the-bias-variance-tradeoff-8818f41e39e9)
* mlxtend: [Bias-variance Decomposition with boot strapping](http://rasbt.github.io/mlxtend/user_guide/evaluate/bias_variance_decomp/#api)
12. [**We evaluate quantitatively overfitting / underfitting by using cross-validation.**](https://scikit-learn.org/stable/auto_examples/model_selection/plot_underfitting_overfitting.html#sphx-glr-auto-examples-model-selection-plot-underfitting-overfitting-py)
* calculate the mean squared error (MSE) on the validation set, the higher, the less likely the model generalizes correctly from the training data.
* **Validation curve**: [it is sometimes helpful to plot the influence of a single hyperparameter on the training score and the validation score to find out whether the estimator is overfitting or underfitting for some hyperparameter values.](https://scikit-learn.org/stable/modules/learning_curve.html)
* **If the training score and the validation score are both low, the estimator will be underfitting**. 
* **If the training score is high and the validation score is low, the estimator is overfitting and otherwise it is working very well.**
* Why should we perform nested cross-validation?
* * If we optimized the hyperparameters based on a validation score, then the validation score is biased and not a good estimate of the generalization any longer. To get a proper estimate of the generalization we have to compute the score on another test set.
13. **Baseline score**: [is the accuracy score we obtain from a null model — a model that always predicts the mean in case of a regression problem, and the majority class in case of a classification problem.](https://medium.com/@karenovna.ak/part-ii-evaluating-a-predictive-model-cross-validation-and-bias-and-variance-tradeoff-9874b836cd2e) Such a model has no predictive power. Prior to any model evaluation, a baseline score should always be obtained to give us an idea of what the lowest bar for our model is. The train score, test score and cross validation score must all beat the baseline score in order for us to be confident that the model has any predictive power at all. If these scores are roughly about the same as the baseline score, then we can certainly know that the model is no good and we should just discard it.
14. [Validation curve: is for single parameter tuning.](https://stdm.github.io/downloads/courses/ML/V06_BiasVariance-LearningCurves.pdf), p31
* Determine training and test scores for varying parameter values. we can use cross validation score together with train score and test score obtained from a simple train-test split to diagnose bias and variance issues with a model
* [plot scores for an estimator with different values of a specified parameter](https://stdm.github.io/downloads/courses/ML/V06_BiasVariance-LearningCurves.pdf), p32
* [How can I plot validation curves using the results from GridSearchCV?](https://stackoverflow.com/questions/62363657/how-can-i-plot-validation-curves-using-the-results-from-gridsearchcv)
* * You can use the cv_results_ attribute of GridSearchCV and get the results for each combination of hyper parameters. Validation Curve is meant to depict the impact of single parameter's values on training and cross validation score. Since you are fine tuning multiple parameters using GridSearchCV, we could create multiple plots to visualise the impact of each parameter. Catch is that we have to average out the other parameters, when we want to study a particular parameter. We can achieve this by doing groupby on each param separately and then aggregate the results.

![connect between train score, cross-validation score, bias, variance](https://miro.medium.com/max/1400/1*S8twsjEIDSmRj2YtW9Urig.png)

15. Learning curve: [shows the validation and training score of an estimator for varying numbers of training samples. It is a tool to find out how much we benefit from adding more training data and whether the estimator suffers more from a variance error or a bias error.](https://scikit-learn.org/stable/modules/learning_curve.html)
* [plot Training and Test Error as function of data size](https://stdm.github.io/downloads/courses/ML/V06_BiasVariance-LearningCurves.pdf), p35
* * different from error/loss per training step in Neural Network. (can also be used to determine whether overfitting/underfitting happens). If underfitting, add more parameters/more epochs; if overfitting, increase drop out rate or decrease epochs
* * different from validation curve for a single tuning parameter
* High bias: both training error and validation error is high
* * Getting more data is less likely to help
* High variance: training error - validation error = gap, gap is big
* * Getting more data is more likely to help
16. [Actions for combat with under-fitting or over-fitting](https://stdm.github.io/downloads/courses/ML/V06_BiasVariance-LearningCurves.pdf), p57
* Under-fitting, High bias
* * add more features (e.g., polynomial features, the current features are not representative)
* * Bigger model
* * more epochs (train longer)
* * New model architecture
* Over-fitting, High variance
* * Getting more data/examples
* * Building ensemble of models: utilize limited data best
* * Try smaller sets of features (increase the ratio of sample size to number of features)
* * increase regularization (decrease number of parameters to fit)
17. [NG NIPS Tutorial on how to train deep learning speech model](https://media.nips.cc/Conferences/2016/Slides/6203-Slides.pdf)
* divide data sets into train/dev/test. 
* * train for training different models with various parameters/architecture, 
* * then use dev to evaluate and select the best model; 
* * then use test to measure an unbiased prediction performance. The performance measured by dev sets could be biased because the best model could be an overfitting model on dev (an overfitting model on dev could have high variance on test. Without test set, it is difficult to know whether the performance of the best model is over-estimated. If performance on test is similar to that on dev, then there is no over-fitting on dev, the performance on dev and test should be similar. Otherwise, there is sth wrong, e.g., data dismatch between train/dev and test)
18. 我查到了nestedCV 进行hyper-parameter tuning之后，最终的模型应该怎样训练了：用GridSearchCV或者RandomSearchCV在全部的原始数据集上进行最后一次超参数选择，选出最佳超参数后，再在全部的原始数据集上fit最后的模型。
* [How Do You Configure the Final Model?](https://machinelearningmastery.com/nested-cross-validation-for-machine-learning-with-python/): The final model is configured and fit using the procedure applied in one pass of the outer loop, e.g. the outer loop applied to the entire dataset. As follows:
* 1. An algorithm is selected based on its performance on the outer loop of nested cross-validation.
* 2. Then the inner-procedure is applied to the entire dataset.
* 3. The hyperparameters found during this final search are then used to configure a final model.
* 4. The final model is fit on the entire dataset.
* 5. This model can then be used to make predictions on new data. **We know how well it will perform on average based on the score provided during the final model tuning procedure.**
19. Reference: 
* [NTB, learning curve/validation curve, no-free-lunch theorem, bias-variance decomposition](https://stdm.github.io/downloads/courses/ML/V06_BiasVariance-LearningCurves.pdf)
* [NTB, introduction to machine learning](https://stdm.github.io/ml-course/)
* [Bias-variance Decomposition toolkit, Python](http://rasbt.github.io/mlxtend/user_guide/evaluate/bias_variance_decomp/#api)
* [Bias-variance Decomposition Proof and experiments, Python](https://towardsdatascience.com/the-bias-variance-tradeoff-8818f41e39e9)

### Classification
1. [Binary classification, multi-class, multi-label, imbalanced](https://machinelearningmastery.com/types-of-classification-in-machine-learning/)
2. [One-vs-Rest and One-vs-One for Multi-Class Classification](https://machinelearningmastery.com/one-vs-rest-and-one-vs-one-for-multi-class-classification/)
*  [MultiOutputClassifier treats each label independently whereas multi-label classifiers may treat the multiple classes simultaneously, accounting for correlated behavior among them](https://scikit-learn.org/stable/modules/multiclass.html)

### [One-hot Encoding](https://stackoverflow.com/questions/54345667/onehotencoder-categorical-features-deprecated-how-to-transform-specific-column)
### [Why logistic regression is a linear model?](https://homes.cs.washington.edu/~marcotcr/blog/linear-classifiers/)
### [Cox proportional hazards with XGBoost and Shapley values](https://slundberg.github.io/shap/notebooks/NHANES%20I%20Survival%20Model.html)
### L1/L2 regularization
### [ML Glossary](https://ml-cheatsheet.readthedocs.io/en/latest/index.html)
### Maximum Likelihood Estimation (MLE) vs Maximum A Posteriori (MAP)
1. https://www.cnblogs.com/rossiXYZ/p/12150015.html
2. https://wiseodd.github.io/techblog/2017/01/01/mle-vs-map/