# MM1 闭卷根公式速查卡：Sensorik（10/120 分）& Steuerung und Regelung（20/120 分）

更新日期：2026-12-30  
依据资料：`MM1_mL Klausur 17,18.pdf`（Aufgabe 4–5）、`mm1_17ws_aufgabenkatalog_ml.pdf`（8.4–8.5）、`Gedächtnisprotokoll MM1 SoSe26.pdf`、`mm1_19ws_protokoll.pdf`、`mm1_21ws_ol_protokoll.pdf`（注意：Kap. 5/6 本学期讲义尚未归档，后续补入后需复核增量细节）。

> **考场硬规则**：MM1 闭卷**禁带任何公式表**（仅允许不可编程计算器）；**每个数值结果必须写单位**；判别动态/稳态特性**必须写出整理后的微分方程**（否则 0 分）。

---

## 一、Sensorik（传感器，现行 10/120 分）

### 1. 特性曲线、误差与灵敏度
- **线性传感器方程**：
  $$B = B_0 + K \cdot A \quad\Longleftrightarrow\quad F = \frac{U_m - b_0}{K}$$
  - $A$：输入物理量（如力 $F$）；$B$：输出电信号（如电压 $U_m$）；$B_0 / b_0$：零点偏置（Offset）；$K$：灵敏度（`Empfindlichkeit`）。
- **灵敏度通用公式**：
  $$K = \frac{\Delta B}{\Delta A}$$
- **两种必画误差曲线**（相对正常蓝线另画新直线）：
  - **`Nullpunktfehler`（零点误差）**：整条直线**严格平行**上下平移（斜率 $K$ 绝不能变！）。
  - **`Steigungsfehler`（斜率误差）**：**纵轴起点不变**，直线变陡或变缓。
- **高频概念分类（唯一尺子：不插外接电源自己能不能发电？）**：
  - **`aktiv`（有源/主动，自己发电不用插电）**：压电（`Piezo` = 打火机陶瓷，**绝不能测恒定静力**，持续受力电荷漏光归 0，只测动态力；加 `seismische Masse` 变加速度计）、热电偶（`Thermoelement`，温差自己发电）、可变磁阻传感器（`Reluktanzsensor`，磁通变化自己感生电压）。
  - **`passiv`（无源/被动，躺平必须插电）**：应变片（`DMS`，贴纸金属丝变阻，适合测恒定静力与极微小形变）、电位计（`Potentiometer` = 滑动变阻器，比 DMS 更适合大行程/大角度）、霍尔传感器（`Hall-Sensor`，必须先外接激励电流）。
  - **`direkt` vs `indirekt`**：直接测目标物理量 vs 测关联量再换算。

### 2. 转速测量（可变磁阻 & 增量编码器）
- **频率与转速关系（防乘反根公式）**：
  $$f_{\text{Signal}} = N_Z \cdot f_{\text{Welle}} = S \cdot n_{[\text{1/s}]}, \qquad n_{\text{Welle}} = 60 \cdot f_{\text{Welle}}\;[\text{U/min}]$$
  - $N_Z$：齿轮齿数（或 $S$：编码器狭缝数）；$f_{\text{Welle}}$：轴频（$\text{Hz} = 1/\text{s}$）。信号频率永远 $\ge$ 轴频，故反求齿数/狭缝数必是 $S = f_{\text{Signal}} / f_{\text{Welle}}$。
- **关键结论（2018 A4.2.1）**：可变磁阻传感器测得的感应电压频率 $f_{U\text{ind}} \propto N_Z$，**与齿轮直径 $d$ 无关**（`unabhängig`）。
- **编码器三轨道（题库 8.4.1）**：两错位光栅 $P_2/P_3$ 频率/狭缝数相同、靠相位先后判**转向（`Drehrichtung`）**；单孔 $P_1$ 判**零位/整圈（`Nulldurchgang`）**。

### 3. A/D 转换：Nyquist-Shannon 与分辨率（5/5 考次必考！）
- **采样定理（防 `Aliasing` 混叠）**：
  $$f_A > 2 \cdot f_{\max} \quad\text{（严格大于 `>`，不能写 `=` 或 `≥`！）}$$
  - 读波形图求频率：$f = \frac{\text{完整波个数}}{\text{横轴总时间}} = \frac{1}{T}$。**必盯横轴时间刻度！**
  - 为什么不能用 $f_A = 2f$？若恰好每次采在正弦波过零点，采出恒零直线、信号完全丢失。
