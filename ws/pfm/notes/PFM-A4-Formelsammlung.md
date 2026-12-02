# PFM 考试合规公式集（1 张 DIN A4 双面底稿）

> **考场规则核对（WiSe 2026/27, Stand 31.08.2026）**：
> - 允许自带 **1 张 DIN A4 双面自制公式表**（手写或打印均可）+ 1 本教材或出版公式集 + 非 CAS 科学计算器 + 直尺/三角尺 + 非红/非铅不可擦拭笔。
> - **红线**：**禁止写入任何练习题解题提示或解题草图**（`keine Lösungshinweise oder -skizzen von Übungsaufgaben`），否则按作弊处理。本文件严格仅收**纯公式、常数、符号、单位与适用条件**，随讲义进度持续增量更新。
> - 当前覆盖：**Kapitel 01（1.3）+ Kapitel 02（2.1–2.8）+ Kapitel 03（3.1–3.2 截至 02.12.2026）**。

---

## 0. 常用物理常数与单位换算

- 元电荷：$e = 1.602\,176\,634 \cdot 10^{-19}\,\text{C}$
- 真空介电常数：$\varepsilon_0 \approx 8.854 \cdot 10^{-12}\,\text{F/m} = 8.854 \cdot 10^{-12}\,\text{C}^2/(\text{N}\cdot\text{m}^2)$，$\dfrac{1}{4\pi\varepsilon_0} \approx 8.988 \cdot 10^{9}\,\text{N}\cdot\text{m}^2/\text{C}^2$
- 真空磁导率：$\mu_0 = 4\pi \cdot 10^{-7}\,\text{T}\cdot\text{m/A} = 4\pi \cdot 10^{-7}\,\text{H/m} = 4\pi \cdot 10^{-7}\,\text{N/A}^2$
- 真空光速：$c_0 = \dfrac{1}{\sqrt{\varepsilon_0 \mu_0}} \approx 2.998 \cdot 10^{8}\,\text{m/s}$
- 阿伏伽德罗常数：$N_A \approx 6.022 \cdot 10^{23}\,\text{mol}^{-1}$
- 常用单位：$1\,\text{A} = 1\,\text{C/s}$；$1\,\Omega = 1\,\text{V/A}$；$1\,\text{T} = 1\,\text{N/(A}\cdot\text{m)} = 1\,\text{V}\cdot\text{s/m}^2$；$1\,\text{G (Gauß)} = 10^{-4}\,\text{T}$；$1\,\text{Wb} = 1\,\text{T}\cdot\text{m}^2 = 1\,\text{V}\cdot\text{s}$；$1\,\text{H} = 1\,\text{V}\cdot\text{s/A}$

---

## Kapitel 01：测量与误差分析（1.3）

- **算术平均与样本标准差**（$N$ 次独立重复测量 $x_i$）：
  $$\bar{x} = \frac{1}{N}\sum_{i=1}^{N} x_i, \qquad s = \sqrt{\frac{1}{N-1}\sum_{i=1}^{N}(x_i - \bar{x})^2}, \qquad s_{\bar{x}} = \frac{s}{\sqrt{N}}$$
- **加权平均**（独立测量值 $x_i$，标准不确定度 $\sigma_i$，权重 $w_i = 1/\sigma_i^2$）：
  $$\bar{x}_w = \frac{\sum_i w_i x_i}{\sum_i w_i}, \qquad \sigma_{\bar{x}_w} = \frac{1}{\sqrt{\sum_i w_i}}$$
- **误差传播**（$f(x_1,\dots,x_n)$，小误差线性化）：
  - 各量独立（高斯误差传播）：$\displaystyle \Delta f = \sqrt{\sum_{i=1}^{n}\left(\frac{\partial f}{\partial x_i}\Delta x_i\right)^2}$
  - 最大误差估计（Worst Case）：$\displaystyle \Delta f_{\max} = \sum_{i=1}^{n}\left|\frac{\partial f}{\partial x_i}\right|\Delta x_i$

---

## Kapitel 02：电磁场（2.1–2.8）

### 2.1–2.3 静电学、电势与电容器
- **库仑力与电场强度**：
  $$\vec{F}_{12} = \frac{1}{4\pi\varepsilon_0}\frac{q_1 q_2}{r^2}\vec{e}_{12}, \qquad \vec{E} = \frac{\vec{F}}{q}, \qquad |\vec{E}_{\text{Punkt}}| = \frac{1}{4\pi\varepsilon_0}\frac{|Q|}{r^2}$$
