---
search:
  exclude: true
---

# 2023 年试卷题解

<div class="lock-gate" data-password="chenzhuoyingzhan">

<strong>本页需要密码才能查看。</strong>

<input id="lock-pass" type="password" placeholder="输入访问密码" autocomplete="off" />
<button id="lock-btn" type="button">解锁</button>
<p id="lock-msg"></p>

</div>

原卷：[2023 年考题](../../final/2023.pdf)

## 难度顺序（由易到难）

| 题号 | 题目 | 算法 / 技巧 |
| :---: | --- | --- |
| 1 | 敲笨钟 | 字符串切分、判断 `ong` 结尾、替换最后三个拼音 |
| 8 | 幸运 ID | 贪心、每个数位的最大贡献、排序后取前面的 |
| 3 | 求化学式分子量 | 字符串扫描、括号内先累加再乘倍数 |
| 2 | 求解四次一元方程 | 浮点二分、`eps` 控制循环、保留 6 位小数 |
| 6 | 月饼 | 结构体排序、按单价贪心、部分出售 |
| 7 | 质因数分解 | 试除法、多组数据读到文件结束、输出格式 |
| 5 | 小明打字 | 双端队列 `deque` 模拟光标、插入/替换模式、退格 |
| 4 | 王子与公主 | 结论题、比较 $a$ 与 $b+c$、最少提问 $2(b+c)+1$ |

## 第 1 题 · 敲笨钟

### 思路

把每句话按逗号拆成上下两半，去掉句末的句号；分别取两半最后一个拼音，判断是否都以 `ong` 结尾。都满足就把下半句最后三个拼音替换成 `qiao ben zhong`，否则输出 `Skipped`。按空格切词即可，复杂度 $O(|S|)$。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

/*
 * 题目：每行是一句诗，判断上下半句的最后一个拼音是否都以 ong 结尾；
 *       是就把下半句最后三个字换成 qiao ben zhong，否则输出 Skipped。
 * 思路：按逗号把句子拆成两半，按空格拆成拼音，分别看最后一个拼音的结尾即可。
 */

string line;                     // 当前这一行诗

bool endsWithOng(string w)       // 判断一个拼音是否以 ong 结尾
{
    if (w.size() < 3)            // 太短，肯定不是
        return false;

    return w.substr(w.size() - 3) == "ong";
}

vector<string> split(string s)   // 按空格切词
{
    vector<string> res;
    string cur;

    for (auto ch : s)
    {
        if (ch == ' ')           // 遇到空格就收一个词
        {
            if (!cur.empty())
            {
                res.push_back(cur);
                cur.clear();
            }
        }
        else                     // 否则继续拼
        {
            cur += ch;
        }
    }

    if (!cur.empty())
        res.push_back(cur);

    return res;
}

int main()
{
    int n;                       // 诗的数量
    cin >> n;
    cin.ignore();                // 吃掉第一行末尾的换行，后面 getline 才不会读到空行

    while (n--)
    {
        getline(cin, line);

        if (!line.empty() && line.back() == '.')   // 去掉句末的句号
            line.pop_back();

        int comma = line.find(',');                // 找到逗号的位置

        string firstPart = line.substr(0, comma);          // 上半句
        string secondPart = line.substr(comma + 1);        // 下半句（开头有个空格，切词时会自动忽略）

        vector<string> fw = split(firstPart);
        vector<string> sw = split(secondPart);

        if (endsWithOng(fw.back()) && endsWithOng(sw.back()))   // 两个尾字都押 ong
        {
            cout << firstPart << ",";

            int keep = (int)sw.size() - 3;    // 下半句保留前 keep 个拼音

            for (int i = 0; i < keep; i++)
                cout << " " << sw[i];

            cout << " qiao ben zhong.\n";
        }
        else
        {
            cout << "Skipped\n";
        }
    }

    return 0;
}
```

## 第 2 题 · 求解四次一元方程

### 思路

函数在 $[L, R]$ 上严格单调且有唯一解，直接二分：每次取中点，判断根在哪一半。循环条件用 `while (R - L > eps)`（`eps = 1e-7`），收敛后输出中点，保留 6 位小数。

### 代码

```cpp
#include <bits/stdc++.h>

#define eps 1e-7                 // 二分精度

using namespace std;

