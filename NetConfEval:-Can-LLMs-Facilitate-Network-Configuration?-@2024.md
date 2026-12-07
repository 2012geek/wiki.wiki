https://dl.acm.org/doi/pdf/10.1145/3656296

[开源github仓库](https://github.com/RedHatResearch/conext24-NetConfEval)

# 测试用例概述： 3类
第一类： 将用户需求（自然语言），转换成形式化表达
第二类： 依然是同样的用例，输出的方式变成了函数调用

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
1、 由于用例就是通过 formal specification format 反向生成的，那么就可以直接对比对应的结果， json节点匹配：[代码链接](https://github.com/RedHatResearch/conext24-NetConfEval/blob/main/netconfeval/common/utils.py#L231)

# 第二类： 函数调用
提供一些网络配置工具，如`(𝑖) add_reachability(switch, host), (𝑖𝑖) add_waypoint(switch, host, [waypoints]), and
(𝑖𝑖𝑖) add_loadbalancing(switch, host). `, 测试大模型，在工具调用上，效果如何

当时不是所有的模型都远程支持function call， 所以作者有一个比较有趣的结论 
1） 纯文本方式的prompt输出的正确率，高于使用json标准工具调用的正确性（初步猜测： 因为当时模型还没有做function call的增强）

用例与第一类的用例是一样，只是不再生成对应的formal specification, 而是直接函数调用

# 第三类：开发路由算法代码代码（比如最短路径）

本意是：看模型是否能够E2E生成A到B的的一条路径， 但是当时模型直接生成太挑战了，就使用了一个折中的方法

那就是让模型生成路由算法：如最短路径

主要的经验包括： 有效反馈、以及指令的详细程度等

# 第四类： 针对自定义协议（大模型没有学习过的），看是否可以生成对应的准确命令

测试意图： 测试不同的方法下，如RAG + index（内容：2次索引） + 全量文档的方式，对于生成最终命令准确性的影响
测试环境： 使用的是：Kathará 模拟器，可以有多台虚拟设备
私有协议构造： 使用的是： FRRouting 的官方用户手册，这个是别人之前搞好的一个私有协议，大模型基本不会学习

测试结论： 1、 全量给的效果并不一定最好， 精准的给出上下文效果最好  

# 小结
1、 