### [Kurtosis](https://corporatefinanceinstitute.com/resources/knowledge/other/kurtosis/#:~:text=Kurtosis%20is%20a%20statistical%20measure,given%20distribution%20contain%20extreme%20values.)
1. Kurtosis is a statistical measure that defines how heavily the tails of a distribution differ from the tails of a normal distribution. In other words, **kurtosis identifies whether the tails of a given distribution contain extreme values**.
2. **In finance, kurtosis is used as a measure of financial risk**. A large kurtosis is associated with a high level of risk for an investment because it indicates that there are high probabilities of extremely large and extremely small returns.
3. **Skewness** essentially measures the symmetry of the distribution, while **kurtosis** determines the heaviness of the distribution tails.

### **Outliers**
for a given cutoff (so samples fall beyond the cutoff with probability p) of a given distribution, the number of outliers will follow a binomial distribution with parameter p, which can generally be well-approximated by the Poisson distribution with λ = pn. Thus if one takes a normal distribution with cutoff 3 standard deviations from the mean, p is approximately 0.3%, and thus for 1000 trials one can approximate the number of samples whose deviation exceeds 3 sigmas by a Poisson distribution with λ = 3.

### Population distribution, sample distribution, sampling distribution
1. The value of a statistics is a random sample from the statistics' sampling distribution.
We use mathematical arguments based on a statistic's sampling distribution to make statements about population parameters.
2. sampling distribution: [We have a population of x values whose histogram is the probability distribution of x.  Select a sample of size n from this population and calculate a sample statistic e.g. . **This procedure can be repeated indefinitely and generates a population of values for the sample statistic and the histogram is the sampling distribution of the sample statistics (e.g., sample mean)**.](http://makemeanalyst.com/observational-studies-and-experiments/population-distribution-sample-distribution-and-sampling-distribution/)
3. [**Every statistic has a sampling distribution**. For example, suppose that instead of the mean, medians were computed for each sample. The infinite number of medians would be called the **sampling distribution of the median**.](http://makemeanalyst.com/observational-studies-and-experiments/population-distribution-sample-distribution-and-sampling-distribution/)
4. The standard deviation of the sampling distribution of the mean is called the **standard error of the mean**. Similarly, the standard deviation of the sampling distribution of the median is called the **standard error of the median**.
![population and sample](https://i0.wp.com/makemeanalyst.com/wp-content/uploads/2017/05/Sample-Population-Sampling-Distribution.png?zoom=2&resize=578%2C389)

### [Observational Study](http://makemeanalyst.com/observational-studies-and-experiments/)
0. Observational Study: **In an observational study investigators observe subjects and measure variables of interest without assigning treatments to the subjects. The treatment that each subject receives is determined beyond the control of the investigator.** In observational study **researchers collect data in a way that does not directly interfere how the data arise**. It is merely observed.
From observation study, **we can only establish correlation or association between explanatory and response variable.**
1. Prospective Observational Study: If data is collected throughout the study then it is called prospective study.
2. Retrospective Observational Study: If an observational study uses it data from past then it is called retrospective study.
3. [Two types of Observational Study](https://www.iwh.on.ca/what-researchers-mean-by/observational-vs-experimental-studies): **Cohort study**: For research purposes, a cohort is any group of people who are linked in some way. Researchers compare what happens to members of the cohort that have been exposed to a particular variable to what happens to the other members who have not been exposed. **Case control study**: Here researchers identify people with an existing health problem (“cases”) and a similar group without the problem (“controls”) and then compare them with respect to an exposure or exposures.

### [Confounding variable](http://makemeanalyst.com/observational-studies-and-experiments/)
A confounding variable is related both to group membership and to the outcome of interest. **It is extraneous variable that affect both the explanatory and response variable and that make it seem like there is a relationship between them.  Its presence makes it hard to establish the outcome as being a direct consequence of group membership.**

### [Experiment](http://makemeanalyst.com/observational-studies-and-experiments/)
1. Experiment: [**In an experiment investigators apply treatments to experimental units** (people, animals, plots of land, etc.) and then proceed to observe the effect of the treatments on the experimental units.](http://makemeanalyst.com/observational-studies-and-experiments/) [Experimental studies are ones where researchers introduce an intervention and study the effects. Experimental studies are usually randomized, meaning the subjects are grouped by chance.](https://www.iwh.on.ca/what-researchers-mean-by/observational-vs-experimental-studies)
2. Randomized Experiment: [In a randomized experiment investigators control the assignment of treatments to experimental units using a chance mechanism. In an experiment as researchers randomly assign subjects to various treatments and therefore **it establishes causal connection between explanatory and response variable**.](http://makemeanalyst.com/observational-studies-and-experiments/) [**Randomized controlled trial (RCT)**: Eligible people are randomly assigned to one of two or more groups. One group receives the intervention (such as a new drug) while the control group receives nothing or an inactive placebo. The researchers then study what happens to people in each group. **Any difference in outcomes can then be linked to the intervention**.](https://www.iwh.on.ca/what-researchers-mean-by/observational-vs-experimental-studies)
3. Treatment and control group: In the design of experiments, **treatments are applied to experimental units in the treatment group(s)**. In comparative experiments, members of the complementary group, the **control group, receive either no treatment or a standard treatment**.
4. Strength and weakness between observational study and Experiment: [If a health problem is a rare condition, **a case control study (which begins with the existing cases)** may be the most efficient  way to identify potential causes. Or, if little is known about how a problem develops over time, a cohort study may be the best design. **The results of observational studies are, by their nature, open to dispute. They run the risk of containing confounding biases.** The RCT is still considered the “gold standard” for producing reliable evidence because little is left to chance. But there’s a growing realization that such research is not perfect, and that many questions simply can’t be studied using this approach. Such research is time-consuming and expensive](https://www.iwh.on.ca/what-researchers-mean-by/observational-vs-experimental-studies)
5. [Experimental error:  the variation in response among those experimental units exposed to the same treatment](http://makemeanalyst.com/observational-studies-and-experiments/)
6. [Treatment effect: that variation among experimental units exposed to different treatments](http://makemeanalyst.com/observational-studies-and-experiments/)

### [Three principles in experiment design](http://makemeanalyst.com/observational-studies-and-experiments/)
1. Control: Compare the treatment of interest to a control group to reduce experimental error by making the experiment more efficient.
2. Randomize: Randomly assign subject to treatments to ensure that this estimate is statistically valid.
3. Replicate: Collect a sufficiently large sample or replicate the entire study to provide an estimate of experimental error.

### [Sampling Method](http://makemeanalyst.com/observational-studies-and-experiments/sample-and-population/)
1. A sampling method is a procedure for selecting sample elements from a population. 
2. Sampling bias: Convenience Bias, Non-response sample bias, **Voluntary Response**: occurs when sample consist of people who volunteer to respond because they have strong opinion on the issue. Often, voluntary response samples **oversample** people who have strong opinions and **undersample** people who don’t care much about the topic of the survey. 
3. Simple Random Sample (SRS): Simple random sampling refers to a sampling method that has the following properties.
* The population consists of N objects.
* The sample consists of n objects.
* All possible samples of n objects are equally likely to occur.
4. Stratified Sampling: In stratified sampling, we divide the population into homogenous group called strata, then randomly sample from within each stratum.
5. Cluster sample: we divide the population in clusters or groups. Then randomly sample a few clusters then randomly sample from within these clusters. **Here Sampling error is greater than with random sampling**. **The main difference between Stratified sampling and cluster sampling is clusters may not be homogeneous.**
6. Simple Random Sample and Random Assignment: If subjects are selected from the population randomly and **each members of population has equal chance to get selected **and the sample is the representative of the entire population then it is called **random sampling**. Therefore the studies result are generalizable for population at large.  **Random assignment** is an aspect of experimental design in which study participants are assigned to the treatment or control group using a random procedure.

![causation and association](https://i2.wp.com/makemeanalyst.com/wp-content/uploads/2017/05/Random-Sample-and-Random-Assignment-2.png?zoom=2&resize=578%2C347)

7. Sampling w/ and W/O replacement: When a population element can be selected more than one time, we are **sampling with replacement**. When a population element can be selected only one time, we are **sampling without replacement**.

### Statistical Inference
---Classic Statistics
0. Correlation analysis
1. Point Estimate/Confidence Intervals
2. Hypothesis Test: Student T-test, Welch T-test, Anova, Chi-square, F-test, Parametric/Non-parametric, FDR
---Classic Machine Learning
3. Factor Analysis: PCA
3. Linear Regression/Logistic Regression
4. Classification/Hierarchical Clustering
---Modern Machine Learning
5. Deep learning: CV, NLP, Time series


### [Standard Error and precision of the estimate](http://makemeanalyst.com/observational-studies-and-experiments/point-estimates/)
The SE of the statistic provides a measure of the precision of the estimate
* A larger SE indicates a less precise point estimate
* A smaller SE indicates a more precise point estimate

### [Confidence Interval calculation and point estimate](https://amsi.org.au/ESA_Senior_Years/SeniorTopic4/4h/4h_2content_11.html)
1. Confidence Interval: Point Estimate +/- Critical Value x Standard Error

![Formula](https://i1.wp.com/makemeanalyst.com/wp-content/uploads/2017/05/Confidence-Interval-formula.png?zoom=2&resize=367%2C75)

2. confidence coefficients: Z-scores are appropriate confidence coefficients for a confidence interval of the mean when the population standard deviation (σ) is known. The level of confidence determines the z critical value.
* 99%,                                                                           2.58
* 95%,                                                                           1.96
* 90%,                                                                           1.645
3. Sample Deviation and Population Deviation: The sample standard deviation (s) provides an estimate of the population standard deviation (σ). Since n is large the unknown σ can be replaced by the sample value s.

![CI w/ sample standard deviation](https://i0.wp.com/makemeanalyst.com/wp-content/uploads/2017/05/Confidence-Interval-formula-for-unknown-population-sd.png?zoom=2&resize=315%2C75)

4. The standard error represents the standard deviation associated with the estimate, and roughly 90%/95%/99% of the time the estimate will be within 1.645/2(approximating 1.96)/2.58 standard errors of the parameter.  If the interval spreads out 1.645/2(approximating 1.96)/2.58 standard errors from the point estimate, we can be roughly 90%/95%/99% confident that we have captured the true parameter: point estimate ± 1.645/2(approximating 1.96)/2.58 × SE.
5. **Margin of error**:  In a confidence interval, z × SE is called the margin of error.
6. **Conditions for confidence interval for Population mean**: Some conditions need to be satisfied to use the above formula and to build the confidence interval. In fact, since this method is based on CLT it follows the same conditions for CLT.
* Independence: Sampled observations must be independent; Random sample/random assignment; If sampling without replacement, then needs to be n < 10% of population.
* Sample size/ skew: Either the population distribution is normal, or if the population distribution is skewed, the sample size is large (rule of thumb: n > 30). **If sample size is less than 30 then we use t-distribution.**
7. Interpretation of Confidence Interval: Suppose we took many samples and built a confidence interval from each sample using the above equation. Then about 90% of those intervals would contain the actual mean, µ.  This is the correct interpretation of confidence interval. It is incorrect to say that there is a probability of 0.90 that μ is between 11.15 and 12.05. In fact this probability is either 1 or 0 (μ either is or is not in the interval).

### [Hypothesis Testing](http://makemeanalyst.com/observational-studies-and-experiments/introduction-to-hypothesis-testing/)
1. The skeptic will not reject the null hypothesis (H0), unless the evidence in favor of the alternative hypothesis (HA) is so strong that she rejects H0 in favor of HA.
2. **Null Hypothesis** (H0):
* **Believed to be true unless there is overwhelming evidence to the contrary.**
* **It is the hypothesis the researcher is trying to disprove.**
* The hypothesis that states there is no statistical significance between two variables in the hypothesis.
3. **Alternative Hypothesis** (HA):
* Inverse of the null hypothesis.
* Holds true if the null hypothesis is rejected.
* States that there is a statistical significance between two variables.
4. Two possible outcomes:
* Reject H0 and accept HA because of sufficient evidence in the sample in favor or HA;
* Do not reject H0 because of insufficient evidence to support HA. **Failure to reject H0 does not mean the null hypothesis is true.** There is no formal outcome that says “accept H0.” **It only means that we do not have sufficient evidence to support HA.**
5. **Hypothesis Testing via CI**: This is quick and dirty approach for hypothesis testing. However, it doesn’t tell us the likelihood of certain outcome under the null hypothesis. In the other words it does not tell us  the p value.
6. **Hypothesis testing via p-Value**: p-value = P(Observed or more extreme outcome | H0 true) 
* If the p-value is low (lower than the significance level, α, which is usually 5 %) we say that it would be very unlikely to observe the data if the null hypothesis were true, and hence reject H0.
* If the p-value is high (higher than α) we say that it is likely (by chance or sampling variability) to observe the data **even if** the null hypothesis were true, and hence do not reject H0.
