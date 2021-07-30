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