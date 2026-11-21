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


# 思路

#  小结
