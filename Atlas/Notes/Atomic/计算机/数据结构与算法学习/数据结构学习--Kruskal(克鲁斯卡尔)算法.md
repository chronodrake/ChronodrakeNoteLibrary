---
topic: "Kruskal(克鲁斯卡尔)算法"
source: "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
source_path: "计算机/数据结构与算法学习/数据结构学习.md"
atomic: true
date: 2026-08-08
up:
  - "[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]"
---
# Kruskal(克鲁斯卡尔)算法

> [!source] 原始来源：[[迁移/原始笔记/计算机/数据结构与算法学习/数据结构学习]]

核心思路：贪心加边（适合稀疏图）

贪心的对象是到当前联通集的最近的点

算法流程：

抽象一点地说，维护一堆 **集合**，查询两个元素是否属于同一集合，合并两个集合．

其中，查询两点是否连通和连接两点可以使用并查集维护．

如果使用 𝑂(𝑚log⁡𝑚)![O(m\log m)](data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7) 的排序算法，并且使用 𝑂(𝑚𝛼(𝑚,𝑛))![O(m\alpha(m, n))](data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7) 或 𝑂(𝑚log⁡𝑛)![O(m\log n)](data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7) 的并查集，就可以得到时间复杂度为 𝑂(𝑚log⁡𝑚)![O(m\log m)](data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7) 的 Kruskal 算法．
