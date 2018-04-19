## 功能描述
对于一个中/英文的query，找到与之相关的连通的代码子图。
* **输入**：
中英/文的query String
* **输出**：
subgraph，包含顶点集和边集

## 主要的类
所有的类都位于`cn.edu.pku.sei.intellide.graph.qa.code_search`包下
### _`CodeSearch`_
整体的封装类，对外提供接口
* `search`函数：接受query字符串，返回连通子图。
* `baseSearch`函数：仅返回与问题匹配到的结点，不包含其余连接结点。
###  _`APILocator`_
搜索算法的实现类，生成一个包含query中每一个词的子图。
* `query`函数：接受一个Set<String>，返回连通的代码子图。
* `BFS`函数：广度优先搜索一个包含所有query词的子图，最多进行 rootNodeSet.size次搜索，每次搜索没有跳数限制，最坏O(n)时间。
* **算法流程**：
1. 先将中/英文query切词，生成一个词袋；
2. 然后为每个词匹配到对应的候选结点结合，即List<Set<MyNode>> rootNodeSet；
3. 从size最小的候选结点集合S开始，对于S中的每个结点，都生成一个包含所有query词的子图。
4. 从这些子图中，选择最优的。目前最优条件有两个，一是子图越小越好，二是大小相同时结点的权重之和越大越好。
* 结点权重的计算公式：
  weight = 1 / token size + hasDocRelation; where hasDocRelation = 1 if 该结点有关联到文档的边，否则为0.
### _`GraphReader`_
读取图数据库信息的接口类。处理所有查询数据库任务，本模块中只有读事务，没有写事务。
### _`MyNode`_
对图数据库中结点的封装类
### _`MySubgraph`_
对子图的封装类