---
title: 电路分析与设计
date: 2026-12-05
description: 无
tags:
  - 无
---

# Circuit Analysis and Design — 完整课程笔记（Lectures 1–18）

> **课程**：Circuit Analysis and Design (Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1)  
> **内容范围**：Lecture 1 至 Lecture 18 全量知识点、公式推导、电路/结构/波形插图与完整例题解析

## 总目录
1. Lecture 1: Introduction（SI 单位制、电荷、电场、电压、电流、功率、独立电源）
2. Lecture 2: Basic Circuit Elements（等效电源、无源元件、正弦信号、受控源、基本信号函数）
3. Lecture 3: Circuit Laws（拓扑定义、电阻与欧姆定律、KCL、KVL、串并联等效电阻）
4. Lecture 4: Circuit Laws（分压定律 VDR、分流定律 CDR）
5. Lecture 5: Nodal Analysis（节点电压分析法、超节点 Supernode）
6. Lecture 6: Mesh Analysis（网孔电流分析法、超网孔 Supermesh、节点法与网孔法对比）
7. Lecture 7: Superposition & Source Transformation（叠加原理、电源等效变换）
8. Lecture 8: Thévenin's Theorem（戴维宁定理与 $R_{th}$ 三种求法）
9. Lecture 9: Norton's Theorem & Maximum Power Transfer（诺顿定理、最大功率传输）
10. Lecture 10: Operational Amplifier Circuits（理想与非理想运放、反相/同相放大器、加减法器）
11. Lecture 11: Capacitors（电容结构、伏安微积分关系、储能、正弦激励、串并联等效）
12. Lecture 12: Inductors（电磁感应定律、电感伏安关系、储能、正弦激励、串并联及 LC 对比）
13. Lecture 13: RC Circuits（一阶 RC 电路自然响应、时间常数、阶跃响应及多开关分段分析）
14. Lecture 14: RL Circuits（一阶 RL 电路自然响应、时间常数、阶跃响应及 RC/RL 对比）
15. Lecture 15: RLC Circuits（二阶串联/并联 RLC 微分方程、过阻尼/临界阻尼/欠阻尼、一般二阶电路）
16. Lecture 16: Analysis of Phasor Transformed Circuits（正弦有效值 RMS、相量、复阻抗与导纳、相量域电路分析）
17. Lecture 17: RC and RL Filter Circuits（频率响应、传递函数、理想与实际滤波器、一阶 RC/CR/LR/RL 及有源滤波器）
18. Lecture 18: RLC Filter Circuits（二阶串并联 RLC 滤波器 8 种组态、谐振、品质因数 Q、时域阻尼与频域带宽关系）

---


---

## Circuit Analysis and Design — Lecture 1: Introduction

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **参考教材**：James S. Kang, *Electric Circuits*, Cengage Learning, 2016  
> **授课团队**：Dr. Masood Ur-Rehman, Prof. Qammer Abbasi, Dr. Syed Muhammad Raza, Dr. Niamat Hussain, Dr. Dadi Bi

---

### 1. 课程概况与考核要求（Course Overview & Assessment）

#### 1.1 课程目标与主要内容
本课程旨在建立含电阻（$R$）、电感（$L$）、电容（$C$）电路的基本行为理解，涵盖直流（DC）、稳态交流（Steady-State AC）以及一阶/二阶直流瞬态（Transient DC）响应分析；建立阻抗（Impedance）与频率响应（Frequency Response）概念，并通过仿真与实验设计滤波器（Filters）和运算放大器（Operational Amplifiers）电路。

| 周次 (Week) | 理论课程主题 (Lecture Topics) | 实验主题 (Laboratory Topics) |
| :--- | :--- | :--- |
| 1, 2 | 术语与电路表示、复数及相关数学基础 | — |
| 3, 4 | 欧姆定律与基尔霍夫定律、分压器、串并联元件 | 熟悉实验室与仪器设备 |
| 5, 6 | 网孔与节点分析、电路偏置点计算 | PSpice 直流电路仿真与戴维宁定理 |
| 7, 8 | 等效电路（戴维宁定理与诺顿定理） | 瞬态响应与时间常数 |
| 9, 10 | 一阶与二阶瞬态响应 | 交流电路与滤波器 |
| 11, 12 | 交流电路分析（相量与阻抗） | 运算放大器 |
| 13, 14 | 滤波器分析应用 | 实验报告撰写 |
| 15, 16 | 功率计算中的有效值（RMS）、运算放大器、考前总复习 | — |

#### 1.2 考核方式
- **形成性评价（Formative Assessment）**：课堂练习（Classpoint）、每次实验结束后的助教（GTA）反馈。
- **总结性评价（Summative Assessment）**：
  - **75%** 期末笔试（Final Written Examination）
  - **25%** 实验环节（6 次实验课 + 1 份提交至 Moodle 的开放性个人实验报告）
- **出勤要求**：出勤率低于 **75%** 将被评定为 **CW（Credit Withheld）**。

---

### 2. 核心专业词汇中英对照（Keywords Translations）

| 中文 | English | 中文 | English |
| :--- | :--- | :--- | :--- |
| 线性电路 | linear circuit | 连续性 | continuity |
| 电荷 | electric charge | $n$-阶常微分方程 | N-order differential equation |
| 电势 / 电压 | potential $\rightarrow$ voltage | 单位阶跃函数 | unit step function |
| 行为 / 性能 | behaviour | 特征方程 | characteristic equation |
| 电感值 / 电容值 / 电阻值 | inductance / capacitance / resistance value | 过阻尼 / 临界阻尼 / 欠阻尼 | over-damped / critically damped / under-damped |
| 瞬态响应 / 稳态响应 | transient / steady-state response | 强迫响应 / 自然响应 | forced / natural response |
| 微分方程 | differential equations | 欧拉等式 | Euler's equation |
| 时域 / 频域 | time domain / frequency domain | 导纳 / 电导 / 电纳 | admittance / conductance / susceptance |
| 相量 | phasor | 阻抗 / 电阻 / 电抗 | impedance / resistance / reactance |
| 运算放大器 | operational amplifier | 倒数 | reciprocal |
| 开关 / 电源 | switch / power supply (source) | 分贝 | decibel |
| 叠加原理 | superposition principle | 共轭 | conjugate |
| 无源的 / 有源的 | passive / active | 等效 | equivalent |
| 耗能元件 / 储能元件 | dissipative / energy storage element | 串并联元件 | series and parallel components |
| 基尔霍夫电流 / 电压定律 | Kirchhoff current / voltage law | 戴维宁定理 / 诺顿定理 | Thevenin's / Norton's theorem |

---

### 3. 国际单位制（International System of Units, SI）

#### 3.1 七个基本单位（Seven Base Units）
1. **米（meter, $\text{m}$）**：光在真空中于 $\frac{1}{299{,}792{,}458}\text{ s}$ 内传播的路径长度。
2. **千克（kilogram, $\text{kg}$）**：质量基本单位。
3. **秒（second, $\text{s}$）**：铯-133 原子基态两个超精细能级之间跃迁对应辐射的 $9{,}192{,}631{,}770$ 个周期的持续时间。
4. **安培（ampere, $\text{A}$）**：真空中相距 $1\text{ m}$ 的两根无限长平行直导线通以恒定电流，当每米长度上产生的相互作用力为 $2\times 10^{-7}\text{ N}$ 时的电流。
5. **开尔文（kelvin, $\text{K}$）**：水三相点热力学温度的 $1/273.16$。
6. **摩尔（mole, $\text{mol}$）**：物质的量单位。
7. **坎德拉（candela, $\text{cd}$）**：发光强度单位（频率 $540\times 10^{12}\text{ Hz}$ 单色光源在给定方向上辐射强度为 $1/683\text{ W/sr}$）。

#### 3.2 常用导出单位（SI Derived Units）

| 导出物理量 (Derived Quantity) | 单位名称 (Name) | 符号 (Symbol) | 用其他 SI 单位表示 |
| :--- | :--- | :---: | :---: |
| 频率 (Frequency) | hertz | $\text{Hz}$ | $\text{s}^{-1}$ |
| 能量 (Energy) | joule | $\text{J}$ | $\text{N}\cdot\text{m}$ |
| 功率 (Power) | watt | $\text{W}$ | $\text{J/s}$ |
| 电荷 (Electric charge) | coulomb | $\text{C}$ | $\text{A}\cdot\text{s}$ |
| 电势差 / 电压 (Electric potential difference) | volt | $\text{V}$ | $\text{W/A}$ 或 $\text{J/C}$ |
| 电容 (Capacitance) | farad | $\text{F}$ | $\text{C/V}$ |
| 电阻 (Electric resistance) | ohm | $\Omega$ | $\text{V/A}$ |
| 电导 (Electric conductance) | siemens | $\text{S}$ | $\text{A/V}$ |
| 磁通量 (Magnetic flux) | weber | $\text{Wb}$ | $\text{V}\cdot\text{s}$ |
| 磁通密度 (Magnetic flux density) | tesla | $\text{T}$ | $\text{Wb/m}^2$ |
| 电感 (Inductance) | henry | $\text{H}$ | $\text{Wb/A}$ |

#### 3.3 SI 词头（SI Prefixes）

| 词头 (Prefix) | 符号 | 数量级 | 示例 | 词头 (Prefix) | 符号 | 数量级 | 示例 |
| :--- | :---: | :---: | :--- | :--- | :---: | :---: | :--- |
| pico | $\text{p}$ | $10^{-12}$ | $1\text{ pF} = 10^{-12}\text{ F}$ | deka | $\text{da}$ | $10^{1}$ | $1\text{ dam} = 10\text{ m}$ |
| nano | $\text{n}$ | $10^{-9}$ | $1\text{ nF} = 10^{-9}\text{ F}$ | hecto | $\text{h}$ | $10^{2}$ | $1\text{ hL} = 100\text{ L}$ |
| micro | $\mu$ | $10^{-6}$ | $1\text{ }\mu\text{F} = 10^{-6}\text{ F}$ | kilo | $\text{k}$ | $10^{3}$ | $1\text{ k}\Omega = 1000\text{ }\Omega$ |
| milli | $\text{m}$ | $10^{-3}$ | $1\text{ mA} = 10^{-3}\text{ A}$ | mega | $\text{M}$ | $10^{6}$ | $1\text{ MHz} = 10^{6}\text{ Hz}$ |
| centi | $\text{c}$ | $10^{-2}$ | $1\text{ cm} = 0.01\text{ m}$ | giga | $\text{G}$ | $10^{9}$ | $1\text{ GHz} = 10^{9}\text{ Hz}$ |
| deci | $\text{d}$ | $10^{-1}$ | $1\text{ dB} = 0.1\text{ Bel}$ | tera | $\text{T}$ | $10^{12}$ | $1\text{ THz} = 10^{12}\text{ Hz}$ |

---

### 4. 电荷、库仑定律与电场（Charge, Coulomb's Law & Electric Field）

#### 4.1 电荷（Electric Charge）
- 原子由原子核（含带正电的**质子 Proton** 与电中性的**中子 Neutron**）以及绕核运动的带负电**电子（Electron）**组成。
- 元电荷量：
  - 质子电荷量：$e = 1.60217662 \times 10^{-19}\text{ C}$
  - 电子电荷量：$-e = -1.60217662 \times 10^{-19}\text{ C}$
- 电荷是**量子化**的（元电荷 $e$ 的整数倍）；同种电荷相互排斥，异种电荷相互吸引。

![](<../_assets/circuit-analysis-design/L1_atom_structure.png>)

#### 4.2 库仑定律（Coulomb's Law）
两个带电体 $Q$ 与 $q$ 之间作用力的大小与电荷量乘积成正比，与距离 $r$ 的平方成反比：
$$F = \frac{1}{4\pi\epsilon}\frac{Qq}{r^2}$$
其中 $\epsilon$ 为介质的介电常数（Permittivity，单位 $\text{F/m}$），真空介电常数为：
$$\epsilon_0 = \frac{1}{4\pi c^2 \times 10^{-7}} \approx 8.8541878176 \times 10^{-12}\text{ F/m}, \quad c = 299{,}792{,}458\text{ m/s} \approx 3 \times 10^8\text{ m/s}$$

![](<../_assets/circuit-analysis-design/L1_coulombs_law.png>)

#### 4.3 电场（Electric Field）
- 电场强度 $\mathbf{E}$ 定义为单位试探电荷所受的电场力（矢量，单位 $\text{V/m}$）：
  $$\mathbf{E} = \lim_{q\to 0}\frac{\mathbf{F}}{q}, \quad \mathbf{F} = q\mathbf{E}$$
- 正点电荷 $Q$ 产生的电场（$\mathbf{a}_r$ 为径向单位矢量）：
  $$\mathbf{E} = \frac{1}{4\pi\epsilon}\frac{Q}{r^2}\mathbf{a}_r$$

![](<../_assets/circuit-analysis-design/L1_fig1_1_electric_field.png>)

---

### 5. 电压、电流与功率（Voltage, Current & Power）

#### 5.1 电压 / 电势差（Voltage）
- 点 $A$（终点）相对于点 $B$（起点）的电势差定义为逆电场力移动单位正电荷所做的功（单位：伏特 $\text{V} = \text{J/C}$）：
  $$v_{AB} = v_A - v_B = \frac{dw_{AB}}{dq} = -\int_B^A \mathbf{E}\cdot d\mathbf{l}$$
  负号表示逆电场方向移动时电势升高。
- 对于位于原点的正点电荷 $Q$，距离分别为 $r_A$ 和 $r_B$ 的两点间电势差为：
  $$v_{AB} = -\int_{r_B}^{r_A}\frac{Q}{4\pi\epsilon r^2}\,dr = \frac{Q}{4\pi\epsilon}\left(\frac{1}{r_A} - \frac{1}{r_B}\right)\text{ V}$$
- 若取参考点 $B$ 为零电势点（$v_B = 0$，或 $r_B \to \infty$），则 $v = \dfrac{dw}{dq}$。

#### 5.2 电流（Current）
- 电流定义为单位时间内通过导体横截面的电荷量（单位：安培 $\text{A} = \text{C/s}$）：
  - 恒定电流：$I = \dfrac{q}{t}$
  - 时变电流：$i(t) = \dfrac{dq(t)}{dt}$
- 在时间 $[t_1, t_2]$ 内传输的总电荷量：
  $$q = \int_{t_1}^{t_2} i(\lambda)\,d\lambda$$
- **电流方向规定**：定义为**正电荷**运动的方向（与电场 $\mathbf{E}$ 同向，与自由电子 $e$ 运动方向相反）。

![](<../_assets/circuit-analysis-design/L1_fig1_2_current_direction.png>)

##### 例题 EXAMPLE 1.1
> **题目**：$t \ge 0$ 时流入某电路元件的电荷量为 $q(t) = 2\times 10^{-3}(1 - e^{-1000t})\text{ C}$，求 $t \ge 0$ 时流入该元件的电流 $i(t)$。  
> 选项：a) $2e^{-1000t}\text{ A}$　b) $2e^{1000t}\text{ A}$　c) $e^{-1000t}\text{ A}$　d) $-2e^{-1000t}\text{ A}$

**解**：
$$i(t) = \frac{dq(t)}{dt} = 2\times 10^{-3} \times 1000 e^{-1000t} = 2e^{-1000t}\text{ A} \quad (t \ge 0)$$
**答案**：**a)** $i(t) = 2e^{-1000t}\text{ A}$。

##### 例题 EXAMPLE 1.2
> **题目**：$t \ge 0$ 时流入某电路元件的电流为 $i(t) = 5\sin(2\pi \cdot 10t)\text{ mA}$。求 $t \ge 0$ 时流入元件的电荷量 $q(t)$，以及 $t = 0.05\text{ s}$ 时刻累计流入的总电荷量。

**解**：
1. 当 $t \ge 0$ 时：
   $$q(t) = \int_0^t i(\lambda)\,d\lambda = \int_0^t 5\times 10^{-3}\sin(20\pi\lambda)\,d\lambda = \frac{5\times 10^{-3}}{20\pi}\big[1 - \cos(20\pi t)\big] = 7.9577\times 10^{-5}\big[1 - \cos(2\pi\cdot 10t)\big]\text{ C}$$
2. 当 $t = 0.05\text{ s}$ 时，$2\pi\cdot 10 \times 0.05 = \pi$，$\cos(\pi) = -1$：
   $$q(0.05) = 7.9577\times 10^{-5}\big[1 - (-1)\big] = 1.5915\times 10^{-4}\text{ C}$$

#### 5.3 功率、能量与无源符号惯例（Power, Energy & Passive Sign Convention）
- **瞬时功率（Instantaneous Power）**：能量随时间的变化率（单位：瓦特 $\text{W}$）：
  $$p(t) = \frac{dw}{dt} = \frac{dw}{dq}\cdot\frac{dq}{dt} = v(t)\,i(t)$$
- **能量（Energy）**：功率对时间的积分（单位：焦耳 $\text{J}$；工程常用千瓦时 $1\text{ kWh} = 3.6\text{ MJ}$）：
  $$W = \int_{t_1}^{t_2} p(t)\,dt = \int_{t_1}^{t_2} v(t)\,i(t)\,dt$$
- **无源符号惯例（Passive Sign Convention）**：
  - 如图 1.3(a)：电流 $i(t)$ 从元件的 **正极（$+$）流入、负极（$-$）流出**，则 $p = vi > 0$，元件**吸收功率（Absorbs Power）**。
  - 如图 1.3(b)：电流 $i(t)$ 从元件的 **正极（$+$）流出、负极（$-$）流入**，则 $p = -vi$（即按关联参考方向为负），元件**释放功率（Releases Power）**。

![](<../_assets/circuit-analysis-design/L1_fig1_3_passive_sign_convention.png>)

##### 例题 EXAMPLE 1.3
> **题目**：已知 $t \ge 0$ 时某元件两端电压为 $v(t) = 100\cos(2\pi\cdot 60t)\text{ V}$，从正极流向负极的电流为 $i(t) = 5\cos(2\pi\cdot 60t)\text{ A}$。求瞬时功率 $p(t)$ 并绘制其波形。

**解**：
由无源符号惯例（电流从正极流入）：
$$p(t) = i(t)\,v(t) = 5\cos(2\pi\cdot 60t)\times 100\cos(2\pi\cdot 60t) = 500\cos^2(2\pi\cdot 60t)$$
利用倍角公式 $\cos^2\theta = \dfrac{1 + \cos 2\theta}{2}$：
$$p(t) = 250 + 250\cos(2\pi\cdot 120t)\text{ W}$$
由于对所有 $t$ 均有 $p(t) \ge 0$，该元件在任何时刻都不释放功率，**平均吸收功率为 $250\text{ W}$**。

![](<../_assets/circuit-analysis-design/L1_fig1_4_ex1_3_power.png>)

---

### 6. 独立电源与交直流电源简介（Independent DC & AC Sources）

- **独立电压源（Independent Voltage Source）**：无论电路需要多大电流，始终在正负极间提供恒定或指定时变电势差 $V_s$。
- **独立电流源（Independent Current Source）**：无论电路需要多大电压，始终向两端电路提供恒定或指定时变电流 $I_s$。

![](<../_assets/circuit-analysis-design/L1_fig1_6_1_7_independent_sources.png>)

- **直流电源（DC Source）**：电压或电流不随时间变化。
- **交流电源（AC Source）**：电压或电流呈正弦/余弦规律随时间变化（如图 1.8、图 1.9 所示）。

![](<../_assets/circuit-analysis-design/L1_fig1_8_ac_cosine.png>)

![](<../_assets/circuit-analysis-design/L1_fig1_9_ac_sources.png>)

---

## Circuit Analysis and Design — Lecture 2: Basic Circuit Elements

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：独立电源、等效电源化简、无源元件、受控电源、基本信号（Elementary Signals）

---

### 1. 独立电源与等效电源化简（Independent & Equivalent Sources）

#### 1.1 独立电源的能量与功率特性
- **独立电压源**：电流可流入也可流出，但两端电压极性与大小由电压源决定。
- **独立电流源**：两端始终存在电压降（由外电路决定），而电流大小与方向由电流源决定。

#### 1.2 直流电源的串并联等效
- **串联直流电压源（图 1.10）**：可合并为单个等效直流电压源（同极性相加，反极性相减）：
  $$V_3 = V_1 + V_2 = 4.5\text{ V} + 7.5\text{ V} = 12\text{ V}$$
- **并联直流电流源（图 1.11）**：可合并为单个等效直流电流源（同向相加，反向相减）：
  $$I_3 = I_1 + I_2 = 3\text{ A} + 5\text{ A} = 8\text{ A}$$

![](<../_assets/circuit-analysis-design/L2_fig1_10_equiv_voltage_source.png>)

![](<../_assets/circuit-analysis-design/L2_fig1_11_equiv_current_source.png>)

##### 例题 EXAMPLE 1.4
> **题目**：将图 1.12 所示电路重画为仅含**一个电压源**和**一个电流源**的等效电路，且不改变各电阻上的电压与电流。

![](<../_assets/circuit-analysis-design/L2_fig1_12_ex1_4_original.png>)

**解**：
- 串联电压源 $V_1 = 5\text{ V}$ 与 $V_2 = 3\text{ V}$ 极性首尾相接（顺向串联）：
  $$V_{\text{eq}} = V_1 + V_2 = 5\text{ V} + 3\text{ V} = 8\text{ V}$$
- 并联电流源 $I_1 = 3\text{ mA}$ 与 $I_2 = 2\text{ mA}$ 方向均向上：
  $$I_{\text{eq}} = I_1 + I_2 = 3\text{ mA} + 2\text{ mA} = 5\text{ mA}$$
等效电路如图 1.13 所示：

![](<../_assets/circuit-analysis-design/L2_fig1_13_ex1_4_equiv.png>)

##### 例题：独立电流源的功率与能量守恒
> **题目**：一个 $3\text{ A}$ 独立电流源直接连接至某红色元件，测得红色元件两端电压降为 $1\text{ V}$（上正下负）。利用无源符号惯例求电流源与红色元件各自的功率。

![](<../_assets/circuit-analysis-design/L2_current_source_power_ex.png>)

**解**：
1. 由于导线直接相连，独立电流源两端同样存在 $1\text{ V}$（上正下负）的电压降。
2. 对 **独立电流源**：$3\text{ A}$ 电流从 $+$ 极流出，由无源符号惯例：
   $$p_{\text{current source}} = -3\text{ A} \times 1\text{ V} = -3\text{ W} \quad (\text{释放 } 3\text{ W 功率})$$
3. 对 **红色元件**：$3\text{ A}$ 电流从 $+$ 极流入，由无源符号惯例：
   $$p_{\text{red element}} = 3\text{ A} \times 1\text{ V} = 3\text{ W} \quad (\text{吸收 } 3\text{ W 功率})$$
4. 验证能量守恒：$\sum p = p_{\text{current source}} + p_{\text{red element}} = -3\text{ W} + 3\text{ W} = 0$。

---

### 2. 无源元件（Passive Elements）

无源元件两端的电压和流过的电流取决于电路中的电源，它们可以**耗散功率**（电阻）或**暂时储存并释放能量**（电感、电容）：

| 元件 (Component) | 符号说明 | 基本单位 (Unit) | 物理特性 |
| :--- | :---: | :--- | :--- |
| 电阻 (Resistor, $R$) | 锯齿形 | 欧姆 $\text{Ohm }(\Omega)$ | 耗能元件（将电能转化为热能） |
| 电感 (Inductor, $L$) | 线圈形 | 亨利 $\text{Henry }(\text{H})$ | 储能元件（以磁场形式储能） |
| 电容 (Capacitor, $C$) | 平行板 | 法拉 $\text{Farad }(\text{F})$ | 储能元件（以电场形式储能） |

![](<../_assets/circuit-analysis-design/L2_passive_elements.png>)

---

### 3. 正弦信号（Sinusoidal Signal）

#### 3.1 基本表达式
交流电压/电流波形的标准余弦表达式：
$$v(t) = V_m\cos\left(\frac{2\pi t}{T} + \phi\right) = V_m\cos(2\pi f t + \phi) = V_m\cos(\omega t + \phi)\text{ V}$$
$$i(t) = I_m\cos\left(\frac{2\pi t}{T} + \phi\right) = I_m\cos(2\pi f t + \phi) = I_m\cos(\omega t + \phi)\text{ A}$$
其中：
- $V_m$：峰值振幅（Peak amplitude，单位 $\text{V}$）
- $T$：周期（Period，单位 $\text{s}$）
- $f = \dfrac{1}{T}$：频率（Frequency，单位 $\text{Hz}$）
- $\omega = 2\pi f = \dfrac{2\pi}{T}$：角频率（Angular velocity，单位 $\text{rad/s}$）
- $\phi$：初相位（Phase，单位 $\text{rad}$ 或 $\deg$）

若将余弦波向右平移 $T/4$，则得到正弦波（图 1.16）：
$$v(t) = V_m\cos\left(\frac{2\pi(t - T/4)}{T}\right) = V_m\cos\left(\omega t - \frac{\pi}{2}\right) = V_m\sin(\omega t)$$

![](<../_assets/circuit-analysis-design/L2_fig1_16_sine_wave.png>)

##### 例题 EXAMPLE 1.5
> **题目**：根据图 1.17 所示的正弦波形，写出信号 $v(t)$ 的数学表达式。

![](<../_assets/circuit-analysis-design/L2_fig1_17_ex1_5_sinusoid.png>)

**解**：
1. **周期与频率**：相邻波峰位于 $t = -1/8\text{ ms}$ 和 $t = 7/8\text{ ms}$，故周期 $T = 1\text{ ms}$，频率 $f = 1/T = 1000\text{ Hz} = 1\text{ kHz}$，角频率 $\omega = 2\pi f \approx 6283.1853\text{ rad/s}$。
2. **峰峰值与峰值振幅**：最大值 $8\text{ V}$，最小值 $-4\text{ V}$，故：
   $$V_{p\text{-}p} = 8 - (-4) = 12\text{ V}, \quad V_m = \frac{V_{p\text{-}p}}{2} = 6\text{ V}$$
3. **直流偏置（DC Offset / 平均值）**：
   $$V_{\text{dc}} = \frac{8 + (-4)}{2} = 2\text{ V}$$
4. **初相位**：标准余弦波波峰在 $t = 0$，图中波峰向左平移了 $T/8$，对应相位超前：
   $$\phi = +\frac{2\pi}{T}\cdot\frac{T}{8} = +\frac{\pi}{4}\text{ rad} = +45^\circ$$
5. **最终表达式**：
   $$v(t) = 2 + 6\cos(2\pi\cdot 1000t + 45^\circ)\text{ V}$$

---

### 4. 受控电源（Dependent Sources）

受控电源的输出电压或电流完全取决于电路中另一处的控制电压 $v_c$ 或控制电流 $i_c$（常用菱形符号表示，广泛用于集成电路器件建模）。共有 4 种类型：

| 类型 (Type) | 缩写 | 控制关系 | 控制系数物理意义 |
| :--- | :---: | :---: | :--- |
| 压控电压源 (Voltage-Controlled Voltage Source) | **VCVS** | $v_d = k_v v_c$ | 无量纲电压增益 $k_v$ |
| 压控电流源 (Voltage-Controlled Current Source) | **VCCS** | $i_d = g_m v_c$ | 跨导 $g_m$ ($\text{S}$ 或 $\text{A/V}$) |
| 流控电压源 (Current-Controlled Voltage Source) | **CCVS** | $v_d = r_m i_c$ | 跨阻 $r_m$ ($\Omega$ 或 $\text{V/A}$) |
| 流控电流源 (Current-Controlled Current Source) | **CCCS** | $i_d = k_i i_c$ | 无量纲电流增益 $k_i$ |

![](<../_assets/circuit-analysis-design/L2_fig1_19_22_dependent_sources.png>)

##### 例题 EXAMPLE 1.6
> **题目**：在图 1.23 所示电路中，已知控制电压（$R_2$ 两端电压）为 $v_a = 0.9851\text{ V}$，求流过 VCCS 的受控电流。

![](<../_assets/circuit-analysis-design/L2_fig1_23_ex1_6_vccs.png>)

**解**：
按图中 VCCS 箭头所示方向（向下），受控电流为：
$$i_d = 0.2\,v_a = 0.2\text{ (A/V)} \times 0.9851\text{ V} = 0.1970\text{ A}$$

---

### 5. 基本信号函数（Elementary Signals / Functions）

#### 5.1 狄拉克 $\delta$ 函数 / 单位冲激函数（Dirac Delta Function）
- 将宽度为 $\tau$、高度为 $1/\tau$、面积恒为 $1$ 的矩形脉冲在 $\tau \to 0$ 时的极限定义为狄拉克 $\delta$ 函数：
  $$\delta(t) = \lim_{\tau\to 0}\frac{1}{\tau}\operatorname{rect}\left(\frac{t + \tau/2}{\tau}\right)$$
- **筛选性质（Sifting Property）**：
  $$\int_{-\infty}^{\infty} f(t)\,\delta(t - a)\,dt = f(a)\int_{-\infty}^{\infty}\delta(t - a)\,dt = f(a)$$

![](<../_assets/circuit-analysis-design/L2_fig1_25_26_dirac_delta.png>)

##### 例题 EXAMPLE 1.7
> **题目**：绘制信号 $f(t) = 4\,\delta(t - 1)$ 的波形。

**解**：冲激位于 $t = 1\text{ s}$ 处，强度（面积）为 $4$，用位于 $t=1$、高度为 $4$ 的向上箭头表示（如图 1.27）：

![](<../_assets/circuit-analysis-design/L2_fig1_27_ex1_7_delta.png>)

#### 5.2 单位阶跃函数（Unit Step Function）
- 定义（记作 $u(t)$ 或 Heaviside 函数 $H(x)$）：
  $$u(t) = \begin{cases} 1, & t \ge 0 \\ 0, & t < 0 \end{cases}$$
- 与冲激函数的微积分关系：$\delta(t) = \dfrac{du(t)}{dt}$。

![](<../_assets/circuit-analysis-design/L2_fig1_29_unit_step.png>)

##### 例题：阶跃函数组合绘图
> **题目**：绘制 $f(t) = u(t) - u(t - 2)$ 的波形。

**解**：
- 当 $t < 0$ 时，$u(t) = 0, u(t-2) = 0 \implies f(t) = 0$；
- 当 $0 \le t < 2$ 时，$u(t) = 1, u(t-2) = 0 \implies f(t) = 1$；
- 当 $t \ge 2$ 时，$u(t) = 1, u(t-2) = 1 \implies f(t) = 0$。

![](<../_assets/circuit-analysis-design/L2_fig1_30_step_example.png>)

##### 课堂自测（Self Check — 时间平移）
> **题目**：若将下图信号 $x(t)$ 进行时间平移得到 $x(t - t_0)$（$t_0 > 0$），以下哪项陈述正确？  
> a) 频率增大　b) 幅度与频率不变，信号向左移动　c) 波长减小　d) 频率减小　e) 频率不变，信号向右移动

![](<../_assets/circuit-analysis-design/L2_selfcheck_time_shift.png>)

**答案**：**e) The frequency remained the same but the signal moved to right**（时间滞后 $t_0$ 使波形向右平移 $t_0$，不改变幅度、频率和波长）。

#### 5.3 单位斜坡函数（Unit Ramp Function）
- 定义：$r(t) = t\,u(t) = \begin{cases} 0, & t < 0 \\ t, & t \ge 0 \end{cases}$
- 微积分关系：
  $$r(t) = \int_{-\infty}^{t} u(\lambda)\,d\lambda, \quad u(t) = \frac{dr(t)}{dt}$$

![](<../_assets/circuit-analysis-design/L2_ramp_function.png>)

#### 5.4 指数衰减与阻尼振荡信号（Exponential Decay & Damped Sinusoids）
- 指数衰减信号：$f(t) = e^{-at}u(t)\quad (a > 0)$（图 1.37 所示为 $a = 0.5$）
- 阻尼余弦信号：$f(t) = e^{-at}\cos(bt)u(t)\quad (a > 0)$（图 1.38 所示为 $a = 0.5, b = 4$）
- 阻尼正弦信号：$f(t) = e^{-at}\sin(bt)u(t)\quad (a > 0)$

![](<../_assets/circuit-analysis-design/L2_fig1_37_38_exp_decay.png>)

#### 5.5 矩形脉冲与三角脉冲（Rectangular & Triangular Pulse）
- **矩形脉冲（图 1.39）**：中心在 $t = 0$、幅值 $A$、脉冲宽度 $\tau$：
  $$f(t) = A\operatorname{rect}\left(\frac{t}{\tau}\right)$$
- **三角脉冲（图 1.42）**：中心在 $t = 0$、幅值 $A$、底边宽 $2\tau$：
  $$f(t) = A\operatorname{tri}\left(\frac{t}{\tau}\right)$$

![](<../_assets/circuit-analysis-design/L2_fig1_39_42_rect_tri_pulse.png>)

##### 例题：矩形脉冲线性组合绘图
> **题目**：绘制波形 $f(t) = \operatorname{rect}\left(\dfrac{t+1}{2}\right) + 3\operatorname{rect}\left(\dfrac{t-1}{2}\right) - 2\operatorname{rect}\left(\dfrac{t-3.5}{3}\right)$。

**解**：
- 第一项：中心在 $t = -1$，宽 $2$（区间 $[-2, 0]$），高 $1$；
- 第二项：中心在 $t = 1$，宽 $2$（区间 $[0, 2]$），高 $3$；
- 第三项：中心在 $t = 3.5$，宽 $3$（区间 $[2, 5]$），高 $-2$。
各区间互不重叠，合成波形如图 1.40 所示：

![](<../_assets/circuit-analysis-design/L2_fig1_40_rect_pulse_example.png>)

---

## Circuit Analysis and Design — Lecture 3: Circuit Laws

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：电路拓扑定义、电阻与欧姆定律、KCL、KVL、串并联等效电阻

---

### 1. 电路拓扑基本概念（Node, Branch, Path, Loop, Mesh）

- **电路（Circuit）**：电源、电阻、电容、电感、二极管、变压器、运放等元件的互连系统。
- **节点（Node）**：两个或多个元件的连接点。
  - **简单节点（Simple Node）**：仅连接 2 个元件的节点。
  - **基本节点（Essential Node）**：连接 3 个及以上元件的节点。
- **路径（Path）**：从一个节点到另一个节点依次经过一系列相连元件且不重复经过同一节点的通路。
- **支路（Branch）**：仅包含单个元件的路径。
- **回路（Loop）**：从某一节点出发最终回到同一节点的闭合路径。
- **网孔（Mesh）**：内部不再包含其他回路的最小闭合回路。
- **参考节点（Reference Node）**：通常选接地节点（Ground, $0$）作为参考节点；各节点相对参考节点的电压称为**节点电压（Node Voltage）**；流过网孔的电流称为**网孔电流（Mesh Current）**。