/*
 * 题目：求四次方程 a x^4 + b x^3 + c x^2 + d x + e = k 在 [L, R] 内的唯一实根，保留 6 位小数。
 * 思路：题目保证函数在 [L, R] 上严格单调，所以直接二分：
 *       每次看根在中点的左边还是右边，区间不断缩小，直到长度小于 eps。
 */

double a, b, c, d, e, k, L, R;   // 方程系数和区间端点

double f(double x)               // 把 x 带进方程，返回等号左边的差
{
    return a * x * x * x * x + b * x * x * x + c * x * x + d * x + e - k;
}

int main()
{
    cin >> a >> b >> c >> d >> e >> k >> L >> R;

    double fl = f(L);            // 区间左端点的函数值

    while (R - L > eps)          // 区间还比较宽就继续二分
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

    printf("%.6f\n", (L + R) / 2);   // 输出中点，保留 6 位小数

    return 0;
}
```

## 第 3 题 · 求化学式分子量

### 思路

和 2022 年第 2 题同一套处理：扫描字符串，元素后跟数字就乘上去；遇到括号先算括号内的质量，再乘括号后的数字。括号不嵌套，扫一遍即可。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

/*
 * 题目：算化学式（只含 C、H、O，可以有括号）的相对分子质量。
 * 思路：从左往右扫：遇到元素就读它后面的数字（没有就是一），
 *       遇到左括号就先算括号内的总质量，读完右括号再乘括号后面的数字。
 *       题目保证括号不嵌套，所以一层就够。
 */

string s;                        // 分子式

ll weight(char c)                // 元素对应的相对原子质量
{
    if (c == 'H')
        return 1;

    if (c == 'C')
        return 12;

    return 16;                   // 只剩 O
}

int main()
{
    cin >> s;

    ll total = 0;                // 总质量
    int i = 0;                   // 当前扫描到的位置
    int len = (int)s.size();

    while (i < len)
    {
        if (s[i] == '(')         // 遇到括号：先算整组的质量
        {
            i++;
            ll group = 0;

            while (s[i] != ')')  // 逐个元素累加
            {
                ll w = weight(s[i]);
                i++;

                ll cnt = 0;      // 读后面的数字
                while (i < len && isdigit(s[i]))
                {
                    cnt = cnt * 10 + (s[i] - '0');
                    i++;
                }

                if (cnt == 0)    // 没有数字就是 1 个
                    cnt = 1;

                group += w * cnt;
            }

            i++;                 // 跳过 ')'

            ll mult = 0;         // 读括号后面的倍数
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

## 第 4 题 · 王子与公主

### 思路

结论题：若说真话的人数 $a$ 不超过「反对 + 中立」的人数 $b + c$，无论怎么问都无法保证确定公主的位置，输出 `NO`；否则靠多数票可以确定，最少要问 $2(b+c)+1$ 次——先把 $b+c$ 个不可靠的回答排除掉，再多问一次拿到可靠答案。特别地，当 $a = 1$ 且 $b = c = 0$ 时只有公主一人，不需要提问，输出 $0$。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

/*
 * 题目：a 个支持者（说真话，公主也是）、b 个反对者（说假话）、c 个中立者（随便说）。
 *       问最坏情况下最少问几次能确定公主在哪个房间；不可能则输出 NO。
 * 思路：这是一道结论题。如果支持者不比「反对 + 中立」多，就永远无法确定；
 *       否则最少要问 2(b+c)+1 次（先把不可靠的人排除掉，再多问一次拿可靠答案）。
 *       特别地，a=1 且 b=c=0 时只有公主一人，一次都不用问。
 */

int main()
{
    ll a, b, c;                  // 支持者、反对者、中立者
    cin >> a >> b >> c;

    if (a <= b + c)              // 说真话的人不够多，无法保证
    {
        cout << "NO\n";
        return 0;
    }

    cout << "YES\n";

    if (a == 1 && b == 0 && c == 0)   // 只有公主一个人
        cout << 0 << "\n";
    else
        cout << 2 * (b + c) + 1 << "\n";

    return 0;
}
```

## 第 5 题 · 小明打字

### 思路