- **A/D 量化分辨率（由电压求物理量永远“电压 ÷ $K$”，单位消元确认！）**：
  $$\Delta U_{A/D} = \frac{U_{\max} - U_{\min}}{2^{N_{\text{Bit}}}}, \qquad \Delta F = \frac{\Delta U_{A/D}}{K} = \frac{U_{\max} - U_{\min}}{2^{N_{\text{Bit}}} \cdot K}$$
  - **高危检查动作**：看到量程写 **`±a`**（如 $\pm 10\,\text{V}$、$\pm 5\,\text{V}$、$\pm 4\,\text{V}$），总跨度立刻写成 **`2a`**（$20\,\text{V}$、$10\,\text{V}$、$8\,\text{V}$）！
- **噪声限制分辨率（题库 8.4.2）**：$\Delta x_R = \frac{z}{K}$（$z$ 为噪声电压 `Rauschspannung`）；$\Delta x_R$ 与 $\Delta x_{A/D}$ **数值更大（步长更粗）的那一个限制整体精度**。

---

## 二、Steuerung und Regelung（控制与调节，现行 20/120 分）

### 1. 标准闭环框图与基本概念
- **读图口诀**：**贴在箭头上的扁框 = 信号名**；**箭头穿入穿出的大方框 = 部件**。
  - 从左到右：`Führungsgröße w(t)` $\to$ `(+/-)` 圆圈 $\to$ `Regelabweichung e(t)=w(t)-x(t)` $\to$ `[Regelgesetz]` $\to$ `Stellgröße u(t)` $\to$ `[Regelstrecke]`（上方输入 `Störgröße z(t)`）$\to$ `Ausgangsgröße x(t)`（经下方反馈线回到 `-` 端）。
- **`Regelung` vs `Steuerung`**：
  - **`Regelung`（闭环调节）= 有输出反馈（`Rückführung der Ausgangsgröße`）**；
  - **`Steuerung`（开环控制）= 无反馈**。
- **`Führungsregelung` vs `Störgrößenregelung`**：跟踪变化的目标值 $w(t)$ vs 抵消外部扰动 $z(t)$ 保持 $x$ 恒定。

### 2. PID 控制律、稳态静差与 Ziegler-Nichols
- **闭卷通用式（必背：展开 $w(t)-x(t)$，I 项带 `∫`，D 项 `d/dt` 放括号前）**：
  $$u(t) = k_p \bigl(w(t)-x(t)\bigr) + k_i \int \bigl(w(t)-x(t)\bigr)\,\text{d}t + k_d \frac{\text{d}}{\text{d}t}\bigl(w(t)-x(t)\bigr)$$
- **Ziegler-Nichols 振荡法（题库 8.5.3 / WS19/20）**：
  - **前提系统状态**：用纯 `P-Regler` 调大增益至出现**等幅持续振荡（`Dauerschwingung` / `Stabilitätsgrenze`）**，读出 $K_{P,\text{krit}}$ 与周期 $T_{\text{krit}} = \frac{1}{f_{\text{krit}}}$。
  - **转换公式（靠 $\text{d}t$ 单位记死）**：$K_I = \frac{K_P}{T_I}\;[\text{s}^{-1}]$（积分乘 `dt` 故除 $T_I$），$K_D = K_P \cdot T_D\;[\text{s}]$（求导除 `dt` 故乘 $T_D$）。
- **稳态静差诊断**：出现 `bleibende Regelabweichung`（$x_{\text{end}} \neq w$）$\Longleftrightarrow$ 回路中 **`Kein I-Anteil`**（纯 P 靠误差撑推力，加 I 后由积分余额在 $e=0$ 时维持静态力）。
- **稳态求 $k_P$（2018 A5.2.2）**：`im eingeschwungenen Zustand` $\Rightarrow$ **所有时间导数 $\dot{x}=\ddot{x}=\dot{e}=0$**，代入执行器与运动方程联立解出 $k_P$（单位由 $u/e$ 核对，如 $\text{V/m}$）。

