---
search:
  exclude: true
---

# 2025 年试卷题解

<div class="lock-gate" data-password="siluqingxi">

<strong>本页需要密码才能查看。</strong>

<input id="lock-pass" type="password" placeholder="输入访问密码" autocomplete="off" />
<button id="lock-btn" type="button">解锁</button>
<p id="lock-msg"></p>

</div>

原卷：[2025 年考题](../../final/2025.pdf)

## 难度顺序（由易到难）

| 题号 | 题目 | 算法 / 技巧 |
| :---: | --- | --- |
| 1 | 判断素数 | 试除法、枚举到 $\sqrt{x}$、$0$ 和 $1$ 的特判 |
| 3 | 开关灯 | 模拟、整行整列取反、交点只翻一次、维护亮灯数 |
| 2 | 加油站 | 排序、相邻差取最小、再扫一遍统计对数 |
| 7 | 最长子序列 | 排序、二分 或 双指针、区间最值性质 |
| 6 | 兄弟数 | 单调栈、从右往左扫、STL `stack` |
| 5 | 迷宫 | BFS、按输入建两套墙、第一行多源起点、STL `queue` |
| 4 | 艾莲的化学实验 | 有向图、`vector` 邻接表、对查询点逐个 DFS 判可达 |
| 8 | 染色 | 结论推导、叶子计数、奇偶修正 |

## 第 1 题 · 判断素数

### 思路

数据范围是 $0 \le x \le 10^{10}$，最多 $T \le 100$ 个数。判断素数只需要试除到 $\sqrt{x}$：如果 $x$ 有大于 $\sqrt{x}$ 的因子，它必然还配有一个小于 $\sqrt{x}$ 的因子。这里 $\sqrt{10^{10}} = 10^5$，所以单个数最多试除 $10^5$ 次，$100$ 个数一共 $10^7$ 次取模，很轻松。

两个细节：$x < 2$（也就是 $0$ 和 $1$）不是素数，要单独判断；循环写成 `i * i <= x` 时，$i$ 必须是 `long long`（代码里统一用 `typedef long long ll`），否则 $10^5$ 的平方会超出 `int` 的范围。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

/*
 * 题目：给出 T 个整数，逐个判断是不是素数。
 * 思路：判断素数只需要试除到 √x：如果 x 有比 √x 大的因子，
 *       那它一定还配有一个比 √x 小的因子。x 到 10^10，√x 只要试到 10^5。
 */

bool isPrime(ll x)               // 判断 x 是不是素数
{
    if (x < 2)                   // 0 和 1 都不是素数
        return false;

    for (ll i = 2; i * i <= x; i++)   // 只试除到 √x，i 用 ll 防止 i*i 溢出
    {
        if (x % i == 0)          // 找到一个因子，说明不是素数
            return false;
    }

    return true;                 // 没有因子，是素数
}

int main()
{
    int T;                       // 测试数据组数
    cin >> T;

    while (T--)                  // 一组一组处理
    {
        ll x;
        cin >> x;

        if (isPrime(x))
            cout << "Yes\n";
        else
            cout << "No\n";
    }

    return 0;
}
```

## 第 2 题 · 加油站

### 思路

把坐标排序之后，最近的一对一定出现在相邻两项之间：如果 $x_i$ 与 $x_j$（$i < j$）之间还夹着别的加油站，那夹在中间的那个点离它们只会更近，不会更远。

所以做法是：排序 → 扫一遍求出所有相邻差的最小值 → 再扫一遍数有多少个相邻差正好等于这个最小值。

坐标可以到 $10^{12}$，差值要用 `ll`；题目允许多个加油站位置相同，这时最小距离是 $0$，按同样方法统计即可。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 最多 10 万个加油站

using namespace std;

typedef long long ll;

/*
 * 题目：数轴上有 n 个加油站，求最近的两个之间距离，以及有多少对达到这个距离。
 * 思路：排序后，最近的一对一定出现在相邻两项之间——
 *       如果中间还夹着别的点，它离两端只会更近不会更远。
 *       所以排序后扫一遍求最小相邻差，再扫一遍数有多少个这样的差。
 */

int n;                           // 加油站数量
ll a[Maxn + 5];                  // 每个加油站的坐标（可能很大，用 ll）

bool cmp(ll x, ll y)             // 排序用的比较函数：从小到大
{
    return x < y;
}

int main()
{
    cin >> n;

    for (int i = 0; i < n; i++)
        cin >> a[i];

    sort(a, a + n, cmp);         // 排好序，相邻的才可能是最近的

    ll best = a[1] - a[0];       // 先拿第一对当答案
    for (int i = 1; i < n; i++)
        best = min(best, a[i] - a[i - 1]);   // 找最小的相邻差

    ll cnt = 0;                  // 有多少对达到这个最小差
    for (int i = 1; i < n; i++)
    {
        if (a[i] - a[i - 1] == best)
            cnt++;
    }

    cout << best << " " << cnt << "\n";

    return 0;
}
```