![](<../_assets/circuit-analysis-design/L3_node_mesh_loop_branch.png>)

##### 例题 EXAMPLE 2.1
> **题目**：找出图 2.1 所示电路中的所有节点、回路和网孔。

![](<../_assets/circuit-analysis-design/L3_fig2_1_ex2_1_topology.png>)

**解**：
- **节点（3 个）**：标记为 $0, 1, 2$。其中节点 $1$ 为**简单节点**，节点 $2$ 和节点 $0$ 为**基本节点**。
- **回路（3 个）**：
  1. $0\text{-}B\text{-}1\text{-}A\text{-}2\text{-}D\text{-}0$（外回路，内部包含两个网孔）
  2. $0\text{-}B\text{-}1\text{-}A\text{-}2\text{-}C\text{-}0$
  3. $0\text{-}C\text{-}2\text{-}D\text{-}0$
- **网孔（2 个）**：$0\text{-}B\text{-}1\text{-}A\text{-}2\text{-}C\text{-}0$ 和 $0\text{-}C\text{-}2\text{-}D\text{-}0$。

---

### 2. 电阻与欧姆定律（Resistor & Ohm's Law）

#### 2.1 电阻的物理公式
- 电流密度：$J = \dfrac{I}{A} = \sigma E$，其中 $\sigma$ 为电导率（Conductivity），$E = \dfrac{V}{l}$。
- 由此推导得电阻公式（单位：$\Omega$）：
  $$R = \frac{l}{\sigma A} = \frac{\rho l}{A}, \quad \rho = \frac{1}{\sigma}\text{（电阻率 Resistivity）}$$
- 电阻与导线长度 $l$ 及电阻率 $\rho$ 成正比，与横截面积 $A$ 及电导率 $\sigma$ 成反比。

![](<../_assets/circuit-analysis-design/L3_resistor_symbol.png>)

##### 例题：导线电阻计算
> **题目**：一根半径为 $1\text{ mm}$、长度为 $10\text{ m}$、电导率为 $5\times 10^4\text{ S/m}$ 的导线，其电阻是多少？  
> 选项：(A) $63.662\text{ }\Omega$　(B) $636.62\text{ }\Omega$　(C) $6.3662\text{ }\Omega$　(D) $63\text{ k}\Omega$

**解**：
$$R = \frac{l}{\sigma A} = \frac{10}{5\times 10^4 \times \pi \times (0.001)^2} = 63.662\text{ }\Omega$$
**答案**：**(A)** $R = 63.662\text{ }\Omega$。

#### 2.2 欧姆定律与电阻功率
- **欧姆定律（Ohm's Law）**：$V = RI \iff I = \dfrac{V}{R} = GV$，其中电导 $G = \dfrac{1}{R}$（单位：西门子 $\text{S}$）。
- **电阻吸收的功率**：
  $$P = VI = I^2 R = \frac{V^2}{R}\text{ (W)}$$

![](<../_assets/circuit-analysis-design/L3_fig2_5_iv_characteristic.png>)

##### 例题（欧姆定律与功率 1）
> **题目**：下图电路中已知 $V_s = 10\text{ V}$，$R_1 = 2\text{ k}\Omega$，$R_2 = 3\text{ k}\Omega$，且 $I = 2\text{ mA}$。求 $V_1, V_2$ 及各元件功率。

![](<../_assets/circuit-analysis-design/L3_ohms_law_ex1.png>)

**解**：
- 欧姆定律：$V_1 = R_1 I = 2000 \times 0.002 = 4\text{ V}$，$V_2 = R_2 I = 3000 \times 0.002 = 6\text{ V}$
- 电阻吸收功率：
  $$P_{R1} = I V_1 = 0.002 \times 4 = 8\text{ mW}, \quad P_{R2} = I V_2 = 0.002 \times 6 = 12\text{ mW}$$
- 电压源功率（电流从正极流出）：
  $$P_{V_s} = -I V_s = -0.002 \times 10 = -20\text{ mW}$$
- 功率平衡：$P_{R1} + P_{R2} = 20\text{ mW}$（吸收）$=$ 电压源释放功率 $20\text{ mW}$。

##### 例题（欧姆定律与功率 2）
> **题目**：下图电路中已知 $V_s = 15\text{ V}$，$R_1 = 1.2\text{ k}\Omega$，$R_2 = 3\text{ k}\Omega$，$R_3 = 4.5\text{ k}\Omega$，且 $V_2 = 9\text{ V}$。求 $I_2, I_3, V_1, I_1$ 及各元件功率。

![](<../_assets/circuit-analysis-design/L3_ohms_law_ex2.png>)

**解**：
- $I_2 = \dfrac{V_2}{R_2} = \dfrac{9\text{ V}}{3\text{ k}\Omega} = 3\text{ mA}$，$I_3 = \dfrac{V_2}{R_3} = \dfrac{9\text{ V}}{4.5\text{ k}\Omega} = 2\text{ mA}$
- $V_1 = V_s - V_2 = 15\text{ V} - 9\text{ V} = 6\text{ V}$，$I_1 = \dfrac{V_1}{R_1} = \dfrac{6\text{ V}}{1.2\text{ k}\Omega} = 5\text{ mA}$
- 各元件功率：
  - $P_{R1} = I_1 V_1 = 30\text{ mW}$，$P_{R2} = I_2 V_2 = 27\text{ mW}$，$P_{R3} = I_3 V_2 = 18\text{ mW}$
  - $P_{V_s} = -I_1 V_s = -75\text{ mW}$
- 功率守恒：$P_{R1} + P_{R2} + P_{R3} + P_{V_s} = 30 + 27 + 18 - 75 = 0$。

---

### 3. 基尔霍夫电流定律（Kirchhoff's Current Law, KCL）

**定律内容**（电荷守恒）：
- 流入任一节点的电流之和等于流出该节点的电流之和：$\sum I_{\text{in}} = \sum I_{\text{out}}$。
- 等价表述：流入（或流出）任一节点的所有电流代数和为零：$\sum I = 0$。

![](<../_assets/circuit-analysis-design/L3_kcl_node.png>)

##### 例题（节点 P 电流求解）
> **题目**：如下图所示，求节点 $P$ 处未知电流 $I$。

![](<../_assets/circuit-analysis-design/L3_kcl_point_p.png>)

**解**：对节点 $P$ 列 KCL（流入 $=$ 流出）：
$$0.2\text{ A} + 0.6\text{ A} + 0.7\text{ A} = 0.4\text{ A} + 0.5\text{ A} + I \implies 1.5\text{ A} = 0.9\text{ A} + I \implies I = 0.6\text{ A}$$

##### 例题 EXAMPLE 2.1（KCL 并联支路）
> **题目**：如下图所示，求 $I_1, I_2, I_3, I_4$ 并验证节点 1 的 KCL。

![](<../_assets/circuit-analysis-design/L3_kcl_ex2_1.png>)

**解**：
- $I_2 = \dfrac{12\text{ V}}{3\text{ k}\Omega} = 4\text{ mA}$，$I_3 = \dfrac{12\text{ V}}{4\text{ k}\Omega} = 3\text{ mA}$，$I_4 = \dfrac{12\text{ V}}{6\text{ k}\Omega} = 2\text{ mA}$
- 对节点 1 列 KCL：$I_1 = I_2 + I_3 + I_4 = 4 + 3 + 2 = 9\text{ mA}$
- 验证：$-I_1 + I_2 + I_3 + I_4 = -9 + 4 + 3 + 2 = 0$。

##### 例题 EXAMPLE 2.3
> **题目**：在下图电路中，已知 $I_3 = 3\text{ mA}$，求 $V_3, I_4, I_2, V_2, I_1, V_1$。

![](<../_assets/circuit-analysis-design/L3_kcl_ex2_3.png>)

**解**：
- $V_3 = R_3 I_3 = 2000 \times 0.003 = 6\text{ V}$
- $I_4 = \dfrac{V_3}{R_4} = \dfrac{6}{3000} = 2\text{ mA}$
- 对节点 2 列 KCL：$I_2 = I_3 + I_4 = 3\text{ mA} + 2\text{ mA} = 5\text{ mA}$
- $V_2 = R_2 I_2 = 1000 \times 0.005 = 5\text{ V}$
- 对节点 1 列 KCL：$I_1 = I_s - I_2 = 7\text{ mA} - 5\text{ mA} = 2\text{ mA}$
- $V_1 = R_1 I_1 = 5500 \times 0.002 = 11\text{ V}$

##### 例题 EXAMPLE 2.4
> **题目**：在下图电路中，求 $V_1, I_1, I_2, I_3$。

![](<../_assets/circuit-analysis-design/L3_kcl_ex2_4.png>)

**解**：
- 对节点 1 列 KCL：
  $$I_s = I_1 + I_2 + I_3 = V_1\left(\frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3}\right)$$
- 解得节点电压：
  $$V_1 = \frac{I_s}{\frac{1}{R_1} + \frac{1}{R_2} + \frac{1}{R_3}} = \frac{0.012}{\frac{1}{3000} + \frac{1}{1500} + \frac{1}{1000}} = \frac{36}{6} = 6\text{ V}$$
- 各支路电流：
  $$I_1 = \frac{6\text{ V}}{3\text{ k}\Omega} = 2\text{ mA}, \quad I_2 = \frac{6\text{ V}}{1.5\text{ k}\Omega} = 4\text{ mA}, \quad I_3 = \frac{6\text{ V}}{1\text{ k}\Omega} = 6\text{ mA}$$

##### 例题 EXAMPLE 2.5
> **题目**：在下图电路中，已知 $I_1 = 3\text{ A}$，$I_3 = 10\text{ A}$，$I_6 = -8\text{ A}$，求 $I_2, I_4, I_5$。

![](<../_assets/circuit-analysis-design/L3_kcl_ex2_5.png>)

**解**：
- 节点 1（KCL）：$I_2 + I_3 = I_1 \implies I_2 = 3 - 10 = -7\text{ A}$
- 节点 3（KCL）：$I_1 + I_5 + I_6 = 0 \implies I_5 = -I_1 - I_6 = -3 - (-8) = 5\text{ A}$
- 节点 2（KCL）：$I_4 = I_2 + I_5 = -7 + 5 = -2\text{ A}$

##### 例题 EXAMPLE 2.6
> **题目**：求下图电路中的 $I_1, I_2, I_3, I_4, I_5, I_6$。

![](<../_assets/circuit-analysis-design/L3_kcl_ex2_6.png>)

**解**：
- 由欧姆定律（节点 1 电压 $V_{s1} = 4\text{ V}$，节点 2 电压 $V_{s2} = 10\text{ V}$）：
  $$I_1 = \frac{V_{s2} - V_{s1}}{R_1} = \frac{6}{3} = 2\text{ A}, \quad I_2 = \frac{V_{s2} - V_{s1}}{R_2} = \frac{6}{6} = 1\text{ A}$$
  $$I_3 = \frac{V_{s1}}{R_3} = \frac{4}{1} = 4\text{ A}, \quad I_4 = \frac{V_{s2}}{R_4} = \frac{10}{5} = 2\text{ A}$$
- 节点 1（KCL）：$I_5 + I_1 + I_2 = I_3 \implies I_5 = -2 - 1 + 4 = 1\text{ A}$
- 节点 2（KCL）：$I_6 = I_1 + I_2 + I_4 = 2 + 1 + 2 = 5\text{ A}$

---

### 4. 基尔霍夫电压定律（Kirchhoff's Voltage Law, KVL）

**定律内容**（节点电势唯一性 / 能量守恒）：
- 沿电路中任一闭合回路绕行一周，所有支路**电压降的代数和为零**：$\sum V_{\text{drop}} = 0$（等价于电压降之和等于电压升之和）。
- 网孔也是回路，因此 KVL 同样适用于所有网孔。

![](<../_assets/circuit-analysis-design/L3_kvl_loop.png>)

##### 例题（图 2.20 串联回路 KVL）
> **题目**：在图 2.20 电路中，已知 $V_s = 9\text{ V}$，$R_1 = 4\text{ k}\Omega$，$R_2 = 6\text{ k}\Omega$，$R_3 = 8\text{ k}\Omega$，求电流 $I$ 及各电阻电压 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L3_fig2_20_kvl_series.png>)

**解**：
- 顺时针列 KVL：$-V_s + R_1 I + R_2 I + R_3 I = 0$
- $I = \dfrac{V_s}{R_1 + R_2 + R_3} = \dfrac{9}{4000 + 6000 + 8000} = 0.5\text{ mA}$
- $V_1 = 4\text{ k}\Omega \times 0.5\text{ mA} = 2\text{ V}$，$V_2 = 6\text{ k}\Omega \times 0.5\text{ mA} = 3\text{ V}$，$V_3 = 8\text{ k}\Omega \times 0.5\text{ mA} = 4\text{ V}$

##### 例题 EXAMPLE 2.7
> **题目**：在图 2.21 电路中，已知 $V_2 = 6\text{ V}$，求 $I_2, I_3, I_4, V_4, I_1, V_1, V_s$。

![](<../_assets/circuit-analysis-design/L3_fig2_21_ex2_7.png>)

**解**：
- 欧姆定律：$I_2 = \dfrac{6}{3000} = 2\text{ mA}$，$I_3 = \dfrac{6}{4000} = 1.5\text{ mA}$
- KCL：$I_1 = I_4 = I_2 + I_3 = 2 + 1.5 = 3.5\text{ mA}$
- 欧姆定律：$V_4 = R_4 I_4 = 1000 \times 0.0035 = 3.5\text{ V}$，$V_1 = R_1 I_1 = 600 \times 0.0035 = 2.1\text{ V}$
- KVL：$-V_s + V_1 + V_2 + V_4 = 0 \implies V_s = 2.1 + 6 + 3.5 = 11.6\text{ V}$

##### 例题 EXAMPLE 2.8
> **题目**：在图 2.23 电路中，已知 $V_1 = 6\text{ V}$，$V_5 = 5\text{ V}$，$V_6 = 3\text{ V}$，$V_7 = 7\text{ V}$，求 $V_2, V_3, V_4, V_8$。

![](<../_assets/circuit-analysis-design/L3_fig2_23_ex2_8.png>)

**解**：按图中顺时针网孔方向依次列 KVL：
- **Mesh 1**：$-V_6 + V_4 + V_7 = 0 \implies V_4 = V_6 - V_7 = 3 - 7 = -4\text{ V}$
- **Mesh 2**：$-V_7 - V_5 + V_8 = 0 \implies V_8 = V_5 + V_7 = 5 + 7 = 12\text{ V}$
- **Mesh 3**：$-V_1 + V_3 - V_4 = 0 \implies V_3 = V_1 + V_4 = 6 + (-4) = 2\text{ V}$
- **Mesh 4**：$-V_3 + V_2 + V_5 = 0 \implies V_2 = V_3 - V_5 = 2 - 5 = -3\text{ V}$

##### 例题 EXAMPLE 2.9（含受控源的 KVL/KCL 分析）
> **题目**：求图 2.25 电路中的 $i, V_1, V_2, I_1, I_2, I_3, I_4, I_5$。

![](<../_assets/circuit-analysis-design/L3_fig2_25_ex2_9.png>)

**解**：
1. **对 Mesh 1 列 KVL**：
   $$-V_s + R_1 i + 2500i = 0 \implies -7 + 1000i + 2500i = 0 \implies i = \frac{7}{3500} = 2\text{ mA}$$
   $$V_1 = 2500i = 2500 \times 0.002 = 5\text{ V}$$
2. **对外回路 Loop 1 列 KVL**：
   $$-V_s + 2000i + V_2 = 0 \implies V_2 = 7 - 2000 \times 0.002 = 3\text{ V}$$
3. **欧姆定律**：
   $$I_4 = \frac{V_1 - V_2}{R_2} = \frac{5 - 3}{2000} = 1\text{ mA}, \quad I_5 = \frac{V_2}{R_3} = \frac{3}{1500} = 2\text{ mA}$$
4. **节点 KCL**：
   - 节点 1：$I_3 = i - I_4 = 2 - 1 = 1\text{ mA}$
   - 节点 2：$I_1 = I_5 - I_4 = 2 - 1 = 1\text{ mA}$
   - 节点 3：$I_2 = I_1 + i = 1 + 2 = 3\text{ mA}$

---

### 5. 电阻的串联与并联等效（Series & Parallel Equivalent Resistance）

#### 5.1 串联电阻（Resistors in Series）
$n$ 个电阻串联时，流过相同的电流 $I$，等效电阻为各电阻之和：
$$R_{\text{eq}} = R_1 + R_2 + \dots + R_n$$

![](<../_assets/circuit-analysis-design/L3_fig2_27_series_resistors.png>)

##### 例题（图 2.29 & 2.30 串联化简）
> **题目**：图 2.29 中 $V_s = 5\text{ V}$，$R_1 = 10\text{ k}\Omega$，$R_2 = 15\text{ k}\Omega$，求等效电阻 $R_{\text{eq}}$、电流 $I$ 及电压 $V_1, V_2$。

![](<../_assets/circuit-analysis-design/L3_fig2_29_30_series_ex.png>)

**解**：
- $R_{\text{eq}} = R_1 + R_2 = 10\text{ k}\Omega + 15\text{ k}\Omega = 25\text{ k}\Omega$
- $I = \dfrac{V_s}{R_{\text{eq}}} = \dfrac{5\text{ V}}{25\text{ k}\Omega} = 0.2\text{ mA}$
- $V_1 = R_1 I = 10\text{ k}\Omega \times 0.2\text{ mA} = 2\text{ V}$，$V_2 = R_2 I = 15\text{ k}\Omega \times 0.2\text{ mA} = 3\text{ V}$

##### 例题 EXAMPLE 2.10
> **题目**：在图 2.31 电路中，已知 $I_3 = 750\text{ }\mu\text{A}$，求 $V_a, I_2, I_4, I_1, V_s$。

![](<../_assets/circuit-analysis-design/L3_fig2_31_ex2_10_orig.png>)

**解**：先合并各支路串联电阻得到化简电路（图 2.32）：
- $R_a = R_2 + R_3 + R_4 = 10 + 15 + 25 = 50\text{ k}\Omega$
- $R_b = R_5 + R_6 = 5 + 15 = 20\text{ k}\Omega$
- $R_c = R_7 + R_8 + R_9 + R_{10} = 5 + 15 + 25 + 30 = 75\text{ k}\Omega$

![](<../_assets/circuit-analysis-design/L3_fig2_32_ex2_10_simp.png>)

- $V_a = R_b I_3 = 20\text{ k}\Omega \times 0.75\text{ mA} = 15\text{ V}$
- $I_2 = \dfrac{V_a}{R_a} = \dfrac{15}{50\text{ k}\Omega} = 0.3\text{ mA}$，$I_4 = \dfrac{V_a}{R_c} = \dfrac{15}{75\text{ k}\Omega} = 0.2\text{ mA}$
- KCL：$I_1 = I_2 + I_3 + I_4 = 0.3 + 0.75 + 0.2 = 1.25\text{ mA}$
- $V_1 = R_1 I_1 = 4\text{ k}\Omega \times 1.25\text{ mA} = 5\text{ V}$
- KVL：$V_s = V_1 + V_a = 5 + 15 = 20\text{ V}$

#### 5.2 并联电阻（Resistors in Parallel）
- **两个电阻并联（图 2.34）**：承受相同电压 $V$，等效电阻为：
  $$R_{\text{eq}} = R_1 \parallel R_2 = \frac{1}{\frac{1}{R_1} + \frac{1}{R_2}} = \frac{R_1 R_2}{R_1 + R_2}$$
- **重要性质**：
  - 并联等效电阻严格小于任意一条并联支路的电阻（$R_{\text{eq}} < R_1$ 且 $R_{\text{eq}} < R_2$）；
  - $R_1 \parallel 0 = 0$，$R_1 \parallel \infty = R_1$；
  - 若 $R_1 \ll R_2$，则 $R_1 \parallel R_2 \approx R_1$；
  - 若 $R_1 = R_2 = R$，则 $R \parallel R = R/2$。

![](<../_assets/circuit-analysis-design/L3_fig2_34_parallel_2.png>)

- **$n$ 个电阻并联（图 2.35）**：
  $$R_{\text{eq}} = \frac{1}{\frac{1}{R_1} + \frac{1}{R_2} + \dots + \frac{1}{R_n}}$$

![](<../_assets/circuit-analysis-design/L3_fig2_35_parallel_n.png>)

#### 5.3 串并联混联综合例题

##### 例题（图 2.36 串并联电路分析）
> **题目**：求图 2.36 电路中的 $I_1, V_1, V_2, I_2, I_3, V_3, I_4, I_5, I_6$。

![](<../_assets/circuit-analysis-design/L3_fig2_36_series_parallel_ex.png>)

**解**：化简并联部分得到等效串联电路（如下图）：
- $R_a = R_2 \parallel R_3 = \dfrac{21 \times 28}{21 + 28} = 12\text{ k}\Omega$
- $R_b = R_4 \parallel R_5 \parallel R_6 = \dfrac{1}{\frac{1}{33} + \frac{1}{40} + \frac{1}{88}}\text{ k}\Omega = 15\text{ k}\Omega$

![](<../_assets/circuit-analysis-design/L3_fig2_36_simplified.png>)

- 总电流：$I_1 = \dfrac{V_s}{R_1 + R_a + R_b} = \dfrac{15\text{ V}}{(3 + 12 + 15)\text{ k}\Omega} = 0.5\text{ mA}$
- 各段电压：$V_1 = R_1 I_1 = 1.5\text{ V}$，$V_2 = R_a I_1 = 6\text{ V}$，$V_3 = R_b I_1 = 7.5\text{ V}$
- 各支路电流：
  - $I_2 = \dfrac{V_2}{R_2} = \dfrac{6}{21} \approx 0.2857\text{ mA}$，$I_3 = \dfrac{V_2}{R_3} = \dfrac{6}{28} \approx 0.2143\text{ mA}$
  - $I_4 = \dfrac{V_3}{R_4} = \dfrac{7.5}{33} \approx 0.2273\text{ mA}$，$I_5 = \dfrac{V_3}{R_5} = \dfrac{7.5}{40} = 0.1875\text{ mA}$，$I_6 = \dfrac{V_3}{R_6} = \dfrac{7.5}{88} \approx 0.08523\text{ mA}$

##### 例题 EXAMPLE 2.11
> **题目**：求图 2.38 中端子 $a, b$ 之间的等效电阻 $R_{\text{eq}}$。

![](<../_assets/circuit-analysis-design/L3_fig2_38_ex2_11.png>)

**解**：从右向左逐步化简：
- $R_6 = R_4 \parallel R_5 = \dfrac{50 \times 75}{50 + 75} = 30\text{ k}\Omega$
- $R_7 = R_3 + R_6 = 30 + 30 = 60\text{ k}\Omega$
- $R_{\text{eq}} = R_1 \parallel R_2 \parallel R_7 = \dfrac{1}{\frac{1}{45} + \frac{1}{90} + \frac{1}{60}} = 20\text{ k}\Omega$

##### 例题 EXAMPLE 2.12
> **题目**：求图 2.40 中从电压源看进去的等效电阻 $R_{\text{eq}}$，并求 $I, I_1, I_2, V_1, V_2, V_3$ 以及各电阻吸收功率与电压源释放功率。

![](<../_assets/circuit-analysis-design/L3_fig2_40_ex2_12.png>)

**解**：
- $R_a = R_3 \parallel R_4 = \dfrac{5 \times 20}{5 + 20} = 4\text{ k}\Omega$，$R_{\text{eq}} = R_1 + R_2 + R_a = 2 + 3 + 4 = 9\text{ k}\Omega$
- $I = \dfrac{V_s}{R_{\text{eq}}} = \dfrac{9\text{ V}}{9\text{ k}\Omega} = 1\text{ mA}$
- $V_1 = R_1 I = 2\text{ V}$，$V_2 = R_2 I = 3\text{ V}$，$V_3 = R_a I = 4\text{ V}$
- $I_1 = \dfrac{V_3}{R_3} = \dfrac{4}{5\text{ k}\Omega} = 0.8\text{ mA}$，$I_2 = \dfrac{V_3}{R_4} = \dfrac{4}{20\text{ k}\Omega} = 0.2\text{ mA}$
- 功率计算：
  - $P_{R1} = I V_1 = 2\text{ mW}$，$P_{R2} = I V_2 = 3\text{ mW}$，$P_{R3} = I_1 V_3 = 3.2\text{ mW}$，$P_{R4} = I_2 V_3 = 0.8\text{ mW}$
  - 电阻总吸收功率 $= 2 + 3 + 3.2 + 0.8 = 9\text{ mW}$
  - 电压源功率 $P_{V_s} = -I V_s = -9\text{ mW}$（释放 $9\text{ mW}$）

##### 例题 EXAMPLE 2.13
> **题目**：求图 2.43 中从电压源看进去的 $R_{\text{eq}}$，并求 $I_1, I_2, I_3, I_4, I_5$、节点电压 $V_1, V_2$ 以及各元件功率。

![](<../_assets/circuit-analysis-design/L3_fig2_43_ex2_13.png>)

**解**：
1. **等效电阻**：
   - $R_a = R_4 \parallel R_5 = \dfrac{4 \times 6}{4 + 6} = 2.4\text{ k}\Omega$
   - $R_b = R_3 + R_a = 1.6 + 2.4 = 4\text{ k}\Omega$
   - $R_c = R_2 \parallel R_b = \dfrac{16 \times 4}{16 + 4} = 3.2\text{ k}\Omega$
   - $R_{\text{eq}} = R_1 + R_c = 1.8 + 3.2 = 5\text{ k}\Omega$
2. **电流与电压**：
   - $I_1 = \dfrac{V_s}{R_{\text{eq}}} = \dfrac{10\text{ V}}{5\text{ k}\Omega} = 2\text{ mA}$
   - $V_{R1} = R_1 I_1 = 3.6\text{ V}$，$V_1 = V_s - V_{R1} = 6.4\text{ V}$（即 $V_{R2} = V_1 = 6.4\text{ V}$）
   - $I_2 = \dfrac{V_1}{R_2} = \dfrac{6.4}{16\text{ k}\Omega} = 0.4\text{ mA}$，$I_3 = I_1 - I_2 = 1.6\text{ mA}$
   - $V_{R3} = R_3 I_3 = 1.6\text{ k}\Omega \times 1.6\text{ mA} = 2.56\text{ V}$
   - $V_2 = V_1 - V_{R3} = 6.4 - 2.56 = 3.84\text{ V}$（即 $V_{R4} = V_{R5} = V_2 = 3.84\text{ V}$）
   - $I_4 = \dfrac{V_2}{R_4} = \dfrac{3.84}{4\text{ k}\Omega} = 0.96\text{ mA}$，$I_5 = \dfrac{V_2}{R_5} = \dfrac{3.84}{6\text{ k}\Omega} = 0.64\text{ mA}$
3. **功率计算**：
   - $P_{R1} = I_1 V_{R1} = 7.2\text{ mW}$，$P_{R2} = I_2 V_{R2} = 2.56\text{ mW}$，$P_{R3} = I_3 V_{R3} = 4.096\text{ mW}$
   - $P_{R4} = I_4 V_{R4} = 3.6864\text{ mW}$，$P_{R5} = I_5 V_{R5} = 2.4576\text{ mW}$
   - 电阻总吸收功率 $= 7.2 + 2.56 + 4.096 + 3.6864 + 2.4576 = 20\text{ mW}$
   - 电压源功率 $P_{V_s} = -I_1 V_s = -20\text{ mW}$（释放 $20\text{ mW}$）

##### 例题 EXAMPLE 2.14
> **题目**：求图 2.46 中从电流源看进去的等效电阻 $R_{\text{eq}}$，并求 $I_a, I_1, I_2, I_3, I_4, I_5, I_6, I_7$ 以及节点电压 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L3_fig2_46_ex2_14.png>)

**解**：
1. **电流源左侧等效电阻 $R_a$**：
   - $R_8 = R_1 \parallel R_2 = \dfrac{20 \times 60}{20 + 60} = 15\text{ k}\Omega$
   - $R_9 = R_3 + R_8 = 5 + 15 = 20\text{ k}\Omega$
   - $R_a = R_4 \parallel R_9 = \dfrac{30 \times 20}{30 + 20} = 12\text{ k}\Omega$
2. **电流源右侧等效电阻 $R_b$**：
   - $R_{10} = R_6 \parallel R_7 = \dfrac{24 \times 40}{24 + 40} = 15\text{ k}\Omega$
   - $R_b = R_5 + R_{10} = 21 + 15 = 36\text{ k}\Omega$
3. **总等效电阻**：
   $$R_{\text{eq}} = R_a \parallel R_b = \frac{12 \times 36}{12 + 36} = 9\text{ k}\Omega$$
4. **节点电压与各支路电流**：
   - $V_1 = R_{\text{eq}} I_s = 9\text{ k}\Omega \times 2\text{ mA} = 18\text{ V}$
   - $I_a = \dfrac{V_1}{R_a} = \dfrac{18}{12\text{ k}\Omega} = 1.5\text{ mA}$，$I_5 = I_s - I_a = 0.5\text{ mA}$
   - $I_4 = \dfrac{V_1}{R_4} = \dfrac{18}{30\text{ k}\Omega} = 0.6\text{ mA}$，$I_3 = I_a - I_4 = 0.9\text{ mA}$
   - $V_2 = V_1 - R_3 I_3 = 18 - 5\text{ k}\Omega \times 0.9\text{ mA} = 13.5\text{ V}$
   - $I_1 = \dfrac{V_2}{R_1} = \dfrac{13.5}{20\text{ k}\Omega} = 0.675\text{ mA}$，$I_2 = \dfrac{V_2}{R_2} = \dfrac{13.5}{60\text{ k}\Omega} = 0.225\text{ mA}$
   - $V_3 = V_1 - R_5 I_5 = 18 - 21\text{ k}\Omega \times 0.5\text{ mA} = 7.5\text{ V}$
   - $I_6 = \dfrac{V_3}{R_6} = \dfrac{7.5}{24\text{ k}\Omega} = 0.3125\text{ mA}$，$I_7 = \dfrac{V_3}{R_7} = \dfrac{7.5}{40\text{ k}\Omega} = 0.1875\text{ mA}$

---

## Circuit Analysis and Design — Lecture 4: Circuit Laws (Voltage & Current Divider Rules)

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：串并联等效电阻与 KCL/KVL 复习、分压定律（Voltage Divider Rule）、分流定律（Current Divider Rule）

---

### 1. 核心定律复习（Review）

- **电阻公式**：$R = \dfrac{l}{\sigma A} = \dfrac{\rho l}{A}$
- **欧姆定律**：$V = RI$，$I = \dfrac{V}{R}$，$R = \dfrac{V}{I}$
- **KCL**：流入任一节点的电流之和等于流出该节点的电流之和（$\sum I = 0$）。
- **KVL**：沿任一闭合回路或网孔绕行一周，所有支路电压降的代数和为零（$\sum V_{\text{drop}} = 0$）。
- **串联等效电阻**：$R_{\text{eq}} = R_1 + R_2 + \dots + R_n$
- **并联等效电阻**：$R_{\text{eq}} = R_1 \parallel R_2 \parallel \dots \parallel R_n = \dfrac{1}{\frac{1}{R_1} + \frac{1}{R_2} + \dots + \frac{1}{R_n}}$；两电阻并联时 $R_{\text{eq}} = \dfrac{R_1 R_2}{R_1 + R_2}$。

---

### 2. 分压定律（Voltage Divider Rule, VDR）

#### 2.1 两个串联电阻的分压公式
如图 2.49 所示，电压源 $V_s$ 接在串联电阻 $R_1, R_2$ 两端，回路电流 $I = \dfrac{V_s}{R_1 + R_2}$，各电阻分得的电压为：
$$V_1 = V_s \cdot \frac{R_1}{R_1 + R_2}, \qquad V_2 = V_s \cdot \frac{R_2}{R_1 + R_2}$$
**物理规律**：串联电路中，电压按**电阻值成正比**分配（电阻越大，分压越高）。

![](<../_assets/circuit-analysis-design/L4_fig2_49_voltage_divider.png>)

#### 2.2 $n$ 个串联电阻的分压公式
当 $n$ 个电阻 $R_1, R_2, \dots, R_n$ 串联接于电压源 $V_s$ 时，第 $i$ 个电阻 $R_i$ 两端的电压为：
$$V_i = V_s \cdot \frac{R_i}{R_1 + R_2 + \dots + R_n}$$

##### 例题（图 2.50 & 2.51 分压定律应用）
> **题目**：求图 2.50 所示电路中的 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L4_fig2_50_51_vdr_ex.png>)

**解**：先将各并联支路合并为串联等效电阻（图 2.51）：
- $R_a = R_1 \parallel R_2 = \dfrac{2 \times 3}{2 + 3} = 1.2\text{ k}\Omega$
- $R_b = R_3 \parallel R_4 = \dfrac{2 \times 6}{2 + 6} = 1.5\text{ k}\Omega$
- $R_c = R_5 \parallel R_6 = \dfrac{3.45 \times 6.9}{3.45 + 6.9} = 2.3\text{ k}\Omega$
- 总电阻 $R_{\text{tot}} = R_a + R_b + R_c = 1.2 + 1.5 + 2.3 = 5\text{ k}\Omega$，由分压公式：
  $$V_1 = 10 \times \frac{1.2}{5} = 2.4\text{ V}, \quad V_2 = 10 \times \frac{1.5}{5} = 3\text{ V}, \quad V_3 = 10 \times \frac{2.3}{5} = 4.6\text{ V}$$

##### 例题 EXAMPLE 2.15
> **题目**：求图 2.52 所示电路中的 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L4_fig2_52_ex2_15.png>)

**解**：
- 合并并联电阻 $R_2, R_3$：$R_a = R_2 \parallel R_3 = \dfrac{4 \times 6}{4 + 6} = 2.4\text{ k}\Omega$
- 串联总电阻：$R_1 + R_a + R_4 = 1.2 + 2.4 + 3.4 = 7\text{ k}\Omega$
- 由分压公式：
  $$V_1 = 14 \times \frac{1.2}{7} = 2.4\text{ V}, \quad V_2 = 14 \times \frac{2.4}{7} = 4.8\text{ V}, \quad V_3 = 14 \times \frac{3.4}{7} = 6.8\text{ V}$$

##### 例题 EXAMPLE 2.16
> **题目**：求图 2.54 所示电路中的节点电压 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L4_fig2_54_ex2_16.png>)

