# TM3 当前交接

更新日期：2026-10-27

## 当前入口：2026-10-27 第二章第一轮教学（优先于下文旧状态）

- 用户确认今天课堂从1.7.2推进到Kapitel2主课件；1.7.2对应a(x)基本问题，已讲过v(x)，t(x)完整应用未练。第二章本次已开展教学，不再沿用下文“第二章未学”。
- 已讲刚体/3与6自由度、约束、纯平移/固定轴转动、两点速度加速度关系、空间/物体固定坐标、角速度叠加与三维转动限制。按课件补缺到2.5.4（第44页）主要内容；证明、完整姿态参数化及补充推导明确未展开。
- 第29页Gleitendes Brett、第30–31页Roboter由助手完整演示；用户说大概明白两题，认为难点是向量方向/正负，不记为独立完成。tan/cot求导和叉乘由助手代算。
- 2.6瞬心已提前讲过定义、一点速度+角速度计算法、两点速度垂线法、纯滚动接触点及轮顶2V；计算法最初漏讲后补。特殊情况、滑轮/连杆完整应用、Gangpol/Rastpol尚未完整覆盖，不能按最远提及页码当作逐页讲完。
- 用户理解证据：判断恒定角速度仍有向心加速度且同一时刻随轴距增大；判断omega=0时两端速度相同。错误/纠正：曾把切向反向叫normal、把omega=0推成alpha=0、认为轮顶速度抵消、混淆图中phi_dot与omega_z的符号。轮顶2V经讲解后认可，不算无提示掌握；符号迁移仍待验证。
- 新要求适用全科：先逐节核对覆盖，未讲/仅提及/已讲解/已做应用与掌握度分开；公式重物理量/条件/使用，默认不证明。先完成课程必要知识，不提前转成套考试训练；“继续”接未完成内容。
- 下一次先读`notes/Kapitel2-刚体运动与覆盖清单.md`，从第45页起2.6核对已讲并补特殊情况/应用，不重复整段已讲概念；然后才进2.7。2.7/2.8未正式教学。本学期考试/报名无新增确认。
- 最新session：`handoff/sessions/2026-10-27-1311-第二章教学与完整性纠正.md`。已有历史记录保留，旧“首轮结束”不自动视为完整覆盖。

## 课程定位

课程：`Technische Mechanik III - Dynamik`。资料位于 `ws/tm3/`，当前讲义来自 B. Schweizer / Institut für Angewandte Dynamik。

用户已通过 TM1 且自评基础尚可；TM2（Elastostatik/Festigkeitslehre）尚未通过。TM3 主要依赖 TM1 的 Freischnitt、力矩、向量基础和数学，不需要为了开始 TM3 先补完整门 TM2。

## 课程结构

1. `Kinematik der Punktmasse`
2. `Kinematik des starren Körpers`
3. `Kinetik der Punktmasse`
4. `Kinetik von Punktmassensystemen`
5. `Kinetik des starren Körpers (räumlich)`
6. `Kinetik des starren Körpers (eben)`
7. `Analytische Mechanik`
8. `Einführung in die Schwingungslehre`

## 当前讲义进度

已完整读取 `vl/Kapitel_0_Einführung_2026.pdf`。本章主要是 TM1 回顾和符号统一：

- Kinematik、Dynamik、Statik、Kinetik 的区别；
- 力的作用、描述量和分类；
- innere/äußere/eingeprägte Kräfte、Reaktionskräfte、Trägheitskräfte；
- d'Alembert 惯性力 `F_T = -m a`；
- `freies Moment M = F a`；
- `Moment einer Kraft M_O = r_OA × F`；
- 力平移与 `Versatzmoment`。

结论：Kapitel 0 几乎没有进入正式 TM3 计算。它通常不作为完整定义大题，但 Freischnitt、力矩和参考点选择贯穿后续考试。当前只需确认能独立画简单受力图、判断力矩正负、计算 `r × F` 并理解力平移时必须补力矩。

`vl/Kapitel_1_Kinematik_der_Punktmasse_2026.pdf` 已提取正文并进行基础教学，未逐页视觉精读；截至 2026-10-18 主要公式含义和应用已完成第一轮讲解。最新入口见本文末尾更新及 `notes/Kapitel1-基础与易错点.md`。

## 考试资料与题型判断

已完整检查：