## 第 3 题 · 开关灯

### 思路

最直白的写法是每次操作把第 $r$ 行、第 $c$ 列全部翻一遍再重新数亮灯数，单次 $O(NM)$。

其实可以省一半功夫：把「第 $r$ 行整体取反 + 第 $c$ 列整体取反」拆成两步——先翻整行，再翻整列时**跳过交点** $(r, c)$，因为题目规定交点只改变一次。这样每次只动 $N + M - 1$ 盏灯；再额外维护一个「当前亮灯总数」，翻一盏就 $\pm 1$，不用每次重新数。

单次操作 $O(N + M)$，总复杂度 $O(Q(N+M))$，比 $O(QNM)$ 快一个量级。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 10                  // 楼层、房间最多各 9 个

using namespace std;

/*
 * 题目：酒店里每次按一个房间的开关，这个房间所在的整行、整列的灯都会取反
 *       （交点只变一次），求整个过程中最多同时亮几盏灯。
 * 思路：直接按题意模拟。每次先翻整行，再翻整列时跳过交点，
 *       并维护一个「当前亮灯数」，翻一盏灯就加一或减一，不用每次重新数。
 */

bool on[Maxn + 5][Maxn + 5];     // on[i][j]：第 i 层第 j 个房间的灯是否亮着
int n, m, q;                     // 楼层数、每层房间数、操作次数
int lit = 0;                     // 当前亮着的灯的数量

void flip(int i, int j)          // 把一盏灯取反，同时更新亮灯总数
{
    on[i][j] = !on[i][j];

    if (on[i][j])
        lit++;
    else
        lit--;
}

int main()
{
    cin >> n >> m >> q;

    int ans = 0;                 // 历史最多亮灯数

    for (int t = 0; t < q; t++)
    {
        int x;
        cin >> x;

        int r = x / 100;         // 门牌号第一位是楼层
        int c = x % 10;          // 门牌号最后一位是房间位置

        for (int j = 1; j <= m; j++)   // 整行取反
            flip(r, j);

        for (int i = 1; i <= n; i++)   // 整列取反，交点跳过
        {
            if (i != r)
                flip(i, c);
        }

        if (lit > ans)           // 更新历史最大值
            ans = lit;
    }

    cout << ans << "\n";

    return 0;
}
```

## 第 4 题 · 艾莲的化学实验

### 思路

把每种药剂看成点、每条溶解关系看成有向边 $u \to v$（$u$ 能溶于 $v$）。这里用 `vector` 建邻接表：点数只有 $200$，其实用邻接矩阵也能存下，但邻接表在遍历出边时不用扫一整行，写起来也更简洁，所以选邻接表。

对每组查询，从每个被查询的药剂出发各做一次 DFS，记下它能到达哪些点（$K$ 次 DFS）；然后两两检查：只要存在一对 $(u, v)$，$u$ 到不了 $v$ 且 $v$ 也到不了 $u$，就输出 `NO`，否则 `YES`。

复杂度约 $O(K(N+M) + K^2)$，比 Floyd 求传递闭包的 $O(N^3)$ 更适合本题「每组数据边可能很多、但查询只要 $K$ 个点」的情况；而且 DFS 只沿着查询点扩散，实际更快。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

/*
 * 题目：给出若干条「溶解关系」u -> v（有向、可传递），
 *       每次查询 k 种药剂，问它们是否两两相溶（至少一个方向能溶）。
 * 思路：用 vector 邻接表建图，对查询里的每个药剂各做一次 DFS，
 *       记下它能到达哪些点；再两两检查，只要有一对两个方向都不通就不行。
 */

int main()
{
    int T;                       // 测试数据组数
    cin >> T;

    while (T--)
    {
        int n, m;
        cin >> n >> m;

        vector<vector<int>> adj(n + 1);   // 邻接表：adj[u] 存 u 能直接溶进哪些药剂
        for (int i = 0; i < m; i++)
        {
            int u, v;
            cin >> u >> v;
            adj[u].push_back(v);
        }

        int k;                   // 本次查询涉及的药剂种数
        cin >> k;

        vector<int> q(k);
        for (int i = 0; i < k; i++)
            cin >> q[i];

        // can[t][v] = 1：查询里的第 t 个药剂能到达 v
        vector<vector<char>> can(k, vector<char>(n + 1, 0));

        for (int t = 0; t < k; t++)
        {
            int s = q[t];
            stack<int> st;       // 用 STL 栈做迭代 DFS
            st.push(s);
            can[t][s] = 1;

            while (!st.empty())
            {
                int u = st.top();
                st.pop();

                for (auto v : adj[u])
                {
                    if (!can[t][v])      // 没到过才压栈，避免重复
                    {
                        can[t][v] = 1;
                        st.push(v);
                    }
                }
            }
        }

        bool ok = true;
        for (int i = 0; i < k; i++)
        {
            for (int j = i + 1; j < k; j++)
            {
                if (!can[i][q[j]] && !can[j][q[i]])   // 两个方向都不通
                    ok = false;
            }
        }

        if (ok)
            cout << "YES\n";
        else
            cout << "NO\n";
    }

    return 0;
}
```

