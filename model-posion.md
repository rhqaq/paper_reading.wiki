# FLDetector: Defending Federated Learning Against Model Poisoning Attacks via Detecting Malicious Clients
<img width="792" alt="image" src="https://user-images.githubusercontent.com/52590073/194706911-8257aab4-186c-4196-9567-ec1a1e4b924d.png">

## 背景

* 联邦学习是多个用户参与的活动，很容易面临恶意用户的问题，本文关注的是恶意用户带来的模型中毒问题(model poisoning attack)
* 过去的工作主要有两类，一类是拜占庭式防御，一类是找出恶意用户并删去。第一类的不足就是无法直接找出恶意用户，在恶意用户规模较大时失效。第二类方面目前还需要引入一个参考数据集，这对于联邦学习很多场景是很难做到的。

## 贡献

1. We perform a systematic study on defending FL against model poisoning attacks via detecting malicious clients.
2. We propose FLDetector, an unsupervised method, to detect malicious clients via checking the consistency between the
received and predicted model updates of clients.
3. We empirically evaluate FLDetector against multiple state-of-the-art model poisoning attacks and adaptive attacks on
three benchmark datasets.

## 问题假设

* 参与联邦学习的用户数在联邦学习过程中不会增加。
* 参与方拥有本地数据集Di
* 参与方本地训练后将参数更新梯度发送给server，得到每一轮的global model
<img width="141" alt="image" src="https://user-images.githubusercontent.com/52590073/194753929-971764d6-cb0b-42ef-91c2-73389fd5214b.png">

## 提出的算法FLDETECTOR

* 基于 Cauchy mean value theorem 得到梯度和参数的转换关系
<img width="573" alt="image" src="https://user-images.githubusercontent.com/52590073/194754011-3025bc44-4d6f-4b92-9cef-05e0c6906050.png">

* 利用L-BFGS算法估算 integrated Hessian Ht
<img width="576" alt="image" src="https://user-images.githubusercontent.com/52590073/194754071-2956b95c-e213-46be-9254-e2adcd5d5484.png">
<img width="332" alt="image" src="https://user-images.githubusercontent.com/52590073/194754104-f447d9ad-240f-484f-8159-568293c116ef.png">

* 基于这个参数和梯度转换关系，假设Hessian在所有client中统一，预测真实的client得到的梯度
<img width="570" alt="image" src="https://user-images.githubusercontent.com/52590073/194754190-3224e384-8b2a-4048-aa1d-d0d780ea1297.png">

* 设计了Suspicious score这一指标，是前N次联邦学习轮次的预测真实梯度和实际梯度的欧几里得距离
<img width="585" alt="image" src="https://user-images.githubusercontent.com/52590073/194754371-c3bfddf0-5a27-4784-923b-477a6501cb9e.png">
<img width="160" alt="image" src="https://user-images.githubusercontent.com/52590073/194754391-840c9153-a115-4190-b9bf-d74d66117795.png">

* 利用Gap Statistics计算所有的Suspicious score是否能通过k-mean划分成两组，划分两组后，平均s大的组内client都是恶意用户
<img width="590" alt="image" src="https://user-images.githubusercontent.com/52590073/194754513-13cbde85-eeb5-429f-bbd3-d1ebf6ea692b.png">

## 复杂度分析

* 额外存储复杂度
<img width="69" alt="image" src="https://user-images.githubusercontent.com/52590073/194754621-446d4c23-17f7-4cb2-8236-7fa3fce432cc.png">

* 额外计算复杂度，主要取决于p（模型参数数量）
<img width="590" alt="image" src="https://user-images.githubusercontent.com/52590073/194754578-52860785-899f-4608-8904-eb12e46f35b2.png">

* 额外开销可以接受，不影响client只增加server的负担

## 理论证明
证明了恶意用户的s期望大于正常用户的s期望
<img width="69" alt="image" src="https://user-images.githubusercontent.com/52590073/194754707-910f9fe3-c3ec-475b-9759-46f96d13cfb3.png">
<img width="69" alt="image" src="https://user-images.githubusercontent.com/52590073/194754714-7aef5f96-ac9e-4042-babb-e5477fba8afa.png">

## Adaptive Attacks
攻击者可以引入梯度差来正则化他们的攻击模型
<img width="533" alt="image" src="https://user-images.githubusercontent.com/52590073/194754759-8f9290d3-a546-4571-88ef-b59fb641107d.png">

## 实验

### 数据和模型结构
* MNIST, CIFAR10, and FEMNIST
* MNIST和FEMNIST用图所示模型，CIFAR10用ResNet20
<img width="489" alt="image" src="https://user-images.githubusercontent.com/52590073/194754931-df7f2246-8d4a-4316-87f6-29c07cf466fd.png">

### 攻击方法
<img width="560" alt="image" src="https://user-images.githubusercontent.com/52590073/194755010-ab4873e1-b96e-4314-b128-94807bdc5f70.png">

### 实验结果

* 评价指标
<img width="568" alt="image" src="https://user-images.githubusercontent.com/52590073/194755318-d92ecbe8-5a46-4d74-a3ea-83013c13d2e6.png">

* 和其他防御方法在识别恶意用户效果上，我们提出的方法效果最好
<img width="1211" alt="image" src="https://user-images.githubusercontent.com/52590073/194755183-c1c38a59-2e11-4299-bc6a-c15bd8684529.png">

* 在模型学习表现上，我们的方法能达到较好的训练效果
<img width="1215" alt="image" src="https://user-images.githubusercontent.com/52590073/194755301-746dad65-8fac-4356-82be-5e255aa7fec6.png">

## 总结

1. 利用client更新模型的一致性情况来检验恶意用户
2. 实验表明了方法的优越性
3. 不足是场景缺少用户的动态加入