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