## 第 5 题 · 迷宫

### 思路

输入是「按行交替」的：第 $i$ 行先给 $M-1$ 个同一行相邻列之间的墙，再给（如果还有下一行）$M$ 个与下一行之间的墙。

- `wallRight[i][j]`：第 $i$ 行第 $j$ 列与第 $j+1$ 列之间有墙；
- `wallDown[i][j]`：第 $i$ 行与第 $i+1$ 行第 $j$ 列之间有墙。

起点可以是第一行的任意格子，所以把它们全部以距离 $0$ 入队，做一次 BFS（用 STL 的 `queue`）；答案是最后一行里的最小距离，最后一行的格子一个都没被访问到就输出 `No Way`。

$N, M \le 500$，点数 $2.5 \times 10^5$，每个点只看 4 个邻居，复杂度 $O(NM)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 500                 // 迷宫最大 500 × 500

using namespace std;

/*
 * 题目：给定一个 n × m 的迷宫（按行交替给出两种墙），
 *       从第一行任意格子出发，求走到最后一行的最少步数；走不到输出 No Way。
 * 思路：第一行所有格子都当作起点、距离设为 0，一起入队做 BFS，
 *       因为每条边代价都是 1，第一次走到某个格子的距离就是最短路。
 */

int n, m;                        // 行数、列数
int wallRight[Maxn + 5][Maxn + 5];   // wallRight[i][j]：第 i 行 j 与 j+1 之间有没有墙
int wallDown[Maxn + 5][Maxn + 5];    // wallDown[i][j]：第 i 行与第 i+1 行 j 列之间有没有墙
int dist_[Maxn + 5][Maxn + 5];       // dist_[i][j]：走到 (i,j) 的最少步数，-1 表示走不到

