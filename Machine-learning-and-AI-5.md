### [Stochastic Gradient Descent](https://www.youtube.com/watch?v=vMh0zPT0tLI)
1. Schedule: The way the Learning Rate changes from relatively large to relatively small
2. Mini-batch: using a mini-batch for each step takes the best of both worlds between using just one sample and all of the data at each step.
* similar to using all of the data, using a mini-batch can result in more stable estimates of the parameters in fewer steps
* like using just one sample per step, using a mini-batch is much faster than using all of the data
* SGD is just like GD except it only looks at one sample per step or a small subset (mini-batch) for each step
* SGD is great when we have tons of data and a lot of parameters.
* incremental and continual improvement with new data points

### [Random Forest](https://www.youtube.com/watch?v=J4Wdy0Wc_xQ)
1. Using a bootstrapped sample and considering only a subset of variables at each step results in a wide variety of trees.
* The diversity is what makes random forest more effective than individual decision trees.
* Bootstrapping the data plus using the aggregate to make a decision is called **bagging**
* Typically, about 1/3 of the original data does not end up in the bootstrapped dataset. This subset of the data is called **Out-of-Bag** data.
* The proportion of Out-of-Bag samples that were incorrectly classified is the **Out-of-Bag Error**.


### [One-hot Encoding](https://stackoverflow.com/questions/54345667/onehotencoder-categorical-features-deprecated-how-to-transform-specific-column)
### [Why logistic regression is a linear model?](https://homes.cs.washington.edu/~marcotcr/blog/linear-classifiers/)
### [Cox proportional hazards with XGBoost and Shapley values](https://slundberg.github.io/shap/notebooks/NHANES%20I%20Survival%20Model.html)
### L1/L2 regularization
### [ML Glossary](https://ml-cheatsheet.readthedocs.io/en/latest/index.html)