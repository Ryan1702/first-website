---
search:
  exclude: true
---

# 2024 年试卷题解

<div class="lock-gate" data-password="daimawenjian">

<strong>本页需要密码才能查看。</strong>

<input id="lock-pass" type="password" placeholder="输入访问密码" autocomplete="off" />
<button id="lock-btn" type="button">解锁</button>
<p id="lock-msg"></p>

</div>

原卷：[2024 年考题](../../final/2024.pdf)

## 难度顺序（由易到难）

| 题号 | 题目 | 算法 / 技巧 |
| :---: | --- | --- |
| 4 | 兔子试毒 | 二进制编号、$2^{10}=1024\ge1000$、直接输出结论 |
| 8 | 字母串处理 | 字符遍历、元音判断、大小写转换 |
| 7 | 无聊的游戏 | 计数比较、相等算 Bob、平局判 Bob |
| 10 | 绝对值比大小 | 自定义比较函数、`sort`、绝对值相同时比原值 |
| 1 | A 的 B 次方的后四位 | 快速幂函数、每步取模、补零输出 |
| 2 | 最大子列和 | 在线 DP、$O(n)$、全负数的处理 |
| 5 | 淹没岛屿 | DFS 或 BFS、连通块、边缘格子判定 |
| 3 | 重排链表 | 数组按地址存取、双指针重排、五位补零 |
| 9 | 鱼与熊掌 | 按物品存人、按小集合遍历 + 二分查找 |
| 6 | 引水入城 | DFS（STL `stack`）求覆盖区间、贪心区间覆盖 |

## 第 1 题 · A 的 B 次方的后四位

### 思路

把快速幂单独写成一个函数 `fastPow(a, b)`，每一步都对 $10000$ 取模；主函数只负责读入和输出。用 `%04lld` 输出，不足四位自动补零。注意 $B = 0$ 时结果是 $0001$。复杂度 $O(\log B)$。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

/*
 * 题目：求 A^B 的最后四位，不足四位在前面补 0。
 * 思路：快速幂。B 可能很大，直接乘会超时；把指数按二进制拆开，
 *       每次把底数平方、指数右移一位，只在当前二进制位为 1 时乘进答案。
 *       每一步都对 10000 取模，保证数字不会太大。
 */

ll fastPow(ll a, ll b)           // 返回 a^b % 10000
{
    ll res = 1;                  // 结果从 1 开始乘
    a %= 10000;                  // 底数先取模，后面越乘越小

    while (b > 0)                // 把指数一位一位处理完
    {
        if (b & 1)               // 当前最低位是 1，就把这一份乘进答案
            res = res * a % 10000;

        a = a * a % 10000;       // 底数平方，对应指数的下一位
        b >>= 1;                 // 指数右移一位
    }

    return res;
}

int main()
{
    int T;                       // 数据组数
    cin >> T;

    while (T--)
    {
        ll A, B;
        cin >> A >> B;

        printf("%04lld\n", fastPow(A, B));   // %04lld：不足四位补 0
    }

    return 0;
}
```

## 第 2 题 · 最大子列和

### 思路

在线 DP：设 $cur$ 为「以当前位置结尾的最大子段和」，有 $cur = \max(a_i, cur + a_i)$，答案取所有 $cur$ 的最大值。注意数组全是负数时答案就是最大的那个负数，所以 $cur$ 和答案都要用第一个元素初始化。复杂度 $O(n)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 最多 10 万个数

using namespace std;

typedef long long ll;

/*
 * 题目：求最大连续子段和（子段不能为空）。
 * 思路：在线 DP。cur 表示「以当前元素结尾的最大子段和」：
 *       如果前面的 cur 是负数，接上只会更小，不如从当前元素重新开始；
 *       否则就继续接上。答案是所有 cur 里的最大值。
 */

int n;                           // 元素个数
ll a[Maxn + 5];                  // 原数组

int main()
{
    cin >> n;

    for (int i = 0; i < n; i++)
        cin >> a[i];

    ll cur = a[0];               // 以当前元素结尾的最大子段和
    ll ans = a[0];               // 历史最大值（用第一个元素初始化，全负数也对）

    for (int i = 1; i < n; i++)
    {
        if (cur < 0)             // 前面那段是负的，丢掉它，从自己重新开始
            cur = a[i];
        else                     // 前面那段是正的，接上更划算
            cur += a[i];

        ans = max(ans, cur);     // 更新历史最大值
    }

    cout << ans << "\n";

    return 0;
}
```

## 第 3 题 · 重排链表

### 思路

