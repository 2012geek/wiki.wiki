https://dl.acm.org/doi/pdf/10.1145/3656296

[开源github仓库](https://github.com/RedHatResearch/conext24-NetConfEval)

# 测试用例概述： 3类
第一类： 将用户需求（自然语言），转换成形式化表达
第二类： 

# 第一类：配置命令形式化表达

## 样例
输入： 
```
Network components:
• 4 switches: s1, s2, s3, s4
• 2 end-hosts: h1, h2
Requirements:
• All the switches can reach all the destination hosts.
• Traffic from s1 to h1 should travel across s2.
• The traffic from h1 to h2 is load balanced on 3 paths.

```

输出：
```

{
"reachability": {
"s1": ["h1", "h2"],
"s2": ["h1", "h2"],
"s3": ["h1", "h2"],
"s4": ["h1", "h2"],
},
"waypoint": {
["s1", "h1"]: ["s2"],
},
"loadbalancing": {
["h1", "h2"]: 3,
}
}
```

## 用例难度等级设计思路：
1、 三种难度组合：reachability, reachability + waypoint, and reachability + waypoint + load-balancing  
2、 需求的冲突：不同的需求前后可能有冲突，冲突分类成： 简单冲突 vs 复杂冲突  
简单冲突示例： 路径1和路径2直接冲突  
 For instance, a requirement specifies s1 to reach h2 while another requirement prevents s1 from reaching h2  
复杂冲突示例：路径1和路径2方向冲突  
an example of such complex conflicts is when a requirement specifies s1 to reach h2 through s2 while another requirement prevents s2 from reaching h2  

## 用例的验证设计
1、 由于用例就是通过 formal specification format 反向生成的，那么就可以直接对比对应的结果， json节点匹配：[代码链接如](https://github.com/RedHatResearch/conext24-NetConfEval/blob/main/netconfeval/common/utils.py#L231)

# 

# 小结
1、 