# LakeCounting

> 题目：[P1596](https://www.luogu.com.cn/problem/P1596) ｜ 归属：Day 20 DFS 连通块

## 题目描述

有一块 $N \times M$ 的田地，`W` 表示水，`.` 表示干地。上下左右和四个斜角都算相邻（8 连通），一个连通的水块叫一个水塘。求水塘个数。

## 输入格式

第一行两个整数 $N, M$。
接下来 $N$ 行，每行一个长度为 $M$ 的字符串。

## 输出格式

一行一个整数，表示水塘个数。

## 样例

```text title="样例输入"
10 12
W........WW.
.WWW.....WWW
....WW...WW.
.........WW.
.........W..
..W......W..
.W.W.....WW.
W.W.W.....W.
.W.W......W.
..W.......W.
```

```text title="样例输出"
3
```

## 思路

就是「八连通块计数」：按行按列扫一遍，遇到还没访问过的 `W`，水塘个数加 1，然后从这个点开始 DFS，把整个连通块标记成已访问。

## 代码

```cpp
#include <bits/stdc++.h>
using namespace std;

/*
 * 题目：N × M 的田地，'W' 是水，'.' 是干地，8 连通的水块算一个水塘，求水塘个数。
 * 思路：八连通块计数。按行按列扫一遍，遇到没访问过的 'W' 就答案 +1，
 *       然后从这个格子开始 DFS，把整块水都标记成已访问。
 */

#define Maxn 100                 // 田地最大 100 × 100

char mp[Maxn + 5][Maxn + 5];             // mp[i][j]：第 i 行第 j 列是 'W' 还是 '.'
bool vis[Maxn + 5][Maxn + 5];            // vis[i][j]：这个格子是否已经被访问过
int n, m;                        // 行数、列数

// 8 个方向：上下左右 + 四个斜角
int dx[8] = {1, -1, 0, 0, 1, 1, -1, -1};
int dy[8] = {0, 0, 1, -1, 1, -1, 1, -1};

stack<pair<int, int>> st;        // 用 STL 栈做「迭代版 DFS」，避免递归太深

// 函数：dfs —— 把与 (x, y) 连在一起的整块水都标记掉
void dfs(int x, int y)
{
    st.push(make_pair(x, y));
    vis[x][y] = true;

    while (!st.empty())
    {
        int cx = st.top().first;      // 当前处理的格子
        int cy = st.top().second;
        st.pop();

        for (int k = 0; k < 8; k++)   // 看它的 8 个邻居
        {
            int nx = cx + dx[k];
            int ny = cy + dy[k];

            if (nx < 1 || nx > n || ny < 1 || ny > m)   // 出界
                continue;
            if (mp[nx][ny] != 'W' || vis[nx][ny])       // 不是水，或已经访问过
                continue;

            vis[nx][ny] = true;       // 标记为已访问
            st.push(make_pair(nx, ny));   // 入栈，稍后从它继续扩散
        }
    }
}

int main()
{
    cin >> n >> m;

    for (int i = 1; i <= n; i++)          // 初始化访问标记
    {
        for (int j = 1; j <= m; j++)
        {
            vis[i][j] = false;
        }
    }

    for (int i = 1; i <= n; i++)
    {
        char line[Maxn + 5];
        cin >> line;                // 读一整行，比如 "W........WW."
        for (int j = 1; j <= m; j++)
        {
            mp[i][j] = line[j - 1];       // 搬到下标从 1 开始的二维数组里
        }
    }

    int cnt = 0;                          // 水塘个数

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
        {
            // 发现一块「还没访问过的水」-> 这是一个新水塘
            if (mp[i][j] == 'W' && !vis[i][j])
            {
                cnt++;
                dfs(i, j);                // 把整块水标记掉
            }
        }
    }

    cout << cnt << "\n";

    return 0;
}
```

## 要点

- 相邻关系是 **8 方向**，不要只写 4 个方向。
- 用 `stack` 做迭代 DFS，避免递归深度问题。
- 读完每行字符串后要逐字符搬到二维数组里，方便下标从 1 开始。
