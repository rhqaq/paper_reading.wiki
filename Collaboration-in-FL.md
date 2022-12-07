# Collaboration Equilibrium in Federated Learning
![image](https://user-images.githubusercontent.com/52590073/205860724-7e4d6251-5464-4427-bd19-10fb42103033.png)
![image](https://user-images.githubusercontent.com/52590073/205861693-91e74fa7-fcdb-42f0-9e50-4ef897d42580.png)

## 背景

* 医院直接进行联邦学习，当与具有非常不同患者群体的医院合作时，模型的性能可能会降低。这是样本分布造成的差异
* 联邦学习合作不是越多client越好的
* collaboration equilibrium ：没有其他的联盟设置可以使任何个人客户受益更多（例如，获得更好的模型性能）
* 将所有的client看作一张图，将图分割成不重叠的子图，子图里的client进行联邦学习合作每个个体效益最大


## 贡献
<img width="1257" alt="image" src="https://user-images.githubusercontent.com/52590073/206140244-fcdb831c-7e81-41a9-86da-9bfa6be3a656.png">
benefit graph： 节点是参与合作的client，j->i的边代表j是I的必要合作者
不断寻找stable coalitions（强连通分量）并移除

1. 基于Pareto optimization为网络中的每个客户端确定必要的协作者，以实现其最大的效用

2. 公用数据集和现实数据集验证了方法的有效性

3. 开源了代码 https://github.com/cuis15/learning-to-collaborate


## 问题定义
OSC定义

<img width="563" alt="image" src="https://user-images.githubusercontent.com/52590073/206150722-6360830b-6255-4d8c-9704-140e9eb2b77d.png">

<img width="628" alt="image" src="https://user-images.githubusercontent.com/52590073/206149393-15a0be39-c8bc-4f87-bf55-956e820ab888.png">

* coalition： C 子图里的所有client只和其中的其他client合作才能达到最好表现
* 每个client I都试图组成最好的C，这就使得合作图发成了几个不重叠的子图

何为collaboration equilibrium (CE)？
<img width="616" alt="image" src="https://user-images.githubusercontent.com/52590073/206153594-2685ddc4-8884-4a1a-9ca8-29be71721052.png">

内部协议

* 所有的子集合都能因为加入C取得收益
* 总会存在一个I离开C，当C中的一个子集合C‘分割离C
<img width="623" alt="image" src="https://user-images.githubusercontent.com/52590073/206154048-43f34926-8d14-4a9c-9d89-15516204acdd.png">

外部协议

* 另外的子集合无法带来更好的收益

## 解决算法
iterative graph-theory-based method： 目的是达到CE

穷尽所有分割方法的计算量是指数级的，本文提出了几何级的策略

* 找出stable coalition 
<img width="626" alt="image" src="https://user-images.githubusercontent.com/52590073/206157825-6f602317-0863-45e8-8bc8-1c939bb3fcea.png">
<img width="588" alt="image" src="https://user-images.githubusercontent.com/52590073/206157867-ac0ac3d9-9f73-4c4d-a6ab-eabeb70891ca.png">
stable coalition中的任何客户都无法再得到更好的合作方式。给定客户们的benefit graph(BG),stable coalition属于BG的强连通分量
* 利用Tarjan算法，时间复杂度O(V+E),找到所有的强连通分量，根据条件判断是非为stable coalition
<img width="620" alt="image" src="https://user-images.githubusercontent.com/52590073/206160258-79e4fc5c-012d-430b-b499-06035627dcfc.png">


还提供了实验数据集
<img width="543" alt="image" src="https://user-images.githubusercontent.com/52590073/201517961-ee6764ef-5872-4a2b-9efb-748c890f2358.png">

## GNNModelZoo

为不同级别的任务指定的模型将会遇到异构的输入和/或输出，因此需要不同的体系结构。
有四种类的neural network model
(1) Encoder: embeds the raw node attributes or edge attributes, e.g., atom encoder and bond encoder. 

(2) GNN: learns discriminative representations for the nodes from their original representations (raw or encoded) and the graph structures.

(3) Decoder: recovers these hidden representations back into original node attributes or adjacency relationships.

(4) Readout: aggregates node representations into a graph representation, e.g., the mean pooling

有各种变体， such as GPR-GNN

用户可以构造库内包含的GNN以外的模型

## 调参模块
由于联邦学习会进行很多次通信，每次参数调试都需要较大的成本

*  应用multi-fidelity HPO
* (1)为每次试验制作有限的FL轮，而不是一个完整的FL课程；(2)在每一轮中抽取一小部分客户，如𝐾（𝐾≪𝑁）。

<img width="559" alt="image" src="https://user-images.githubusercontent.com/52590073/201518685-473fc68f-a195-4d5e-ba4a-c52668388f5f.png">

允许每个client采用个性化的本地模型，并能提示client是否改采用个性化处理

## OFF-THE-SHELF ATTACK AND DEFENCE ABILITIES
研究者可以在实验中选取攻击方式和防御方式，来评估联邦学习隐私保护能力

## 实验
我们利用FS-G进行了广泛的实验，目的是验证FS-G的实现正确性，为长期以来需要的FGL建立基准。

在本研究中，我们考虑了三种不同的设置： 

(1)本地：每个客户端都用其数据训练一个GNN模型。

(2) FGL：FedAvg、FedOpt和FedProx被用于协作训练GNN模型。

(3)全局：在完整的数据集上训练一个GNN模型。

### Node-level Tasks
模型：GCN, GraphSage, GAT, and GPR-GNN
按社区和随机两种方式分割数据集
<img width="1131" alt="image" src="https://user-images.githubusercontent.com/52590073/201519142-0d61b489-b6d4-4fa2-b928-c28a71cc527a.png">

### Link-level Tasks.
<img width="1131" alt="image" src="https://user-images.githubusercontent.com/52590073/201519280-f93a2a7b-7e14-4225-bf10-63194a093a9a.png">

###  Graph-level Tasks
<img width="1125" alt="image" src="https://user-images.githubusercontent.com/52590073/201519400-f779a554-776a-4fc1-a7e0-1bc24a7fc632.png">
出现了fedavg不如local训练的结果，因为noniid问题严重

## 总结

1. 我们实现了一个FGL软件包，FS-G，以促进FGL的研究和应用
2. 利用FS-G，FGL算法可以以统一的方式表示，根据全面和统一的基准进行验证，并进一步有效地调优
3. 同时，FS-G提供了丰富的插件攻击和防御工具，来评估感兴趣的FGL算法的隐私泄漏水平。
