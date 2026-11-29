---
search:
  exclude: true
---

# 2022 年试卷题解

<div class="lock-gate" data-password="biyousuocheng">

<strong>本页需要密码才能查看。</strong>

<input id="lock-pass" type="password" placeholder="输入访问密码" autocomplete="off" />
<button id="lock-btn" type="button">解锁</button>
<p id="lock-msg"></p>

</div>

原卷：[2022 年考题](../../final/2022.pdf)

## 难度顺序（由易到难）

| 题号 | 题目 | 算法 / 技巧 |
| :---: | --- | --- |
| 1 | 螺旋矩阵 | 方向模拟、访问标记、走满就停 |
| 4 | 输出 1-N 的全排列 | DFS 回溯、`used` 标记、天然字典序 |
| 7 | 分解质因数 | 试除法、指数统计、输出格式里的空格 |
| 2 | 化学分子质量 | 字符串扫描、括号内先累加再乘倍数 |
| 6 | 讨厌的数 | `map` 记录最右位置、每个数只删一次 |
| 3 | 购票插队问题 | 数组模拟队列、后缀加权、超阈值清空 |
| 5 | 区间最小数乘区间和的最大值 | 单调栈（STL `stack`）、前缀和、$O(n)$ |
| 8 | 解四次一元方程 | 浮点二分、`eps` 控制循环、保留 6 位小数 |

## 第 1 题 · 螺旋矩阵

### 思路

模拟「向右 → 向下 → 向左 → 向上」四个方向：每次走一步并标记访问，如果下一步越界或者已经走过，就换下一个方向。总共走 $m \times n$ 步，复杂度 $O(mn)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 10                  // 矩阵最大 10 × 10

using namespace std;

/*
 * 题目：把矩阵按顺时针螺旋的顺序输出。
 * 思路：模拟。定好「右、下、左、上」四个方向，一直往前走；
 *       如果下一步越界或者已经走过，就换下一个方向。走满 m*n 个格子就结束。
 */

int m, n;                        // 行数、列数
int a[Maxn + 5][Maxn + 5];       // 矩阵
bool vis[Maxn + 5][Maxn + 5];    // 这个格子是否已经输出过

int dx[4] = {0, 1, 0, -1};       // 四个方向：右、下、左、上
int dy[4] = {1, 0, -1, 0};

int main()
{
    cin >> m >> n;

    for (int i = 0; i < m; i++)
        for (int j = 0; j < n; j++)
            cin >> a[i][j];

    int x = 0;                   // 当前所在的行
    int y = 0;                   // 当前所在的列
    int dir = 0;                 // 当前方向（0 表示向右）
    int cnt = 0;                 // 已经输出多少个
    bool first = true;           // 控制空格

    while (cnt < m * n)          // 还有格子没输出
    {
        if (!first)
            cout << " ";
        first = false;

        cout << a[x][y];         // 输出当前格子
        vis[x][y] = true;        // 标记已输出
        cnt++;

        int nx = x + dx[dir];    // 试着往当前方向走一步
        int ny = y + dy[dir];

        if (nx < 0 || nx >= m || ny < 0 || ny >= n || vis[nx][ny])
        {
            dir = (dir + 1) % 4; // 走不了就换方向
            nx = x + dx[dir];
            ny = y + dy[dir];
        }

        x = nx;
        y = ny;
    }

    cout << "\n";

    return 0;
}
```

## 第 2 题 · 化学分子质量

### 思路

从左往右扫描字符串：遇到元素就读取紧跟的数字（没有数字就当 $1$）；遇到左括号就把括号内的质量先累加，读完右括号再乘它后面的数字。题目保证括号不嵌套，所以只需要一层累加，复杂度 $O(|s|)$。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

/*
 * 题目：算化学式的相对分子质量（只含 C、H、O，可以带括号，括号不嵌套）。
 * 思路：从左往右扫：元素后面跟数字就乘上去；
 *       遇到括号先算括号内的总质量，再乘括号后面的倍数。
 */

string s;                        // 分子式

ll weight(char c)                // 元素对应的相对原子质量
{
    if (c == 'H')
        return 1;

    if (c == 'C')
        return 12;

    return 16;
}

int main()
{
    cin >> s;

    ll total = 0;                // 总质量
    int i = 0;
    int len = (int)s.size();

    while (i < len)
    {
        if (s[i] == '(')         // 遇到括号
        {
            i++;
            ll group = 0;        // 括号内的总质量

            while (s[i] != ')')
            {
                ll w = weight(s[i]);
                i++;

                ll cnt = 0;
                while (i < len && isdigit(s[i]))
                {
                    cnt = cnt * 10 + (s[i] - '0');
                    i++;
                }

                if (cnt == 0)
                    cnt = 1;

                group += w * cnt;
            }

            i++;                 // 跳过 ')'

            ll mult = 0;         // 括号后面的倍数
            while (i < len && isdigit(s[i]))
            {
                mult = mult * 10 + (s[i] - '0');
                i++;
            }

            if (mult == 0)
                mult = 1;

            total += group * mult;
        }
        else                     // 普通元素
        {
            ll w = weight(s[i]);
            i++;

            ll cnt = 0;
            while (i < len && isdigit(s[i]))
            {
                cnt = cnt * 10 + (s[i] - '0');
                i++;
            }

            if (cnt == 0)
                cnt = 1;

            total += w * cnt;
        }
    }

    cout << total << "\n";

    return 0;
}
```