- 11 份 2015-02 至 2020-02 的正式试卷/带手写答案扫描；
- 7 份 WiSe 2021/22 至 2025 的 Gedächtnisprotokoll、草图和解题笔记。

三份 WiSe 2024/25 资料属于同一时期考试的不同记录版本，不能视为三次独立考试；`Notes_250224_011112 (1).pdf` 不是完整试卷。

高频考试主线：

1. `Schwerpunktsatz + Drallsatz + Freischnitt`；
2. `Lagrange-Gleichungen 2. Art / Prinzip von d'Alembert-Lagrange`；
3. `Relativmechanik`，包括 Führungs、Relativ、Coriolis 项；
4. `Kreisel`；
5. `Schwingungen`；
6. `Arbeitssatz / Energieerhaltungssatz`；
7. 滚动、绳长与几何约束。

旧卷与近年题高度类似：方法、小问顺序和核心模块稳定，具体机械装置、几何参数和数字会变化。2015-2020 多为四道长综合题；2023 和 WiSe 2024/25 更接近五模块结构：Schwerpunkt-/Drallsatz、Relativmechanik、Kreisel、Lagrange、Schwingungen。旧卷仍适合当前复习。

## 当前掌握状态

- Kapitel 0：内容理解，用户认为 TM1 基础尚可；尚未无提示验证，不能标记为稳定掌握。
- Kapitel 1：截至 2026-10-18，主要公式分量含义及应用完成第一轮讲解；G1-3 在给公式与分步引导下完成。用户理解坐标方向与合成思路，但积分幂次、phi 与 phi_dot 曾混淆，不能标记整章独立掌握。无需以未讲推导为由延后章节收尾。
- 历年题型：资料归类和题型地图已完成，尚未开始逐题训练。
- 第一周主线：Kapitel 1 已完成第一轮讲解和一题引导应用，不需提前攻克复杂旧卷；用户当前先转 TT。

## 下一步

1. 用户已要求暂时放下 TM3；恢复时从 `notes/Kapitel1-基础与易错点.md` 的 2026-10-18 更新继续，不重复从基础圆周代入题开始。
2. 先用短题复测一次积分幂次/系数与 phi/phi_dot；再选 UE1 未做代表题，或按用户要求进入 Kapitel 2。非恒定 a(v) 仅讲含义及公式应用规则，尚未做完整代表变式；不默认要求公式推导。
3. 如有需要，用两三道无提示短题验证 Kapitel 0 的 Freischnitt 和力矩基础；通过后再标记为掌握。
4. 等待 2026/27 正式 Klausurhinweise，以确认最终题数、时长和模块分值。


## 2026-10-16 考试信息核查

- 再次完整读取 Downloads 提供的 16 页 Kapitel_0_Einführung_2026.pdf，与已归档文件逐字节一致，无需重复归档。
- 本讲义未列考试日期、时长、报名截止；本学期考试时间仍未确认。
- 对话截图仅显示 SoSe26，2026-09-03 15:30–17:30、120 分钟和需自印 Moodle 公式表，未显示课程名，不能作为 TM3 或 WiSe26/27 考试安排。
- 掌握状态未变化，下一步仍为 Kapitel 1 和当学期考试公告。

## 2026-10-16 新资料归档

- 新增 `vl/Kapitel_2_Kinematik_des_starren_Körpers_2026.pdf`（83 页），从 Downloads 复制并通过 SHA256 校验，原文件保留；仅核对首页，尚未学习。
- 归档初期仅提取 Kapitel 1 正文并核对目录；后续已开展教学，当前掌握状态以上方和下方最新进度为准。
- 已建立 `ue/` 作为本课练习资料目录；Kapitel 2 属于讲义，存入 `vl/`。
- 下一步继续 Kapitel 1 尚未完成部分，再进入 Kapitel 2。

## 2026-10-16 公式表与教学进度更新

