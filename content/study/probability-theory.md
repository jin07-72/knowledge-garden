---
title: 概率论
date: 2026-10-14
updated: 2026-12-02
description: 电科格院大二韦鵾老师的概率论
tags:
  - 大学
  - 概率论
---

# 概率论：Chapter 1–8 课堂复习笔记

> **笔记概述**：面向网页发布的**概率论与数理统计课程笔记**，严格基于电子科技大学格拉斯哥学院韦鵾老师授课 PPT（配套教材 DeGroot & Schervish *Probability and Statistics*）整理。
>
> **符号约定**：$P(A)=\Pr(A)$；$S$（或 $\Omega$）为样本空间；$A^c$ 为补集；$f_X$ 表示概率函数（p.f./p.m.f.）或概率密度函数（p.d.f.，依变量类型）；$F_X$ 表示累积分布函数（c.d.f.）；$\mu=E(X)$，$\sigma^2=\operatorname{Var}(X)=D(X)$；$\Phi(x)$ 表示标准正态分布 $N(0,1)$ 的分布函数。默认所有所用条件概率的条件事件有正概率。
>
> **整理原则**：所有核心概念与公式在**首次出现时均给出完整数学推导**；课件例题均给出题意转述、解题思路与详细步骤。部分 Chapter 3 课件中因 OLE 公式对象未能在文档转换中显示的例题，已按原教材对应编号还原并在题旁注明，未凭空编造数据。
>
> **插图与路径约定**：本笔记所有结构图、概率示意图与分布图像均依据课件重新绘制并核验文字，统一存放于 `../_assets/probability-theory/` 目录，采用 `![图注](<../_assets/probability-theory/文件名.png>)` 相对路径引用；发布到网页或迁移文件时须保留 `_assets/probability-theory/` 文件夹。

### 学习目录（依课件章号）

| 模块 | 章节 | 对应课件 | 进度 |
| --- | --- | --- | --- |
| 概率基础 | 第 1 章：概率引论与组合计数 | `Chapter 1-周一3-4节.pptx` | 已整理 |
| 条件概率 | 第 2 章：条件概率、全概率、贝叶斯与独立性 | `Chapter 2.pptx` | 已整理 |
| 随机变量 | 第 3 章：随机变量、常见分布、多元分布与卷积 | `Chapter 3.pptx` | 已整理 |
| 数字特征 | 第 4 章：期望、方差、矩母函数、协方差与相关系数 | `P&S-Chapter-4.ppt` | 已整理 |
| 特殊分布专题 | 第 5 章：独立正态随机变量的线性组合 | `P&S-Chapter-5.ppt` | 已整理 |
| 极限定理 | 第 6 章：大数定律与中心极限定理 | `P&S-Chapter-6.ppt` | 已整理 |
| 参数估计 | 第 7 章：点估计（贝叶斯、矩估计、MLE）与优良性准则 | `P&S-Chapter-7&8(上/下).ppt` | 已整理 |
| 抽样分布与区间估计 | 第 8 章：四大抽样分布、置信区间与枢轴变量 | `P&S-Chapter-7&8(下).ppt` | 已整理 |
| 假设检验 | 第 9 章：假设检验的基本概念、功效函数、$p$-value、$t$ 检验与 $F$ 检验 | `P&S-Chapter-9.ppt` | 已整理 |

**全书知识脉络**：随机事件与条件概率 → 用随机变量与分布刻画随机性 → 用期望/方差/协方差提炼数字特征 → 大样本下的极限规律（LLN / CLT）→ 由样本反推总体参数（点估计 + 抽样分布 + 置信区间）→ 利用样本证据对总体参数假设做出统计决策（假设检验）。

---

## 第 1 章：概率引论与组合计数（Introduction to Probability）

> **课件主线**：概率发展史与三种解释 → 随机试验、样本空间与集合运算 → 概率公理化定义与派生性质（容斥、Bonferroni 不等式）→ 有限样本空间与古典概型 → 组合计数（乘法原理、排列、组合、多项式系数与生日悖论）。

### 1.1–1.2 概率发展史与三种解释

1. **历史脉络**：公元前 3500–2000 年古埃及的博弈游戏萌芽 → 1500–1700 年帕斯卡（Pascal）与费马（Fermat）关于“赌金分配问题”的通信奠定概率论基础 → 1700 年至今发展为公理化的现代概率论与数理统计体系。
2. **概率的三种解释（Interpretations of Probability）**：
   - **频率解释（Frequency Interpretation）**：在相同条件下大量重复试验时，事件 $A$ 发生的相对频率趋近于稳定值 $\Pr(A)$；
   - **古典等可能解释（Classical Interpretation）**：若试验只有有限个对称、等可能的基本结果，则 $\Pr(A)=\dfrac{\text{有利结果数}}{\text{总结果数}}$；
   - **主观解释（Subjective Interpretation）**：反映决策者在现有信息下对某一次性事件发生可能性的信念程度（degree of belief）。
3. **核心原则**：**概率论的数学理论本身不依赖具体解释（The Theory of Probability Does Not Depend On Interpretation）**——无论采用哪种解释赋予初始概率，后续全部运算与定理均严格由公理推出。

### 1.3–1.4 随机试验、样本空间与集合论基础

#### 1. 随机试验与样本空间（Experiments & Sample Space）

一个**随机试验（Experiment）**具备三个特征：① 单次结果不可预先确定；② 所有可能结果可以事先明确列举或描述；③ 在相似条件下可重复进行。所有可能结果的集合称为**样本空间（Sample Space）**，记作 $S$，按规模分为三类：

- **有限样本空间（Finite）**：如掷一枚骰子 $S=\{1,2,3,4,5,6\}$；
- **可列无限样本空间（Countably Infinite）**：可与正整数一一对应，如某高速公路年内事故次数 $S=\{1,2,3,\dots\}$（Example 1.4.4）；
- **不可列无限样本空间（Uncountable）**：包含连续区间或区域，如某城市每日用水量 $x$（千加仑）与用电量 $y$（百万千瓦时）的联合需求 $S=\{(x,y):4\le x\le 200,\ 1\le y\le 150\}$（Example 1.4.5）。

#### 2. 事件与集合运算（Events & Set Operations）

样本空间 $S$ 的子集称为**事件（Event）**。严格来说，能被赋予概率的事件族须满足三条封闭条件：① $S$ 是事件；② 若 $A$ 是事件，则补集 $A^c$ 也是事件；③ 若 $A_1,A_2,\dots$ 是事件列，则其可列并 $\bigcup_{i=1}^\infty A_i$ 也是事件（由德摩根律立即可推可列交也封闭）。

- **基本关系与运算**：包含 $A\subset B$、空集 $\varnothing$、补集 $A^c=\{s\in S:s\notin A\}$、并集 $A\cup B$、交集 $A\cap B$、互斥（不相交，Disjoint）$A\cap B=\varnothing$、差集 $A-B=A\cap B^c=A-(A\cap B)$。
- **集合划分定理（Theorem 1.4.11）推导**：任取样本空间中的两个事件 $A,B$，因 $S=B\cup B^c$ 且 $B\cap B^c=\varnothing$，由分配律直接将 $A$ 拆成两个互斥部分：

$$
A = A\cap S = A\cap(B\cup B^c) = \boxed{(A\cap B)\cup(A\cap B^c)},\qquad (A\cap B)\cap(A\cap B^c)=\varnothing.
$$

同理，将 $A\cup B$ 写成 $B$ 与“仅在 $A$ 中不在 $B$ 中”的互斥并：

$$
A\cup B = B\cup\big[(A\cap B)\cup(A\cap B^c)\big] = \boxed{B\cup(A\cap B^c)},\qquad B\cap(A\cap B^c)=\varnothing.
$$

这一互斥分解是下一节推导**容斥公式**的直接桥梁。类似地，三个事件 $A_1,A_2,A_3$ 将样本空间 $S$ 划分为 $2^3=8$ 个两两互斥的基本区域。

![集合基本运算与事件划分韦恩图](<../_assets/probability-theory/ch1-venn-diagram.png>)

- **常用集合运算律**：
  - 交换律与结合律：$A\cup B=B\cup A$，$A\cap B=B\cap A$；
  - 分配律：$A\cap(B\cup C)=(A\cap B)\cup(A\cap C)$，$A\cup(B\cap C)=(A\cup B)\cap(A\cup C)$；
  - **德摩根律（De Morgan's Laws）**：$\boxed{\left(\bigcup_i A_i\right)^c=\bigcap_i A_i^c}$，$\boxed{\left(\bigcap_i A_i\right)^c=\bigcup_i A_i^c}$。

### 1.5 概率的公理化定义与派生性质

#### 1. 概率的三条公理（Axioms of Probability）

对样本空间 $S$ 上的事件族，函数 $\Pr(\cdot)$ 称为概率分布（Probability Distribution），当且仅当满足：

1. **公理 1（非负性）**：对任意事件 $A$，$\Pr(A)\ge 0$；
2. **公理 2（规范性）**：$\Pr(S)=1$；
3. **公理 3（可列可加性）**：对任意两两互斥的事件列 $A_1,A_2,\dots$（即 $i\neq j\Rightarrow A_i\cap A_j=\varnothing$），

$$
\boxed{\Pr\!\left(\bigcup_{i=1}^\infty A_i\right)=\sum_{i=1}^\infty \Pr(A_i).}
$$

#### 2. 由三条公理逐条推导全部基本性质

1. **空集概率为 $0$**：取 $A_1=A_2=\cdots=\varnothing$（显然两两互斥且 $\bigcup_{i=1}^\infty A_i=\varnothing$），由公理 3 得 $\Pr(\varnothing)=\sum_{i=1}^\infty\Pr(\varnothing)$。结合公理 1（$\Pr(\varnothing)\ge 0$），唯一有限解为 $\boxed{\Pr(\varnothing)=0}$。
2. **有限可加性**：对两两互斥的 $A_1,\dots,A_n$，令 $A_{n+1}=A_{n+2}=\cdots=\varnothing$ 代入公理 3，由 $\Pr(\varnothing)=0$ 得 $\Pr\!\left(\bigcup_{i=1}^n A_i\right)=\sum_{i=1}^n\Pr(A_i)$。
3. **补集概率**：$S=A\cup A^c$ 且互斥，由公理 2 与有限可加性得 $1=\Pr(A)+\Pr(A^c)\implies\boxed{\Pr(A^c)=1-\Pr(A)}$。
4. **单调性与有界性**：若 $A\subset B$，则 $B=A\cup(B\cap A^c)$ 互斥，故 $\Pr(B)=\Pr(A)+\Pr(B\cap A^c)\ge\Pr(A)$（由公理 1）。特别地，由 $\varnothing\subset A\subset S$ 得 $\boxed{0\le\Pr(A)\le 1}$。
5. **差集概率**：由互斥分解 $A=(A\cap B)\cup(A\cap B^c)$ 得 $\Pr(A)=\Pr(A\cap B)+\Pr(A\cap B^c)\implies\boxed{\Pr(A\cap B^c)=\Pr(A)-\Pr(A\cap B)}$。
6. **两事件容斥公式（Addition Rule）推导**：利用互斥分解 $A\cup B=B\cup(A\cap B^c)$ 并代入差集概率：

$$
\Pr(A\cup B)=\Pr(B)+\Pr(A\cap B^c)=\boxed{\Pr(A)+\Pr(B)-\Pr(A\cap B).}
$$

7. **三事件容斥公式推导**：令 $D=A_1\cup A_2$，先对 $D\cup A_3$ 用两事件公式，再对 $D\cap A_3=(A_1\cap A_3)\cup(A_2\cap A_3)$ 再用一次两事件公式：

$$
\begin{aligned}
\Pr(A_1\cup A_2\cup A_3)
&=\Pr(A_1\cup A_2)+\Pr(A_3)-\Pr\big[(A_1\cap A_3)\cup(A_2\cap A_3)\big] \\
&=\boxed{\Pr(A_1)+\Pr(A_2)+\Pr(A_3)-\Pr(A_1\cap A_2)-\Pr(A_1\cap A_3)-\Pr(A_2\cap A_3)+\Pr(A_1\cap A_2\cap A_3).}
\end{aligned}
$$

8. **布尔不等式与 Bonferroni 不等式（Theorem 1.5.8）推导**：
   - **上界（次可加性 / Boole's Inequality）**：由 $\Pr(A\cup B)=\Pr(A)+\Pr(B)-\Pr(A\cap B)\le\Pr(A)+\Pr(B)$，对 $n$ 用数学归纳法即得：

$$
\boxed{\Pr\!\left(\bigcup_{i=1}^n A_i\right)\le\sum_{i=1}^n\Pr(A_i).}
$$

   - **下界（Bonferroni Inequality）**：将上式应用于补集 $A_1^c,\dots,A_n^c$，再结合德摩根律 $\left(\bigcap_{i=1}^n A_i\right)^c=\bigcup_{i=1}^n A_i^c$：

$$
\Pr\!\left(\bigcap_{i=1}^n A_i\right)=1-\Pr\!\left(\bigcup_{i=1}^n A_i^c\right)\ge\boxed{1-\sum_{i=1}^n\Pr(A_i^c).}
$$

   - **德摩根并集技巧**：计算“至少发生一个”时常转求补集 $\Pr\!\left(\bigcup_{i=1}^n A_i\right)=1-\Pr\!\left(\bigcap_{i=1}^n A_i^c\right)$。

#### 3. 零概率事件与不可能事件的区分（重要！）

- **$\Pr(A)=0$ 并不意味着 $A=\varnothing$（不可能发生）**；同理 **$\Pr(A)=1$ 并不意味着 $A=S$（必然发生）**。
- **几何直观（Example 1.5.4）**：在区间 $[0,1]$ 上随机掷一粒石子，恰好落在单点 $0.2$ 的概率为 $0$，但 $0.2$ 并非不可能。在 Example 1.4.5 的城市水电矩形样本空间 $S=[4,200]\times[1,150]$ 中，若按面积比例定义概率，则竖直线段 $C=\{(x,y):x=100,\ 1\le y\le 150\}$ 虽非空，但面积为 $0$，故 $\Pr(C)=0$。

![不可列连续样本空间与零概率事件示意](<../_assets/probability-theory/ch1-utilities-sample-space.png>)

#### 4. 有限样本空间与古典概型（Simple Sample Space）

若 $S=\{s_1,\dots,s_n\}$ 有限，只需为每个基本结果指定非负数 $p_i=\Pr(\{s_i\})\ge 0$ 且 $\sum_{i=1}^n p_i=1$，则任一事件 $A$ 的概率为 $\Pr(A)=\sum_{s_i\in A}p_i$。特别地，当所有 $n$ 个结果**等可能**（$p_i=1/n$）时，称为**简单样本空间 / 古典概型**：

$$
\boxed{\Pr(A)=\frac{|A|}{|S|}=\frac{\text{事件 }A\text{ 包含的基本结果数}}{\text{样本空间总结果数}}.}
$$

### 1.6 组合计数方法（Counting Methods）

在古典概型中，计算概率的核心是准确计数 $|A|$ 与 $|S|$。

#### 1. 乘法原理（Multiplication Rule，Theorem 1.7.2）

若一个实验分 $k$ 个阶段完成，第 $1$ 阶段有 $n_1$ 种结果，对第 $1$ 阶段的每种结果第 $2$ 阶段均有 $n_2$ 种结果，……，第 $k$ 阶段均有 $n_k$ 种结果，则总结果数为：

$$
\boxed{N = n_1 \cdot n_2 \cdots n_k.}
$$

#### 2. 排列与有放回抽样（Permutations & Sampling with Replacement）

从 $n$ 个不同元素中依次抽取 $k$ 个（**计较顺序**）：
- **有放回抽样（With Replacement）**：每次均有 $n$ 种选择，由乘法原理共 $\boxed{n^k}$ 种有序样本；
- **无放回抽样 / 排列（Permutations，Without Replacement，$k\le n$）**：第 $1$ 次有 $n$ 种，第 $2$ 次有 $n-1$ 种，……，第 $k$ 次有 $n-k+1$ 种，由乘法原理：

$$
\boxed{P_{n,k}=n(n-1)\cdots(n-k+1)=\frac{n!}{(n-k)!}}
$$

（约定 $0!=1$，当 $k=n$ 时全排列数 $P_{n,n}=n!$）。

#### 3. 组合与二项式系数（Combinations & Binomial Coefficients）

从 $n$ 个不同元素中不放回地抽取 $k$ 个构成**无序子集**，记个数为 $C_{n,k}$ 或 $\binom{n}{k}$。

**推导**：构造一个有序 $k$-排列可分两步：① 先选出一个含 $k$ 个元素的无序子集（$C_{n,k}$ 种）；② 将这 $k$ 个元素全排列（$k!$ 种）。由乘法原理 $C_{n,k}\cdot k!=P_{n,k}$，立即得：

$$
\boxed{C_{n,k}=\binom{n}{k}=\frac{P_{n,k}}{k!}=\frac{n!}{k!(n-k)!},\qquad 0\le k\le n.}
$$

- **对称性**：选出 $k$ 个等价于留下 $n-k$ 个，故 $\binom{n}{k}=\binom{n}{n-k}$；
- **两类元素的排列数**：将 $k$ 个相同的 $A$ 与 $n-k$ 个相同的 $B$ 排成一列，只需从 $n$ 个位置中选出 $k$ 个放 $A$，共 $\binom{n}{k}$ 种；
- **二项式定理（Binomial Theorem）组合推导**：展开 $(x+y)^n=\underbrace{(x+y)\cdots(x+y)}_{n\text{ 个因子}}$，要得到 $x^k y^{n-k}$，须从 $n$ 个括号中选出 $k$ 个取 $x$、其余取 $y$，共 $\binom{n}{k}$ 项，故

$$
\boxed{(x+y)^n=\sum_{k=0}^n\binom{n}{k}x^k y^{n-k}.}
$$

#### 4. 多项式系数（Multinomial Coefficients）

将 $n$ 个**不同**元素划分为 $k$ 个**有标号**的组，各组元素数分别为 $n_1,n_2,\dots,n_k$（满足 $n_1+\cdots+n_k=n$）。

**推导**：分步依次挑选各组元素，第 $1$ 组有 $\binom{n}{n_1}$ 种选法，第 $2$ 组从剩余 $n-n_1$ 个中选 $n_2$ 个有 $\binom{n-n_1}{n_2}$ 种，……，由乘法原理相邻阶乘逐项相消：

$$
\binom{n}{n_1}\binom{n-n_1}{n_2}\cdots\binom{n_k}{n_k}
=\frac{n!}{n_1!(n-n_1)!}\cdot\frac{(n-n_1)!}{n_2!(n-n_1-n_2)!}\cdots\frac{n_k!}{n_k!\,0!}
=\boxed{\binom{n}{n_1,n_2,\dots,n_k}=\frac{n!}{n_1!n_2!\cdots n_k!}.}
$$

同理可得**多项式定理（Multinomial Theorem）**：$(x_1+\cdots+x_k)^n=\sum_{n_1+\cdots+n_k=n}\binom{n}{n_1,\dots,n_k}x_1^{n_1}\cdots x_k^{n_k}$。该系数同时等于“$k$ 类相同物体（数量分别为 $n_1,\dots,n_k$）排成一列的不同排列数”。

#### 5. 经典应用：生日悖论（Birthday Problem，Table 1.1）

**问题**：忽略闰年并假设一年 $365$ 天出生等可能，房间里有 $k$ 个人，求**至少有两人生日相同**的概率 $p(k)$。

**推导（补集法）**：$k$ 人所有可能的生日组合数为 $365^k$；“$k$ 人生日互不相同”的组合数为排列数 $P_{365,k}=\frac{365!}{(365-k)!}$。取补集即得：

$$
\boxed{p(k)=1-\frac{P_{365,k}}{365^k}=1-\prod_{i=0}^{k-1}\left(1-\frac{i}{365}\right),\qquad (k\le 365).}
$$

| 人数 $k$ | $5$ | $10$ | $15$ | $20$ | $22$ | **$23$** | $25$ | $30$ | $40$ | **$50$** | **$60$** |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 同生日概率 $p(k)$ | $0.027$ | $0.117$ | $0.253$ | $0.411$ | $0.476$ | **$0.507$** | $0.569$ | $0.706$ | $0.891$ | **$0.970$** | **$0.994$** |

只需 $k=23$ 人，至少两人同生日的概率即超过 $50\%$；$k=50$ 人时已高达 $97.0\%$——因为配对数量是 $\binom{k}{2}=k(k-1)/2$ 呈二次增长，而非线性增长。

![生日悖论：至少两人同生日的概率随人数变化](<../_assets/probability-theory/ch1-birthday-problem.png>)

### 第 1 章典型例题与详细解释

#### 例题 1-1：均匀骰子与灌铅骰子（Example 1.5.1 & 1.5.2）

**题目**：
1. 掷一枚均匀骰子，$S=\{1,2,3,4,5,6\}$，求出现偶数的概率；
2. 掷一枚灌铅骰子（loaded die），$6$ 点出现的概率是其余各点（$1\sim 5$ 等可能）的两倍，求各点概率及出现偶数的概率。

**解答**：
1. 均匀骰子每点概率为 $1/6$，偶数事件 $E=\{2,4,6\}$，$\Pr(E)=\frac{3}{6}=\boxed{\frac{1}{2}}$；
2. 设 $p_1=\dots=p_5=p$，则 $p_6=2p$。由归一化 $5p+2p=7p=1\implies p=\frac{1}{7}$，故 $p_1=\dots=p_5=\frac{1}{7},\ p_6=\frac{2}{7}$。偶数概率 $\Pr(\{2,4,6\})=\frac{1}{7}+\frac{1}{7}+\frac{2}{7}=\boxed{\frac{4}{7}}$。

#### 例题 1-2：细菌与病毒感染诊断（Example 1.5.3，两事件容斥）

**题目**：某患者必患细菌感染 $B$ 或病毒感染 $V$ 之一（或两者皆患），即 $\Pr(B\cup V)=1$。已知 $\Pr(B)=0.7$，$\Pr(V)=0.4$，求同时患两种感染的概率 $\Pr(B\cap V)$。

**解答**：直接套用两事件容斥公式：

$$
\Pr(B\cap V)=\Pr(B)+\Pr(V)-\Pr(B\cup V)=0.7+0.4-1=\boxed{0.1}.
$$

#### 例题 1-3：200 名学生选课统计（Example 1.10.1，三事件容斥）

**题目**：某校 $200$ 名学生中，选修数学（$A_1$）$137$ 人、历史（$A_2$）$50$ 人、音乐（$A_3$）$124$ 人；同时选数学与历史 $33$ 人、历史与音乐 $29$ 人、数学与音乐 $92$ 人；三门皆选 $18$ 人。随机抽一名学生，求至少选修其中一门的概率。

**解答**：按三事件容斥公式将频数相加减后除以总人数 $200$：

$$
\Pr(A_1\cup A_2\cup A_3)=\frac{137+50+124-33-29-92+18}{200}=\frac{175}{200}=\boxed{\frac{7}{8}=0.875}.
$$

#### 例题 1-4：按长度加权的纤维抽取（Example 1.6.2）

**题目**：盒中有 $5$ 根纤维，长度分别为 $1,2,3,4,5$ 英寸。随机抽取一根，抽到长度为 $i$ 的概率与长度成正比（$p_i=\alpha i$）。求抽到长度不超过 $3$ 英寸纤维的概率。

**解答**：由 $\sum_{i=1}^5 \alpha i = \alpha(1+2+3+4+5)=15\alpha=1\implies \alpha=\frac{1}{15}$。长度 $\le 3$ 的事件为 $\{1,2,3\}$，概率为：

$$
\Pr(\{1,2,3\})=\frac{1+2+3}{15}=\frac{6}{15}=\boxed{\frac{2}{5}}.
$$

#### 例题 1-5：三枚硬币与两颗骰子（Example 1.6.3 & 1.6.5）

1. **三枚均匀硬币（Example 1.6.3）**：样本空间共 $2^3=8$ 个等可能结果（如 $HHH,HHT,\dots,TTT$）。恰好出现 $2$ 次正面的结果为 $\{HHT,HTH,THH\}$ 共 $3$ 个，故概率为 $\boxed{3/8}$。
2. **两颗均匀骰子（Example 1.6.5）**：有序点对 $(i,j)$ 共 $6\times 6=36$ 个等可能结果。点数和为 $2$ 仅有 $(1,1)$，故 $P_2=\boxed{1/36}$；点数和为 $3$ 有 $(1,2),(2,1)$，故 $P_3=\boxed{2/36=1/18}$。

#### 例题 1-6：乘法原理与有放回计数（Example 1.7.1, 1.7.4 & 1.7.5）

1. **路线选择（Example 1.7.1）**：A 到 B 有 $3$ 条路，B 到 C 有 $5$ 条路，A 经 B 到 C 共 $3\times 5=\boxed{15}$ 条路线。
2. **六枚硬币（Example 1.7.4）**：每枚 $2$ 种结果，共 $2^6=\boxed{64}$ 种有序结果。
3. **转盘密码锁（Example 1.7.5）**：表盘 $40$ 个数字，需依次输入 $3$ 个数字（允许重复），共 $40^3=\boxed{64{,}000}$ 种组合。

#### 例题 1-7：排列与不放回抽样（Example 1.7.8, 1.7.9 & 1.7.11）

1. **选举职位（Example 1.7.8）**：$25$ 名成员选主席与秘书（职位不同，有序且不可兼任），共 $P_{25,2}=25\times 24=\boxed{600}$ 种。
2. **书架排列（Example 1.7.9）**：$6$ 本不同书排成一列，共 $P_{6,6}=6!=\boxed{720}$ 种。
3. **放回抽 $k$ 球互不相同（Example 1.7.11）**：从 $n$ 个编号球中有放回抽 $k$ 次，总有序样本数 $n^k$；若要求 $k$ 个球互不相同，则等价于无放回有序抽样，共 $P_{n,k}$ 种（当 $k>n$ 时不可能，为 $0$），故概率为：