**解**：
1. **化简为串联分压电路**：
   - 左侧 $R_1$ 与 $(R_2 + R_3)$ 并联：
     $$R_a = R_1 \parallel (R_2 + R_3) = 28 \parallel (20 + 32) = \frac{28 \times 52}{28 + 52} = 18.2\text{ k}\Omega$$
   - 右侧 $R_4$ 与 $(R_5 + R_6)$ 并联：
     $$R_b = R_4 \parallel (R_5 + R_6) = 38 \parallel (27 + 30) = \frac{38 \times 57}{38 + 57} = 22.8\text{ k}\Omega$$
2. **求 $V_1$**：
   $$V_1 = V_s \cdot \frac{R_b}{R_a + R_b} = 20.5 \times \frac{22.8}{18.2 + 22.8} = 20.5 \times \frac{22.8}{41} = 11.4\text{ V}$$
3. **求 $V_3$**（$R_5, R_6$ 串联接在 $V_1$ 与地之间）：
   $$V_3 = V_1 \cdot \frac{R_6}{R_5 + R_6} = 11.4 \times \frac{30}{27 + 30} = 11.4 \times \frac{30}{57} = 6\text{ V}$$
4. **求 $V_2$**（$R_2, R_3$ 串联接在 $V_s = 20.5\text{ V}$ 与 $V_1 = 11.4\text{ V}$ 之间）：
   $$V_2 = V_1 + (V_s - V_1)\cdot \frac{R_3}{R_2 + R_3} = 11.4 + (20.5 - 11.4)\times \frac{32}{20 + 32} = 11.4 + 9.1 \times \frac{32}{52} = 17\text{ V}$$

---

### 3. 分流定律（Current Divider Rule, CDR）

#### 3.1 两个并联电阻的分流公式
如下图所示，电流源 $I_s$ 接入并联电阻 $R_1, R_2$，并联电压 $V = I_s (R_1 \parallel R_2)$，各支路电流为：
$$I_1 = I_s \cdot \frac{G_1}{G_1 + G_2} = I_s \cdot \frac{R_2}{R_1 + R_2}, \qquad I_2 = I_s \cdot \frac{G_2}{G_1 + G_2} = I_s \cdot \frac{R_1}{R_1 + R_2}$$
**物理规律**：并联电路中，电流按**电导值成正比**（即与电阻值成反比）分配——电阻越小的支路流过的电流越大。

![](<../_assets/circuit-analysis-design/L4_current_divider_2.png>)

#### 3.2 $n$ 个并联电阻的分流公式
当 $n$ 个电阻 $R_1, R_2, \dots, R_n$ 并联接于电流源 $I_s$ 时，第 $i$ 条支路的电流为：
$$I_i = I_s \cdot \frac{\frac{1}{R_i}}{\frac{1}{R_1} + \frac{1}{R_2} + \dots + \frac{1}{R_n}} = I_s \cdot \frac{G_i}{G_1 + G_2 + \dots + G_n}$$

##### 例题（图 2.59 & 2.60 分流定律应用）
> **题目**：求图 2.59 所示电路中的 $I_1, I_2, I_3$。

![](<../_assets/circuit-analysis-design/L4_fig2_59_60_cdr_ex.png>)

**解**：先将电流源左侧和右侧支路化简为等效电阻（图 2.60）：
- $R_a = R_3 + (R_1 \parallel R_2) = 0.8 + \dfrac{2 \times 3}{2 + 3} = 0.8 + 1.2 = 2\text{ k}\Omega$
- $R_b = R_7 + (R_5 \parallel R_6) = 2.6 + \dfrac{4 \times 6}{4 + 6} = 2.6 + 2.4 = 5\text{ k}\Omega$
- 此时 $R_a = 2\text{ k}\Omega$、$R_4 = 10\text{ k}\Omega$、$R_b = 5\text{ k}\Omega$ 三条支路并联，总电导 $\frac{1}{2} + \frac{1}{10} + \frac{1}{5} = \frac{8}{10}\text{ mS}$，由分流公式：
  $$I_1 = 2 \times \frac{1/2}{8/10} = 2 \times \frac{5}{8} = 1.25\text{ mA}, \quad I_2 = 2 \times \frac{1/10}{8/10} = 0.25\text{ mA}, \quad I_3 = 2 \times \frac{1/5}{8/10} = 0.5\text{ mA}$$

##### 例题 EXAMPLE 2.17
> **题目**：在图 2.61 所示电路中，利用分流定律求电流 $I_1, I_2, I_3, I_4, I_5$。

![](<../_assets/circuit-analysis-design/L4_fig2_61_ex2_17.png>)

**解**：
- 左侧 $R_1 \parallel R_2$ 直接流过总电流 $I_s = 22\text{ mA}$：
  $$I_1 = 22 \times \frac{R_2}{R_1 + R_2} = 22 \times \frac{7}{4 + 7} = 14\text{ mA}, \qquad I_2 = 22 \times \frac{R_1}{R_1 + R_2} = 22 \times \frac{4}{4 + 7} = 8\text{ mA}$$
- 汇合后的总电流 $22\text{ mA}$ 进入右侧并联支路 $R_3, R_4, R_5$（$\frac{1}{2} + \frac{1}{4} + \frac{1}{6} = \frac{11}{12}\text{ mS}$）：
  $$I_3 = 22 \times \frac{1/2}{11/12} = 12\text{ mA}, \qquad I_4 = 22 \times \frac{1/4}{11/12} = 6\text{ mA}, \qquad I_5 = 22 \times \frac{1/6}{11/12} = 4\text{ mA}$$

##### 例题 EXAMPLE 2.18
> **题目**：求图 2.63 所示电路中的 $I_1, I_2, I_3, I_4, I_5, I_6, I_7, I_8, I_9$。

![](<../_assets/circuit-analysis-design/L4_fig2_63_ex2_18.png>)

**解**：
1. **求三条主并联支路的等效电阻**：
   - 支路 1：$R_1 = 7.5\text{ k}\Omega$
   - 支路 2：$R_{\text{br2}} = R_2 + (R_3 \parallel R_4) = 2 + (2 \parallel 2) = 2 + 1 = 3\text{ k}\Omega$
   - 支路 3：$R_{\text{br3}} = (R_5 \parallel R_6) + (R_7 \parallel R_8) = (4 \parallel 12) + (3 \parallel 6) = 3 + 2 = 5\text{ k}\Omega$
2. **第一级分流（求 $I_1, I_2, I_3$）**：
   总电导 $G_{\text{tot}} = \dfrac{1}{7.5} + \dfrac{1}{3} + \dfrac{1}{5} = \dfrac{2 + 5 + 3}{15} = \dfrac{10}{15} = \dfrac{2}{3}\text{ mS}$：
   $$I_1 = 10 \times \frac{2/15}{10/15} = 2\text{ mA}, \qquad I_2 = 10 \times \frac{5/15}{10/15} = 5\text{ mA}, \qquad I_3 = 10 \times \frac{3/15}{10/15} = 3\text{ mA}$$
3. **第二级分流（求 $I_4 \sim I_9$）**：
   - $I_2 = 5\text{ mA}$ 在 $R_3 = 2\text{ k}\Omega$ 与 $R_4 = 2\text{ k}\Omega$ 间平分：
     $$I_4 = 5 \times \frac{2}{2 + 2} = 2.5\text{ mA}, \qquad I_5 = 2.5\text{ mA}$$
   - $I_3 = 3\text{ mA}$ 在 $R_5 = 4\text{ k}\Omega$ 与 $R_6 = 12\text{ k}\Omega$ 间分流：
     $$I_6 = 3 \times \frac{12}{4 + 12} = 2.25\text{ mA}, \qquad I_7 = 3 \times \frac{4}{4 + 12} = 0.75\text{ mA}$$
   - $I_3 = 3\text{ mA}$ 汇合后在 $R_7 = 3\text{ k}\Omega$ 与 $R_8 = 6\text{ k}\Omega$ 间分流：
     $$I_8 = 3 \times \frac{6}{3 + 6} = 2\text{ mA}, \qquad I_9 = 3 \times \frac{3}{3 + 6} = 1\text{ mA}$$

---

## Circuit Analysis and Design — Lecture 5: Circuit Analysis Methods (Nodal Analysis & Supernode)

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：节点电压分析法（Nodal Analysis）、超节点（Supernode）

---

### 1. 节点电压分析法（Nodal Analysis）

#### 1.1 基本原理与求解步骤
节点分析法基于**基尔霍夫电流定律（KCL）**，用于求解电路中所有未知的节点电压：
1. **识别节点（Identification）**：找出电路中所有主要/基本节点（连接 3 条及以上支路的节点），选定接地节点为**参考节点（$0\text{ V}$）**；直接通过电压源接地的节点电压为已知量。
2. **标注变量（Labelling）**：为所有未知节点标注节点电压（如 $V_1, V_2, V_3$）。
3. **列写节点方程（Writing Nodal Equations）**：对每个未知电压节点列写 KCL 方程（通常令流出节点的电流之和为零），并用欧姆定律将各支路电流表示为节点电压的函数。
4. **求解方程组（Solve）**：通过消元法、代入法或克拉默法则（Cramer's Rule）求出各节点电压，再用欧姆定律求各支路电流。

#### 1.2 经典演示：含两个未知节点电压的电路
> **题目**：如下图所示电路中，求节点电压 $V_1, V_2$。

![](<../_assets/circuit-analysis-design/L5_two_nodes_example.png>)

**解**：
- **节点 1（KCL）**：$I_1 + I_2 + I_3 = 0 \implies \dfrac{V_1 - 12}{4000} + \dfrac{V_1}{1000} + \dfrac{V_1 - V_2}{2000} = 0$  
  两边乘 $4000$：$7V_1 - 2V_2 = 12$　　(1)
- **节点 2（KCL）**：$I_4 + I_5 + I_6 = 0 \implies \dfrac{V_2 - V_1}{2000} + \dfrac{V_2}{2000} - 6\times 10^{-3} = 0$  
  两边乘 $2000$：$-V_1 + 2V_2 = 12$　　(2)
- 矩阵形式：$\begin{bmatrix} 7 & -2 \\ -1 & 2 \end{bmatrix}\begin{bmatrix} V_1 \\ V_2 \end{bmatrix} = \begin{bmatrix} 12 \\ 12 \end{bmatrix}$
- 将 (1) 与 (2) 相加：$6V_1 = 24 \implies V_1 = 4\text{ V}$，代入得 $V_2 = 8\text{ V}$。

---

### 2. 节点分析法典型例题

##### 例题 EXAMPLE 3.1
> **题目**：求图 3.4 所示电路中的节点电压 $V_1, V_2$。

![](<../_assets/circuit-analysis-design/L5_fig3_4_ex3_1.png>)

**解**：
- **节点 1**：$\dfrac{V_1 - 5}{6000} + \dfrac{V_1 - V_2}{3000} - 2\times 10^{-3} = 0 \xrightarrow{\times 6000} 3V_1 - 2V_2 = 17$　　(1)
- **节点 2**：$\dfrac{V_2}{9000} + \dfrac{V_2 - 5}{12000} + \dfrac{V_2 - V_1}{3000} = 0 \xrightarrow{\times 36000} -12V_1 + 19V_2 = 15$　　(2)
- 由 $4\times(1) + (2)$：$11V_2 = 83 \implies V_2 = \dfrac{83}{11} \approx 7.5455\text{ V}$
- 代入 (1)：$V_1 = \dfrac{2V_2 + 17}{3} \approx 10.6970\text{ V}$。

##### 例题 EXAMPLE 3.2
> **题目**：求图 3.6（及图 3.7）所示电路中的节点电压 $V_1, V_2$。

![](<../_assets/circuit-analysis-design/L5_fig3_6_7_ex3_2.png>)

**解**：
- **节点 1**：$\dfrac{V_1 - 5}{1000} + \dfrac{V_1}{8000} + \dfrac{V_1 - V_2}{2000} = 0 \xrightarrow{\times 8000} 13V_1 - 4V_2 = 40$　　(1)
- **节点 2**：$\dfrac{V_2 - 5}{4000} + \dfrac{V_2}{1000} + \dfrac{V_2 - V_1}{2000} - 0.002 = 0 \xrightarrow{\times 4000} -2V_1 + 7V_2 = 13$　　(2)
- 由 (1) 得 $V_2 = 3.25V_1 - 10$，代入 (2) 得 $20.75V_1 = 83 \implies V_1 = 4\text{ V}$，$V_2 = 3\text{ V}$。

##### 例题 EXAMPLE 3.3（三节点电路）
> **题目**：求图 3.9 所示电路中的 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L5_fig3_9_ex3_3.png>)

**解**：
- **节点 1**：$\dfrac{V_1 - 20}{1000} + \dfrac{V_1 - V_2}{2500} + \dfrac{V_1 - V_3}{3000} = 0 \xrightarrow{\times 15000} 26V_1 - 6V_2 - 5V_3 = 300$　　(1)
- **节点 2**：$\dfrac{V_2 - 20}{2500} + \dfrac{V_2 - V_1}{2500} + \dfrac{V_2 - V_3}{4000} + \dfrac{V_2}{2000} = 0 \xrightarrow{\times 20000} -8V_1 + 31V_2 - 5V_3 = 160$　　(2)
- **节点 3**：$\dfrac{V_3 - V_1}{3000} + \dfrac{V_3 - V_2}{4000} + \dfrac{V_3}{1500} = 0 \xrightarrow{\times 12000} -4V_1 - 3V_2 + 15V_3 = 0$　　(3)
- 消去 $V_3$：
  - $3\times(1) + (3) \implies 74V_1 - 21V_2 = 900$　　(4)
  - $3\times(2) + (3) \implies -28V_1 + 90V_2 = 480$　　(5)
- 由 $30\times(4) + 7\times(5)$：$2024V_1 = 30360 \implies V_1 = 15\text{ V}$，回代得 $V_2 = 10\text{ V}$，$V_3 = 6\text{ V}$。

##### 例题 EXAMPLE 3.4（含受控电流源 VCCS）
> **题目**：求图 3.11 所示电路中的 $V_1, V_2$ 及各支路电流 $I_1 \sim I_5$。

![](<../_assets/circuit-analysis-design/L5_fig3_11_ex3_4.png>)

**解**：
- **节点 1**：$\dfrac{V_1 - 3}{500} + \dfrac{V_1 - V_2}{100} - 0.002V_1 + \dfrac{V_1}{1000} = 0 \xrightarrow{\times 1000} 11V_1 - 10V_2 = 6$　　(1)
- **节点 2**：$\dfrac{V_2 - V_1}{100} + 0.002V_1 + \dfrac{V_2}{1000} = 0 \xrightarrow{\times 1000} -8V_1 + 11V_2 = 0$　　(2)
- 联立解得：$V_2 = \dfrac{48}{41} \approx 1.1707\text{ V}$，$V_1 = \dfrac{11}{8}V_2 \approx 1.6098\text{ V}$。
- 各支路电流：
  - $I_1 = \dfrac{V_s - V_1}{R_1} \approx 2.7805\text{ mA}$，$I_2 = \dfrac{V_1}{R_2} \approx 1.6098\text{ mA}$
  - $I_3 = \dfrac{V_1 - V_2}{R_3} \approx 4.3902\text{ mA}$，$I_4 = \dfrac{V_2}{R_4} \approx 1.1707\text{ mA}$，$I_5 = 0.002V_1 \approx 3.2195\text{ mA}$。

##### 例题 EXAMPLE 3.6
> **题目**：求图 3.15 所示电路中的 $V_1$ 和 $V_2$。

![](<../_assets/circuit-analysis-design/L5_fig3_15_ex3_6.png>)

**解**：
- **节点 1（KCL）**：
  $$\frac{V_1 - 0.5}{100} + \frac{V_1}{2000} + \frac{V_1 - V_2}{10000} = 0 \xrightarrow{\times 10000} 106V_1 - V_2 = 50 \quad (1)$$
- **节点 2（KCL）**：
  $$\frac{V_2 - V_1}{10000} + 0.005V_1 + \frac{V_2}{3000} = 0 \xrightarrow{\times 30000} 147V_1 + 13V_2 = 0 \implies V_2 = -\frac{147}{13}V_1 \quad (2)$$
- 将 (2) 代入 (1)：
  $$\left(106 + \frac{147}{13}\right)V_1 = 50 \implies \frac{1525}{13}V_1 = 50 \implies V_1 = \frac{26}{61} \approx 0.4262\text{ V}$$
  $$V_2 = -\frac{147}{13} \times \frac{26}{61} = -\frac{294}{61} \approx -4.8197\text{ V}$$

---

### 3. 超节点（Supernode）

#### 3.1 概念与求解方法
当电路中**两个未知电压节点之间直接连接有一个电压源**（独立或受控）时，流过该电压源的电流未知，无法单独对这两个节点列写含该电流的 KCL 方程。此时将这两个节点及其中间的电压源合并为一个**超节点（Supernode）**，列写两个方程：
1. **约束方程（Constraint Equation）**：由电压源极性与数值直接给出两节点电压之差（如 $V_1 - V_2 = 1\text{ V}$）。
2. **超节点 KCL 方程**：对整个超节点边界列写流出电流之和为零的方程（忽略超节点内部电流）。

![](<../_assets/circuit-analysis-design/L5_supernode_concept.png>)

**图例求解**：
- 约束方程：$V_1 - V_2 = 1 \implies V_1 = V_2 + 1$
- 超节点 KCL：$-3 + \dfrac{V_1}{2} + \dfrac{V_2}{1} + 2 = 0 \implies V_1 + 2V_2 = 2$
- 联立解得：$V_2 = \dfrac{1}{3}\text{ V}$，$V_1 = \dfrac{4}{3}\text{ V}$。

#### 3.2 超节点典型例题

##### 例题（图 3.17 & 3.18 超节点推导）
> **题目**：求图 3.18 所示电路中的 $V_1$ 和 $V_2$。

![](<../_assets/circuit-analysis-design/L5_fig3_18_supernode.png>)

**解**：
- **约束方程**：$V_2 - V_1 = 4 \implies V_2 = V_1 + 4$　　(1)
- **超节点（节点 1、2）KCL**：
  $$\frac{V_1 - 8}{2000} + \frac{V_1}{1000} + \frac{V_2 - 8}{1000} + \frac{V_2}{2000} = 0 \xrightarrow{\times 2000} 3V_1 + 3V_2 = 24 \quad (2)$$
- 将 (1) 代入 (2)：$6V_1 + 12 = 24 \implies V_1 = 2\text{ V}$，$V_2 = 6\text{ V}$。

##### 例题 EXAMPLE 3.7
> **题目**：求下图电路中的 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L5_ex3_7_supernode.png>)

**解**：
- **约束方程**：$V_1 = V_2 + 4$　　(1)
- **超节点（节点 1、2）KCL**：
  $$\frac{V_1 - 5}{1000} + \frac{V_1 - V_3}{5000} + \frac{V_2 - 5}{200} + \frac{V_2 - V_3}{2000} + \frac{V_2}{8000} = 0 \xrightarrow{\times 8000} 9.6V_1 + 45V_2 - 5.6V_3 = 240 \quad (2)$$
- **节点 3 KCL**：
  $$\frac{V_3 - V_1}{5000} + \frac{V_3 - V_2}{2000} + \frac{V_3}{2000} = 0 \xrightarrow{\times 10000} -2V_1 - 5V_2 + 12V_3 = 0 \quad (3)$$
- 将 (1) 代入 (2)、(3) 化简得：$54.6V_2 - 5.6V_3 = 201.6$ 与 $-7V_2 + 12V_3 = 8$，解得：$V_3 = 3\text{ V}$，$V_2 = 4\text{ V}$，$V_1 = 8\text{ V}$。

##### 例题 EXAMPLE 3.8
> **题目**：求下图电路中的 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L5_ex3_8_supernode.png>)

**解**：
- **约束方程**：$V_3 = V_2 + 7$　　(1)
- **超节点（节点 2、3）KCL**：
  $$\frac{V_2 - V_1}{2000} + \frac{V_2}{4000} + \frac{V_3 - V_1}{2000} + \frac{V_3}{1000} = 0 \xrightarrow{\times 4000} -4V_1 + 3V_2 + 6V_3 = 0$$
  代入 (1)：$-4V_1 + 9V_2 = -42$　　(2)
- **节点 1 KCL**：
  $$-0.009 + \frac{V_1 - V_2}{2000} + \frac{V_1 - V_3}{2000} = 0 \xrightarrow{\times 2000} 2V_1 - V_2 - V_3 = 18$$
  代入 (1)：$2V_1 - 2V_2 = 25 \implies 4V_1 - 4V_2 = 50$　　(3)
- (2) + (3) 得 $5V_2 = 8 \implies V_2 = 1.6\text{ V}$，回代得 $V_1 = 14.1\text{ V}$，$V_3 = 8.6\text{ V}$。

##### 例题 EXAMPLE 3.9（含受控电压源 VCVS 的超节点）
> **题目**：求图 3.23 所示电路中的 $V_1, V_2, V_3$。

![](<../_assets/circuit-analysis-design/L5_fig3_23_ex3_9.png>)

**解**：
- **约束方程**：图中 $v = V_3$，故 $V_2 - V_3 = \dfrac{v}{2} = 0.5V_3 \implies V_2 = 1.5V_3$　　(1)
- **超节点（节点 2、3）KCL**：
  $$\frac{V_2 - V_1}{1500} + \frac{V_2}{1000} + \frac{V_3 - V_1}{2000} + \frac{V_3}{2000} = 0 \xrightarrow{\times 6000} -7V_1 + 10V_2 + 6V_3 = 0$$
  代入 (1)：$-7V_1 + 21V_3 = 0 \implies V_1 = 3V_3$　　(2)
- **节点 1 KCL**：
  $$-0.005 + \frac{V_1}{6000} + \frac{V_1 - V_2}{1500} + \frac{V_1 - V_3}{2000} = 0 \xrightarrow{\times 6000} 8V_1 - 4V_2 - 3V_3 = 30$$
  代入 (1)、(2)：$24V_3 - 6V_3 - 3V_3 = 30 \implies 15V_3 = 30 \implies V_3 = 2\text{ V}$，进而 $V_1 = 6\text{ V}$，$V_2 = 3\text{ V}$。

---

## Circuit Analysis and Design — Lecture 6: Circuit Analysis Methods (Mesh Analysis & Supermesh)

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：网孔电流分析法（Mesh Analysis）、超网孔（Supermesh）、节点法与网孔法对比

---

### 1. 网孔电流分析法（Mesh Analysis）

#### 1.1 基本原理与求解步骤
网孔（Mesh）是内部不包含其他回路的最小闭合回路。网孔分析法基于**基尔霍夫电压定律（KVL）**，用于求解电路中所有未知的网孔电流：
1. **识别网孔（Identification）**：找出电路中所有独立网孔。
2. **标注网孔电流（Label）**：为每个网孔指定**顺时针（Clockwise）**方向的网孔电流（如 $I_1, I_2, I_3$）。若某网孔的外支路（不被其他网孔共享）含电流源，则该网孔电流直接已知（同向取正，反向取负）。
3. **列写网孔 KVL 方程（Writing Mesh Equations）**：对每个未知电流的网孔沿顺时针方向列写电压降之和为零的方程；共享支路上的电流为相邻两网孔电流之差。
4. **求解方程组（Solve）**：解出所有网孔电流后，利用欧姆定律计算各支路物理电流与电压。

#### 1.2 经典演示：三网孔电路分析
> **题目**：如下图所示电路中，求各网孔电流 $I_1, I_2, I_3$、各支路物理电流以及各元件两端电压。

![](<../_assets/circuit-analysis-design/L6_mesh_intro_setup.png>)

**解**：
1. **已知网孔电流**：网孔 3 外支路含 $I_s = 3\text{ mA}$（与顺时针 $I_3$ 反向），故 $I_3 = -3\text{ mA}$。
2. **网孔 1（KVL）**：$2000I_1 + 2000(I_1 - I_3) + 1000(I_1 - I_2) = 0 \implies 5I_1 - I_2 = -0.006$　　(1)
3. **网孔 2（KVL）**：$-10 + 1000(I_2 - I_1) + 2000(I_2 - I_3) = 0 \implies -I_1 + 3I_2 = 0.004$　　(2)
4. 联立 (1) 和 (2) 解得：$I_2 = 1\text{ mA}$，$I_1 = -1\text{ mA}$。
5. **各支路物理电流与电压**（见下图）：
   - $R_1$：$1\text{ mA}$（从右向左），$V_{R1} = 2\text{ V}$；$R_2$：$I_2 - I_1 = 2\text{ mA}$（从左向右），$V_{R2} = 2\text{ V}$
   - $R_3$：$I_1 - I_3 = 2\text{ mA}$（从右向左），$V_{R3} = 4\text{ V}$；$R_4$：$I_2 - I_3 = 4\text{ mA}$（从上向下），$V_{R4} = 8\text{ V}$
   - 电流源两端电压：$V_{R3} + V_{R4} = 4 + 8 = 12\text{ V}$。

![](<../_assets/circuit-analysis-design/L6_mesh_intro_currents.png>)

---

### 2. 网孔分析法典型例题

##### 例题 EXAMPLE 3.11
> **题目**：求图 3.29 所示电路中的 $I_1, I_2, I_3, V_1, V_2, I_{R2}$。

![](<../_assets/circuit-analysis-design/L6_fig3_29_ex3_11.png>)

**解**：
- 已知 $I_3 = I_s = 5\text{ mA}$。
- **Mesh 1（KVL）**：$5000I_1 + 4000(I_1 - I_2) + 2000(I_1 - I_3) = 0 \implies 11I_1 - 4I_2 = 0.01$　　(1)
- **Mesh 2（KVL）**：$3000(I_2 - I_3) + 4000(I_2 - I_1) + 2 = 0 \implies -4I_1 + 7I_2 = 0.013$　　(2)
- 联立 (1)、(2) 解得：$I_1 = 2\text{ mA}$，$I_2 = 3\text{ mA}$。
- 支路电流与节点电压：
  - $V_2 = R_4(I_3 - I_2) = 3\text{ k}\Omega \times 2\text{ mA} = 6\text{ V}$
  - $I_{R2} = I_3 - I_1 = 3\text{ mA}$，$V_1 = I_{R2}R_2 + V_2 = 6 + 6 = 12\text{ V}$。

##### 例题 EXAMPLE 3.12（四网孔电路）
> **题目**：求下图电路中的 $I_1, I_2, I_3, I_4, V_1, V_2$ 及各支路电流。

![](<../_assets/circuit-analysis-design/L6_ex3_12_meshes.png>)

**解**：
- 已知 $I_4 = -I_s = -3\text{ mA}$。
- **Mesh 1**：$10000I_1 + 4000(I_1 - I_3) + 3000(I_1 - I_2) = 0 \implies 17I_1 - 3I_2 - 4I_3 = 0$　　(1)
- **Mesh 2**：$-9 + 3000(I_2 - I_1) + 12000(I_2 - I_3) = 0 \implies -3I_1 + 15I_2 - 12I_3 = 0.009$　　(2)
- **Mesh 3**：$12000(I_3 - I_2) + 4000(I_3 - I_1) + 1000(I_3 - I_4) = 0 \implies -4I_1 - 12I_2 + 17I_3 = -0.003$　　(3)
- 联立求解得：$I_1 = 0.5\text{ mA}$，$I_2 = 1.5\text{ mA}$，$I_3 = 1\text{ mA}$。
- 节点电压与支路电流（见下图）：
  - $V_1 = R_4(I_2 - I_3) = 6\text{ V}$，$V_2 = R_5(I_3 - I_4) = 4\text{ V}$
  - $I_{R1}(\rightarrow) = 0.5\text{ mA}$，$I_{R2}(\rightarrow) = 1\text{ mA}$，$I_{R3}(\rightarrow) = 0.5\text{ mA}$，$I_{R4}(\downarrow) = 0.5\text{ mA}$，$I_{R5}(\downarrow) = 4\text{ mA}$。

![](<../_assets/circuit-analysis-design/L6_ex3_12_currents.png>)

##### 例题 EXAMPLE 3.13（含受控电流源 VCCS）
> **题目**：求图 3.34 所示电路中的 $I_1, I_2, I_3, V_1, V_2$。

![](<../_assets/circuit-analysis-design/L6_fig3_34_ex3_13.png>)

**解**：
1. **Mesh 3 约束关系**：受控电流源方向与顺时针 $I_3$ 相反，且控制电压 $v = R_4(I_2 - I_3) = 2000(I_2 - I_3)$：
   $$I_3 = -0.006v = -0.006 \times 2000(I_2 - I_3) = -12(I_2 - I_3) \implies 11I_3 = 12I_2 \implies I_3 = \frac{12}{11}I_2 \quad (1)$$
2. **Mesh 1（KVL）**：
   $$5000I_1 + 4000(I_1 - I_3) + 3000(I_1 - I_2) = 0 \implies 12I_1 - 3I_2 - 4I_3 = 0 \quad (2)$$
3. **Mesh 2（KVL）**：
   $$-6 + 3000(I_2 - I_1) + 2000(I_2 - I_3) = 0 \implies -3I_1 + 5I_2 - 2I_3 = 0.006 \quad (3)$$
4. 将 (1) 代入 (2)、(3) 联立求解：
   - $I_1 = \dfrac{162}{43}\text{ mA} \approx 3.7674\text{ mA}$
   - $I_2 = \dfrac{264}{43}\text{ mA} \approx 6.1395\text{ mA}$
   - $I_3 = \dfrac{288}{43}\text{ mA} \approx 6.6977\text{ mA}$
5. 节点电压：
   - $V_1 = v = 2000(I_2 - I_3) = -\dfrac{48}{43} \approx -1.1163\text{ V}$
   - $V_2 = V_1 - 4000(I_1 - I_3) = \dfrac{456}{43} \approx 10.6047\text{ V}$。

---

### 3. 超网孔（Supermesh）

#### 3.1 概念与求解方法
当**一个电流源位于两个网孔的公共支路上**时，电流源两端电压 $v$ 未知，无法单独为这两个网孔列写 KVL 方程。此时将这两个网孔合并为一个不含该电流源支路的**超网孔（Supermesh）**，列写两个方程：
1. **超网孔 KVL 方程**：沿超网孔外边界列写电压降之和为零的方程（自动消去未知电压 $v$）。
2. **约束方程（Constraint Equation）**：由公共支路电流源数值与两网孔电流之差直接给出（与电流源同向的网孔电流减去反向的网孔电流）。

![](<../_assets/circuit-analysis-design/L6_supermesh_concept.png>)

#### 3.2 超网孔典型例题

##### 例题（超网孔演示电路）
> **题目**：求下图电路中的 $I_1, I_2, I_3$ 以及电流源两端电压 $v$。

![](<../_assets/circuit-analysis-design/L6_supermesh_example.png>)

**解**：
- **约束方程**：$I_3 - I_2 = I_s = 2\text{ mA} \implies I_3 = I_2 + 0.002$　　(1)
- **Supermesh（Mesh 2 & 3）KVL**：
  $$2000(I_3 - I_1) + 1000(I_2 - I_1) + 1000I_2 + 750I_3 = 0 \implies -3I_1 + 2I_2 + 2.75I_3 = 0$$
  代入 (1)：$-3I_1 + 4.75I_2 = -0.0055$　　(2)
- **Mesh 1 KVL**：
  $$-5 + 1000(I_1 - I_2) + 2000(I_1 - I_3) = 0 \implies 3I_1 - I_2 - 2I_3 = 0.005$$
  代入 (1)：$3I_1 - 3I_2 = 0.009$　　(3)
- (2) + (3) 得 $1.75I_2 = 0.0035 \implies I_2 = 2\text{ mA}$，进而 $I_1 = 5\text{ mA}$，$I_3 = 4\text{ mA}$。
- 电流源两端电压：$v = R_4 I_3 - R_3(I_1 - I_3) = 750(0.004) - 2000(0.001) = 1\text{ V}$。

##### 例题 EXAMPLE 3.16
> **题目**：求图 3.40 所示电路中的 $I_1, I_2, I_3, I_4$。

![](<../_assets/circuit-analysis-design/L6_fig3_40_ex3_16.png>)

**解**：
- 已知 $I_4 = -I_{s1} = -2\text{ mA}$；超网孔（Mesh 1 & 3）约束方程：$I_1 - I_3 = 4\text{ mA} \implies I_3 = I_1 - 0.004$　　(1)
- **Supermesh（Mesh 1 & 3）KVL**：
  $$1000I_1 + 5000(I_3 - I_4) + 2000(I_3 - I_2) + 10000(I_1 - I_2) = 0 \implies 3I_1 - 2I_2 = 0.003 \quad (2)$$
- **Mesh 2 KVL**：
  $$-20 + 10000(I_2 - I_1) + 2000(I_2 - I_3) = 0 \implies -2I_1 + 2I_2 = 0.002 \quad (3)$$
- (2) + (3) 得：$I_1 = 5\text{ mA}$，进而 $I_3 = 1\text{ mA}$，$I_2 = 6\text{ mA}$。

##### 例题 EXAMPLE 3.17（含受控电流源的超网孔）
> **题目**：求图 3.43 所示电路中的 $I_1, I_2, I_3, V_1, V_2$。

![](<../_assets/circuit-analysis-design/L6_fig3_43_ex3_17.png>)

**解**：
- **约束方程**（$v = R_1 I_1 = 6000I_1$）：
  $$I_3 - I_2 = 0.0005v = 0.0005 \times 6000I_1 = 3I_1 \implies I_3 = 3I_1 + I_2 \quad (1)$$
- **Supermesh（Mesh 2 & 3）KVL**：
  $$-8 + 4000(I_2 - I_1) + 500(I_3 - I_1) + 400I_3 = 0 \xrightarrow{\text{代入}(1)} -1.8I_1 + 4.9I_2 = 0.008 \quad (2)$$
- **Mesh 1 KVL**：
  $$6000I_1 + 500(I_1 - I_3) + 4000(I_1 - I_2) = 0 \xrightarrow{\text{代入}(1)} 9000I_1 - 4500I_2 = 0 \implies I_2 = 2I_1 \quad (3)$$
- 将 (3) 代入 (2)：$8I_1 = 0.008 \implies I_1 = 1\text{ mA}$，$I_2 = 2\text{ mA}$，$I_3 = 5\text{ mA}$。
- 节点电压：$V_2 = R_4 I_3 = 400 \times 0.005 = 2\text{ V}$，$V_1 = V_s - R_2(I_2 - I_1) = 8 - 4000(0.001) = 4\text{ V}$。

---

### 4. 节点分析法与网孔分析法对比（Nodal vs. Mesh Analysis）