- 用户明确确认 TM3 考试允许带公式表；提供 `TM3_Formelsammlung_Klausur_2026_09.pdf`（13 页扫描 PDF），已从 Downloads 复制到本课程根目录并经 SHA256 校验，原件保留。文件名为 2026-09 版，本学期是否需更新版本仍以当学期公告为准。
- 用户明确要求以后出题均带所需公式；当前优先按公式表训练理解、选用和代入，覆盖此前默认不给公式的练习方式。
- 已视觉核对封面：B. Schweizer / FB16 / Institut für Angewandte Dynamik，明确为 TM III - Dynamik 的 SoSe 2026、2026-09-03 15:30–17:30 公式表。此前不明课程截图中的日期现在可与 TM3 对应，但仍不是 WiSe 2026/27 的考试日期。封面规定页张含封面装订、不得添加笔记/补充/标记、随试卷收回；当前学期版本要求待公告。
- 已进行 Kapitel 1 教学：固定直角坐标 r/v/a 求导、速度向量与速率、圆周运动切向与法向分量、角速度与角加速度、旋转单位基底及平面极坐标速度。
- 已能独立完成简单分量求导；速率根式化简曾出错；切向/法向分量与总加速度、alpha/a、角速度/角加速度仍曾反复混淆，尚不能标记稳定掌握。
- 用户对过多符号、中途更换记号和过度重复题敏感；统一用 a_t、a_n 讲圆周运动，需要时才说明 a_phi、a_r 的对应和符号；新符号先解释，题目明确正方向，机械计算可代算。
- 上述速度题已完成：v_phi=4 m/s，合速率为 5 m/s；其后完成极坐标加速度代入和三类运动学积分练习。

## 历史入口（2026-10-16 23:06，后续进度见下）

- 最新记录：`handoff/sessions/2026-10-16-2306-第一章基础训练收尾.md`；长期知识与错误检查动作：`notes/Kapitel1-基础与易错点.md`。
- 用户进一步明确：题目只出现提供的公式表中已有的公式，保留表内符号。dot/double-dot 的含义可中文解释，不额外列公式表没有的公式。表 1.3 用 phi_dot、phi_ddot；表 1.5 给三类积分。
- 最后题：r=2、r_dot=1、r_ddot=0、phi_dot=3、phi_ddot=0，给公式后用户得 a_r=0-2*9=-18；a_phi=6 为下一步本可计算，但未在该收尾题作答，不补记成用户完成。
- 三类积分：独立选对 a(x) 所用式；a(x)=3x、x0=0、v0=2、x=2 时算得 v²=4+2*6=16，v=4 由助手代算；a(v)=-2 的减速题算对 t=2 s、x=8 m。大部分题已给公式或积分式，不计无提示完全掌握。
- 重要纠错：此前称“第一章可以收尾”过早，已明确更正为尚余曲率半径、旋转基底推导、三维例题及更代表性的积分变式。下次不用再从基础圆周同类代入题开始。

## 最新入口：2026-10-18 21:48（Europe/Berlin）

- 本次记录：`handoff/sessions/2026-10-18-2148-第一章应用与G1-3收尾.md`。长期知识：`notes/Kapitel1-基础与易错点.md`。
- 已讲清 rho 与 r、速率与速度向量、旋转单位基底的直观意义、径向/周向/轨迹切向区别、柱坐标 z 分量、课件第 30 页螺旋线及第 31/33 页轨迹坐标；a(v) 作为已知条件，不通过积分公式反求 a(v)。用户不要求额外推导，因此第一章讲解可收尾；这与此前“未讲完”的判断依据不同，不代表未验证内容已掌握。
- 新归档 `ue/TM3_Uebung_1_ML_VG.pdf`（35 页）与 `ue/TM3_Uebung_2_ML_VG.pdf`（38 页），从 Downloads 复制并校验 SHA256，原件保留；两份标 WS25/26。本次 UE1 用于 G1-3；UE2 只做题型检查，第二章尚未教学。
- G1-3 在引导下完成：v(0)≈1.98 m/s；a(0)≈6.18 m/s²；h(0.5)=0.35 m；phi(0.5)=pi/4=45°。r=0.5 m 固定；phi_dot(0)=pi，phi_ddot=-2pi；z_dot(0)=1.2，z_ddot=-2。机械计算和多数结果由助手给出，不计独立完成。
- 用户正确判断 r 恒定、写出径向加速度 -0.5*pi²、第一次积分 z_dot=1.2-2t；第二次积分误写“1.2t2-t4”，已纠正 z=1.2t-t²。phi(0)=0 曾被当作周向速度为零的依据，已区别 phi 与 phi_dot。
- 用户要求全科图示优先课件/原题原图；必要时生成清晰补图，不用字符画。公式附表内内容、保持符号，只解释分量与应用；新知识先讲再练，已理解简单概念加快推进。
- 本次未确认新的考试安排。用户暂时切换 TT，TM3 不继续追加刷题；恢复入口见上方“下一步”。

