### Deep learning lectures
0. [Stanford 224, 2021 winter](http://web.stanford.edu/class/cs224n/): Natural Language Processing with Deep Learning
1. Stanford 230
* [2018, Andrew NG](https://cs230.stanford.edu/lecture/)
* [2019](https://cs330.stanford.edu/)
2. [Stanford 229](http://cs229.stanford.edu/syllabus-spring2021.html): introduction to machine learning and statistical pattern recognition
* supervised learning (generative/discriminative learning, parametric/non-parametric learning, neural networks, support vector machines); unsupervised learning (clustering, dimensionality reduction, kernel methods); learning theory (bias/variance tradeoffs, practical advice); reinforcement learning and adaptive control. The course will also discuss recent applications of machine learning, such as to robotic control, data mining, autonomous navigation, bioinformatics, speech recognition, and text and web data processing.
* [Stanford cs229, 2018, Andrew NG](https://www.youtube.com/watch?v=jGwO_UgTS7I)
3. [Stanford 231n](http://cs231n.stanford.edu/): Convolutional Neural Networks for Visual Recognition
4. [Stanford 228](https://cs228.stanford.edu/): Probabilistic Graphical Models
5. [Stanford Engineering Everywhere](https://see.stanford.edu/Course)
* The Fourier transform and its Applications
* Convex optimization I
* Convex optimization II
* Introduction to Robotics
6. [Machine Learning 2021 Spring](https://speech.ee.ntu.edu.tw/~hylee/ml/2021-spring.html): 台湾大学，李宏毅
7. [NTB, introduction to machine learning](https://stdm.github.io/ml-course/)
8. MIT
9. Deep Learning Specialization: 
* coursera: 5 courses, [Andrew NG](https://www.coursera.org/specializations/deep-learning#courses)
* deep learning AI: https://www.deeplearning.ai/program/deep-learning-specialization/
10. [Machine learning Mastery](https://machinelearningmastery.com/start-here/)
* Foundations
* Beginner
* Intermediate
* Advanced
11. [NLU, Stanford 2021](https://web.stanford.edu/class/cs224u/index.html)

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

### Multi-task learning
### End-to-end Learning
* [hand-design features may help when you do not have that much data. **Because it injects some of the domain experts' expertise into the features directly.**](https://www.youtube.com/watch?v=l_-CUyEx_x4&list=RDCMUCcIXc5mJsHVYTZR1maL5l9w&index=4)
### [Transfer learning](https://www.youtube.com/watch?v=yofjFQddwHE&list=RDCMUCcIXc5mJsHVYTZR1maL5l9w&index=2)
* retrain the pre-trained neural network with new loss (and weights to loss from the last layer) and target function
* * initialize the last layer weights randomly
* * depending on how much data you have, you can decide to choose only subsets of the layers or even add new layers
* Pre-training and fine-tuning: take a pre-trained model and then retraining/retargeting the whole network with new data is called fine-tuning
* the closer a layer is to the input layer, the lower features it learns. input -> low level/layer features -> medium level/layer features -> high-level/layer features -> targets
1. Bayes optimal error: the best possible achievable error for a perfect function mapping from X to Y
2. Human-level error: When your model performs worse
* get more labeled data from human experts
* Gain insights from manual error analysis: why did a person get it right?
* better analysis of bias/variance

### [Error Analysis](https://www.youtube.com/watch?v=NUmbgp1h64E&list=RDCMUCcIXc5mJsHVYTZR1maL5l9w&index=15)
1. Avoidable bias: the gap between human-level error (proxy for Bayes error) and training error
* manual error analysis: to understand why human does it right
* longer training: increase model complexity
* larger model: increase model complexity, hyper-parameter search, larger model(RNN/CNN)
* use better optimization algorithm: momentum, atom, etc
2. Variance: the gap between training error and dev error
* regularization: to reduce model complexity, L2/drop out
* larger training set: to better capture the distribution of dev set, data augumentation, hyper-parameter search, larger model(RNN/CNN)

### [Surpass human-level performance](https://www.youtube.com/watch?v=dM0exrbVZ08&list=RDCMUCcIXc5mJsHVYTZR1maL5l9w&index=6)
1. Once surpassing human-level performance, it would be harder to improve further.
2. Why it is possible to surpass human-level performance?
* machine has access to larger dataset than human
* * advertising
* even for natural perception tasks like speech recognition/face recognition/medical image

### [Error analysis 2](https://www.youtube.com/watch?v=JoAxZsdw_3w&list=RDCMUCcIXc5mJsHVYTZR1maL5l9w&index=19)
1. Categorize and count mis-classified examples in each category
* focus on improving the one with the largest number
2. Dev and test must come from the same distribution
* train set and dev/test may come from slightly different distribution and there are measures to account for this.

### Build first system quickly and then iterate
1. Set up dev/test set and single numeric metric
2. Build initial system quickly
3. Use Bias/variance analysis & Error analysis to prioritize next steps

### [ResNet](https://www.youtube.com/watch?v=ZILIbUvp5lk&list=RDCMUCcIXc5mJsHVYTZR1maL5l9w&index=23)
### [Bias and Variance With Mismatched Data](https://www.youtube.com/watch?v=2BH49JG_sTs&list=TLPQMDkwODIwMjHXivZnZ2JzQw&index=46)
1. Train set and training-dev set have the same distribution, D1
2. Dev set and test set have the sam distribution, D2
3. D1 and D2 are different.
4. Training is only done on train set, then error analysis is done on train set, training-dev set and dev set.
5. Diagnosis: human-level error, training error, training-dev error, dev error, test error
* if the gap between human level error and training error is large, then it is due to avoidable bias.
* if the gap between human level error and training error is small, then the large gap between train set and training-dev set is due to dataset variance
* if the gap between train set and training-dev is small, then the large gap between training-dev and dev set is due to dataset mismatch (because training-dev and dev comes from different distributions)
* if the gap between training-dev and dev set is small, then the large gap between dev error and test error is due to overfitting on dev set. You need to find a big dev set.

### [Addressing data mismatch](https://www.youtube.com/watch?v=sn_QSB7T1xo&list=TLPQMDkwODIwMjHXivZnZ2JzQw&index=47)
1. Carry out manual error analysis to try to understand the difference between training and dev/test sets
2. Make training data more similar, or collect more data similar to dev/test sets.
* Artificial data synthesis
* data augumentation
