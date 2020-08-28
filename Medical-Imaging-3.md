### Paper 3:
Automation of the kidney function prediction and classification through ultrasound-based kidney imaging using deep learning

# Notes
1. There are many related papers in Kidney length, volume, cortical thickness, cortical echogenicity
2. Boot-strapping, XGBoost, ResNet, Convolutional layer for feature extraction, Fully-connected Network (layers) for regression
3. In Table 1., p-value: Wilcoxon rank sum test for continuous variables and Chi-square test (or Fisher’s exact test as appropriate) for categorical variables
4. In Fig.1, how ResNet and XGboost work? What is their background?
5. In Fig.2, why do they have 10 models? What is bootstrapping? 
6. In Fig.3, what is Bland-Altman plot?
7. How does 95% CI is derived?
8. Kappa statistic, B statistic, 

ResNet models for predicting continuous eGFR
XGBoost models for CKD status classification

Even epidemiological researchers disagree upon the precise prevalence of CKD (cite CDC, and 2017-nature review) in general population, they agree that CKD is a common disease both within and between countries. Komenda et al. (2014-CJASN) found that CKD screening with eGFR is feasible and cost-effective. One major hurdle is the cost of screening and calls for more economically convenient screening technological innovations. Ultrasonography (US) is an non-invasive, safe, and low-cost medical imaging modality (2019-Core curriculum). It is widely available in hospitals and clinics. Modern US equipments are portal, since they can be made as small as a cell-phone or lap-top (US equipment availability and portability, A survey of US equipment). It is highly desirable if US images can be exploited for the screening or first-opinion diagnosis of CKD. However, there are several challenges. **(Limitations of state-of-art techniques: Interpretability > performance > data availability ...)**

1. [CDC](https://www.cdc.gov/kidneydisease/publications-resources/2019-national-facts.html)
2. 2017-Nature review-The global burden of chronic kidney disease estimates, variability and pitfalls
3. 2014-CJASN-Routine Screening for CKD Should Be Done in Asymptomatic Adults . . . Selectively [2014-CJASN](https://cjasn.asnjournals.org/content/clinjasn/9/11/1988.full.pdf?with-ds=yes)
4. 2019-Core curriculum: medical imaging overview for CKD
5. Paper: How to select cut-off values
6. A survey of US equipment
7. Many State-of-art techniques: manual, statistical, machine-learning, deep-learning

# papers
Shen, D., Wu, G. & Suk, H. I. Deep learning in medical image analysis. Annu. Rev. Biomed. Eng. 19, 221–248 (2017)

### Paper 4:
Predicting the early risk of chronic kidney disease in patients with diabetes using real-world data

### Paper 5:
Neural network and support vector machine for the prediction of chronic
kidney disease: A comparative study

### Papers
Rethinking Computer-aided Tuberculosis Diagnosis, Yun Liu, Yu-Huan Wu, Yunfeng Ban, Huifang Wang, Ming-Ming Cheng, IEEE CVPR 2020.
Class Activation Map: Learning Deep Features for Discriminative Localization

[More details](https://zhuanlan.zhihu.com/p/86922112)
[MICCAI 2019](https://www.miccai2019.org/information/springer/)

腾讯 弱监督信号训练分类器 加速病理图像分类器的开发，通过结合智能显微镜，为临床医生提供实时的诊断意见，降低误诊的发生

视见科技 IRNET 实例关系网络 提出了实例关系模块来构造单元关联矩阵，以便在表达单个单元实例特征之间的关系信息，解决巴氏涂片图像中的 细胞实例分割由于细胞从中透明细胞质之间存在着广泛的遮挡现象

联影智能 胸部X光片智能分割诊断气胸 
基于图片级别和少量像素级别标注数据，进行分割模型训练，可快速精准地分割出气胸面积与肺叶面积，根据面积比量化分析气胸严重程度。

浙大睿医研究院 
创新的多模态融合模型 提出一种Feature level Fusion结构，在醋酸图像和碘图像特征提取阶段进行融合，更好地利用两者之间 的特征，学习两者之间的关系

浙大睿医研究院
模型采用生成对抗网络（GAN）进行半监督学习，将无标签数据纳入训练阶段，缓解标注数据压力