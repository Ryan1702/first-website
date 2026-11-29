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
using namespace std;

typedef long long ll;

// 一条边：从 u 到 v（无向边两个方向等价），边权是 w
struct Edge
{
    int u, v, w;
};

vector<Edge> edges;            // 所有边
vector<int> parent;            // 并查集用的父指针，parent[x] 是 x 所在集合的代表元

int n, m;                      // n = 点数，m = 边数

// 找 x 所在集合的代表元（带路径压缩）
int findRoot(int x)
{
    if (parent[x] == x)
        return x;
    return parent[x] = findRoot(parent[x]);
}

// 排序用的比较函数：边权小的排前面
bool cmpEdge(const Edge &a, const Edge &b)
{
    return a.w < b.w;
}

// Kruskal：把所有边按边权从小到大看一遍，能合并就加进生成树
ll kruskal()
{
    sort(edges.begin(), edges.end(), cmpEdge);   // 1. 边权从小到大排序

    ll sum = 0;                // 生成树的边权和
    int cnt = 0;               // 已经选了多少条边

    for (Edge e : edges)
    {
        int ru = findRoot(e.u);    // e.u 所在集合
        int rv = findRoot(e.v);    // e.v 所在集合

        if (ru != rv)              // 不在同一个集合：这条边不会成环，可以选
        {
            parent[ru] = rv;       // 合并两个集合
            sum += e.w;            // 边权累加
            cnt++;                 // 边数 +1
        }
    }

    if (cnt != n - 1)          // n 个点的生成树必须正好 n - 1 条边
        return -1;             // 否则图不连通，没有最小生成树

    return sum;
}

int main()
{
    cin >> n >> m;

    parent.resize(n + 1);
    iota(parent.begin(), parent.end(), 0);    // 初始化并查集：每个点自成一个集合

    edges.resize(m);
    for (int i = 0; i < m; i++)
    {
        cin >> edges[i].u >> edges[i].v >> edges[i].w;
    }

    cout << kruskal() << "\n";

    return 0;
}
```

## 要点

- 排序用自定义比较函数 `cmpEdge` 写在外面，`sort` 直接传函数名即可。
- 并查集负责判断「加了这条边会不会成环」：两个端点已经在同一集合，再加就成环了。
- 最后要检查选中的边数是否正好是 $n-1$，否则说明图不连通，输出 $-1$。
- 复杂度 $O(m \log m)$，瓶颈在排序；边权大的题要记得用 `long long` 存答案（代码里用的是 `ll`）。