用两个双端队列（STL `deque`）模拟光标：`left` 存光标前的字符，`right` 存光标后的字符，`right` 的第一个就是光标处的字符。Home/End 把一侧整体搬到另一侧；左右移动各搬一个；插入模式往 `left` 末尾加字符，替换模式改 `right` 的第一个字符再把它移到 `left`；退格删掉 `left` 末尾。每个按键 $O(1)$，总复杂度 $O(|S|)$。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

/*
 * 题目：模拟 Word 编辑（光标移动、插入/替换模式、退格），输出最终文档内容。
 * 思路：用两个双端队列把光标「夹」出来：
 *       left 存光标前面的字符，right 存光标后面的字符（right 的第一个就是光标所在位置）。
 *       Home/End 把一侧整体搬到另一侧，左右键各搬一个，输入字符往 left 末尾加，
 *       替换模式改 right 的第一个，退格删 left 末尾。
 */

string s;                        // 按键序列
deque<char> leftPart;            // 光标左侧的字符
deque<char> rightPart;           // 光标右侧的字符（front 就是光标处）
bool insertMode = true;          // 是否是插入模式（初始是）

int main()
{
    getline(cin, s);

    for (auto ch : s)
    {
        if (ch == '[')           // Home：光标移到最前，左边全部搬到右边
        {
            while (!leftPart.empty())
            {
                rightPart.push_front(leftPart.back());
                leftPart.pop_back();
            }
        }
        else if (ch == ']')      // End：光标移到最后，右边全部搬到左边
        {
            while (!rightPart.empty())
            {
                leftPart.push_back(rightPart.front());
                rightPart.pop_front();
            }
        }
        else if (ch == '{')      // 左移一格
        {
            if (!leftPart.empty())
            {
                rightPart.push_front(leftPart.back());
                leftPart.pop_back();
            }
        }
        else if (ch == '}')      // 右移一格
        {
            if (!rightPart.empty())
            {
                leftPart.push_back(rightPart.front());
                rightPart.pop_front();
            }
        }
        else if (ch == '-')      // 切换插入 / 替换模式
        {
            insertMode = !insertMode;
        }
        else if (ch == '=')      // 退格：删掉光标前一个字符
        {
            if (!leftPart.empty())
                leftPart.pop_back();
        }
        else                     // 普通字符
        {
            if (insertMode)      // 插入：放到光标前面
            {
                leftPart.push_back(ch);
            }
            else                 // 替换：换掉光标处的字符
            {
                if (rightPart.empty())          // 光标在末尾，只能追加
                {
                    leftPart.push_back(ch);
                }
                else
                {
                    rightPart.front() = ch;     // 改掉光标处字符
                    leftPart.push_back(rightPart.front());   // 光标右移
                    rightPart.pop_front();
                }
            }
        }
    }

    for (auto ch : leftPart)     // 左边原样输出
        cout << ch;

    for (auto ch : rightPart)    // 右边顺序输出
        cout << ch;

    cout << "\n";

    return 0;
}
```

## 第 6 题 · 月饼

### 思路

每种月饼的性价比是「总售价 ÷ 库存」，按性价比从高到低贪心：能卖完就卖完，库存不够需求量就卖一部分。排序 $O(N\log N)$，收益保留两位小数。

### 代码

```cpp
#include <bits/stdc++.h>

#define Maxn 1000                // 最多 1000 种月饼

using namespace std;

/*
 * 题目：每种月饼有库存和总售价，市场最多需要 D 万吨，
 *       可以只卖一部分，问最大总收益（保留两位小数）。
 * 思路：贪心。先算每种月饼的「单价 = 总售价 / 库存」，按单价从高到低卖；
 *       能卖完就卖完，库存不够需求量就卖一部分。
 */

struct Mooncake
{
    double stock;                // 库存量
    double price;                // 全部库存的总售价
};

int n;                           // 月饼种类数
double D;                        // 市场最大需求量
Mooncake mk[Maxn + 5];           // 所有月饼

bool cmp(Mooncake x, Mooncake y) // 按单价从高到低排序
{
    return x.price / x.stock > y.price / y.stock;
}

