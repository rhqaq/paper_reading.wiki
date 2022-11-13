# FederatedScope-GNN: Towards a Unified, Comprehensive and Efficient Package for Federated Graph Learning
<img width="885" alt="image" src="https://user-images.githubusercontent.com/52590073/201513821-e4a73959-edca-4f09-b07e-1f17cc60677b.png">

## 背景

* 联邦学习是在CV和NLP领域发挥了很多作用，但在图学习任务中的研究还比较少
* 目前的联邦学习框架或者说库没有支持GNN的
* 做图联邦学习缺乏统一的库，会增加不必要的开发和研究成本


## 贡献
<img width="581" alt="image" src="https://user-images.githubusercontent.com/52590073/201516931-417d0347-c237-46e3-862b-c330ac5af5d3.png">
1. Unified View for Modularized and Flexible Programming. 基于FederatedScope
2. Unified and Comprehensive Benchmarks. GraphDataZoo(多种图数据集分割机制）和GNNModelZoo（多种SOTA FGL算法）
3. Efficient and Automated Model Tuning. 自动调参模块以及个性化学习调参
4. Privacy Attacks and Defence. 第一个增加了攻击模块的库；图联邦学习还需要共享额外的node embeddings和neighbor generator；防御功能封装为插件

* We utilize FS-G to conduct extensive experimental studies to validate the implementation correctness, verify its efficacy, and
better understanding the characteristics of FGL. 
* Furthermore, we employ FS-G to serve three real-world E-commerce scenarios, and the collaboratively learned GNN outperforms their locally learned counterparts, which confirms the business value of FS-G. 
* We have open-sourced FS-G for the community, which we believe can ease the innovation of FGL algorithms, promote their applications, and benefit more real-world business.

## GNN联邦学习特点
<img width="612" alt="image" src="https://user-images.githubusercontent.com/52590073/201516955-b5c9ab7f-354d-485e-bb49-3010b78ad8bd.png">

* 一般的模型联邦学习只需要交换模型参数，GNN还需要交换node embedding和neighbor信息
* FS-G将所有交换都视为发送消息，利于实现SOTA的FGL

## GraphDataZoo
方便研究人员构造分布式数据

(1) Node-level task: Each instance is a node which is associated with its label. To make prediction for a node, its 𝑘-hop neighborhood is often considered as the input to a GNN. 

(2) Link-level task: The goal is to predict whether any given node pair is connected or the label of each given link (e.g., the rating a user assigns to an item). 

(3) Graphlevel task: Each instance is an individual graph which is associated with its label. For the link/node-level tasks, transductive setting is prevalent, where both the labeled and unlabeled links/nodes appear in the same graph. As for the graph-level task, a standalone dataset often consists of a collection of graphs.

* 联邦学习要求数据是分散的，这需要把现有的图数据拆成独立的几份数据。
* 对于节点/链接级的任务，每个客户端应该持有一个子图。
* 对于图级任务，每个客户端应该持有所有图的一个子集。
* Some splitters split a given dataset by specific meta data or the node attribute value, expecting to simulate realistic FL scenarios. 

Some other splitters are designed to provide various non-i.i.d.ness, including covariate shift, concept drift, and prior probability shift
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