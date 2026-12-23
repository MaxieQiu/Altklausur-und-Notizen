# TM3 第 1 站：`Schwingungen`（单自由度振动）查表速查与易错点

更新日期：2026-12-23  
对应官方公式表页：[FS_p13.png](assets/formelsammlung/FS_p13.png)（`TM3_Formelsammlung_Klausur_2026_09.pdf` 第 13 页，第 12 章）

---

## 1. 整页公式表 3 秒选框口诀

| 题目要你交什么 | 看公式表哪一框 | 核心提醒 |
|---|---|---|
| 固有参数 $\omega_0, \delta, D, \omega_d$ | 左上 **`12.1`** 上半表 | 只看等号左边！先把 $\ddot{x},\dot{x},x$ 前面整块打包成 $m_\text{打包}, d_\text{打包}, c_\text{打包}$ |
| 稳态受迫特解 `partikuläre Lösung`（$\hat{x}, \psi, x_p(t)$） | 右上 **`12.2`** | 右端 $\cos(\Omega t)$ 或 $\sin(\Omega t)$ 前面同样整块打包为 $\hat{F}_\text{打包}$；$\sin$ 激励看绿框用 $\sin(\Omega t - \psi)$ |
| 给初值 $x(0)=x_0,\; \dot{x}(0)=v_0$ 求 $x(t)$ | 左下 **`12.3`**（或 `12.1` 用 $C_1, C_2$） | 若无外力（`homogene Lösung`），直接把 `12.3` 中所有 $x_p$ 项划为 `0`，省去求导解 $C_1, C_2$ |

---

## 2. 必记符号与换算关系

- **头上符号区别**：
  - $\dot{\varphi}, \ddot{\varphi}$（小圆点）= 对时间 $t$ 求一阶 / 二阶导；
  - **$\hat{\varphi}, \hat{x}, \hat{F}, \Delta\hat{\psi}$（小尖帽 `^` / `Dach`）= 简谐振幅（最大值，不是求导！）**。
- **小 $d$ 与大 $D$ 关系**：
  $$\delta = \frac{d}{2m}, \qquad D = \frac{\delta}{\omega_0} = \frac{d}{2m\omega_0}, \qquad D\omega_0 = \delta$$
  - **$d = 0$（无阻尼）$\iff \delta = 0 \iff D = 0$**。
- **小角度线性化（$\varphi \ll 1$）三条替换**：
  1. $\sin\varphi \approx \varphi$；
  2. $\cos\varphi \approx 1$；
  3. 二次及以上小量（$\varphi^2, \dot{\varphi}^2, \varphi\ddot{\varphi}$）直接丢掉 $= 0$。
  - 稳定性（`nicht aufklingen` 不发散倒下）：总等效刚度必须严格满足 **$c_\text{打包} > 0$**（即 $\omega_0^2 > 0$）。
- **导数激励速记**：
  - $(\sin(\Omega t))' = +\Omega\cos(\Omega t)$（正号）；
  - $(\cos(\Omega t))' = -\Omega\sin(\Omega t)$；
  - 二阶导万能口诀：$\dfrac{\mathrm{d}^2}{\mathrm{d}t^2}\cos(\Omega t) = -\Omega^2\cos(\Omega t)$，$\dfrac{\mathrm{d}^2}{\mathrm{d}t^2}\sin(\Omega t) = -\Omega^2\sin(\Omega t)$。

---

## 3. 相位角 $\psi(\eta)$ 三档红绿灯（$\eta = \Omega/\omega_0$）

$$\psi(\eta) = \tan^{-1}\!\left(\frac{2D\eta}{1 - \eta^2}\right)$$

| 工况 | 分母 $1 - \eta^2$ 符号 | 相位角 $\psi$ 正确写法 |
|---|---|---|
| **$\eta < 1$**（亚共振） | $> 0$ | $\psi = \arctan\!\left(\dfrac{2D\eta}{1-\eta^2}\right) \in \left(0, \dfrac{\pi}{2}\right)$（**不加 $\pi$**） |
| **$\eta = 1$**（共振） | $= 0$ | **$\psi = \dfrac{\pi}{2}$（$90^\circ$）**（绝不写 $\infty$！$\tan\psi \to \infty$ 对应角度 $\frac{\pi}{2}$） |
| **$\eta > 1$**（超共振） | $< 0$ | **$\psi = \pi + \arctan\!\left(\dfrac{2D\eta}{1-\eta^2}\right) \in \left(\dfrac{\pi}{2}, \pi\right)$**（**必补 `π +`！**） |

- **负号规则（一句话总开关）**：
  - **算振幅 $\hat{x}$ 时不带负号**（振幅永远取正数 $\ge 0$）；
  - **写特解函数 $x_p(t)$（含叠加）时必须带负号**：若右边求导带负号，最终特解最前面挂 `-`，即 $-\hat{x}\cos(\Omega t - \psi)$。

---

## 4. 三类激励的共振最大振幅频率比 $\eta_\text{krit}$（公式表未印，考场高频）

| 右端激励类型 | 右端含 $\Omega$ 次数 | $\eta_\text{krit}$（使 $\hat{x}(\eta)$ 最大） |
|---|---|---|
| 力 / 位移激励（如 $\hat{F}\cos\Omega t$） | 0 次 | $\sqrt{1 - 2D^2}$ *(需 $D < \frac{1}{\sqrt{2}}$)* |
| 速度激励（如 `SoSe 2025` $\hat{d}\dot{\alpha} \propto \Omega$） | 1 次 | **$1$** |
| 加速度激励（如 `2016_02` $\frac{1}{l}\ddot{u} \propto \Omega^2$） | 2 次 | $\dfrac{1}{\sqrt{1 - 2D^2}}$ *(需 $D < \frac{1}{\sqrt{2}}$)* |

---

## 5. 个人易错点检查动作（本次真题实测暴露）

1. **防漏打包与单位陷阱**：方程有数字系数（如 $20m_2\ddot\varphi + 6d\dot\varphi + 3c\varphi = 0$）必须整块打包；禁计算器考场里，如果 $\sqrt{c/m}$ 算出丑分数（如 $\sqrt{80/3}$），**立刻回头查 SI 单位（`g → kg`）和方程前系数**。
2. **防算术翻车**：
   - 分母 $1-\eta^2$ 是只平方 $\eta$，不是 $(1-\eta)^2$；
   - $\sqrt{(2D)^2} = 2D$，别留着根号写成 $\sqrt{2D}$；
   - 算完 $\omega_0$ 做 1 秒量纲检查（必须是 $\sqrt{g/l}$ 而不是 $\sqrt{l/g}$）；
   - 算 $D = \delta / \omega_0$ 时别忘了最后除以 $\omega_0$；
   - 展开 $-c_d(\varphi - \psi)$ 时检查负负得正 $+c_d\psi$。
3. **防符号看混**：区分作为**坐标振幅**的 $\Delta\hat{\psi}$ 和作为**相位角**的 $\psi$；$\hat{\varphi}$ 戴尖帽是振幅不是求导。
