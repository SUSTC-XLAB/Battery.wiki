## 1.电池电荷状态（SOC）监测功能  
SOC即State Of Charge的缩写，代表着荷电状态，也就是我们所说的剩余电量的多少。SOC一般表示为：Qc/Q0，即剩余电荷量占电池标准电荷容量的比例，常用百分数表示；当SOC=1是说明明电池完全充满，SOC=0时表示电池放电完全[1]。  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/电池.jpg)  
我们可以根据SOC的量来直接了解到电池电量的使用情况，进而可以对系统进行一系列的反馈调节，例如：控制电池的放电/充电策略，以达到快速充电的同时延长电池寿命。由此可见，SOC对于电池管理十分重要，但是我们没有办法直接测量精确的电荷量；而且以锂电池为例，其电荷量与电压并不成线性关系，同时随着使用时间的增加，电池的标准容量也存在损耗。因此如何对荷电状态估计是一个难点问题。由于电荷量与电池的电压、电流以及温度有着密切的关系，因此现阶段的主流SOC估算方法都是基于这三个量进行估算。  
以下介绍几个主流以及新出现的SOC估算方法。  
  
### 安时（Ah）积分法  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/d0c8a786c9177f3eb43f209970cf3bc79f3d561f.jpg)  
有公式可见，该方法是通过对电流积分来计算放电量，将标准SOC0减去变化的电量所占的百分比就是T时刻电池的SOC。但是这个方法还是基于测量电流的数值而没有考虑温度和电压以及随着时间电池老化等因素，因此随着时间的积累误差会比较大[2]。  
在实际应用中，Ah积分法一般会和其他估算方法结合，进行补偿计算，以提高精度。如：**安时积分法和开路电压测量法相结合的SOC估算方案[3]**、**基于Ah积分法的卡尔曼滤波法[4]** 等。  
  
### 神经网络法  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/神经网络.jpg)  
上图为神经网络的原理图，输入信号经过连接权到内隐层的激发函数，再将内隐层信号经过连接权到输出层输出结果，通过大量学习来更新权重最后得到对某一种任务有着有效且稳定输出结果的神经网络模型。神经网络优点在于不需要精确数学模型，具有非线性的拟合能力，而且输入信号可以有不同的属性，因此十分适合进行对SOC的估算。  
我们可以通过电流和温度来建立神经网络 **SOC=f(I,T)[5]** ,也可以通过电压与电流的关系来建立神经网络 **SOC=f(I,U)[6]** ，可以综合考虑电压、电流、温度的影响 **SOC=f(I,U,T)[7]** 。示意图如下：  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/BP-soc示意图.jpg)  
神经网络的优点在于运算速度快，且精度相对较高，相对于卡尔曼滤波法对计算资源要求很低。但其也存在一定的缺点，除了神经网络可能会得到局部最优的自身计算特性上的缺点外，其模型的训练必须基于大量的学习样本，即需要一定量的准确的实验数据，训练周期长，训练成本较高。且随着电池的老化还需要补充性训练才能保障精度。  
**即使有这样那样的缺点，但笔者个人认为通过对输入数据的补充以及训练函数的优化，神经网络可以作为我们这个项目一个值得研究的方法！（神经网络可以用python编写，使用树莓派即可工作！要问树莓派是什么请看下图：）**  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/树莓派.jpg)  
  