### 3. 微分方程“看面相”判动态/稳态特性（不写方程 0 分！）
1. **排标准队形**：所有含输出（$x$ 或 $y$）移左边，含输入（$u$）留右边；**若左边出现积分号 $\int y\,\text{d}t$，两边同时对时间求导（`Ableiten`）消掉积分号**。
2. **查表命名**：
   - **定开头字母 & `stationäres Verhalten`（稳态特性）**：
     - 左边有光杆 $y$、右边光杆 $u \Rightarrow$ **`P`**；
     - 左边有光杆 $y$、右边带一阶导 $\dot{u} \Rightarrow$ **`D`**；
     - 左边**缺**光杆 $y$（最低阶为 $\dot{y}$）、右边光杆 $u \Rightarrow$ **`I`**。
   - **定延迟阶数 `T`（`dynamisches Verhalten` 动态特性）**：
     - 有光杆输出（`P` 或 `D`）：最高 $\dot{y} \Rightarrow$ `T1`，最高 $\ddot{y} \Rightarrow$ `T2`；
     - 缺光杆输出（`I` 开头，有 1 阶被 `I` 吃掉 $\Rightarrow$ **最高阶数减 1**）：最高 $\dot{y} \Rightarrow$ 纯 **`I`**，最高 $\ddot{y} \Rightarrow$ **`IT1`**，最高 $\dddot{y} \Rightarrow$ **`IT2`**。
   - **经典换输出题（2018 A5.2.5 / WS19/20）**：弹簧质量阻尼以位置 $x$ 为输出是 **`PT2`（稳态 `P`）**；改以速度 $v=\dot{x}$ 为输出，代换后求导消积分得右边 $\dot{u} \Rightarrow$ **`DT2`（稳态 `D`）**。

### 4. PID 分量定性画图 & PD 定量折线画图（2018 A5.2.6 / 题库 8.5.2.2）
给定目标阶跃 $w(t)$ 与带超调且稳态无静差的响应 $x(t)$：
- **$e(t) = w(t) - x(t)$**：阶跃处正向垂直跳升 $\to$ 下降 $\to$ 在 $x=w$ 处穿 0 变负 $\to$ $x$ 最高峰处 $e$ 达谷底 $\to$ 趋近 $0$。
- **`D-Anteil`（$k_d\dot{e}$，$e$ 的斜率）**：阶跃处 **$+\infty$ 尖峰** $\to$ 紧接着**有限负值** $\to$ 在 $e$ 谷底处穿 0 变正 $\to$ 趋近 $0$。
- **`I-Anteil`（$k_i\int e\,\text{d}t$，$e$ 的面积/存钱罐）**：从 0 上升 $\to$ 在 **$e=0$ 过零时刻达最大值（Maximum）** $\to$ 略回落（若无超调则一直单调上升） $\to$ 稳态停在**非零恒定值 `C ≠ 0`**（提供静态保持力，单占 `0,5 P`！）。
- **PD 定量折线画图（题库 8.5.2.2）**：$u(t) = k_P e(t) + k_D \dot{e}(t)$，**每个折线拐点必算左极限 $t^-$ 与右极限 $t^+$**，画出垂直跳变线！

---

## 三、个人易错检查动作清单（2026-12-30 闭卷终测 25,5/30 P 后更新）
1. **交卷前专查所有数值单位（本次终测头号失分点）**：位移分辨率写 `mm`（别多写 `/V`）、$k_P$ 看 $u/e$ 写 `V/m`、时间常数 $T_{\text{krit}}, T_I, T_D$ 写 `s`、$K_I$ 写 `s^-1`、$K_D$ 写 `s`。
2. **手写公式规范 + 先代数字再移项**：I 项必画积分号 **`∫`**；D 项 **`d/dt`** 放括号前；线性方程 $U_m = b_0 + K\cdot F$ 含负 $b_0$ 时**先代数字再移项**防错号；写误差曲线记得用完整句子写“斜率不变、平行平移”。
3. **PD 折线画图双侧极限**：每个折角（如 $t=1, 2, 3$）都算 $t^-$ 和 $t^+$，绝不漏拐点垂直跳变。
4. **已稳固项目（终测全部满分）**：`±a → 2a` 跨度翻倍、波形数周期与 $f_A > 2f$、闭环 5 槽德语名（`Führungsgröße w(t)` / `Regelabweichung e(t)` / `Regler` / `Störgröße z(t)` / `Regelstrecke`）、`aktiv/passiv` 分类与 Piezo 不测静力、微分方程求导消积分与 `PT2/DT2/IT1` 判别、`Dauerschwingung` 与 $K_I=K_P/T_I$。