输入的结点不一定都在链表上，所以先从头地址顺着 `next` 走一遍，把真正的链表结点存进数组；然后用双指针从两端交替取：先取尾结点，再取头结点，再取倒数第二个……最后按顺序输出，地址用 `%05d` 补足五位。复杂度 $O(n)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 地址是五位非负整数，最多 10 万个

using namespace std;

/*
 * 题目：把单链表 L1→L2→…→Ln 重排成 Ln→L1→Ln-1→L2→…，不能改数据只能改指针。
 * 思路：输入里的结点不一定都在链上，先顺着 next 把真正的链表挑出来存进数组；
 *       再用双指针从两端交替取：先取尾、再取头、再取倒数第二……
 */

int data_[Maxn + 5];             // data_[addr]：地址 addr 上存的数据
int nxt[Maxn + 5];               // nxt[addr]：地址 addr 的下一个地址
int chain[Maxn + 5];             // 真正的链表结点（按顺序存地址）
int order[Maxn + 5];             // 重排后的顺序

int main()
{
    int head, n;                 // 链表头地址、给出的结点个数
    cin >> head >> n;

    for (int i = 0; i < n; i++)
    {
        int addr, d, nx;
        cin >> addr >> d >> nx;

        data_[addr] = d;         // 记下数据
        nxt[addr] = nx;          // 记下下一个地址
    }

    int len = 0;                 // 真正的链表有多长
    int p = head;

    while (p != -1)              // 从头顺着 next 走，把真正在链上的结点挑出来
    {
        chain[len++] = p;
        p = nxt[p];
    }

    int l = 0;                   // 左侧指针
    int r = len - 1;             // 右侧指针
    int k = 0;                   // order 里放了多少个
    bool takeTail = true;        // 先取尾，再取头，交替进行

    while (l <= r)
    {
        if (takeTail)
            order[k++] = chain[r--];     // 取当前最右边的
        else
            order[k++] = chain[l++];     // 取当前最左边的

        takeTail = !takeTail;            // 下次换另一边
    }

    for (int i = 0; i < k; i++)
    {
        int addr = order[i];
        int nx = (i + 1 < k ? order[i + 1] : -1);   // 最后一个的 next 是 -1

        if (nx == -1)
            printf("%05d %d -1\n", addr, data_[addr]);
        else
            printf("%05d %d %05d\n", addr, data_[addr], nx);
    }

    return 0;
}
```

## 第 4 题 · 兔子试毒

### 思路

把 $1000$ 瓶药水按二进制编号，每一位对应一只兔子，让它喝所有这一位为 $1$ 的药水。因为 $2^{10} = 1024 \ge 1000$，$10$ 只兔子就能区分 $1000$ 瓶；所有兔子同时喝、同时观察，只需要 $1$ 天。所以直接输出 `10 1`。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

/*
 * 题目：1000 瓶药水里有 1 瓶毒药，兔子喝到毒药一天后死亡，问最少几只兔子、
 *       几轮（天）能确定毒药是哪瓶。
 * 思路：把药水按二进制编号，第 i 只兔子喝「第 i 位是 1」的那些药水。
 *       2^10 = 1024 ≥ 1000，所以 10 只兔子就够；所有兔子同时喝，1 天出结果。
 */

int main()
{
    cout << "10 1\n";            // 10 只兔子、1 天

    return 0;
}
```

## 第 5 题 · 淹没岛屿

### 思路

先找连通块（一个连通块就是一座岛）。对岛里的每个格子看四个方向：只要有一个格子四面都是陆地，它就不会被淹没，整座岛就保住了；如果所有格子都至少挨着一片海，这座岛会完全消失。统计消失的岛屿个数，复杂度 $O(N^2)$。

找连通块用 DFS（`stack`）或 BFS（`queue`）都行，两份代码逻辑完全一样，只换了容器。

### 代码 1（BFS，用 `queue`）

