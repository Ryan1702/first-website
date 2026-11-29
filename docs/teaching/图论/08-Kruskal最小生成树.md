# Kruskal 最小生成树

在带权的无向连通图里，选 $n-1$ 条边把所有点连起来，并且让边权和最小，这就是最小生成树（MST）。

Kruskal 的做法非常贪心：把所有边按边权从小到大排序，依次尝试加入，只要这条边的两个端点还不连通（用并查集判断），就选它；已经连通说明加了会成环，跳过。

## 输入格式

第一行两个整数 $n, m$。

接下来 $m$ 行，每行三个整数 $u, v, w$，表示 $u$ 与 $v$ 之间有一条权值为 $w$ 的边。

## 输出格式

输出一个整数，表示最小生成树的边权和；如果图不连通（凑不出 $n-1$ 条边），输出 $-1$。

## 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 最多 10 万个点

using namespace std;

typedef long long ll;

/*
 * 题目：求最小生成树的边权和；图不连通输出 -1。
 * 思路：Kruskal。把所有边按边权从小到大排序，依次尝试加入：
 *       如果这条边的两个端点还不连通（用并查集判断），就选它；连通的话加了会成环，跳过。
 *       选够 n - 1 条边就说明成功。
 */

struct Edge
{
    int u, v, w;                 // 一条边：连接 u、v，权值 w
};

vector<Edge> edges;              // 所有边
int parent[Maxn + 5];              // 并查集：parent[x] 是 x 所在集合的代表元

int n, m;                        // 点数、边数

bool cmp(Edge a, Edge b)         // 按边权从小到大排序
{
    return a.w < b.w;
}

int findRoot(int x)              // 找根 + 路径压缩
{
    if (parent[x] == x)
        return x;

    return parent[x] = findRoot(parent[x]);
}

ll kruskal()
{
    sort(edges.begin(), edges.end(), cmp);   // 1. 边权小的先看

    ll sum = 0;                  // 生成树的边权和
    int cnt = 0;                 // 已经选了几条边

    for (auto e : edges)
    {
        int ru = findRoot(e.u);  // e.u 所在集合
        int rv = findRoot(e.v);  // e.v 所在集合

        if (ru == rv)            // 已经连通，加进来会成环
            continue;

        parent[ru] = rv;         // 合并两个集合
        sum += e.w;              // 这条边算进答案
        cnt++;

        if (cnt == n - 1)        // 凑够 n - 1 条边，生成树完成
            break;
    }

    if (cnt != n - 1)            // 选不到 n - 1 条边，说明图不连通
        return -1;

    return sum;
}

int main()
{
    cin >> n >> m;

    for (int i = 1; i <= n; i++) // 并查集初始化
        parent[i] = i;

    edges.resize(m);

    for (int i = 0; i < m; i++)
        cin >> edges[i].u >> edges[i].v >> edges[i].w;

    cout << kruskal() << "\n";

    return 0;
}
```

## 要点

- 排序用自定义比较函数 `cmpEdge` 写在外面，`sort` 直接传函数名即可。
- 并查集负责判断「加了这条边会不会成环」：两个端点已经在同一集合，再加就成环了。
- 最后要检查选中的边数是否正好是 $n-1$，否则说明图不连通，输出 $-1$。
- 复杂度 $O(m \log m)$，瓶颈在排序；边权大的题要记得用 `long long` 存答案（代码里用的是 `ll`）。
