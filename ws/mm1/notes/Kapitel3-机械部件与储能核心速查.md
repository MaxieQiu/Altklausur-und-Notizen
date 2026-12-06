# MM1 专属规则与第 3 章闭卷核心速查

更新日期：2026-12-06

---

## 一、MM1 专属考试与学习规则

1. **考场规则（闭卷无公式表）**：
   - MM1 笔试（120 分钟，120 分，40% = 48 分及格）**不允许携带任何自制或官方公式表**（仅允许自带不可编程计算器）。
   - **计算题结果必须写明单位**，计算过程必须可追溯（2018 官方卷首明确扣分点）。
2. **闭卷记忆策略（替代公式表）**：
   - 不维护考场用公式表，改为按章维护**极简闭卷“根公式”速查卡**——只记最少、可用物理直觉互推的核心式（如功守恒 $F_2 x_2 = \eta T_1 \varphi_1$、储能积分平方差家族 $\frac{1}{2}X(y_2^2-y_1^2)$）。
3. **本课高频考场德语得分句**：
   - 运动保真：`Ja, das Getriebe ist bewegungstreu, da es formschlüssig ist (kein Schlupf).`
   - 不保真：`Nein, das Getriebe ist nicht bewegungstreu, da es reibkraftschlüssig ist (Dehnschlupf tritt auf).`
   - 形状啮合离合器：`drehstarr → Einschaltstöße / Bruchgefahr, nur bei Synchrondrehzahl schaltbar.`
4. **遗留待办与缺口边界**：
   - 第 3 章 3.2 中的 **X/O 轴承布置详细受力对比** 尚未细讲；
   - 第 2 章旧缺项（二阶方程根型、Lagrange、矩阵特征值）与 `HU2`（停 2.3(c)）保留；
   - 第 4 章 `Aktorik`（232 页，30/120 分）已归档待开讲。

---

## 二、第 3 章闭卷根公式速查（占 30/120 分）

### 1. 传动比、滑差与自由度（S. 43–54）
- 传动比：$i = \frac{\omega_{an}}{\omega_{ab}} = \frac{n_{an}}{n_{ab}} = \frac{r_{ab}}{r_{an}} = \frac{z_{ab}}{z_{an}}$；$i>1$ 减速（`ins Langsame`），$i<1$ 增速（`ins Schnelle`，大轮带小轮）。
- 滑差（仅摩擦贴合）：$s = \frac{v_{an} - v_{ab}}{v_{an}} > 0 \implies i = \frac{r_2}{r_1}\cdot\frac{1}{1-s} > \frac{r_2}{r_1}$。
- 平面自由度：
  $$f = 3n - 2m - 1i$$
  - $n$：可动构件数（**不含斜线机架**）；
  - $m$：1-FG 运动副总数 = **所有铰链圆圈（含固定底座圆圈）+ 所有滑套/气缸伸缩口（上下两块导轨合算 1 个）**；
  - $i$：2-FG 运动副数（齿轮啮合、凸轮点接触）。
  - **自检公式（$i=0, f=1$）**：$m = \frac{3n-1}{2}$（黄金组合：$n=3 \Rightarrow m=4$；$n=5 \Rightarrow m=7$）。

### 2. 轮系与包络传动（S. 55–101）
- 串联多级：$i_{ges} = \prod i_k$，$\eta_{ges} = \prod \eta_k$，$T_2 = \eta \cdot i \cdot T_1$，箱体反力矩 $T_G = T_1 + T_2 = (1 + \eta i)T_1$。
- 模数：$m = d/z$。齿轮齿条：$x_2 = r_1 \varphi_1$，$F_2 = \eta \frac{T_1}{r_1}$。
- 斜齿受力（令 $\beta=0$ 即直齿）：$F_t = \frac{T}{r}$，$F_N = \frac{F_t}{\cos\alpha\cos\beta}$，$F_R = F_t\frac{\tan\alpha}{\cos\beta}$，$F_a = F_t\tan\beta$，$M_B = F_a r$。
- 链传动多边形效应（`Polygoneffekt`）：$\delta = \frac{v_{k,\max}-v_{k,\min}}{v_{k,\max}} = 1 - \cos\alpha$ $\Rightarrow$ 纵横向振动、限速。
- 摩擦带 Eytelwein：$\frac{S_1}{S_2} \le e^{\mu\alpha} = m$（$\alpha$ 用弧度），$F_{u,\max} = S_1\frac{m-1}{m}$，$T \le F_{u,\max} r$。
- 紧松边与张紧轮：主动轮“拉进”侧 = `Lasttrum`（$S_1$），“送出”侧 = `Leertrum`（$S_2$）；**`Spannrolle` 永远装在 `Leertrum` 且向内压**（增大包角 $\alpha$）。