- **电通量与高斯定律**（闭合面 $\partial V$ 内总电荷 $Q_{\text{innen}}$）：
  $$\Psi_e = \int_A \vec{E}\cdot d\vec{A}, \qquad \oint_{\partial V}\vec{E}\cdot d\vec{A} = \frac{Q_{\text{innen}}}{\varepsilon_0}$$
  - 无限大均匀带电平面（面电荷密度 $\sigma_Q = Q/A$）：$E = \dfrac{\sigma_Q}{2\varepsilon_0}$
- **电势、电压与电势能**：
  $$E_{\text{pot}} = q\,\varphi, \qquad U_{AB} = \varphi_A - \varphi_B = \int_A^B \vec{E}\cdot d\vec{s}, \qquad \vec{E} = -\vec{\nabla}\varphi, \qquad \varphi_{\text{Punkt}}(r) = \frac{1}{4\pi\varepsilon_0}\frac{Q}{r}$$
  - 匀强场中沿场方向距离 $d$：$U = E \cdot d$
- **电容与平行板电容器**（板面积 $A$、板距 $d$、介质 $\varepsilon_r$）：
  $$C = \frac{Q}{U}, \qquad C_{\text{Platte}} = \varepsilon_0 \varepsilon_r \frac{A}{d}, \qquad E_{\text{Platte}} = \frac{Q}{\varepsilon_0 \varepsilon_r A} = \frac{U}{d}$$
  - 串联：$\dfrac{1}{C_{\text{ges}}} = \sum_i \dfrac{1}{C_i}$；并联：$C_{\text{ges}} = \sum_i C_i$
- **电场储能、能量密度与极板引力**：
  $$E_{\text{el}} = \frac{1}{2} C U^2 = \frac{1}{2} Q U = \frac{1}{2}\frac{Q^2}{C}, \qquad \varepsilon_{\text{el}} = \frac{1}{2}\varepsilon_0 |\vec{E}|^2 \;\;(\text{真空}), \qquad F_{\text{Platte}} = \frac{1}{2} Q E$$
- **RC 电路电容放电**（时间常数 $\tau = R C$，初始电压 $U_0$、初始电流 $I_0 = U_0/R$）：
  $$U(t) = U_0\,e^{-\frac{t}{RC}}, \qquad I(t) = I_0\,e^{-\frac{t}{RC}}$$

### 2.4 电介质（Materie im elektrischen Feld）
- **电偶极子**（偶极矩 $\vec{p} = q\vec{d}$）：$\vec{M} = \vec{p}\times\vec{E}$，$E_{\text{pot}} = -\vec{p}\cdot\vec{E}$
- **极化与电位移**（线性各向同性介质）：
  $$\vec{D} = \varepsilon_0 \vec{E} + \vec{P} = \varepsilon_0 \varepsilon_r \vec{E}, \qquad \vec{P} = \varepsilon_0 \chi_e \vec{E}, \qquad \varepsilon_r = 1 + \chi_e$$

### 2.5 电流（Elektrischer Strom）
- **电流、欧姆定律与电功率**：
  $$I = \frac{dQ}{dt}, \qquad I = \frac{U}{R}\;(\text{欧姆导体}), \qquad P = \frac{dW}{dt} = U I = \frac{U^2}{R} = I^2 R$$
- **几何电阻、电导率与温度特性**（线性近似，参考温度 $20^\circ\text{C}$）：
  $$R = \rho\frac{l}{A}, \qquad \sigma = \frac{1}{\rho}, \qquad R(T) \approx R_{20^\circ\text{C}}\bigl(1 + \alpha(T - 20^\circ\text{C})\bigr), \qquad \alpha = \frac{\Delta R}{R_{20}\Delta T}$$
  - 金属/PTC：$\alpha > 0$（$T\uparrow \Rightarrow R\uparrow$）；半导体/NTC：$\alpha < 0$（$T\uparrow \Rightarrow R\downarrow$）；超导体：$R=0$
- **微观欧姆定律与漂移速度**：
  $$I = \int_A \vec{j}\cdot d\vec{A}, \qquad \vec{j} = \sigma \vec{E}, \qquad j = \rho_c\, v_d$$
  - $\rho_c$ 为自由载流子电荷体密度 $[\text{C/m}^3]$（非电阻率 $\rho$）；$v_d$ 为平均漂移速度 $[\text{m/s}]$