## 第 3 题 · 购票插队问题

### 思路

用数组模拟队伍，每个人记录「编号、怒气值、是否插队进来」。插入时先找到 $x$ 的位置，插到它前面，再把它后面所有人的怒气值加 $y$；每次操作后检查总怒气是否严格大于 $M$，若是就删掉所有插队者并把怒气清零。$N \le 1000$，单次操作 $O(N)$ 足够。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 1000                // 最多 1000 次操作

using namespace std;

typedef long long ll;

/*
 * 题目：n 个人依次操作：0 表示排队到队尾；1 x y 表示插到 x 前面，
 *       并且插队位置后面所有人的怒气值加 y。怒气总和超过 M 时，
 *       所有插队的人被赶走、剩下的人怒气清零。
 * 思路：直接用 vector 模拟队伍，每次插入、加怒气、检查阈值，N ≤ 1000 完全够。
 */

struct Person
{
    int id;                      // 编号
    ll anger;                    // 怒气值
    bool inserted;               // 是不是插队进来的
};

int n;                           // 操作次数
ll M;                            // 怒气阈值
vector<Person> q;                // 当前队伍
ll sum = 0;                      // 队伍怒气总和

int main()
{
    cin >> n >> M;

    for (int t = 1; t <= n; t++)
    {
        int op;
        cin >> op;

        if (op == 0)             // 正常排队：加到队尾
        {
            q.push_back({t, 0, false});
        }
        else                     // 插队：插到 x 前面
        {
            int x;
            ll y;
            cin >> x >> y;

            int pos = 0;         // 找到 x 在队伍里的位置
            for (int k = 0; k < (int)q.size(); k++)
            {
                if (q[k].id == x)
                    pos = k;
            }

            q.insert(q.begin() + pos, {t, 0, true});   // 插到 x 前面

            for (int k = pos + 1; k < (int)q.size(); k++)   // 插队位置后面的人加怒气
            {
                q[k].anger += y;
                sum += y;
            }
        }

        if (sum > M)             // 怒气超阈值：赶走所有插队的人，怒气清零
        {
            vector<Person> keep;

            for (auto p : q)
            {
                if (!p.inserted) // 只留下正常排队的人
                {
                    p.anger = 0;
                    keep.push_back(p);
                }
            }

            q = keep;
            sum = 0;
        }
    }

    for (int k = 0; k < (int)q.size(); k++)   // 输出最终队伍
    {
        if (k > 0)
            cout << " ";
        cout << q[k].id;
    }
    cout << "\n";

    cout << sum << "\n";         // 输出最终怒气总和

    return 0;
}
```

## 第 4 题 · 输出 1-N 的全排列

### 思路

从第 $0$ 位开始 DFS，每次按 $1$ 到 $N$ 的顺序尝试没用过的数字，用 `used` 数组标记。因为按数值从小到大枚举，输出顺序天然就是字典序。复杂度 $O(N \times N!)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 10                  // n ≤ 9

using namespace std;

/*
 * 题目：按字典序输出 1 ~ n 的所有全排列。
 * 思路：DFS 逐位填数，每次从小到大试没用过的数字，
 *       这样天然就是字典序；填满 n 位就输出一组。
 */

int n;                           // 排列长度
int a[Maxn + 5];                 // 当前正在构造的排列
bool used[Maxn + 5];             // used[x]：数字 x 是否已经用过

void dfs(int dep)                // 正在填第 dep 位
{
    if (dep == n)                // 填满了，输出一组
    {
        for (int i = 0; i < n; i++)
        {
            if (i > 0)
                cout << " ";
            cout << a[i];
        }
        cout << "\n";
        return;
    }

    for (int v = 1; v <= n; v++) // 从小到大试每个数
    {
        if (used[v])             // 用过了就跳过
            continue;

        used[v] = true;          // 标记用过
        a[dep] = v;              // 填进当前位
        dfs(dep + 1);            // 继续填下一位
        used[v] = false;         // 回溯：撤销标记
    }
}

int main()
{
    cin >> n;
    dfs(0);

    return 0;
}
```