### 超声波分析法[8]  
来自德国的Gold Lukas等人提出了一种创新的SOC测定方法，是一种基于锂电池化学反应原理的物理测量方法，即超声波测量法。我们知道，在锂电池充电过程中，Li+离子脱离正极与石墨晶体组成的负极结合，嵌入晶格，会导致石墨晶体产生一定膨胀，进而影响间隙率。超声波通过感知间隙率的变化来精确地测定SOC状态。下图为Li电池化学变化示意图：![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/锂电池原理.jpg)  
Lukas等人通过对soc=1与soc≈0的电池发出一个200KHz的超声波脉冲，得到了如下的反馈波图，第二个图时第一个图经过平滑处理后的图像，我们可以看出有两种脉冲区域，且第一个脉冲区域与soc的变化无关。对于第二个脉冲区域soc=1的波强度明显大于soc≈0的波强度。  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/超声法脉冲信号.jpg)  
根据上述结果，不难推测第二脉冲区域的强度与soc成正比，因此Lukas等人对不同的soc状态进行超声波测试，如下图所示。我们可以看出soc与第二脉冲区域波强度(signal height)成正比，与延时时间(delay time)成反比。  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/超声法soc脉冲变化.jpg)  
通过对这些不同变量关系进行一定的优化拟合，便可以对soc进行测定估计。最后附上Lukas等人超声波测定的结构图：  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/超声法结构图.jpg)  
### 开路电压法  
充电/放电后的电池经过长时间静置，待其内部稳定后，电池的端电压与SOC有相对固定的函数关系，所以可以根据开路电压测定电池SOC。  
![](https://github.com/SUSTC-XLAB/Battery/blob/master/image/电压与soc.PNG)
  
### 线性模型法  
……  
  
### 卡尔曼滤波法  
……  

***
  
##   2.单体电压采集与均衡  
……  
……

***
[1] [荷电状态-百度百科](https://baike.baidu.com/item/%E8%8D%B7%E7%94%B5%E7%8A%B6%E6%80%81)  
[2] [华周发, 李静. 电动汽车动力电池SOC估算方法综述[J]. 电源技术, 2013, 37(9):1686-1689.](http://xueshu.baidu.com/s?wd=paperuri%3A%28b64685191863f5335eb722bf4ee53725%29&filter=sc_long_sign&tn=SE_xueshusource_2kduw22v&sc_vurl=http%3A%2F%2Fwww.docin.com%2Fp-1418402157.html&ie=utf-8&sc_us=5953467718624872286)  
[3] [陈方国, 赵志伟. 高精度估算 SOC 的锂电池管理系统研制[J]. 科技风, 2012(17):43-44.](http://www.china-nengyuan.com/tech/58585.html)  
[4] [李建成, 戴瑜兴, 全惠敏,等. 基于改进Kalman滤波和安时积分的SOC复合估算[J]. 电源技术, 2014(12):2267-2269.](http://xueshu.baidu.com/s?wd=paperuri%3A%28c3d42eed8ef69a701c01b8a98aef9a5c%29&filter=sc_long_sign&tn=SE_xueshusource_2kduw22v&sc_vurl=http%3A%2F%2Fwww.doc88.com%2Fp-7009535818265.html&ie=utf-8&sc_us=2770415852629943780)  
[5] [项宇, 刘春光, 苏建强,等. 基于BP神经网络的动力电池SOC预测模型与优化[J]. 电源技术, 2013, 37(6):963-965.](http://xueshu.baidu.com/s?wd=paperuri%3A%2893b8e655426dbd162f16a7070d20efee%29&filter=sc_long_sign&tn=SE_xueshusource_2kduw22v&sc_vurl=http%3A%2F%2Fwww.doc88.com%2Fp-2708100104884.html&ie=utf-8&sc_us=13985539021373406898)  
[6] [蔡信, 李波, 汪宏华,等. 基于神经网络模型的动力电池SOC估计研究[J]. 机电工程, 2015, 32(1):128-132.](http://xueshu.baidu.com/s?wd=paperuri%3A%2831ca2cdd01e60bf96e83736f562d554e%29&filter=sc_long_sign&tn=SE_xueshusource_2kduw22v&sc_vurl=http%3A%2F%2Fwww.doc88.com%2Fp-2069500651443.html&ie=utf-8&sc_us=16398197825031005186)  
[7] [电动汽车主从分布式电池管理系统设计_张传伟](https://github.com/SUSTC-XLAB/Battery/blob/master/doc/电动汽车主从分布式电池管理系统设计_张传伟.pdf)  
[8] Gold L, Bach T, Virsik W, et al. Probing lithium-ion batteries' state-of-charge using ultrasonic transmission – Concept and laboratory testing[J]. Journal of Power Sources, 2017, 343(C):536-544.