$$
p=\begin{cases} \dfrac{P_{n,k}}{n^k}=\dfrac{n!}{(n-k)!\,n^k}, & k\le n, \\ 0, & k>n. \end{cases}
$$

#### 例题 1-8：组合与排列辨析（Example 1.8.1, 1.8.2 & 1.8.3）

1. **四元素取二（Example 1.8.1）**：从 $\{a,b,c,d\}$ 中取 $2$ 个，无序子集有 $C_{4,2}=6$ 个，有序排列有 $P_{4,2}=12$ 个（恰好差 $2!$ 倍）。
2. **选委员会 vs 分配不同职位（Example 1.8.2 & 1.8.3）**：从 $20$ 人中选 $8$ 人组成无分工委员会，用组合 $C_{20,8}=\boxed{125{,}970}$；若分配 $8$ 个互不相同的职位，则计较顺序，用排列 $P_{20,8}=\boxed{5{,}078{,}110{,}400}$。

#### 例题 1-9：十枚硬币与分层抽样（Example 1.8.7 & 1.8.8）

1. **十枚均匀硬币（Example 1.8.7）**：总结果 $2^{10}=1024$。
   - 恰好 $3$ 次正面：$\dfrac{\binom{10}{3}}{2^{10}}=\dfrac{120}{1024}\approx\boxed{0.1172}$；
   - 至多 $3$ 次正面：$\dfrac{\binom{10}{0}+\binom{10}{1}+\binom{10}{2}+\binom{10}{3}}{2^{10}}=\dfrac{1+10+45+120}{1024}=\dfrac{176}{1024}\approx\boxed{0.1719}$。
2. **男女生抽样（Example 1.8.8，超几何计数原型）**：班上有 $15$ 男 $30$ 女，随机选 $10$ 人，求恰好选到 $3$ 名男生的概率。分子为“从 $15$ 男中选 $3$ 人”乘以“从 $30$ 女中选 $7$ 人”，分母为“从 $45$ 人中任选 $10$ 人”：

$$
\Pr(A)=\frac{\binom{15}{3}\binom{30}{7}}{\binom{45}{10}}\approx\boxed{0.2904}.
$$

#### 例题 1-10：52 张扑克牌每人恰好分到 1 张 A（Example 1.8.9，双解法对比）

**题目**：将 $52$ 张牌均分给 $4$ 名玩家（每人 $13$ 张），求每人恰好分到 $1$ 张 A 的概率。

**解法一（聚焦 4 张 A 的位置，最简洁）**：只关心 $4$ 张 A 落在 $52$ 个牌位中的哪 $4$ 个位置（不计顺序），总可能数为 $\binom{52}{4}$；要使每人恰好 $1$ 张 A，需在 $4$ 名玩家各自的 $13$ 个牌位中各选 $1$ 个位置放 A，共 $13^4$ 种：

$$
\Pr(A)=\frac{13^4}{\binom{52}{4}}=\frac{28{,}561}{270{,}725}\approx\boxed{0.1055}.
$$

**解法二（全排列法）**：$52$ 张牌全排列共 $52!$ 种；有利排列分三步：把 $4$ 张 A 分配给 $4$ 名玩家（$4!$ 种）× 每张 A 在各自 $13$ 个位置中选位（$13^4$ 种）× 其余 $48$ 张牌全排列（$48!$ 种）：

$$
\Pr(A)=\frac{4!\cdot 13^4\cdot 48!}{52!}=\frac{13^4}{\binom{52}{4}}\approx\boxed{0.1055}.
$$

> **思路提炼**：古典概型中分子与分母只要采用**同一套样本空间粒度**（同有序或同无序），结果必然一致；抓住“关键少数元素”（本题的 $4$ 张 A）往往最省计算量。

#### 例题 1-11：多项式系数分组、12 颗骰子与红桃分配（Example 1.9.1, 1.9.3 & 1.9.4）

1. **三组划分（Example 1.9.1）**：将 $20$ 人分成人数为 $8,8,4$ 的三个指定小组，方法数为多项式系数 $\dfrac{20!}{8!\,8!\,4!}=\boxed{62{,}355{,}150}$。
2. **12 颗骰子各点恰好出现 2 次（Example 1.9.3）**：$12$ 颗有序骰子总结果 $6^{12}$；将 $12$ 颗骰子按点数 $1\sim 6$ 均分为 $6$ 个大小为 $2$ 的组，有利数为 $\binom{12}{2,2,2,2,2,2}=\dfrac{12!}{(2!)^6}$，故概率为：

$$
\Pr(A)=\frac{12!}{2^6\cdot 6^{12}}\approx\boxed{0.0034}.
$$

3. **52 张牌中四人分别拿 6, 4, 2, 1 张红桃（Example 1.9.4，双解法对比）**：
   - **解法一（多项式系数法）**：把 $52$ 张牌分给 $4$ 人（各 $13$ 张）总分法为 $\dfrac{52!}{(13!)^4}$；将 $13$ 张红桃按 $6,4,2,1$ 分给 $4$ 人有 $\dfrac{13!}{6!4!2!1!}$ 种，将剩余 $39$ 张非红桃按 $7,9,11,12$ 补齐给 $4$ 人有 $\dfrac{39!}{7!9!11!12!}$ 种，比值为：

$$
\Pr(A)=\frac{\frac{13!}{6!4!2!1!}\cdot\frac{39!}{7!9!11!12!}}{\frac{52!}{(13!)^4}}=\frac{13!\,39!\,(13!)^4}{6!4!2!1!\,7!9!11!12!\,52!}\approx\boxed{0.00196}.
$$

   - **解法二（聚焦 13 张红桃的位置）**：$13$ 张红桃在 $52$ 个牌位中共有 $\binom{52}{13}$ 种无序落位；要使第 $1\sim 4$ 人分别占 $6,4,2,1$ 个红桃位，只需在各自 $13$ 个位置中分别选出对应个数：

$$
\Pr(A)=\frac{\binom{13}{6}\binom{13}{4}\binom{13}{2}\binom{13}{1}}{\binom{52}{13}}\approx\boxed{0.00196}.
$$

### 第 1 章易错点、自测与课后作业

- **易错点**：把 $\Pr(A)=0$ 误认为 $A=\varnothing$（连续样本空间中单点与线段概率均为 $0$）；用古典概型时分子按无序组合算、分母却按有序排列算导致口径不一致；忽略“组是否有标号”（无标号均分时需再除以相同规模组数的阶乘）。
- **自测**：如何仅用概率三条公理推导 $\Pr(A\cup B)=\Pr(A)+\Pr(B)-\Pr(A\cap B)$ 与 Bonferroni 下界？为什么 $23$ 人同生日概率就能超过 $50\%$？
- **课件布置作业（Slide 94）**：Sect. 1.4（p.15 Ex 7, 10）、Sect. 1.5（p.21 Ex 1, 3, 8, 10）、Sect. 1.8（p.41 Ex 11）、Sect. 1.9（p.46 Ex 7）、Sect. 1.12（p.53 Ex 4, 6）。

---

## 第 2 章：条件概率（Conditional Probability）

> **课件主线**：条件概率与样本空间缩减 → 乘法法则 → 样本空间划分与全概率公式 → 贝叶斯定理与先验/后验更新 → 事件独立性与条件独立性。

### 2.1 条件概率与乘法法则

#### 1. 条件概率的定义与推导

当已知事件 $B$ 已经发生（且 $\Pr(B)>0$）时，试验的可能结果不再遍布整个样本空间 $S$，而是**缩减到集合 $B$ 内部**。事件 $A$ 在此条件下仍能发生的部分只有交集 $A\cap B$。按比例重新归一化（使新样本空间 $B$ 的总概率为 $1$），即得条件概率：

$$
\boxed{\Pr(A\mid B)=\frac{\Pr(A\cap B)}{\Pr(B)},\qquad \Pr(B)>0.}
$$

![条件概率的样本空间缩减示意图](<../_assets/probability-theory/ch2-conditional-venn.png>)

**为什么条件概率仍满足全部概率公理？** 固定 $\Pr(B)>0$，令 $Q(A)=\Pr(A\mid B)$：
1. 非负性：$Q(A)=\Pr(A\cap B)/\Pr(B)\ge 0$；
2. 规范性：$Q(S)=\Pr(S\cap B)/\Pr(B)=\Pr(B)/\Pr(B)=1$；
3. 可列可加性：若 $A_1,A_2,\dots$ 两两互斥，则 $A_i\cap B$ 两两互斥，故 $Q(\bigcup A_i)=\sum \Pr(A_i\cap B)/\Pr(B)=\sum Q(A_i)$。

由此直接得到**条件版概率性质**（给任意概率恒等式统一附加条件 $B$ 仍成立），例如：

$$
\Pr(A^c\mid B)=1-\Pr(A\mid B),\qquad \Pr(A^c\mid B\cap C)=1-\Pr(A\mid B\cap C).
$$

#### 2. 乘法法则（Multiplication Rule）

由条件概率定义移项即得两事件乘法法则：

$$
\boxed{\Pr(A\cap B)=\Pr(A\mid B)\Pr(B)=\Pr(B\mid A)\Pr(A).}
$$

**一般情形（数学归纳法推导）**：设 $A_1,\dots,A_n$ 满足 $\Pr(A_1\cap\cdots\cap A_{n-1})>0$。反复对最后一个事件拆分交集：

$$
\begin{aligned}
\Pr(A_1\cap\cdots\cap A_n)
&=\Pr(A_1\cap\cdots\cap A_{n-1})\Pr(A_n\mid A_1\cap\cdots\cap A_{n-1}) \\
&=\boxed{\Pr(A_1)\Pr(A_2\mid A_1)\Pr(A_3\mid A_1\cap A_2)\cdots \Pr(A_n\mid A_1\cap\cdots\cap A_{n-1}).}
\end{aligned}
$$

**条件版乘法法则（Theorem 2.1.3）**：在额外条件 $B$（满足 $\Pr(B)>0$ 且 $\Pr(A_1\cap\cdots\cap A_{n-1}\mid B)>0$）下：

$$
\Pr(A_1\cap\cdots\cap A_n\mid B)=\Pr(A_1\mid B)\Pr(A_2\mid A_1\cap B)\cdots\Pr(A_n\mid A_1\cap\cdots\cap A_{n-1}\cap B).
$$

#### 3. 样本空间划分与全概率公式（Partitions & Law of Total Probability）

**划分（Definition 2.1.2）**：若事件 $B_1,\dots,B_k$ 两两互斥（$B_i\cap B_j=\varnothing,\ i\neq j$）且完备覆盖整个样本空间（$\bigcup_{i=1}^k B_i=S$），则称它们构成 $S$ 的一个划分。

**全概率公式推导（Theorem 2.1.4）**：对任意事件 $A\subset S$，有分解 $A=A\cap S=\bigcup_{j=1}^k(A\cap B_j)$。由于各 $A\cap B_j$ 两两互斥，由有限可加性与乘法法则得：

$$
\Pr(A)=\sum_{j=1}^k\Pr(A\cap B_j)=\boxed{\sum_{j=1}^k\Pr(B_j)\Pr(A\mid B_j)}\qquad (\Pr(B_j)>0).
$$

![样本空间划分与全概率公式几何示意](<../_assets/probability-theory/ch2-partition-total-prob.png>)

**条件版全概率公式**：在给定事件 $C$ 发生时，$\Pr(A\mid C)=\sum_{j=1}^k\Pr(B_j\mid C)\Pr(A\mid B_j\cap C)$。

### 2.2 贝叶斯定理（Bayes' Theorem）

#### 1. 公式推导（Theorem 2.3.1）

设 $B_1,\dots,B_k$ 是 $S$ 的一个划分（$\Pr(B_j)>0$），且 $\Pr(A)>0$。由条件概率定义与乘法法则，分子 $\Pr(B_i\cap A)=\Pr(B_i)\Pr(A\mid B_i)$；分母 $\Pr(A)$ 用全概率公式展开，即得**贝叶斯定理**：

$$
\boxed{\Pr(B_i\mid A)=\frac{\Pr(B_i)\Pr(A\mid B_i)}{\sum_{j=1}^k \Pr(B_j)\Pr(A\mid B_j)},\qquad i=1,\dots,k.}
$$

- **先验概率（Prior）** $\Pr(B_i)$：观测到结果 $A$ **之前**对原因 $B_i$ 的概率判断。
- **似然（Likelihood）** $\Pr(A\mid B_i)$：在原因 $B_i$ 成立时产生观测结果 $A$ 的可能性。
- **后验概率（Posterior）** $\Pr(B_i\mid A)$：观测到结果 $A$ **之后**修正的原因概率，本质上是第 $i$ 个来源在总概率 $\Pr(A)$ 中所占的比重。

![贝叶斯定理先验—似然—后验结构图](<../_assets/probability-theory/ch2-bayes-tree.png>)

### 2.3 独立事件与条件独立（Independent Events）

#### 1. 两事件独立性（Definition 2.2.1）

直观上“知道 $B$ 发生不改变 $A$ 的概率”即 $\Pr(A\mid B)=\Pr(A)$。两边同乘 $\Pr(B)$ 即可摆脱 $\Pr(B)>0$ 的限制，得到对称定义：

$$
\boxed{\Pr(A\cap B)=\Pr(A)\Pr(B).}
$$

**补集独立性推导（Theorem 2.2.1）**：若 $A,B$ 独立，因为 $A=(A\cap B)\cup(A\cap B^c)$ 且两项互斥，故

$$
\Pr(A\cap B^c)=\Pr(A)-\Pr(A\cap B)=\Pr(A)-\Pr(A)\Pr(B)=\Pr(A)[1-\Pr(B)]=\Pr(A)\Pr(B^c).
$$

因此 $A$ 与 $B^c$ 独立；同理 $A^c$ 与 $B$、$A^c$ 与 $B^c$ 也均独立。

#### 2. 多事件相互独立 vs. 两两独立（Definition 2.2.2）

$k$ 个事件 $A_1,\dots,A_k$ **相互独立（Mutually Independent）**，要求对**任意** $j\in\{2,\dots,k\}$ 及任意下标子集 $\{i_1,\dots,i_j\}$ 都满足：

$$
\Pr(A_{i_1}\cap\cdots\cap A_{i_j})=\Pr(A_{i_1})\cdots\Pr(A_{i_j}).
$$

例如三个事件 $A,B,C$ 相互独立需要同时满足 **4 个等式**：两两乘积相等（3 个）**加上**三者交集 $\Pr(A\cap B\cap C)=\Pr(A)\Pr(B)\Pr(C)$。**两两独立不能推出相互独立**（见例 2.2.4）。

#### 3. 互斥与独立的本质区别（Theorem 2.2.3）

- **互斥（Mutually Exclusive）**：$A\cap B=\varnothing \implies \Pr(A\cap B)=0$（一个发生则另一个必不发生，属于极强的**负相关/依赖**）。
- **独立（Independent）**：$\Pr(A\cap B)=\Pr(A)\Pr(B)$。
- **极端情形**：若 $n>1$ 个事件两两互斥，则它们同时相互独立的充要条件是**至多只有一个事件概率非零**，其余事件概率均为 $0$。

#### 4. 条件独立（Definition 2.2.3 & Theorem 2.2.4）

给定事件 $B$（$\Pr(B)>0$），若对任意子集均有 $\Pr(A_{i_1}\cap\cdots\cap A_{i_j}\mid B)=\prod_{m=1}^j\Pr(A_{i_m}\mid B)$，则称 $A_1,\dots,A_k$ 在给定 $B$ 下**条件独立**。对两个事件，这等价于 $\Pr(A_2\mid A_1\cap B)=\Pr(A_2\mid B)$（需 $\Pr(A_1\cap B)>0$）。

### 第 2 章典型例题与详细解释

#### 例题 2-1：彩票中奖概率的更新（Example 2.1.1，Slide 4–5）

**题目**：从 $1\sim 30$ 中不放回随机抽取 6 个不计顺序的号码，你买的彩票号码为 $\{1,14,15,20,23,27\}$。电视直播停电前你只看到开出了号码 $15$，问中奖概率如何变化？

**解释与解答**：令 $A=\{\text{中奖}\}$，$B=\{\text{开出的 6 个号含 15}\}$。
- 原先中奖概率 $\Pr(A)=1/\binom{30}{6}$；
- 已知 $B$ 发生后，只剩从其余 29 个号中抽出你的另外 5 个号，且 $A\subset B$，故

$$
\Pr(A\mid B)=\frac{\Pr(A\cap B)}{\Pr(B)}=\frac{1/\binom{30}{6}}{\binom{29}{5}/\binom{30}{6}}=\boxed{\frac{1}{\binom{29}{5}}}>\Pr(A).
$$

#### 例题 2-2：掷两枚骰子之和的条件概率（Example 2.1.3，Slide 7）

**题目**：掷两枚均匀骰子，已知点数之和 $T$ 为奇数（事件 $B$），求 $T<8$（事件 $A$）的概率。

**解答**：样本空间共 36 个等可能样本点。$T$ 为奇数即 $T\in\{3,5,7,9,11\}$，点数对数量依次为 $2,4,6,4,2$，故 $\Pr(B)=18/36=1/2$。$A\cap B=\{T\in\{3,5,7\}\}$，共有 $2+4+6=12$ 个样本点，$\Pr(A\cap B)=12/36=1/3$。因此

$$
\Pr(A\mid B)=\frac{1/3}{1/2}=\boxed{\frac{2}{3}}.
$$

#### 例题 2-3：反复掷骰子 7 先于 8 出现（Example 2.1.5，Slide 8）

**题目**：重复掷两枚均匀骰子，求点数和 $T=7$ 先于 $T=8$ 出现的概率 $p$。

**思路**：只有出现 $T=7$ 或 $T=8$ 时游戏才分出胜负，其余点数均可视为无效重掷，因此问题等价于在条件 $B=\{T=7\}\cup\{T=8\}$ 下求 $A=\{T=7\}$ 的条件概率。

**解答**：单次掷出 $T=7$ 的概率为 $6/36$，$T=8$ 的概率为 $5/36$，两者互斥，故

$$
p=\Pr(A\mid B)=\frac{\Pr(T=7)}{\Pr(T=7)+\Pr(T=8)}=\frac{6/36}{11/36}=\boxed{\frac{6}{11}}.
$$

#### 例题 2-4：不放回抽球（Example 2.1.6 & 2.1.7，Slide 10–13）

**题目**：箱中有 $r$ 个红球、$b$ 个蓝球，逐个不放回抽取。(1) 抽 2 个球，求“第 1 个红、第 2 个蓝”的概率；(2) 若 $r\ge 2, b\ge 2$，抽 4 个球，求按顺序得到“红、蓝、红、蓝”的概率。

**解答**：
- (1) **方法一（乘法法则）**：$\Pr(A\cap B)=\Pr(A)\Pr(B\mid A)=\dfrac{r}{r+b}\cdot\dfrac{b}{r+b-1}$。
  **方法二（排列计数）**：有序总抽法 $P_{r+b,2}=(r+b)(r+b-1)$，目标抽法 $r\cdot b$，比值相同。
- (2) 按时间顺序套用四事件乘法法则：

$$
\Pr(R_1\cap B_2\cap R_3\cap B_4)=\boxed{\frac{r}{r+b}\cdot\frac{b}{r+b-1}\cdot\frac{r-1}{r+b-2}\cdot\frac{b-1}{r+b-3}}.
$$

#### 例题 2-5：两箱螺栓的全概率与贝叶斯溯源（Example 2.1.8 & 2.3.2，Slide 19, 23–24）

**题目**：箱 1 有 60 长 40 短螺栓，箱 2 有 10 长 20 短螺栓。随机选一箱再随机抽一螺栓。(1) 求抽到长螺栓（$A$）的概率；(2) 若已知抽到长螺栓，求它来自箱 1（$B_1$）的概率。

**解答**：$\Pr(B_1)=\Pr(B_2)=1/2$，$\Pr(A\mid B_1)=60/100=3/5$，$\Pr(A\mid B_2)=10/30=1/3$。
- (1) 全概率公式：$\Pr(A)=\frac12\cdot\frac35+\frac12\cdot\frac13=\boxed{\frac{7}{15}}$。
- (2) 贝叶斯定理：$\Pr(B_1\mid A)=\dfrac{\frac12\cdot\frac35}{7/15}=\boxed{\frac{9}{14}}>\frac12$（因为箱 1 长螺栓比例更高，观测到长螺栓后更倾向于认为来自箱 1）。

#### 例题 2-6：高分游戏（Example 2.1.10，Slide 20）

**题目**：每次玩游戏得分在 $\{1,2,\dots,50\}$ 中等可能取值。首次得分记为 $X$，此后继续玩直到出现得分 $Y\ge X$ 为止。求最终得分 $Y=50$ 的概率。

**思路**：按首次得分划分样本空间 $B_i=\{X=i\}\ (i=1,\dots,50)$。一旦 $X=i$ 固定，后续有效得分只在 $\{i,i+1,\dots,50\}$ 共 $51-i$ 个数中等可能出现，故 $\Pr(Y=50\mid X=i)=\frac{1}{51-i}$。

**解答**：由全概率公式：

$$
\Pr(Y=50)=\sum_{i=1}^{50}\Pr(B_i)\Pr(Y=50\mid B_i)=\sum_{i=1}^{50}\frac{1}{50}\cdot\frac{1}{51-i}=\frac{1}{50}\sum_{k=1}^{50}\frac{1}{k}\approx\boxed{0.0900}.
$$

#### 例题 2-7：罕见病检测的假阳性悖论（Example 2.3.1 & 2.3.3，Slide 26–27）

**题目**：某病患病率（先验）为 $1/10000=0.0001$。患者检出阳性的概率为 $0.9$，健康人误检阳性的概率为 $0.1$。随机抽一人检测呈阳性，求其真正患病的概率。

**解答**：令 $B_1=\{\text{患病}\}$，$B_2=\{\text{未患病}\}$，$A=\{\text{阳性}\}$：

$$
\Pr(B_1\mid A)=\frac{0.9\times 0.0001}{0.9\times 0.0001+0.1\times 0.9999}\approx\boxed{0.00090}\quad (\text{约千分之一}).
$$

**解释**：尽管阳性结果使患病概率扩大了约 9 倍，但因为健康人群基数极其庞大（$99.99\%$），假阳性人数远超真阳性人数，所以后验概率依然很低。

#### 例题 2-8：三台机器次品溯源（Example 2.3.4，Slide 28–29）

**题目**：机器 $M_1,M_2,M_3$ 产量分别占 $20\%,30\%,50\%$，次品率分别为 $1\%,2\%,3\%$。随机抽一件为次品，求它来自 $M_2$ 的概率，并判断哪台机器最可能。

**解答**：总次品率 $\Pr(A)=0.2(0.01)+0.3(0.02)+0.5(0.03)=0.002+0.006+0.015=0.023$。
- $\Pr(M_2\mid A)=0.006/0.023\approx\boxed{0.261}$；
- 比较分子：$M_1:0.002,\ M_2:0.006,\ M_3:0.015$，故 **$M_3$ 最可能**（$\Pr(M_3\mid A)\approx 0.652$）。

#### 例题 2-9：两阶段硬币后验更新（Slide 31–35）

**题目**：盒中有 1 枚均匀硬币（$B_1$）和 1 枚双面皆正面的硬币（$B_2$）。随机选一枚抛掷：第 1 次出现正面（$H_1$），再抛 1 次又出现正面（$H_2$）。求选到均匀硬币的后验概率。

**解答**：
- **第 1 次后**：$\Pr(B_1\mid H_1)=\dfrac{(1/2)(1/2)}{(1/2)(1/2)+1\cdot(1/2)}=\dfrac13$（由 $1/2$ 降至 $1/3$）。
- **第 2 次后（方法一：直接贝叶斯）**：以 $H_1\cap H_2$ 为总观测，

$$
\Pr(B_1\mid H_1\cap H_2)=\frac{(1/4)(1/2)}{(1/4)(1/2)+1\cdot(1/2)}=\boxed{\frac{1}{5}}.
$$

- **第 2 次后（方法二：序贯/条件版贝叶斯）**：把第 1 阶段的后验 $\Pr(B_1\mid H_1)=1/3,\ \Pr(B_2\mid H_1)=2/3$ 当作第 2 阶段的先验，

$$
\Pr(B_1\mid H_1\cap H_2)=\frac{\Pr(H_2\mid H_1\cap B_1)\Pr(B_1\mid H_1)}{\Pr(H_2\mid H_1\cap B_1)\Pr(B_1\mid H_1)+\Pr(H_2\mid H_1\cap B_2)\Pr(B_2\mid H_1)}=\frac{(1/2)(1/3)}{(1/2)(1/3)+1\cdot(2/3)}=\boxed{\frac{1}{5}}.
$$

#### 例题 2-10：独立性检验与两两独立反例（Example 2.2.2, 2.2.3, 2.2.4，Slide 40–45）