## 第 5 题 · 区间最小数乘区间和的最大值

### 思路

对每个位置 $i$，用单调栈（STL 的 `stack`）求出「以 $a_i$ 为最小值的最长区间」$[L, R]$：左边找第一个严格更小的、右边找第一个小于等于的（这样区间不重复）。区间和用前缀和 $O(1)$ 求出，再乘 $a_i$ 更新答案。总复杂度 $O(n)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 最多 10 万个数

using namespace std;

typedef long long ll;

/*
 * 题目：对每个非空连续区间，求「区间最小值 × 区间和」的最大值。
 * 思路：反过来想——枚举「谁是区间里的最小值」，再用单调栈求出
 *       以 a[i] 为最小值时能往左右扩到哪（[L, R]），区间和用前缀和 O(1) 算。
 */

int n;                           // 数组长度
ll a[Maxn + 5];                  // 原数组
ll pre[Maxn + 5];                // 前缀和
int L[Maxn + 5];                 // L[i]：以 a[i] 为最小值时，左边界
int R[Maxn + 5];                 // R[i]：右边界

int main()
{
    cin >> n;

    for (int i = 1; i <= n; i++)
    {
        cin >> a[i];
        pre[i] = pre[i - 1] + a[i];   // 前缀和
    }

    stack<int> st;               // 单调栈，存下标

    for (int i = 1; i <= n; i++) // 左边第一个严格更小的位置
    {
        while (!st.empty() && a[st.top()] >= a[i])
            st.pop();

        if (st.empty())
            L[i] = 1;
        else
            L[i] = st.top() + 1;

        st.push(i);
    }

    while (!st.empty())          // 清空栈，准备算右边
        st.pop();

    for (int i = n; i >= 1; i--) // 右边第一个小于等于的位置（这样区间不重复）
    {
        while (!st.empty() && a[st.top()] > a[i])
            st.pop();

        if (st.empty())
            R[i] = n;
        else
            R[i] = st.top() - 1;

        st.push(i);
    }

    ll ans = 0;

    for (int i = 1; i <= n; i++)
    {
        ll sum = pre[R[i]] - pre[L[i] - 1];   // 区间和
        ans = max(ans, a[i] * sum);           // 区间最小值 × 区间和
    }

    cout << ans << "\n";

    return 0;
}
```

## 第 6 题 · 讨厌的数

### 思路

先记录数组 A 中每个数最靠右出现的位置；然后对 B 里出现过的每个不同数字只处理一次：删掉它在 A 中最右的那次出现。最后按原顺序输出没被删的元素。用 `map` 存「值 → 最右位置」，复杂度 $O((n+m)\log n)$。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 100000              // 最多 10 万个数

using namespace std;

typedef long long ll;

/*
 * 题目：给定数组 A、B，把 A 中「出现在 B 里」的数删掉：
 *       同一个数最多删一次，而且删的是它在 A 中最靠右的那一次出现。
 * 思路：先记下 A 中每个数最右的位置；再对 B 里每个不同的数删一次最右位置；
 *       最后按原顺序输出没被删的元素。
 */

int n, m;                        // A 的长度、B 的长度
ll a[Maxn + 5];                  // 数组 A
ll b[Maxn + 5];                  // 数组 B
bool removed[Maxn + 5];          // removed[i]：A[i] 是否被删掉

int main()
{
    cin >> n >> m;

    for (int i = 1; i <= n; i++)
        cin >> a[i];

    for (int i = 1; i <= m; i++)
        cin >> b[i];

    map<ll, int> lastPos;        // 每个数在 A 中最右的位置

    for (int i = 1; i <= n; i++)
        lastPos[a[i]] = i;

    for (int i = 1; i <= m; i++)
    {
        auto it = lastPos.find(b[i]);

        if (it == lastPos.end()) // A 里没有这个数
            continue;

        if (it->second == -1)    // 这个数已经处理过了
            continue;

        removed[it->second] = true;   // 删掉最右的那次出现
        it->second = -1;              // 标记为已处理
    }

    bool first = true;           // 控制空格
    bool empty = true;           // 是不是一个都没剩

    for (int i = 1; i <= n; i++)
    {
        if (removed[i])
            continue;

        if (!first)
            cout << " ";

        first = false;
        empty = false;
        cout << a[i];
    }

    if (empty)
        cout << "EMPTY";

    cout << "\n";

    return 0;
}
```

