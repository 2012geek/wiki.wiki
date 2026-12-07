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

# E2E测试： 用户提出了一个一个需求，E2E生成设备的命令

场景： 2-4台多个网元设备，然后多个host， 用户提出需求，从A到B，经过C等等，然后大模型按照步骤， 一步一步达成目标

复用第一类的测试方法 + 第二类 +  第三类 + 第四类，将不同的阶段串联起来，每一个阶段，都有对应的校验方法



# 小结

1、从大场景来看，目前的主要是多台设备的网关场景，更多的是路由策略，而且是多台设备的路由配置   
2、从网元来看，可能当前聚焦的是单台设备目前的配置， 多台设备路由以及网络的配置，是在NCE网管侧比较合适  
3、从测试用例方法和设计来看：  自定义协议测试、以及需求的分级和难度设置，逻辑比较清晰，具备较强的借鉴价值  