- **Example 2.2.2（两台独立机器）**：$\Pr(A)=1/3,\ \Pr(B)=1/4$ 且独立，则至少一台故障的概率为 $\Pr(A\cup B)=1/3+1/4-(1/3)(1/4)=\boxed{1/2}$（或用补集 $1-(2/3)(3/4)=1/2$）。
- **Example 2.2.3（掷一枚骰子）**：$A=\{2,4,6\},\ B=\{1,2,3,4\},\ A\cap B=\{2,4\}$，检验 $\Pr(A\cap B)=2/6=1/3=(1/2)(2/3)=\Pr(A)\Pr(B)$，故独立。
- **Example 2.2.4（两两独立但不相互独立）**：掷两枚均匀硬币，$A=\{\text{第1次正}\}=\{HH,HT\}$，$B=\{\text{第2次正}\}=\{HH,TH\}$，$C=\{\text{两次相同}\}=\{HH,TT\}$。三者概率均为 $1/2$，两两交集均为 $\{HH\}$（概率 $1/4=(1/2)^2$，故**两两独立**），但 $\Pr(A\cap B\cap C)=\Pr(\{HH\})=1/4\neq 1/8=\Pr(A)\Pr(B)\Pr(C)$，故**不相互独立**。

#### 例题 2-11：独立重复试验、几何与负二项雏形（Example 2.2.5–2.2.8，Slide 46–49）

- **Example 2.2.5 & 2.2.6**：机器次品率 $p$，独立抽检 6 件：
  - 恰有 2 件次品：每个含 2 个次品的特定序列概率均为 $p^2(1-p)^4$，共有 $\binom{6}{2}$ 种排法，故概率为 $\binom{6}{2}p^2(1-p)^4$。
  - 至少 1 件次品：用补集（全部合格）最简，$1-(1-p)^6$。
- **Example 2.2.7（首次正面）**：恰在第 $n$ 次出现正面要求前 $n-1$ 次反面、第 $n$ 次正面，$p_n=(1/2)^n$；迟早出现正面的概率为等比级数 $\sum_{n=1}^\infty (1/2)^n=1$。
- **Example 2.2.8（第 $n$ 件恰为第 5 个次品）**：前 $n-1$ 件中恰有 4 件次品，且第 $n$ 件必为次品（$n\ge 5$），故

$$
p_n=\boxed{\binom{n-1}{4}p^5(1-p)^{n-5}}.
$$

#### 例题 2-12：条件独立与机器次品率后验更新（Example 2.2.10 & 2.3.6，Slide 53, 56–57）

**题目**：机器处于正常状态 $B_1$（$p=0.01$，先验 $0.9$）或待维护状态 $B_2$（$p=0.4$，先验 $0.1$）。在状态给定下各零件是否次品**条件独立**。抽 6 件恰见 2 件次品（$A$），求 $\Pr(B_1\mid A)$。

**解答**：$\Pr(A\mid B_1)=\binom{6}{2}0.01^2\cdot 0.99^4\approx 1.44\times 10^{-3}$，$\Pr(A\mid B_2)=\binom{6}{2}0.4^2\cdot 0.6^4\approx 0.311$。由贝叶斯定理（公共因子 $\binom{6}{2}$ 消去）：

$$
\Pr(B_1\mid A)=\frac{0.01^2\cdot 0.99^4\cdot 0.9}{0.01^2\cdot 0.99^4\cdot 0.9+0.4^2\cdot 0.6^4\cdot 0.1}\approx\boxed{0.04}\ll 0.9.
$$

#### 例题 2-13：期末成绩男女生练习（Slide 58 Exercise）

**题目**：期末考试中，优秀占 $10\%$（其中女生占 $80\%$），中等占 $75\%$（女生占 $30\%$），不及格占 $15\%$（女生占 $10\%$）。(1) 随机抽一份试卷是女生做的概率；(2) 已知是女生试卷，其为中等的概率；(3) 女生试卷最可能属于哪个等级？

**解答**：令 $B_1,B_2,B_3$ 分别表示优秀、中等、不及格，$G$ 表示女生试卷。
1. 全概率公式：$\Pr(G)=0.10(0.80)+0.75(0.30)+0.15(0.10)=0.08+0.225+0.015=\boxed{0.32}$。
2. 贝叶斯定理：$\Pr(B_2\mid G)=0.225/0.32=\boxed{0.703125}$。
3. 比较三项联合概率：$0.08,\ 0.225,\ 0.015$，故**中等（middling）最可能**。

### 第 2 章易错点与自测

- **易错点**：混淆 $\Pr(A\mid B)$ 与 $\Pr(B\mid A)$；把“互斥”当成“独立”；忘记检验三事件相互独立需要全部 4 个等式；计算罕见病贝叶斯时忽略先验基数。
- **自测**：为什么两个正概率的互斥事件一定不独立？两阶段贝叶斯序贯更新为什么与合并一次更新结果完全相同？

---

## 第 3 章：随机变量与分布（Random Variables and Distributions）

> **课件主线**：随机变量与离散分布（p.f.）→ 连续分布（p.d.f.）→ 累积分布函数（c.d.f.）与分位数函数 → 二元与多元联合分布 → 边缘分布、条件分布与独立性 → 随机变量的函数变换与卷积。

### 3.1 随机变量与离散分布（Discrete Distributions）

#### 1. 基本概念

- **随机变量（Definition 3.1.1）**：定义在样本空间 $S$ 上的实值函数 $X:S\to\mathbb R$。
- **离散随机变量与概率函数（Definition 3.1.3–3.1.4）**：若 $X$ 仅取有限个或可列无穷个值，称 $f(x)=\Pr(X=x)$ 为概率函数（p.f. 或 p.m.f.）。集合 $\{x:f(x)>0\}$ 的闭包称为分布的**支集（Support）**。
- **核心性质（Theorem 3.1.1–3.1.2）**：$f(x)\ge 0$，$\sum_{i} f(x_i)=1$，且 $\Pr(X\in C)=\sum_{x_i\in C} f(x_i)$。

![离散型概率函数与连续型概率密度函数对比图](<../_assets/probability-theory/ch3-discrete-pmf-continuous-pdf.png>)

#### 2. 常见离散分布（首次出现附推导）

| 分布名称 | 记号与参数 | 概率函数 $f(x)$ 与支集 | 推导要点 |
| --- | --- | --- | --- |
| **伯努利分布** | $\operatorname{Bern}(p),\ 0\le p\le 1$ | $p^x(1-p)^{1-x},\ x\in\{0,1\}$ | 单次成败试验：$\Pr(X=1)=p,\ \Pr(X=0)=1-p$，合并成幂形式 |
| **离散均匀分布** | $U\{a,\dots,b\}$ | $\dfrac{1}{b-a+1},\ x=a,\dots,b$ | 共 $b-a+1$ 个等可能整数，由归一化 $\sum f(x)=1$ 即得 |
| **二项分布** | $B(n,p)$ | $\dbinom{n}{x}p^x(1-p)^{n-x},\ x=0,\dots,n$ | $n$ 次独立 $\operatorname{Bern}(p)$ 试验之和；任一含 $x$ 次成功的序列概率为 $p^x(1-p)^{n-x}$，共 $\binom{n}{x}$ 种排法 |
| **超几何分布** | $\operatorname{Hyper}(A,B,n)$ | $\dfrac{\binom{A}{x}\binom{B}{n-x}}{\binom{A+B}{n}},\ \max(0,n-B)\le x\le\min(n,A)$ | 从 $A$ 红 $B$ 蓝球中**不放回**抽 $n$ 个：总组合 $\binom{A+B}{n}$，恰抽 $x$ 红 $n-x$ 蓝的方法数为 $\binom{A}{x}\binom{B}{n-x}$ |
| **泊松分布** | $\operatorname{Pois}(\lambda),\ \lambda>0$ | $\dfrac{e^{-\lambda}\lambda^x}{x!},\ x=0,1,2,\dots$ | 二项分布 $n\to\infty, p=\lambda/n\to 0$ 的极限：$\binom{n}{x}(\frac{\lambda}{n})^x(1-\frac{\lambda}{n})^{n-x}\to \frac{\lambda^x}{x!}e^{-\lambda}$；由 $\sum_{x=0}^\infty \frac{\lambda^x}{x!}=e^\lambda$ 知归一 |
| **负二项分布** | $\operatorname{NB}(r,p),\ r\in\mathbb N^+$ | $\dbinom{r+x-1}{x}p^r(1-p)^x,\ x=0,1,2,\dots$ | 记 $X$ 为**第 $r$ 次成功前出现的失败次数**：前 $r+x-1$ 次中任选 $x$ 次失败，第 $r+x$ 次必为成功 |
| **几何分布** | $\operatorname{Geom}(p)$ | $p(1-p)^x,\ x=0,1,2,\dots$ | 负二项分布 $r=1$ 的特例（首次成功前的失败次数） |

> **二项分布可加性（Theorem 5.2.1–5.2.2）**：若 $X_1,\dots,X_k$ 相互独立且 $X_i\sim B(n_i,p)$（**必须有相同成功概率 $p$**），则 $\sum_{i=1}^k X_i\sim B(\sum n_i, p)$，因为整体等价于 $\sum n_i$ 次独立同参数伯努利试验的总成功次数。

### 3.2 连续分布（Continuous Distributions）

#### 1. 概率密度函数（p.d.f.）

若存在非负函数 $f(x)$ 使得对任意区间 $[a,b]$ 有 $\Pr(a\le X\le b)=\int_a^b f(x)\,\mathrm dx$，则称 $X$ 为连续随机变量，$f(x)$ 为其 p.d.f.。核心性质：$f(x)\ge 0$，$\int_{-\infty}^{\infty}f(x)\,\mathrm dx=1$；**单点概率恒为零**（$\Pr(X=a)=\int_a^a f(x)\,\mathrm dx=0$），因此连续情形下区间端点是否取等号不影响概率。

#### 2. 常见连续分布（首次出现附推导）

1. **区间均匀分布 $U[a,b]$（Theorem 3.2.1）**：落在任意子区间的概率与长度成正比，故 $f(x)=c$ 为常数；由 $\int_a^b c\,\mathrm dx=c(b-a)=1$ 得

$$
\boxed{f(x)=\frac{1}{b-a},\qquad a\le x\le b\quad (\text{其余为 }0).}
$$

2. **正态分布 $N(\mu,\sigma^2)$（Definition 5.6.1–5.6.2）**：

$$
\boxed{f(x\mid\mu,\sigma^2)=\frac{1}{\sqrt{2\pi}\sigma}\exp\left[-\frac{1}{2}\left(\frac{x-\mu}{\sigma}\right)^2\right],\qquad -\infty<x<\infty.}
$$

当 $\mu=0,\ \sigma=1$ 时称为**标准正态分布**，p.d.f. 记作 $\phi(x)=\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$。归一化推导利用极坐标：$I=\int_{-\infty}^\infty e^{-x^2/2}\,\mathrm dx \implies I^2=\int_0^{2\pi}\int_0^\infty e^{-r^2/2}r\,\mathrm dr\,\mathrm d\theta=2\pi \implies I=\sqrt{2\pi}$。

![正态分布的概率密度曲线与对称性](<../_assets/probability-theory/ch3-normal-pdf.png>)

3. **Gamma 函数与 Gamma 分布（Definition 5.7.1–5.7.2）**：定义 $\Gamma(\alpha)=\int_0^\infty x^{\alpha-1}e^{-x}\,\mathrm dx\ (\alpha>0)$。分部积分得递推公式 $\Gamma(\alpha+1)=\alpha\Gamma(\alpha)$，对正整数有 $\Gamma(n)=(n-1)!$。令 $x=\beta t$ 代入积分即得归一化常数 $\beta^\alpha/\Gamma(\alpha)$，从而得到 $\operatorname{Gamma}(\alpha,\beta)$ 的 p.d.f.：

$$
\boxed{f(x\mid\alpha,\beta)=\frac{\beta^\alpha}{\Gamma(\alpha)}x^{\alpha-1}e^{-\beta x},\qquad x>0.}
$$

4. **指数分布（Definition 5.7.3）**：Gamma 分布取 $\alpha=1$ 的特例（参数记作 $\beta$ 或 $\lambda>0$）：

$$
\boxed{f(x)=\beta e^{-\beta x},\qquad x>0.}
$$

5. **Beta 函数与 Beta 分布（Definition 5.8.1–5.8.2）**：定义 Beta 函数 $B(\alpha,\beta)=\int_0^1 x^{\alpha-1}(1-x)^{\beta-1}\,\mathrm dx=\dfrac{\Gamma(\alpha)\Gamma(\beta)}{\Gamma(\alpha+\beta)}$（$\alpha,\beta>0$），归一化后得 $\operatorname{Beta}(\alpha,\beta)$ 的 p.d.f.：

$$
\boxed{f(x\mid\alpha,\beta)=\frac{\Gamma(\alpha+\beta)}{\Gamma(\alpha)\Gamma(\beta)}x^{\alpha-1}(1-x)^{\beta-1},\qquad 0<x<1.}
$$

### 3.3 累积分布函数（c.d.f.）与分位数函数

#### 1. 定义与三大性质（Definition 3.3.1）

$$
\boxed{F(x)=\Pr(X\le x),\qquad -\infty<x<\infty.}
$$

三大充要性质：
1. **单调非减**：$x_1<x_2 \implies \{X\le x_1\}\subset\{X\le x_2\} \implies F(x_1)\le F(x_2)$；
2. **极限值**：$\lim_{x\to-\infty}F(x)=0$，$\lim_{x\to+\infty}F(x)=1$；
3. **右连续**：$\lim_{h\to 0^+}F(x+h)=F(x^+)=F(x)$（由事件列 $\{X\le x+1/n\}\downarrow\{X\le x\}$ 与概率下连续性推得）。

![一般累积分布函数的单调非减与右连续特性](<../_assets/probability-theory/ch3-cdf-properties.png>)

#### 2. 由 c.d.f. 求概率与微积分关系（Theorem 3.3.5）

- $\Pr(X>x)=1-F(x)$；
- $\Pr(x_1<X\le x_2)=F(x_2)-F(x_1)$；
- $\Pr(X<x)=F(x^-)$，故单点跳跃高度 $\Pr(X=x)=F(x)-F(x^-)$。
- **离散型**：$F(x)$ 为阶梯函数，在每个可能取值 $x_i$ 处向上跳跃 $f(x_i)$。
- **连续型**：$F(x)=\int_{-\infty}^x f(t)\,\mathrm dt$ 处处连续；在 $f$ 连续点处满足 $\dfrac{\mathrm dF(x)}{\mathrm dx}=f(x)$。

#### 3. 分位数函数（Quantile Function，Definition 3.3.2）

对任意 $p\in(0,1)$，定义 $p$ 分位数 $F^{-1}(p)=\min\{x:F(x)\ge p\}$。当 $F$ 严格递增且连续时，$F^{-1}$ 就是普通的反函数。例如对 $U[a,b]$，在 $[a,b]$ 上 $F(x)=\frac{x-a}{b-a}=p \implies \boxed{F^{-1}(p)=a+p(b-a)}$（Example 3.3.8）。

### 3.4–3.7 二元、多元、边缘、条件分布与独立性

#### 1. 联合分布与边缘分布

- **离散联合 p.f.**：$f(x,y)=\Pr(X=x,Y=y)$，$\sum_{x,y} f(x,y)=1$。边缘 p.f. 对另一变量求和：$f_1(x)=\sum_y f(x,y)$，$f_2(y)=\sum_x f(x,y)$（Theorem 3.5.1）。
  - **多项分布（Definition 5.9.1）**：$n$ 次独立试验每次有 $k$ 类结果（概率 $p_1,\dots,p_k,\ \sum p_i=1$），各类计数 $(X_1,\dots,X_k)$ 满足 $f(x_1,\dots,x_k)=\dfrac{n!}{x_1!\cdots x_k!}p_1^{x_1}\cdots p_k^{x_k}$（$\sum x_i=n$）。
- **连续联合 p.d.f.**：$\Pr[(X,Y)\in C]=\iint_C f(x,y)\,\mathrm dx\,\mathrm dy$。边缘 p.d.f. 对另一变量积分：$f_1(x)=\int_{-\infty}^\infty f(x,y)\,\mathrm dy$，$f_2(y)=\int_{-\infty}^\infty f(x,y)\,\mathrm dx$（Theorem 3.5.2）。
  - **二元正态分布（Definition 5.10.1）**：含参数 $\mu_1,\mu_2,\sigma_1^2,\sigma_2^2,\rho$（$|\rho|<1$）：

$$
f(x_1,x_2)=\frac{1}{2\pi\sigma_1\sigma_2\sqrt{1-\rho^2}}\exp\left\{-\frac{1}{2(1-\rho^2)}\left[\left(\frac{x_1-\mu_1}{\sigma_1}\right)^2-2\rho\frac{x_1-\mu_1}{\sigma_1}\frac{x_2-\mu_2}{\sigma_2}+\left(\frac{x_2-\mu_2}{\sigma_2}\right)^2\right]\right\}.
$$

- **联合 c.d.f. 与混合导数（Theorem 3.7.2）**：$F(x_1,\dots,x_n)=\Pr(X_1\le x_1,\dots,X_n\le x_n)$；边缘 c.d.f. 令其余变量趋于 $+\infty$（如 $F_1(x)=\lim_{y\to\infty}F(x,y)$）；连续情形 $f(x_1,\dots,x_n)=\dfrac{\partial^n F}{\partial x_1\cdots\partial x_n}$。
- **混合二元分布（$X$ 离散、$Y$ 连续，Theorem 3.5.3）**：$f_1(x)=\int_{-\infty}^\infty f(x,y)\,\mathrm dy$，$f_2(y)=\sum_x f(x,y)$。

#### 2. 条件分布、乘法法则与随机变量版贝叶斯定理

对满足 $f_2(y)>0$ 的 $y$，定义给定 $Y=y$ 时 $X$ 的条件 p.f./p.d.f.（Definition 3.6.1–3.6.2）：

$$
\boxed{g_1(x\mid y)=\frac{f(x,y)}{f_2(y)}} \quad\Longleftrightarrow\quad f(x,y)=g_1(x\mid y)f_2(y)=f_1(x)g_2(y\mid x).
$$

由联合分布求边缘即得**随机变量版全概率公式（Theorem 3.6.3）**与**贝叶斯定理（Theorem 3.6.4）**：

$$
f_1(x)=\int_{-\infty}^\infty g_1(x\mid y)f_2(y)\,\mathrm dy\quad (\text{离散换为求和}),\qquad
\boxed{g_2(y\mid x)=\frac{g_1(x\mid y)f_2(y)}{f_1(x)}.}
$$

#### 3. 随机变量的独立性与 i.i.d. 随机样本

$X,Y$ 相互独立（Definition 3.5.2）等价于以下任一条件对所有 $(x,y)$ 成立：
1. $F(x,y)=F_1(x)F_2(y)$（Theorem 3.5.4）；
2. $f(x,y)=f_1(x)f_2(y)$（Corollary 3.5.1）；
3. **因子分解判别法（Theorem 3.5.5）**：$f(x,y)=h_1(x)h_2(y)$（**特别注意：支集区域必须是矩形/笛卡尔积！** 若支集边界如 $0<x<y<1$ 相互耦合，则必不独立）；
4. 条件分布不依赖条件：$g_1(x\mid y)=f_1(x)$（Theorem 3.6.5）。

**随机样本 / i.i.d.（Definition 3.7.6）**：若 $X_1,\dots,X_n$ 相互独立且具有相同边缘分布 $f$，则称其为来自该分布、样本量为 $n$ 的随机样本（independent and identically distributed, i.i.d.）。

### 3.8 随机变量的函数与卷积（Functions & Convolution）

#### 1. 离散随机变量的函数（Theorem 3.8.1 & 3.9.1）

对 $Y=r(X)$，将所有映射到同一值 $y$ 的原像概率相加：$g(y)=\sum_{\{x:r(x)=y\}} f(x)$。多元情形同理。

#### 2. 连续随机变量的线性与一般变换（c.d.f. 推导法）

**线性变换 $Y=aX+b\ (a\neq 0)$ 推导（Theorem 3.8.2）**：
- 若 $a>0$：$G(y)=\Pr(aX+b\le y)=\Pr(X\le \frac{y-b}{a})=F(\frac{y-b}{a})$，对 $y$ 求导得 $g(y)=\frac{1}{a}f(\frac{y-b}{a})$；
- 若 $a<0$：$G(y)=\Pr(X\ge \frac{y-b}{a})=1-F(\frac{y-b}{a})$，对 $y$ 求导得 $g(y)=-\frac{1}{a}f(\frac{y-b}{a})$。
合并两种符号得：

$$
\boxed{g(y)=\frac{1}{|a|}f\left(\frac{y-b}{a}\right).}
$$

**概率积分变换（Example 3.8.5）**：若连续随机变量 $X$ 具有严格递增的 c.d.f. $F$，令 $Y=F(X)$。对任意 $0<y<1$，

$$
G(y)=\Pr(F(X)\le y)=\Pr(X\le F^{-1}(y))=F(F^{-1}(y))=y \implies \boxed{Y=F(X)\sim U[0,1].}
$$

#### 3. 两连续随机变量线性组合与卷积公式（Theorem 3.9.4 & Definition 3.9.1）

设 $(X_1,X_2)$ 有联合 p.d.f. $f(x_1,x_2)$，$Y=a_1X_1+a_2X_2+b\ (a_1\neq 0)$，则

$$
g(y)=\int_{-\infty}^\infty f\left(\frac{y-b-a_2x_2}{a_1},x_2\right)\frac{1}{|a_1|}\,\mathrm dx_2.
$$

特别地，当 $X_1,X_2$ **独立**且 $Y=X_1+X_2$（$a_1=a_2=1,b=0$）时，$f(x_1,x_2)=f_1(x_1)f_2(x_2)$，即得**卷积公式**：

$$
\boxed{g(y)=\int_{-\infty}^\infty f_1(y-z)f_2(z)\,\mathrm dz=\int_{-\infty}^\infty f_1(z)f_2(y-z)\,\mathrm dz.}
$$

### 第 3 章典型例题与详细解释

#### 例题 3-1：离散分布归一化常数（Slide 13）

**题目**：离散随机变量 $X$ 的 p.f. 为 $f(x)=cx\ (x=1,2,3,4,5)$，其余为 $0$，求常数 $c$。

**解答**：由归一化条件 $\sum_{x=1}^5 cx = c(1+2+3+4+5)=15c=1 \implies \boxed{c=1/15}$。

#### 例题 3-2：连续 p.d.f. 归一化与区间概率（Example 3.2.3 & 3.2.4，Slide 36–37，按原教材还原）

**题目**：设 $f(x)=cx^2\ (0<x<3)$，其余为 $0$。求 $c$、$\Pr(1\le X\le 2)$ 及 $\Pr(X>2)$。

**解答**：
- 由 $\int_0^3 cx^2\,\mathrm dx=c\left[\frac{x^3}{3}\right]_0^3=9c=1 \implies \boxed{c=\frac{1}{9}}$；
- $\Pr(1\le X\le 2)=\int_1^2 \frac{x^2}{9}\,\mathrm dx=\frac{8-1}{27}=\boxed{\frac{7}{27}}$；
- $\Pr(X>2)=\int_2^3 \frac{x^2}{9}\,\mathrm dx=\frac{27-8}{27}=\boxed{\frac{19}{27}}$。

#### 例题 3-3：离散联合分布表、边缘分布与条件分布（Example 3.4.3, 3.5.2, 3.6.2，Slide 66–67, 86, 94）

**题目**：家庭拥有汽车数 $X\in\{1,2,3\}$ 与电视机数 $Y\in\{1,2,3,4\}$ 的联合 p.f. 如表所示：

| $x \setminus y$ | $1$ | $2$ | $3$ | $4$ | 边缘 $f_1(x)$ |
| --- | ---: | ---: | ---: | ---: | ---: |
| **$1$** | $0.1$ | $0$ | $0.1$ | $0$ | **$0.2$** |
| **$2$** | $0.3$ | $0$ | $0.1$ | $0.2$ | **$0.6$** |
| **$3$** | $0$ | $0.2$ | $0$ | $0$ | **$0.2$** |
| **边缘 $f_2(y)$** | **$0.4$** | **$0.2$** | **$0.2$** | **$0.2$** | **$1.0$** |

**解答**：
1. $\Pr(X\ge 2,\ Y\ge 2)=f(2,2)+f(2,3)+f(2,4)+f(3,2)+f(3,3)+f(3,4)=0+0.1+0.2+0.2+0+0=\boxed{0.5}$。
2. $\Pr(X=1)=f_1(1)=0.1+0+0.1+0=\boxed{0.2}$。
3. 给定 $X=2$ 时 $Y$ 的条件分布 $g_2(y\mid 2)=f(2,y)/f_1(2)$（用第 2 行除以 $0.6$）：$g_2(1\mid 2)=0.3/0.6=\frac12$，$g_2(2\mid 2)=0$，$g_2(3\mid 2)=0.1/0.6=\frac16$，$g_2(4\mid 2)=0.2/0.6=\frac13$（和为 $1$）。

#### 例题 3-4：几何法求圆盘均匀联合 p.d.f.（Example 3.4.9，Slide 74）

**题目**：在圆 $x^2+y^2\le 9$ 内随机取一点 $(X,Y)$，求联合 p.d.f.。

**解答**：圆半径 $R=3$，面积 $\pi R^2=9\pi$。因均匀分布密度为常数，故 $\boxed{f(x,y)=\frac{1}{9\pi}\ (x^2+y^2\le 9)}$，其余为 $0$。

#### 例题 3-5：混合二元分布的概率与边缘分布（Example 3.4.11 & 3.5.4，Slide 77, 90）

**题目**：设 $X\in\{1,2,3\}$ 离散、$Y\in(0,1)$ 连续，联合 p.f./p.d.f. 为 $f(x,y)=\dfrac{xy^{x-1}}{3}$。求 $\Pr(Y\ge 1/2, X\ge 2)$ 以及两个边缘分布。

