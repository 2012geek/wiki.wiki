# 场景 &  挑战
在大模型进行答题的的时候，上下文鲁棒性问题，比如上下文某个词颠倒下顺序，就不行了  
比如：输入一段话，输出评价结果：[正面][负面]  
[v1][v2]客户评价： 不好看  -> [负面]  
[v1][v2]客户评价： 还不错  -> [正面]  


# 解决思路  
1、 将v1v2改成用户输入的embeding  
2、 调整v2v2的位置等  

# 小结 
1、 历史2021年就开始， 2024年演进， 现在的模型是否都搞完了呢？ 

# 2026年论文：[Composable Soft-Prompt Distillation of RLExperts: Toward Continual Post-Training](https://arxiv.org/pdf/2611.27376)

## 场景和挑战
1、有一个基模  
2、不同的场景，如数学，coding ，会针对这个基模型进行RL  
3、不提供场景强化的模型，需要进行合并  
4、合并的过程就会持续发生  

理想的场景是：  
1、模型可以获得领域的增益  
2、相互的领域不要相互影响  
3、每个领域的更新应该只要影响自己，而不要影响其它领域  
简单点： 就是以前每个领域需要持续适配，现在可以做成可插拔的  

核心的思路是： continious post-traning: 可持续学习
 

## 解决思路
通过一个可组合的soft prompt， 然后能够激活RL对应的水平，对应了LoRA等一些效果，基本相当

## 小结
1、 解决的是可持续后训练的问题，基于前人的soft promt的基础上，主要解决了sfot propt的可组合问题，不需要联合后训练

## 常翔宇的论文：[CSRP](https://github.com/xchang1121/CRSP/blob/main/docs/paper_zh.md)


 