- **基尔霍夫定律**：
  - 节点定律（电荷守恒）：$\sum_i I_i = 0$
  - 回路定律（能量守恒/电势唯一）：$\sum_i U_i = 0$

### 2.6 磁场（Magnetfelder）
- **磁偶极子**（磁偶极矩 $\vec{m} = \vec{\mu} = \vec{p}_m$）：
  $$\vec{M} = \vec{m}\times\vec{B}, \qquad E_{\text{pot}} = -\vec{m}\cdot\vec{B}, \qquad \vec{F} = -\vec{\nabla}E_{\text{pot}} = \vec{\nabla}(\vec{m}\cdot\vec{B})\;(\text{非均匀场})$$
- **洛伦兹力与速度选择器（Wien-Filter）**：
  $$\vec{F}_L = q\,\vec{v}\times\vec{B}, \qquad \vec{F}_{\text{ges}} = q(\vec{E} + \vec{v}\times\vec{B}), \qquad v = \frac{E}{B}\;(\vec{E}\perp\vec{B}\text{ 受力平衡})$$
- **Biot-Savart 与无限长直导线磁场**（真空，垂直距离 $r$）：
  $$d\vec{B}(\vec{r}) = \frac{\mu_0}{4\pi} I \frac{d\vec{l}\times\vec{r}}{|\vec{r}|^3}, \qquad B(r) = \frac{\mu_0}{2\pi}\frac{I}{r}$$
- **载流直导线受力与两平行长直导线间作用力**（间距 $r$、长度 $l$）：
  $$\vec{F} = l\,\vec{I}\times\vec{B}, \qquad \vec{F}_{12} = -l\frac{\mu_0}{2\pi}(\vec{I}_1\cdot\vec{I}_2)\frac{\vec{r}_{12}}{r^2}, \qquad |\vec{F}_{12}| = \frac{\mu_0}{2\pi}\frac{I_1 I_2}{r}\,l$$
  - 同向电流吸引，反向电流排斥
- **磁通量、安培环路定律与长螺线管内部磁场**（匝数 $N$、长度 $l$）：
  $$\Phi_m = \int_A \vec{B}\cdot d\vec{A}\;(\text{均匀平面: } B A \cos\alpha), \qquad \oint_{\partial A}\vec{B}\cdot d\vec{s} = \mu_0 I, \qquad |\vec{B}_{\text{Spule}}| = \mu_0 \mu_r I \frac{N}{l}$$
- **物质中的磁场**：
  $$\vec{B} = \mu_r \vec{B}_0 = \mu_0 \mu_r \vec{H} = \mu_0 \vec{H} + \vec{J} = \mu_0(1 + \chi_m)\vec{H}, \qquad \chi_m = \mu_r - 1$$
  - 抗磁（Diamagnet）：$\mu_r < 1$（超导 $\mu_r = 0$）；顺磁（Paramagnet）：$\mu_r > 1$；铁磁（Ferromagnet）：$\mu_r \gg 1$（可饱和、有剩磁）

### 2.7 电磁感应（Magnetische Induktion）
- **法拉第电磁感应定律**（负号为楞次定律：增反减同）：
  $$U_{\text{ind}} = -N\frac{d\Phi_m}{dt} = -N\dot{\Phi}_m$$
- **理想变压器**（仅交流电，直流稳定时 $U_2 = 0$）：
  $$\frac{U_1}{U_2} = \frac{N_1}{N_2} = \frac{I_2}{I_1}$$
- **交流发电机**（$N$ 匝面积 $A_0$ 在匀强场 $B$ 中以角速度 $\omega = 2\pi f$ 旋转）：
  $$U(t) = \omega N B A_0 \sin(\omega t), \qquad U_{\max} = \omega N B A_0$$
- **自感与长螺线管电感**：
  $$U_{\text{ind}} = -L\frac{dI}{dt}, \qquad L = \frac{N}{I}\Phi_m, \qquad L_{\text{Spule}} = \mu_0 \mu_r N^2 \frac{A}{l}$$
- **磁场储能、能量密度与无阻尼 LC 振荡电路**：
  $$E_{\text{mag}} = \frac{1}{2} L I^2, \qquad \varepsilon_{\text{mag}} = \frac{1}{2}\frac{1}{\mu_0}|\vec{B}|^2\;(\text{真空}), \qquad T = \frac{1}{f} = \frac{2\pi}{\omega} = 2\pi\sqrt{LC}$$