| 对比维度 | 节点分析法 (Nodal Analysis) | 网孔分析法 (Mesh Analysis) |
| :--- | :--- | :--- |
| **未知变量** | 未知节点电压 (Unknown nodal voltages) | 未知网孔电流 (Unknown mesh currents) |
| **理论依据** | 基尔霍夫电流定律 (**KCL**) | 基尔霍夫电压定律 (**KVL**) |
| **欧姆定律用途** | 计算支路电流 (Branch Current) | 计算支路电压 (Branch Voltage) |
| **方程数量** | 等于未知节点电压个数 | 等于未知网孔电流个数 |
| **直接已知量** | 通过电压源接地的节点电压已知 | 仅属单一网孔外支路的电流源决定该网孔电流 |
| **特殊结构处理** | **超节点 (Supernode)**：两未知电压节点间连有电压源 | **超网孔 (Supermesh)**：两未知电流网孔共用电流源支路 |

---

## Circuit Analysis and Design — Lecture 7: Circuit Theorems (Superposition & Source Transformation)

> **课程信息**：Glasgow College Hainan, UESTC | Academic Year 2026/2027 – Semester 1  
> **参考教材**：James S. Kang, *Electric Circuits*, Cengage Learning (Pages 209–234)  
> **主题**：叠加原理（Superposition Principle）、电源等效变换（Source Transformation）

---

### 1. 叠加原理（Superposition Principle）

#### 1.1 基本概念与步骤
在线性电路中，若含有 $N$ 个独立电源（$N \ge 2$）：
1. **分步单独作用**：每次仅保留 **1 个** 独立电源，将其余 $N - 1$ 个独立电源**置零（Deactivate）**：
   - 独立**电压源**置零 $\longrightarrow$ **短路（Short-circuit）**；
   - 独立**电流源**置零 $\longrightarrow$ **开路（Open-circuit）**。
2. **求各分量响应**：分别求出每个独立电源单独作用时产生的电压或电流分量。
3. **代数叠加**：原电路的未知电压或电流等于各独立电源单独作用时对应响应的代数和。

> **注意**：
> - **受控源（Dependent Sources）不能置零**，必须在每个子电路中完整保留；
> - 叠加原理仅适用于**线性量**（电压、电流），**不适用于功率**（功率是电压/电流的二次函数）。

#### 1.2 经典演示（图 4.1 – 4.3）
> **题目**：利用叠加原理求图 4.1 电路中的电压 $V_1$ 与电流 $I$。

![](<../_assets/circuit-analysis-design/L7_fig4_1_to_3_superposition_intro.png>)

**解**：
1. **$V_s = 5\text{ V}$ 单独作用（$I_s$ 开路，图 4.2）**：
   $$V_{11} = V_s \cdot \frac{R_2}{R_1 + R_2} = 5 \times \frac{2}{3 + 2} = 2\text{ V}, \qquad I_a = \frac{V_s}{R_1 + R_2} = \frac{5\text{ V}}{5\text{ k}\Omega} = 1\text{ mA}$$
2. **$I_s = 5\text{ mA}$ 单独作用（$V_s$ 短路，图 4.3）**：
   - 由分流定律：$I_2 = I_s \cdot \dfrac{R_1}{R_1 + R_2} = 5 \times \dfrac{3}{5} = 3\text{ mA}$
   - $V_{12} = R_2 I_2 = 2\text{ k}\Omega \times 3\text{ mA} = 6\text{ V}$
   - 由 KCL：$I_b = -(I_s - I_2) = -(5 - 3) = -2\text{ mA}$
3. **叠加**：
   $$V_1 = V_{11} + V_{12} = 2 + 6 = 8\text{ V}, \qquad I = I_a + I_b = 1 + (-2) = -1\text{ mA}$$

---

#### 1.3 叠加原理典型例题

##### 例题 EXAMPLE 4.1
> **题目**：用叠加原理求图 4.4 电路中的节点电压 $V_1$。

![](<../_assets/circuit-analysis-design/L7_fig4_4_to_6_ex4_1.png>)

**解**：
1. **$V_s = 10\text{ V}$ 单独作用（$I_s$ 开路，图 4.5）**：
   - $R_a = R_1 \parallel R_3 = \dfrac{4 \times 16}{4 + 16} = 3.2\text{ k}\Omega$
   - 分压公式：$V_{11} = 10 \times \dfrac{3.2}{6.8 + 3.2} = 3.2\text{ V}$
2. **$I_s = 2.5\text{ mA}$ 单独作用（$V_s$ 短路，图 4.6）**：
   - $R_b = R_a \parallel R_2 = \dfrac{3.2 \times 6.8}{3.2 + 6.8} = 2.176\text{ k}\Omega$
   - $V_{12} = R_b I_s = 2.176\text{ k}\Omega \times 2.5\text{ mA} = 5.44\text{ V}$
3. **叠加**：$V_1 = V_{11} + V_{12} = 3.2 + 5.44 = 8.64\text{ V}$。

##### 例题 EXAMPLE 4.2（三独立源叠加）
> **题目**：用叠加原理求图 4.8 电路中的节点电压 $V_1$。

![](<../_assets/circuit-analysis-design/L7_fig4_8_ex4_2_orig.png>)

![](<../_assets/circuit-analysis-design/L7_fig4_9_to_11_ex4_2_sub.png>)

**解**：先计算两个常用并联组合：$R_1 \parallel R_2 = 22.5 \parallel 40 = 14.4\text{ k}\Omega$，$R_4 \parallel R_5 = 48 \parallel 12 = 9.6\text{ k}\Omega$。
1. **$V_{s1} = 10\text{ V}$ 单独作用（图 4.9，$I_s$ 开路、$V_{s2}$ 短路）**：
   - 节点 1 右侧等效电阻：$R_{\text{eq1}} = R_2 \parallel (R_3 + R_4 \parallel R_5) = 40 \parallel (40 + 9.6) = \dfrac{40 \times 49.6}{89.6} = \dfrac{620}{28}\text{ k}\Omega \approx 22.1429\text{ k}\Omega$
   - 分压求 $V_{11}$：$V_{11} = 10 \times \dfrac{R_{\text{eq1}}}{22.5 + R_{\text{eq1}}} = 4.96\text{ V}$
2. **$I_s = 1\text{ mA}$ 单独作用（图 4.10，$V_{s1}, V_{s2}$ 短路）**：
   - 电流源左侧支路电阻 $R_3 + (R_1 \parallel R_2) = 40 + 14.4 = 54.4\text{ k}\Omega$，右侧电阻 $R_4 \parallel R_5 = 9.6\text{ k}\Omega$
   - 分流求 $I_3$：$I_3 = 1\text{ mA} \times \dfrac{9.6}{54.4 + 9.6} = \dfrac{9.6}{64} = 0.15\text{ mA}$
   - $V_{12} = I_3 (R_1 \parallel R_2) = 0.15\text{ mA} \times 14.4\text{ k}\Omega = 2.16\text{ V}$
3. **$V_{s2} = 20\text{ V}$ 单独作用（图 4.11，$V_{s1}$ 短路、$I_s$ 开路）**：
   - 节点 2 左侧等效电阻：$R_{\text{load2}} = R_4 \parallel [R_3 + (R_1 \parallel R_2)] = 48 \parallel 54.4 = 25.5\text{ k}\Omega$
   - 节点 2 电压：$V_{23} = 20 \times \dfrac{25.5}{12 + 25.5} = 13.6\text{ V}$
   - 分压求 $V_{13}$：$V_{13} = V_{23} \times \dfrac{14.4}{40 + 14.4} = 13.6 \times \dfrac{14.4}{54.4} = 3.60\text{ V}$
4. **叠加**：
   $$V_1 = V_{11} + V_{12} + V_{13} = 4.96 + 2.16 + 3.60 = 10.72\text{ V}$$

##### 例题 EXAMPLE 4.3（含受控电流源 VCCS 的叠加）
> **题目**：用叠加原理求图 4.13 所示电路中的输出电压 $V_o$。

![](<../_assets/circuit-analysis-design/L7_fig4_13_ex4_3_orig.png>)

![](<../_assets/circuit-analysis-design/L7_fig4_14_15_ex4_3_sub.png>)

**解**（受控源 $0.01v$ 在两个子电路中均保留）：
1. **$I_{s1} = 4\text{ mA}$ 单独作用（$I_{s2}$ 开路，图 4.14）**：
   - 分压关系：$v = (V_{11} - V_{01})\dfrac{R_2}{R_2 + R_3} = \dfrac{V_{11} - V_{01}}{3}$
   - 节点 1（KCL）：$-0.004 + \dfrac{V_{11}}{4000} + \dfrac{V_{11} - V_{01}}{3000} = 0 \implies 7V_{11} - 4V_{01} = 48$　　(1)
   - 节点 3（KCL）：$\dfrac{V_{01} - V_{11}}{3000} + \dfrac{V_{01}}{3000} + 0.01\dfrac{V_{11} - V_{01}}{3} = 0 \implies 9V_{11} - 8V_{01} = 0 \implies V_{11} = \dfrac{8}{9}V_{01}$　　(2)
   - 联立解得：$V_{01} = 21.6\text{ V}$。
2. **$I_{s2} = 2\text{ mA}$ 单独作用（$I_{s1}$ 开路，图 4.15）**：
   - 分压关系：$v = (-V_{22})\dfrac{R_2}{R_1 + R_2} = -\dfrac{V_{22}}{5}$
   - 节点 2（KCL）：$\dfrac{V_{22}}{5000} - 0.002 + \dfrac{V_{22} - V_{02}}{2000} = 0 \implies 7V_{22} - 5V_{02} = 20$　　(3)
   - 节点 3（KCL）：$\dfrac{V_{02} - V_{22}}{2000} + \dfrac{V_{02}}{3000} + 0.01\left(-\dfrac{V_{22}}{5}\right) = 0 \xrightarrow{\times 6000} 5V_{02} - 15V_{22} = 0 \implies V_{22} = \dfrac{1}{3}V_{02}$　　(4)
   - 联立解得：$-\dfrac{8}{3}V_{02} = 20 \implies V_{02} = -7.5\text{ V}$。
3. **叠加**：$V_o = V_{01} + V_{02} = 21.6 - 7.5 = 14.1\text{ V}$。

---

### 2. 电源等效变换（Source Transformation）

#### 2.1 独立源与受控源的等效变换规则
- **电压源串联电阻 $\Longleftrightarrow$ 电流源并联电阻**：
  $$I_s = \frac{V_s}{R_s} \quad \Longleftrightarrow \quad V_s = I_s R_s$$
  变换前后**串联/并联电阻阻值 $R_s$ 保持不变**，且从端子 $a, b$ 看进去具有相同的开路电压、短路电流和等效内阻。
- **同样适用于受控电源**（变换过程中需注意不要破坏控制量所在支路）。

![](<../_assets/circuit-analysis-design/L7_source_transform_indep.png>)

![](<../_assets/circuit-analysis-design/L7_source_transform_dep.png>)

#### 2.2 电源变换典型例题

##### 例题（图 4.22 – 4.26 独立源逐步变换）
> **题目**：利用电源变换求图 4.22 电路中的 $V_o$。

![](<../_assets/circuit-analysis-design/L7_fig4_22_to_24_st_intro1.png>)

![](<../_assets/circuit-analysis-design/L7_fig4_25_26_st_intro2.png>)

**解**：
1. $I_s = 3\text{ mA}$ 与 $R_1 = 1\text{ k}\Omega$ 并联 $\rightarrow$ $V_{s1} = 3\text{ V}$ 串联 $R_1$（图 4.23）；合并串联电阻 $R_a = R_1 + R_2 = 2\text{ k}\Omega$。
2. $V_{s1}, R_a \rightarrow I_{s1} = 1.5\text{ mA} \parallel R_a$；同时 $V_s = 6\text{ V}, R_3 = 3\text{ k}\Omega \rightarrow I_{s2} = 2\text{ mA} \parallel R_3$（图 4.24）。
3. 合并并联电流源 $I_{s3} = 1.5 + 2 = 3.5\text{ mA}$ 与并联电阻 $R_b = R_a \parallel R_3 = 2 \parallel 3 = 1.2\text{ k}\Omega$（图 4.25）。
4. 变换回电压源 $V_{s2} = R_b I_{s3} = 1.2 \times 3.5 = 4.2\text{ V}$ 串联 $R_b$（图 4.26），由分压公式：
   $$V_o = 4.2 \times \frac{1.8}{1.2 + 1.2 + 1.8} = 1.8\text{ V}$$

##### 例题（图 4.27 – 4.30 含受控源的电源变换）
> **题目**：利用电源变换求图 4.27 所示电路中的 $V_o$。

![](<../_assets/circuit-analysis-design/L7_fig4_27_to_30_st_dep_ex.png>)

**解**：
1. $I_s = 2\text{ mA} \parallel R_1 \rightarrow V_{s1} = 4\text{ V}$ 串联 $R_1$；受控源 $2v$ 串联 $R_3 \rightarrow \dfrac{2v}{R_3} \parallel R_3$（图 4.29）。
2. 合并 $R_a = R_3 \parallel R_4 = 1 \parallel 4 = 0.8\text{ k}\Omega$，再将 $\dfrac{2v}{R_3} \parallel R_a$ 变换回电压源 $\dfrac{2v R_a}{R_3}$ 串联 $R_a$（图 4.30）。
3. 沿单回路列 KVL（$v = 2000i$）：
   $$-4 + 2000i + 2000i + 800i + 2(2000i)\frac{800}{1000} = 0 \implies 8000i = 4 \implies i = 0.5\text{ mA}$$
   $$V_o = 4 - (2000 + 2000)\times 0.5\times 10^{-3} = 2\text{ V}$$

##### 例题 EXAMPLE 4.4
> **题目**：利用电源变换求图 4.31 电路中的 $V_1$。

![](<../_assets/circuit-analysis-design/L7_fig4_31_to_33_ex4_4_p1.png>)

![](<../_assets/circuit-analysis-design/L7_fig4_34_to_36_ex4_4_p2.png>)

**解**：
1. 左侧 $21\text{ V}, 21\text{ k}\Omega \rightarrow I_{s1} = 1\text{ mA} \parallel R_1$（图 4.32），合并 $R_a = 21 \parallel 28 = 12\text{ k}\Omega$（图 4.33）。
2. 右侧 $2\text{ mA} \parallel 5\text{ k}\Omega \rightarrow V_{s1} = 10\text{ V}$ 串联 $R_4$（图 4.34），合并 $R_b = R_3 + R_4 = 20\text{ k}\Omega$，再转为 $I_{s2} = \dfrac{10}{20} = 0.5\text{ mA} \parallel R_b$（图 4.35）。
3. 合并得 $I_{s3} = 1 + 0.5 = 1.5\text{ mA}$，$R_c = 12 \parallel 20 = 7.5\text{ k}\Omega$（图 4.36），故 $V_1 = R_c I_{s3} = 7.5 \times 1.5 = 11.25\text{ V}$。

##### 例题 EXAMPLE 4.5
> **题目**：利用电源变换求图 4.38 所示电路中的 $V$ 和 $I$。

![](<../_assets/circuit-analysis-design/L7_fig4_38_to_40_ex4_5_p1.png>)

![](<../_assets/circuit-analysis-design/L7_fig4_41_to_43_ex4_5_p2.png>)

**解**：
1. $I_{s1} = 2\text{ mA} \parallel R_1 = 1\text{ k}\Omega \rightarrow V_{s1} = 2\text{ V}$ 串联 $R_1$（图 4.39），合并 $R_6 = R_1 + R_2 = 3\text{ k}\Omega$（图 4.40）。
2. $V_{s1} = 2\text{ V}$ 串联 $R_6 = 3\text{ k}\Omega \rightarrow I_{s3} = \dfrac{2}{3}\text{ mA} \parallel R_6$（图 4.41）。
3. 合并并联电流源 $I_{s4} = \dfrac{2}{3} + 3 = \dfrac{11}{3}\text{ mA}$ 与并联电阻 $R_7 = R_6 \parallel R_3 = 3 \parallel 5 = \dfrac{15}{8}\text{ k}\Omega$（图 4.42）。
4. 变换回电压源 $V_{s2} = I_{s4} R_7 = \dfrac{11}{3} \times \dfrac{15}{8} = \dfrac{55}{8}\text{ V}$ 串联 $R_7$（图 4.43）。
5. 单回路总电阻 $R_{\text{tot}} = \dfrac{15}{8} + 3 + 2 = \dfrac{55}{8}\text{ k}\Omega$，故：
   $$I = \frac{V_{s2}}{R_{\text{tot}}} = \frac{55/8\text{ V}}{55/8\text{ k}\Omega} = 1\text{ mA}, \qquad V = I R_5 = 1\text{ mA} \times 2\text{ k}\Omega = 2\text{ V}$$

##### 例题 EXAMPLE 4.6（含受控电流源）
> **题目**：利用电源变换求图 4.45 电路中的 $V_1$（即 $v$）。

![](<../_assets/circuit-analysis-design/L7_fig4_45_46_ex4_6_p1.png>)

![](<../_assets/circuit-analysis-design/L7_fig4_47_48_ex4_6_p2.png>)

**解**：
1. 右侧 VCCS $0.005v \parallel R_3 = 1\text{ k}\Omega \rightarrow$ VCVS $5v$（上负下正）串联 $R_3$（图 4.46），合并 $R_4 = R_2 + R_3 = 4\text{ k}\Omega$。
2. 转回 VCCS：$\dfrac{5v}{4000} = 0.00125v$（向下）$\parallel R_4$（图 4.47）。
3. 合并电流源（向上净电流 $0.003 - 0.00125v$）与并联电阻 $R_{\text{eq}} = R_1 \parallel R_4 = 2 \parallel 4 = \dfrac{4}{3}\text{ k}\Omega \approx 1.3333\text{ k}\Omega$（图 4.48）：
   $$v = (0.003 - 0.00125v) \times \frac{4000}{3} = 4 - \frac{5}{3}v \implies \frac{8}{3}v = 4 \implies v = V_1 = 1.5\text{ V}$$

---

## Circuit Analysis and Design — Lecture 8: Circuit Theorems (Thévenin's Theorem)

> **课程信息**：Glasgow College Hainan, UESTC | Academic Year 2026/2027 – Semester 1  
> **参考教材**：James S. Kang, *Electric Circuits*, Cengage Learning (Pages 235–262)  
> **主题**：戴维宁定理（Thévenin's Theorem）、戴维宁等效电压 $V_{th}$ 与等效电阻 $R_{th}$ 的三种求法

---

### 1. 戴维宁定理核心概念（Thévenin's Theorem）

从线性含源二端网络的任意端口 $a, b$ 看进去，原电路可以等效为一个**独立电压源 $V_{th}$** 与一个**串联电阻 $R_{th}$** 的组合（图 4.50）：
- **戴维宁等效电压 $V_{th}$**：等于端口 $a, b$ **开路**时的端电压 $V_{oc}$（Open-Circuit Voltage）：
  $$V_{th} = V_{oc}$$
- **短路电流 $I_{sc}$**：将端口 $a, b$ 短接（图 4.51）时流过短接线的电流 $I_{sc} = \dfrac{V_{th}}{R_{th}}$。

![](<../_assets/circuit-analysis-design/L8_fig4_50_51_thevenin_equiv.png>)

#### 求解戴维宁等效电阻 $R_{th}$ 的三种方法

| 方法 | 操作步骤 | 适用范围 |
| :--- | :--- | :--- |
| **Method 1（独立源置零法）** | 电压源短路、电流源开路，直接计算从端口 $a, b$ 看进去的等效电阻。 | **仅适用于不含受控源**的电路 |
| **Method 2（开路电压/短路电流法）** | 分别求开路电压 $V_{oc}$ 与短路电流 $I_{sc}$，计算 $R_{th} = \dfrac{V_{oc}}{I_{sc}}$。 | 通用（含受控源也适用，但当 $V_{oc}=0$ 时不可用） |
| **Method 3（外加测试源法）** | 将所有**独立源置零**（保留受控源），在端口 $a, b$ 施加测试电压 $V_t = 1\text{ V}$（或测试电流 $I_t = 1\text{ A}$），测得 $I_t$（或 $V_t$），则 $R_{th} = \dfrac{V_t}{I_t}$。 | **完全通用**（特别适用于含受控源或无独立源电路） |

---

### 2. 戴维宁等效电路典型例题

##### 例题 1（图 4.52 – 4.57，纯独立源 + Method 1）
> **题目**：求图 4.52 电路从端口 $a, b$ 看进去的戴维宁等效电路（$V_{th}, R_{th}$）。

![](<../_assets/circuit-analysis-design/L8_fig4_52_thevenin_ex1.png>)

**解**：
1. **求 $V_{th} = V_{oc} = V_2$**：
   - 节点 1（KCL）：$\dfrac{V_1 - 5}{5000} - 0.002 + \dfrac{V_1}{20000} + \dfrac{V_1 - V_2}{5000} = 0 \implies 9V_1 - 4V_2 = 60$　　(1)
   - 节点 2（KCL）：$\dfrac{V_2 - V_1}{5000} + \dfrac{V_2}{6000} = 0 \implies V_1 = \dfrac{11}{6}V_2$　　(2)
   - 联立解得：$V_{th} = V_2 = 4.8\text{ V}$。
2. **求 $R_{th}$（Method 1，图 4.53）**：将 $V_s$ 短路、$I_s$ 开路：
   - $R_a = R_1 \parallel R_2 = 5 \parallel 20 = 4\text{ k}\Omega$，$R_b = R_a + R_3 = 9\text{ k}\Omega$
   - $R_{th} = R_b \parallel R_4 = 9 \parallel 6 = 3.6\text{ k}\Omega$（等效电路见图 4.57）。

![](<../_assets/circuit-analysis-design/L8_fig4_53_57_thevenin_ex1_sol.png>)

##### 例题 2（图 4.58 – 4.59，含 VCCS + Method 2）
> **题目**：求图 4.58 电路从端口 $a, b$ 看进去的 $V_{th}$ 与 $R_{th}$。

![](<../_assets/circuit-analysis-design/L8_fig4_58_59_thevenin_ex2_vccs.png>)

**解**：
1. **求 $V_{th} = V_2$（图 4.58）**：
   - 节点 1：$\dfrac{V_1 - 5}{2000} + \dfrac{V_1}{6000} + \dfrac{V_1 - V_2}{1000} = 0 \implies V_1 = 0.6V_2 + 1.5$
   - 节点 2：$\dfrac{V_2 - V_1}{1000} + 0.0005V_1 + \dfrac{V_2}{10000} = 0 \implies 11V_2 - 5V_1 = 0$
   - 联立解得：$8V_2 = 7.5 \implies V_{th} = 0.9375\text{ V}$。
2. **求 $R_{th}$（Method 2，图 4.59）**：短接 $a, b$，则 $V_2 = 0$：
   - 节点 1：$\dfrac{V_1 - 5}{2000} + \dfrac{V_1}{6000} + \dfrac{V_1}{1000} = 0 \implies 10V_1 = 15 \implies V_1 = 1.5\text{ V}$
   - $I_{R3} = \dfrac{1.5\text{ V}}{1\text{ k}\Omega} = 1.5\text{ mA}$，$I_{\text{VCCS}} = 0.0005 \times 1.5 = 0.75\text{ mA}$
   - $I_{sc} = I_{R3} - I_{\text{VCCS}} = 1.5 - 0.75 = 0.75\text{ mA}$
   - $R_{th} = \dfrac{V_{th}}{I_{sc}} = \dfrac{0.9375\text{ V}}{0.75\text{ mA}} = 1.25\text{ k}\Omega$。

##### 例题 3（图 4.79 & 4.81，含 CCCS + Method 3）
> **题目**：求图 4.79 电路从端口 $a, b$ 看进去的 $V_{th}$ 与 $R_{th}$。

![](<../_assets/circuit-analysis-design/L8_fig4_79_81_thevenin_ex3_cccs.png>)

**解**：
1. **求 $V_{th} = V_2$（图 4.79）**：
   - 节点 1：$-0.002 + \dfrac{V_1}{2000} + \dfrac{V_1 - V_2}{5000} = 0 \implies V_1 = \dfrac{2}{7}V_2 + \dfrac{20}{7}$
   - 节点 2：$\dfrac{V_2 - V_1}{5000} + 2\left(\dfrac{V_1}{2000}\right) + \dfrac{V_2}{3000} = 0 \implies 24V_1 + 16V_2 = 0$
   - 联立解得：$160V_2 = -480 \implies V_{th} = -3\text{ V}$。
2. **求 $R_{th}$（Method 3，图 4.81）**：将 $I_s$ 开路，在 $a, b$ 施加测试电压 $V_t = 1\text{ V}$：
   - $i = I_{R2} = \dfrac{V_t}{R_1 + R_2} = \dfrac{1}{7}\text{ mA}$，$I_{\text{CCCS}} = 2i = \dfrac{2}{7}\text{ mA}$，$I_{R3} = \dfrac{1}{3}\text{ mA}$
   - $I_t = I_{R2} + I_{\text{CCCS}} + I_{R3} = \dfrac{3 + 6 + 7}{21} = \dfrac{16}{21}\text{ mA}$
   - $R_{th} = \dfrac{V_t}{I_t} = \dfrac{21}{16}\text{ k}\Omega = 1.3125\text{ k}\Omega$。

##### 例题 EXAMPLE 4.8
> **题目**：求图 4.67 电路从端口 $a, b$ 看进去的戴维宁等效电路。

![](<../_assets/circuit-analysis-design/L8_fig4_67_ex4_8_orig.png>)

**解**：
1. **求 $V_{th} = V_2$**（$a, b$ 开路时 $R_5$ 无电流，故 $V_{oc} = V_2$）：
   - 节点 1（KCL）：$\dfrac{V_1 - 22.5}{15} + \dfrac{V_1}{30} + \dfrac{V_1 - V_2}{5} = 0 \xrightarrow{\times 30} 9V_1 - 6V_2 = 45 \implies 3V_1 - 2V_2 = 15$　　(1)
   - 节点 2（KCL）：$\dfrac{V_2 - V_1}{5} - 4 + \dfrac{V_2}{10} = 0 \xrightarrow{\times 10} -2V_1 + 3V_2 = 40$　　(2)
   - 联立解得：$V_1 = 25\text{ V}$，$V_{th} = V_2 = 30\text{ V}$。
2. **求 $R_{th}$（Method 1）**：$V_s$ 短路、$I_s$ 开路：
   $$R_{th} = \Big[\big((R_1 \parallel R_2) + R_3\big) \parallel R_4\Big] + R_5 = \big[(15 \parallel 30 + 5) \parallel 10\big] + 6 = (15 \parallel 10) + 6 = 6 + 6 = 12\text{ k}\Omega$$

![](<../_assets/circuit-analysis-design/L8_fig4_71_ex4_8_sol.png>)

##### 例题 EXAMPLE 4.9（含超节点的戴维宁电路）
> **题目**：求图 4.73 电路从端口 $a, b$ 看进去的 $V_{th}$ 与 $R_{th}$。

![](<../_assets/circuit-analysis-design/L8_fig4_73_ex4_9.png>)

**解**：
1. **求 $V_{th} = V_3$**（开路时 $R_5$ 无电流）：
   - 节点 2、3 构成超节点，约束方程：$V_3 - V_2 = 4 \implies V_3 = V_2 + 4$　　(1)
   - 节点 1（KCL）：$-5 + \dfrac{V_1}{2} + \dfrac{V_1 - V_2}{4} = 0 \implies 3V_1 - V_2 = 20$　　(2)
   - 超节点（2、3）KCL：$\dfrac{V_2 - V_1}{4} + \dfrac{V_2}{6} + \dfrac{V_3}{6} = 0 \xrightarrow{\times 12} -3V_1 + 5V_2 + 2V_3 = 0$
   - 代入 (1)：$-3V_1 + 7V_2 = -8$　　(3)
   - (2) + (3) 得 $6V_2 = 12 \implies V_2 = 2\text{ V}$，进而 $V_{th} = V_3 = 2 + 4 = 6\text{ V}$。
2. **求 $R_{th}$（Method 1）**：$I_s$ 开路、$V_s$ 短路：
   $$R_{th} = \big[((R_1 + R_2) \parallel R_3) \parallel R_4\big] + R_5 = \big[(6 \parallel 6) \parallel 6\big] + 3 = (3 \parallel 6) + 3 = 2 + 3 = 5\text{ k}\Omega$$

##### 例题 EXAMPLE 4.11（双耦合 CCVS + Method 3）
> **题目**：求图 4.85 所示电路从端口 $a, b$ 看进去的 $V_{th}$ 与 $R_{th}$。

![](<../_assets/circuit-analysis-design/L8_fig4_85_86_ex4_11.png>)

**解**：
1. **求 $V_{th}$**（图 4.85，$a, b$ 开路故 $i_2 = 0 \implies 2i_2 = 0$）：
   $$i_1 = \frac{V_s}{R_1} = \frac{10\text{ V}}{5\text{ }\Omega} = 2\text{ A}, \qquad V_{th} = V_{oc} = 3i_1 = 6\text{ V}$$
2. **求 $R_{th}$（Method 3，图 4.86）**：将 $V_s$ 短路，施加测试电压 $V_t = 1\text{ V}$：
   - 左侧回路：$i_1 = \dfrac{-2i_2}{R_1} = -\dfrac{2}{5}i_2$
   - 右侧回路：$i_2 = \dfrac{V_t - 3i_1}{R_2} = \dfrac{1 + \frac{6}{5}i_2}{4} \implies 14i_2 = 5 \implies i_2 = \dfrac{5}{14}\text{ A}$
   - $R_{th} = \dfrac{V_t}{i_2} = \dfrac{14}{5} = 2.8\text{ }\Omega$。

##### 例题 EXAMPLE 4.12（含 VCCS + Method 2）
> **题目**：求图 4.89 电路从端口 $a, b$ 看进去的 $V_{th}$ 与 $R_{th}$。

![](<../_assets/circuit-analysis-design/L8_fig4_89_90_ex4_12.png>)

**解**（以 $\text{mA}$ 和 $\text{k}\Omega$ 为单位，$0.005V_1\text{ A} = 5V_1\text{ mA}$）：
1. **求 $V_{th} = V_2$（图 4.89）**：
   - 节点 1（KCL）：$\dfrac{V_1 - 3}{1.2} + \dfrac{V_1}{3.9} + \dfrac{V_1 - V_2}{2.4} + 5V_1 = 0 \implies 6.5064V_1 - 0.4167V_2 = 2.5$
   - 节点 2（KCL）：$\dfrac{V_2 - V_1}{2.4} - 5V_1 + \dfrac{V_2}{3.3} = 0 \implies -5.4167V_1 + 0.7197V_2 = 0 \implies V_2 = 7.5263V_1$
   - 联立解得：$V_1 \approx 0.7417\text{ V}$，$V_{th} = V_2 \approx 5.5826\text{ V}$。
2. **求 $I_{sc}$ 与 $R_{th}$（Method 2，图 4.90，短接 $a, b$ 使 $V_2 = 0$）**：
   - 节点 1（KCL）：$\dfrac{V_1 - 3}{1.2} + \dfrac{V_1}{3.9} + \dfrac{V_1}{2.4} + 5V_1 = 0 \implies V_1 = \dfrac{2.5}{6.5064} \approx 0.3842\text{ V}$
   - 流过短接线的电流：$I_{sc} = \dfrac{V_1}{R_3} + 5V_1 = \left(\dfrac{1}{2.4} + 5\right)\times 0.3842 \approx 2.0813\text{ mA}$
   - $R_{th} = \dfrac{V_{th}}{I_{sc}} = \dfrac{5.5826\text{ V}}{2.0813\text{ mA}} \approx 2.6823\text{ k}\Omega$。

---

## Circuit Analysis and Design — Lecture 9: Circuit Theorems (Norton's Theorem & Maximum Power Transfer)

> **课程信息**：Glasgow College Hainan, UESTC | Academic Year 2026/2027 – Semester 1  
> **参考教材**：James S. Kang, *Electric Circuits*, Cengage Learning (Pages 263–295)  
> **主题**：诺顿定理（Norton's Theorem）、戴维宁与诺顿互换、最大功率传输定理（Maximum Power Transfer）

---

### 1. 诺顿定理（Norton's Theorem）

#### 1.1 基本概念与戴维宁-诺顿互换
- 从线性含源二端网络的端口 $a, b$ 看进去，原电路可等效为一个**独立电流源 $I_n$** 与一个**并联电阻 $R_n$** 的组合（图 4.93）。
- **诺顿等效电流 $I_n$**：等于端口 $a, b$ **短路**时的短路电流 $I_{sc}$（图 4.94）：$I_n = I_{sc}$。
- **诺顿等效电阻 $R_n$**：求法与 $R_{th}$ 完全一致（Method 1 独立源置零法；Method 2 $R_n = V_{oc}/I_{sc}$；Method 3 外加测试源法）。
- **戴维宁与诺顿互换关系**（图 4.95、4.96）：
  $$R_{th} = R_n, \qquad V_{th} = I_n R_n, \qquad I_n = \frac{V_{th}}{R_{th}}$$

![](<../_assets/circuit-analysis-design/L9_fig4_93_94_norton_equiv.png>)

![](<../_assets/circuit-analysis-design/L9_fig4_95_96_thevenin_norton_transform.png>)

---

#### 1.2 诺顿等效电路典型例题

##### 例题 1（图 4.97 – 4.101，Method 1）
> **题目**：求图 4.97 电路从端口 $a, b$ 看进去的 $I_n$ 与 $R_n$。

![](<../_assets/circuit-analysis-design/L9_fig4_97_98_norton_ex1.png>)

**解**：
1. **求 $I_n = I_{sc}$**（短接 $a, b$ 如图 4.98，则 $V_3 = 0$，$R_5$ 无电流）：
   - 节点 1：$-0.002 + \dfrac{V_1}{1500} + \dfrac{V_1 - V_2}{1500} = 0 \implies 2V_1 - V_2 = 3$　　(1)
   - 节点 2：$\dfrac{V_2 - V_1}{1500} + \dfrac{V_2 - 2.5}{1000} + \dfrac{V_2}{3000} = 0 \implies -2V_1 + 6V_2 = 7.5$　　(2)
   - 联立解得：$V_2 = 2.1\text{ V}$，$V_1 = 2.55\text{ V}$。
   - $I_n = \dfrac{V_1}{R_4} + \dfrac{V_2}{R_3} = \dfrac{2.55}{1.5} + \dfrac{2.1}{3} = 1.7 + 0.7 = 2.4\text{ mA}$。