## 2026-10-21 最新状态：第二章资料阅读与计划

本节为当前优先入口；上文相冲突的“尚未取得/读取”及下一步安排为历史状态，以本节为准。

- 用户提供的83页 Kapitel 2 主讲义与仓库 vl/Kapitel_2_Kinematik_des_starren_Körpers_2026.pdf 的SHA256完全相同，不重复归档。
- Kapitel 2：刚体3/6自由度、平移与固定轴/一般转动、两点速度和加速度关系、Momentanpol、滚动、Gangpol/Rastpol、Relativmechanik及Coriolis项、几何约束。
- 9页 Ergänzung 1 为刚体两点速度关系的无穷小位移补充推导；依用户偏好，默认以公式含义和应用为主，推导在主动要求时展开。
- 本学期完整 Klausurhinweise 仍未取得；未见明确强制作业准入要求，不能据缺少公告断定绝无要求。

### 资料与实际学习状态

- `vl/Kapitel_2_Kinematik_des_starren_Körpers_2026.pdf`（83页）。
- `vl/Kapitel_2_Ergänzung_1_2026.pdf`（9页）。

助手已读第二章正文和补充，抽查关键图；未向用户教学第二章。第一章原有引导完成状态不变。

长期阅读索引：`notes/2026-10-21-本周讲义阅读索引.md`。

三天计划按课程分组，每组两门：第一组 PFM → TT；第二组 TM3 → TdF；第三组 MM1 → SRT。用户明确因 Physik 有待交作业而优先 PFM。2026-10-21 因 Moodle 再次无法打开而收工，三组学习均未开始；恢复后从第一组继续，不自动按日历跳至下一组。

### 下一步与风险

安排在第二组，先TM3后TdF。先简短复测积分幂次和phi/phi_dot，再进入Kapitel2；使用用户给定公式表及原图，不因尚未展开补充推导而延后应用学习。

本次会话记录：`handoff/sessions/2026-10-21-1801-第二章资料阅读与计划.md`。

## 2026-10-29 Übung 1 V1-1完成引导教学，暂停转TT

- 使用Downloads/TM3_Uebung_1.pdf（20页，WS26/27），第7页第一道带图题V1-1斜面高尔夫球；非旧WS25/26解答版。尚未复制归档。相关图/公式页与末尾结果已读取，原题第7页已视觉核对展示。
- V1-1(a–d)已分步讲解并由助手代算。x沿上坡、y沿等高线；补充z垂直斜面，不能默认竖直。beta从+y量起，v0x=v0 sin beta、v0y=v0 cos beta；起点O给r(0)=0，不是因题目未给而默认0。击球之后球杆不再作用，重力下坡分量决定a_x=−g sin alpha，a_y=0；法向支撑力抵消mg cos alpha，不把加速度当作力。用户最初两个加速度都判正，后经原图及生成侧视分解图理解，非独立完成。
- (b) v=(v0 sin beta−g sin alpha t, v0 cos beta)，r=(v0 sin beta t−g sin alpha t²/2, v0 cos beta t)。用户要求重新讲解并澄清初值与分量。
- (c) P=(b,l)，水平切线给vx(T)=0。用户自行正确判断vx为0、初速度两分量平方和开根号；助手整理T=sqrt(2b/(g sin alpha))，v0=sqrt(2bg sin alpha+l²g sin alpha/(2b))，tan beta=2b/l。用户指出运算省略过多；以后虽代算仍保留关键代入、约分与合成步骤，不直接跳最终式。
- (d) 用户正确提出替换alpha为alpha*，助手整理v0*/v0=sqrt(sin alpha*/sin alpha)，beta不变；条件b/l不变且通常0<alpha,alpha*<pi/2。
- 该题为给公式、解释及代算后的学习，不是独立整题掌握。第二章原断点仍是2.6第45页起补特殊情况/应用，未因第一章练习推进。
- 最新session：handoff/sessions/2026-10-29-1144-V1-1斜面高尔夫球暂停.md。用户准备回TT；本次非收工，无提交推送。

## 2026-10-29 收工最终入口

