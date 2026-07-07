## 知识库与实验场

### 核心知识库

邹老师组的研究方向较为广泛，根据兴趣学习对应的基础知识即可：

1. 数据库系统基础。包括索引、Join、物化视图、代价模型、查询优化等。邹老师组在数据库系统里的查询执行和优化方面有不少工作。

2. 图数据库与 RDF/SPARQL。先理解图数据模型、RDF 三元组、SPARQL 查询、属性图、子图匹配、路径查询等概念。很多工作都可以理解为：给定一张很大的图和一个查询图，如何又快又准地找到匹配结果。

3. 图算法。包括子图同构、三角形计数、可达性查询、SimRank、图流 Sketch、动态图维护等。这个方向偏算法，常常需要关注时间复杂度、空间复杂度和工程性能。

4. AI 时代的数据管理。近年的研究开始把图数据库、知识图谱和大模型结合起来，比如 RAG、Agent Memory、幻觉检测、数据治理、垂域知识服务等。这个方向更贴近大模型应用，但底层仍然离不开数据库和知识组织能力。

## 相关论文

以下论文可以先粗读摘要和引言，再挑有兴趣的精读：

+ [gStore: Answering SPARQL Queries via Subgraph Matching](https://dl.acm.org/doi/10.14778/2002974.2002976) (VLDB 2011) - gStore 的核心早期论文，把 RDF/SPARQL 查询转化为图上的子图匹配问题，是理解组里知识图谱数据库方向的起点。
+ [Natural Language Question Answering over RDF: A Graph Data Driven Approach](https://dl.acm.org/doi/10.1145/2588555.2610525) (SIGMOD 2014) - 从自然语言问题到 RDF 知识库查询，是理解 gAnswer 路线的关键论文。
+ [gBuilder: A Scalable Knowledge Graph Construction System for Unstructured Corpus](https://arxiv.org/abs/2208.09705) - 知识图谱自动化构建系统。
+ [Graph Stream Sketch: Summarizing Graph Streams With High Speed and Accuracy](https://dl.acm.org/doi/10.1109/TKDE.2022.3174570) (TKDE 2023) - 图流摘要方向的代表论文，适合理解高频动态图数据如何在有限内存里维护查询能力。
+ [Accelerating Triangle Counting on GPU](https://dl.acm.org/doi/10.1145/3448016.3452815) (SIGMOD 2021) - GPU 图计算方向的代表工作。
+ [Materialized View Selection & View-Based Query Planning for Regular Path Queries](https://dl.acm.org/doi/10.1145/3654955) (SIGMOD 2024) - 将物化视图和查询规划结合到路径查询中。
+ [AtTGen: Attribute Tree Generation for Real-World Attribute Joint Extraction](https://doi.org/10.18653/v1/2023.acl-long.119) (ACL 2023) - 偏信息抽取和知识构建方向。