### 3. 螺旋传动 `Schraubgetriebe`（S. 105–111）
- 几何：$\tan\alpha = \frac{p}{\pi d} = \frac{p}{2\pi r}$；无导程万能功守恒式：$F_2 = \eta \frac{T_1 \varphi_1}{x_2}$。
- 效率与自锁：提升 $\eta_h = \frac{\tan\alpha}{\tan(\alpha+\rho)}$；下降 $\eta_s = \frac{\tan(\alpha-\rho)}{\tan\alpha}$；**自锁判据**：$\eta_s < 0 \iff \alpha < \rho$（`Trapezgewinde` 自锁，`Kugelumlaufmutter` 自松）。

### 4. 机械离合器 `Kupplungen`（S. 132–154）
- 作用原理：`reibkraftschlüssig`（$T_K = \mu R_m F z_{\text{Reib}}$，任意转速差可接合、过载打滑保护）vs `formschlüssig`（仅同步转速接合、过载易断裂）。
- 操纵方式：`fremdbetätigt`（汽车单片干式、爪式）vs `eigenbetätigt`：
  - `Drehmoment`：`Rutschkupplung`（电钻扭力档）、`Scherbolzenkupplung`（剪切销）；
  - `Drehzahl`：`Fliehkraftkupplung`（踏板摩托）；
  - `Drehrichtung`：`Klemmrollenfreilauf`（自行车后轮空转）、`Klinkenfreilauf`。

### 5. 储能器 `Energiespeicher`（S. 155–186）
- 角色：`Hauptspeicher`（供能）vs `Zwischenspeicher`（运行中缓冲）。
- 可逆性：`Primärenergiespeicher`（不可逆，如 `Benzintank`）vs `Sekundärenergiespeicher`（可逆，如弹簧、飞轮、`Kondensator`、电感、`Akku`）。
- 能量变化 $E_{1,2}$：
  - 重力：$mg(x_2 - x_1)$（下降为负！）
  - 平方差家族：平动 $\frac{m}{2}(\dot{x}_2^2 - \dot{x}_1^2)$、转动 $\frac{\Theta}{2}(\dot{\varphi}_2^2 - \dot{\varphi}_1^2)$、弹簧 $\frac{k}{2}\bigl((x_2-x_0)^2 - (x_1-x_0)^2\bigr)$、电容 $\frac{C}{2}(U_2^2 - U_1^2)$、电感 $\frac{L}{2}(I_2^2 - I_1^2)$
  - 气动等温：$mRT\ln(p_2/p_1) = p_1 V_1 \ln(p_2/p_1)$
  - **弹簧必查坑**：若状态 1 已受重物预压，必须先求无载原长 $x_0 = x_1 + \frac{mg}{k}$！

---

## 三、本轮暴露的高频易错点（待复测清单）

1. **数 $m$（1-FG 运动副）**：别漏固定底座上的铰链圆圈，也别把上下两块导轨拆成 2 个滑套；算完立即用 $m = (3n-1)/2$ 反校。
2. **皮带 `Spannrolle`**：永远装在 `Leertrum`（松边）并向内压，不要装到 `Lasttrum`（紧边）。
3. **弹簧储能 $E_{1,2,\text{Def}}$**：题给高度 $x_1, x_2$ 不是原长起算压缩量时，必先求 $x_0 = x_1 + mg/k$，且总功 $W_{1,2} = E_{1,2,\text{Lage}} + E_{1,2,\text{Def}}$ 要带正负号相加。
4. **德语成对术语别串台**：`Primär-` / `Sekundär-`（不可逆/可逆）≠ `Haupt-` / `Zwischen-`（主供/缓冲）；`bewegungstreu` 对应 `formschlüssig`。