## 第 7 题 · 分解质因数

### 思路

从 $2$ 开始试除到 $\sqrt{N}$：能整除就统计这个质因数的指数，按 `p ^ cnt` 输出（指数为 $1$ 时只输出 `p`）；试除结束后如果 $N > 1$，说明剩下的部分本身就是质数。注意输出里 `^` 和 `*` 两边各有一个空格。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

/*
 * 题目：把 n 分解质因数，输出成 2 ^ 2 * 3 ^ 2 这种带空格的形式。
 * 思路：从 2 试除到 √n，能整除就统计指数；最后剩下的 n > 1 本身就是质数。
 *       注意输出格式：^ 和 * 两边各有一个空格，指数为 1 时不写。
 */

ll n;                            // 要分解的数

int main()
{
    cin >> n;

    bool first = true;           // 是不是第一个质因数

    for (ll p = 2; p * p <= n; p++)
    {
        if (n % p != 0)          // 除不尽，换下一个
            continue;

        int cnt = 0;             // 这个质因数的指数

        while (n % p == 0)
        {
            n /= p;
            cnt++;
        }

        if (!first)
            cout << " * ";

        first = false;
        cout << p;

        if (cnt > 1)
            cout << " ^ " << cnt;
    }

    if (n > 1)                   // 剩下的大于 1，是一个质数
    {
        if (!first)
            cout << " * ";

        cout << n;
    }

    cout << "\n";

    return 0;
}
```

## 第 8 题 · 解四次一元方程

### 思路

题目保证函数在 $[L, R]$ 上严格单调且有唯一解，所以直接二分：每次取中点，看 $f(L)$ 与 $f(\text{mid})$ 是否异号，异号说明根在左半边，否则在右半边。循环条件写成 `while (R - L > eps)`（`eps = 1e-7`），比固定迭代次数更直接，也更容易根据精度调整。

### 代码

```cpp
#include <bits/stdc++.h>

#define eps 1e-7                 // 二分精度

using namespace std;

/*
 * 题目：求四次方程 a x^4 + b x^3 + c x^2 + d x + e = k 在 [L, R] 内的唯一实根，保留 6 位小数。
 * 思路：题目保证函数在 [L, R] 上严格单调，所以直接二分：
 *       每次判断根在中点左边还是右边，区间不断缩小到长度小于 eps。
 */

double a, b, c, d, e, k, L, R;   // 系数和区间端点

double f(double x)               // 把 x 代入方程
{
    return a * x * x * x * x + b * x * x * x + c * x * x + d * x + e - k;
}

int main()
{
    cin >> a >> b >> c >> d >> e >> k >> L >> R;

    double fl = f(L);            // 左端点的函数值

    while (R - L > eps)          // 区间还没缩到足够小
    {
        double mid = (L + R) / 2;
        double fm = f(mid);

        if (fl * fm <= 0)        // 异号：根在左半边
            R = mid;
        else                     // 同号：根在右半边
        {
            L = mid;
            fl = fm;
        }
    }

    printf("%.6f\n", (L + R) / 2);

    return 0;
}
```