```cpp
#include <bits/stdc++.h>

#define Maxn 1000                // 海域最大 1000 × 1000

using namespace std;

/*
 * 题目：一个格子上下左右都属于陆地时才算「内陆」，至少有一面靠海就会被淹。
 *       问有多少座岛会被完全淹没。
 * 思路：BFS 找出每一座岛（连通块），并在搜索过程中检查岛内有没有「四面都是陆地」的格子：
 *       有 -> 这座岛还剩陆地，不减；没有 -> 整座岛被淹，答案 +1。
 */

int n;                           // 海域边长
char g[Maxn + 5][Maxn + 5];      // 地图：'#' 陆地，'.' 海洋
bool vis[Maxn + 5][Maxn + 5];    // 是否访问过

int dx[4] = {1, -1, 0, 0};       // 四个方向
int dy[4] = {0, 0, 1, -1};

bool hasSurvivor(int si, int sj) // 从 (si,sj) 出发搜完整座岛，判断是否还有陆地
{
    queue<pair<int, int>> q;     // BFS 队列
    q.push({si, sj});
    vis[si][sj] = true;

    bool survive = false;        // 这座岛是否还剩陆地

    while (!q.empty())
    {
        int x = q.front().first;
        int y = q.front().second;
        q.pop();

        bool allLand = true;     // 假设这个格子四面都是陆地

        for (int k = 0; k < 4; k++)
        {
            int nx = x + dx[k], ny = y + dy[k];

            if (nx < 1 || nx > n || ny < 1 || ny > n || g[nx][ny] == '.')
            {
                allLand = false; // 有一面靠海，这个格子会被淹
                break;
            }
        }

        if (allLand)             // 四面都是陆地，这块保留下来
            survive = true;

        for (int k = 0; k < 4; k++)   // 把四邻的陆地都加入队列
        {
            int nx = x + dx[k], ny = y + dy[k];

            if (nx < 1 || nx > n || ny < 1 || ny > n)
                continue;
            if (g[nx][ny] == '#' && !vis[nx][ny])
            {
                vis[nx][ny] = true;
                q.push({nx, ny});
            }
        }
    }

    return survive;
}

int main()
{
    cin >> n;

    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++)
            cin >> g[i][j];

    int dead = 0;                // 被完全淹没的岛的数量

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            if (g[i][j] == '#' && !vis[i][j] && !hasSurvivor(i, j))
                dead++;          // 这块陆地所在的岛会被淹
        }
    }

    cout << dead << "\n";

    return 0;
}
```

### 代码 2（DFS，用 `stack`）

```cpp
#include <bits/stdc++.h>

#define Maxn 1000                // 海域最大 1000 × 1000

using namespace std;

/*
 * 题目：一个格子上下左右都属于陆地时才算「内陆」，至少有一面靠海就会被淹。
 *       问有多少座岛会被完全淹没。
 * 思路：DFS 找出每一座岛（连通块），并在搜索过程中检查岛内有没有「四面都是陆地」的格子：
 *       有 -> 这座岛还剩陆地，不减；没有 -> 整座岛被淹，答案 +1。
 */

int n;                           // 海域边长
char g[Maxn + 5][Maxn + 5];      // 地图：'#' 陆地，'.' 海洋
bool vis[Maxn + 5][Maxn + 5];    // 是否访问过

int dx[4] = {1, -1, 0, 0};       // 四个方向
int dy[4] = {0, 0, 1, -1};

bool hasSurvivor(int si, int sj) // 从 (si,sj) 出发搜完整座岛，判断是否还有陆地
{
    stack<pair<int, int>> st;    // DFS 用的栈
    st.push({si, sj});
    vis[si][sj] = true;

    bool survive = false;        // 这座岛是否还剩陆地

    while (!st.empty())
    {
        int x = st.top().first;
        int y = st.top().second;
        st.pop();

        bool allLand = true;     // 假设这个格子四面都是陆地

        for (int k = 0; k < 4; k++)
        {
            int nx = x + dx[k], ny = y + dy[k];

            if (nx < 1 || nx > n || ny < 1 || ny > n || g[nx][ny] == '.')
            {
                allLand = false; // 有一面靠海，这个格子会被淹
                break;
            }
        }

        if (allLand)             // 四面都是陆地，这块保留下来
            survive = true;

        for (int k = 0; k < 4; k++)   // 把四邻的陆地都加入队列
        {
            int nx = x + dx[k], ny = y + dy[k];

            if (nx < 1 || nx > n || ny < 1 || ny > n)
                continue;
            if (g[nx][ny] == '#' && !vis[nx][ny])
            {
                vis[nx][ny] = true;
                st.push({nx, ny});
            }
        }
    }

    return survive;
}

int main()
{
    cin >> n;

    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= n; j++)
            cin >> g[i][j];

    int dead = 0;                // 被完全淹没的岛的数量

    for (int i = 1; i <= n; i++)
    {
        for (int j = 1; j <= n; j++)
        {
            if (g[i][j] == '#' && !vis[i][j] && !hasSurvivor(i, j))
                dead++;          // 这块陆地所在的岛会被淹
        }
    }

    cout << dead << "\n";

    return 0;
}
```

## 第 6 题 · 引水入城

### 思路