2. **求 $R_n$（Method 1，图 4.101）**：$V_s$ 短路、$I_s$ 开路：
   - $R_a = R_1 + R_4 = 3\text{ k}\Omega$，$R_b = R_3 \parallel R_a = 1.5\text{ k}\Omega$，$R_c = R_b + R_2 = 2.5\text{ k}\Omega$
   - $R_n = R_5 \parallel R_c = 5 \parallel 2.5 = 1.667\text{ k}\Omega$。

![](<../_assets/circuit-analysis-design/L9_fig4_101_norton_ex1_rn.png>)

##### 例题 2（图 4.117 – 4.119，Method 2）
> **题目**：求图 4.117 电路从端口 $a, b$ 看进去的 $I_n$ 与 $R_n$。

![](<../_assets/circuit-analysis-design/L9_fig4_117_118_norton_ex2.png>)

**解**：
1. **求 $I_n = I_{sc}$（图 4.118）**：
   - 节点 1：$0.001 + \dfrac{V_1}{18000} + \dfrac{V_1 - V_2}{12000} = 0 \implies V_1 = 0.6V_2 - 7.2$
   - 节点 2：$\dfrac{V_2 - V_1}{12000} - 0.002 + \dfrac{V_2}{20000} + \dfrac{V_2}{3000} = 0 \implies 28V_2 - 5V_1 = 120$
   - 解得 $V_2 = 3.36\text{ V}$，故 $I_n = \dfrac{V_2}{R_4} = \dfrac{3.36}{3\text{ k}\Omega} = 1.12\text{ mA}$。
2. **求 $V_{oc}$ 与 $R_n$（Method 2，图 4.117 开路）**：
   - 节点 2 变为：$\dfrac{V_2 - V_1}{12000} - 0.002 + \dfrac{V_2}{20000} = 0 \implies 8V_2 - 5V_1 = 120 \implies 5V_2 = 84 \implies V_{oc} = 16.8\text{ V}$
   - $R_n = \dfrac{V_{oc}}{I_{sc}} = \dfrac{16.8\text{ V}}{1.12\text{ mA}} = 15\text{ k}\Omega$（等效电路见图 4.119）。

![](<../_assets/circuit-analysis-design/L9_fig4_119_norton_ex2_equiv.png>)

##### 例题 3（图 4.103 – 4.105，含 CCVS + Method 3）
> **题目**：求图 4.103 电路从端口 $a, b$ 看进去的 $I_n$ 与 $R_n$。

![](<../_assets/circuit-analysis-design/L9_fig4_103_104_norton_ex3_ccvs.png>)

**解**：
1. **求 $I_n = I_{sc}$（图 4.104，$V_2 = 0$）**：
   - 节点 1：$-0.003 + \dfrac{V_1}{3000} + \dfrac{V_1}{2000} = 0 \implies V_1 = 3.6\text{ V}$，$i = \dfrac{3.6}{3000} = 1.2\text{ mA}$
   - $V_{\text{CCVS}} = 2000i = 2.4\text{ V}$，$I_{R2} = \dfrac{3.6}{2\text{ k}\Omega} = 1.8\text{ mA}$，$I_{R3} = \dfrac{2.4}{1\text{ k}\Omega} = 2.4\text{ mA}$
   - $I_n = I_{R2} + I_{R3} = 1.8 + 2.4 = 4.2\text{ mA}$。
2. **求 $R_n$（Method 3，图 4.105，施加 $V_t = 1\text{ V}$）**：
   - $i = I_{R2} = \dfrac{1\text{ V}}{3\text{ k}\Omega + 2\text{ k}\Omega} = 0.2\text{ mA}$，$V_{\text{CCVS}} = 2000i = 0.4\text{ V}$
   - $I_{R3} = \dfrac{1 - 0.4}{1\text{ k}\Omega} = 0.6\text{ mA}$，$I_{R4} = \dfrac{1}{4\text{ k}\Omega} = 0.25\text{ mA}$
   - $I_t = 0.2 + 0.6 + 0.25 = 1.05\text{ mA} \implies R_n = \dfrac{1\text{ V}}{1.05\text{ mA}} \approx 952.381\text{ }\Omega$。

![](<../_assets/circuit-analysis-design/L9_fig4_105_norton_ex3_test.png>)

##### 课堂练习 Class Task 1（图 4.112 – 4.114）
> **题目**：求图 4.112 电路从端口 $a, b$ 看进去的诺顿等效电路（$I_n, R_n$）。

![](<../_assets/circuit-analysis-design/L9_fig4_112_to_114_classtask1.png>)

**解**：
1. **求 $I_n = I_{sc}$（图 4.113）**：
   - 节点 1（KCL）：$\dfrac{V_1 - 9}{33} - 2 + \dfrac{V_1}{12} + \dfrac{V_1}{3.2} = 0 \implies V_1\left(\dfrac{1}{33} + \dfrac{1}{12} + \dfrac{1}{3.2}\right) = \dfrac{9}{33} + 2$
   - 解得 $V_1 = \dfrac{16}{3} \approx 5.3333\text{ V}$，故 $I_n = \dfrac{V_1}{R_3} = \dfrac{16/3}{3.2} = \dfrac{5}{3} \approx 1.6667\text{ mA}$。
2. **求 $R_n$（Method 1，图 4.114）**：
   $$R_n = (R_1 \parallel R_2) + R_3 = (33 \parallel 12) + 3.2 = 8.8 + 3.2 = 12\text{ k}\Omega$$

##### 课堂练习 Class Task 2（图 4.126 – 4.128，含 VCCS）
> **题目**：求图 4.126 电路的诺顿等效电路（$I_n, R_n$）。

![](<../_assets/circuit-analysis-design/L9_fig4_126_to_128_classtask2.png>)

**解**（以 $\text{mA}$ 和 $\text{k}\Omega$ 为单位，$0.005v = 5V_1\text{ mA}$）：
1. **求 $I_n = I_{sc}$（图 4.127，短接 $a, b$）**：
   - 节点 1（KCL）：$\dfrac{V_1 - 0.6}{1.1} + \dfrac{V_1}{2.7} + \dfrac{V_1}{1.8} + 5V_1 = 0 \implies V_1 \approx 0.07980\text{ V}$
   - $I_n = \dfrac{V_1}{1.8} + 5V_1 = \left(\dfrac{1}{1.8} + 5\right)\times 0.07980 \approx 0.4433\text{ mA}$。
2. **求 $R_n$（Method 3，图 4.128，$V_s$ 短路，施加 $V_t = 1\text{ V}$）**：
   - 节点 1（KCL）：$\dfrac{V_1}{1.1} + \dfrac{V_1}{2.7} + \dfrac{V_1 - 1}{1.8} + 5V_1 = 0 \implies V_1 \approx 0.08128\text{ V}$
   - $I_t = \dfrac{1 - V_1}{1.8} - 5V_1 \approx 0.10400\text{ mA} \implies R_n = \dfrac{1\text{ V}}{0.10400\text{ mA}} \approx 9.6158\text{ k}\Omega$。

##### 课堂练习 Class Task 3（图 4.131 – 4.132，含 CCVS）
> **题目**：求图 4.131 电路的诺顿等效电路（$I_n, R_n$）。

![](<../_assets/circuit-analysis-design/L9_fig4_131_132_classtask3.png>)

**解**（注意 $i = V_1 / 3.5\text{ k}\Omega$，受控电压源 $800i = \frac{8}{35}V_1$，左负右正，故其右端电势为 $V_1 + \frac{8}{35}V_1 = \frac{43}{35}V_1$）：
1. **求 $I_n = I_{sc}$（图 4.132，短接 $a, b$，$R_4$ 无电流）**：
   - 节点 1（KCL）：$\dfrac{V_1 - 3}{1.2} + \dfrac{V_1}{3.5} + \dfrac{\frac{43}{35}V_1}{2.2} = 0 \implies V_1 \approx 1.4903\text{ V}$
   - $I_n = \dfrac{\frac{43}{35}V_1}{2.2} \approx 0.8323\text{ mA}$。
2. **求 $V_{oc}$ 与 $R_n$（Method 2，图 4.131 开路）**：
   - 节点 1（KCL）：$\dfrac{V_1 - 3}{1.2} + \dfrac{V_1}{3.5} + \dfrac{\frac{43}{35}V_1}{2.2 + 3.3} = 0 \implies V_1 \approx 1.8623\text{ V}$
   - $V_{oc} = \left(\dfrac{43}{35}V_1\right)\cdot\dfrac{3.3}{2.2 + 3.3} \approx 1.3728\text{ V}$
   - $R_n = \dfrac{V_{oc}}{I_n} = \dfrac{1.3728\text{ V}}{0.8323\text{ mA}} \approx 1.6495\text{ k}\Omega$。

---

### 2. 最大功率传输定理（Maximum Power Transfer）

#### 2.1 负载功率公式与最优匹配条件
将负载电阻 $R_L$ 接入戴维宁（或诺顿）等效电路两端（图 4.135、4.137）：
- 负载电流与电压：$I_L = \dfrac{V_{th}}{R_{th} + R_L}$，$V_L = \dfrac{R_L V_{th}}{R_{th} + R_L}$
- 负载吸收功率：
  $$p_L = I_L V_L = \frac{R_L V_{th}^2}{(R_{th} + R_L)^2}$$
- 令 $\dfrac{dp_L}{dR_L} = \dfrac{(R_{th} - R_L)V_{th}^2}{(R_{th} + R_L)^3} = 0$，得**最大功率传输条件**：
  $$R_L = R_{th} = R_n$$
- 此时负载获得的**最大功率**为：
  $$p_{L,\max} = \frac{V_{th}^2}{4 R_{th}} = \frac{I_n^2 R_n}{4}$$

![](<../_assets/circuit-analysis-design/L9_fig4_135_137_max_power_load.png>)

![](<../_assets/circuit-analysis-design/L9_fig4_136_max_power_curve.png>)

---

#### 2.2 最大功率传输典型例题

##### 例题 EXAMPLE 4.19
> **题目**：求图 4.138 电路中使负载获得最大功率的 $R_L$ 值及最大功率 $p_{L,\max}$。

![](<../_assets/circuit-analysis-design/L9_fig4_138_to_140_ex4_19.png>)

**解**：
1. **移去 $R_L$ 求 $V_{th} = V_2$（图 4.139）**：
   - 节点 1：$\dfrac{V_1 - 9}{10} + \dfrac{V_1}{25} + \dfrac{V_1 - V_2}{10} = 0 \implies 12V_1 - 5V_2 = 45$
   - 节点 2：$\dfrac{V_2 - V_1}{10} + \dfrac{V_2}{15} = 0 \implies V_2 = \dfrac{3}{5}V_1$
   - 联立解得：$V_1 = 5\text{ V}$，$V_{th} = V_2 = 3\text{ V}$。
2. **求 $R_{th}$（Method 1，图 4.140）**：
   - $R_a = 10 \parallel 25 = \dfrac{50}{7}\text{ }\Omega$，$R_b = 10 + \dfrac{50}{7} = \dfrac{120}{7}\text{ }\Omega$
   - $R_{th} = 15 \parallel \dfrac{120}{7} = 8\text{ }\Omega$
3. **最大功率匹配**：
   $$R_L = R_{th} = 8\text{ }\Omega, \qquad p_{L,\max} = \frac{V_{th}^2}{4R_L} = \frac{3^2}{4 \times 8} = \frac{9}{32}\text{ W} = 281.25\text{ mW}$$

##### 课堂练习 Class Task 4（图 4.143 – 4.145，含 VCCS）
> **题目**：求图 4.143 电路中使负载获得最大功率的 $R_L$ 及最大功率 $p_{L,\max}$。

![](<../_assets/circuit-analysis-design/L9_fig4_143_to_145_classtask4.png>)

**解**（以 $\text{mA}$ 和 $\text{k}\Omega$ 为单位，$0.006v = 6V_1\text{ mA}$）：
1. **移去 $R_L$ 求 $V_{th}$（图 4.144）**：开路时 $R_4$ 无电流，流过 $R_3$ 向右的电流即受控源电流 $6V_1$：
   - 节点 1（KCL）：$\dfrac{V_1 - 0.8}{1.5} + \dfrac{V_1}{3.5} + 6V_1 = 0 \implies V_1 \approx 0.07671\text{ V}$
   - $V_{th} = V_1 - R_3(6V_1) = 0.07671 - 6.8 \times 6 \times 0.07671 \approx -3.0532\text{ V}$。
2. **短接 $a, b$ 求 $I_{sc}$（图 4.145）**：
   - 节点 1：$\dfrac{V_1 - 0.8}{1.5} + \dfrac{V_1}{3.5} + \dfrac{V_1 - V_2}{6.8} = 0$
   - 节点 2：$\dfrac{V_2 - V_1}{6.8} + 6V_1 + \dfrac{V_2}{1.1} = 0$
   - 联立解得：$V_1 \approx 0.27859\text{ V}$，$V_2 \approx -1.5439\text{ V}$，$I_{sc} = \dfrac{V_2}{1.1} \approx -1.4035\text{ mA}$。
3. **最大功率匹配**：
   $$R_L = R_{th} = \frac{V_{th}}{I_{sc}} = \frac{-3.0532\text{ V}}{-1.4035\text{ mA}} \approx 2.1753\text{ k}\Omega$$
   $$p_{L,\max} = \frac{V_{th}^2}{4R_L} = \frac{(-3.0532)^2}{4 \times 2.1753} \approx 1.0713\text{ mW}$$

##### 例题 EXAMPLE 4.21（含 CCVS 的最大功率传输）
> **题目**：求图 4.147 电路中使负载获得最大功率的 $R_L$ 及最大功率 $p_{L,\max}$。

![](<../_assets/circuit-analysis-design/L9_fig4_147_to_149_ex4_21.png>)

**解**：
1. **移去 $R_L$ 求 $V_{th}$（图 4.148）**：
   - 节点 1：$-0.001 + \dfrac{V_1}{4500} + \dfrac{V_1}{1200 + 2700} = 0 \implies V_1 \approx 2.09\text{ V}$，$i = \dfrac{V_1}{4500} \approx 0.464\text{ mA}$
   - $V_{th} = V_1\dfrac{R_3}{R_2 + R_3} + 2500i \approx 2.61\text{ V}$。
2. **短接 $a, b$ 求 $I_{sc}$（图 4.149）**：
   - 节点 1：$-0.001 + \dfrac{V_1}{4500} + \dfrac{V_1 - V_2}{1200} = 0 \implies 19V_1 - 15V_2 = 18$
   - 节点 2：$\dfrac{V_2 - V_1}{1200} + \dfrac{V_2}{2700} + \dfrac{V_2 + 2500\cdot\frac{V_1}{4500}}{3900} = 0 \implies V_1 = \dfrac{205}{97}V_2$
   - 联立解得 $V_2 \approx 0.716\text{ V}$，$V_1 \approx 1.512\text{ V}$，$I_{sc} = \dfrac{V_2 + 2500\cdot(V_1/4500)}{3900} \approx 0.3989\text{ mA}$。
3. **最大功率匹配**：
   $$R_L = R_{th} = \frac{V_{oc}}{I_{sc}} \approx 6.53\text{ k}\Omega, \qquad p_{L,\max} = \frac{V_{th}^2}{4R_L} \approx 0.26\text{ mW}$$

---

## Circuit Analysis and Design — Lecture 10: Operational Amplifier Circuits

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：理想运放模型（Ideal Op-Amp）、反相与同相放大器、加法器与减法器、非理想运放（含 $R_i, R_o, A$）精确分析

---

### 1. 运算放大器基础与理想运放模型（Ideal Op-Amp）

#### 1.1 符号、引脚与 VCVS 等效模型
运算放大器（Op-Amp）可执行加、减、放大、衰减、积分、微分等数学运算。典型 8 引脚封装（图 5.2）包含反相输入端（Pin 2, $v_n$）、同相输入端（Pin 3, $v_p$）、输出端（Pin 6, $v_o$）及正负电源引脚（$V_{cc}+, V_{cc}-$）。

![](<../_assets/circuit-analysis-design/L10_fig5_1_2_opamp_symbol_pins.png>)

运放可用含输入电阻 $R_i$、输出电阻 $R_o$ 与开环增益 $A$ 的受控电压源（VCVS）建模（图 5.3）：

![](<../_assets/circuit-analysis-design/L10_fig5_3_opamp_vcvs_model.png>)

#### 1.2 理想运放假设（虚短与虚断）
当假设 $R_i \to \infty$、$R_o = 0$、开环增益 $A \to \infty$ 时，在负反馈线性工作区满足两条黄金法则：
1. **虚断（Zero Input Currents）**：流入同相端和反相端的电流均为零：$i_p = 0,\; i_n = 0$。
2. **虚短（Virtual Short）**：两输入端电势相等：$v_d = v_p - v_n = 0 \implies v_p = v_n$。

#### 1.3 两种基本组态（Inverting & Non-Inverting）
- **反相放大器（图 5.4）**：$v_p = 0 \implies v_n = 0$（虚地），闭环输出：$v_o = -\dfrac{R_2}{R_1}v_s$。
- **同相放大器（图 5.7）**：$v_n = v_p = v_s$，闭环输出：$v_o = \left(1 + \dfrac{R_2}{R_1}\right)v_s$。

![](<../_assets/circuit-analysis-design/L10_fig5_4_7_inv_noninv_configs.png>)

---

### 2. 加法放大器与减法放大器（Summing & Difference Amplifiers）

#### 2.1 反相加法器（Inverting Summing Amplifier）
对图 5.30 节点 1（虚地 $v_n = v_p = 0$）列 KCL：
$$\frac{0 - v_1}{R_1} + \frac{0 - v_2}{R_2} + \frac{0 - v_o}{R_f} = 0 \implies v_o = -\left(\frac{R_f}{R_1}v_1 + \frac{R_f}{R_2}v_2\right)$$
- 若 $R_1 = R_f/k_1,\; R_2 = R_f/k_2$，则 $v_o = -(k_1 v_1 + k_2 v_2)$；若 $R_1 = R_2 = R_f$，则 $v_o = -(v_1 + v_2)$。

![](<../_assets/circuit-analysis-design/L10_fig5_30_inv_summing.png>)

- **级联反相器获得正和（图 5.31）**：后级再接一个反相放大器（$R_3 = R_4$），可得 $v_o = v_1 + v_2$。

![](<../_assets/circuit-analysis-design/L10_fig5_31_pos_summing.png>)

- **$N$ 输入反相加法器（图 5.32）**：
  $$v_o = -\left(\frac{R_f}{R_1}v_1 + \frac{R_f}{R_2}v_2 + \dots + \frac{R_f}{R_N}v_N\right)$$

![](<../_assets/circuit-analysis-design/L10_fig5_32_inv_summing_n.png>)

#### 2.2 同相加法器（Non-Inverting Summing Amplifier）
对图 5.33（双输入）及图 5.38（$N$ 输入）：
- 若选 $R_3 = R_4 = R$，$R_1 = R/k_1$，$R_2 = R/k_2$，$R_5 = R(k_1 + k_2)$，则输出直接实现加权正和：
  $$v_o = k_1 v_1 + k_2 v_2$$
- 推广至 $N$ 输入（图 5.38）：选 $R_{N+1} = R_{N+2} = R$，$R_i = R/k_i$，$R_{N+3} = R(k_1 + \dots + k_N)$，则 $v_o = k_1 v_1 + k_2 v_2 + \dots + k_N v_N$。

![](<../_assets/circuit-analysis-design/L10_fig5_33_noninv_summing.png>)

![](<../_assets/circuit-analysis-design/L10_fig5_38_noninv_summing_n.png>)

##### 例题 EXAMPLE 5.7
> **题目**：设计一个同相加法运放电路，实现 $v_o = 0.5v_1 + 3v_2$。

**解**：$k_1 = 0.5,\; k_2 = 3$。取基准电阻 $R = 3\text{ k}\Omega$：
- $R_3 = R_4 = R = 3\text{ k}\Omega$
- $R_1 = \dfrac{R}{k_1} = 6\text{ k}\Omega$，$R_2 = \dfrac{R}{k_2} = 1\text{ k}\Omega$
- $R_5 = R(k_1 + k_2) = 3 \times 3.5 = 10.5\text{ k}\Omega$（电路见图 5.34）。

![](<../_assets/circuit-analysis-design/L10_fig5_34_ex5_7.png>)

##### 例题 EXAMPLE 5.8（双极性转单极性二进制信号）
> **题目**：设计电路将双极性二进制信号 $v_1$（逻辑 1 为 $+5\text{ V}$，逻辑 0 为 $-5\text{ V}$）转换为单极性二进制信号 $v_o$（逻辑 1 为 $+5\text{ V}$，逻辑 0 为 $0\text{ V}$）。

**解**：所需关系为 $v_o = \dfrac{1}{2}(v_1 + 5)$，即令 $v_2 = 5\text{ V}$ 且 $k_1 = k_2 = 0.5$。  
取 $R_1 = R_2 = R_3 = R_5 = 10\text{ k}\Omega$，$R_4 = 2R = 20\text{ k}\Omega$（或 $R_3 = R_4 = 10\text{ k}\Omega, R_1 = R_2 = 20\text{ k}\Omega, R_5 = 10\text{ k}\Omega$），电路及波形见图 5.36、5.37：

![](<../_assets/circuit-analysis-design/L10_fig5_36_ex5_8_circuit.png>)

![](<../_assets/circuit-analysis-design/L10_fig5_37_ex5_8_waveforms.png>)

#### 2.3 减法放大器（Difference Amplifier）
如图 5.41 所示，同相端分压 $v_p = \dfrac{R_4}{R_3 + R_4}v_2$，结合反相端 KCL 得：
$$v_o = \left(\frac{R_1 + R_2}{R_1}\right)\left(\frac{R_4}{R_3 + R_4}\right)v_2 - \frac{R_2}{R_1}v_1$$
- 当 $R_1 = R_2 = R_3 = R_4 = R$ 时，$v_o = v_2 - v_1$。

![](<../_assets/circuit-analysis-design/L10_fig5_41_difference_amp.png>)

##### 例题 EXAMPLE 5.9（单极性转双极性二进制信号）
> **题目**：设计电路将单极性信号 $v_2$（$0\text{ V} / 5\text{ V}$）转换为双极性信号 $v_o$（$-5\text{ V} / +5\text{ V}$）。

**解**：所需关系为 $v_o = 2(v_2 - 2.5)$。取 $v_1 = 2.5\text{ V}$，$R_1 = R_3 = 10\text{ k}\Omega$，$R_2 = R_4 = 20\text{ k}\Omega$（满足 $R_2/R_1 = 2$），电路与波形见图 5.42、5.43：

![](<../_assets/circuit-analysis-design/L10_fig5_42_43_ex5_9.png>)

##### 例题：用叠加原理分析级联运放电路（图 5.44）
> **题目**：利用叠加原理证明图 5.44 电路实现 $v_o = 7v_1 - 2v_2$。

![](<../_assets/circuit-analysis-design/L10_fig5_44_weighted_diff.png>)

**解**：
1. 令 $v_2 = 0$：$v_a = 0$，$U_2$ 为同相放大器，$v_{o1} = \left(1 + \dfrac{R_4}{R_3}\right)v_1 = 7v_1$。
2. 令 $v_1 = 0$：$U_1$ 为电压跟随器，输出 $v_a = \dfrac{R_2}{R_1 + R_2}v_2 = \dfrac{v_2}{3}$；$U_2$ 为反相放大器，$v_{o2} = -\dfrac{R_4}{R_3}v_a = -6\left(\dfrac{v_2}{3}\right) = -2v_2$。
3. 叠加得：$v_o = v_{o1} + v_{o2} = 7v_1 - 2v_2$。

---

### 3. 非理想运放的精确分析（含 $R_i, R_o, A$）

#### 3.1 反相组态精确分析（图 5.52 & 5.53）
对图 5.52 节点 1 和节点 2 列 KCL（$v_p = 0$）：
- 当 $R_o = 0,\; R_i \to \infty,\; A \gg 1$ 时退化为理想结果：$v_n \approx 0$，$v_o \approx -\dfrac{R_2}{R_1}v_s$。
- **输入电阻**：$R_{\text{in}} = \dfrac{v_s}{i_1} \approx R_1$；**输出电阻**（图 5.53 施加测试电压 $v_t$）：$R_{\text{out}} = \dfrac{v_t}{i_t} \approx 0$。

![](<../_assets/circuit-analysis-design/L10_fig5_52_inv_model.png>)

![](<../_assets/circuit-analysis-design/L10_fig5_53_inv_rout.png>)

##### 例题 EXAMPLE 5.10
> **题目**：求图 5.54 非理想反相放大电路的输出电压 $v_o$（$v_s = 1\text{ V}$，$A = 1000$）。

![](<../_assets/circuit-analysis-design/L10_fig5_54_ex5_10.png>)

**解**：
- 节点 1（KCL）：$\dfrac{v_n - 1}{1000} + \dfrac{v_n}{1000} + \dfrac{v_n - v_o}{5000} = 0 \implies 11v_n - v_o = 5$　　(1)
- 节点 2（KCL）：$\dfrac{v_o - v_n}{5000} + \dfrac{v_o + 1000v_n}{1000} = 0 \implies 4999v_n + 6v_o = 0$　　(2)
- 联立解得：$v_n = \dfrac{30}{5065} \approx 0.005923\text{ V}$，$v_o = 11v_n - 5 \approx -4.9348\text{ V}$（因 $A$ 有限，略偏离理想值 $-5\text{ V}$）。

#### 3.2 同相组态精确分析（图 5.56 & 5.57）
- **输入电阻**：$R_{\text{in}} \approx \dfrac{A R_1 R_i}{R_1 + R_2}$（极大，趋近于 $\infty$）。
- **输出电阻**：$R_{\text{out}} = \dfrac{v_t}{i_t} \approx 0$。

![](<../_assets/circuit-analysis-design/L10_fig5_56_noninv_model.png>)

![](<../_assets/circuit-analysis-design/L10_fig5_57_noninv_rout.png>)

##### 例题 EXAMPLE 5.11
> **题目**：求图 5.58 非理想同相放大电路的输出电压 $v_o$（$v_s = 1\text{ V}$，$A = 2000$）。

![](<../_assets/circuit-analysis-design/L10_fig5_58_ex5_11.png>)

**解**：
- 节点 1（KCL）：$29v_n - 2v_o = 9$　　(1)
- 节点 2（KCL）：$5999v_n + 4v_o = 6000$　　(2)
- 联立解得：$v_n = \dfrac{6018}{6057} \approx 0.99356\text{ V}$，$v_o = \dfrac{29}{2}v_n - \dfrac{9}{2} \approx 9.9066\text{ V}$（略偏离理想值 $10\text{ V}$）。

---

## Circuit Analysis and Design — Lecture 11: Capacitors

> **课程信息**：Glasgow College Hainan, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：电容物理结构与电容量、电压-电流微积分关系、功率与储能、正弦激励响应、电容串并联等效

---

### 1. 电容结构、电容量与基本方程（Capacitors）

#### 1.1 物理结构与电容量公式
电容是一种无源储能元件，将能量储存在两极板间的**电场**中。平行板电容器由两块面积为 $A$、间距为 $d$ 的导电平板及中间介电常数为 $\epsilon = \epsilon_0 \epsilon_r$ 的电介质组成：
$$Q = C v, \qquad C = \frac{\epsilon A}{d}\text{ (单位：法拉 F)}$$
- 增大极板面积 $A$、减小极板间距 $d$、选用高相对介电常数 $\epsilon_r$ 材料（如陶瓷）均可增大电容量 $C$。

![](<../_assets/circuit-analysis-design/L11_fig6_1_capacitor_structure_symbol.png>)

![](<../_assets/circuit-analysis-design/L11_parallel_plate_capacitance.png>)

#### 1.2 电流-电压关系、功率与储能
- **微分关系**：$i(t) = C\dfrac{dv(t)}{dt}$
- **积分关系**：$v(t) = \dfrac{1}{C}\displaystyle\int_{-\infty}^{t} i(\tau)\,d\tau = v(0) + \dfrac{1}{C}\int_{0}^{t} i(\tau)\,d\tau$
- **瞬时功率**：$p(t) = v(t)i(t) = C v(t)\dfrac{dv(t)}{dt}$（$p>0$ 吸收/充电，$p<0$ 释放/放电）
- **储存能量**：$w(t) = \dfrac{1}{2}C v^2(t)\ge 0$
- **核心特性**：
  - 有限电流下，电容电压 $v(t)$ **连续、不能突变**；
  - **直流稳态（DC Steady-State）**下 $dv/dt = 0 \implies i = 0$，理想电容等效为**开路（Open Circuit）**。

![](<../_assets/circuit-analysis-design/L11_cap_iv_power_energy_summary.png>)

---

### 2. 电容典型例题

##### 例题 EXAMPLE 6.2（已知电压求电流、功率与能量）
> **题目**：$C = 100\text{ }\mu\text{F}$ 电容两端电压为分段线性函数：
> $$v(t) = \begin{cases} 50t, & 0 \le t < 1 \\ -50t + 100, & 1 \le t < 3 \\ 50t - 200, & 3 \le t < 4 \\ 0, & \text{otherwise} \end{cases}\text{ (V)}$$
> 求并绘制 $i(t)$、$p(t)$ 和 $w(t)$。

**解**：
1. **电流 $i(t) = C\dfrac{dv}{dt}$**：
   $$i(t) = \begin{cases} 5\text{ mA}, & 0 \le t < 1 \\ -5\text{ mA}, & 1 \le t < 3 \\ 5\text{ mA}, & 3 \le t < 4 \\ 0, & \text{otherwise} \end{cases}$$
2. **功率 $p(t) = v(t)i(t)$**：
   $$p(t) = \begin{cases} 0.25t\text{ W}, & 0 \le t < 1 \\ 0.25t - 0.5\text{ W}, & 1 \le t < 3 \\ 0.25t - 1\text{ W}, & 3 \le t < 4 \\ 0, & \text{otherwise} \end{cases}$$
3. **储能 $w(t) = \frac{1}{2}Cv^2(t)$**：
   $$w(t) = \begin{cases} 0.125t^2\text{ J}, & 0 \le t < 1 \\ 0.125(t - 2)^2\text{ J}, & 1 \le t < 3 \\ 0.125(t - 4)^2\text{ J}, & 3 \le t < 4 \\ 0, & \text{otherwise} \end{cases}$$

![](<../_assets/circuit-analysis-design/L11_ex6_2_waveforms.png>)

##### 例题 EXAMPLE 6.3（已知电流求电压、功率与能量）
> **题目**：$C = 100\text{ }\mu\text{F}$ 电容（$v(0) = 0$）流过的电流为：
> $$i(t) = \begin{cases} t, & 0 \le t < 1 \\ -\frac{t}{2} + \frac{3}{2}, & 1 \le t < 3 \\ 0, & \text{otherwise} \end{cases}\text{ (mA)}$$
> 求并绘制 $v(t)$、$p(t)$ 和 $w(t)$。

**解**：
1. **电压 $v(t) = v(0) + \dfrac{1}{C}\displaystyle\int_0^t i(\tau)\,d\tau$**：
   - $0 \le t < 1$：$v(t) = 10\displaystyle\int_0^t \tau\,d\tau = 5t^2\text{ V}$（在 $t=1\text{ s}$ 时 $v(1) = 5\text{ V}$）
   - $1 \le t < 3$：$v(t) = 5 + 10\displaystyle\int_1^t \left(-\frac{\tau}{2} + \frac{3}{2}\right)d\tau = -2.5(t - 3)^2 + 15\text{ V}$
2. **功率 $p(t) = v(t)i(t)$**：
   - $0 \le t < 1$：$p(t) = \dfrac{t^3}{200}\text{ W}$；$1 \le t < 3$：$p(t) = \dfrac{(t-3)(t^2 - 6t + 3)}{800}\text{ W}$
3. **储能 $w(t) = \frac{1}{2}Cv^2(t)$**：
   - $0 \le t < 1$：$w(t) = \dfrac{t^4}{800}\text{ J}$；$1 \le t < 3$：$w(t) = \dfrac{((t-3)^2 - 6)^2}{3200}\text{ J}$

![](<../_assets/circuit-analysis-design/L11_ex6_3_waveforms.png>)

---

### 3. 电容的正弦激励响应（Sinusoidal Input）

施加正弦电压 $v(t) = V_m\cos(2\pi f t)$ 时，电容电流为：
$$i(t) = C\frac{dv(t)}{dt} = -2\pi f C V_m \sin(2\pi f t) = 2\pi f C V_m \cos(2\pi f t + 90^\circ)$$
- **相位关系**：电容**电流超前电压 $90^\circ$**（图 6.15、6.16，$C = 0.01\text{ F}, f = 10\text{ Hz}$）。
- **频率特性**：电流幅值与频率 $f$ 成正比（图 6.17）——电容**隔直流（$f=0$ 时开路）、通高频**。

![](<../_assets/circuit-analysis-design/L11_fig6_15_16_cap_sinusoid_phase.png>)

![](<../_assets/circuit-analysis-design/L11_fig6_17_cap_sinusoid_freq.png>)

---

### 4. 电容的串联与并联等效（Series & Parallel Connections）

- **串联电容**：流过相同电流，总电压相加，等效电容类似**电阻并联**（小于最小单个电容）：
  $$C_{\text{eq}} = \frac{1}{\frac{1}{C_1} + \frac{1}{C_2} + \dots + \frac{1}{C_n}}, \qquad \text{两电容串联：} C_{\text{eq}} = \frac{C_1 C_2}{C_1 + C_2}$$

![](<../_assets/circuit-analysis-design/L11_cap_series.png>)

- **并联电容**：承受相同电压，总电流相加，等效电容类似**电阻串联**（大于最大单个电容）：
  $$C_{\text{eq}} = C_1 + C_2 + \dots + C_n$$

![](<../_assets/circuit-analysis-design/L11_cap_parallel.png>)

##### 课堂练习 Class Task — EXAMPLE 6.4
> **题目**：求图 6.21 中端子 $a, b$ 之间的等效电容 $C_{\text{eq}}$。

![](<../_assets/circuit-analysis-design/L11_fig6_21_ex6_4.png>)