**解答**：
- $\Pr(Y\ge 1/2, X\ge 2)=\int_{1/2}^1 \left(\frac{2y}{3}+\frac{3y^2}{3}\right)\mathrm dy=\left[\frac{y^2}{3}+\frac{y^3}{3}\right]_{1/2}^1=\frac{2}{3}-\left(\frac{1}{12}+\frac{1}{24}\right)=\boxed{\frac{13}{24}}$。
- $X$ 的边缘 p.f.：$f_1(x)=\int_0^1 \frac{xy^{x-1}}{3}\,\mathrm dy=\frac{1}{3}\left[y^x\right]_0^1=\boxed{\frac{1}{3}}\ (x=1,2,3)$。
- $Y$ 的边缘 p.d.f.：$f_2(y)=\sum_{x=1}^3 \frac{xy^{x-1}}{3}=\boxed{\frac{1+2y+3y^2}{3}}\ (0<y<1)$。

#### 例题 3-6：由联合 c.d.f. 求联合 p.d.f.（Example 3.4.14，Slide 79）

**题目**：$(X,Y)$ 取值于 $[0,2]\times[0,2]$，联合 c.d.f. 为 $F(x,y)=\frac{1}{16}xy(x+y)$，求联合 p.d.f.。

**解答**：先对 $x$ 求偏导再对 $y$ 求偏导：

$$
f(x,y)=\frac{\partial^2 F}{\partial x\partial y}=\frac{1}{16}\frac{\partial}{\partial y}(2xy+y^2)=\boxed{\frac{x+y}{8}},\qquad 0<x<2,\ 0<y<2.
$$

#### 例题 3-7：两阶段加工时间的条件分布（Example 3.6.4 & 3.6.5，Slide 95, 97）

**题目**：第一阶段耗时 $Y$，总耗时 $X\ge Y$，已知联合 p.d.f. 为 $f(x,y)=e^{-x}\ (0<y\le x<\infty)$。求 $Y$ 的边缘 p.d.f. 及给定 $Y=y$ 时 $X$ 的条件 p.d.f.。

**解答**：
- 对 $y>0$，$f_2(y)=\int_y^\infty e^{-x}\,\mathrm dx=e^{-y}$；
- 条件密度 $g_1(x\mid y)=\dfrac{f(x,y)}{f_2(y)}=\dfrac{e^{-x}}{e^{-y}}=\boxed{e^{-(x-y)}}\ (x\ge y)$，即剩余加工时间 $X-y$ 服从参数为 $1$ 的指数分布（体现指数分布的无记忆性）。

#### 例题 3-8：临床试验独立性检验（Example 3.5.8，Slide 107）

**题目**：Table 3.6 给出复发状态 $X$ 与治疗组 $Y$ 的联合比例及边缘比例，其中 $f(0,1)=0.120$，$f_1(0)=0.513$，$f_2(1)=0.267$。判断 $X,Y$ 是否独立。

**解答**：检验乘积 $f_1(0)f_2(1)=0.513\times 0.267\approx 0.137\neq 0.120=f(0,1)$。只需找到**一对**不满足 $f(x,y)=f_1(x)f_2(y)$ 的取值即可断定 **$X$ 与 $Y$ 不独立**。

#### 例题 3-9：连续随机变量变换与卷积（Example 3.8.3, 3.8.4 & Slide 143）

1. **倒数变换 $Y=1/Z$（Example 3.8.3，设 $Z>0$ 连续且 c.d.f. 为 $F$）**：对 $y>0$，$G(y)=\Pr(1/Z\le y)=\Pr(Z\ge 1/y)=\boxed{1-F(1/y)}$；求导得 $g(y)=\frac{1}{y^2}f(1/y)$。
2. **平方变换 $Y=X^2$（Example 3.8.4，$X\sim U[-1,1]$）**：对 $0<y<1$，$G(y)=\Pr(X^2\le y)=\Pr(-\sqrt y\le X\le\sqrt y)=\frac{2\sqrt y}{2}=\sqrt y$；求导得 $\boxed{g(y)=\frac{1}{2\sqrt y}\ (0<y<1)}$。
3. **两独立 $U[0,1]$ 之和的卷积（Slide 143）**：$Z=X+Y$ 取值于 $[0,2]$。由卷积公式 $g(z)=\int_{-\infty}^\infty f_1(z-y)f_2(y)\,\mathrm dy$，被积函数非零当且仅当 $0\le y\le 1$ 且 $0\le z-y\le 1 \iff z-1\le y\le z$：
   - 当 $0\le z\le 1$：积分区间 $[0,z]$，$g(z)=\int_0^z 1\,\mathrm dy=z$；
   - 当 $1<z\le 2$：积分区间 $[z-1,1]$，$g(z)=\int_{z-1}^1 1\,\mathrm dy=2-z$。
   即得到对称的**三角形分布**。

### 第 3 章易错点与自测

- **易错点**：连续型变量的密度值 $f(x)$ 可以大于 $1$（只要积分等于 $1$）；判断二维独立性时忘记检查支集是否为矩形；做卷积积分时忽略指示函数的上下限截断。
- **自测**：为什么 $f(x,y)=2\ (0<x<y<1)$ 虽是常数，但 $X$ 与 $Y$ 不独立？如何用 c.d.f. 法推导 $Y=X^2$ 的密度函数？

---

## 第 4 章：数字特征（Expectation, Variance, Moments & Covariance）

> **课件主线**：数学期望与无意识统计学家法则（LOTUS）→ 期望性质、中位数与条件期望 → 方差、标准差与正态标准化 → 四分位距（IQR）、矩与矩母函数（MGF）→ 协方差、相关系数与柯西–施瓦茨不等式。

### 4.1 数学期望（The Expectation）

#### 1. 定义与存在性条件

数学期望（Mean / Expected Value）是随机变量所有可能取值的**概率加权平均**（注意：$E(X)$ 是一个**常数**，不是随机变量）：

- **离散型（Eq. 4.1.1–4.1.3）**：$E(X)=\sum_{\text{all }x} x f(x)$。存在条件：正部求和 $\sum_{x>0} xf(x)$ 与负部求和 $\sum_{x<0} xf(x)$ **至少有一个有限**；若两者分别发散至 $+\infty$ 和 $-\infty$（出现 $\infty-\infty$ 不定型），则 $E(X)$ **不存在**。
- **连续型（Eq. 4.1.4–4.1.6）**：$E(X)=\int_{-\infty}^\infty x f(x)\,\mathrm dx$。存在条件同上：$\int_0^\infty xf(x)\,\mathrm dx$ 与 $\int_{-\infty}^0 xf(x)\,\mathrm dx$ 至少一个有限。

#### 2. 常见分布的期望推导（课件核心）

1. **伯努利分布 $\operatorname{Bern}(p)$**：$E(X)=0\cdot(1-p)+1\cdot p=\boxed{p}$。
2. **二项分布 $B(n,p)$**：利用 $i\binom{n}{i}=n\binom{n-1}{i-1}$ 化简：

$$
E(X)=\sum_{i=1}^n i\binom{n}{i}p^i(1-p)^{n-i}=np\sum_{i=1}^n\binom{n-1}{i-1}p^{i-1}(1-p)^{(n-1)-(i-1)}=np[p+(1-p)]^{n-1}=\boxed{np}.
$$

3. **几何分布 $\operatorname{Geom}(p)$**（$f(x)=p(1-p)^x,\ x=0,1,2,\dots$）：令 $q=1-p$，利用幂级数求导 $\sum_{i=1}^\infty i q^{i-1}=\frac{\mathrm d}{\mathrm dq}\left(\frac{1}{1-q}\right)=\frac{1}{(1-q)^2}=\frac{1}{p^2}$：

$$
E(X)=\sum_{i=0}^\infty i p q^i = pq\sum_{i=1}^\infty i q^{i-1}=pq\cdot\frac{1}{p^2}=\boxed{\frac{1-p}{p}}.
$$

4. **泊松分布 $\operatorname{Pois}(\lambda)$**：令 $k=x-1$，

$$
E(X)=\sum_{x=1}^\infty x\frac{e^{-\lambda}\lambda^x}{x!}=\lambda e^{-\lambda}\sum_{x=1}^\infty\frac{\lambda^{x-1}}{(x-1)!}=\lambda e^{-\lambda}\sum_{k=0}^\infty\frac{\lambda^k}{k!}=\lambda e^{-\lambda}\cdot e^\lambda=\boxed{\lambda}.
$$

5. **指数分布 $\operatorname{Exp}(\lambda)$**：换元 $u=\lambda x$ 并分部积分 $\int_0^\infty u e^{-u}\,\mathrm du=\Gamma(2)=1$：

$$
E(X)=\int_0^\infty x\lambda e^{-\lambda x}\,\mathrm dx=\frac{1}{\lambda}\int_0^\infty u e^{-u}\,\mathrm du=\boxed{\frac{1}{\lambda}}.
$$

6. **正态分布 $N(\mu,\sigma^2)$**：令 $t=\frac{x-\mu}{\sigma}$（$x=\mu+\sigma t,\ \mathrm dx=\sigma\,\mathrm dt$）：

$$
E(X)=\int_{-\infty}^\infty \frac{1}{\sqrt{2\pi}}(\mu+\sigma t)e^{-t^2/2}\,\mathrm dt=\sigma\underbrace{\int_{-\infty}^\infty \frac{t}{\sqrt{2\pi}}e^{-t^2/2}\,\mathrm dt}_{=0\ (\text{奇函数})}+\mu\underbrace{\int_{-\infty}^\infty \frac{1}{\sqrt{2\pi}}e^{-t^2/2}\,\mathrm dt}_{=1}=\boxed{\mu}.
$$

7. **以 10 为底的对数正态分布（课件 Slide 20）**：若 $\lg X\sim N(\mu,\sigma^2)$，令 $y=\frac{\lg x-\mu}{\sigma}\implies x=10^{\sigma y+\mu}=10^\mu e^{\sigma y\ln 10}$，配方后标准正态积分等于 $1$，得：

$$
E(X)=\frac{10^\mu}{\sqrt{2\pi}}\int_{-\infty}^\infty e^{-\frac12 y^2+\sigma y\ln 10}\,\mathrm dy=10^\mu e^{\frac{\sigma^2\ln^2 10}{2}}=\boxed{10^{\mu+\frac{\sigma^2}{2}\ln 10}}.
$$

#### 3. 无意识统计学家法则（LOTUS）、线性性、中位数与条件期望

- **LOTUS（Theorem 4.1.1 & 4.1.2）**：无需先求 $Y=r(X)$ 的分布，直接用原分布计算期望：

$$
\boxed{E[r(X)]=\int_{-\infty}^\infty r(x)f(x)\,\mathrm dx\quad\text{或}\quad\sum_x r(x)f(x).}
$$

- **期望的性质**：
  - 线性性（**无需独立**）：$E(a_1X_1+\cdots+a_nX_n+b)=a_1E(X_1)+\cdots+a_nE(X_n)+b$；
  - 独立乘积（Theorem 4.2.6）：若 $X_1,\dots,X_n$ **相互独立**且期望有限，则 $E\left(\prod_{i=1}^n X_i\right)=\prod_{i=1}^n E(X_i)$（推导：联合密度分解为边缘密度乘积，多重积分分离为单重积分乘积）。
- **中位数（Median）**：满足 $\Pr(X\le m)\ge 1/2$ 且 $\Pr(X\ge m)\ge 1/2$ 的任意实数 $m$。若 $r$ 是区间上的**一对一（严格单调）函数**，则 $r(m)$ 是 $r(X)$ 的中位数（Theorem 4.5.1）。
- **条件期望（Eq. 4.7.1–4.7.2）**：$E(Y\mid x)=\int_{-\infty}^\infty y g_2(y\mid x)\,\mathrm dy$（离散换求和）。令 $h(x)=E(Y\mid x)$，则 $E(Y\mid X)=h(X)$ 是一个**随机变量**。

### 4.2 方差、正态标准化、IQR 与矩母函数（Variance & Moments）

#### 1. 方差定义与快捷公式推导

均值不能刻画分布的离散程度（如下图中两只股票均值同为 30，但波动差异巨大）。

![同均值不同方差的分布对比](<../_assets/probability-theory/ch4-uniform-variance-compare.png>)

定义方差 $\operatorname{Var}(X)=E[(X-\mu)^2]$（标准差 $\sigma=\sqrt{\operatorname{Var}(X)}$）。展开平方并利用期望线性性，即得**快捷公式（Theorem 4.3.1）**：

$$
\operatorname{Var}(X)=E(X^2-2\mu X+\mu^2)=E(X^2)-2\mu E(X)+\mu^2=\boxed{E(X^2)-[E(X)]^2.}
$$

#### 2. 方差核心性质与常见分布方差汇总

- $\operatorname{Var}(X)\ge 0$；$\operatorname{Var}(X)=0 \iff \Pr(X=c)=1$；
- 缩放平移：$\operatorname{Var}(aX+b)=a^2\operatorname{Var}(X)$，$\sigma_{aX+b}=|a|\sigma_X$（平移常数 $b$ 不改变离散程度）；
- **独立可加性**：若 $X_1,\dots,X_n$ 相互独立，则 $\operatorname{Var}(\sum_{i=1}^n a_iX_i+b)=\sum_{i=1}^n a_i^2\operatorname{Var}(X_i)$。

| 分布 | 期望 $E(X)$ | 方差 $\operatorname{Var}(X)$ | 矩母函数 $\psi(t)=E(e^{tX})$ |
| --- | --- | --- | --- |
| $\operatorname{Bern}(p)$ | $p$ | $p(1-p)$ | $pe^t+(1-p)$ |
| $B(n,p)$ | $np$ | $np(1-p)$ | $(pe^t+1-p)^n$ |
| $\operatorname{Pois}(\lambda)$ | $\lambda$ | $\lambda$ | $e^{\lambda(e^t-1)}$ |
| $U[a,b]$ | $\dfrac{a+b}{2}$ | $\dfrac{(b-a)^2}{12}$ | $\dfrac{e^{tb}-e^{ta}}{t(b-a)}\ (t\neq 0)$ |
| $\operatorname{Exp}(\lambda)$ | $\dfrac{1}{\lambda}$ | $\dfrac{1}{\lambda^2}$ | $\dfrac{\lambda}{\lambda-t}\ (t<\lambda)$ |
| $N(\mu,\sigma^2)$ | $\mu$ | $\sigma^2$ | $\exp\!\left(\mu t+\frac12\sigma^2 t^2\right)$ |

> **课件勘误提醒**：Chapter 4 Slide 68 将伯努利分布 MGF 误印为 $pe^t+p(1-p)$，正确推导应为 $\psi(t)=e^{t\cdot 1}p+e^{t\cdot 0}(1-p)=pe^t+(1-p)$（检验 $\psi(0)=1$）。

#### 3. 正态分布标准化与查表公式（Slide 51–55）

若 $X\sim N(\mu,\sigma^2)$，令 $Z=\frac{X-\mu}{\sigma}\sim N(0,1)$。在分布函数积分中换元 $y=\frac{t-\mu}{\sigma}$ 得：

$$
\boxed{F(x)=\Phi\!\left(\frac{x-\mu}{\sigma}\right)},\qquad
\boxed{\Pr(x_1<X\le x_2)=\Phi\!\left(\frac{x_2-\mu}{\sigma}\right)-\Phi\!\left(\frac{x_1-\mu}{\sigma}\right).}
$$

由标准正态密度关于 $x=0$ 对称，$\Pr(Z\le x)=\Pr(Z\ge -x)=1-\Phi(-x)$，即得查表负值对称公式：

$$
\boxed{\Phi(-x)=1-\Phi(x).}
$$

#### 4. 四分位距（IQR）、矩与矩母函数（MGF）

- **四分位距（IQR）**：当分布的期望/方差不存在（如柯西分布）时，用 $\boxed{\mathrm{IQR}=F^{-1}(0.75)-F^{-1}(0.25)}$ 衡量离散程度。
- **$k$ 阶矩与中心矩**：$k$ 阶原点矩 $E(X^k)$；$k$ 阶中心矩 $E[(X-\mu)^k]$。若 $E(|X|^k)<\infty$，则所有低阶矩 $E(|X|^j)<\infty\ (j<k)$（Theorem 4.4.1）。
- **矩母函数（MGF，Eq. 4.4.1 & Theorem 4.4.2）**：定义 $\psi(t)=E(e^{tX})$。将 $e^{tX}=\sum_{n=0}^\infty \frac{t^n}{n!}X^n$ 逐项求期望，在 $t=0$ 邻域内有限时求 $n$ 阶导并令 $t=0$，即得：

$$
\boxed{E(X^n)=\psi^{(n)}(0),\qquad n=1,2,\dots.}
$$

### 4.3 协方差与相关系数（Covariance & Correlation）

#### 1. 定义、快捷公式与双线性性

- **协方差（Eq. 4.6.1）**：$\operatorname{Cov}(X,Y)=E[(X-\mu_X)(Y-\mu_Y)]$。展开乘积即得**快捷公式（Theorem 4.6.1）**：

$$
\boxed{\operatorname{Cov}(X,Y)=E(XY)-E(X)E(Y).}
$$

- **线性性证明（Exercise 7，Slide 78–79）**：因 $E(aX+bY+c)=a\mu_X+b\mu_Y+c$，故

$$
\operatorname{Cov}(aX+bY+c,Z)=E\{[a(X-\mu_X)+b(Y-\mu_Y)](Z-\mu_Z)\}=a\operatorname{Cov}(X,Z)+b\operatorname{Cov}(Y,Z).
$$

- **相关系数（Eq. 4.6.3）**：消除量纲影响的线性相关性度量：

$$
\boxed{\rho(X,Y)=\frac{\operatorname{Cov}(X,Y)}{\sigma_X\sigma_Y}.}
$$

#### 2. 柯西–施瓦茨不等式与 $|\rho|\le 1$ 推导（Theorem 4.6.2–4.6.3）

**Schwarz 不等式**：对任意 $U,V$，考虑非负二次函数 $h(t)=E[(tU+V)^2]=E(U^2)t^2+2E(UV)t+E(V^2)\ge 0$。其判别式 $\Delta=4[E(UV)]^2-4E(U^2)E(V^2)\le 0$，即 $[E(UV)]^2\le E(U^2)E(V^2)$。

令 $U=X-\mu_X,\ V=Y-\mu_Y$ 代入即得 $[\operatorname{Cov}(X,Y)]^2\le \sigma_X^2\sigma_Y^2$，两边同除以 $\sigma_X^2\sigma_Y^2$ 证得：

$$
\boxed{-1\le \rho(X,Y)\le 1.}
$$

等号成立当且仅当存在非零常数 $a,b$ 及常数 $c$ 使得 $aX+bY=c$ 以概率 1 成立（完全线性相关；若 $Y=aX+b$，则 $a>0\Rightarrow\rho=1$，$a<0\Rightarrow\rho=-1$，Theorem 4.6.5）。

#### 3. 独立与不相关、和的方差（Theorem 4.6.4, 4.6.6, 4.6.7）

- **独立 $\implies$ 不相关（$\operatorname{Cov}=\rho=0$）**，但**不相关 $\not\implies$ 独立**（$\rho=0$ 仅排除**线性**相关，不能排除非线性依赖，见例 4.6.4）。
- **一般随机变量之和的方差（Theorem 4.6.7）**：

$$
\boxed{\operatorname{Var}\!\left(\sum_{i=1}^n X_i\right)=\sum_{i=1}^n\operatorname{Var}(X_i)+2\sum_{1\le i<j\le n}\operatorname{Cov}(X_i,X_j).}
$$

当 $X_1,\dots,X_n$ 两两**不相关**（比独立更弱的条件）时，交叉项全为零，方差直接相加（Corollary 4.6.2）。

### 第 4 章典型例题与详细解释

#### 例题 4-1：股票公平价格（Example 4.1.1 & 4.1.2，Slide 3–4）

**题目**：股票现价 $\$18$，一年后价格变化 $X$ 取 $-2,0,1,4$ 的概率分别为 $0.1,0.4,0.3,0.2$；银行年利率 $5\%$。判断现价是否公平。

**解答**：$E(X)=(-2)(0.1)+0(0.4)+1(0.3)+4(0.2)=\boxed{0.9}$ 美元，恰好等于银行利息 $18\times 5\%=0.9$ 美元，故定价公平。

#### 例题 4-2：期望不存在与无穷期望反例（Example 4.1.4, 4.1.5, 4.1.8，Slide 12–13, 21）

- **Example 4.1.4（期望不存在）**：$f(x)=\frac{1}{2|x|(|x|+1)}\ (x=\pm 1,\pm 2,\dots)$。正部 $\sum_{x=1}^\infty \frac{1}{2(x+1)}=+\infty$，负部 $=-\infty$，出现 $\infty-\infty$，故 **$E(X)$ 不存在**。
- **Example 4.1.5（无穷期望）**：$f(x)=\frac{1}{x(x+1)}\ (x=1,2,\dots)$。负部求和为 $0$（有限），正部 $\sum_{x=1}^\infty \frac{1}{x+1}=+\infty$，故 **$E(X)=+\infty$**。
- **Example 4.1.8（柯西分布期望不存在）**：$f(x)=\frac{1}{\pi(1+x^2)}\ (-\infty<x<\infty)$。$\int_0^\infty \frac{x}{\pi(1+x^2)}\,\mathrm dx=\frac{1}{2\pi}\ln(1+x^2)\big|_0^\infty=+\infty$，负部为 $-\infty$，故**柯西分布期望（及方差）不存在**。

#### 例题 4-3：线段上两随机点的期望距离（Slide 24）

**题目**：$X,Y$ 独立且均服从 $U[0,l]$，求两点距离 $Z=|X-Y|$ 的期望。

**解答**：联合密度 $f(x,y)=1/l^2\ (0\le x,y\le l)$。按 $x\ge y$ 和 $y>x$ 拆分对称区域：

$$
E|X-Y|=\int_0^l\int_0^x \frac{x-y}{l^2}\,\mathrm dy\,\mathrm dx+\int_0^l\int_0^y \frac{y-x}{l^2}\,\mathrm dx\,\mathrm dy=\frac{2}{l^2}\int_0^l\frac{x^2}{2}\,\mathrm dx=\boxed{\frac{l}{3}}.
$$

#### 例题 4-4：独立随机变量组合的期望（Example 4.2.7，Slide 28）

**题目**：$X_1,X_2,X_3$ 独立，且 $E(X_i)=0,\ E(X_i^2)=1$，求 $E[X_1^2(X_2-4X_3)^2]$。

**解答**：因 $X_1^2$ 与 $(X_2-4X_3)^2$ 独立，拆开乘积再展开平方：

$$
E[X_1^2(X_2-4X_3)^2]=E(X_1^2)\cdot E(X_2^2-8X_2X_3+16X_3^2)=1\cdot[1-8E(X_2)E(X_3)+16]=\boxed{17}.
$$

#### 例题 4-5：离散与连续分布的中位数（Example 4.5.1 & 4.5.3，Slide 30–31）

- **Example 4.5.1（离散）**：$X$ 取 $1,2,3,4$ 概率为 $0.1,0.2,0.3,0.4$。检验 $m=3$：$\Pr(X\le 3)=0.6\ge 0.5$ 且 $\Pr(X\ge 3)=0.7\ge 0.5$，故唯一中位数为 $\boxed{3}$。
- **Example 4.5.3（连续）**：$f(x)=4x^3\ (0<x<1)$。令 $\int_0^m 4x^3\,\mathrm dx=m^4=\frac12 \implies \boxed{m=2^{-1/4}}$。

#### 例题 4-6：离散方差的两种算法与柯西分布 IQR（Example 4.3.3, 4.3.4, 4.3.9，Slide 40–43, 59）

- **Example 4.3.3 & 4.3.4**：$X$ 等可能取 $\{-2,0,1,3,4\}$，$E(X)=1.2$，$E(X^2)=\frac15(4+0+1+9+16)=6$，用快捷公式得 $\operatorname{Var}(X)=6-1.2^2=\boxed{4.56}$，$\sigma\approx 2.135$。
- **Example 4.3.9（柯西分布 IQR）**：$F(x)=\frac12+\frac{\arctan x}{\pi}\implies F^{-1}(p)=\tan[\pi(p-\frac12)]$，故 $\mathrm{IQR}=\tan(\frac{\pi}{4})-\tan(-\frac{\pi}{4})=\boxed{2}$。

#### 例题 4-7：指数分布的 MGF 求矩（Example 4.4.3，Slide 66–67）

**题目**：$f(x)=e^{-x}\ (x>0)$，求 MGF $\psi(t)$ 及 $\operatorname{Var}(X)$。

**解答**：$\psi(t)=\int_0^\infty e^{(t-1)x}\,\mathrm dx=\dfrac{1}{1-t}\ (t<1)$。求导得 $\psi'(t)=(1-t)^{-2},\ \psi''(t)=2(1-t)^{-3}$，故 $E(X)=\psi'(0)=1,\ E(X^2)=\psi''(0)=2 \implies \operatorname{Var}(X)=2-1^2=\boxed{1}$。

#### 例题 4-8：考试成绩协方差、相关系数与不相关但不独立反例（Example 4.6.2–4.6.4，Slide 76–77, 83, 85）

- **Example 4.6.2 & 4.6.3**：$f(x,y)=2xy+0.5\ (0\le x,y\le 1)$。由对称性 $\mu_X=\mu_Y=\int_0^1\int_0^1 x(2xy+0.5)\,\mathrm dy\,\mathrm dx=\frac{7}{12}$；计算得 $\operatorname{Cov}(X,Y)=\frac{1}{144}$，$\operatorname{Var}(X)=\operatorname{Var}(Y)=\frac{11}{144}$，故 $\rho(X,Y)=\boxed{\frac{1}{11}}$。
- **Example 4.6.4（不相关但不独立）**：$X$ 等可能取 $\{-1,0,1\}$，令 $Y=X^2$。显然 $Y$ 完全由 $X$ 决定（强依赖），但 $E(X)=0$ 且 $E(XY)=E(X^3)=E(X)=0 \implies \operatorname{Cov}(X,Y)=0 \implies \rho(X,Y)=0$。