今日V1-1(a–d)为引导教学完成，非独立整题掌握；第二章2.6第45页原断点保留。本学期20页Übung1已新增归档ue/TM3_Uebung_1.pdf，与Downloads SHA256一致，旧解答版保留。图示优先原图；代算保留关键步骤。记录handoff/sessions/2026-10-29-1255-V1-1练习收工.md；暂停记录“未归档”现已更新。用户最终回TT后收工，授权指定origin/main安全普通提交推送。


## 2026-11-01 收工最新入口

仅盘点，未新增教学，2.6第45页补缺入口保持。

详情、作答/更正/文件及下一步：`handoff/sessions/2026-11-01-1530-本周状态盘点未新增教学.md`。

## 2026-11-05 收工入口

第二章2.6补讲平行速度特殊情况、滑轮、滚轮与四连杆、瞬心加速度、Gang-/Rastpolbahn及55–60页滚轮综合例；第56及59页按图示角度的速度根式交叉项应为正。2.7讲到61–64页位置与速度。Übung2 V2-1、V2-2(a–c)、V2-3(a–c)已引导讲解。

用户要求标出原题各点，按图讲三角关系，展开叉乘与关键代入，采用公式表符号。V2-1轮心法更短，亦展示接触点法；V2-2区分BA/BM；V2-3用户能复述瞬心、距离比、方向及目标部件半径流程，未验证独立整题。

资料：vl/Kapitel_2_Ergänzung_3_2026.pdf；vl/Kapitel_3_Kinetik_der_Punktmasse_2026.pdf；ue/TM3_Uebung_2.pdf。

下一步：练习从V2-3(d)继续；讲义从2.7加速度继续，用Ergänzung 3讲Coriolis。Kapitel 3仅定位目录，未教。

记录：handoff/sessions/2026-11-05-1230-TM3瞬心与第二次练习.md

## 2026-11-12 收工入口

Übung 3 V3-1、V3-2 (a)(b) 均已引导做完。以后用坐标对、原式和完整代入，机械正负用固定坐标规则。未验证独立整题。Übung 3 和第3章补充、第4章讲义已归档，后两份仅阅读。下次练习从第8页 V3-3(a) 开始；V2-3(d) 及主讲义2.7相对加速度/Coriolis覆盖核对保留。

记录：[Übung3相对运动V3-1与V3-2](sessions/2026-11-12-1305-Übung3相对运动V3-1与V3-2.md)。

## 2026-11-13 收工入口

Übung 3 第8页 V3-3(a)–(c) 已完成。用户正确计算相对速度、相对加速度与牵连双叉乘、判断固定盘心和恒角速度对应删项、合成绝对加速度。Coriolis 负号经提示修正，双弹簧同向恢复力经实物解释后写对，整题未独立验证。公式表第3–4页、题图第8页、答案第17页已核对。下次从 **G3-1** 开始，换题检查 Coriolis 与随动原点；V2-3(d) 和讲义2.7保留。

记录：[V3-3偏置直轨与双弹簧](sessions/2026-11-13-1601-V3-3偏置直轨与双弹簧.md)。

## 2026-12-01 收工：第 5、6 章与两处 Ergänzung 补齐

- 新增 `vl`：Kapitel 5（48 页）、Kapitel 6（36 页）、Kapitel 4 – Ergänzung Raketengleichung（11 页）、Kapitel 6 – Ergänzung 1（6 页）。
- **两处编号断口已补齐**：Kapitel 2 – Ergänzung 2（Addition von Winkelgeschwindigkeiten，正文引用 3 次）、Kapitel 6 – Ergänzung 2（Stoßberechnung bei Starrkörpern）。
- 新增 `ue`：Übung 3 题解（33 页）、Übung 4 题解（21 页）、VÜ5 题解（11 页），均为含题目的题解。Übung 1/2 题解为 WS 25/26 旧版，用户确认 1、2 已做过，不再追。
- 讲义现为 Kapitel 0–6 + 5 份 Ergänzung，无编号断口；Kapitel 7（Analytische Mechanik）、8（Schwingungen）属尚未讲到。
- 无教学，覆盖与掌握不变：讲义仍记至 2.7，Kapitel 3–6 未教；练习待从 G3-1、V2-3(d) 接。
- 记录：[第5第6章与两处Ergänzung补齐](sessions/2026-12-01-1735-第5第6章与两处Ergänzung补齐.md)。
