### Medical Image Directions
1. **Pathological Images analysis**
2. **US/CT/MRI/PET Image**
3. **Image resolution enhancement**

### Reading Notes, [cover-19 detection on CVPR 2020](https://zhuanlan.zhihu.com/p/112274458)
1. Class Activation Map：和很多AI技术一样，目前的各种所谓智能系统，在很大程度上还是一个黑盒子。在告诉用户结论的时候，缺乏让人信服的理由。虽然例如类别激活图（Class Activation Map）的技术能够在一定程度上对决策原因进行解释，但是离真正有用的解释还是相去甚远，需要进一步研究。
2. 在早期没有足够区域标注的时候，我们也依赖分类模型对肺炎CT进行识别。后来发现，识别模型的鲁棒性和迁移能力明显不如检测和分割模型。我们的系统以检测和分割模型的判断为主，一方面是因为这样做的鲁棒性更好。另一方面，检测和分割区域也可以给医生更好的帮助，辅助医生做出最准确的判断，而不是给出一个患病概率百分之多少的黑盒判断。另一方面，我们也积极谨慎地利用分类模型的高敏感性（不漏掉阳性患者）。其中，最重要的就是利用分类模型训练过程中自动产生的类别激活图进行最可疑区域的定位，并辅助医生判断。我们发现，分类模型可以对分割和检测模型中漏掉的阳性样例做很好的互补性发现。[More details](https://zhuanlan.zhihu.com/p/112274458)
3. 目前AI医学影像基本是基于单病种图像标注形成的模型，尚没有符合临床使用场景的产品，产品集中于少数几个病种，难以覆盖全部医学影像问题。最普遍的问题还是产品实用性低，即AI阅片准确率不高。在临床过程中，很多AI医学影像准确率只能达到50%。视觉识别的不准确，产品性能自报与实际检测数据不符，因此不能广泛的应用到实际医疗工作中。[More details](https://zhuanlan.zhihu.com/p/75843474)
4. “现在我最希望解决的是数据方面的问题。”北京大学第一医院医学影像科主任王霄英在采访中表示。AI模型训练时使用的数据是经过清洗的，所以AI模型对于用于预测的影像数据的格式、质量均有一定要求。但在实际工作中，按照常规影像检查流程生成和存储的图像数据很多不能满足AI算法的需求，预测效果就受影响。

“目前数据处理流程和AI预测流程是脱节的。在AI接入临床工作时，如果是由医生人工把AI可以识别的影像分离出来，再交给AI处理，就不能实现全流程的自动化。未来我们希望通过临床操作的规范化、算法模块的增加、算法能力的提高来处理好这些问题。” 同时，医生接受AI需要更多的知识普及。“医生从初始教育开始，便建立了‘根据机制去理解现象，再根据现象去推测机制’的逻辑，即医疗是交织着无数联系的一门学问，对任务结果的解释都需要谨慎对待。AI的‘输入’、‘输出’过程应使医生能够理解，否则医生难以信任这一黑盒过程。”王霄英主任表示。[More details]（https://zhuanlan.zhihu.com/p/86922112）

### Limitation of state-of-art techniques and challenges to future work
1. **interpretability** (black-box cannot be easily trusted in diagnosis: slightly different in screening)
2. **automation from data acquisition to model prediction** (data acquisition/imputation/selection/preprocessing shall be done automatically and presented to the trained model)
3. **data standardization** (different devices/operators produce images with big variance)
4. inconsistency of model performance between experiment and practice
5. **data security and privacy**

### Papers
Rethinking Computer-aided Tuberculosis Diagnosis, Yun Liu, Yu-Huan Wu, Yunfeng Ban, Huifang Wang, Ming-Ming Cheng, IEEE CVPR 2020.
Class Activation Map: Learning Deep Features for Discriminative Localization


### AI
![AI](https://pic3.zhimg.com/80/v2-1cad480c4ac323fc8b5de79ab19c361f_1440w.png)

### AI in Medicine
[More details](https://zhuanlan.zhihu.com/p/32988196)

![AI in Medicine 1](https://pic1.zhimg.com/80/v2-76a763a3fd54a480e11f5523efb964ab_1440w.jpg)
![AI in Medicine 2](https://pic4.zhimg.com/80/v2-69f22d61261710959d93175d890ee5d7_1440w.jpg)