**解**：从右向左逐步化简：
1. $C_6$ 与 $C_7$ 串联：$C_a = \dfrac{2 \times 6}{2 + 6} = 1.5\text{ }\mu\text{F}$
2. $C_4$ 与 $C_5$ 串联：$C_b = \dfrac{3 \times 8}{3 + 8} = \dfrac{24}{11} \approx 2.1818\text{ }\mu\text{F}$
3. $C_a$ 与 $C_b$ 并联：$C_c = C_a + C_b = 1.5 + \dfrac{24}{11} = \dfrac{81}{22} \approx 3.6818\text{ }\mu\text{F}$
4. $C_2$ 与 $C_3$ 串联：$C_d = \dfrac{6 \times 5}{6 + 5} = \dfrac{30}{11} \approx 2.7273\text{ }\mu\text{F}$
5. $C_d$ 与 $C_c$ 串联：$C_e = \dfrac{C_d C_c}{C_d + C_c} = \dfrac{(30/11)(81/22)}{30/11 + 81/22} = \dfrac{2430/242}{141/22} = \dfrac{2430}{1551} = \dfrac{810}{517} \approx 1.5667\text{ }\mu\text{F}$
6. 与 $C_1$ 并联：$C_{\text{eq}} = C_1 + C_e = 3 + 1.5667 = 4.5667\text{ }\mu\text{F}$。

---

## Circuit Analysis and Design — Lecture 12: Inductors

> **课程信息**：Glasgow College Hainan, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：电磁感应物理基础（奥斯特、安培、法拉第、楞次定律）、电感器与电感量、微积分关系与储能、正弦激励、串并联等效、电容与电感全面对比

---

### 1. 电磁感应物理基础（Electromagnetic Foundations）

- **奥斯特实验（Ørsted, 1820）**：通电直导线周围产生磁场，使小磁针偏转。
- **安培环路定律（Ampère, 1820–1826）**：$\displaystyle\oint_C \vec{B}\cdot d\vec{l} = \mu_0 I_{\text{enc}}$。
  - 长直导线磁场：$B = \dfrac{\mu_0 I}{2\pi r}$；
  - 螺线管内部磁场：$B = \mu n I$（$n = N/l$ 为单位长度匝数，$\mu = \mu_r \mu_0$），方向由右手螺旋定则确定。
- **法拉第电磁感应定律与楞次定律（Faraday 1831 & Lenz 1834）**：变化的磁通量 $\Phi = BA\cos\theta$ 在线圈中感应出电动势，其方向总是阻碍原磁通量的变化：
  $$\mathcal{E} = -N\frac{d\Phi}{dt}$$

![](<../_assets/circuit-analysis-design/L12_cap_vs_inductor_fields.png>)

![](<../_assets/circuit-analysis-design/L12_ampere_solenoid.png>)

![](<../_assets/circuit-analysis-design/L12_faraday_lenz_law.png>)

---

### 2. 电感器、电感量与基本方程（Inductors）

#### 2.1 电感量公式与常见类型
电感是将电能储存于**磁场**中的无源元件，螺线管电感量（单位：亨利 $\text{H}$）为：
$$L = \frac{N\Phi}{I} = \frac{\mu N^2 A}{l}$$
- 常见类型：空心电感（Air-Core，高频射频）、铁芯电感（Iron-Core，低频电源）、铁氧体电感（Ferrite-Core，开关电源/EMI 滤波）、环形电感（Toroidal，高磁通约束）。

![](<../_assets/circuit-analysis-design/L12_fig6_26_inductor_symbol.png>)

![](<../_assets/circuit-analysis-design/L12_inductance_formula_factors.png>)

#### 2.2 电压-电流关系、功率与储能
- **微分关系**：$v(t) = L\dfrac{di(t)}{dt}$
- **积分关系**：$i(t) = \dfrac{1}{L}\displaystyle\int_{-\infty}^{t} v(\tau)\,d\tau = i(0) + \dfrac{1}{L}\int_{0}^{t} v(\tau)\,d\tau$
- **瞬时功率**：$p(t) = v(t)i(t) = L i(t)\dfrac{di(t)}{dt}$
- **储存能量**：$w(t) = \dfrac{1}{2}L i^2(t) \ge 0$
- **核心特性**：
  - 有限电压下，电感电流 $i(t)$ **连续、不能突变**；
  - **直流稳态**下 $di/dt = 0 \implies v = 0$，理想电感等效为**短路（Short Circuit）**。

![](<../_assets/circuit-analysis-design/L12_fig6_32_inductor_polarity.png>)

---

### 3. 电感典型例题

##### 例题 EXAMPLE 6.8（已知电流求电压、功率与能量）
> **题目**：$L = 100\text{ mH}$ 电感流过的电流为：
> $$i(t) = \begin{cases} 20t, & 0 \le t < 1 \\ -40t + 60, & 1 \le t < 2 \\ 10t - 40, & 2 \le t < 4 \\ 0, & \text{otherwise} \end{cases}\text{ (A)}$$
> 求并绘制 $v(t)$、$p(t)$ 和 $w(t)$。

**解**：
1. **电压 $v(t) = L\dfrac{di}{dt}$**：
   $$v(t) = \begin{cases} 2\text{ V}, & 0 \le t < 1 \\ -4\text{ V}, & 1 \le t < 2 \\ 1\text{ V}, & 2 \le t < 4 \\ 0, & \text{otherwise} \end{cases}$$
2. **功率 $p(t) = v(t)i(t)$**：
   $$p(t) = \begin{cases} 40t\text{ W}, & 0 \le t < 1 \\ 160t - 240\text{ W}, & 1 \le t < 2 \\ 10t - 40\text{ W}, & 2 \le t < 4 \\ 0, & \text{otherwise} \end{cases}$$
3. **储能 $w(t) = \frac{1}{2}Li^2(t)$**：
   $$w(t) = \begin{cases} 20t^2\text{ J}, & 0 \le t < 1 \\ 80(t - 1.5)^2\text{ J}, & 1 \le t < 2 \\ 5(t - 4)^2\text{ J}, & 2 \le t < 4 \\ 0, & \text{otherwise} \end{cases}$$

![](<../_assets/circuit-analysis-design/L12_ex6_8_waveforms.png>)

---

### 4. 电感的正弦激励响应（Sinusoidal Input）

施加正弦电流 $i(t) = I_m\cos(2\pi f t)$ 时，电感电压为：
$$v(t) = L\frac{di(t)}{dt} = -2\pi f L I_m \sin(2\pi f t) = 2\pi f L I_m \cos(2\pi f t + 90^\circ)$$
- **相位关系**：电感**电压超前电流 $90^\circ$**（图 6.43、6.44，$L = 10\text{ mH}, f = 10\text{ Hz}$）。
- **频率特性**：电压幅值与频率 $f$ 成正比（图 6.45）——电感**通直流（$f=0$ 时短路）、阻高频**。

![](<../_assets/circuit-analysis-design/L12_fig6_43_44_ind_sinusoid_phase.png>)

![](<../_assets/circuit-analysis-design/L12_fig6_45_ind_sinusoid_freq.png>)

---

### 5. 电感的串联与并联等效（Series & Parallel Connections）

电感的串并联等效规则与**电阻完全相同**：
- **串联电感（图 6.47）**：$L_{\text{eq}} = L_1 + L_2 + \dots + L_n$
- **并联电感（图 6.48）**：$L_{\text{eq}} = \dfrac{1}{\frac{1}{L_1} + \frac{1}{L_2} + \dots + \frac{1}{L_n}}$（两电感并联：$L_{\text{eq}} = \dfrac{L_1 L_2}{L_1 + L_2}$）

![](<../_assets/circuit-analysis-design/L12_fig6_47_ind_series.png>)

![](<../_assets/circuit-analysis-design/L12_fig6_48_ind_parallel.png>)

##### 课堂练习 — EXAMPLE 6.10（电感串并联化简）
> **题目**：求图 6.49 中端子 $a, b$ 之间的等效电感 $L_{\text{eq}}$。

![](<../_assets/circuit-analysis-design/L12_fig6_49_ex6_10.png>)

**解**：
- $L_a = L_4 \parallel L_5 \parallel L_6 = \dfrac{1}{\frac{1}{6} + \frac{1}{7} + \frac{1}{21}} = \dfrac{42}{7 + 6 + 2} = 2.8\text{ mH}$
- $L_b = L_3 + L_a = 3.2 + 2.8 = 6\text{ mH}$
- $L_c = L_2 \parallel L_b = \dfrac{9 \times 6}{9 + 6} = 3.6\text{ mH}$
- $L_{\text{eq}} = L_1 + L_c = 1.4 + 3.6 = 5\text{ mH}$。

##### 课堂练习 — LC 混合网络等效化简（图 6.51）
> **题目**：将图 6.51 化简为端口 $a, b$ 间由单个等效电感与单个等效电容并联的电路。

![](<../_assets/circuit-analysis-design/L12_fig6_51_lc_equiv.png>)

**解**：
- **电容支路**：$C_5 = C_2 + C_3 = 1.2 + 3 = 4.2\text{ }\mu\text{F}$，$C_{\text{eq}} = \dfrac{1}{\frac{1}{1.4} + \frac{1}{4.2} + \frac{1}{2.1}} = 0.7\text{ }\mu\text{F}$。
- **电感支路**：$L_a = L_2 \parallel L_3 = \dfrac{64 \times 96}{64 + 96} = 38.4\text{ mH}$，$L_{\text{eq}} = L_1 + L_a = 11.6 + 38.4 = 50\text{ mH}$。

---

### 6. 电容与电感全面对比（Capacitor vs. Inductor）

| 对比维度 | 电容 (Capacitor, $C$) | 电感 (Inductor, $L$) |
| :--- | :--- | :--- |
| **储能形式** | 电场（与电压相关） | 磁场（与电流相关） |
| **伏安关系** | $i_C = C\dfrac{dv_C}{dt}$ | $v_L = L\dfrac{di_L}{dt}$ |
| **连续性法则** | **电压连续**（不能突变），阻碍电压变化 | **电流连续**（不能突变），阻碍电流变化 |
| **直流稳态行为** | **开路**（Open circuit, $i = 0$） | **短路**（Short circuit, $v = 0$） |
| **储能公式** | $W_C = \dfrac{1}{2}CV^2$ | $W_L = \dfrac{1}{2}LI^2$ |
| **正弦相位关系** | 电流超前电压 $90^\circ$ | 电压超前电流 $90^\circ$ |
| **电抗与频率趋势** | $X_C = \dfrac{1}{\omega C}$（频率越高，容抗越小） | $X_L = \omega L$（频率越高，感抗越大） |
| **串并联等效规则** | 串联同电阻并联，并联同电阻串联 | 串联同电阻串联，并联同电阻并联 |

![](<../_assets/circuit-analysis-design/L12_inductor_vs_capacitor_comparison.png>)
---

## Circuit Analysis and Design — Lecture 13: RC Circuits

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：一阶 RC 电路的自然响应（Natural Response）、时间常数 $\tau$、戴维宁等效电阻求法、阶跃响应（Step Response）与多开关分段暂态分析

> **计算提醒（Angle Mode）**：凡涉及 $\sin, \cos, \tan$ 或相角计算，务必先核对计算器角度模式——带符号 `$^\circ$` 时用 **DEG**，弧度（$\pi\text{ rad} = 180^\circ$）时用 **RAD**。

---

### 1. 自然响应与阶跃响应概念（Natural vs. Step Response）

- **自然响应（Natural Response）**（又称暂态响应 Transient Response、零输入响应 Zero-Input Response、无源响应 Source-Free Response）：电路中无外部独立激励源，仅依靠电容或电感中储存的**初始能量**驱动电路响应，直至能量完全耗散。
- **阶跃响应（Step Response）**：电路在直流（阶跃）输入信号作用下的全响应，包含由初始储能引起的自然响应以及由外部直流电源引起的强迫/稳态响应。

---

### 2. 一阶 RC 电路的自然响应（Natural Response of RC Circuit）

#### 2.1 电路模型与微分方程推导
如图，开关长期接在位置 $a$（$t < 0$），直流稳态下电容等效为**开路**，故换路前瞬间电容电压等于电源电压；由于电容电压不能突变，初始条件为：
$$v(0^+) = v(0^-) = V_0 = V_s$$

![](<../_assets/circuit-analysis-design/L13_rc_natural_response.png>)

$t = 0$ 时开关切换至位置 $b$（无源 RC 回路），对节点 1 列 KCL：
$$C\frac{dv(t)}{dt} + \frac{v(t)}{R} = 0 \implies \frac{dv(t)}{v(t)} = -\frac{1}{RC}\,dt \implies \frac{d}{dt}\big[\ln|v(t)|\big] = -\frac{1}{RC}$$
两边积分并取指数，代入初始条件 $v(0) = V_0$，得到自然响应表达式（$u(t)$ 为单位阶跃函数）：
- **电容电压**：$v(t) = V_0 e^{-\frac{t}{RC}} u(t) = V_0 e^{-\frac{t}{\tau}} u(t)$
- **电容电流**：$i(t) = C\dfrac{dv(t)}{dt} = -\dfrac{V_0}{R} e^{-\frac{t}{\tau}} u(t)$
- **电容瞬时功率**（释放功率）：$p_C(t) = v(t)i(t) = -\dfrac{V_0^2}{R} e^{-\frac{2t}{\tau}} u(t)$
- **电阻瞬时功率**（吸收功率）：$p_R(t) = v(t)[-i(t)] = \dfrac{V_0^2}{R} e^{-\frac{2t}{\tau}} u(t)$
- **电阻耗散总能量**：$w_R(t) = \displaystyle\int_0^t p_R(\lambda)\,d\lambda = \frac{1}{2}CV_0^2\left(1 - e^{-\frac{2t}{\tau}}\right)u(t)$（$t \to \infty$ 时等于电容初始储能 $\frac{1}{2}CV_0^2$）

#### 2.2 时间常数 $\tau$ 与衰减规律
- **RC 时间常数**：$\tau = RC$（单位：秒 $\text{s}$）。$\tau$ 越大，电容电压衰减越慢（见下图）。

![](<../_assets/circuit-analysis-design/L13_rc_exp_decay_tau.png>)

| $n = t/\tau$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **归一化电压 $v(n\tau)/V_0 = e^{-n}$** | $1.0000$ | $0.3679$ | $0.1353$ | $0.0498$ | $0.0183$ | $0.0067$ |

> 工程上通常认为经过 $t = 5\tau$ 后，暂态过程基本结束（衰减至初始值的 $0.67\%$ 以下）。

#### 2.3 多电阻网络与等效电阻 $R_{\text{eq}}$
当电路中含 1 个电容和多个电阻时，从电容两端看进去求**戴维宁等效电阻 $R_{\text{eq}} = R_{\text{th}}$**（将独立电压源短路、独立电流源开路；含受控源时用外加测试源法），时间常数为：
$$\tau = R_{\text{eq}} C$$

![](<../_assets/circuit-analysis-design/L13_rc_req_thevenin.png>)

**自然响应求解三步法**：
1. 求换路瞬间电容初始电压 $v(0) = V_0$（利用 $t < 0$ 直流稳态电容开路）；
2. 求 $t \ge 0$ 时从电容端口看进去的等效电阻 $R_{\text{eq}}$；
3. 计算时间常数 $\tau = R_{\text{eq}}C$，写出 $v(t) = V_0 e^{-t/\tau}u(t)$。

---

#### 2.4 自然响应典型例题

##### 例题 EXAMPLE 7.2
> **题目**：开关 SW 长期闭合，在 $t = 0$ 时断开。求并绘制 $t \ge 0$ 时的电容电压 $v(t)$ 与电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L13_ex7_2_circuit.png>)

**解**：
1. **求初始电压 $v(0)$**（$t < 0$ 闭合稳态，电容开路）：
   $$R_{\text{right}} = R_2 \parallel (R_3 + R_4) = 15 \parallel (10 + 20) = 10\text{ k}\Omega$$
   $$v(0) = V_s \cdot \frac{R_{\text{right}}}{R_1 + R_{\text{right}}} = 15 \times \frac{10}{5 + 10} = 10\text{ V}$$
2. **求等效电阻 $R_{\text{eq}}$**（$t \ge 0$ 开关断开，左侧断路）：
   $$R_{\text{eq}} = R_2 \parallel (R_3 + R_4) = 10\text{ k}\Omega$$
3. **求时间常数与响应**：
   $$\tau = R_{\text{eq}}C = (10\times 10^3)(0.5\times 10^{-6}) = 5\text{ ms} \implies \frac{1}{\tau} = 200\text{ s}^{-1}$$
   $$v(t) = 10e^{-200t}u(t)\text{ V}, \qquad i(t) = C\frac{dv(t)}{dt} = -e^{-200t}u(t)\text{ mA}$$

![](<../_assets/circuit-analysis-design/L13_ex7_2_waveforms.png>)

##### 例题 EXAMPLE 7.3
> **题目**：开关 SW 长期闭合，在 $t = 0$ 时断开。求 $t \ge 0$ 时的电容电压 $v(t)$。

![](<../_assets/circuit-analysis-design/L13_ex7_3_circuit.png>)

**解**：
1. **求初始电压 $v(0)$**（$t < 0$ 稳态电容开路，$R_4$ 无电流，故 $v(0) = V_{R3}$）：
   - 由分流定律求流过 $R_2, R_3$ 的电流：$i_{R3}(0^-) = I_s \cdot \dfrac{R_1}{R_1 + R_2 + R_3} = 5\text{ mA} \times \dfrac{3}{3 + 1 + 1} = 3\text{ mA}$
   - $v(0) = i_{R3}(0^-)\cdot R_3 = 3\text{ mA} \times 1\text{ k}\Omega = 3\text{ V}$
2. **求等效电阻 $R_{\text{eq}}$**（$t \ge 0$ 开关断开，电容右侧仅与 $R_3, R_4$ 构成回路）：
   $$R_{\text{eq}} = R_3 + R_4 = 1 + 3 = 4\text{ k}\Omega$$
3. **求时间常数与电压**：
   $$\tau = R_{\text{eq}}C = (4\times 10^3)(0.5\times 10^{-6}) = 2\text{ ms} \implies v(t) = 3e^{-500t}u(t)\text{ V}$$

---

### 3. 一阶 RC 电路的阶跃响应（Step Response of RC Circuit）

#### 3.1 微分方程推导与通用“三要素”公式
如图，$t = 0$ 时开关闭合，已知电容初始电压 $v(0) = V_0$。沿顺时针列 KVL：
$$-V_s + R i(t) + v(t) = 0, \quad i(t) = C\frac{dv(t)}{dt} \implies RC\frac{dv(t)}{dt} + v(t) = V_s$$
分离变量求解：
$$\frac{d}{dt}\big[\ln|v(t) - V_s|\big] = -\frac{1}{RC} \implies v(t) = V_s + A e^{-\frac{t}{RC}}$$
代入初始条件 $v(0) = V_0$ 得 $A = V_0 - V_s$，即：
$$v(t) = \big[V_s + (V_0 - V_s)e^{-\frac{t}{\tau}}\big]u(t)$$

![](<../_assets/circuit-analysis-design/L13_rc_step_response.png>)

![](<../_assets/circuit-analysis-design/L13_rc_step_tau_curves.png>)

**一阶 RC 阶跃响应通用公式（三要素法）**：
$$v(t) = v(\infty) + \big[v(0) - v(\infty)\big]e^{-\frac{t}{\tau}}, \qquad \tau = R_{\text{eq}}C$$
若开关动作发生在延时时刻 $t = t_d$，则公式平移为：
$$v(t) = \Big\{v(\infty) + \big[v(t_d) - v(\infty)\big]e^{-\frac{t - t_d}{\tau}}\Big\}u(t - t_d)$$

**阶跃响应求解四步法**：
1. 求初始电压 $v(0)$（或 $v(t_d)$）；
2. 求终值稳态电压 $v(\infty)$（$t \to \infty$ 时电容开路）；
3. 求 $t \ge 0$（或 $t \ge t_d$）时从电容两端看进去的等效电阻 $R_{\text{eq}}$；
4. 计算时间常数 $\tau = R_{\text{eq}}C$，代入三要素公式。

---

#### 3.2 阶跃响应典型例题

##### 例题 EXAMPLE 7.4
> **题目**：在基本 RC 阶跃响应电路中，$V_s = 1\text{ V}$，$R = 4\text{ k}\Omega$，$C = 1\text{ }\mu\text{F}$，$v(0) = 0\text{ V}$。求并绘制 $t \ge 0$ 时的 $v(t)$ 与 $i(t)$。

**解**：
- $v(0) = 0\text{ V}$，$v(\infty) = V_s = 1\text{ V}$，$R_{\text{eq}} = R = 4\text{ k}\Omega$，$\tau = RC = 4\text{ ms}$（$1/\tau = 250\text{ s}^{-1}$）。
- 电容电压与电流：
  $$v(t) = (1 - e^{-250t})u(t)\text{ V}, \qquad i(t) = C\frac{dv(t)}{dt} = 250e^{-250t}u(t)\text{ }\mu\text{A}$$

![](<../_assets/circuit-analysis-design/L13_ex7_4_waveforms.png>)

##### 例题 EXAMPLE 7.6（双开关分段分析）
> **题目**：开关 $\text{SW}_1$ 长期闭合，在 $t = 0$ 时断开；开关 $\text{SW}_2$ 在 $t = 0.5\text{ ms}$ 时闭合。求 $t \ge 0$ 时的电容电压 $v(t)$。

![](<../_assets/circuit-analysis-design/L13_ex7_6_circuit.png>)

**解**：
1. **阶段 1（$0 \le t < 0.5\text{ ms}$，$\text{SW}_1$ 断开、$\text{SW}_2$ 断开）**：
   - 初始电压（$t < 0$ 稳态）：$v(0) = V_1 \cdot \dfrac{R_2}{R_1 + R_2} = 10 \times \dfrac{4}{6 + 4} = 4\text{ V}$
   - 等效电阻与时间常数：$R_{\text{eq1}} = R_2 = 4\text{ k}\Omega$，$\tau_1 = R_{\text{eq1}}C = 4\text{ k}\Omega \times 0.25\text{ }\mu\text{F} = 1\text{ ms}$
   - 自然放电响应：$v(t) = 4e^{-1000t}\big[u(t) - u(t - 0.5\times 10^{-3})\big]\text{ V}$
2. **阶段 2（$t \ge 0.5\text{ ms}$，$\text{SW}_1$ 断开、$\text{SW}_2$ 闭合）**：
   - 新阶段初值（电压连续）：$v(0.5\text{ ms}) = 4e^{-1000\times 0.5\times 10^{-3}} = 4e^{-0.5} \approx 2.4261\text{ V}$
   - 新阶段终值：$v(\infty) = V_2 \cdot \dfrac{R_2}{R_2 + R_3} = 20 \times \dfrac{4}{4 + 6} = 8\text{ V}$
   - 等效电阻与时间常数：$R_{\text{eq2}} = R_2 \parallel R_3 = 4 \parallel 6 = 2.4\text{ k}\Omega$，$\tau_2 = R_{\text{eq2}}C = 600\text{ }\mu\text{s}$（$1/\tau_2 \approx 1666.6667\text{ s}^{-1}$）
   - 阶跃响应：$v(t) = \big[8 - 5.5739e^{-1666.6667(t - 0.5\times 10^{-3})}\big]u(t - 0.5\times 10^{-3})\text{ V}$

![](<../_assets/circuit-analysis-design/L13_ex7_6_waveform.png>)

##### 例题 EXAMPLE 7.7（含串联电阻的节点电压求解）
> **题目**：$\text{SW}_1$ 长期闭合于 $t = 0$ 断开，$\text{SW}_2$ 于 $t = 0$ 闭合。求 $t \ge 0$ 时的电容电压 $v(t)$ 及节点 $a$ 的电压 $v_a(t)$。

![](<../_assets/circuit-analysis-design/L13_ex7_7_circuit.png>)

**解**：
1. **初值 $v(0)$**（$t < 0$ 稳态电容开路，$R_3$ 无电流）：$v(0) = V_s \cdot \dfrac{R_2}{R_1 + R_2} = 5 \times \dfrac{20}{30 + 20} = 2\text{ V}$。
2. **终值 $v(\infty)$**（$t \to \infty$ 电容开路，$I_s$ 在 $R_5$ 与 $(R_4 + R_2)$ 间分流）：
   $$I_2 = I_s \cdot \frac{R_5}{R_5 + R_4 + R_2} = 0.5\text{ mA} \times \frac{20}{20 + 10 + 20} = 0.2\text{ mA}, \quad v(\infty) = I_2 R_2 = 0.2 \times 20 = 4\text{ V}$$
3. **等效电阻与时间常数**（$t \ge 0$，$I_s$ 开路）：
   $$R_{\text{eq}} = R_3 + \big[R_2 \parallel (R_4 + R_5)\big] = 8 + (20 \parallel 30) = 8 + 12 = 20\text{ k}\Omega, \quad \tau = R_{\text{eq}}C = 0.4\text{ ms}$$
4. **电容电压与节点 $a$ 电压**：
   $$v(t) = \big(4 - 2e^{-2500t}\big)u(t)\text{ V}$$
   $$i(t) = C\frac{dv(t)}{dt} = (0.02\times 10^{-6})(5000e^{-2500t}) = 0.1e^{-2500t}u(t)\text{ mA}$$
   $$v_a(t) = R_3 i(t) + v(t) = (8\text{ k}\Omega)(0.1e^{-2500t}\text{ mA}) + (4 - 2e^{-2500t}) = (4 - 1.2e^{-2500t})u(t)\text{ V}$$

##### 例题 EXAMPLE 7.8（含受控电流源 VCCS）
> **题目**：已知电容初始电压 $v(0) = 0\text{ V}$，求图所示电路的电容电压 $v(t)$（$t \ge 0$）。

![](<../_assets/circuit-analysis-design/L13_ex7_8_circuit.png>)

**解**：
1. **终值 $v(\infty)$**：左侧分压得 $v_a = 0.5 \times \dfrac{2}{3 + 2} = 0.2\text{ V}$；右侧稳态电容开路，受控电流 $0.01v_a = 2\text{ mA}$ 全部向下流过受控源（即从地向上流过 $R_3$），故 $v(\infty) = -0.01v_a R_3 = -2\text{ mA} \times 1\text{ k}\Omega = -2\text{ V}$。
2. **等效电阻与时间常数**：将独立源 $V_s$ 短路得 $v_a = 0 \implies 0.01v_a = 0$（开路），故 $R_{\text{eq}} = R_3 = 1\text{ k}\Omega$，$\tau = R_3 C = 1\text{ ms}$。
3. **电容电压**：$v(t) = -2(1 - e^{-1000t})u(t)\text{ V}$。

---

## Circuit Analysis and Design — Lecture 14: RL Circuits

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：一阶 RL 电路的自然响应、时间常数 $\tau = L/R_{\text{eq}}$、阶跃响应与多开关暂态分析、RC 与 RL 一阶电路全面对偶总结

---

### 1. 一阶 RL 电路的自然响应（Natural Response of RL Circuit）

#### 1.1 电路模型与微分方程推导
如图，开关长期闭合（$t < 0$），直流稳态下电感等效为**短路**，将 $R_s$ 与 $R$ 旁路，源电流 $I_s$ 全部流过电感。由于电感电流不能突变，初始条件为：
$$i(0^+) = i(0^-) = I_0 = I_s$$

![](<../_assets/circuit-analysis-design/L14_rl_natural_response.png>)

$t = 0$ 时开关断开，右侧为无源 RL 回路，对节点 1 列 KCL（$v(t) = L\frac{di}{dt}$）：
$$i(t) + \frac{v(t)}{R} = 0 \implies i(t) + \frac{L}{R}\frac{di(t)}{dt} = 0 \implies \frac{d}{dt}\big[\ln|i(t)|\big] = -\frac{R}{L}$$
积分并代入初始条件 $i(0) = I_0$，定义 **RL 时间常数 $\tau = \dfrac{L}{R}$**：
- **电感电流**：$i(t) = I_0 e^{-\frac{t}{L/R}} u(t) = I_0 e^{-\frac{t}{\tau}} u(t)$
- **电感电压**：$v(t) = L\dfrac{di(t)}{dt} = -R I_0 e^{-\frac{t}{\tau}} u(t)$
- **电感瞬时功率**（释放功率）：$p_L(t) = v(t)i(t) = -R I_0^2 e^{-\frac{2t}{\tau}} u(t)$
- **电阻瞬时功率**（吸收功率）：$p_R(t) = v(t)[-i(t)] = R I_0^2 e^{-\frac{2t}{\tau}} u(t)$
- **电阻耗散总能量**：$w_R(t) = \displaystyle\int_0^t p_R(\lambda)\,d\lambda = \frac{1}{2}L I_0^2\left(1 - e^{-\frac{2t}{\tau}}\right)u(t)$

![](<../_assets/circuit-analysis-design/L14_rl_exp_decay_tau.png>)

| $n = t/\tau$ | $0$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **归一化电流 $i(n\tau)/I_0 = e^{-n}$** | $1.0000$ | $0.3679$ | $0.1353$ | $0.0498$ | $0.0183$ | $0.0067$ |

#### 1.2 多电阻网络与等效电阻 $R_{\text{eq}}$
当电路中含 1 个电感和多个电阻时，从电感端口看进去求戴维宁等效电阻 $R_{\text{eq}} = R_{\text{th}}$，则时间常数为：
$$\tau = \frac{L}{R_{\text{eq}}}$$

![](<../_assets/circuit-analysis-design/L14_rl_req_thevenin.png>)

**RL 自然响应三步法**：1) 求初始电流 $i(0) = I_0$（$t<0$ 电感短路）；2) 求 $t \ge 0$ 从电感两端看进去的 $R_{\text{eq}}$；3) 计算 $\tau = L/R_{\text{eq}}$，写出 $i(t) = I_0 e^{-t/\tau}u(t)$。

---

#### 1.3 RL 自然响应典型例题

##### 例题 EXAMPLE 7.9
> **题目**：开关长期闭合于 $t = 0$ 断开。求并绘制 $t \ge 0$ 时的电感电流 $i(t)$ 与电压 $v(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_9_circuit.png>)

**解**：
- 初值（$t<0$ 电感短路，旁路 $R_2$）：$i(0) = \dfrac{V_s}{R_1} = \dfrac{12\text{ V}}{4\text{ k}\Omega} = 3\text{ mA}$
- $t \ge 0$ 等效电阻与时间常数：$R_{\text{eq}} = R_2 = 100\text{ }\Omega$，$\tau = \dfrac{L}{R_{\text{eq}}} = \dfrac{0.5}{100} = 5\text{ ms}$
- 响应：$i(t) = 3e^{-200t}u(t)\text{ mA}$，$v(t) = L\dfrac{di}{dt} = -0.3e^{-200t}u(t)\text{ V}$。

![](<../_assets/circuit-analysis-design/L14_ex7_9_waveforms.png>)

##### 例题 EXAMPLE 7.10
> **题目**：开关长期闭合于 $t = 0$ 断开。求 $t \ge 0$ 时的电感电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_10_circuit.png>)

**解**：
- 初值（$t<0$ 电感短路，旁路 $R_3, R_4, R_5$）：$i(0) = I_s \cdot \dfrac{R_1}{R_1 + R_2} = 20 \times \dfrac{2}{2 + 3} = 8\text{ mA}$
- $t \ge 0$ 等效电阻与时间常数：$R_{\text{eq}} = R_3 \parallel (R_4 + R_5) = 6 \parallel (10 + 20) = 5\text{ k}\Omega$，$\tau = \dfrac{10\text{ mH}}{5\text{ k}\Omega} = 2\text{ }\mu\text{s}$
- 响应：$i(t) = 8e^{-500{,}000t}u(t)\text{ mA}$。

##### 例题 EXAMPLE 7.11
> **题目**：开关长期闭合于 $t = 0$ 断开。求 $t \ge 0$ 时的电感电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_11_circuit.png>)

**解**：
- 初值（$t<0$ 电感短路）：
  - $R_a = R_3 \parallel R_4 = 12 \parallel 4 = 3\text{ k}\Omega$，$R_b = R_a \parallel R_5 = 3 \parallel 3 = 1.5\text{ k}\Omega$
  - $R_c = R_1 + R_2 + R_b = 2 + 1 + 1.5 = 4.5\text{ k}\Omega \implies I_{R1} = \dfrac{9\text{ V}}{4.5\text{ k}\Omega} = 2\text{ mA}$
  - $V_a = V_s - (R_1 + R_2)I_{R1} = 9 - 3(2) = 3\text{ V} \implies i(0) = \dfrac{V_a}{R_5} = 1\text{ mA}$
- $t \ge 0$ 等效电阻与时间常数：$R_{\text{eq}} = R_5 + (R_3 \parallel R_4) = 3 + 3 = 6\text{ k}\Omega$，$\tau = \dfrac{48\text{ mH}}{6\text{ k}\Omega} = 8\text{ }\mu\text{s}$
- 响应：$i(t) = e^{-125{,}000t}u(t)\text{ mA}$。

##### 例题 EXAMPLE 7.12
> **题目**：开关长期闭合于 $t = 0$ 断开。求 $t \ge 0$ 时的电感电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_12_circuit.png>)

**解**：
- 初值（$t<0$ 电感短路）：
  - 中间支路总阻值：$R_7 = R_2 + (R_3 \parallel R_4) + R_5 = 2 + (8 \parallel 8) + 2 = 8\text{ k}\Omega$
  - 分流求中间支路总电流：$I_{R7} = 11\text{ mA} \times \dfrac{1/8}{1/12 + 1/8 + 1/4} = 11 \times \dfrac{3}{2 + 3 + 6} = 3\text{ mA}$
  - $R_3 = R_4 = 8\text{ k}\Omega$ 平分电流：$i(0) = \dfrac{I_{R7}}{2} = 1.5\text{ mA}$
- $t \ge 0$ 等效电阻（开关断开，$R_2, R_6, R_5$ 串联后与 $R_4$ 并联，再与 $R_3$ 串联）：
  $$R_{\text{eq}} = R_3 + \big[R_4 \parallel (R_2 + R_6 + R_5)\big] = 8 + (8 \parallel 8) = 12\text{ k}\Omega$$
- 时间常数与响应：$\tau = \dfrac{36\text{ mH}}{12\text{ k}\Omega} = 3\text{ }\mu\text{s} \implies i(t) = 1.5e^{-\frac{t}{3\times 10^{-6}}}u(t)\text{ mA}$。

---

### 2. 一阶 RL 电路的阶跃响应（Step Response of RL Circuit）

#### 2.1 微分方程推导与通用“三要素”公式
如图，$t = 0$ 时开关闭合，电感初始电流 $i(0) = I_0$。对节点 1 列 KCL：
$$-I_s + \frac{v(t)}{R} + i(t) = 0, \quad v(t) = L\frac{di(t)}{dt} \implies \frac{L}{R}\frac{di(t)}{dt} + i(t) = I_s$$
求解并代入初始条件得：
$$i(t) = \big[I_s + (I_0 - I_s)e^{-\frac{t}{L/R}}\big]u(t)$$

![](<../_assets/circuit-analysis-design/L14_rl_step_response.png>)