从第一行每个城市出发，向「严格更低」的相邻城市搜下去（用 STL `stack` 做 DFS），记录能到达最后一行的最小列号和最大列号。

若最后一行有城市根本到不了，直接输出 $0$ 和这些城市的个数；否则每个起点对应一段区间，问题变成「用最少的区间覆盖 $1 \sim M$」：把所有区间按左端点排序，然后贪心——每次在「左端点不超过当前需要覆盖的位置」的区间里，选右端点最远的那个。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 500                 // 地图最大 500 × 500

using namespace std;

/*
 * 题目：水从第一行（湖泊）流向最后一行（沙漠），只能流向严格更低的格子。
 *       问最后一行是否每个城市都能拿到水；能的话求最少建几个蓄水厂，不能就输出无法供水的城市数。
 * 思路：先从第一行每个城市各做一次 DFS，看能覆盖最后一行的哪一段；
 *       如果最后一行的某个城市谁也到不了，就输出 0 和它；否则把每段区间用贪心覆盖整行。
 */

int n, m;                        // 行数、列数
int h[Maxn + 5][Maxn + 5];       // 每个城市的海拔
int mark[Maxn + 5][Maxn + 5];    // 时间戳：记录这一轮 DFS 走过哪些格子
int stamp = 0;                   // 当前是第几轮 DFS

int dx[4] = {1, -1, 0, 0};       // 四个方向
int dy[4] = {0, 0, 1, -1};

int intervalL[Maxn + 5];         // 第 i 个蓄水厂能覆盖的最后一行的左端点
int intervalR[Maxn + 5];         // 右端点
bool bottomReach[Maxn + 5];      // 最后一行的第 j 个城市能不能拿到水

int main()
{
    cin >> n >> m;

    for (int i = 1; i <= n; i++)
        for (int j = 1; j <= m; j++)
            cin >> h[i][j];

    for (int start = 1; start <= m; start++)   // 第一行每座城市都试一次
    {
        stamp++;                 // 换一个新时间戳，相当于清空标记
        stack<pair<int, int>> st;
        st.push({1, start});
        mark[1][start] = stamp;

        int l = m + 1;           // 覆盖到的最左列
        int r = 0;               // 覆盖到的最右列

        while (!st.empty())
        {
            int x = st.top().first;
            int y = st.top().second;
            st.pop();

            if (x == n)          // 走到最后一行了，更新覆盖范围
            {
                bottomReach[y] = true;
                l = min(l, y);
                r = max(r, y);
            }

            for (int k = 0; k < 4; k++)
            {
                int nx = x + dx[k], ny = y + dy[k];

                if (nx < 1 || nx > n || ny < 1 || ny > m)
                    continue;
                if (mark[nx][ny] == stamp)     // 这一轮已经走过
                    continue;
                if (h[nx][ny] < h[x][y])       // 只能往更低的地方流
                {
                    mark[nx][ny] = stamp;
                    st.push({nx, ny});
                }
            }
        }

        intervalL[start] = l;
        intervalR[start] = r;
    }

    int missing = 0;             // 最后一列拿不到水的城市数

    for (int j = 1; j <= m; j++)
    {
        if (!bottomReach[j])
            missing++;
    }

    if (missing > 0)             // 有城市永远拿不到水
    {
        cout << 0 << "\n" << missing << "\n";
        return 0;
    }

    // 区间覆盖：把所有区间按左端点排序，贪心选右端点最远的
    int bestR = 0;
    int used = 0;                // 用了几个蓄水厂
    int need = 1;                // 当前需要覆盖到的列

    while (need <= m)
    {
        bestR = 0;

        for (int i = 1; i <= m; i++)
        {
            if (intervalL[i] <= need && intervalR[i] > bestR)
                bestR = intervalR[i];
        }

        need = bestR + 1;
        used++;
    }

    cout << 1 << "\n" << used << "\n";

    return 0;
}
```

## 第 7 题 · 无聊的游戏

### 思路

逐轮比较：只有 $A_i > B_i$ 才算 Alice 赢，否则（含相等）Bob 赢。最后比较胜场数，Bob 不少于 Alice 时输出 Bob（题目规定平局算 Bob 赢）。复杂度 $O(N)$。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

/*
 * 题目：N 轮比大小，Alice 比 Bob 大才算 Alice 赢，否则（含相等）Bob 赢。
 *       最后输出赢的人和他赢的轮数；两人胜场相同时算 Bob 赢。
 * 思路：直接逐轮统计两个人各赢多少，最后比一下即可。
 */

int main()
{
    int n;                       // 轮数
    cin >> n;

    ll alice = 0;                // Alice 赢的轮数
    ll bob = 0;                  // Bob 赢的轮数

    for (int i = 0; i < n; i++)
    {
        ll a, b;
        cin >> a >> b;

        if (a > b)               // 只有严格大于才算 Alice 赢
            alice++;
        else                     // 相等或更小都算 Bob 赢
            bob++;
    }

    if (alice > bob)             // Alice 严格更多才赢
        cout << "Alice " << alice << "\n";
    else
        cout << "Bob " << bob << "\n";

    return 0;
}
```

