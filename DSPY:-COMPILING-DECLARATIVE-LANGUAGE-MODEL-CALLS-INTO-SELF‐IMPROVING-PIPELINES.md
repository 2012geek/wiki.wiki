[LINK](https://arxiv.org/pdf/2310.03714)

## 小结
1、[github开源仓库](https://github.com/stanfordnlp/dspy)  
2、module 的抽象，与网络模型的module以及forward抽象一致，这个抽象非常具有普及度  
3、如果把这个dspy是类似于算子的优化， 那么网络结构，就类似于NAS的搜索， 再补齐这个搜索，就可以形成一个E2E的harness 生成框架了？ 这个想法有点好玩
> 抽象1： 很多通用的简单的层（如全连接层、激活层），可以模块化的主持成任意复杂的结构  
> 抽象2： 模型的权重，是可以优化的， 那么类似的prompt，也类似于模型的权重，也是可以优化