int main()
{
    cin >> n >> m;

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m - 1; j++)     // 这一行内相邻列之间的墙
            cin >> wallRight[i][j];

        if (i < n)                            // 不是最后一行，还要读与下一行之间的墙
        {
            for (int j = 1; j <= m; j++)
                cin >> wallDown[i][j];
        }
    }

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= m; j++)
            dist_[i][j] = -1;                 // 先全部当作走不到
    }

    queue<pair<int, int>> q;                  // BFS 队列，存坐标
    for (int j = 1; j <= m; j++)              // 第一行每个格子都是起点
    {
        dist_[1][j] = 0;
        q.push({1, j});
    }

    while (!q.empty())
    {
        int x = q.front().first;
        int y = q.front().second;
        q.pop();

        if (y - 1 >= 1 && wallRight[x][y - 1] == 0 && dist_[x][y - 1] == -1)   // 向左走
        {
            dist_[x][y - 1] = dist_[x][y] + 1;
            q.push({x, y - 1});
        }

        if (y + 1 <= m && wallRight[x][y] == 0 && dist_[x][y + 1] == -1)       // 向右走
        {
            dist_[x][y + 1] = dist_[x][y] + 1;
            q.push({x, y + 1});
        }

        if (x - 1 >= 1 && wallDown[x - 1][y] == 0 && dist_[x - 1][y] == -1)    // 向上走
        {
            dist_[x - 1][y] = dist_[x][y] + 1;
            q.push({x - 1, y});
        }

        if (x + 1 <= n && wallDown[x][y] == 0 && dist_[x + 1][y] == -1)        // 向下走
        {
            dist_[x + 1][y] = dist_[x][y] + 1;
            q.push({x + 1, y});
        }
    }

    int ans = -1;                              // 最后一行的最小距离

    for (int j = 1; j <= m; j++)
    {
        if (dist_[n][j] == -1)                 // 这个格子走不到，跳过
            continue;

        if (ans == -1 || dist_[n][j] < ans)
            ans = dist_[n][j];
    }

    if (ans == -1)
        cout << "No Way\n";
    else
        cout << ans << "\n";

    return 0;
}
```

## 第 6 题 · 兄弟数

### 思路

「右边第一个不小于自己的元素」，从右往左扫，用 STL 的 `stack` 存候选下标：

- 处理 $i$ 时，栈顶那些 $a$ 值比 $a_i$ 小的都可以弹掉 —— 它们比 $a_i$ 小，不可能成为答案；
- 弹完之后，栈顶就是右边第一个满足 $a_j \ge a_i$ 的位置；栈空说明右边没有，记 $-1$；
- 最后把 $i$ 压入栈。

每个下标最多进栈、出栈各一次，总复杂度 $O(n)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 最多 10 万个数

using namespace std;

typedef long long ll;

/*
 * 题目：对每个 a[i]，求它右边第一个不小于它的元素的下标；没有输出 -1。
 * 思路：从右往左扫，用单调栈维护「候选下标」，栈里对应的 a 值从栈底到栈顶单调不增。
 *       处理 i 时，把栈顶比 a[i] 小的都弹掉（它们不可能再是答案），栈顶就是答案。
 */

int n;                           // 数列长度
ll a[Maxn + 5];                  // 原数列
int ans[Maxn + 5];               // ans[i]：i 右边第一个不小于 a[i] 的下标

int main()
{
    cin >> n;

    for (int i = 1; i <= n; i++)
        cin >> a[i];

    stack<int> st;               // 单调栈：存下标

    for (int i = n; i >= 1; i--) // 从右往左处理
    {
        while (!st.empty() && a[st.top()] < a[i])   // 比 a[i] 小的都不可能当答案
            st.pop();

        if (st.empty())          // 右边没有不小于它的元素
            ans[i] = -1;
        else
            ans[i] = st.top();   // 栈顶就是最近的那个

        st.push(i);              // 自己也进栈，给左边的元素当候选
    }

    for (int i = 1; i <= n; i++)
    {
        if (i > 1)
            cout << " ";
        cout << ans[i];
    }
    cout << "\n";

    return 0;
}
```

## 第 7 题 · 最长子序列

### 思路

子序列只关心最大值和最小值，挑数的先后顺序不影响答案 —— 所以可以先把数组排序。

排序之后，任意一段连续区间 $[i, j]$ 的元素都能组成合法子序列，最大值与最小值之差就是 $a_j - a_i$；反过来，最优解也可以补齐成某段连续区间。于是问题变成：在排序后的数组里找最长的一段，使两端之差落在 $[L, R]$。

这里给两种写法：

- **写法一（排序 + 二分）**：枚举左端点 $i$，二分找最右边满足 $a_j - a_i \le R$ 的 $j$，再看差值是否 $\ge L$。复杂度 $O(n\log n)$。
- **写法二（排序 + 双指针）**：注意到 $i$ 右移时，最右的合法 $j$ 只会往右走、不会回头，所以用双指针扫描即可，右端点总共移动 $n$ 次。复杂度 $O(n)$（排序另算）。

两种写法在评测上都能过，双指针常数更小、也更符合「双指针」这一章的主题。

### 代码 1（排序 + 二分）

```cpp
#include <bits/stdc++.h>

#define Maxn 200000              // 最多 20 万个数

using namespace std;

typedef long long ll;

/*
 * 题目：选一个子序列，使「最大值 - 最小值」落在 [L, R] 内，求最长长度。
 * 思路（写法一：排序 + 二分）：子序列只关心最大最小，所以可以排序。
 *       排序后最优解一定是一段连续区间；枚举左端点 i，
 *       二分找最右的 j 使 a[j] - a[i] <= R，再看差值是否 >= L。
 */

int n;                           // 数列长度
ll L, R;                         // 差值允许的范围
ll a[Maxn + 5];                  // 原数列

bool cmp(ll x, ll y)             // 排序用的比较函数
{
    return x < y;
}

int main()
{
    cin >> n >> L >> R;

    for (int i = 0; i < n; i++)
        cin >> a[i];

    sort(a, a + n, cmp);         // 排好序，连续段才好处理

    int ans = 0;                 // 最长长度

    for (int i = 0; i < n; i++)
    {
        int l = i, r = n - 1, j = -1;     // 二分找最右的合法右端点

        while (l <= r)
        {
            int mid = (l + r) / 2;

            if (a[mid] - a[i] <= R)       // 差值没超过上界，还能再往右试
            {
                j = mid;
                l = mid + 1;
            }
            else                          // 差值太大，往左收
            {
                r = mid - 1;
            }
        }

        if (j >= i && a[j] - a[i] >= L)   // 下界也满足，才是一个合法子序列
            ans = max(ans, j - i + 1);
    }

    cout << ans << "\n";

    return 0;
}
```

