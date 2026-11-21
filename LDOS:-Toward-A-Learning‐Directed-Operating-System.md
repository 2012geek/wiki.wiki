[原文链接](https://www.sigops.org/2026/ldos-toward-a-learning-directed-operating-system/?utm_source=chatgpt.com)

# 场景

OS，在这个技术更新迭代的时候， CPU还在使用1995年的调度算法， 内存管理，还在使用以前的数据结构、抽象以及策略，网络栈也还在使用20年前的BUBIC拥塞控制算法

# 挑战

随着业务、芯片逐步异构，对于指标的追求越来越严格
如：内存： [CBMM: Financial Advice for Kernel Memory Managers](https://www.usenix.org/conference/atc22/presentation/mansi)
如：网络栈： [Starvation in end-to-end congestion control](https://dl.acm.org/doi/10.1145/3544216.3544223)

## 举个例子

导航软件独占的时候，很流畅，但是导航软件和目标识别放到一块的时候， 就出现了问题，很难去调整优先级来保障这个事情达成
Fig. 1: (left) when only the navigation app is running, and (right) when an object detection app is launched alongside navigation. In the latter case, the OS onboard the robot misses scheduling deadlines required by the navigation controller, causing it to fail catastrophically. (see [ConfigBot](https://ieeexplore.ieee.org/document/11245932) for more details)

## Flaw 1. Policies’ decision-making is rigid and limited. 
## Flaw 2. Policies are not designed to compose.
## Flaw 3. Policies are enmeshed with mechanisms.


# 思路

在其它领域，比如问答优化，模型已经可以发挥作用，那么对于OS，是不是同样可以带来收益

## 面临的技术挑战
### Challenge 1. Learned policies are data-hungry.
### Challenge 2. The cost of an incorrect decision.
### Challenge 3. Overheads of learned policies.

#  小结
1、发表了系列的文章， 从25年开始：https://ldos.utexas.edu/publications
2、研究人员背景信息：LDOS 团队（Learning Directed Operating System Expedition）是由美国国家科学基金会（NSF）资助的旗舰级科研联盟，其研究资源由顶尖高校联合体、产业界咨询委员会、开源技术栈及系统级数据集共同支撑：四所顶尖系统强校联合。 团队由得克萨斯大学奥斯汀分校（UT Austin）领衔，联合宾夕法尼亚大学（UPenn）、威斯康星大学麦迪逊分校（UW-Madison）以及伊利诺伊大学厄巴纳-香槟分校（UIUC）的跨学科教授（涵盖系统、网络、机器学习、形式化验证及安全领域）、博士后及近百名硕博和本科生共同推进
3、 项目周期： LDOS 团队（Learning Directed Operating System Expedition）的项目周期为 2024 年至 2029 年，于 2024 年下半年正式启动。
4、 github开源仓库：https://github.com/ldos-project