![](<../_assets/circuit-analysis-design/L14_rl_step_tau_curves.png>)

**一阶 RL 阶跃响应通用公式（含延时 $t_d$）**：
$$i(t) = \Big\{i(\infty) + \big[i(t_d) - i(\infty)\big]e^{-\frac{t - t_d}{\tau}}\Big\}u(t - t_d), \qquad \tau = \frac{L}{R_{\text{eq}}}$$

---

#### 2.2 RL 阶跃响应典型例题

##### 例题 EXAMPLE 7.13
> **题目**：图中 $L = 700\text{ mH}$，$R = 200\text{ }\Omega$，$I_s = 5\text{ mA}$，$I_0 = 0\text{ A}$。求并绘制 $t \ge 0$ 时的 $i(t)$ 与 $v(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_13_circuit.png>)

**解**：
- $i(0) = 0$，$i(\infty) = I_s = 5\text{ mA}$，$R_{\text{eq}} = R = 200\text{ }\Omega$，$\tau = \dfrac{0.7}{200} = 3.5\text{ ms}$。
- 响应：$i(t) = 5\big(1 - e^{-\frac{t}{0.0035}}\big)u(t)\text{ mA}$，$v(t) = L\dfrac{di}{dt} = e^{-\frac{t}{0.0035}}u(t)\text{ V}$。

![](<../_assets/circuit-analysis-design/L14_ex7_13_waveforms.png>)

##### 例题 EXAMPLE 7.14（电压源激励的串联 RL 电路）
> **题目**：$t = 0$ 时开关闭合，初始电流 $i(0) = I_0$，求 $i(t)$ 与 $v(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_14_circuit.png>)

**解**：
- 终值 $i(\infty) = \dfrac{V_s}{R}$，等效电阻 $R_{\text{eq}} = R$，时间常数 $\tau = \dfrac{L}{R}$。
- 响应：
  $$i(t) = \left[\frac{V_s}{R} + \left(I_0 - \frac{V_s}{R}\right)e^{-\frac{t}{L/R}}\right]u(t)\text{ A}, \qquad v(t) = L\frac{di(t)}{dt} = (V_s - R I_0)e^{-\frac{t}{L/R}}u(t)\text{ V}$$

##### 例题 EXAMPLE 7.15（双开关分段 RL 分析）
> **题目**：$\text{SW}_1$ 长期闭合于 $t = 0$ 断开，$\text{SW}_2$ 于 $t = 12\text{ }\mu\text{s}$ 闭合。求 $t \ge 0$ 时的电感电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_15_circuit.png>)

**解**：
1. **阶段 1（$0 \le t < 12\text{ }\mu\text{s}$）**：
   - 初值（$t<0$ 电感短路）：$i(0) = I_s \cdot \dfrac{R_1}{R_1 + R_2} = 9 \times \dfrac{2}{2 + 1} = 6\text{ mA}$
   - 等效电阻与时间常数：$R_{\text{eq1}} = R_3 + R_4 = 4\text{ k}\Omega$，$\tau_1 = \dfrac{24\text{ mH}}{4\text{ k}\Omega} = 6\text{ }\mu\text{s}$
   - 响应：$i(t) = 6e^{-\frac{t}{6\times 10^{-6}}}\text{ mA}\quad (0 \le t < 12\text{ }\mu\text{s})$
2. **阶段 2（$t \ge 12\text{ }\mu\text{s}$，见下图）**：

![](<../_assets/circuit-analysis-design/L14_ex7_15_phase2.png>)

   - 新阶段初值：$i(12\text{ }\mu\text{s}) = 6e^{-12/6} = 6e^{-2} \approx 0.8120\text{ mA}$
   - 终值（电感短路，$R_3 \parallel R_4 = 1 \parallel 3 = 0.75\text{ k}\Omega$）：
     $$V_{\text{node}} = V_s \cdot \frac{R_3 \parallel R_4}{R_5 + (R_3 \parallel R_4)} = 18 \times \frac{0.75}{6.75} = 2\text{ V} \implies i(\infty) = \frac{V_{\text{node}}}{R_3} = 2\text{ mA}$$
   - 等效电阻与时间常数：$R_{\text{eq2}} = R_3 + (R_4 \parallel R_5) = 1 + (3 \parallel 6) = 3\text{ k}\Omega$，$\tau_2 = \dfrac{24\text{ mH}}{3\text{ k}\Omega} = 8\text{ }\mu\text{s}$
   - 响应：$i(t) = \big[2 - 1.1880e^{-125{,}000(t - 12\times 10^{-6})}\big]\text{ mA}\quad (t \ge 12\text{ }\mu\text{s})$

![](<../_assets/circuit-analysis-design/L14_ex7_15_waveform.png>)

##### 例题 EXAMPLE 7.16（双开关复杂网络）
> **题目**：$\text{SW}_1$ 长期闭合于 $t = 0$ 断开，$\text{SW}_2$ 于 $t = 2\text{ }\mu\text{s}$ 闭合。求 $t \ge 0$ 时的电感电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_16_circuit.png>)

![](<../_assets/circuit-analysis-design/L14_ex7_16_phases.png>)

**解**：
1. **阶段 1（$0 \le t < 2\text{ }\mu\text{s}$）**：
   - 初值（$t<0$ 电感短路，旁路 $R_4$）：$R_7 = R_2 \parallel (R_3 + R_5) = 20 \parallel 20 = 10\text{ k}\Omega$，$V_{R2} = 18 \times \dfrac{10}{8 + 10} = 10\text{ V}$，$i(0) = \dfrac{10\text{ V}}{20\text{ k}\Omega} = 0.5\text{ mA}$
   - 等效电阻与时间常数：$R_{\text{eq1}} = R_4 \parallel (R_3 + R_2 + R_5) = 10 \parallel 40 = 8\text{ k}\Omega$，$\tau_1 = \dfrac{30\text{ mH}}{8\text{ k}\Omega} = 3.75\text{ }\mu\text{s}$
   - 响应：$i(t) = 0.5e^{-\frac{t}{3.75\times 10^{-6}}}\big[u(t) - u(t - 2\times 10^{-6})\big]\text{ mA}$
2. **阶段 2（$t \ge 2\text{ }\mu\text{s}$）**：
   - 新阶段初值：$i(2\text{ }\mu\text{s}) = 0.5e^{-2/3.75} \approx 0.2933\text{ mA}$
   - 终值（电感短路旁路 $R_4$，电流源 $I_s = 1.8\text{ mA}$ 在 $R_6 = 60\text{ k}\Omega$、$R_5 = 10\text{ k}\Omega$ 与 $(R_3 + R_2) = 30\text{ k}\Omega$ 间分流）：
     $$i(\infty) = 1.8\text{ mA} \times \frac{1/10}{1/60 + 1/10 + 1/30} = 1.8 \times \frac{6}{1 + 6 + 2} = 1.2\text{ mA}$$
   - 等效电阻与时间常数：$R_8 = (R_3 + R_2) \parallel R_6 = 30 \parallel 60 = 20\text{ k}\Omega$，$R_9 = R_8 + R_5 = 30\text{ k}\Omega$，$R_{\text{eq2}} = R_4 \parallel R_9 = 10 \parallel 30 = 7.5\text{ k}\Omega$，$\tau_2 = \dfrac{30\text{ mH}}{7.5\text{ k}\Omega} = 4\text{ }\mu\text{s}$
   - 响应：$i(t) = \big[1.2 - 0.9067e^{-\frac{t - 2\times 10^{-6}}{4\times 10^{-6}}}\big]u(t - 2\times 10^{-6})\text{ mA}$。

##### 例题 EXAMPLE 7.17（结合节点分析求初值）
> **题目**：开关长期闭合于 $t = 0$ 断开，求 $t \ge 0$ 时的电感电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_17_circuit.png>)

![](<../_assets/circuit-analysis-design/L14_ex7_17_phases.png>)

**解**：
1. **初值 $i(0)$**（$t<0$ 电感短路，列节点方程）：
   - 节点 1：$-0.055 + \dfrac{V_1}{500} + \dfrac{V_1 - V_2}{200} = 0 \implies 7V_1 - 5V_2 = 55$
   - 节点 2：$\dfrac{V_2 - V_1}{200} + \dfrac{V_2}{400} + \dfrac{V_2 - 15}{200} = 0 \implies -2V_1 + 5V_2 = 30$
   - 相加得 $5V_1 = 85 \implies V_1 = 17\text{ V}$，$V_2 = 12.8\text{ V} \implies i(0) = \dfrac{V_2}{R_3} = \dfrac{12.8}{400} = 32\text{ mA}$。
2. **终值 $i(\infty)$**（$t \ge 0$ 开关断开，稳态电感短路）：
   $$i(\infty) = I_s \cdot \frac{R_1}{R_1 + R_2 + R_3} = 55 \times \frac{500}{500 + 200 + 400} = 25\text{ mA}$$
3. **等效电阻、时间常数与响应**：
   $$R_{\text{eq}} = R_1 + R_2 + R_3 = 1100\text{ }\Omega, \quad \tau = \frac{0.22}{1100} = 2\times 10^{-4}\text{ s}$$
   $$i(t) = \big(25 + 7e^{-5000t}\big)u(t)\text{ mA}$$

##### 例题 EXAMPLE 7.18（含微分受控电压源）
> **题目**：电感初始电流 $i(0) = 1\text{ A}$，求 $t \ge 0$ 时流过 $R_2$ 的电流 $i_o(t)$。

![](<../_assets/circuit-analysis-design/L14_ex7_18_circuit.png>)

**解**：
- 左侧独立 RL 回路：$i(0) = 1\text{ A}$，$i(\infty) = \dfrac{V_s}{R_1} = \dfrac{9}{3} = 3\text{ A}$，$R_{\text{eq}} = R_1 = 3\text{ }\Omega$，$\tau = \dfrac{L}{R_1} = \dfrac{5}{3}\text{ s}$（$1/\tau = 0.6\text{ s}^{-1}$）。
- 电感电流：$i(t) = (3 - 2e^{-0.6t})u(t)\text{ A}$。
- 右侧回路电流：$i_o(t) = \dfrac{2\,di(t)/dt}{R_2} = \dfrac{2(1.2e^{-0.6t})}{6} = 0.4e^{-0.6t}u(t)\text{ A}$。

---

### 3. 一阶 RC 与 RL 电路总结对比

| 响应类型 | RC 电路（核心状态量：电容电压 $v$） | RL 电路（核心状态量：电感电流 $i$） |
| :--- | :--- | :--- |
| **微分方程（自然响应）** | $\dfrac{dv(t)}{dt} + \dfrac{1}{RC}v(t) = 0$ | $\dfrac{di(t)}{dt} + \dfrac{R}{L}i(t) = 0$ |
| **时间常数 $\tau$** | $\tau = R_{\text{eq}} C$ | $\tau = \dfrac{L}{R_{\text{eq}}}$ |
| **自然响应解** | $v(t) = V_0 e^{-t/\tau}u(t)$ | $i(t) = I_0 e^{-t/\tau}u(t)$ |
| **阶跃响应解（含延时 $t_d$）** | $v(t) = \big[v(\infty) + (v(t_d) - v(\infty))e^{-(t-t_d)/\tau}\big]u(t-t_d)$ | $i(t) = \big[i(\infty) + (i(t_d) - i(\infty))e^{-(t-t_d)/\tau}\big]u(t-t_d)$ |

---

## Circuit Analysis and Design — Lecture 15: RLC Circuits

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：二阶串联与并联 RLC 电路微分方程、三种阻尼情形（过阻尼/临界阻尼/欠阻尼）、齐次与非齐次二阶微分方程求解、一般二阶电路分析

---

### 1. 二阶 RLC 电路的自然响应与特征方程

#### 1.1 串联与并联 RLC 齐次微分方程
对无源串联 RLC 电路（列 KVL，$i = C\frac{dv}{dt}$）和并联 RLC 电路（列 KCL，$v = L\frac{di}{dt}$）：

![](<../_assets/circuit-analysis-design/L15_rlc_natural_circuits.png>)

- **串联 RLC**：$\dfrac{d^2 v(t)}{dt^2} + \dfrac{R}{L}\dfrac{dv(t)}{dt} + \dfrac{1}{LC}v(t) = 0 \implies \alpha = \dfrac{R}{2L},\quad \omega_0 = \dfrac{1}{\sqrt{LC}}$
- **并联 RLC**：$\dfrac{d^2 i(t)}{dt^2} + \dfrac{1}{RC}\dfrac{di(t)}{dt} + \dfrac{1}{LC}i(t) = 0 \implies \alpha = \dfrac{1}{2RC},\quad \omega_0 = \dfrac{1}{\sqrt{LC}}$

两者均归结为标准二阶常系数齐次微分方程：
$$\frac{d^2 x(t)}{dt^2} + a_1 \frac{dx(t)}{dt} + a_0 x(t) = 0 \iff s^2 + a_1 s + a_0 = 0$$
令**阻尼系数 / 奈培频率（Damping Coefficient / Neper Frequency）** $\alpha = \dfrac{a_1}{2}\text{ (Np/s)}$、**谐振角频率（Resonant Frequency）** $\omega_0 = \sqrt{a_0}\text{ (rad/s)}$、**阻尼比（Damping Ratio）** $\zeta = \dfrac{\alpha}{\omega_0}$，则特征根为：
$$s_{1,2} = -\alpha \pm \sqrt{\alpha^2 - \omega_0^2}$$

#### 1.2 三种阻尼情形对比（自然响应 / 齐次通解 $x_c(t)$）

| 阻尼情形 | 判别条件 | 特征根 $s_1, s_2$ | 齐次通解（Complementary Solution）$x_c(t)$ | 物理波形特征 |
| :--- | :---: | :---: | :--- | :--- |
| **过阻尼 (Overdamped)** | $\alpha > \omega_0$ ($\zeta > 1$) | 两不等负实根 $s_1 \ne s_2$ | $A_1 e^{s_1 t} + A_2 e^{s_2 t}$ | 无振荡单调衰减（比临界阻尼慢） |
| **临界阻尼 (Critically Damped)** | $\alpha = \omega_0$ ($\zeta = 1$) | 两相等负实根 $s_1 = s_2 = -\alpha$ | $(A_1 + A_2 t)e^{-\alpha t}$ | 无振荡且以**最快速度**回到稳态 |
| **欠阻尼 (Underdamped)** | $\alpha < \omega_0$ ($\zeta < 1$) | 共轭复根 $-\alpha \pm j\beta$，$\beta = \sqrt{\omega_0^2 - \alpha^2}$ | $e^{-\alpha t}\big[B_1\cos(\beta t) + B_2\sin(\beta t)\big]$ | 幅度按 $e^{-\alpha t}$ 衰减的阻尼振荡 |

---

### 2. 二阶 RLC 电路的阶跃响应（非齐次方程）

#### 2.1 串联与并联 RLC 非齐次微分方程
- **串联 RLC（图左，接直流电压源 $V_s$）**：
  $$\frac{d^2 v(t)}{dt^2} + \frac{R}{L}\frac{dv(t)}{dt} + \frac{1}{LC}v(t) = \frac{V_s}{LC} \quad \left(a_1 = \frac{R}{L},\; a_0 = \frac{1}{LC},\; b_0 = \frac{V_s}{LC}\right)$$

![](<../_assets/circuit-analysis-design/L15_series_rlc_step_circuit.png>)

- **并联 RLC（图右，接直流电流源 $I_s$）**：
  $$\frac{d^2 i(t)}{dt^2} + \frac{1}{RC}\frac{di(t)}{dt} + \frac{1}{LC}i(t) = \frac{I_s}{LC} \quad \left(a_1 = \frac{1}{RC},\; a_0 = \frac{1}{LC},\; b_0 = \frac{I_s}{LC}\right)$$

![](<../_assets/circuit-analysis-design/L15_parallel_rlc_step_circuit.png>)

#### 2.2 全响应 = 齐次通解 + 特解（$x(t) = x_c(t) + x_p(t)$）
- 对于常值直流输入 $b_0$，特解为常数 $x_p(t) = K = \dfrac{b_0}{a_0}$（即直流稳态终值：串联 RLC 中 $v_p = V_s$，并联 RLC 中 $i_p = I_s$）。
- 常见激励对应的特解形式：

| 输入激励形式 | $A$（常数） | $A e^{-at}$ | $A\cos(\omega t)$ 或 $A\sin(\omega t)$ | $A_2 t^2 + A_1 t + A_0$ |
| :--- | :---: | :---: | :---: | :---: |
| **特解 $x_p(t)$ 形式** | $K$ | $K e^{-at}$ | $K_1\cos(\omega t) + K_2\sin(\omega t)$ | $K_2 t^2 + K_1 t + K_0$ |

- **初值定系数方法**：
  - 串联 RLC：$v(0^+) = V_0$，$\left.\dfrac{dv}{dt}\right|_{0^+} = \dfrac{i(0^+)}{C} = \dfrac{I_0}{C}$；
  - 并联 RLC：$i(0^+) = I_0$，$\left.\dfrac{di}{dt}\right|_{0^+} = \dfrac{v(0^+)}{L} = \dfrac{V_0}{L}$。

---

### 3. 串联与并联 RLC 典型例题（三种阻尼全覆盖）

##### 例题 EXAMPLE 8.11（串联 RLC — 过阻尼 Overdamped）
> **题目**：串联 RLC 阶跃电路中，$R = 1.5\text{ k}\Omega$，$L = 50\text{ mH}$，$C = 0.1\text{ }\mu\text{F}$，$V_0 = 5\text{ V}$，$I_0 = 6\text{ mA}$，$V_s = 10\text{ V}$。求并绘制 $v(t), i(t), v_R(t), v_L(t)$。

**解**：
1. $\alpha = \dfrac{R}{2L} = 15{,}000\text{ Np/s}$，$\omega_0 = \dfrac{1}{\sqrt{LC}} \approx 14{,}142.14\text{ rad/s}$。因 $\alpha > \omega_0$，为**过阻尼**。
2. 特征根：$s_{1,2} = -15000 \pm \sqrt{15000^2 - 2\times 10^8} = -10{,}000,\; -20{,}000$。
3. 全解：$v(t) = 10 + A_1 e^{-10000t} + A_2 e^{-20000t}$。代入 $v(0) = 5$ 与 $v'(0) = I_0/C = 60{,}000$：
   $$\begin{cases} 10 + A_1 + A_2 = 5 \\ -10000A_1 - 20000A_2 = 60000 \end{cases} \implies A_1 = -4,\; A_2 = -1$$
4. 各电参量（$t \ge 0$）：
   - $v(t) = (10 - 4e^{-10000t} - e^{-20000t})u(t)\text{ V}$
   - $i(t) = C\dfrac{dv}{dt} = (4e^{-10000t} + 2e^{-20000t})u(t)\text{ mA}$
   - $v_R(t) = R i(t) = (6e^{-10000t} + 3e^{-20000t})u(t)\text{ V}$
   - $v_L(t) = L\dfrac{di}{dt} = (-2e^{-10000t} - 2e^{-20000t})u(t)\text{ V}$

![](<../_assets/circuit-analysis-design/L15_ex8_11_waveforms.png>)

##### 例题 EXAMPLE 8.12（串联 RLC — 临界阻尼 Critically Damped）
> **题目**：串联 RLC 阶跃电路中，$R = 400\text{ }\Omega$，$L = 100\text{ mH}$，$C = 2.5\text{ }\mu\text{F}$，$V_0 = 6\text{ V}$，$I_0 = 5\text{ mA}$，$V_s = 16\text{ V}$。求并绘制 $v(t), i(t), v_R(t), v_L(t)$。

**解**：
1. $\alpha = \dfrac{R}{2L} = 2000\text{ Np/s}$，$\omega_0 = \dfrac{1}{\sqrt{LC}} = 2000\text{ rad/s}$。因 $\alpha = \omega_0$，为**临界阻尼**，$s_1 = s_2 = -2000$。
2. 全解：$v(t) = 16 + A_1 e^{-2000t} + A_2 t e^{-2000t}$。由 $v(0) = 6 \implies A_1 = -10$；由 $v'(0) = I_0/C = 2000 = -2000A_1 + A_2 \implies A_2 = -18{,}000$。
3. 各电参量（$t \ge 0$）：
   - $v(t) = (16 - 10e^{-2000t} - 18000te^{-2000t})u(t)\text{ V}$
   - $i(t) = C\dfrac{dv}{dt} = (0.005e^{-2000t} + 90te^{-2000t})u(t)\text{ A}$
   - $v_R(t) = (2e^{-2000t} + 36000te^{-2000t})u(t)\text{ V}$
   - $v_L(t) = (8e^{-2000t} - 18000te^{-2000t})u(t)\text{ V}$

![](<../_assets/circuit-analysis-design/L15_ex8_12_waveforms.png>)

##### 例题 EXAMPLE 8.13（串联 RLC — 欠阻尼 Underdamped）
> **题目**：串联 RLC 阶跃电路中，$R = 400\text{ }\Omega$，$L = 100\text{ mH}$，$C = 0.5\text{ }\mu\text{F}$，$V_0 = 5\text{ V}$，$I_0 = 4\text{ mA}$，$V_s = 15\text{ V}$。求并绘制 $v(t), i(t), v_R(t), v_L(t)$。

**解**：
1. $\alpha = 2000\text{ Np/s}$，$\omega_0 = \sqrt{2\times 10^7} \approx 4472.14\text{ rad/s}$，$\alpha < \omega_0$ 为**欠阻尼**；$\beta = \sqrt{\omega_0^2 - \alpha^2} = 4000\text{ rad/s}$。
2. 全解：$v(t) = 15 + e^{-2000t}\big[B_1\cos(4000t) + B_2\sin(4000t)\big]$。由 $v(0) = 5 \implies B_1 = -10$；由 $v'(0) = I_0/C = 8000 = -2000B_1 + 4000B_2 \implies B_2 = -3$。
3. 各电参量（$t \ge 0$）：
   - $v(t) = \big\{15 + e^{-2000t}[-10\cos(4000t) - 3\sin(4000t)]\big\}u(t)\text{ V}$
   - $i(t) = e^{-2000t}\big[4\cos(4000t) + 23\sin(4000t)\big]u(t)\text{ mA}$
   - $v_R(t) = e^{-2000t}\big[1.6\cos(4000t) + 9.2\sin(4000t)\big]u(t)\text{ V}$
   - $v_L(t) = e^{-2000t}\big[8.4\cos(4000t) - 6.2\sin(4000t)\big]u(t)\text{ V}$

![](<../_assets/circuit-analysis-design/L15_ex8_13_waveforms.png>)

##### 例题 EXAMPLE 8.15（并联 RLC — 过阻尼 Overdamped）
> **题目**：并联 RLC 阶跃电路中，$R = 200\text{ }\Omega$，$L = 20\text{ mH}$，$C = 0.1\text{ }\mu\text{F}$，$V_0 = 5\text{ V}$，$I_0 = 4\text{ mA}$，$I_s = 12\text{ mA}$。求并绘制 $i(t)$ 与 $v(t)$。

**解**：
- $\alpha = \dfrac{1}{2RC} = 25{,}000\text{ Np/s}$，$\omega_0 = \dfrac{1}{\sqrt{LC}} \approx 22{,}360.68\text{ rad/s}$（过阻尼），$s_1 \approx -13{,}819.66,\; s_2 \approx -36{,}180.34$。
- 代入 $i(0) = 4\text{ mA}$、$i'(0) = V_0/L = 250\text{ A/s}$，解得：
  $$i(t) = (12 - 1.7639e^{-13820t} - 6.2361e^{-36180t})u(t)\text{ mA}$$
  $$v(t) = L\frac{di}{dt} = (0.4875e^{-13820t} + 4.5125e^{-36180t})u(t)\text{ V}$$

![](<../_assets/circuit-analysis-design/L15_ex8_15_waveforms.png>)

##### 例题 EXAMPLE 8.16（并联 RLC — 临界阻尼 Critically Damped）
> **题目**：并联 RLC 阶跃电路中，$R = 2.5\text{ k}\Omega$，$L = 40\text{ mH}$，$C = 1.6\text{ nF}$，$V_0 = 5\text{ V}$，$I_0 = 2\text{ mA}$，$I_s = 8\text{ mA}$。求并绘制 $i(t)$ 与 $v(t)$。

**解**：
- $\alpha = \dfrac{1}{2RC} = 125{,}000\text{ Np/s}$，$\omega_0 = \dfrac{1}{\sqrt{LC}} = 125{,}000\text{ rad/s}$（临界阻尼），$s_1 = s_2 = -125{,}000$。
- 代入 $i(0) = 2\text{ mA}$、$i'(0) = V_0/L = 125\text{ A/s}$，得 $A_1 = -0.006,\; A_2 = -625$：
  $$i(t) = (0.008 - 0.006e^{-125000t} - 625te^{-125000t})u(t)\text{ A}$$
  $$v(t) = L\frac{di}{dt} = (5e^{-125000t} + 3{,}125{,}000te^{-125000t})u(t)\text{ V}$$

![](<../_assets/circuit-analysis-design/L15_ex8_16_waveforms.png>)

##### 例题 EXAMPLE 8.17（并联 RLC — 欠阻尼 Underdamped）
> **题目**：并联 RLC 阶跃电路中，$R = 5\text{ k}\Omega$，$L = 20\text{ mH}$，$C = 5\text{ nF}$，$V_0 = 12\text{ V}$，$I_0 = 1\text{ mA}$，$I_s = 10\text{ mA}$。求并绘制 $i(t)$ 与 $v(t)$。

**解**：
- $\alpha = \dfrac{1}{2RC} = 20{,}000\text{ Np/s}$，$\omega_0 = \dfrac{1}{\sqrt{LC}} = 100{,}000\text{ rad/s}$（欠阻尼），$\beta = \sqrt{\omega_0^2 - \alpha^2} \approx 97{,}979.59\text{ rad/s}$。
- 代入 $i(0) = 1\text{ mA}$、$i'(0) = V_0/L = 600\text{ A/s}$，解得 $B_1 = -9\text{ mA},\; B_2 \approx 4.2866\text{ mA}$：
  $$i(t) = \big\{10 + e^{-20000t}[-9\cos(97979.59t) + 4.2866\sin(97979.59t)]\big\}u(t)\text{ mA}$$
  $$v(t) = e^{-20000t}\big[12\cos(97979.59t) + 15.9217\sin(97979.59t)\big]u(t)\text{ V}$$

![](<../_assets/circuit-analysis-design/L15_ex8_17_waveforms.png>)

---

### 4. 一般二阶电路分析（General Second-Order Circuits）

##### 例题 EXAMPLE 8.5（换路后退化为串联 RLC）
> **题目**：开关长期闭合于 $t = 0$ 断开，求 $t \ge 0$ 时的电容电压 $v(t)$ 与电容电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L15_ex8_5_circuit.png>)

**解**：
1. **初始条件**（$t < 0$ 稳态，电感短路、电容开路）：
   $$I_L(0^-) = \frac{V_s}{R_1 + R_2} = \frac{24}{400 + 800} = 20\text{ mA}\text{（向下）}, \qquad V_0 = I_L(0^-) R_2 = 16\text{ V}$$
   注意 $t = 0^+$ 时开关断开，电感电流向下流经地回路向上进入电容负极，故流入电容正极的初始电流 $i(0^+) = -I_L(0^+) = -20\text{ mA}$，从而 $v'(0^+) = \dfrac{i(0^+)}{C} = -\dfrac{0.02}{0.96\times 10^{-6}} \approx -20{,}833.33\text{ V/s}$。
2. **$t \ge 0$ 等效串联 RLC**：$R = R_2 + R_3 = 1\text{ k}\Omega$，$\alpha = \dfrac{R}{2L} = 2500$，$\omega_0 = \dfrac{1}{\sqrt{LC}} \approx 2282.18$（过阻尼），$s_1 \approx -1479.38,\; s_2 \approx -3520.62$。
3. 代入初值解得：
   $$v(t) = (17.3897e^{-1479.38t} - 1.3897e^{-3520.62t})u(t)\text{ V}$$
   $$i(t) = C\frac{dv}{dt} = (-24.697e^{-1479.38t} + 4.697e^{-3520.62t})u(t)\text{ mA}$$

##### 例题 EXAMPLE 8.10（换路后退化为并联 RLC）
> **题目**：开关长期闭合于 $t = 0$ 断开，求 $t \ge 0$ 时的电感电流 $i(t)$。

![](<../_assets/circuit-analysis-design/L15_ex8_10_circuit.png>)

**解**：
1. **初始条件**（$t<0$ 电感短路、电容开路）：
   - $R_{\text{tot}} = R_1 + (R_2 \parallel R_3) = 0.75 + (0.5 \parallel 0.5) = 1\text{ }\Omega$，总电流 $I_s = 4\text{ A}$，$R_2 = R_3$ 平分得 $I_0 = 2\text{ A}$；
   - 电感短路使电容电压 $V_0 = 0\text{ V} \implies i'(0^+) = V_0/L = 0$。
2. **$t \ge 0$ 等效并联 RLC**：$R = R_2 + R_3 = 1\text{ }\Omega$，$\alpha = \dfrac{1}{2RC} = 2$，$\omega_0 = \dfrac{1}{\sqrt{LC}} = 2$（临界阻尼），$s_1 = s_2 = -2$。
3. $i(t) = (A_1 + A_2 t)e^{-2t}$，代入 $i(0) = 2,\; i'(0) = 0$ 得 $A_1 = 2,\; A_2 = 4$：
   $$i(t) = (2e^{-2t} + 4te^{-2t})u(t)\text{ A}$$

##### 例题 EXAMPLE 8.19（双电容一般二阶电路）
> **题目**：已知 $v_1(0) = 3\text{ V}$，$v_2(0) = 1\text{ V}$，求 $t \ge 0$ 时的 $v_2(t)$。

![](<../_assets/circuit-analysis-design/L15_ex8_19_circuit.png>)

**解**：
1. 节点 $a$ KCL：$\dfrac{v_1 - V_s}{R_1} + C_1\dfrac{dv_1}{dt} + \dfrac{v_1 - v_2}{R_2} = 0$；节点 $b$ KCL：$\dfrac{v_2 - v_1}{R_2} + C_2\dfrac{dv_2}{dt} = 0 \implies v_1 = R_2 C_2\dfrac{dv_2}{dt} + v_2$。
2. 消去 $v_1$ 得二阶非齐次微分方程：
   $$\frac{d^2 v_2}{dt^2} + \left(\frac{1}{R_1 C_1} + \frac{1}{R_2 C_1} + \frac{1}{R_2 C_2}\right)\frac{dv_2}{dt} + \frac{1}{R_1 R_2 C_1 C_2}v_2 = \frac{V_s}{R_1 R_2 C_1 C_2}$$
3. 代入数值（$R_1=5, R_2=10, C_1=1/5, C_2=1/10, V_s=10$）：
   $$\frac{d^2 v_2}{dt^2} + 2.5\frac{dv_2}{dt} + v_2 = 10 \implies (s + 0.5)(s + 2) = 0 \implies s_1 = -0.5,\; s_2 = -2$$
4. 特解 $v_{2p} = 10\text{ V}$；初始条件 $v_2(0) = 1\text{ V}$，$v_2'(0) = \dfrac{v_1(0) - v_2(0)}{R_2 C_2} = \dfrac{3 - 1}{1} = 2\text{ V/s}$，联立解得：
   $$v_2(t) = \left(10 - \frac{32}{3}e^{-0.5t} + \frac{5}{3}e^{-2t}\right)u(t)\text{ V}$$

---

## Circuit Analysis and Design — Lecture 16: Analysis of Phasor Transformed Circuits

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：正弦信号相位与有效值（RMS）、相量（Phasors）及复数运算、电阻/电容/电感的相量域阻抗与导纳、相量法稳态交流电路分析

---

### 1. 正弦信号与有效值（Sinusoidal Signals & RMS）

#### 1.1 相位与时移
标准余弦波 $v(t) = V_m\cos\left(\dfrac{2\pi}{T}t + \phi\right) = V_m\cos\left[\dfrac{2\pi}{T}\left(t + \dfrac{\phi T}{2\pi}\right)\right]$：
- $\phi > 0$：波形向**左**平移（超前）；$\phi < 0$：波形向**右**平移（滞后）。
- 正弦波滞后同相位余弦波 $90^\circ$（时间滞后 $T/4$）：$\sin(\omega t + \phi) = \cos(\omega t + \phi - 90^\circ)$。

![](<../_assets/circuit-analysis-design/L16_cosine_phase_shift.png>)

![](<../_assets/circuit-analysis-design/L16_cosine_and_sine.png>)

#### 1.2 峰值、峰峰值与有效值（RMS）
- 峰值 $V_p = V_m$；峰峰值 $V_{p\text{-}p} = 2V_m$。
- **均方值（Mean Square）**：$V_{\text{ms}} = \dfrac{1}{T}\displaystyle\int_{-T/2}^{T/2} v^2(t)\,dt = \frac{V_m^2}{2}$。
- **有效值（Root Mean Square, RMS）**：
  $$V_{\text{rms}} = \sqrt{V_{\text{ms}}} = \frac{V_m}{\sqrt{2}} \approx 0.7071 V_m$$
- **物理意义**：有效值等于在电阻上产生**相同平均耗散功率**的等效直流值（例如 $v(t) = 10\cos(\omega t)\text{ V}$ 接 $10\text{ }\Omega$ 灯泡消耗 $5\text{ W}$，与 $7.07\text{ V}$ 直流等效；中国市电 $220\text{ V}$ 为 RMS 值，其瞬时峰值高达 $220\sqrt{2} \approx 311\text{ V}$）。

![](<../_assets/circuit-analysis-design/L16_sinusoid_amplitude_rms.png>)

![](<../_assets/circuit-analysis-design/L16_rms_ac_vs_dc.png>)

---

### 2. 相量与复数运算（Phasors & Complex Arithmetic）

#### 2.1 欧拉公式与相量定义
由欧拉公式 $e^{j\phi} = \cos\phi + j\sin\phi$，正弦信号可视为复平面上以角速度 $\omega$ 逆时针旋转的矢量 $V_m e^{j(\omega t + \phi)} = V_m e^{j\phi}e^{j\omega t}$ 在实轴上的投影：
$$v(t) = \operatorname{Re}\big[\mathbf{V} e^{j\omega t}\big], \qquad \mathbf{V} = V_m e^{j\phi} = V_m\angle\phi$$
- **相量（Phasor）**是与时间无关的复数，封装了同频正弦信号的**峰值振幅 $V_m$** 与**初相位 $\phi$**（本课程相量模值采用**峰值**而非 RMS 值）。
- **相量转换两条铁律**：
  1. **幅值必须非负**：$-\cos(\omega t + \phi) = \cos(\omega t + \phi \pm 180^\circ)$；
  2. **统一以余弦 $\cos$ 为参考**：$\sin(\omega t + \phi) = \cos(\omega t + \phi - 90^\circ)$，$-\sin(\omega t + \phi) = \cos(\omega t + \phi + 90^\circ)$。