### 代码 2（排序 + 双指针）

```cpp
#include <bits/stdc++.h>

#define Maxn 200000              // 最多 20 万个数

using namespace std;

typedef long long ll;

/*
 * 题目：同上，求「最大值 - 最小值」落在 [L, R] 内的最长子序列。
 * 思路（写法二：排序 + 双指针）：枚举左端点 i，
 *       右端点 j 只往右走不回头，所以用 while 一直扩到差超过 R 为止，整体 O(n)。
 */

int n;                           // 数列长度
ll L, R;                         // 差值允许的范围
ll a[Maxn + 5];                  // 原数列

bool cmp(ll x, ll y)             // 排序用的比较函数
{
    return x < y;
}

int main()
{
    cin >> n >> L >> R;

    for (int i = 0; i < n; i++)
        cin >> a[i];

    sort(a, a + n, cmp);

    int ans = 0;                 // 最长长度
    int i = 0;                   // 左端点
    int j = 0;                   // 右端点（只往右走）

    while (i < n)                // 左端点逐个尝试
    {
        if (j < i)               // 右端点不能跑到左端点左边
            j = i;

        while (j + 1 < n && a[j + 1] - a[i] <= R)   // 只要没超上界就继续扩
            j++;

        if (a[j] - a[i] >= L)    // 下界也满足
            ans = max(ans, j - i + 1);

        i++;                     // 左端点右移一位
    }

    cout << ans << "\n";

    return 0;
}
```

## 第 8 题 · 染色

### 思路

先想清楚哪些点一定要花钱：

- 叶子不可能出现在任何一条路径的中间，所以每个叶子都必须作为某次操作的端点，必须付一次自己的权值；
- 反过来，只要把叶子两两配对（每次操作取两个叶子），路径的并集就能覆盖整棵树。理由是对任意非叶点 $v$，删掉 $v$ 之后至少有两个方向的子树里还有叶子，只要配对时不把「同一方向」的叶子配在一起，路径就一定会经过 $v$。

所以最小代价就是「所有叶子权值之和」。如果叶子数是奇数，没法刚好两两配对，剩下那一个要么单点染色（$2A$），要么和别的点连成一条路径（$A_{\text{叶}} + A_x$）—— 总之要多付一个端点的钱，挑全局最小的 $A$ 最划算。

$$\text{ans} = \sum_{v \in \text{叶子}} A_v + \left(|\text{叶子}| \bmod 2 = 1 \;?\; \min_i A_i : 0\right)$$

注意 $N = 1$ 时这个点没有边，也要当成叶子处理（答案是 $2A_1$）。读入的边只需要统计度数，不需要真的存图。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 200000              // 最多 20 万个点
#define INF 0x3f3f3f3f3f3f3f3f    // 很大的数，用来找最小值

using namespace std;

typedef long long ll;

/*
 * 题目：给一棵树，每次可以把一个点染黑（代价 2*A[i]），
 *       或者把一条路径整段染黑（代价 A[i] + A[j]），求全部染黑的最小总代价。
 * 思路（结论题）：每个叶子必须当一次端点（路径走不过叶子），所以先付掉所有叶子的权值；
 *       叶子两两配对就能覆盖整棵树。如果叶子数是奇数，还要多付一个端点的钱，
 *       挑全局最小的 A 最划算。
 */

int n, m;                        // 点数、边数（m = n - 1）
ll a[Maxn + 5];                  // 每个点的权值
int deg[Maxn + 5];               // 每个点的度数

int main()
{
    cin >> n >> m;

    ll mn = INF;                 // 全局最小的权值
    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
        if (a[i] < mn)
            mn = a[i];
    }

    for (int i = 0; i < m; i++)
    {
        int u, v;
        cin >> u >> v;

        deg[u]++;                // 统计度数，用来判断谁是叶子
        deg[v]++;
    }

    ll sum = 0;                  // 叶子的权值和
    int leafCnt = 0;             // 叶子个数

    for (int i = 1; i <= n; i++)
    {
        if (deg[i] <= 1)         // 度数为 1 是叶子；n = 1 时度数为 0 也算
        {
            sum += a[i];
            leafCnt++;
        }
    }

    if (leafCnt % 2 == 1)        // 叶子是奇数个，配不成对，要多付一个端点
        sum += mn;

    cout << sum << "\n";

    return 0;
}
```