---

## 第 5 章：特殊分布专题——独立正态随机变量的线性组合

> **课件说明**：本章 PPT（`P&S-Chapter-5.ppt`）仅包含 Section 5.6 独立正态随机变量线性组合（其余特殊分布已并入第 3、4 章）。

### 5.6 独立正态变量之和与线性组合（Theorem 5.6.7 & Corollary 5.6.1）

**定理（Theorem 5.6.7）**：若 $X_1,\dots,X_k$ **相互独立**，且 $X_i\sim N(\mu_i,\sigma_i^2)$，则其和 $S=\sum_{i=1}^k X_i$ 仍服从正态分布：

$$
\boxed{\sum_{i=1}^k X_i \sim N\!\left(\sum_{i=1}^k \mu_i,\ \sum_{i=1}^k \sigma_i^2\right).}
$$

**推导（MGF 唯一性法）**：因各 $X_i$ 独立，和的矩母函数等于各矩母函数之积：

$$
\psi_S(t)=E\!\left(e^{t\sum X_i}\right)=\prod_{i=1}^k E(e^{tX_i})=\prod_{i=1}^k \exp\!\left(\mu_i t+\frac12\sigma_i^2 t^2\right)=\exp\!\left[\left(\sum_{i=1}^k\mu_i\right)t+\frac12\left(\sum_{i=1}^k\sigma_i^2\right)t^2\right].
$$

这正是 $N(\sum\mu_i,\sum\sigma_i^2)$ 的矩母函数，故分布唯一确定。

**推论（Corollary 5.6.1）**：若 $a_1,\dots,a_k$ 不全为零、$b$ 为常数，则

$$
\boxed{a_1X_1+\cdots+a_kX_k+b \sim N\!\left(\sum_{i=1}^k a_i\mu_i+b,\ \sum_{i=1}^k a_i^2\sigma_i^2\right).}
$$

**特例（正态总体样本均值分布）**：若 $X_1,\dots,X_n\stackrel{\text{i.i.d.}}{\sim} N(\mu,\sigma^2)$，令 $a_i=1/n,\ b=0$，即得 $\boxed{\bar X_n\sim N(\mu,\sigma^2/n)}$。

---

## 第 6 章：大样本极限定理（Large Random Samples）

> **课件主线**：马尔可夫与切比雪夫不等式 → 样本均值性质 → 依概率收敛与各类大数定律 → 强大数定律 → 中心极限定理（Lindeberg–Lévy 与 De Moivre–Laplace）与依分布收敛。

### 6.1 大数定律（The Law of Large Numbers）

#### 1. 马尔可夫不等式与切比雪夫不等式（含完整推导）

**广义马尔可夫不等式推导（Slide 7–8）**：对任意随机变量 $Y$、常数 $\varepsilon>0$ 及 $k>0$（取 $Y\ge 0, k=1$ 即得标准马尔可夫不等式 $\Pr(X\ge t)\le E(X)/t$）：

$$
\Pr(|Y|\ge\varepsilon)=\int_{\{|y|\ge\varepsilon\}} f_Y(y)\,\mathrm dy \le \int_{\{|y|\ge\varepsilon\}}\frac{|y|^k}{\varepsilon^k}f_Y(y)\,\mathrm dy \le \frac{1}{\varepsilon^k}\int_{-\infty}^\infty |y|^k f_Y(y)\,\mathrm dy = \boxed{\frac{E(|Y|^k)}{\varepsilon^k}.}
$$

**切比雪夫不等式推导（Eq. 6.2.3）**：在上式中令 $Y=X-E(X)$、$k=2$、$\varepsilon=t>0$，立即得到：

$$
\boxed{\Pr(|X-E(X)|\ge t)\le \frac{\operatorname{Var}(X)}{t^2}} \quad\Longleftrightarrow\quad \Pr(|X-E(X)|<t)\ge 1-\frac{\operatorname{Var}(X)}{t^2}.
$$

#### 2. 样本均值性质与依概率收敛

设 $X_1,\dots,X_n$ 是来自均值 $\mu$、方差 $\sigma^2$ 总体的简单随机样本（i.i.d.），样本均值 $\bar X_n=\frac{1}{n}\sum_{i=1}^n X_i$ 满足：

$$
\boxed{E(\bar X_n)=\mu,\qquad \operatorname{Var}(\bar X_n)=\frac{\sigma^2}{n}.}
$$

**依概率收敛（Convergence in Probability）**：若对任意 $\varepsilon>0$ 有 $\lim_{n\to\infty}\Pr(|Z_n-b|<\varepsilon)=1$，则称 $Z_n$ 依概率收敛于常数 $b$，记作 $Z_n\xrightarrow{p} b$。若 $g$ 在 $z=b$ 连续，则 $g(Z_n)\xrightarrow{p} g(b)$（连续映射定理，Slide 21）。

#### 3. 切比雪夫大数定律与特例汇总（Slide 16–24）

**切比雪夫大数定律证明**：设 $\{X_i\}$ 相互独立且存在常数 $C$ 使 $\operatorname{Var}(X_i)\le C$。记 $\bar X_n=\frac1n\sum_{i=1}^n X_i$，则 $E(\bar X_n)=\frac1n\sum_{i=1}^n E(X_i)$，$\operatorname{Var}(\bar X_n)=\frac{1}{n^2}\sum_{i=1}^n \operatorname{Var}(X_i)\le \frac{nC}{n^2}=\frac{C}{n}$。由切比雪夫不等式：

$$
1\ge \Pr\!\left(\left|\frac1n\sum_{i=1}^n X_i-\frac1n\sum_{i=1}^n E(X_i)\right|<\varepsilon\right)\ge 1-\frac{\operatorname{Var}(\bar X_n)}{\varepsilon^2}\ge 1-\frac{C}{n\varepsilon^2}\xrightarrow{n\to\infty} 1.
$$

由夹逼准则证毕！由此衍生出一系列经典大数定律：
1. **独立同分布弱大数定律（Theorem 6.2.4）**：i.i.d. 且方差有限 $\implies \bar X_n\xrightarrow{p}\mu$；
2. **泊松大数定律**：独立但成功率可不同 $X_k\sim\operatorname{Bern}(p_k)$（因 $\operatorname{Var}(X_k)=p_k(1-p_k)\le 1/4$ 有界），满足大数定律；
3. **贝努利大数定律**：i.i.d. $\operatorname{Bern}(p) \implies$ 频率 $f_n(A)=\bar X_n\xrightarrow{p} p$（**频率收敛到概率的理论依据**，也推出直方图频率收敛于区间概率 Theorem 6.2.6）；
4. **辛钦（Khinchin）大数定律**：i.i.d. 且仅需**期望有限**（不要求方差有限），即有 $\bar X_n\xrightarrow{p}\mu$；
5. **强大数定律（Strong LLN）**：以概率 1 收敛 $\Pr(\lim_{n\to\infty}\bar X_n=\mu)=1$（强收敛必推出依概率收敛）。

### 6.2 中心极限定理（The Central Limit Theorem）

#### 1. 依分布收敛与核心定理

**依分布收敛（Eq. 6.3.3）**：若对极限 c.d.f. $F^*(x)$ 的所有连续点有 $\lim_{n\to\infty}F_n(x)=F^*(x)$，称 $X_n$ 依分布收敛于 $F^*$。

**Lindeberg–Lévy 中心极限定理（Eq. 6.3.1）**：若 $X_1,\dots,X_n$ 是来自均值 $\mu$、有限正方差 $\sigma^2\ (0<\sigma^2<\infty)$ 任意分布的 i.i.d. 随机样本，则标准化样本均值依分布收敛于标准正态分布 $N(0,1)$：

$$
\boxed{\lim_{n\to\infty}\Pr\!\left(\frac{\bar X_n-\mu}{\sigma/\sqrt n}\le x\right)=\Phi(x).}
$$

等价地，样本和 $S_n=\sum_{i=1}^n X_i$ 在大样本下近似服从 $N(n\mu, n\sigma^2)$。

**De Moivre–Laplace 中心极限定理（Slide 35）**：上式取 $X_k\sim\operatorname{Bern}(p)$（$\mu=p,\ \sigma^2=p(1-p)$）的特例，即二项分布 $B(n,p)$ 在 $n$ 较大时近似服从 $N(np,\ np(1-p))$。

![中心极限定理直观图：B(100,0.5) 与 N(50,25) 对比](<../_assets/probability-theory/ch6-binomial-normal-clt.png>)

### 第 6 章典型例题与详细解释

#### 例题 6-1：抛硬币频率的集中效应（Example 6.1.1，Slide 2–4）

**核心结论**：抛均匀硬币 $n$ 次，恰有一半正面的精确概率随 $n$ 增大而变小（$n=10$ 时 $0.2461$，$n=100$ 时 $0.0796$），但**频率落在 $[0.4,0.6]$ 内的概率却显著增大**（$n=10$ 时 $0.6563$，$n=100$ 时 $0.9648$），直观印证大数定律。

#### 例题 6-2：切比雪夫不等式粗估样本量（Example 6.2.1 & 6.2.3，Slide 11–14）

- **Example 6.2.1**：已知总体标准差 $\sigma\le 2$，要求 $\Pr(|\bar X_n-\mu|<1)\ge 0.99$。由切比雪夫不等式 $\Pr(|\bar X_n-\mu|\ge 1)\le \frac{\sigma^2}{n}\le \frac{4}{n}\le 0.01 \implies \boxed{n\ge 400}$。
- **Example 6.2.3**：抛均匀硬币 $n$ 次，要求 $\Pr(0.4\le \bar X_n\le 0.6)\ge 0.7$。
  - 切比雪夫法：$\operatorname{Var}(\bar X_n)=\frac{1}{4n}$，故 $1-\frac{1/(4n)}{0.1^2}=1-\frac{25}{n}\ge 0.7 \implies n\ge \frac{25}{0.3}\approx 83.3 \implies \boxed{n\ge 84}$；
  - 精确二项表：实际只需 $\boxed{n=15}$ 即可达到 $0.70$。可见**切比雪夫不等式适用面极广但上界很保守**。

#### 例题 6-3：CLT 典型计算（Example 6.3.2–6.3.4，Slide 36–40）

1. **Example 6.3.2（抛 900 次硬币）**：$H=\sum_{i=1}^{900} X_i\approx N(450, 15^2)$，则 $\Pr(H>495)=\Pr(Z>\frac{495-450}{15})=\Pr(Z>3)\approx 1-\Phi(3)=\boxed{0.0013}$。
2. **Example 6.3.3（12 个 $U[0,1]$ 之和近似标准正态）**：$U[0,1]$ 的 $\mu=1/2,\ \sigma^2=1/12$，取 $n=12$ 时 $\bar X_{12}\approx N(1/2, 1/144)$，故 $Z=12(\bar X_{12}-1/2)=\sum_{i=1}^{12} X_i - 6 \approx N(0,1)$。由此 $\Pr(|\bar X_{12}-0.5|\le 0.1)=\Pr(|Z|\le 1.2)\approx 2\Phi(1.2)-1=\boxed{0.7698}$。
3. **Example 6.3.4（泊松样本均值）**：$X_i\sim\operatorname{Pois}(\theta)$ 时 $\mu=\sigma^2=\theta$，故 $\Pr(|\bar X_n-\theta|<c)\approx 2\Phi(c\sqrt{n/\theta})-1$。

#### 例题 6-4：补充例题 1 & 2——切比雪夫 vs. CLT 样本量对比（Slide 42–48）

**题目**：抛均匀硬币 $n$ 次，使 $\Pr(|f_n(A)-0.5|<0.01)\ge 0.99$，分别用切比雪夫不等式和 CLT 估计 $n$。

**解答**：单次 $E(X_i)=1/2,\ \operatorname{Var}(X_i)=1/4$，故 $\operatorname{Var}(f_n)=\frac{1}{4n}$。
- **切比雪夫法**：$1-\frac{1/(4n)}{0.01^2}\ge 0.99 \implies 4n\ge 0.01^{-3} \implies \boxed{n\ge 250{,}000}$；
- **CLT 法**：标准化后 $Z=\frac{f_n-0.5}{1/(2\sqrt n)}\approx N(0,1)$，要求 $2\Phi(0.02\sqrt n)-1\ge 0.99 \implies \Phi(0.02\sqrt n)\ge 0.995 \implies 0.02\sqrt n\ge 2.58 \implies \boxed{n\ge 16{,}641}$。
**结论**：在同等精度下，CLT 利用了渐近正态分布信息，所需样本量比切比雪夫保守界少了超过 15 倍！

#### 例题 6-5：补充例题 3——汽车装箱不超载（Slide 49–51）

**题目**：每箱重均值为 $50\,\mathrm{kg}$、标准差 $5\,\mathrm{kg}$，货车最大载重 $5\,\mathrm t=5000\,\mathrm{kg}$。求最多装多少箱能保证不超载概率 $>0.977$（已知 $\Phi(2)\approx 0.9772$）。

**解答**：$n$ 箱总重 $T_n\approx N(50n, 25n)$。

$$
\Pr(T_n\le 5000)\approx \Phi\!\left(\frac{5000-50n}{5\sqrt n}\right)=\Phi\!\left(\frac{1000-10n}{\sqrt n}\right)>0.977\approx\Phi(2).
$$

解不等式 $\frac{1000-10n}{\sqrt n}>2 \implies 10n+2\sqrt n-1000<0 \implies \sqrt n<9.9005 \implies n<98.02$，故最多装 **98 箱**。（注：课件 Slide 51 中 `9.77` 为 `0.977` 笔误。）

#### 例题 6-6：补充例题 4——次品抽检拒收样本量（Slide 52–54）

**题目**：抽查 $n$ 件产品，若查出超过 10 件次品（$X>10$）则拒收。已知次品率 $p=0.1$，至少查多少件可使拒收概率 $\ge 0.9$（已知 $\Phi(1.28)\approx 0.9$）？

**解答**：$X\sim B(n,0.1)$，$\mu=0.1n,\ \sigma=\sqrt{0.09n}=0.3\sqrt n$。由 De Moivre–Laplace 定理（忽略 $\Phi(3\sqrt n)\approx 1$ 尾差）：

$$
\Pr(10<X\le n)\approx 1-\Phi\!\left(\frac{10-0.1n}{0.3\sqrt n}\right)=\Phi\!\left(\frac{0.1n-10}{0.3\sqrt n}\right)\ge 0.9\implies \frac{0.1n-10}{0.3\sqrt n}\ge 1.28.
$$

解二次不等式 $0.1n-0.384\sqrt n-10\ge 0$ 得 $\sqrt n\ge 12.115 \implies n\ge 146.8$，故至少检查 **147 件**。

---

## 第 7 章：点估计与估计量优良性准则（Point Estimation）

> **课件主线**：统计模型与统计量 → 似然函数与贝叶斯先验/后验（了解，共轭先验不需掌握）→ 损失函数与贝叶斯估计 → **矩估计法（MoM）** → **极大似然估计（MLE）**及其局限性与不变性 → **估计量三大优良性准则**（相合性、无偏性、有效性/MSE）。

![参数估计方法知识结构图](<../_assets/probability-theory/ch7-estimation-taxonomy.png>)

### 7.1 统计推断基本概念、先验/后验与似然函数

- **参数空间 $\Omega$**：未知参数 $\theta$（或参数向量）所有可能取值构成的集合。
- **统计量（Statistic）**：样本观测值 $X_1,\dots,X_n$ 的任意实值函数 $T=r(X_1,\dots,X_n)$（**不含未知参数**，本身是随机变量）。
- **估计量（Estimator）vs. 估计值（Estimate）**：用于估计 $\theta$ 的统计量 $\delta(X_1,\dots,X_n)$ 称为**估计量**（随机变量）；代入具体样本观测值 $(x_1,\dots,x_n)$ 算出的数 $\delta(x_1,\dots,x_n)$ 称为**估计值**。
- **似然函数（Likelihood Function，重点掌握）**：给定已观测样本 $\mathbf x=(x_1,\dots,x_n)$ 后，将联合 p.f./p.d.f. 视为未知参数 $\theta$ 的函数。对 i.i.d. 样本：

$$
\boxed{f_n(\mathbf x\mid\theta)=\prod_{i=1}^n f(x_i\mid\theta).}
$$

- **贝叶斯统计核心（Section 7.2 了解；Section 7.3 共轭先验不需掌握）**：将未知参数 $\theta$ 视为随机变量，设其先验分布为 $\xi(\theta)$（或 $\pi(\theta)$），由贝叶斯定理（Theorem 7.2.1）：

$$
\xi(\theta\mid\mathbf x)=\frac{\xi(\theta)f_n(\mathbf x\mid\theta)}{g_n(\mathbf x)}\propto \xi(\theta)\prod_{i=1}^n f(x_i\mid\theta)\quad\text{（后验正比于先验乘以似然）}.
$$

每新增一个独立观测 $x_k$，可用上一阶段的后验充当新的先验不断迭代刷新认知。

### 7.2 损失函数与贝叶斯估计（Section 7.4，了解基本概念）

**损失函数 $L(\theta,a)$**：真实参数为 $\theta$ 而给出估计值 $a$ 时蒙受的损失。**贝叶斯估计量 $\delta^*(\mathbf x)$** 通过最小化后验期望损失 $E[L(\theta,a)\mid\mathbf x]=\int_\Omega L(\theta,a)\xi(\theta\mid\mathbf x)\,\mathrm d\theta$ 得到：

1. **平方误差损失 $L(\theta,a)=(\theta-a)^2$ 推导（Corollary 7.4.1）**：对 $a$ 求导并令其为 $0$：

$$
\frac{\mathrm d}{\mathrm da}E[(\theta-a)^2\mid\mathbf x]=E[-2(\theta-a)\mid\mathbf x]=-2E(\theta\mid\mathbf x)+2a=0 \implies \boxed{\delta^*(\mathbf X)=E(\theta\mid\mathbf X)\quad(\text{后验均值}).}
$$

2. **绝对误差损失 $L(\theta,a)=|\theta-a|$（Corollary 7.4.2）**：使后验期望损失最小的是**后验中位数**。

### 7.3 矩估计法（Method of Moments，Definition 7.6.3）

**核心思想（替换原则）**：设待估参数为 $k$ 维向量 $\theta$，总体前 $k$ 阶原点矩为 $\mu_j(\theta)=E(X_1^j\mid\theta)\ (j=1,\dots,k)$，样本前 $k$ 阶原点矩为 $m_j=\frac{1}{n}\sum_{i=1}^n X_i^j$。若 $\theta=M(\mu_1,\dots,\mu_k)$ 可反解，则直接用**样本矩替换总体矩**，解方程组 $\mu_j(\hat\theta)=m_j\ (j=1,\dots,k)$ 得矩估计量：

$$
\boxed{\hat\theta_{\mathrm{MoM}}=M(m_1,\dots,m_k).}
$$

**优缺点**：计算直观简便，无需知道似然函数的复杂导数；但结果未必唯一、未必落在参数合理取值范围内（见例 7-4），且通常效率不如 MLE。

### 7.4 极大似然估计（Maximum Likelihood Estimation, MLE）

#### 1. 定义与标准求解步骤

MLE 不依赖先验分布与损失函数，而是选择使**当前观测样本出现概率（或联合密度）最大**的参数值 $\hat\theta$：

$$
\boxed{\hat\theta_{\mathrm{MLE}}=\arg\max_{\theta\in\Omega} f_n(\mathbf x\mid\theta)=\arg\max_{\theta\in\Omega} \ell(\theta),\qquad \ell(\theta)=\ln f_n(\mathbf x\mid\theta)=\sum_{i=1}^n \ln f(x_i\mid\theta).}
$$

（因为 $\ln$ 是严格单调增函数，最大化对数似然 $\ell(\theta)$ 与最大化 $f_n(\mathbf x\mid\theta)$ 等价，且把连乘化为连加。）

**常规三步法**：写似然 $f_n(\mathbf x\mid\theta)$ → 取对数得 $\ell(\theta)$ → 求一阶导数令 $\ell'(\theta)=0$ 解驻点，并用二阶导数 $\ell''(\hat\theta)<0$ 验证极大值。**注意**：当支集范围依赖参数 $\theta$（如均匀分布 $U[0,\theta]$）时，**不能直接求导**，必须通过单调性分析边界点！

#### 2. MLE 的局限性与不变性

![MLE 局限性示意：局部极大值不等于全局最大值](<../_assets/probability-theory/ch7-mle-extrema-limitations.png>)

- **局限性（Slide 54–58）**：
  1. **可能不存在**：例如开区间均匀分布 $U(0,\theta)$（$\theta>\max x_i$ 无法取到边界，Example 7.5.8）或泊松分布观测全为 $0$ 且要求 $\theta>0$（EX. 7.5.5(b)）；
  2. **可能不唯一或驻点非全局最大**：可能存在多个局部极大值，或全局最大值出现在参数空间边界（如 $U[\theta,\theta+1]$ 的 MLE 是一整个区间 $[\max x_i-1,\min x_i]$）。
- **MLE 不变性（Invariance Property，Slide 59–61）**：若 $\hat\theta$ 是 $\theta$ 的 MLE，则对任意函数 $g(\theta)$，其 MLE 为 $\boxed{\widehat{g(\theta)}=g(\hat\theta)}$。

### 7.5 估计量的三大优良性准则（横跨第 7–8 章）

同一参数往往有多个不同估计量（如 $U[0,\theta]$ 中 $\theta$ 的矩估计为 $2\bar X$，MLE 为 $\max X_i$；注：课件上册 Slide 63 误写为 $\bar X$，因 $E(X)=\theta/2$，正确矩估计应为 $2\bar X$）。常用三条标准衡量优劣：

| 准则 | 数学定义 | 核心考察量 | 直观意义 |
| --- | --- | --- | --- |
| **相合性 / 一致性**<br>（Consistency，Def. 7.4.6） | $\hat\theta_n \xrightarrow{p} \theta\quad(n\to\infty)$ | 大样本极限（大数定律） | 样本越多，估计量越集中在真值附近 |
| **无偏性**<br>（Unbiasedness，Def. 8.7.1） | $E_\theta[\delta(\mathbf X)]=g(\theta),\ \forall\theta$；<br>偏差 $\mathrm{Bias}=E_\theta[\delta]-g(\theta)=0$ | 估计量的**期望** | 多次重复抽样，估计值的平均中心恰好对准真值 |
| **有效性 / 均方误差**<br>（Efficiency / M.S.E.） | $\mathrm{MSE}(\delta)=E_\theta[(\delta-g(\theta))^2]=\operatorname{Var}(\delta)+\mathrm{Bias}^2$ | 估计量的**方差**（无偏时 $\mathrm{MSE}=\operatorname{Var}$） | 同为无偏估计量时，方差越小越稳定、越有效 |

#### 关键推导：样本方差 $S^2$ 的无偏性证明（Theorem 8.7.1，下册 Slide 8–9）

定义（无偏）样本方差 $S^2=\hat\sigma_1^2=\dfrac{1}{n-1}\sum_{i=1}^n (X_i-\bar X)^2$。先利用恒等式 $\sum_{i=1}^n (X_i-\bar X)^2=\sum_{i=1}^n X_i^2-n\bar X^2$，两边取期望并利用 i.i.d. 与 $E(Y^2)=\operatorname{Var}(Y)+[E(Y)]^2$：

$$
\begin{aligned}
(n-1)E(S^2)
&=\sum_{i=1}^n E(X_i^2)-nE(\bar X^2)=nE(X^2)-nE(\bar X^2) \\
&=n\left(\sigma^2+\mu^2\right)-n\left(\frac{\sigma^2}{n}+\mu^2\right)=(n-1)\sigma^2.
\end{aligned}
$$

两边同除以 $n-1$，即证得 $\boxed{E(S^2)=\sigma^2}$。同时可见，正态方差的 MLE $\hat\sigma^2=\frac{1}{n}\sum(X_i-\bar X)^2$ 的期望为 $\frac{n-1}{n}\sigma^2<\sigma^2$，是**有偏的**（系统性偏小）。

### 第 7 章典型例题与详细解释

#### 例题 7-1：次品率的 Beta 后验分布（Example 7.2.7，上册 Slide 20–22）

**题目**：次品率 $\theta$ 取均匀先验 $U[0,1]$（$\xi(\theta)=1$），抽 $n$ 件独立伯努利试验，观测到 $y=\sum x_i$ 件次品。求后验 p.d.f.。

**解答**：似然函数 $f_n(\mathbf x\mid\theta)=\theta^y(1-\theta)^{n-y}$，故后验 $\xi(\theta\mid\mathbf x)\propto \theta^y(1-\theta)^{n-y}$，对照 Beta 密度核可知后验服从 $\operatorname{Beta}(y+1,\ n-y+1)$，归一化后为 $\xi(\theta\mid\mathbf x)=\dfrac{\Gamma(n+2)}{\Gamma(y+1)\Gamma(n-y+1)}\theta^y(1-\theta)^{n-y}$。

#### 例题 7-2：平方误差损失下的贝叶斯估计量（Example 7.4.3 & 7.4.4，上册 Slide 30–31）

- **伯努利总体 + $\operatorname{Beta}(\alpha,\beta)$ 先验**：后验为 $\operatorname{Beta}(\alpha+\sum X_i,\ \beta+n-\sum X_i)$，其后验均值即贝叶斯估计量 $\delta^*(\mathbf X)=\dfrac{\alpha+\sum X_i}{\alpha+\beta+n}$。
- **正态总体 $N(\theta,\sigma^2)$（$\sigma^2$ 已知）+ $N(\mu_0,v_0^2)$ 先验**：后验均值即贝叶斯估计量 $\delta^*(\mathbf X)=\dfrac{\sigma^2\mu_0+nv_0^2\bar X_n}{\sigma^2+nv_0^2}$（先验均值与样本均值的精度加权平均）。

