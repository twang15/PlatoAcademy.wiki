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