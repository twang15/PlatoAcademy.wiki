### Deep learning lectures
1. Stanford 229, Andrew NG
2. MIT
3. Deep Learning Specialization: 5 courses, [Andrew NG](https://www.coursera.org/specializations/deep-learning#courses)

### tanh and sigmoid
1. tanh (tangent hyperbolic) vs. sigmoid
https://brenocon.com/blog/2013/10/tanh-is-a-rescaled-logistic-sigmoid-function/
2. Hyper-parameter: 
* alpha: learning rate (tier 1)
* beta: momentum (tier 2)
* #hidden units (tier 2)
* mini-batch size: execution speed (tier 2)
* learning rate decay: change learning rate per epochs (tier 3)
* #layers: (tier 3)
* beta1, beta2, epsilon: if using Adam optimizer, default (0.9, 0.9, 10e-8) are good enough. (tier 4)
3. [sampling on log-scale](https://www.coursera.org/lecture/deep-neural-network/hyperparameters-tuning-in-practice-pandas-vs-caviar-DHNcc)
* uniformly sample [a, b], then transform into [10^a, 10^b] so as to uniformly sample [10^a, 10^b].
* 1/(1-beta): when beta is close to 1 (e.g., from 0.9 to 0.999), small change to beta can change 1/(1-beta) significantly. 
* * uniformly sample beta within [0.001, 0.1]: first uniform sample r in [-3, -1], then beta = 1-10^r