#### 例题 7-3：Gamma 分布的矩估计（Example 7.6.8 & 7.6.9，上册 Slide 36–37）

**题目**：设随机样本来自 $\operatorname{Gamma}(\alpha,\beta)$，求双参数未知时的矩估计量。

**解答**：已知总体前两阶矩 $\mu_1=\frac{\alpha}{\beta}$，$\mu_2=\operatorname{Var}(X)+\mu_1^2=\frac{\alpha}{\beta^2}+\frac{\alpha^2}{\beta^2}=\frac{\alpha(\alpha+1)}{\beta^2}$。注意到 $\mu_2-\mu_1^2=\frac{\alpha}{\beta^2}$，与 $\mu_1=\frac{\alpha}{\beta}$ 相除得 $\beta=\frac{\mu_1}{\mu_2-\mu_1^2}$，进而 $\alpha=\beta\mu_1=\frac{\mu_1^2}{\mu_2-\mu_1^2}$。用样本矩 $m_1,m_2$ 替换即得：

$$
\boxed{\hat\alpha=\frac{m_1^2}{m_2-m_1^2},\qquad \hat\beta=\frac{m_1}{m_2-m_1^2}.}
$$

#### 例题 7-4：均匀分布 $U[\theta,\theta+1]$ 矩估计的缺陷（Example 7.6.10，上册 Slide 38–39）

**题目**：样本来自 $U[\theta,\theta+1]$。已知 $E(X)=\theta+1/2$，故矩估计量 $\hat\theta_{\mathrm{MoM}}=\bar X-1/2$。若观测到 $x_1=0.2,\ x_2=0.99,\ x_3=0.01$，评估该矩估计。

**解答**：数据要求 $\theta\le\min x_i=0.01$ 且 $\theta+1\ge\max x_i=0.99\implies \theta\in[-0.01,0.01]$（这也是 MLE 区间）。但样本均值 $\bar x=0.4$，算出矩估计值 $\hat\theta_{\mathrm{MoM}}=0.4-0.5=-0.1\notin[-0.01,0.01]$，说明**矩估计值甚至可能是与观测数据矛盾的不可能值**！

#### 例题 7-5：典型分布的 MLE 完整推导（Example 7.5.2, 7.5.4–7.5.8 & EX. 7.5.5，上册 Slide 43–58）

1. **指数分布 $\operatorname{Exp}(\theta)$（Example 7.5.2）**：观测 $3,1.5,2.1$（和为 $6.6$）。$\ell(\theta)=3\ln\theta-6.6\theta$，令 $\ell'(\theta)=\frac{3}{\theta}-6.6=0\implies\hat\theta=3/6.6\approx\boxed{0.455}$（一般情形 $\hat\theta=1/\bar X_n$）。由不变性，平均寿命 $\psi=1/\theta$ 的 MLE 为 $\hat\psi=1/0.455=\boxed{2.2}$（Example 7.6.2）。
2. **伯努利分布 $\operatorname{Bern}(\theta)$（Example 7.5.4）**：$\ell(\theta)=(\sum x_i)\ln\theta+(n-\sum x_i)\ln(1-\theta)$。求导令零得 $\hat\theta=\boxed{\bar X_n}$（边界全 0 或全 1 时单调性同样给出 $\hat\theta=\bar X_n$）。
3. **正态分布 $N(\mu,\sigma^2)$（Example 7.5.5 & 7.5.6）**：对数似然 $\ell(\mu,\sigma^2)=-\frac{n}{2}\ln(2\pi)-\frac{n}{2}\ln\sigma^2-\frac{1}{2\sigma^2}\sum_{i=1}^n (x_i-\mu)^2$。
   - 对任意固定 $\sigma^2$，最小化 $\sum(x_i-\mu)^2$ 得 $\hat\mu=\boxed{\bar X_n}$；
   - 代入后对 $\sigma^2$ 求导：$-\frac{n}{2\sigma^2}+\frac{1}{2(\sigma^2)^2}\sum(x_i-\bar x_n)^2=0 \implies \boxed{\hat\sigma^2=\frac{1}{n}\sum_{i=1}^n(X_i-\bar X_n)^2}$。
   - 由不变性（Example 7.6.3）：标准差 $\sigma$ 的 MLE 为 $\sqrt{\hat\sigma^2}$；二阶矩 $E(X^2)=\sigma^2+\mu^2$ 的 MLE 为 $\hat\sigma^2+\bar X_n^2$。
4. **均匀分布 $U[0,\theta]$ vs. $U(0,\theta)$（Example 7.5.7 & 7.5.8）**：似然 $f_n(\mathbf x\mid\theta)=\frac{1}{\theta^n}\mathbf 1_{\{\theta\ge\max x_i\}}$ 是 $\theta$ 的严格减函数，故应取允许的最小 $\theta$：
   - 闭区间 $[0,\theta]$：$\theta$ 可取到下界，故 $\boxed{\hat\theta=\max\{X_1,\dots,X_n\}}$（同理左端点未知时取 $\min X_i$）；
   - 开区间 $(0,\theta)$：要求严格不等式 $\theta>\max x_i$，下确界取不到，故 **MLE 不存在**。
5. **泊松分布 $\operatorname{Pois}(\theta)$（$\theta>0$，EX. 7.5.5）**：$\ell(\theta)=-n\theta+S\ln\theta+C$（$S=\sum x_i$）。
   - 若 $S\ge 1$：$\ell'(\theta)=-n+S/\theta=0\implies\hat\theta=\bar X_n$，且 $\ell''(\theta)=-S/\theta^2<0$ 为严格极大值；
   - 若全观测为 $0$（$S=0$）：$\ell(\theta)=-n\theta$ 在 $(0,\infty)$ 上严格递减，上确界在 $\theta\to 0^+$ 处趋于 $0$ 但 $0\notin(0,\infty)$，故 **MLE 不存在**。

#### 例题 7-6：均值估计量的无偏性与有效性比较（下册 Slide 7 Exercise）

**题目**：$X_1,X_2,X_3$ 为来自均值 $\mu$、方差 $\sigma^2$ 总体的随机样本。考察 4 个估计量：(1) $\bar X$；(2) $X_1$；(3) $X_1+X_2$；(4) $0.1X_1+0.2X_2+0.7X_3$。哪些无偏？哪个最优？

**解答**：
- 检验无偏性：$E(\bar X)=\mu$（无偏）；$E(X_1)=\mu$（无偏）；$E(X_1+X_2)=2\mu\neq\mu$（**有偏**）；$E(0.1X_1+0.2X_2+0.7X_3)=(0.1+0.2+0.7)\mu=\mu$（无偏）。
- 比较三个无偏估计量的方差（有效性）：
  - $\operatorname{Var}(\bar X)=\frac{1}{3}\sigma^2\approx 0.333\sigma^2$；
  - $\operatorname{Var}(X_1)=\sigma^2$；
  - $\operatorname{Var}(0.1X_1+0.2X_2+0.7X_3)=(0.01+0.04+0.49)\sigma^2=0.54\sigma^2$。
- **结论**：(1)(2)(4) 均无偏，其中 **$\bar X$ 方差最小，是最优估计量**（一般地，线性无偏组合 $\sum w_iX_i\ (\sum w_i=1)$ 在等权重 $w_i=1/n$ 时方差最小）。

#### 例题 7-7：泊松分布方差的无穷多个无偏估计量（Example 8.7.5，下册 Slide 10）

**题目**：样本来自 $\operatorname{Pois}(\theta)$，其均值与方差均为 $\theta$。说明为何有无穷多个无偏估计量。

**解答**：因 $E(\bar X_n)=\theta$ 且 $E(S^2)=\theta$，对任意实常数 $\alpha\in(-\infty,\infty)$，线性组合 $\delta_\alpha=\alpha\bar X_n+(1-\alpha)S^2$ 均满足 $E(\delta_\alpha)=\alpha\theta+(1-\alpha)\theta=\theta$，全部无偏。

---

## 第 8 章：抽样分布与置信区间（Sampling Distribution & Confidence Intervals）

> **课件主线**：抽样分布定义 → 四大典型抽样分布（正态、$\chi^2$、$t$、$F$）与自由度概念 → 正态总体抽样分布两大核心定理 → 双侧与单侧置信区间 → 枢轴变量（Pivotal）一般方法。

### 8.1 抽样分布与四大典型分布（Topic 8-1）

**抽样分布（Definition 8.1.1）**：统计量 $T=r(X_1,\dots,X_n)$（或含参数 $\theta$ 的函数）在给定参数 $\theta$ 下的概率分布，刻画抽样前统计量的取值规律。

![四大抽样分布的构造关系与双侧置信区间示意](<../_assets/probability-theory/ch8-sampling-structure-ci.png>)

#### 1. 卡方分布 $\chi^2(m)$（Chi-Square Distribution，下册 Slide 13–14）

- **结构构造（Theorem 8.2.3 & Corollary 8.2.1）**：若 $X_1,\dots,X_m\stackrel{\text{i.i.d.}}{\sim} N(0,1)$，则它们的平方和

$$
\boxed{Y=\sum_{i=1}^m X_i^2 \sim \chi^2(m)}
$$

称为自由度为 $m$ 的卡方分布。特别地，若 $X\sim N(0,1)$，则 $X^2\sim\chi^2(1)$（例如 $\frac{(\bar X-\mu)^2}{\sigma^2/n}\sim\chi^2(1)$）。
- **可加性（Theorem 8.2.2）**：若 $Y_1,\dots,Y_k$ 相互独立且 $Y_i\sim\chi^2(m_i)$，则 $\sum_{i=1}^k Y_i\sim\chi^2(\sum_{i=1}^k m_i)$（由标准正态平方和的合并直接推得）。
- **期望与方差推导（Theorem 8.2.1）**：对单个 $Z\sim N(0,1)$，$E(Z^2)=\operatorname{Var}(Z)+0=1$；利用标准正态四阶矩 $E(Z^4)=3$（可由 MGF $\psi(t)=e^{t^2/2}$ 展开四阶项推得），得 $\operatorname{Var}(Z^2)=E(Z^4)-[E(Z^2)]^2=3-1=2$。由独立可加性立得：

$$
\boxed{E[\chi^2(m)]=m,\qquad \operatorname{Var}[\chi^2(m)]=2m.}
$$

- **自由度（Degrees of Freedom，$d_f=n-k$）**：构造统计量时可自由取值的独立变量个数，等于样本量 $n$ 减去线性约束（或已代入的其他统计量）个数 $k$。例如 $\bar X$ 自由度为 $n$；而 $S^2=\frac{1}{n-1}\sum(X_i-\bar X)^2$ 因存在约束 $\sum(X_i-\bar X)=0$，自由度为 $n-1$。

#### 2. $t$ 分布（Student's $t$ Distribution，Definition 8.4.1，下册 Slide 15–16）

设 $Z\sim N(0,1)$、$Y\sim\chi^2(m)$ 且 **$Z$ 与 $Y$ 相互独立**，则

$$
\boxed{T=\frac{Z}{\sqrt{Y/m}}\sim t(m).}
$$

- 密度函数关于 $0$ 对称，尾部比标准正态更厚（$t(1)$ 即为柯西分布）；
- **大样本逼近**：当自由度较大（如 $n>45$）时，由大数定律 $Y/m\xrightarrow{p} 1$，故 $t(m)$ 逼近标准正态分布 $N(0,1)$。

![t 分布与标准正态分布及卡方分布密度曲线对比](<../_assets/probability-theory/ch8-sampling-distributions.png>)

#### 3. $F$ 分布（Definition 9.7.1，下册 Slide 17）

设 $Y\sim\chi^2(m)$、$W\sim\chi^2(n)$ 且 **$Y$ 与 $W$ 相互独立**，则两者各自除以自由度后的比值服从自由度为 $(m,n)$ 的 $F$ 分布：

$$
\boxed{F=\frac{Y/m}{W/n}=\frac{nY}{mW}\sim F(m,n).}
$$

### 8.2 正态总体的抽样分布核心定理（Topic 8-2，下册 Slide 18）

设 $X_1,\dots,X_n\stackrel{\text{i.i.d.}}{\sim} N(\mu,\sigma^2)$，记 $\bar X_n=\frac1n\sum X_i$，无偏样本标准差 $\sigma'=S=\sqrt{\frac{1}{n-1}\sum_{i=1}^n (X_i-\bar X_n)^2}$：

1. **Theorem 8.3.1（三大核心结论）**：
   - $\bar X_n$ 与样本方差 $\sum_{i=1}^n(X_i-\bar X_n)^2$ **相互独立**；
   - $\bar X_n\sim N(\mu,\sigma^2/n)$；
   - $\boxed{\dfrac{(n-1)S^2}{\sigma^2}=\dfrac{\sum_{i=1}^n (X_i-\bar X_n)^2}{\sigma^2}\sim \chi^2(n-1)}$。
2. **Theorem 8.4.2（方差未知时的均值 $t$ 统计量推导）**：
   令 $Z=\dfrac{\bar X_n-\mu}{\sigma/\sqrt n}\sim N(0,1)$，$Y=\dfrac{(n-1)S^2}{\sigma^2}\sim\chi^2(n-1)$。由 Theorem 8.3.1 知 $Z$ 与 $Y$ 独立，代入 $t$ 分布定义并消去未知的 $\sigma$：

