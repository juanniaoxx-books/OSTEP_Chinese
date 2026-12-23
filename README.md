# 操作系统：三个简单部分

**Operating Systems: Three Easy Pieces**

中文译注 · Remzi H. Arpaci-Dusseau、Andrea C. Arpaci-Dusseau · Arpaci-Dusseau Books · Version 1.00（2018）

[书库首页](https://juanniaoxx.github.io/CS-Books-Chinese/) · [开始阅读](https://juanniaoxx-books.github.io/OSTEP_Chinese/) · [完整目录](https://juanniaoxx-books.github.io/OSTEP_Chinese/contents/) · [术语表](https://juanniaoxx-books.github.io/OSTEP_Chinese/glossary/) · [GitHub 源码](https://github.com/juanniaoxx-books/OSTEP_Chinese)

> 用对话体讲清虚拟化、并发与持久化，操作系统入门的经典三板斧。

## 导读

这本书把操作系统拆成三个「简单部分」：虚拟化、并发、持久化。它不急着展示内核源码，而是先问「CPU 和内存怎样被许多程序共享」「多个线程为什么难以协调」「数据怎样在断电后仍然存在」，再用可运行的小程序和对话把答案一步步推出来。

全书 40 章按三卷编排，保留了原书的参考文献与习题。译文逐段对译，代码图还原为可复制的代码块，读起来更像一本可以连续翻阅的教材，而不是命令与 API 的清单。

**适合读者**：计算机专业本科生；准备操作系统课程、考试或面试的读者；想补系统基础的开发者。

**阅读建议**

- 按「虚拟化 → 并发 → 持久化」的顺序读，第 2 章是全书地图。
- 每章先看「本章导读」，再进入正文；原书习题与参考文献一并保留，适合边读边练。
- 复习时用完整目录按主题跳转，配合术语表查概念。

## 内容概览

正文 40 章；11 章对话体与 8 个附录未译。

| 卷 | 主题 | 范围 | 篇数 |
| --- | --- | --- | --- |
| 第 1 卷 | 虚拟化 | 第 2–23 章 | 19 |
| 第 2 卷 | 并发 | 第 26–33 章 | 8 |
| 第 3 卷 | 持久化 | 第 36–50 章 | 13 |

<details>
<summary>展开完整章目（40 篇）</summary>

**第1卷　虚拟化**

- 第 2 章　操作系统导论
- 第 4 章　抽象：进程
- 第 5 章　进程 API
- 第 6 章　机制：受限直接执行
- 第 7 章　调度：导论
- 第 8 章　调度：多级反馈队列
- 第 9 章　调度：比例份额
- 第 10 章　多处理器调度（高级）
- 第 13 章　抽象：地址空间
- 第 14 章　内存 API
- 第 15 章　机制：地址转换
- 第 16 章　分段
- 第 17 章　空闲空间管理
- 第 18 章　分页：导论
- 第 19 章　分页：更快的地址转换（TLB）
- 第 20 章　分页：更小的页表
- 第 21 章　超越物理内存：机制
- 第 22 章　超越物理内存：策略
- 第 23 章　完整的虚拟内存系统

**第2卷　并发**

- 第 26 章　并发：导论
- 第 27 章　线程 API
- 第 28 章　锁
- 第 29 章　基于锁的并发数据结构
- 第 30 章　条件变量
- 第 31 章　信号量
- 第 32 章　常见的并发问题
- 第 33 章　基于事件的并发（高级）

**第3卷　持久化**

- 第 36 章　I/O 设备
- 第 37 章　硬盘驱动器
- 第 38 章　廉价磁盘冗余阵列（RAID）
- 第 39 章　文件与目录
- 第 40 章　文件系统实现
- 第 41 章　局部性与快速文件系统（FFS）
- 第 42 章　崩溃一致性：FSCK 与日志
- 第 43 章　日志结构文件系统（LFS）
- 第 44 章　基于闪存的固态硬盘
- 第 45 章　数据完整性与保护
- 第 48 章　分布式系统
- 第 49 章　Sun 的网络文件系统（NFS）
- 第 50 章　Andrew 文件系统（AFS）

</details>

## 译本特色

- 三卷结构完整：虚拟化 19 章、并发 8 章、持久化 13 章，章节顺序与原书一致。
- 保留原书的「参考文献」与「习题」，图、表编号沿用原书。
- 代码图还原为可复制代码块，终端输出与命令保持原样。
- 术语首次出现写作「中文（English）」，书末[术语表](https://juanniaoxx-books.github.io/OSTEP_Chinese/glossary/)收录 128 条。
- 全文可检索，支持浅色/深色模式、字号调节与阅读进度；插图可点击放大；代码块可一键复制。

## 书库导航

同一书架上的全部书目：

| 分类 | 书目 |
| --- | --- |
| 系统与底层 | **操作系统：三个简单部分** · [UNIX 环境高级编程](https://juanniaoxx-books.github.io/APUN-Chinese/) · [Linux/UNIX 系统编程接口](https://juanniaoxx-books.github.io/Linux-UNIX-/) · [深入理解计算机系统](https://juanniaoxx-books.github.io/CSAPP-Chinese/) · [计算机程序的构造和解释](https://juanniaoxx-books.github.io/SICP-Chinese/) |
| C++ 语言与工程 | [C++ Primer 第 5 版](https://juanniaoxx-books.github.io/C-Primer_Chinese/) · [Effective C++ 双卷中文译注](https://juanniaoxx-books.github.io/Effective-morden-C-Chinese-Version/) · [C++ 模板：完整指南](https://juanniaoxx-books.github.io/Cpp_Templates-Chinese-Version/) · [C++ 并发编程实战](https://juanniaoxx-books.github.io/C-Concurrency-in-Action-Chinese-Version/) · [STL源码剖析](https://juanniaoxx-books.github.io/STL-/) |
| 数据、网络与算法 | [数据库系统概念](https://juanniaoxx-books.github.io/CMU15445_Book/) · [数据密集型应用系统设计](https://juanniaoxx-books.github.io/DDIA-Chinese/) · [算法导论](https://juanniaoxx-books.github.io/CLRS-Chinese/) · [深入浅出 SQL](https://juanniaoxx-books.github.io/Head-First-SQL-Chinese/) · [计算机网络：自顶向下方法](https://juanniaoxx-books.github.io/ComputerNetwork_Top_to_Down_Chinese/) · [破解编程面试：189 道编程题与解答](https://juanniaoxx-books.github.io/CTCI-Chinese-Version/) |
| 数学基础 | [具体数学](https://juanniaoxx-books.github.io/Concrete-Mathematics-Chinese/) |

## 版权说明

本书译文仅供学习交流。原书版权归 Remzi H. Arpaci-Dusseau、Andrea C. Arpaci-Dusseau 与 Arpaci-Dusseau Books 所有，请勿用于商业用途。