![](<../_assets/circuit-analysis-design/L16_rotating_phasor_plane.png>)

##### 例题 EXAMPLE 9.4（时域信号转相量）
> **题目**：求下列正弦信号的相量，并绘制 (a)、(b) 的相量图。
> (a) $v(t) = -110\cos(2\pi\cdot 60t + 210^\circ)\text{ V}$　(b) $v(t) = -110\cos(2\pi\cdot 60t - 60^\circ)\text{ V}$  
> (c) $v(t) = 220\sin(2\pi\cdot 50t + 30^\circ)\text{ V}$　(d) $v(t) = -220\sin(2\pi\cdot 50t - 120^\circ)\text{ V}$  
> (e) $i(t) = 15\sin(2\pi\cdot 60t - 60^\circ)\text{ A}$　(f) $i(t) = -20\sin(2\pi\cdot 60t + 120^\circ)\text{ A}$

**解**：
- (a) $210^\circ - 180^\circ = 30^\circ \implies \mathbf{V} = 110\angle 30^\circ\text{ V}$
- (b) $-60^\circ + 180^\circ = 120^\circ \implies \mathbf{V} = 110\angle 120^\circ\text{ V}$
- (c) $30^\circ - 90^\circ = -60^\circ \implies \mathbf{V} = 220\angle(-60^\circ)\text{ V}$
- (d) $-120^\circ + 90^\circ = -30^\circ \implies \mathbf{V} = 220\angle(-30^\circ)\text{ V}$
- (e) $-60^\circ - 90^\circ = -150^\circ \implies \mathbf{I} = 15\angle(-150^\circ)\text{ A}$
- (f) $120^\circ + 90^\circ = 210^\circ \equiv -150^\circ \implies \mathbf{I} = 20\angle(-150^\circ)\text{ A}$

![](<../_assets/circuit-analysis-design/L16_ex9_4_phasors.png>)

#### 2.2 直角坐标与极坐标转换及相量四则运算
- **直角转极坐标**（$a > 0, b > 0, r = \sqrt{a^2 + b^2}$）：
  - 第一象限 $a + jb$：$\phi = \tan^{-1}(b/a)$；第二象限 $-a + jb$：$\phi = 180^\circ - \tan^{-1}(b/a)$；
  - 第三象限 $-a - jb$：$\phi = -180^\circ + \tan^{-1}(b/a)$；第四象限 $a - jb$：$\phi = -\tan^{-1}(b/a)$。
- **极坐标转直角坐标**：$a = r\cos\phi,\; b = r\sin\phi$。
- **运算技巧**：**加减法用直角坐标**（实部、虚部分别加减）；**乘除法用极坐标**（模相乘除、相角相加减）。
- **同频正弦叠加示例**：$v_1(t) = 10\cos(2\pi\cdot 100t + 30^\circ)\text{ V} \to \mathbf{V}_1 = 10\angle 30^\circ$，$v_2(t) = -5\sin(2\pi\cdot 100t - 45^\circ)\text{ V} \to \mathbf{V}_2 = 5\angle 45^\circ$，相加得 $\mathbf{V} = 12.1958 + j8.5355 = 14.8860\angle 34.9872^\circ\text{ V} \implies v(t) = 14.8860\cos(2\pi\cdot 100t + 34.9872^\circ)\text{ V}$。

---

### 3. 阻抗与导纳（Impedance & Admittance）

相量域欧姆定律定义了**阻抗（Impedance）** $Z = \dfrac{\mathbf{V}}{\mathbf{I}} = R + jX\text{ }(\Omega)$（电阻 $R$ + 电抗 $X$）与**导纳（Admittance）** $Y = \dfrac{\mathbf{I}}{\mathbf{V}} = \dfrac{1}{Z} = G + jB\text{ }(\text{S})$（电导 $G$ + 电纳 $B$）：

| 元件 | 相量域阻抗 $Z$ ($\Omega$) | 相量域导纳 $Y$ ($\text{S}$) | 相位关系 | $\omega = 0$（直流） | $\omega \to \infty$（高频） |
| :--- | :---: | :---: | :--- | :---: | :---: |
| **电阻 $R$** | $Z_R = R$ | $Y_R = \dfrac{1}{R}$ | 电压与电流**同相** | $R$ | $R$ |
| **电容 $C$** | $Z_C = \dfrac{1}{j\omega C} = -j\dfrac{1}{\omega C} = \dfrac{1}{\omega C}\angle(-90^\circ)$ | $Y_C = j\omega C = \omega C\angle 90^\circ$ | 电流**超前**电压 $90^\circ$ | 开路 ($|Z|\to\infty$) | 短路 ($|Z|=0$) |
| **电感 $L$** | $Z_L = j\omega L = \omega L\angle 90^\circ$ | $Y_L = \dfrac{1}{j\omega L} = \dfrac{1}{\omega L}\angle(-90^\circ)$ | 电流**滞后**电压 $90^\circ$ | 短路 ($|Z|=0$) | 开路 ($|Z|\to\infty$) |

![](<../_assets/circuit-analysis-design/L16_resistor_vi_waveform.png>)

![](<../_assets/circuit-analysis-design/L16_capacitor_phasor_waveform.png>)

![](<../_assets/circuit-analysis-design/L16_inductor_phasor_waveform.png>)

- **阻抗串联**：$Z_{\text{eq}} = Z_1 + Z_2 + \dots + Z_n$
- **阻抗并联**：$Z_{\text{eq}} = \dfrac{1}{1/Z_1 + 1/Z_2 + \dots + 1/Z_n}$（即 $Y_{\text{eq}} = Y_1 + Y_2 + \dots + Y_n$）

![](<../_assets/circuit-analysis-design/L16_impedances_series.png>)

![](<../_assets/circuit-analysis-design/L16_impedances_parallel.png>)

---

### 4. 相量法电路分析典型例题

在相量域中，KCL、KVL、分压/分流、节点法、网孔法、电源变换、戴维宁/诺顿定理均**完全适用**（只需将实电阻替换为复阻抗）。

##### 例题 EXAMPLE 9.9（绘制相量域等效电路）
> **题目**：将图左时域交流电路（$f = 60\text{ Hz},\; \omega = 120\pi\text{ rad/s}$）转换为相量域电路。

![](<../_assets/circuit-analysis-design/L16_ex9_9_phasor_transform.png>)

**解**：
- 电源：$\mathbf{V}_s = 150\angle 60^\circ\text{ V}$；电阻：$Z_{R1} = 55\text{ }\Omega,\; Z_{R2} = 105\text{ }\Omega$；
- 电感：$Z_{L1} = j\omega L_1 = j24.5044\text{ }\Omega$，$Z_{L2} = j\omega L_2 = j79.1681\text{ }\Omega$；
- 电容：$Z_{C1} = \dfrac{1}{j\omega C_1} = -j75.7881\text{ }\Omega$，$Z_{C2} = \dfrac{1}{j\omega C_2} = -j106.1033\text{ }\Omega$。

##### 例题 EXAMPLE 9.10（串联 RL 相量求解）
> **题目**：画出相量域电路，求 $\mathbf{I}, \mathbf{V}_w, \mathbf{V}_o$ 及对应时域表达式 $i(t), v_w(t), v_o(t)$。

![](<../_assets/circuit-analysis-design/L16_ex9_10_circuit.png>)

**解**：
- $\omega = 120\pi\text{ rad/s}$：$Z_{L1} = j11.3097\text{ }\Omega$，$Z_{L2} = j131.9469\text{ }\Omega$。
- 总阻抗：$Z = 50 + j11.3097 + 100 + j131.9469 = 150 + j143.2566 = 207.4186\angle 43.6827^\circ\text{ }\Omega$。
- 相量解：
  - $\mathbf{I} = \dfrac{200\angle 0^\circ}{Z} = 0.9642\angle(-43.6827^\circ)\text{ A}$
  - $\mathbf{V}_w = \mathbf{I}(50 + j11.3097) = 49.4297\angle(-30.9372^\circ)\text{ V}$
  - $\mathbf{V}_o = \mathbf{I}(100 + j131.9469) = 159.6382\angle 9.1595^\circ\text{ V}$
- 转回时域：
  $$i(t) = 0.9642\cos(2\pi\cdot 60t - 43.6827^\circ)\text{ A}$$
  $$v_w(t) = 49.4297\cos(2\pi\cdot 60t - 30.9372^\circ)\text{ V}, \quad v_o(t) = 159.6382\cos(2\pi\cdot 60t + 9.1595^\circ)\text{ V}$$

##### 例题 EXAMPLE 9.11（并联支路相量电流）
> **题目**：求图所示相量电路中的 $\mathbf{I}_1, \mathbf{I}_2, \mathbf{I}$。

![](<../_assets/circuit-analysis-design/L16_ex9_11_circuit.png>)

**解**：
- $Z_1 = 125 + j180 = 219.1461\angle 55.2222^\circ\text{ }\Omega$，$Z_2 = 200 - j260 = 328.0244\angle(-52.4314^\circ)\text{ }\Omega$。
- $\mathbf{I}_1 = \dfrac{550\angle 120^\circ}{Z_1} = 2.5097\angle 64.7778^\circ = 1.0695 + j2.2705\text{ A}$
- $\mathbf{I}_2 = \dfrac{550\angle 120^\circ}{Z_2} = 1.6767\angle 172.4314^\circ = -1.6621 + j0.2208\text{ A}$
- $\mathbf{I} = \mathbf{I}_1 + \mathbf{I}_2 = -0.5926 + j2.4913 = 2.5608\angle 103.3806^\circ\text{ A}$。

##### 例题 EXAMPLE 9.12（串联 RLC 回路相量 KVL）
> **题目**：求图所示相量电路中的 $\mathbf{I}$ 及各元件电压降 $\mathbf{V}_1 \sim \mathbf{V}_5$。

![](<../_assets/circuit-analysis-design/L16_ex9_12_circuit.png>)

**解**：
- 总阻抗 $Z = 5 + j6 - j3 + 10 + j5 = 15 + j8 = 17\angle 28.0725^\circ\text{ }\Omega$。
- $\mathbf{I} = \dfrac{50\angle(-120^\circ)}{17\angle 28.0725^\circ} = 2.9412\angle(-148.0725^\circ) = -2.4962 - j1.5554\text{ A}$。
- 各元件电压降：
  - $\mathbf{V}_1 = 5\mathbf{I} = 14.7059\angle(-148.0725^\circ)\text{ V}$，$\mathbf{V}_2 = j6\mathbf{I} = 17.6471\angle(-58.0725^\circ)\text{ V}$
  - $\mathbf{V}_3 = -j3\mathbf{I} = 8.8235\angle 121.9275^\circ\text{ V}$，$\mathbf{V}_4 = 10\mathbf{I} = 29.4118\angle(-148.0725^\circ)\text{ V}$，$\mathbf{V}_5 = j5\mathbf{I} = 14.7059\angle(-58.0725^\circ)\text{ V}$。

##### 例题 EXAMPLE 9.13（多节点混联交流网络）
> **题目**：求图所示电路中的节点电压 $v_a(t)$ 与 $v_b(t)$。

![](<../_assets/circuit-analysis-design/L16_ex9_13_circuit.png>)

**解**：先转换为相量域电路（$\omega = 120\pi\text{ rad/s}$，见图右），再从右向左化简复阻抗：
- $Z_a = Z_{C2} \parallel (R_4 + Z_{L2}) = (-j88.4194) \parallel (80 + j37.7) = 69.7059 - j44.2256\text{ }\Omega$
- $Z_b = (R_2 + Z_{L1}) \parallel (R_3 + Z_a) = (150 + j26.3894) \parallel (129.7059 - j44.2256) = 74.1614 - j6.7508\text{ }\Omega$
- $Z_t = R_1 + Z_{C1} + Z_b = 104.1614 - j112.8540\text{ }\Omega$
- $\mathbf{I} = \dfrac{200\angle 0^\circ}{Z_t} = 0.8833 + j0.9570\text{ A}$
- $\mathbf{V}_b = Z_b \mathbf{I} = 96.9786\angle 42.0926^\circ\text{ V}$，$\mathbf{I}_{R3} = \dfrac{\mathbf{V}_b}{R_3 + Z_a} = 0.3439 + j0.6185\text{ A}$，$\mathbf{V}_a = Z_a \mathbf{I}_{R3} = 58.4199\angle 28.5269^\circ\text{ V}$
- 转回时域：
  $$v_a(t) = 58.4199\cos(2\pi\cdot 60t + 28.5269^\circ)\text{ V}, \qquad v_b(t) = 96.9786\cos(2\pi\cdot 60t + 42.0926^\circ)\text{ V}$$

---

## Circuit Analysis and Design — Lecture 17: RC and RL Filter Circuits

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：频率响应与传递函数 $H(\omega)$、理想与实际滤波器分类及关键参数、一阶无源 RC/CR/LR/RL 滤波器、运放有源低通滤波器、时间常数 $\tau$ 与 3-dB 截止频率 $\omega_c$ 的内在联系

---

### 1. 频率响应、传递函数与滤波器基础

#### 1.1 传递函数（Transfer Function）
传递函数定义为频域输出与输入相量之比：
$$H(\omega) = \frac{Y(\omega)}{X(\omega)} = |H(\omega)|\angle H(\omega)$$
- **幅频响应（Magnitude Response / Gain）**：$|H(\omega)|$，常用分贝表示：$20\log_{10}|H(\omega)|\text{ (dB)}$。
- **相频响应（Phase Response）**：$\angle H(\omega)$。

#### 1.2 四类基本滤波器与实际滤波器指标
- **低通（LPF）**：通低频、阻高频；**高通（HPF）**：通高频、阻低频；**带通（BPF）**：仅通过 $\omega_{c1} \sim \omega_{c2}$ 频段；**带阻（BSF）**：抑制 $\omega_{c1} \sim \omega_{c2}$ 频段。
- **理想 vs. 实际滤波器**：理想滤波器通带增益恒为 $1$、阻带恒为 $0$、过渡陡峭；实际滤波器存在**过渡带（Transition Region）**、有限**滚降斜率（Roll-off）**以及可能的通带/阻带**纹波（Ripple）**。
- **无源 vs. 有源滤波器**：无源滤波器由 $R, L, C$ 构成，无需供电但无功率增益；有源滤波器含运放等有源器件，可提供增益与缓冲隔离，需外部供电。

![](<../_assets/circuit-analysis-design/L17_ideal_vs_practical_filters.png>)

![](<../_assets/circuit-analysis-design/L17_filter_parameters.png>)

---

### 2. 一阶无源 RC 与 RL 滤波器（First-Order Filters）

#### 2.1 RC 低通滤波器（输出取自电容 $C$）

![](<../_assets/circuit-analysis-design/L17_rc_lpf_circuit.png>)

由分压定律得传递函数、幅频与相频响应：
$$H(\omega) = \frac{\frac{1}{j\omega C}}{R + \frac{1}{j\omega C}} = \frac{\frac{1}{RC}}{j\omega + \frac{1}{RC}}, \qquad |H(\omega)| = \frac{\frac{1}{RC}}{\sqrt{\omega^2 + \left(\frac{1}{RC}\right)^2}}, \qquad \angle H(\omega) = -\tan^{-1}(\omega RC)$$
- **极值行为**：$\omega = 0$ 时电容开路，$|H(0)| = 1,\; \angle H = 0^\circ$；$\omega \to \infty$ 时电容短路，$|H(\infty)| = 0,\; \angle H = -90^\circ$。
- **3-dB 截止频率**：$\omega_c = \dfrac{1}{RC}$（$f_c = \dfrac{1}{2\pi RC}$），此时 $|H(\omega_c)| = \dfrac{1}{\sqrt{2}} \approx 0.7071$（$20\log_{10}(1/\sqrt{2}) = -3.01\text{ dB}$），$\angle H(\omega_c) = -45^\circ$。

![](<../_assets/circuit-analysis-design/L17_rc_lpf_low_high_freq.png>)

![](<../_assets/circuit-analysis-design/L17_rc_lpf_response.png>)

#### 2.2 CR 高通滤波器（输出取自电阻 $R$）

![](<../_assets/circuit-analysis-design/L17_cr_hpf_circuit.png>)

$$H(\omega) = \frac{R}{R + \frac{1}{j\omega C}} = \frac{j\omega}{j\omega + \frac{1}{RC}}, \qquad |H(\omega)| = \frac{\omega}{\sqrt{\omega^2 + \left(\frac{1}{RC}\right)^2}}, \qquad \angle H(\omega) = \frac{\pi}{2} - \tan^{-1}(\omega RC)$$
- $\omega = 0$ 时电容开路，$V_o = 0$；$\omega \to \infty$ 时电容短路，$V_o = V_{\text{in}}$；3-dB 截止频率仍为 $\omega_c = \dfrac{1}{RC}$（此时 $\angle H(\omega_c) = +45^\circ$）。

![](<../_assets/circuit-analysis-design/L17_cr_hpf_low_high_freq.png>)

![](<../_assets/circuit-analysis-design/L17_cr_hpf_response.png>)

#### 2.3 LR 低通与 RL 高通滤波器
- **LR 低通滤波器（输出取自电阻 $R$）**：$\omega_c = \dfrac{R}{L}$
  $$H(\omega) = \frac{R}{R + j\omega L} = \frac{\frac{R}{L}}{j\omega + \frac{R}{L}}, \qquad |H(\omega)| = \frac{\frac{R}{L}}{\sqrt{\omega^2 + \left(\frac{R}{L}\right)^2}}, \qquad \angle H(\omega) = -\tan^{-1}\left(\frac{\omega L}{R}\right)$$

![](<../_assets/circuit-analysis-design/L17_lr_lpf_circuit.png>)

- **RL 高通滤波器（输出取自电感 $L$）**：$\omega_c = \dfrac{R}{L}$
  $$H(\omega) = \frac{j\omega L}{R + j\omega L} = \frac{j\omega}{j\omega + \frac{R}{L}}, \qquad |H(\omega)| = \frac{\omega}{\sqrt{\omega^2 + \left(\frac{R}{L}\right)^2}}, \qquad \angle H(\omega) = \frac{\pi}{2} - \tan^{-1}\left(\frac{\omega L}{R}\right)$$

![](<../_assets/circuit-analysis-design/L17_rl_hpf_circuit.png>)

---

### 3. 有源低通滤波器示例（Lab 3 Fig. 3-7）

![](<../_assets/circuit-analysis-design/L17_active_lpf_opamp.png>)

利用理想运放虚地（$V_1 = 0$）对节点 1 列 KCL：
$$\frac{0 - V_{\text{in}}(\omega)}{R_1} + \frac{0 - V_o(\omega)}{R_2} + \frac{0 - V_o(\omega)}{\frac{1}{j\omega C}} = 0 \implies H(\omega) = \frac{V_o(\omega)}{V_{\text{in}}(\omega)} = -\frac{R_2}{R_1}\cdot\frac{\frac{1}{R_2 C}}{j\omega + \frac{1}{R_2 C}}$$
- 结论：这是一个**反相有源低通滤波器**，直流增益为 $-R_2/R_1$，3-dB 截止频率为 $\omega_c = \dfrac{1}{R_2 C}$。

---

### 4. 时域时间常数 $\tau$ 与频域 3-dB 截止频率 $\omega_c$ 的联系

对于一阶 RC/CR（$\tau = RC,\; \omega_c = 1/RC$）与 RL/LR（$\tau = L/R,\; \omega_c = R/L$），恒有：
$$\omega_c = \frac{1}{\tau}$$

| 变化趋势 | 时域（时间常数 $\tau$） | 频域（截止频率 $\omega_c$） | 物理直觉（方波响应） |
| :--- | :--- | :--- | :--- |
| **$\tau$ 较大** | 充放电/瞬态响应**更慢** | 截止频率 $\omega_c$ **更低** | 高频输入切换太快，电容来不及充到峰值，输出幅值被衰减 |
| **$\tau$ 较小** | 充放电/瞬态响应**更快** | 截止频率 $\omega_c$ **更高** | 电容能迅速跟上更高频率的输入变化，通带更宽 |

![](<../_assets/circuit-analysis-design/L17_tau_vs_cutoff_squarewave.png>)

---

## Circuit Analysis and Design — Lecture 18: RLC Filter Circuits

> **课程信息**：Glasgow College, UESTC | Academic Year 2026/2027 – Semester 1  
> **主题**：二阶 RLC 滤波器（串联 4 种 + 并联 4 种组态）、串并联谐振物理本质、3-dB 带宽与品质因数 $Q$、时域阻尼系数 $\alpha$ 与频域带宽的统一关系

---

### 1. 二阶滤波器的概念与谐振（Resonance）

- 滤波器的**阶数（Order）**等于描述该电路的微分方程阶数；每个独立储能元件（$C$ 或 $L$）贡献 1 阶，故 RLC 电路构成**二阶滤波器**（过渡带滚降更陡峭，且可实现带通 BPF 与带阻 BSF）。
- **谐振频率（Resonant Frequency）**：电感与电容电抗大小相等、相互抵消时的角频率：
  $$\omega_0 = \frac{1}{\sqrt{LC}}$$
  - **串联 LC 谐振**：$j\omega_0 L + \dfrac{1}{j\omega_0 C} = 0$，串联 LC 组合等效为**短路**（总阻抗纯阻性 $Z = R$）；
  - **并联 LC 谐振**：$j\omega_0 C + \dfrac{1}{j\omega_0 L} = 0$，并联 LC 支路电流等大反向抵消，并联 LC 组合等效为**开路**。

![](<../_assets/circuit-analysis-design/L18_series_resonance_phasor.png>)

![](<../_assets/circuit-analysis-design/L18_parallel_resonance_phasor.png>)

---

### 2. 串联 RLC 滤波器（4 种组态）

#### 2.1 Series RLC — 低通滤波器（LPF，输出取自 $C$）
$$H(\omega) = \frac{\frac{1}{LC}}{-\omega^2 + \frac{R}{L}j\omega + \frac{1}{LC}}, \quad |H(\omega)| = \frac{\frac{1}{LC}}{\sqrt{\left(\frac{1}{LC} - \omega^2\right)^2 + \left(\frac{R}{L}\omega\right)^2}}, \quad \angle H(\omega) = -\tan^{-1}\!\left(\frac{\frac{R}{L}\omega}{\frac{1}{LC} - \omega^2}\right)$$
- 欠阻尼二阶低通滤波器在谐振频率附近会出现**谐振峰（Resonant Peak）**（如 $R=2\text{ k}\Omega, L=50\text{ mH}, C=5\text{ nF}$ 时 $\omega_0 = 63245.55\text{ rad/s}$，$\omega_{\text{peak}} \approx 56568.5\text{ rad/s}$）。

![](<../_assets/circuit-analysis-design/L18_series_rlc_lpf_circuit.png>)

![](<../_assets/circuit-analysis-design/L18_series_rlc_lpf_response.png>)

#### 2.2 Series RCL — 高通滤波器（HPF，输出取自 $L$）
$$H(\omega) = \frac{-\omega^2}{-\omega^2 + \frac{R}{L}j\omega + \frac{1}{LC}}, \quad |H(\omega)| = \frac{\omega^2}{\sqrt{\left(\frac{1}{LC} - \omega^2\right)^2 + \left(\frac{R}{L}\omega\right)^2}}, \quad \angle H(\omega) = \pi - \tan^{-1}\!\left(\frac{\frac{R}{L}\omega}{\frac{1}{LC} - \omega^2}\right)$$

![](<../_assets/circuit-analysis-design/L18_series_rcl_hpf_circuit.png>)

![](<../_assets/circuit-analysis-design/L18_series_rcl_hpf_response.png>)

#### 2.3 Series LCR — 带通滤波器（BPF，输出取自 $R$）
$$H(\omega) = \frac{\frac{R}{L}j\omega}{-\omega^2 + \frac{R}{L}j\omega + \frac{1}{LC}}, \quad |H(\omega)| = \frac{\frac{R}{L}\omega}{\sqrt{\left(\frac{1}{LC} - \omega^2\right)^2 + \left(\frac{R}{L}\omega\right)^2}}, \quad \angle H(\omega) = \frac{\pi}{2} - \tan^{-1}\!\left(\frac{\frac{R}{L}\omega}{\frac{1}{LC} - \omega^2}\right)$$

![](<../_assets/circuit-analysis-design/L18_series_lcr_bpf_circuit.png>)

![](<../_assets/circuit-analysis-design/L18_series_lcr_bpf_response.png>)

- **核心指标**：
  - 峰值增益在 $\omega = \omega_0 = \dfrac{1}{\sqrt{LC}}$ 处精确达到 $1$，且 $\omega_0 = \sqrt{\omega_1 \omega_2}$（上下截止频率的**几何平均**）；
  - 下、上 3-dB 截止频率：$\omega_{1,2} = \mp\dfrac{R}{2L} + \dfrac{R}{2L}\sqrt{\dfrac{4L}{R^2 C} + 1} = \mp\dfrac{\omega_0}{2Q} + \dfrac{\omega_0}{2Q}\sqrt{4Q^2 + 1}$；
  - **3-dB 带宽**：$\omega_{3\text{dB}} = \omega_2 - \omega_1 = \dfrac{R}{L}$；
  - **品质因数（Quality Factor）**：$Q = \dfrac{\omega_0}{\omega_{3\text{dB}}} = \dfrac{\omega_0 L}{R} = \dfrac{1}{R}\sqrt{\dfrac{L}{C}}$（$Q$ 越大，通带越窄、选择性越尖锐）；
  - **高 $Q$ 近似（$Q \gg 1$）**：$\omega_1 \approx \omega_0 - \dfrac{\omega_{3\text{dB}}}{2}$，$\omega_2 \approx \omega_0 + \dfrac{\omega_{3\text{dB}}}{2}$。

![](<../_assets/circuit-analysis-design/L18_series_lcr_q_factor.png>)

#### 2.4 Series RCL — 带阻滤波器（BSF，输出取自串联 $C+L$）
$$H(\omega) = \frac{-\omega^2 + \frac{1}{LC}}{-\omega^2 + \frac{R}{L}j\omega + \frac{1}{LC}}, \quad |H(\omega)| = \frac{\left|-\omega^2 + \frac{1}{LC}\right|}{\sqrt{\left(\frac{1}{LC} - \omega^2\right)^2 + \left(\frac{R}{L}\omega\right)^2}}$$
- 在 $\omega = \omega_0$ 处串联 LC 短路，$|H(\omega_0)| = 0$，相位在 $\omega_0$ 处由 $-90^\circ$ 跃变至 $+90^\circ$。

![](<../_assets/circuit-analysis-design/L18_series_rcl_bsf_circuit.png>)

![](<../_assets/circuit-analysis-design/L18_series_rcl_bsf_response.png>)

---

### 3. 并联 RLC 滤波器（4 种组态）

#### 3.1 Parallel LRC — 低通滤波器（LPF，输入串 $L$，输出取自 $R \parallel C$）
对节点 1 列 KCL 得：
$$H(\omega) = \frac{\frac{1}{LC}}{-\omega^2 + \frac{1}{RC}j\omega + \frac{1}{LC}}, \qquad |H(\omega)| = \frac{\frac{1}{LC}}{\sqrt{\left(\omega^2 - \frac{1}{LC}\right)^2 + \left(\frac{\omega}{RC}\right)^2}}$$

![](<../_assets/circuit-analysis-design/L18_parallel_lrc_lpf_circuit.png>)

![](<../_assets/circuit-analysis-design/L18_parallel_lrc_lpf_response.png>)

#### 3.2 Parallel CRL — 高通滤波器（HPF，输入串 $C$，输出取自 $R \parallel L$）
$$H(\omega) = \frac{-\omega^2}{-\omega^2 + \frac{1}{RC}j\omega + \frac{1}{LC}}, \qquad |H(\omega)| = \frac{\omega^2}{\sqrt{\left(\omega^2 - \frac{1}{LC}\right)^2 + \left(\frac{\omega}{RC}\right)^2}}$$

![](<../_assets/circuit-analysis-design/L18_parallel_crl_hpf_circuit.png>)

![](<../_assets/circuit-analysis-design/L18_parallel_crl_hpf_response.png>)

#### 3.3 Parallel RCL — 带通滤波器（BPF，输入串 $R$，输出取自 $C \parallel L$）
$$H(\omega) = \frac{\frac{1}{RC}j\omega}{-\omega^2 + \frac{1}{RC}j\omega + \frac{1}{LC}}, \qquad \omega_{3\text{dB}} = \omega_2 - \omega_1 = \frac{1}{RC}, \qquad Q = \frac{\omega_0}{\omega_{3\text{dB}}} = RC\omega_0 = R\sqrt{\frac{C}{L}}$$
- 上下 3-dB 截止频率：$\omega_{1,2} = \mp\dfrac{1}{2RC} + \dfrac{1}{2RC}\sqrt{\dfrac{4R^2 C}{L} + 1}$，且 $\sqrt{\omega_1\omega_2} = \omega_0$。

![](<../_assets/circuit-analysis-design/L18_parallel_rcl_bpf_circuit.png>)

![](<../_assets/circuit-analysis-design/L18_parallel_rcl_bpf_response.png>)

#### 3.4 Parallel LCR — 带阻滤波器（BSF，输入串 $L \parallel C$，输出取自 $R$）
$$H(\omega) = \frac{-\omega^2 + \frac{1}{LC}}{-\omega^2 + \frac{1}{RC}j\omega + \frac{1}{LC}}$$
- 在 $\omega = \omega_0$ 处并联 LC 开路，输出 $V_o(\omega_0) = 0$。

![](<../_assets/circuit-analysis-design/L18_parallel_lcr_bsf_circuit.png>)

![](<../_assets/circuit-analysis-design/L18_parallel_lcr_bsf_response.png>)

---

### 4. RLC 滤波器典型例题

##### 例题 Example 1（一般 RLC 传递函数与类型判断）
> **题目**：求图所示电路的传递函数 $H(\omega) = V_o / V_{\text{in}}$，并判断其滤波器类型。

![](<../_assets/circuit-analysis-design/L18_ex1_circuit.png>)

**解**：
1. 节点 $b$ KCL：$\dfrac{V_o - V_a}{j\omega \cdot 1} + \dfrac{V_o}{1} = 0 \implies V_a = (1 + j\omega)V_o$。
2. 节点 $a$ KCL：$\dfrac{V_a - V_{\text{in}}}{1} + j\omega(0.2)V_a + \dfrac{V_a - V_o}{j\omega} = 0$。
3. 代入 $V_a = (1 + j\omega)V_o$ 化简：
   $$V_{\text{in}} = \left(1 + j0.2\omega\right)(1 + j\omega)V_o + V_o = \left(2 + j1.2\omega - 0.2\omega^2\right)V_o \implies H(\omega) = \frac{V_o}{V_{\text{in}}} = \frac{5}{-\omega^2 + 6j\omega + 10}$$
4. 极值检验：$\omega = 0$ 时 $H(0) = 0.5$；$\omega \to \infty$ 时 $H(\infty) = 0$，故为**低通滤波器（LPF）**。

##### 例题 Example 2（串联 LCR 带通滤波器参数计算与 $Q$ 倍增设计）
> **题目**：串联 LCR 带通滤波器中，$R = 5\text{ }\Omega$，$L = 20\text{ mH}$，$C = 0.5\text{ }\mu\text{F}$。  
> (1) 求 $\omega_0, Q, \omega_{3\text{dB}}, \omega_1, \omega_2$；  
> (2) 在保持 $\omega_0$ 和 $R$ 不变的前提下，能否通过改变 $L$ 和/或 $C$ 使 $Q$ 值翻倍？

**解**：
1. **参数计算**：
   - $\omega_0 = \dfrac{1}{\sqrt{LC}} = \dfrac{1}{\sqrt{20\times 10^{-3} \times 0.5\times 10^{-6}}} = 10^4\text{ rad/s}$
   - $\omega_{3\text{dB}} = \dfrac{R}{L} = \dfrac{5}{0.02} = 250\text{ rad/s}$，$Q = \dfrac{\omega_0}{\omega_{3\text{dB}}} = \dfrac{10^4}{250} = 40$
   - 因 $Q = 40 \gg 1$，可用精确式或高 $Q$ 近似式得：
     $$\omega_1 \approx \omega_0 - \frac{\omega_{3\text{dB}}}{2} = 9875\text{ rad/s}, \qquad \omega_2 \approx \omega_0 + \frac{\omega_{3\text{dB}}}{2} = 10125\text{ rad/s}$$
2. **$Q$ 值翻倍设计**：可以。由 $Q = \dfrac{\omega_0 L}{R}$ 且 $\omega_0 = \dfrac{1}{\sqrt{LC}}$，要使 $Q$ 翻倍至 $80$ 同时保持 $\omega_0, R$ 不变，需将 **$L$ 翻倍至 $40\text{ mH}$**，同时将 **$C$ 减半至 $0.25\text{ }\mu\text{F}$**（乘积 $LC$ 不变）。

---

### 5. 时域阻尼与频域带宽的统一关系（Time Domain vs. Frequency Domain）

无论是串联还是并联 RLC 电路，其频域 3-dB 带宽与时域阻尼系数 $\alpha$、阻尼比 $\zeta$ 及品质因数 $Q$ 存在精确的对偶关系：
$$\omega_{3\text{dB}} = 2\alpha, \qquad Q = \frac{\omega_0}{\omega_{3\text{dB}}} = \frac{\omega_0}{2\alpha} = \frac{1}{2\zeta}$$
- **物理结论**：阻尼越强（$\zeta$ 越大）$\implies$ 时域振荡衰减越快 $\implies$ 频域带宽越宽、品质因数 $Q$ 越低；反之，时域振荡持续越久，频域频谱越窄、选择性越强。

![](<../_assets/circuit-analysis-design/L18_damping_time_vs_freq.png>)

| 对比维度 | 一阶 RC / RL 电路 | 二阶 RLC 带通滤波器 |
| :--- | :---: | :---: |
| **时域核心参数** | 时间常数 $\tau$ | 阻尼系数 $\alpha$ |
| **自然响应包络** | $e^{-\frac{1}{\tau}t}$ | $e^{-\alpha t}$ |
| **频域核心参数** | 3-dB 截止频率 $\omega_c$ | 3-dB 带宽 $\omega_{3\text{dB}}$ |
| **时频定量关系** | $\omega_c = \dfrac{1}{\tau}$ | $\omega_{3\text{dB}} = 2\alpha$ |