$$
T=\frac{Z}{\sqrt{Y/(n-1)}}=\frac{(\bar X_n-\mu)/(\sigma/\sqrt n)}{\sqrt{S^2/\sigma^2}}=\boxed{\frac{\sqrt n(\bar X_n-\mu)}{\sigma'}\sim t(n-1).}
$$

### 8.3 置信区间与枢轴变量法（Topic 8-3，下册 Slide 19–33）

#### 1. 置信区间的定义与正确理解

对未知函数 $g(\theta)$，若两个统计量 $A\le B$ 对所有 $\theta$ 满足 $\Pr(A<g(\theta)<B)\ge\gamma$（取等号时称为**精确（exact）置信区间**），称随机区间 $(A,B)$ 为置信水平 $\gamma$（或 $100\gamma\%$）的置信区间。代入观测样本算出的具体数值区间 $(a,b)$ 称为置信区间的**观测值**。

> **概念辨析**：随机的是**区间端点 $(A,B)$**，而不是固定常数 $g(\theta)$；“$95\%$ 置信区间”指重复抽样构造出的随机区间中有 $95\%$ 会覆盖真值 $g(\theta)$。

#### 2. 正态总体均值 $\mu$ 的双侧与单侧置信区间推导（Theorem 8.5.1 & 8.5.2）

利用枢轴变量 $T=\dfrac{\sqrt n(\bar X_n-\mu)}{\sigma'}\sim t(n-1)$（记 $T_{n-1}^{-1}(p)$ 为 $t(n-1)$ 的下 $p$ 分位数，满足 $\Pr(T\le c)=p$）：

- **双侧精确置信区间（Theorem 8.5.1）**：由对称性，取 $c=T_{n-1}^{-1}\!\left(\frac{1+\gamma}{2}\right)$ 使 $\Pr(-c<T<c)=\gamma$，反解 $\mu$ 得：

$$
\boxed{A=\bar X_n-T_{n-1}^{-1}\!\left(\frac{1+\gamma}{2}\right)\frac{\sigma'}{\sqrt n},\qquad B=\bar X_n+T_{n-1}^{-1}\!\left(\frac{1+\gamma}{2}\right)\frac{\sigma'}{\sqrt n}.}
$$

- **单侧精确置信限（Theorem 8.5.2）**：
  - 置信下限 $(A,\infty)$：令 $\Pr(T<T_{n-1}^{-1}(\gamma))=\gamma$，反解得 $\boxed{A=\bar X_n-T_{n-1}^{-1}(\gamma)\frac{\sigma'}{\sqrt n}}$；
  - 置信上限 $(-\infty,B)$：令 $\Pr(T>-T_{n-1}^{-1}(\gamma))=\gamma$，反解得 $\boxed{B=\bar X_n+T_{n-1}^{-1}(\gamma)\frac{\sigma'}{\sqrt n}}$。

#### 3. 枢轴变量一般方法（Pivotal Quantity，Theorem 8.5.3）

**枢轴变量 $V(\mathbf X,\theta)$**：同时含样本 $\mathbf X$ 与未知参数 $\theta$，但其**分布完全不依赖 $\theta$** 的随机变量。设 $V$ 的连续 c.d.f. 为 $G$，若可反解出 $g(\theta)=r(V,\mathbf X)$ 且 $r(v,\mathbf x)$ 关于 $v$ 严格递增，任取 $\gamma_2-\gamma_1=\gamma$，由 $\Pr(G^{-1}(\gamma_1)<V<G^{-1}(\gamma_2))=\gamma$ 直接得精确置信区间：

$$
\boxed{A=r\big(G^{-1}(\gamma_1),\mathbf X\big),\qquad B=r\big(G^{-1}(\gamma_2),\mathbf X\big)}
$$

（若 $r$ 关于 $v$ 严格递减，则 $A,B$ 互换）。

### 第 8 章典型例题与详细解释

#### 例题 8-1：人工增雨 95% 双侧与 90% 单侧置信区间（Example 8.5.3, 8.5.5, 8.5.6，下册 Slide 22, 25, 29）

**题目**：人工增雨对数降雨量样本量 $n=26$，测得 $\bar x_n=5.134$，无偏样本标准差 $\sigma'=1.600$。
1. 求 $\mu$ 的 $95\%$ 双侧置信区间（自由度 $25$，$T_{25}^{-1}(0.975)=2.060$，故 $2.060/\sqrt{26}\approx 0.404$）：
   - $a=5.134-0.404\times 1.600=\boxed{4.488}$，$b=5.134+0.404\times 1.600=\boxed{5.780}$。区间 $(4.488,5.780)$ 整体高于未增雨均值 $4$，支持增雨有效。
2. 求 $\mu$ 的 $90\%$ 单侧置信下限（$T_{25}^{-1}(0.9)=1.316$）：
   - $a=5.134-1.316\times\dfrac{1.600}{\sqrt{26}}=\boxed{4.727}$，即单侧区间 $(4.727,\infty)$。

#### 例题 8-2：奶酪乳酸浓度的 90% 置信区间（Example 8.5.4，下册 Slide 23–24）

**题目**：测得 $n=10$ 个奶酪样本乳酸浓度为 `0.86, 1.53, 1.57, 1.81, 0.99, 1.09, 1.29, 1.78, 1.29, 1.58`，求均值 $\mu$ 的 $90\%$ 置信区间。

**解答**：算得 $\bar x_n=1.379$，$\sigma'=0.3277$。自由度 $n-1=9$，分位点 $p=(1+0.9)/2=0.95$，查表得 $c=T_9^{-1}(0.95)=1.833$：

$$
1.379\pm 1.833\times\frac{0.3277}{\sqrt{10}} \implies \boxed{(1.189,\ 1.569)}.
$$

#### 例题 8-3：正态总体方差 $\sigma^2$ 的枢轴变量与置信区间（Example 8.5.8，下册 Slide 33）

**题目**：设 $X_1,\dots,X_n\stackrel{\text{i.i.d.}}{\sim} N(\mu,\sigma^2)$，构造 $\sigma^2$ 的精确 $\gamma$ 置信区间。

**解答**：由 Theorem 8.3.1，取枢轴变量 $V=\dfrac{S_0^2}{\sigma^2}\sim\chi^2(n-1)$（其中 $S_0^2=\sum_{i=1}^n (X_i-\bar X_n)^2$），其分布不依赖 $(\mu,\sigma^2)$。取 $\chi^2(n-1)$ 的下分位点 $c_1=G^{-1}(\frac{1-\gamma}{2})$ 与 $c_2=G^{-1}(\frac{1+\gamma}{2})$，由 $\Pr(c_1<\frac{S_0^2}{\sigma^2}<c_2)=\gamma$ 取倒数（不等号反向）即得：

$$
\boxed{\left(\frac{\sum_{i=1}^n(X_i-\bar X_n)^2}{c_2},\ \frac{\sum_{i=1}^n(X_i-\bar X_n)^2}{c_1}\right).}
$$

## 第 9 章：假设检验（Testing Hypotheses）

> **课件主线**：假设检验基本思想（小概率原理）与原假设/备择假设 → 简单假设与复合假设、单边与双边检验 → 检验统计量、拒绝域与功效函数 → 两类错误（弃真 vs. 纳伪）、显著性水平与检验的势（Size） → $p$-value 及其计算 → 单正态总体均值检验（已知方差 $Z$ 检验 vs. 未知方差单样本 $t$ 检验） → 双独立正态总体比较（等方差双样本 $t$ 检验与两方差齐性 $F$ 检验）。

![第 9 章：正态总体参数假设检验方法与统计量选择结构图](<../_assets/probability-theory/ch9-testing-taxonomy.png>)

### 9.1 假设检验的基本概念、功效函数与 $p$-value（Section 9-1）

#### 1. 问题设定与小概率原理（Slide 2–6）

- **假设检验问题（Problem of Testing Hypotheses）**：未知参数 $\theta\in\Omega$，将参数空间划分为两个**互不相交**的非空子集 $\Omega_0$ 与 $\Omega_1$（满足 $\Omega_0\cap\Omega_1=\varnothing$ 且 $\Omega_0\cup\Omega_1=\Omega$）。统计推断的目标是根据样本数据在以下两个互斥命题中二选一：
  - **原假设（Null Hypothesis）** $H_0:\ \theta\in\Omega_0$；
  - **备择假设（Alternative Hypothesis）** $H_1:\ \theta\in\Omega_1$。
- **决策术语（Slide 6）**：做决策的规则称为**检验方法（Test Procedure / Test）**。若判定 $\theta\in\Omega_1$，称为**拒绝 $H_0$（Reject $H_0$）**；若判定 $\theta\in\Omega_0$，则必须表述为**不拒绝 $H_0$（Not to Reject $H_0$）**（注意严谨措辞：不说“接受 $H_0$”，因为样本只能提供是否足以推翻 $H_0$ 的证据）。
- **推断逻辑——小概率原理（Principle of Rare Event，Slide 3–4）**：概率很小的事件（小概率事件）在**单次随机试验**中几乎不可能发生。先假设 $H_0$ 为真，若在此前提下观测到了极小概率才会出现的极端样本，说明“小概率事件竟在一次试验中发生”，从而反证 $H_0$ 不可信，应当拒绝 $H_0$。

#### 2. 简单假设 vs. 复合假设、单边 vs. 双边假设（Slide 9–10）

- **简单假设（Simple Hypothesis）**：若子集 $\Omega_i$ 仅包含参数 $\theta$ 的**唯一取值**（如 $H_0:\ \theta=\theta_0$，Eq. 9.1.1），则称 $H_i$ 为简单假设；
- **复合假设（Composite Hypothesis）**：若 $\Omega_i$ 包含**多于一个**参数值（如 $H_1:\ \theta\neq\theta_0$、$H_0:\ \theta\le\theta_0$，或在存在冗余参数 $\sigma^2$ 时的 $H_0:\ \mu=\mu_0$），则称 $H_i$ 为复合假设。
- **单边与双边假设（One-Sided and Two-Sided Hypotheses）**：对一维参数 $\theta$：
  - **单边（单尾）假设**：$H_0:\ \theta\le\theta_0\ \text{vs.}\ H_1:\ \theta>\theta_0$，或 $H_0:\ \theta\ge\theta_0\ \text{vs.}\ H_1:\ \theta<\theta_0$（习惯上将等号归入原假设 $H_0$）；
  - **双边（双尾）假设**：$H_0:\ \theta=\theta_0\ \text{vs.}\ H_1:\ \theta\neq\theta_0$。

#### 3. 临界域、检验统计量与拒绝域（Slide 11–13）

- **临界域（Critical Region）**：在全部样本向量空间 $S$ 中，导致拒绝 $H_0$ 的样本子集 $S_1$（对应不拒绝域 $S_0=S_1^c$）。
- **检验统计量与拒绝域（Test Statistic & Rejection Region，Slide 13）**：实际中常构造不含未知参数的样本函数 $T=r(\mathbf X)$（称为**检验统计量**，是一个随机变量），并指定实数集子集 $R\subset\mathbb R$（称为**拒绝域**），使检验规则简化为：**当且仅当 $T\in R$ 时拒绝 $H_0$**。

#### 4. 功效函数、两类错误与检验水平（Slide 15–27）

- **功效函数（Power Function，Eq. 9.1.4–9.1.5）**：对检验方法 $\delta$，将其在真实参数为 $\theta\in\Omega$ 时**拒绝 $H_0$ 的概率**定义为 $\theta$ 的函数：

$$
\boxed{\pi(\theta\mid\delta)=\Pr(\mathbf X\in S_1\mid\theta)=\Pr(T\in R\mid\theta),\qquad \theta\in\Omega.}
$$

- **两类错误（Type I / II Error，Slide 18–19）**：

| 客观真实情况 \ 统计决策 | 不拒绝 $H_0$（$\mathbf X\in S_0$） | 拒绝 $H_0$（$\mathbf X\in S_1$） |
| --- | --- | --- |
| **$H_0$ 为真（$\theta\in\Omega_0$）** | 正确决策（概率 $1-\pi(\theta\mid\delta)$） | **第一类错误（Type I Error，弃真）**<br>错误概率 $=\pi(\theta\mid\delta)$ |
| **$H_1$ 为真（$\theta\in\Omega_1$）** | **第二类错误（Type II Error，纳伪）**<br>错误概率 $=1-\pi(\theta\mid\delta)$ | 正确决策（**检验功效 / Power** $=\pi(\theta\mid\delta)$） |

- **权衡原则与显著性水平（Level / Size，Eq. 9.1.6–9.1.7，Slide 20, 23）**：
  - 理想检验希望在 $\Omega_0$ 上 $\pi(\theta\mid\delta)$ 尽可能小（低弃真率），在 $\Omega_1$ 上 $\pi(\theta\mid\delta)$ 尽可能大（高功效）；但样本量 $n$ 固定时两者此消彼长（缩小拒绝域会降低第一类错误，却会增大第二类错误）。
  - **Neyman–Pearson 权衡准则**：优先控制更严重的**第一类错误**，预先给定较小的上界 $\alpha_0\in(0,1)$（如 $0.05$ 或 $0.01$），要求：

$$
\boxed{\pi(\theta\mid\delta)\le \alpha_0,\qquad \forall\theta\in\Omega_0.}
$$

  - 满足上式的检验 $\delta$ 称为**显著性水平为 $\alpha_0$ 的检验（a level $\alpha_0$ test）**；而 $\delta$ 在 $H_0$ 下的**最大第一类错误概率**称为该检验的**势 / 大小（Size）**：

$$
\boxed{\alpha(\delta)=\sup_{\theta\in\Omega_0}\pi(\theta\mid\delta).}
$$

  - **推论（Corollary 9.1.1）**：$\delta$ 是水平 $\alpha_0$ 检验 $\iff \alpha(\delta)\le\alpha_0$。特别地，当 $H_0:\ \theta=\theta_0$ 为**简单原假设**时，$\Omega_0=\{\theta_0\}$ 只有一个点，无需取上确界，直接有 $\alpha(\delta)=\pi(\theta_0\mid\delta)$。
  - **易错辨析（Slide 20 Note）**：$\alpha_0$ 是**条件概率上界** $\sup_{\theta\in\Omega_0}\Pr(\mathbf X\in S_1\mid\theta)$，即“已知 $H_0$ 为真时误拒 $H_0$ 的最大概率”，**绝不等于**“$H_0$ 为真的概率 $\Pr(\theta\in\Omega_0)$”（在频率学派框架下 $\Pr(\theta\in\Omega_0)$ 是不可知的常数 $0$ 或 $1$）。

#### 5. 提出假设检验的实战三步法（Slide 30）

1. **建立原假设与备择假设**：
   - 若提问者**没有**先验经验或理论倾向（仅关心是否与标准值有差异），将**等号**设在原假设 $H_0$（如 $H_0:\theta=\theta_0$ vs. $H_1:\theta\neq\theta_0$）；
   - 若实验者**有**先验经验或希望证实的新理论，应将**自己想证实的猜想/怀疑**设为**备择假设 $H_1$**，把对立面（含等号）设为 $H_0$——因为把“错误支持新理论”定为第一类错误，可利用 $\alpha_0$ 严格控制虚假宣称的风险（见例 9.1.6）。
2. **选取检验统计量与拒绝域**：针对未知参数 $\theta$ 构造合适统计量 $T$，并在给定显著性水平 $\alpha_0$ 下依据 $T$ 的抽样分布确定拒绝域 $R$（使 $\sup_{\theta\in\Omega_0}\Pr(T\in R\mid\theta)\le\alpha_0$）。
3. **代入样本做决策**：假设 $H_0$ 成立并将 $\theta$ 替换为 $H_0$ 边界等号处的取值，计算统计量的样本观测值 $t_{\mathrm{obs}}$；若 $t_{\mathrm{obs}}\in R$，则拒绝 $H_0$，否则不拒绝 $H_0$。

#### 6. $p$-value（观测显著性水平，Slide 33–36）

- **定义（Slide 35）**：给定样本观测数据与检验族后，**$p$-value 是使得我们依据当前观测数据恰好拒绝 $H_0$ 的最小显著性水平 $\alpha_0$**，因此也称为**观测显著性水平（Observed Level of Significance）**。
- **决策等价性**：对于任意预先设定的显著性水平 $\alpha_0$：

$$
\boxed{\text{在水平 }\alpha_0\text{ 下拒绝 }H_0 \quad\Longleftrightarrow\quad p\text{-value}\le \alpha_0\quad(\text{课件 Slide 36 记 } p\text{-value}<\alpha_0).}
$$

- **通用计算公式（Eq. 9.1.2，Slide 36）**：若检验族 $\delta_c$ 具有“当 $T\ge c$ 时拒绝 $H_0$”的形式，且观测到 $T=t_{\mathrm{obs}}$，则 $p$-value 等于以观测值 $t_{\mathrm{obs}}$ 为临界值时的检验大小（Size）：

$$
\boxed{p\text{-value}=\sup_{\theta\in\Omega_0}\pi(\theta\mid\delta_{t_{\mathrm{obs}}})=\sup_{\theta\in\Omega_0}\Pr(T\ge t_{\mathrm{obs}}\mid\theta).}
$$

  （注意区分随机变量 $T$ 与具体样本观测值 $t_{\mathrm{obs}}$！）

![双边检验与单边左尾检验拒绝域及 p-value 示意图](<../_assets/probability-theory/ch9-rejection-regions.png>)

---

### 9.2 单正态总体均值检验：$Z$ 检验与单样本 $t$ 检验（Section 9-1 & 9-2）

设 $X_1,\dots,X_n\stackrel{\text{i.i.d.}}{\sim} N(\mu,\sigma^2)$，欲检验关于均值 $\mu$ 的假设。

#### 1. 方差 $\sigma^2$ 已知：$Z$ 检验（$U$ 检验，Slide 28, 37–43）

当 $\mu=\mu_0$ 时，标准化统计量 $U=\dfrac{\sqrt n(\bar X_n-\mu_0)}{\sigma}\sim N(0,1)$（Eq. 9.1.10）。在显著性水平 $\alpha_0$ 下（记 $u_\gamma=\Phi^{-1}(1-\gamma)$ 为标准正态上 $\gamma$ 分位数，满足 $\Pr(Z>u_\gamma)=\gamma$）：

| 假设形式（$H_0$ vs. $H_1$） | 水平 $\alpha_0$ 的拒绝域 $R$ | 观测值为 $u_{\mathrm{obs}}$ 时的 $p$-value |
| --- | --- | --- |
| **双边检验**：$H_0:\mu=\mu_0\ \text{vs.}\ H_1:\mu\neq\mu_0$ | $|U|\ge u_{\alpha_0/2}=\Phi^{-1}(1-\alpha_0/2)$ | $2\big[1-\Phi(|u_{\mathrm{obs}}|)\big]$（等价于 Slide 41 分段式） |
| **左尾检验**：$H_0:\mu\ge\mu_0\ \text{vs.}\ H_1:\mu<\mu_0$ | $U\le -u_{\alpha_0}=\Phi^{-1}(\alpha_0)$ | $\Phi(u_{\mathrm{obs}})$ |
| **右尾检验**：$H_0:\mu\le\mu_0\ \text{vs.}\ H_1:\mu>\mu_0$ | $U\ge u_{\alpha_0}=\Phi^{-1}(1-\alpha_0)$ | $1-\Phi(u_{\mathrm{obs}})$ |

> **为什么复合原假设 $H_0:\mu\ge\mu_0$ 与简单原假设 $H_0:\mu=\mu_0$ 在左尾检验中有相同拒绝域？（Slide 42）**
> 若真值 $\mu>\mu_0$，则统计量 $U=\frac{\sqrt n(\bar X_n-\mu_0)}{\sigma}=\frac{\sqrt n(\bar X_n-\mu)}{\sigma}+\frac{\sqrt n(\mu-\mu_0)}{\sigma}$ 整体向右平移，$\Pr(U\le -u_{\alpha_0}\mid\mu)<\Pr(U\le -u_{\alpha_0}\mid\mu_0)=\alpha_0$。因此功效函数在 $\Omega_0=[\mu_0,\infty)$ 上的最大值恰好在边界 $\mu=\mu_0$ 处取到，只需按边界 $\mu=\mu_0$ 定临界值即可保证整个 $\Omega_0$ 上第一类错误 $\le\alpha_0$。

#### 2. 方差 $\sigma^2$ 未知：单样本 $t$ 检验（Section 9-2，Slide 45–56）

当 $\mu$ 与 $\sigma^2$ **均未知**时，用无偏样本标准差 $\sigma'=S=\sqrt{\frac{1}{n-1}\sum_{i=1}^n(X_i-\bar X_n)^2}$ 替代 $\sigma$，构造**单样本 $t$ 统计量（Eq. 9.5.2）**：

$$
\boxed{U=\frac{\sqrt n(\bar X_n-\mu_0)}{\sigma'}.}
$$

由第 8 章 Theorem 8.4.2，当 $\mu=\mu_0$ 时，$U\sim t(n-1)$（分布**完全不依赖未知参数 $\sigma^2$**）。记 $T_{n-1}(\cdot)$ 为 $t(n-1)$ 的 c.d.f.，$T_{n-1}^{-1}(p)$ 为其下 $p$ 分位数：

| 假设形式 | 水平 $\alpha_0$ 的拒绝域 | 观测值为 $u_{\mathrm{obs}}$ 时的 $p$-value（Theorem 9.5.2） |
| --- | --- | --- |
| **右尾**：$H_0:\mu\le\mu_0\ \text{vs.}\ H_1:\mu>\mu_0$（Eq. 9.5.1） | $U\ge T_{n-1}^{-1}(1-\alpha_0)$ | $1-T_{n-1}(u_{\mathrm{obs}})$ |
| **左尾**：$H_0:\mu\ge\mu_0\ \text{vs.}\ H_1:\mu<\mu_0$（Eq. 9.5.3） | $U\le T_{n-1}^{-1}(\alpha_0)=-T_{n-1}^{-1}(1-\alpha_0)$ | $T_{n-1}(u_{\mathrm{obs}})$ |
| **双边**：$H_0:\mu=\mu_0\ \text{vs.}\ H_1:\mu\neq\mu_0$ | $|U|\ge T_{n-1}^{-1}(1-\alpha_0/2)$ | $2\big[1-T_{n-1}(|u_{\mathrm{obs}}|)\big]$ |

**单样本 $t$ 检验的性质（Theorem 9.5.1 & Corollary 9.5.1，无偏性，Slide 50–51）**：以右尾检验 $H_0:\mu\le\mu_0\ \text{vs.}\ H_1:\mu>\mu_0$ 为例，其功效函数 $\pi(\mu,\sigma^2\mid\delta)$ 满足：
1. 在边界 $\mu=\mu_0$ 处，$\pi(\mu_0,\sigma^2\mid\delta)=\alpha_0$；
2. 在原假设内部 $\mu<\mu_0$ 时，$\pi(\mu,\sigma^2\mid\delta)<\alpha_0$（故检验大小 $\alpha(\delta)=\alpha_0$）；
3. 在备择假设 $\mu>\mu_0$ 时，$\pi(\mu,\sigma^2\mid\delta)>\alpha_0$（拒绝 $H_0$ 的概率严格高于所有 $H_0$ 点，称为**无偏检验 Unbiased Test**）；
4. 极限一致性：当 $\mu\to-\infty$ 时 $\pi\to 0$；当 $\mu\to+\infty$ 时 $\pi\to 1$（左尾检验方向恰好相反）。

---

### 9.3 双独立正态总体比较：双样本 $t$ 检验与 $F$ 检验（Section 9-2 & 9-3）

设 $X_1,\dots,X_m\stackrel{\text{i.i.d.}}{\sim} N(\mu_1,\sigma_1^2)$ 与 $Y_1,\dots,Y_n\stackrel{\text{i.i.d.}}{\sim} N(\mu_2,\sigma_2^2)$ 是两个**相互独立**的正态随机样本，定义各自的样本均值与**离差平方和（注意未除以自由度）**（Eq. 9.6.2）：

$$
\bar X_m=\frac{1}{m}\sum_{i=1}^m X_i,\quad \bar Y_n=\frac{1}{n}\sum_{i=1}^n Y_i,\qquad
S_X^2=\sum_{i=1}^m (X_i-\bar X_m)^2,\quad S_Y^2=\sum_{i=1}^n (Y_i-\bar Y_n)^2.
$$

> **符号易错提醒**：课件 Eq. (9.6.2) 中 $S_X^2$ 与 $S_Y^2$ 定义为**离差平方和**（不含分母 $m-1$ 和 $n-1$），因此对应的无偏样本方差为 $S_X^2/(m-1)$ 与 $S_Y^2/(n-1)$！

#### 1. 两总体方差已知时的均值比较思路（Slide 60 补充）

若 $\sigma_1^2,\sigma_2^2$ 均已知（无论是否相等），由第 5 章独立正态线性组合定理知 $\bar X_m-\bar Y_n\sim N\!\left(\mu_1-\mu_2,\ \frac{\sigma_1^2}{m}+\frac{\sigma_2^2}{n}\right)$。在 $\mu_1=\mu_2$ 时标准化得：

$$
Z=\frac{\bar X_m-\bar Y_n}{\sqrt{\frac{\sigma_1^2}{m}+\frac{\sigma_2^2}{n}}}\sim N(0,1),
$$

直接按标准正态做 $Z$ 检验即可。

#### 2. 两总体方差未知但相等（$\sigma_1^2=\sigma_2^2=\sigma^2$）：双样本 $t$ 检验（Theorem 9.6.1–9.6.3）

欲检验两均值之差，例如 $H_0:\ \mu_1\le\mu_2\ \text{vs.}\ H_1:\ \mu_1>\mu_2$（Eq. 9.6.1）或 $H_0:\ \mu_1\ge\mu_2\ \text{vs.}\ H_1:\ \mu_1<\mu_2$（Eq. 9.6.7）。

**双样本 $t$ 统计量（Eq. 9.6.3）**：

$$
\boxed{U=\frac{\sqrt{m+n-2}\,(\bar X_m-\bar Y_n)}{\sqrt{\dfrac{1}{m}+\dfrac{1}{n}}\,\sqrt{S_X^2+S_Y^2}}.}
$$

**完整证明（Theorem 9.6.1，Slide 60–61）**：假设 $\mu_1=\mu_2$，构造两个随机变量：

$$
Z=\frac{\bar X_m-\bar Y_n}{\sqrt{\frac{1}{m}+\frac{1}{n}}\,\sigma},\qquad W=\frac{S_X^2+S_Y^2}{\sigma^2}=\frac{S_X^2}{\sigma^2}+\frac{S_Y^2}{\sigma^2}.
$$

1. 由样本独立性，$(\bar X_m,S_X^2)$ 与 $(\bar Y_n,S_Y^2)$ 相互独立；再由第 8 章 Theorem 8.3.1，$\bar X_m$ 与 $S_X^2$ 独立、$\bar Y_n$ 与 $S_Y^2$ 独立，故四个统计量 $\bar X_m,\bar Y_n,S_X^2,S_Y^2$ **相互独立**，从而 $Z$ 与 $W$ 独立；
2. 当 $\mu_1=\mu_2$ 时，$\bar X_m-\bar Y_n\sim N\!\left(0,\left(\frac{1}{m}+\frac{1}{n}\right)\sigma^2\right)$，故 $Z\sim N(0,1)$；
3. 由 Theorem 8.3.1，$\frac{S_X^2}{\sigma^2}\sim\chi^2(m-1)$，$\frac{S_Y^2}{\sigma^2}\sim\chi^2(n-1)$ 且独立，由卡方分布可加性得 $W\sim\chi^2(m+n-2)$；
4. 代入 $t$ 分布定义（消去未知 $\sigma$）即证得：

$$
U=\frac{Z}{\sqrt{W/(m+n-2)}}\sim t(m+n-2).
$$

**检验法则与性质（Theorem 9.6.2 & 9.6.3，Slide 62–63）**：
- 对右尾 $H_0:\mu_1\le\mu_2\ \text{vs.}\ H_1:\mu_1>\mu_2$：当 $U\ge T_{m+n-2}^{-1}(1-\alpha_0)$ 时拒绝 $H_0$，$p\text{-value}=1-T_{m+n-2}(u_{\mathrm{obs}})$；
- 对左尾 $H_0:\mu_1\ge\mu_2\ \text{vs.}\ H_1:\mu_1<\mu_2$：当 $U\le T_{m+n-2}^{-1}(\alpha_0)$ 时拒绝 $H_0$，$p\text{-value}=T_{m+n-2}(u_{\mathrm{obs}})$；
- 对双边 $H_0:\mu_1=\mu_2\ \text{vs.}\ H_1:\mu_1\neq\mu_2$：当 $|U|\ge T_{m+n-2}^{-1}(1-\alpha_0/2)$ 时拒绝 $H_0$，$p\text{-value}=2[1-T_{m+n-2}(|u_{\mathrm{obs}}|)]$。
- 该检验具有精确检验大小 $\alpha_0$，且为**无偏检验**（功效函数仅依赖均值差 $\mu_1-\mu_2$ 与 $\sigma^2$，当 $\mu_1>\mu_2$ 时功效 $>\alpha_0$）。

#### 3. 两正态总体方差比较（方差齐性检验）：$F$ 检验（Section 9-3，Slide 70–75）

当 $\mu_1,\mu_2,\sigma_1^2,\sigma_2^2$ **全部未知**时，欲检验两总体方差大小关系，例如单边右尾假设：

$$
H_0:\ \sigma_1^2\le\sigma_2^2\quad\text{vs.}\quad H_1:\ \sigma_1^2>\sigma_2^2\qquad (9.7.3).
$$

**$F$ 检验统计量（Eq. 9.7.4）**：用各自的无偏样本方差之比作为检验统计量：

$$
\boxed{V=\frac{S_X^2/(m-1)}{S_Y^2/(n-1)}.}
$$

**分布与功效函数推导（Theorem 9.7.3 & 9.7.4，Slide 73–75）**：
1. 因 $\frac{S_X^2}{\sigma_1^2}\sim\chi^2(m-1)$ 与 $\frac{S_Y^2}{\sigma_2^2}\sim\chi^2(n-1)$ 相互独立，由 $F$ 分布定义知：

$$
\frac{\sigma_2^2}{\sigma_1^2}V=\frac{[S_X^2/\sigma_1^2]/(m-1)}{[S_Y^2/\sigma_2^2]/(n-1)}\sim F(m-1,\ n-1).
$$

   特别地，在边界 $\sigma_1^2=\sigma_2^2$ 处，$\boxed{V\sim F(m-1,\ n-1)}$。
2. 记 $G_{m-1,n-1}(\cdot)$ 为 $F(m-1,n-1)$ 的 c.d.f.，取临界值 $c=G_{m-1,n-1}^{-1}(1-\alpha_0)$，拒绝域为 $V\ge c$。对任意参数组合，功效函数可精确写出：

$$
\pi(\mu_1,\mu_2,\sigma_1^2,\sigma_2^2\mid\delta)=\Pr(V\ge c)=\Pr\!\left(\frac{\sigma_2^2}{\sigma_1^2}V\ge \frac{\sigma_2^2}{\sigma_1^2}c\right)=\boxed{1-G_{m-1,n-1}\!\left(\frac{\sigma_2^2}{\sigma_1^2}c\right).}
$$

3. 由上式立得：$F$ 检验具有精确大小 $\alpha_0$（当 $\sigma_1^2=\sigma_2^2$ 时功效为 $\alpha_0$），是**无偏检验**（当 $\sigma_1^2>\sigma_2^2$ 时 $\frac{\sigma_2^2}{\sigma_1^2}c<c$，故功效 $>\alpha_0$；当 $\sigma_1^2/\sigma_2^2\to\infty$ 时功效 $\to 1$）。观测到 $V=v_{\mathrm{obs}}$ 时的 $p$-value 为：

$$
\boxed{p\text{-value}=1-G_{m-1,n-1}(v_{\mathrm{obs}}).}
$$

---

### 第 9 章典型例题与详细解释（包含 PPT 全部例题）

#### 例题 9-1：黑箱摸球引例与小概率原理（Introductory Example，Slide 3–4）

**题目**：盒中有 100 个球（非白即黑），颜色比例未知。王先生猜测盒中有 95 个白球，即提出原假设 $H_0:\ p=\Pr(\text{摸出白球})=0.95$。现随机摸出 1 球，结果竟是**黑球**！应如何判断？

**解答与思路**：
- 若 $H_0$ 为真，单次摸出黑球的概率仅为 $1-0.95=0.05$（小概率事件）；
- 根据**小概率原理**（极大似然估计也基于同一思想），小概率事件在单次观测中几乎不会发生，既然发生了，说明更可能是“盒中黑球远不止 5 个”，因此**拒绝原假设 $H_0$**。

#### 例题 9-2：古埃及头骨宽度假设建立（Example 9.1.2 & 9.1.6，Slide 7–8, 21–22）

**题目**：测定公元前 4000 年古埃及人头骨宽度（单位 $\mathrm{mm}$），建模拟合为正态分布 $N(\mu, 26)$（已知现代人平均头骨宽度约为 $140\,\mathrm{mm}$）。研究者提出经验理论：人类头骨宽度随漫长历史时期会略微**增大**，即倾向于认为古人宽度 $\mu<140$。应如何设立 $H_0$ 与 $H_1$？

**解答与解释**：
- 研究者想证实的理论是 $\mu<140$。在科学研究中，**“在事实并非如此（$\mu>140$）时错误宣称数据支持了自己的理论（$\mu<140$）”是更严重的错误**，应当将其定为**第一类错误（弃真）**以便用显著性水平 $\alpha_0$ 严格控制。
- 由于假设检验总是先假定 $H_0$ 为真，且传统上将区间端点（等号）归入原假设，故设：

$$
H_0:\ \mu\ge 140\quad(\text{复合原假设}),\qquad H_1:\ \mu<140\quad(\text{复合备择假设}).
$$

- *拓展（Slide 8）*：若方差 $\sigma^2$ 也未知，则参数为二维向量 $\theta=(\mu,\sigma^2)$，此时 $\Omega_0=[140,\infty)\times(0,\infty)$，$\Omega_1=(0,140)\times(0,\infty)$（即 Section 9.5 单样本 $t$ 检验情形）。

#### 例题 9-3：已知方差正态均值双边检验与功效函数曲线（Example 9.1.3, 9.1.5, 9.1.8, 9.1.10 & 9.1.11，Slide 11–12, 16–17, 28–29, 33–34）

**题目**：设 $X_1,\dots,X_n\stackrel{\text{i.i.d.}}{\sim} N(\mu,\sigma^2)$（$\sigma^2$ 已知），检验 $H_0:\ \mu=\mu_0\ \text{vs.}\ H_1:\ \mu\neq\mu_0$。
1. 推导检验统计量与功效函数 $\pi(\mu\mid\delta)$（Example 9.1.3 & 9.1.5）；
2. 求使检验水平恰好为 $\alpha_0$ 的临界值 $c$（Example 9.1.8）；
3. 若观测到标准化统计量 $z_{\mathrm{obs}}=2.78$，求 $p$-value 并在 $\alpha_0=0.05$ 与 $\alpha_0=0.01$ 下做决策（Example 9.1.10 & 9.1.11）。

**详细解答**：
1. **临界域与功效函数（Example 9.1.3 & 9.1.5）**：取检验统计量 $T=|\bar X_n-\mu_0|$，拒绝域 $R=[c,\infty)$（即拒绝 $H_0$ 当 $|\bar X_n-\mu_0|\ge c$）。由于 $\bar X_n\sim N(\mu,\sigma^2/n)$，对任意真实均值 $\mu$：

$$
\begin{aligned}
\pi(\mu\mid\delta)
&=\Pr(|\bar X_n-\mu_0|\ge c\mid\mu)=\Pr(\bar X_n\ge \mu_0+c\mid\mu)+\Pr(\bar X_n\le \mu_0-c\mid\mu) \\
&=\boxed{1-\Phi\!\left(\frac{\sqrt n(\mu_0+c-\mu)}{\sigma}\right)+\Phi\!\left(\frac{\sqrt n(\mu_0-c-\mu)}{\sigma}\right).}
\end{aligned}
$$

   如左图所示（取 $\mu_0=4, n=15, \sigma^2=9$，$c=1,2,3$），功效函数关于 $\mu_0=4$ 对称，在 $\mu=\mu_0$ 处取最小值，且 $c$ 越大、拒绝域越窄，整条功效曲线越低。
2. **确定临界值 $c$（Example 9.1.8）**：当 $H_0:\mu=\mu_0$ 为真时，$Y=\bar X_n-\mu_0\sim N(0,\sigma^2/n)$。由对称性，双侧尾部面积各为 $\alpha_0/2$，故 $c=\Phi^{-1}(1-\alpha_0/2)\dfrac{\sigma}{\sqrt n}$。改写为标准正态统计量 $Z=\dfrac{\sqrt n(\bar X_n-\mu_0)}{\sigma}$，即**当 $|Z|\ge\Phi^{-1}(1-\alpha_0/2)$ 时拒绝 $H_0$**。
3. **计算 $p$-value（Example 9.1.10 & 9.1.11）**：当 $\alpha_0=0.05$ 时临界值为 $\Phi^{-1}(0.975)=1.96$，观测到 $z_{\mathrm{obs}}=2.78>1.96$ 故拒绝 $H_0$。进一步求能使 $2.78\ge\Phi^{-1}(1-\alpha_0/2)$ 成立的最小 $\alpha_0$：

$$
p\text{-value}=2\big[1-\Phi(2.78)\big]=\boxed{0.0054.}
$$

   因为 $0.0054\le 0.01<0.05$，所以不仅在 $\alpha_0=0.05$ 下拒绝 $H_0$，在更严格的 $\alpha_0=0.01$ 下**同样拒绝 $H_0$**。

![例 9.1.5 正态均值双边检验与例 9.1.7 均匀分布检验的功效函数曲线](<../_assets/probability-theory/ch9-power-functions.png>)

#### 例题 9-4：人工增雨单边 $t$ 检验的假设建立（Example 9.1.4，Skip，Slide 14）

**题目**：人工增雨试验中，未催化云层对数降雨量均值为 $4$，欲检验催化云层是否显著增加降雨量，设 $H_0:\ \mu\le 4\ \text{vs.}\ H_1:\ \mu>4$（方差 $\sigma^2$ 未知）。

**解答**：构造单样本 $t$ 统计量 $U=\dfrac{\sqrt n(\bar X_n-4)}{\sigma'}$；当 $U$ 足够大（即 $\bar X_n$ 显著大于 $4$）时拒绝 $H_0$（具体计算见下节例 9-8）。

#### 例题 9-5：均匀分布 $U[0,\theta]$ 复合原假设的功效函数与检验大小（Example 9.1.7，Skip，Slide 24–26）

**题目**：$X_1,\dots,X_n\stackrel{\text{i.i.d.}}{\sim} U[0,\theta]\ (\theta>0)$，检验 $H_0:\ 3\le\theta\le 4\ \text{vs.}\ H_1:\ \theta<3\text{ 或 }\theta>4$。已知 $\theta$ 的 MLE 为 $Y_n=\max\{X_1,\dots,X_n\}$，现规定检验 $\delta$：当 $Y_n\le 2.9$ 或 $Y_n\ge 4$ 时拒绝 $H_0$。求功效函数 $\pi(\theta\mid\delta)$ 及检验大小 $\alpha(\delta)$（取 $n=68$ 计算数值）。

**详细推导**：对任意 $\theta>0$，$Y_n$ 的 c.d.f. 为 $\Pr(Y_n\le y\mid\theta)=(y/\theta)^n\ (0\le y\le\theta)$。因 $\{Y_n\le 2.9\}$ 与 $\{Y_n\ge 4\}$ 互斥，故 $\pi(\theta\mid\delta)=\Pr(Y_n\le 2.9\mid\theta)+\Pr(Y_n\ge 4\mid\theta)$，分三段讨论（图像见上方右图）：
- 当 $0<\theta\le 2.9$：$Y_n\le\theta\le 2.9$ 必然成立，故 $\pi(\theta\mid\delta)=1+0=1$；
- 当 $2.9<\theta\le 4$：$\Pr(Y_n\le 2.9\mid\theta)=(2.9/\theta)^n$，而 $Y_n\le\theta\le 4$ 故 $\Pr(Y_n\ge 4\mid\theta)=0$，于是 $\pi(\theta\mid\delta)=(2.9/\theta)^n$；
- 当 $\theta>4$：$\pi(\theta\mid\delta)=(2.9/\theta)^n+\left[1-(4/\theta)^n\right]$。

在原假设区间 $\Omega_0=[3,4]$ 上，$(2.9/\theta)^n$ 关于 $\theta$ 严格递减，故在左端点 $\theta=3$ 处取上确界：

$$
\alpha(\delta)=\sup_{3\le\theta\le 4}\pi(\theta\mid\delta)=\pi(3\mid\delta)=\left(\frac{2.9}{3}\right)^n=\left(\frac{29}{30}\right)^n.
$$

当 $n=68$ 时，$\alpha(\delta)=(29/30)^{68}\approx\boxed{0.0997}$，因此对任意 $\alpha_0\ge 0.0997$，$\delta$ 均为水平 $\alpha_0$ 检验。

#### 例题 9-6：伯努利参数的单边二项精确检验与 $p$-value（Example 9.1.9 & 9.1.12，Skip，Slide 31–32, 44）

**题目**：$X_1,\dots,X_n\stackrel{\text{i.i.d.}}{\sim}\operatorname{Bern}(p)$，检验 $H_0:\ p\le p_0\ \text{vs.}\ H_1:\ p>p_0$。令 $Y=\sum_{i=1}^n X_i\sim B(n,p)$，采用拒绝域 $Y\ge c$。取 $n=10,\ p_0=0.3,\ \alpha_0=0.1$，求临界值 $c$；若观测到 $Y=6$，求 $p$-value。

**解答**：
- $\Pr(Y\ge c\mid p)$ 是 $p$ 的增函数，故在 $p\le p_0$ 上于 $p=p_0$ 处取最大值，要求 $\Pr(Y\ge c\mid p_0)\le\alpha_0$。
- 查二项分布表（$n=10, p_0=0.3$）：$\Pr(Y\ge 6\mid p=0.3)=0.0473\le 0.1$，而 $\Pr(Y\ge 5\mid p=0.3)=0.1503>0.1$，因此必须取 $c>5$（任何 $c\in(5,6]$ 均等价，即至少出现 $6$ 次成功时拒绝 $H_0$）。
- 当观测到 $Y=6$ 时（Example 9.1.12）：

$$
p\text{-value}=\sup_{p\le 0.3}\Pr(Y\ge 6\mid p)=\Pr(Y\ge 6\mid p=0.3)=\boxed{0.0473.}
$$

#### 例题 9-7：工厂工件直径新工艺检验——双边与单边对比（Chinese Slides 例题，Slide 37–43）

**题目**：某工厂生产的工件直径标准为 $\mu_0=2\,\mathrm{cm}$。现采用新工艺生产，随机抽取 $n=100$ 个工件，测得平均直径 $\bar x=1.978\,\mathrm{cm}$，已知总体标准差不变，仍为 $\sigma=\sigma_0=0.1\,\mathrm{cm}$，设直径服从 $N(\mu,\sigma^2)$，显著性水平 $\alpha_0=0.05$。
1. 问新工艺是否引起了工件直径的**显著变化**（双边检验）？
2. 若问改变工艺后工件直径是否**不小于**原有标准（单边检验），结果如何？

**详细解答**：
1. **双边检验（$H_0:\ \mu=2\ \text{vs.}\ H_1:\ \mu\neq 2$）**：
   - 在 $H_0$ 下，检验统计量 $U=\dfrac{\bar X-2}{\sigma_0/\sqrt n}\sim N(0,1)$。给定 $\alpha_0=0.05$，双侧临界值 $u_{0.025}=1.96$，拒绝域为 $|u|\ge 1.96$（即 $|\bar x-2|\ge \frac{0.1}{10}\times 1.96=0.0196$）。
   - 代入样本观测值算得：

$$
|u_{\mathrm{obs}}|=\frac{|1.978-2|}{0.1/\sqrt{100}}=\frac{0.022}{0.01}=\boxed{2.2>1.96.}
$$

   - 小概率事件在一次抽样中竟发生，故**拒绝 $H_0$**，认为新工艺对工件直径有显著影响。此时双边 $p\text{-value}=2\Pr(U\le -2.2)=2\Phi(-2.2)\approx 0.0278<0.05$。
2. **单边左尾检验（$H_0:\ \mu\ge 2\ \text{vs.}\ H_1:\ \mu<2$）**：
   - 题干问“是否不小于原标准”，将“小于原标准 $\mu<2$”放在 $H_1$。在 $\alpha_0=0.05$ 下单侧临界值为 $-u_{0.05}=-1.645$，拒绝域为 $\bar x-2<-\frac{\sigma_0}{\sqrt n}u_{0.05}=-0.0165$（即 $u_{\mathrm{obs}}<-1.645$）。
   - 观测值 $\bar x-2=-0.022<-0.0165$（$u_{\mathrm{obs}}=-2.2<-1.645$），故**拒绝 $H_0$**，认为新工艺使工件直径显著偏小。此时单边 $p\text{-value}=\Pr(U\le -2.2)=\Phi(-2.2)\approx \boxed{0.0139}<0.05$（恰好为双边 $p$-value 的一半）。

#### 例题 9-8：新墨西哥州疗养院住院天数——单样本左尾 $t$ 检验（Example 9.5.1, 9.5.2 & 9.5.3，Slide 46, 49, 52）

**题目**：研究新墨西哥州疗养院的住院天数，建模为 $n=18$ 个来自正态分布 $N(\mu,\sigma^2)$（$\mu,\sigma^2$ 均未知）的随机样本。欲在显著性水平 $\alpha_0=0.1$ 下检验 $H_0:\ \mu\ge 200\ \text{vs.}\ H_1:\ \mu<200$。已知样本均值 $\bar x_{18}=182.17$，无偏样本标准差 $\sigma'=72.22$。

**解答**：
- **选择检验方法**：正态总体、方差未知的单边左尾均值检验，采用**单样本 $t$ 检验**，统计量 $U=\dfrac{\sqrt{18}(\bar X_{18}-200)}{\sigma'}\sim t(17)$（在 $\mu=200$ 时）。
- **确定拒绝域**：自由度 $n-1=17$，查 $t$ 分布表得下 $0.1$ 分位数 $c=T_{17}^{-1}(0.1)=-1.333$，拒绝域为 $U\le -1.333$。
- **计算与结论**：

$$
u_{\mathrm{obs}}=\frac{\sqrt{18}\times(182.17-200)}{72.22}=\boxed{-1.018>-1.333.}
$$

  观测值未落入拒绝域，故在 $\alpha_0=0.1$ 水平下**不拒绝 $H_0:\ \mu\ge 200$**。

#### 例题 9-9：金属纤维长度——单样本右尾 $t$ 检验与 $p$-value（Example 9.5.4，Slide 55–56）

**题目**：某工艺生产的金属纤维长度服从正态分布 $N(\mu,\sigma^2)$（$\mu,\sigma^2$ 均未知），检验 $H_0:\ \mu\le 5.2\ \text{vs.}\ H_1:\ \mu>5.2$，取 $\alpha_0=0.05$。随机抽取 $n=15$ 根纤维，测得 $\bar x_{15}=5.4$，$\sigma'=0.4226$。

**解答**：
- 自由度 $n-1=14$，查表得上 $0.05$ 分位数 $T_{14}^{-1}(0.95)=1.761$，拒绝域为 $U>1.761$。
- 计算统计量观测值：

$$
u_{\mathrm{obs}}=\frac{\sqrt{15}\times(5.4-5.2)}{0.4226}=\boxed{1.833>1.761.}
$$

- **结论**：落入拒绝域，在 $\alpha_0=0.05$ 下**拒绝 $H_0$**。利用软件求得 $p\text{-value}=1-T_{14}(1.833)=\boxed{0.0441}<0.05$。

#### 例题 9-10：催化云层 vs. 未催化云层降雨量——双样本 $t$ 检验（Example 9.6.1 & 9.6.2，Slide 57, 64–67）

**题目**：收集 $m=26$ 个催化云层（Seeded）对数降雨量样本 $X_1,\dots,X_{26}\sim N(\mu_1,\sigma^2)$ 与 $n=26$ 个未催化云层（Unseeded）样本 $Y_1,\dots,Y_{26}\sim N(\mu_2,\sigma^2)$（独立且等方差 $\sigma^2$ 未知）。欲在 $\alpha_0=0.01$ 下检验催化是否提高平均降雨量：$H_0:\ \mu_1\le\mu_2\ \text{vs.}\ H_1:\ \mu_1>\mu_2$。已知 $\bar x_{26}=5.13,\ \bar y_{26}=3.99$，离差平方和 $S_X^2=63.96,\ S_Y^2=67.39$。

![例 9.6.2：催化云层与未催化云层对数降雨量直方图对比](<../_assets/probability-theory/ch9-seeded-clouds-hist.png>)

**详细解答**：
- 从两组样本直方图（Figure 9.15）可见，催化云层的整体分布明显向右偏移。
- 自由度 $m+n-2=26+26-2=50$，查 $t(50)$ 分位数表得 $T_{50}^{-1}(0.99)=2.403$（注：课件 Slide 66 处 `T-150` 与 `2403` 为 $T_{50}^{-1}$ 与 $2.403$ 的排版印刷疏漏），拒绝域为 $U\ge 2.403$。
- 代入 Eq. (9.6.3) 计算双样本 $t$ 统计量：

$$
u_{\mathrm{obs}}=\frac{\sqrt{50}\times(5.13-3.99)}{\sqrt{\frac{1}{26}+\frac{1}{26}}\,\sqrt{63.96+67.39}}=\frac{7.0711\times 1.14}{\sqrt{2/26}\times\sqrt{131.35}}=\boxed{2.544>2.403.}
$$

- **结论**：在显著性水平 $\alpha_0=0.01$ 下**拒绝 $H_0$**，支持催化云层有效增加降雨量；精确 $p\text{-value}=1-T_{50}(2.544)=\boxed{0.007}<0.01$。

#### 例题 9-11：古罗马陶器氧化铝含量——小样本双样本左尾 $t$ 检验（Example 9.6.3，Slide 68–69）

**题目**：比较英国两处古罗马遗址出土陶器的氧化铝百分比（假设服从等方差正态分布）：Llanederyn 地点 $m=14$ 件，测得 $\bar x_{14}=12.56,\ S_X^2=24.65$；Ashley Rails 地点 $n=5$ 件，测得 $\bar y_5=17.32,\ S_Y^2=11.01$。检验 $H_0:\ \mu_1\ge\mu_2\ \text{vs.}\ H_1:\ \mu_1<\mu_2$。

**解答**：
- 自由度 $m+n-2=14+5-2=17$。代入 Eq. (9.6.3) 算得观测值：

$$
u_{\mathrm{obs}}=\frac{\sqrt{17}\times(12.56-17.32)}{\sqrt{\frac{1}{14}+\frac{1}{5}}\,\sqrt{24.65+11.01}}=\boxed{-6.302.}
$$

- 查 $t(17)$ 表得 $T_{17}^{-1}(0.995)=2.898$，故左尾 $0.005$ 临界值为 $-2.898$。因 $-6.302<-2.898$，在任何 $\alpha_0\ge 0.005$ 水平下均**强烈拒绝 $H_0$**；精确 $p\text{-value}=T_{17}(-6.302)=\boxed{4\times 10^{-6}}$。

#### 例题 9-12：两正态总体方差齐性 $F$ 检验及功效计算（Example 9.7.3，Slide 76–78）

**题目**：两独立正态总体样本容量分别为 $m=6$ 与 $n=21$（均值与方差均未知），测得离差平方和 $S_X^2=30$，$S_Y^2=40$。
1. 检验 $H_0:\ \sigma_1^2\le\sigma_2^2\ \text{vs.}\ H_1:\ \sigma_1^2>\sigma_2^2$（分别考察 $\alpha_0=0.05$ 与 $\alpha_0=0.025$）；
2. 若实际有 $\sigma_1^2=3\sigma_2^2$，求水平 $\alpha_0=0.05$ 检验拒绝 $H_0$ 的概率（功效）。

**详细解答**：
1. **计算 $F$ 统计量与决策**：自由度为 $(m-1,\ n-1)=(5,\ 20)$，代入 Eq. (9.7.4)：

$$
v_{\mathrm{obs}}=\frac{S_X^2/(m-1)}{S_Y^2/(n-1)}=\frac{30/5}{40/20}=\frac{6}{2}=\boxed{3.}
$$

   查 $F(5,20)$ 分位数表：上 $0.05$ 分位数（$0.95$ 分位点）为 $2.71$，上 $0.025$ 分位数（$0.975$ 分位点）为 $3.29$。因为 $2.71<3<3.29$（软件精确算得 $p\text{-value}=1-G_{5,20}(3)=\boxed{0.035}$）：
   - 在 $\alpha_0=0.05$ 下，$3>2.71$（$0.035<0.05$），**拒绝 $H_0$**；
   - 在 $\alpha_0=0.025$ 下，$3<3.29$（$0.035>0.025$），**不拒绝 $H_0$**。
2. **计算特定备择下的检验功效**：水平 $\alpha_0=0.05$ 对应临界值 $c=2.71$。当 $\sigma_1^2=3\sigma_2^2$（即 $\sigma_2^2/\sigma_1^2=1/3$）时，代入 Theorem 9.7.4(i)：

$$
\text{Power}=1-G_{5,20}\!\left(2.71\times\frac{1}{3}\right)=1-G_{5,20}(0.9033)=\boxed{0.498.}
$$

   说明样本量较小时（$m=6$），即便真实方差已扩大为 $3$ 倍，水平 $0.05$ 的 $F$ 检验也仅有约 $50\%$ 的把握检出。

---

### 第 9 章易错点、自测与课后作业

- **易错点**：
  1. 把决策结论写成“接受 $H_0$”，或把显著性水平 $\alpha_0$ 误解为“$H_0$ 为真的概率”；
  2. 提出假设时搞反 $H_0$ 与 $H_1$（想证实的新理论/新效应必须放在 $H_1$，从而把“盲目支持新结论”作为第一类错误加以控制）；
  3. 套用双样本 $t$ 检验（Eq. 9.6.3）与 $F$ 检验（Eq. 9.7.4）时，混淆课件中的**离差平方和** $S_X^2=\sum(X_i-\bar X)^2$ 与第 8 章的无偏样本方差 $S^2=\frac{1}{n-1}\sum(X_i-\bar X)^2$，导致多除或少除自由度；
  4. 计算双边检验的 $p$-value 时忘记乘以 $2$。
- **自测**：
  1. 什么是第一类错误（弃真）与第二类错误（纳伪）？为什么不能在同一样本量下把两类错误概率同时压到任意小？
  2. 为什么 $p\text{-value}\le\alpha_0$ 与“统计量落入水平 $\alpha_0$ 的拒绝域”是完全等价的决策准则？
  3. 写出两样本均未知且等方差时，双样本 $t$ 统计量服从 $t(m+n-2)$ 的构造与证明步骤。


## 全书核心公式速查与综合复习

### 核心公式速查表

| 章节主题 | 核心公式 | 使用前提 / 关键注意 |
| --- | --- | --- |
| 容斥与 Bonferroni | $\Pr(A\cup B)=\Pr(A)+\Pr(B)-\Pr(A\cap B)$；$\Pr(\bigcap A_i)\ge 1-\sum\Pr(A_i^c)$ | 任意事件恒成立；互斥时交集项为 $0$ |
| 排列、组合与多项式系数 | $P_{n,k}=\frac{n!}{(n-k)!}$；$\binom{n}{k}=\frac{n!}{k!(n-k)!}$；$\binom{n}{n_1,\dots,n_k}=\frac{n!}{n_1!\cdots n_k!}$ | 古典概型分子分母须保持同有序或同无序口径 |
| 条件概率与贝叶斯 | $\Pr(B_i\mid A)=\dfrac{\Pr(B_i)\Pr(A\mid B_i)}{\sum_j\Pr(B_j)\Pr(A\mid B_j)}$ | $\{B_j\}$ 为样本空间划分且 $\Pr(A)>0$ |
| 连续变换与卷积 | $g_Y(y)=\frac{1}{|a|}f_X(\frac{y-b}{a})$；$g_{X+Y}(z)=\int f_1(z-y)f_2(y)\,\mathrm dy$ | 卷积要求 $X,Y$ 相互独立，注意支集截断 |
| 方差与协方差快捷式 | $\operatorname{Var}(X)=E(X^2)-[E(X)]^2$；$\operatorname{Cov}(X,Y)=E(XY)-E(X)E(Y)$ | 二阶矩有限 |
| 和的方差 | $\operatorname{Var}(\sum X_i)=\sum\operatorname{Var}(X_i)+2\sum_{i<j}\operatorname{Cov}(X_i,X_j)$ | 两两不相关时交叉项为零 |
| 切比雪夫不等式 | $\Pr(|X-\mu|\ge t)\le \sigma^2/t^2$ | 仅需方差存在，不依赖分布形状，界较保守 |
| 中心极限定理 | $\dfrac{\bar X_n-\mu}{\sigma/\sqrt n}\xrightarrow{d} N(0,1)$ | i.i.d. 且 $0<\sigma^2<\infty$，$n$ 较大 |
| 样本方差无偏估计 | $S^2=\dfrac{1}{n-1}\sum_{i=1}^n(X_i-\bar X)^2$ | 分母 $n-1$ 保证 $E(S^2)=\sigma^2$ |
| 正态均值 $t$ 置信区间 | $\bar X_n\pm T_{n-1}^{-1}\!\left(\frac{1+\gamma}{2}\right)\dfrac{S}{\sqrt n}$ | 正态总体、方差 $\sigma^2$ 未知；单侧换 $T_{n-1}^{-1}(\gamma)$ |
| 单样本 $t$ 检验与 $p$-value | $U=\dfrac{\sqrt n(\bar X_n-\mu_0)}{\sigma'}\sim t(n-1)$；右尾 $p=1-T_{n-1}(u_{\mathrm{obs}})$ | 正态总体方差 $\sigma^2$ 未知；双边 $p$-value 需乘 $2$ |
| 双样本 $t$ 检验（等方差） | $U=\dfrac{\sqrt{m+n-2}(\bar X_m-\bar Y_n)}{\sqrt{\frac1m+\frac1n}\sqrt{S_X^2+S_Y^2}}\sim t(m+n-2)$ | 两独立正态总体且 $\sigma_1^2=\sigma_2^2$；$S_X^2,S_Y^2$ 为离差平方和 |
| 两方差齐性 $F$ 检验 | $V=\dfrac{S_X^2/(m-1)}{S_Y^2/(n-1)}\sim F(m-1,n-1)$ | 两独立正态总体，边界 $\sigma_1^2=\sigma_2^2$ 下成立 |
### 高频易错点辨析

| 常见误区 | 正确结论 |
| --- | --- |
| $\Pr(A)=0$ 说明 $A$ 是不可能事件 | 连续空间中单点/线段均非空但概率为 $0$；$\Pr(A)=1$ 也不代表 $A=S$ |
| 互斥事件就是独立事件 | 正概率互斥事件必**不独立**（$\Pr(A\cap B)=0\neq\Pr(A)\Pr(B)$） |
| $\rho(X,Y)=0$ 说明 $X,Y$ 独立 | 仅说明无**线性**相关，可能有非线性依赖（如 $Y=X^2$） |
| 连续密度 $f(x)$ 必须 $\le 1$ | $f(x)$ 只需非负且积分 $=1$，局部值可远大于 $1$ |
| 求 MLE 只需解 $\ell'(\theta)=0$ | 须验证二阶导、检查边界点及支集是否含 $\theta$（如 $U[0,\theta]$） |
| 置信区间 $(4.49,5.78)$ 含 $\mu$ 的概率为 $95\%$ | 观测值已固定，真值要么在内要么不在；$95\%$ 是**随机区间**的覆盖率 |
| 卡方分布自由度永远等于样本量 $n$ | 代入样本均值 $\bar X$ 消耗 1 个自由度，故 $(n-1)S^2/\sigma^2\sim\chi^2(n-1)$ |
| 显著性水平 $\alpha_0=0.05$ 表示 $H_0$ 为真的概率是 $5\%$ | $\alpha_0$ 是**已知 $H_0$ 为真时误拒 $H_0$** 的最大条件概率，不是 $H_0$ 成立的概率 |
| 双样本 $t$ 与 $F$ 检验中直接把无偏样本方差代入 $S_X^2$ | 课件 Eq. (9.6.2) 中 $S_X^2=\sum(X_i-\bar X)^2$ 未除自由度，务必核对公式分子分母 |

### 复习自测题（建议闭卷完成）

1. 举出一个“三事件两两独立但不相互独立”的例子，并写出验证过程。
2. 为什么连续随机变量的单点概率 $\Pr(X=a)=0$，而联合密度 $f(x,y)$ 因子分解判独立时必须检查支集是否为矩形？
3. 用 MGF 证明独立正态随机变量之和仍服从正态分布。
4. 在估计抛硬币频率落入 $[0.49,0.51]$ 的所需次数时，为什么中心极限定理给出的 $n$ 远小于切比雪夫不等式？
5. 证明 $S^2=\frac{1}{n-1}\sum_{i=1}^n (X_i-\bar X)^2$ 是 $\sigma^2$ 的无偏估计量，并说明为什么正态方差的 MLE 是有偏的。
6. 写出 $t(m)$ 与 $F(m,n)$ 的构造定义，并说明为何在正态总体方差未知时 $\frac{\sqrt n(\bar X-\mu)}{S}$ 服从 $t(n-1)$。

### 课件来源与插图对应表

| 课件文件 | 本笔记章节 | 配套插图（位于 `../_assets/probability-theory/`） |
| --- | --- | --- |
| `Chapter 1-周一3-4节.pptx` | 第 1 章 | `ch1-venn-diagram.png`、`ch1-utilities-sample-space.png`、`ch1-birthday-problem.png` |
| `Chapter 2.pptx` | 第 2 章 | `ch2-conditional-venn.png`、`ch2-partition-total-prob.png`、`ch2-bayes-tree.png` |
| `Chapter 3.pptx` | 第 3 章 | `ch3-discrete-pmf-continuous-pdf.png`、`ch3-normal-pdf.png`、`ch3-cdf-properties.png` |
| `P&S-Chapter-4.ppt` | 第 4 章 | `ch4-uniform-variance-compare.png` |
| `P&S-Chapter-5.ppt` | 第 5 章 | （独立正态线性组合定理专题） |
| `P&S-Chapter-6.ppt` | 第 6 章 | `ch6-binomial-normal-clt.png` |
| `P&S-Chapter-7&8(上).ppt` | 第 7 章 | `ch7-estimation-taxonomy.png`、`ch7-mle-extrema-limitations.png` |
| `P&S-Chapter-7&8(下).ppt` | 第 7–8 章 | `ch8-sampling-distributions.png`、`ch8-sampling-structure-ci.png` |
| `P&S-Chapter-9.ppt` | 第 9 章 | `ch9-testing-taxonomy.png`、`ch9-power-functions.png`、`ch9-rejection-regions.png`、`ch9-seeded-clouds-hist.png` |