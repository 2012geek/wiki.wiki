[原文链接](https://www.sigops.org/2026/ldos-toward-a-learning-directed-operating-system/?utm_source=chatgpt.com)

# 场景

OS，在这个技术更新迭代的时候， CPU还在使用1995年的调度算法， 内存管理，还在使用以前的数据结构、抽象以及策略，网络栈也还在使用20年前的BUBIC拥塞控制算法

# 挑战

随着业务、芯片逐步异构，对于指标的追求越来越严格
如：内存： [CBMM: Financial Advice for Kernel Memory Managers](https://www.usenix.org/conference/atc22/presentation/mansi)
如：网络栈： [Starvation in end-to-end congestion control](https://dl.acm.org/doi/10.1145/3544216.3544223)


# 思路

#  小结