int main()
{
    cin >> n >> D;

    for (int i = 0; i < n; i++)
        cin >> mk[i].stock;

    for (int i = 0; i < n; i++)
        cin >> mk[i].price;

    sort(mk, mk + n, cmp);       // 单价高的先卖

    double profit = 0;           // 总收益

    for (int i = 0; i < n; i++)
    {
        if (D <= 0)              // 需求已经卖够了
            break;

        if (mk[i].stock <= D)    // 这种月饼能全部卖完
        {
            profit += mk[i].price;
            D -= mk[i].stock;
        }
        else                     // 只卖需求量那么多
        {
            profit += mk[i].price / mk[i].stock * D;
            D = 0;
        }
    }

    printf("%.2f\n", profit);

    return 0;
}
```

## 第 7 题 · 质因数分解

### 思路

输入是多组数据，读到文件结束（`while (cin >> n)`）为止。每个数从 $2$ 试除到 $\sqrt{N}$，统计每个质因数的指数；最后剩下的 $N>1$ 也作为一个质因数。输出用 `2^2*3^2` 这种不带空格的格式。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

typedef long long ll;

/*
 * 题目：多组数据，每行一个整数，做质因数分解，输出成 2^2*3^2 这种形式。
 * 思路：从 2 开始试除到 √n，能整除就统计指数；最后如果 n > 1，
 *       说明剩下的本身就是质数，直接输出。
 */

string s;                        // 这一行读进来的内容（其实只用到数字部分）

int main()
{
    ll n;

    while (cin >> n)             // 读到文件结束
    {
        bool first = true;       // 是不是第一个质因数（控制 * 的输出）

        for (ll p = 2; p * p <= n; p++)
        {
            if (n % p != 0)      // 不能整除，跳过
                continue;

            int cnt = 0;         // 这个质因数的指数

            while (n % p == 0)   // 一直除，直到除不尽
            {
                n /= p;
                cnt++;
            }

            if (!first)
                cout << "*";

            cout << p;

            if (cnt > 1)         // 指数为 1 时不输出 ^1
                cout << "^" << cnt;

            first = false;
        }

        if (n > 1)               // 剩下的大于 1，本身是质数
        {
            if (!first)
                cout << "*";

            cout << n;
        }

        cout << "\n";
    }

    return 0;
}
```

## 第 8 题 · 幸运 ID

### 思路

先分别算出前三位和后三位的数字和。若相等答案是 $0$；否则把「每个位置最多能改变多少」收集起来：想让左半边变小就取该位数字本身，想让左半边变大就取 $9 - d$（右半边同理反过来）。把这些贡献从大到小排序，贪心取到补足差值为止，取的个数就是答案。

### 代码

```cpp
#include <bits/stdc++.h>

using namespace std;

/*
 * 题目：六位数字 ID，每次可以把任意一位改成 0~9，
 *       求最少改几次能让「前三位之和」等于「后三位之和」。
 * 思路：贪心。先算两边的和差；把每一位「最多能贡献多少改变量」收集起来：
 *       想让左边变小就取这一位的数字本身，想让它变大就取 9 - 数字（右边同理反过来）。
 *       从大到小排序，取够差值需要的次数即可。
 */

string s;                        // 六位 ID
int gain[10];                    // 每一位最多能贡献多少改变量
int cnt = 0;                     // 一共收集了多少个贡献

int main()
{
    cin >> s;

    int s1 = 0;                  // 前三位之和
    int s2 = 0;                  // 后三位之和

    for (int i = 0; i < 3; i++)
        s1 += s[i] - '0';

    for (int i = 3; i < 6; i++)
        s2 += s[i] - '0';

    if (s1 == s2)                // 本来就是幸运 ID
    {
        cout << 0 << "\n";
        return 0;
    }

    int diff = abs(s1 - s2);     // 还差多少

    for (int i = 0; i < 3; i++)  // 左半边：往小改最多降 d，往大改最多升 9-d
    {
        int d = s[i] - '0';

        if (s1 > s2)
            gain[cnt++] = d;
        else
            gain[cnt++] = 9 - d;
    }

    for (int i = 3; i < 6; i++)  // 右半边正好反过来
    {
        int d = s[i] - '0';

        if (s1 > s2)
            gain[cnt++] = 9 - d;
        else
            gain[cnt++] = d;
    }

    sort(gain, gain + cnt, greater<int>());   // 从大到小

    int sum = 0;                 // 已经补上的量
    int used = 0;                // 改了几次

    for (int i = 0; i < cnt; i++)
    {
        if (sum >= diff)         // 已经够了
            break;

        sum += gain[i];
        used++;
    }

    cout << used << "\n";

    return 0;
}
```