### 2.8 麦克斯韦方程组（真空 $\varepsilon_r = \mu_r = 1$）
- **位移电流**：$I_V = \varepsilon_0 \dot{\Psi}_e = \varepsilon_0\dfrac{d}{dt}\displaystyle\int_A \vec{E}\cdot d\vec{A}$
- **四条方程**：
  1. $\displaystyle \varepsilon_0\oint_{\partial V}\vec{E}\cdot d\vec{A} = Q_V \;\Leftrightarrow\; \text{div}\,\vec{E} = \frac{\rho}{\varepsilon_0}$
  2. $\displaystyle \oint_{\partial V}\vec{B}\cdot d\vec{A} = 0 \;\Leftrightarrow\; \text{div}\,\vec{B} = 0$
  3. $\displaystyle \oint_{\partial A}\vec{E}\cdot d\vec{s} = -\frac{d}{dt}\int_A \vec{B}\cdot d\vec{A} \;\Leftrightarrow\; \text{rot}\,\vec{E} = -\frac{\partial\vec{B}}{\partial t}$
  4. $\displaystyle \oint_{\partial A}\vec{B}\cdot d\vec{s} = \mu_0 I + \varepsilon_0\mu_0\frac{d}{dt}\int_A \vec{E}\cdot d\vec{A} \;\Leftrightarrow\; \text{rot}\,\vec{B} = \mu_0\vec{j} + \varepsilon_0\mu_0\frac{\partial\vec{E}}{\partial t}$

---

## Kapitel 03：电磁波、光线与光学（3.1–3.2，截至 02.12.2026）

### 3.1 波动（Wellen）
- **波速、角频率与波数**：
  $$c = \frac{\lambda}{T} = \lambda f = \frac{\omega}{k}, \qquad \omega = 2\pi f = \frac{2\pi}{T}, \qquad k = \frac{2\pi}{\lambda}$$
- **1D 简谐波与波动方程**（减号 `−` 沿 $+x$ 传播，加号 `+` 沿 $-x$ 传播）：
  $$\psi(x,t) = \hat{\psi}\cos(kx \pm \omega t + \varphi), \qquad \frac{1}{c^2}\frac{\partial^2\psi}{\partial t^2} = \frac{\partial^2\psi}{\partial x^2}$$
- **3D 波动方程与复平面波**：
  $$\Delta A - \frac{1}{c^2}\frac{\partial^2 A}{\partial t^2} = 0, \qquad A(\vec{r},t) = A_0 e^{i(\vec{k}\cdot\vec{r}-\omega t+\varphi)}, \qquad \vec{k} = k\,\vec{e}_c$$
- **驻波（Stehende Wellen）**：相邻两波节（或两波腹）间距为 $\dfrac{\lambda}{2}$；
  - 两端均为波节（或两端均为波腹），长度 $l$：$l = n\dfrac{\lambda}{2}\quad (n = 1, 2, 3, \dots)$
  - 反射相位跳变：波节（固定端/光疏到光密）有 $\pi$ 相位跳变；波腹（自由端）无相位跳变
- **干涉：相位差 $\delta$ 与波程差 $\Delta x$（Gangunterschied）**：
  $$\delta = k\,\Delta x = 2\pi\frac{\Delta x}{\lambda}$$
  - **相长干涉（konstruktiv）**：$\Delta x = \pm n\lambda \;\Leftrightarrow\; \delta = \pm 2n\pi \quad (n = 0, 1, 2, \dots)$
  - **相消干涉（destruktiv）**：$\Delta x = \pm\left(n + \dfrac{1}{2}\right)\lambda \;\Leftrightarrow\; \delta = \pm (2n+1)\pi \quad (n = 0, 1, 2, \dots)$

### 3.2 电磁辐射（Elektromagnetische Strahlung，截至 02.12）
- **真空电磁波方程与真空光速**：
  $$\Delta\vec{E} = \varepsilon_0\mu_0\frac{\partial^2\vec{E}}{\partial t^2}, \qquad \Delta\vec{B} = \varepsilon_0\mu_0\frac{\partial^2\vec{B}}{\partial t^2}, \qquad c_0 = \frac{1}{\sqrt{\varepsilon_0\mu_0}}$$

---

## 增量更新记录
- **2026-12-03**：首版建立，收齐 1.3 + 2.1–2.8 + 3.1–3.2（02.12 讲义）；严守 WiSe 26/27 官方考试公告（1 张 A4 双面，不含任何 Übung 提示/草图）。后续每次新讲义直接增量补入。
