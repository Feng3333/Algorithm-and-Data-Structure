#  Topological Sort 拓扑排序

## 目录
- [1. 基础介绍](#1-基础介绍)
- [2. 拓扑排序的核心特性](#2-拓扑排序的核心特性)
- [3. 拓扑排序的实现](#3-拓扑排序的实现)
    - [3.1 Kahn算法(基于入度)](#31-kahn算法基于入度)
    - [3.2 DFS算法(基于后序遍历逆序)](#32-dfs算法基于后序遍历逆序)

## 1. 基础介绍
拓扑排序是图论中的一个经典概念和算法‌，专门用于解决有向无环图（DAG）的顶点排序问题。‌‌  
简单说，它把有向无环图中所有顶点排成线性序列，保证每条边从前往后指，没有反向边。比如课程先修关系、任务依赖顺序，都是典型应用场景

## 2. 拓扑排序的核心特性
拓扑排序有两个核心特新需要注意:  
 - **有向无环图限定** ： 拓扑排序仅时用于DAG(Directed Acyclic Graph有向无环图)， 如果图中存在环，则无法进行拓扑排序,这是因为环会导致相互依赖，无法确定谁应该排在谁的前面  
 - **排序不唯一** ：一个DAG可能有多个有效的拓扑排序结果，这取决于算法中处理节点的顺序  
 实际应用中，常常需要检查图是否为DAG，如果发现图中有环，则需要先解决环状依赖问题才能继续拓扑排序

 ## 3. 拓扑排序的实现
 ### 3.1 Kahn算法(基于入度)
 思路：不断取出入度为 0 的节点加入结果，并删除它的出边（使邻居入度减 1）  

 特点：
- 时间复杂度 O(V + E)  
- 天然可以检测环（结果节点数 < 总节点数即有环）  
- 输出顺序稳定，易于理解  

 ```cpp
#include <bits/stdc++.h>
using namespace std;

// n 个节点，编号 0 ~ n-1
// edges: 有向边 (u, v) 表示 u -> v
vector<int> topologicalSortKahn(int n, const vector<pair<int,int>>& edges) {
    vector<vector<int>> g(n);
    vector<int> indeg(n, 0);
    for (auto& [u, v] : edges) {
        g[u].push_back(v);
        indeg[v]++;
    }

    queue<int> q;
    for (int i = 0; i < n; ++i)
        if (indeg[i] == 0) q.push(i);

    vector<int> order;
    order.reserve(n);

    while (!q.empty()) {
        int u = q.front(); q.pop();
        order.push_back(u);
        for (int v : g[u]) {
            if (--indeg[v] == 0) q.push(v);
        }
    }

    // 若结果数量小于 n，说明图中有环，无法拓扑排序
    if ((int)order.size() != n) return {}; // 空表示有环
    return order;
}
 ```

### 3.2 DFS算法(基于后序遍历逆序)
思路：DFS 访问节点，在后序位置（节点所有邻居访问完后）把节点压栈，最后逆序输出  
特点：
- 时间复杂度 O(V + E)  
- 使用三色标记法检测环  
- 递归深度大时可能栈溢出（可改为显式栈）  

```cpp
#include <bits/stdc++.h>
using namespace std;

class DFSTopoSort {
    int n;
    vector<vector<int>> g;
    vector<int> state; // 0=未访问, 1=访问中, 2=已完成
    vector<int> order;
    bool hasCycle = false;

    void dfs(int u) {
        state[u] = 1; // 访问中
        for (int v : g[u]) {
            if (state[v] == 0) {
                dfs(v);
            } else if (state[v] == 1) {
                hasCycle = true; // 发现回边，存在环
                return;
            }
        }
        state[u] = 2;
        order.push_back(u); // 后序记录
    }

public:
    DFSTopoSort(int n, const vector<pair<int,int>>& edges) : n(n), g(n), state(n, 0) {
        for (auto& [u, v] : edges) g[u].push_back(v);
    }

    // 返回 true 表示成功（无环），结果存入 order
    bool sort(vector<int>& result) {
        for (int i = 0; i < n && !hasCycle; ++i)
            if (state[i] == 0) dfs(i);

        if (hasCycle) return false;
        reverse(order.begin(), order.end()); // 逆后序即拓扑序
        result = order;
        return true;
    }
};
```

### 3.3 测试代码
```cpp
int main() {
    // 示例 DAG: 0->1, 0->2, 1->3, 2->3
    int n = 4;
    vector<pair<int,int>> edges = {{0,1},{0,2},{1,3},{2,3}};

    // Kahn
    auto order1 = topologicalSortKahn(n, edges);
    cout << "Kahn: ";
    for (int x : order1) cout << x << " ";
    cout << "\n";

    // DFS
    DFSTopoSort solver(n, edges);
    vector<int> order2;
    if (solver.sort(order2)) {
        cout << "DFS:  ";
        for (int x : order2) cout << x << " ";
        cout << "\n";
    }

    // 带环测试
    vector<pair<int,int>> cyclic = {{0,1},{1,2},{2,0}};
    auto res = topologicalSortKahn(3, cyclic);
    cout << "带环检测: " << (res.empty() ? "有环" : "无环") << "\n";

    return 0;
}
```