## 第 8 题 · 字母串处理

### 思路

遍历字符串，遇到元音（`a e i o u y` 及大写）直接跳过，其余字符输出一个 `.` 再加上它的小写形式。复杂度 $O(|S|)$。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

/*
 * 题目：删掉所有元音，在每个辅音前加一个 '.'，并把大写转小写。
 * 思路：逐字符扫描，遇元音跳过，其余输出 '.' + 小写字符即可。
 */

string s;                        // 输入字符串

bool isVowel(char c)             // 判断是不是元音（大小写都算）
{
    c = tolower(c);              // 先统一转小写，只比较一次

    if (c == 'a' || c == 'e' || c == 'i' || c == 'o' || c == 'u' || c == 'y')
        return true;

    return false;
}

int main()
{
    cin >> s;

    for (auto c : s)             // 逐字符处理
    {
        if (isVowel(c))          // 元音直接丢掉
            continue;

        cout << "." << (char)tolower(c);   // 辅音：点 + 小写
    }
    cout << "\n";

    return 0;
}
```

## 第 9 题 · 鱼与熊掌

### 思路

对每种物品维护一个「拥有它的人」的列表，按人编号从小到大加入，天然有序。每次查询取两个列表里较短的那个遍历，在另一个列表里二分查找是否有这个人。单次查询 $O(\min(|L_x|,|L_y|)\log N)$，$Q$ 次查询足够快。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 最多 10 万人、10 万种物品

using namespace std;

/*
 * 题目：N 个人各拥有若干种物品，Q 次查询两种物品，问有多少人同时拥有这两种。
 * 思路：对每种物品维护一个「拥有它的人」的列表（按人编号从小到大加入，天然有序）。
 *       查询时取两个列表里较短的那个遍历，在另一个里二分查找。
 */

vector<vector<int>> who;         // who[x]：拥有物品 x 的所有人（按编号升序）

int n, m;                        // 人数、物品种类数
int q;                           // 查询次数

int main()
{
    cin >> n >> m;

    who.resize(m + 1);           // 物品编号 1 ~ m

    for (int i = 1; i <= n; i++)
    {
        int k;
        cin >> k;                // 第 i 个人拥有 k 种物品

        for (int j = 0; j < k; j++)
        {
            int x;
            cin >> x;

            who[x].push_back(i); // 物品 x 多了一个拥有者 i
        }
    }

    cin >> q;

    while (q--)
    {
        int x, y;
        cin >> x >> y;

        if (who[x].size() > who[y].size())   // 让 who[x] 是较短的那个
            swap(who[x], who[y]);

        int cnt = 0;             // 同时拥有 x 和 y 的人数

        for (auto id : who[x])   // 遍历较短列表
        {
            if (binary_search(who[y].begin(), who[y].end(), id))   // 在另一个里二分查找
                cnt++;
        }

        cout << cnt << "\n";
    }

    return 0;
}
```

## 第 10 题 · 绝对值比大小

### 思路

输入读到文件结束为止，把数存进数组，然后自定义比较函数排序：先按绝对值从大到小，绝对值相同时按原值从小到大，最后输出。复杂度 $O(N\log N)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 最多 10 万个数

using namespace std;

typedef long long ll;

/*
 * 题目：按绝对值从大到小排序；绝对值相同时原值小的排前面。
 * 思路：直接写一个比较函数交给 sort 即可。
 */

int n = 0;                       // 实际读入了多少个数
ll a[Maxn + 5];                  // 所有数字

bool cmp(ll x, ll y)             // 自定义比较规则
{
    ll ax = llabs(x);            // 绝对值
    ll ay = llabs(y);

    if (ax != ay)                // 绝对值不同：大的排前面
        return ax > ay;

    return x < y;                // 绝对值相同：原值小的排前面
}

int main()
{
    ll v;

    while (cin >> v)             // 读到文件结束
        a[n++] = v;

    sort(a, a + n, cmp);

    for (int i = 0; i < n; i++)
    {
        if (i > 0)
            cout << " ";
        cout << a[i];
    }
    cout << "\n";

    return 0;
}
```

