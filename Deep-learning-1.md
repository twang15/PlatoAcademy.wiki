### Deep learning lectures
0. [Stanford 224, 2021 winter](http://web.stanford.edu/class/cs224n/): Natural Language Processing with Deep Learning
1. Stanford 230
* [2018, Andrew NG](https://cs230.stanford.edu/lecture/)
2. [Stanford 229](http://cs229.stanford.edu/syllabus-spring2021.html): introduction to machine learning and statistical pattern recognition
* supervised learning (generative/discriminative learning, parametric/non-parametric learning, neural networks, support vector machines); unsupervised learning (clustering, dimensionality reduction, kernel methods); learning theory (bias/variance tradeoffs, practical advice); reinforcement learning and adaptive control. The course will also discuss recent applications of machine learning, such as to robotic control, data mining, autonomous navigation, bioinformatics, speech recognition, and text and web data processing.
3. [Stanford 231n](http://cs231n.stanford.edu/): Convolutional Neural Networks for Visual Recognition
4. [Stanford 228](https://cs228.stanford.edu/): Probabilistic Graphical Models
5. [Stanford Engineering Everywhere](https://see.stanford.edu/Course)
* The Fourier transform and its Applications
* Convex optimization I
* Convex optimization II
* Introduction to Robotics
6. [Machine Learning 2021 Spring](https://speech.ee.ntu.edu.tw/~hylee/ml/2021-spring.html): 台湾大学，李宏毅
7. [NTB, introduction to machine learning](https://stdm.github.io/ml-course/)

2. MIT
3. Deep Learning Specialization: 
* coursera: 5 courses, [Andrew NG](https://www.coursera.org/specializations/deep-learning#courses)
* deep learning AI: https://www.deeplearning.ai/program/deep-learning-specialization/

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
