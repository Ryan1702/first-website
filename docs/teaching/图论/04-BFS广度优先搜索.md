# BFS 广度优先搜索

广度优先搜索（BFS）是「一层一层往外扩」：先处理离起点距离为 1 的所有点，再处理距离为 2 的，依此类推。因为是按层扩展，所以第一次走到某个点时，走的就是最短路（每条边长度都当 1）。BFS 要用队列。

## 输入格式

第一行三个整数 $n, m, s$。

接下来 $m$ 行，每行两个整数 $u, v$，表示一条无向边。

## 输出格式

共 $n$ 行，第 $i$ 行输出 `i:距离`；走不到的点距离输出 $-1$。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<vector<int>> g;         // 邻接表
vector<int> dist;              // dist[u] = 从起点走到 u 最少要走几步；-1 表示走不到

int n, m, s;                   // n = 点数，m = 边数，s = 起点

// 广度优先搜索：从起点一层一层往外扩，第一次到达某个点时，走的就是最短路
void bfs()
{
    dist.assign(n + 1, -1);    // 一开始所有点都当作「走不到」
    queue<int> q;              // STL 队列，存「已经知道距离、但还没扩展邻居」的点

    dist[s] = 0;               // 起点到自己距离是 0
    q.push(s);

    while (!q.empty())
    {
        int u = q.front();     // 取出队头
        q.pop();

        for (int v : g[u])     // 枚举 u 的邻居
        {
            if (dist[v] == -1) // 还没被访问过
            {
                dist[v] = dist[u] + 1;   // 由 u 走一步到 v
                q.push(v);               // v 入队，之后再用它去扩展别的点
            }
        }
    }
}

int main()
{
    cin >> n >> m >> s;

    g.assign(n + 1, vector<int>());

    for (int i = 0; i < m; i++)
    {
        int u, v;
        cin >> u >> v;
        g[u].push_back(v);
        g[v].push_back(u);
    }

    bfs();

    for (int i = 1; i <= n; i++)
    {
        cout << i << ":" << dist[i] << "\n";
    }

    return 0;
}
```

## 要点

- 队列是 BFS 的核心：先进先出，保证按「距离从小到大」的顺序处理点。
- `dist[v] == -1` 既表示「没走过」，又顺便当作访问标记，不用再开一个 `vis`。
- 复杂度 $O(n + m)$；DFS 不能求最短路，BFS 可以（边权都为 1 时）。
- 为什么第一次到就是最短：队列保证先处理距离小的点，等走到 $v$ 时，不可能存在更短的路径了。
