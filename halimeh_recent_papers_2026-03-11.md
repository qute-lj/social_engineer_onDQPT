# Jad C. Halimeh 近作梳理与可复现性评估

日期：2026-03-11

## 说明

这份笔记聚焦我在上一份总表里定义的“未来扩张线”人物：`Jad C. Halimeh`。

这里的“最近”主要按 `2024-11-01` 到 `2026-02-19` 的公开论文和综述来定，同时补一篇 `2023-08-08` 的 DQPT 核心论文作为入口基线。

我的目标不是给出完整 bibliography，而是回答两个更实际的问题：

- 他最近到底在往哪里扩张
- 哪些工作适合你真正动手复现

## 一页判断

Halimeh 这条线最近的扩张方向很明确，不再只是“DQPT 本身”，而是把 DQPT 往下面三件事上接：

- `confinement / deconfinement`
- `lattice gauge theory`
- `experimental feasibility on quantum hardware`

如果只看研究路线，不看名气，我会把他的近期工作概括成一句话：

> 从“DQPT 是什么”转向“DQPT 在规范场、禁闭、非热化和量子模拟里能当什么诊断工具”。

从复现角度，我的结论也很明确：

- 最适合先复现：`Unifying finite-temperature dynamical and excited-state quantum phase transitions` (2024)
- 第二个适合复现：`Mass-assisted local deconfinement in a confined lattice gauge theory` (2025)
- 第三个适合复现：`Anatomy of dynamical quantum phase transitions` (2023)
- 进阶但值得做：`Hilbert space fragmentation at the origin of disorder-free localization in the lattice Schwinger model` (2025)
- 更难但很重要：`Probing confinement through dynamical quantum phase transitions` (2025)
- 更偏平台/提案，不建议作为第一复现：`Large-scale 2 + 1D U(1) gauge theory with dynamical matter in a cold-atom quantum simulator` (2025)
- 更偏框架，不建议作为第一复现：`A universal framework for the quantum simulation of Yang-Mills theory` (2026)

## 1. 我看到的主线变化

### 1.1 从 DQPT 分类学走向更大叙事

2023 年的 `Anatomy of dynamical quantum phase transitions` 还主要是在给 DQPT 做结构划分，试图区分不同类型的 DQPT 并把它们和序参量、Loschmidt 结构联系起来。

到了 2024-2025，这条线明显开始外扩：

- 2024：把有限温 DPT、激发态相变 ESQPT 和非平衡普适性连起来
- 2025：把 DQPT 跟 `confinement / deconfinement` 接起来
- 2025：把 gauge protection、Hilbert-space fragmentation、quantum scarring 一并纳入“远离平衡规范场动力学”的总框架
- 2026：进一步往更高维、更一般 Yang-Mills、数字量子计算框架推进

### 1.2 这意味着什么

这说明 Halimeh 最近不只是“在 DQPT 圈里继续发文”，而是在试图把 DQPT 变成一个更大图景里的部件：

- 一部分工作是 `诊断工具`
- 一部分工作是 `数值现象学`
- 一部分工作是 `量子模拟方案设计`

这也是我把他列成“未来扩张线”的主要原因。

## 2. 逐篇看：最近论文到底在做什么

下面按“和 DQPT 及其邻域的相关性”来排，不是按纯发表时间排序。

### 2.1 Probing confinement through dynamical quantum phase transitions: From quantum spin models to lattice gauge theories

时间：

- Phys. Rev. Research accepted on `2025-07-24`

核心内容：

- 这篇是 Halimeh 近作里最直接延续 DQPT 主线的一篇
- 论文用 `large-scale uniform matrix product state` 计算，研究禁闭-退禁闭转变如何改变 DQPT 的类型
- 覆盖三个模型：
  - 幂律相互作用量子 Ising 链
  - 二维量子 Ising 模型
  - spin-S U(1) quantum link model
- 核心判断是：随着禁闭参数调节，DQPT 会从一种与序参量变号相关的类型，转向另一种即使序参量被强约束也会出现的分支型 DQPT

我对它的理解：

- 这篇不是在“多加一个模型继续算 DQPT”，而是在提一个更强的物理命题：
- `DQPT 的形态变化本身可以作为 confinement / deconfinement 的诊断信号`

可复现性评估：

- `部分可复现，优先复现 1D 部分`
- 最适合复现的是幂律 Ising 链那一部分
- 二维 Ising 和 spin-S U(1) quantum link model 的完整复现门槛明显更高

复现难度：

- 1D 定性复现：`中等到偏难`
- 全文主结果全复现：`很难`

建议工具：

- MPS / uMPS / iMPS
- 如果只求小系统定性图，也可先用 ED 做 very small-size sanity check

我会不会把它当第一篇复现：

- 不会
- 但它是你后面最值得攻的一篇“标志性目标 paper”

### 2.2 Unifying finite-temperature dynamical and excited-state quantum phase transitions

时间：

- Phys. Rev. Research, published `2024-11-01`

核心内容：

- 这篇在 `Lipkin-Meshkov-Glick` 模型中，把有限温 DPT、ESQPT 和非平衡相变统一起来
- 论文的主张是：两类主要 dynamical phase transition 的相区，可以直接和 ESQPT 的临界能量及守恒律挂钩

我对它的理解：

- 这篇的重要性在于，它把“不同名字的非平衡相变概念”往一个公共框架里压
- 理论上很漂亮，而且模型相对友好

可复现性评估：

- `非常适合复现`

为什么适合：

- LMG 模型是高对称模型
- 数值上比 MPS 和规范场模型简单很多
- 就算不追原文所有 figure，主现象也能比较干净地看到

复现难度：

- `低到中等`

建议工具：

- Python + NumPy / SciPy 就够
- 或 Julia 做 exact diagonalization / symmetry reduction

我会不会把它当第一篇复现：

- 会
- 如果你的目标是“先真正把 Halimeh 线的一篇 paper 跑起来”，这篇是最好起手式

### 2.3 Mass-assisted local deconfinement in a confined lattice gauge theory

时间：

- Phys. Rev. B 112, 014301
- published `2025-07-01`

核心内容：

- 研究 `(1+1)D Z2 lattice gauge theory` 中的禁闭如何因为质量项和电场强度之间接近共振而被局域绕开
- 进一步指出，在某些初态下这种局域退禁闭可以扩展成全局信息传输
- 同时和强量子 many-body scarring 联系起来

我对它的理解：

- 这篇很像 Halimeh 近年路线的缩影：
- `confinement + gauge theory + nonergodicity/scarring + near-term devices`

可复现性评估：

- `非常值得复现`

为什么值得：

- 是 1D 模型
- 物理问题尖锐
- 主结果不像 2D proposal 那样更偏“方案论文”
- 它既能训练你做规范场动力学，也能保留足够清晰的主线

复现难度：

- `中等`

建议工具：

- ED 起步
- 如果系统尺寸要上去，再用 MPS / TDVP

我会不会把它当第二篇复现：

- 会
- 这是我最推荐的 Halimeh 路线第二步

### 2.4 Hilbert space fragmentation at the origin of disorder-free localization in the lattice Schwinger model

时间：

- Communications Physics 8, 172
- published `2025-04-18`

核心内容：

- 论文研究 Schwinger 模型里所谓 disorder-free localization 的来源
- 他们用解析和数值方法说明：强耦合极限下会出现 Hilbert-space fragmentation，导致粒子运动受限和纠缠熵增长方式异常
- 论文判断这更像是一种 fragmentation 驱动的弱遍历性破缺，而不是标准 many-body localization

我对它的理解：

- 这篇不直接是 DQPT 论文
- 但它说明 Halimeh 线已经把“非热化机制”当成和 DQPT 并列的核心问题

可复现性评估：

- `适合复现，但比 LMG 和 Z2 稍微难一点`

为什么：

- 强耦合极限和 sector 结构给了不少解析抓手
- 但想把文章里关于 fragmentation 和纠缠增长的图完整做漂亮，还是要比较仔细地处理 sector / mapping

复现难度：

- `中等到偏难`

建议工具：

- ED
- Jordan-Wigner 后的 spin mapping
- 如果要做更大系统，再考虑 MPS

我会不会把它当第三或第四篇复现：

- 会
- 前提是你已经能稳定跑 1D 模型的实时间演化

### 2.5 Suppressing nonperturbative gauge errors in the thermodynamic limit using local pseudogenerators

时间：

- Communications Physics 8, 106
- published `2025-03-18`

核心内容：

- 这篇是 gauge protection 方向
- 论文测试 local pseudogenerator 方案在热力学极限和非微扰误差下是否还能保护规范不变性
- 文中既有 `uniform matrix product state` 计算，也有 `Cirq` 上的量子线路模型计算

我对它的理解：

- 这篇很重要，因为它把“规范约束保护”从理论口号推进到更像可用工具
- 这类工作未来和实验、数字量子计算会持续汇合

可复现性评估：

- `一半容易，一半较难`

具体来说：

- finite-size quantum-circuit 这部分：`可复现`
- thermodynamic-limit uMPS 这部分：`偏难`

复现难度：

- 小线路部分：`中等`
- 全文完整复现：`偏难`

建议工具：

- Cirq 或 Qiskit
- 如果做热力学极限，再加 uMPS / iMPS

我会不会把它当第一批复现：

- 不会作为第一篇
- 但如果你偏量子计算而不是偏凝聚态数值，这篇的优先级会明显升高

### 2.6 Large-scale 2 + 1D U(1) gauge theory with dynamical matter in a cold-atom quantum simulator

时间：

- Communications Physics 8, 273
- published `2025-07-02`

核心内容：

- 论文提出一个 `2+1D U(1)` quantum link model with dynamical matter 的冷原子实现方案
- 把 Gauss 定律完整映射到 bosonic computational basis
- 通过 optical Lieb superlattice 实现，并用 `infinite matrix product states` 给出 adiabatic sweeps 和 quench dynamics 的数值 benchmark

我对它的理解：

- 这篇是典型的“往更高维、往实验可实施方案推进”的文章
- 它非常能说明 Halimeh 未来几年会继续往 higher-dimensional gauge simulators 走

可复现性评估：

- `部分可复现`

具体来说：

- 理论 mapping：`可复现`
- 小规模 benchmark：`勉强可做`
- 文章想强调的大尺度 2D 可实施性：`短期不适合作为你的第一手复现目标`

复现难度：

- mapping 与小模型验证：`中等`
- 接近原文的 iMPS benchmark：`很难`

建议工具：

- 先做解析映射与小格点 ED
- 再考虑 tensor network

我会不会把它当第一批复现：

- 不会
- 这篇更适合作为“路线标记”，告诉你他要去哪里

### 2.7 Quantum many-body scarring in a non-Abelian lattice gauge theory

时间：

- Phys. Rev. Research 7, 013322
- published `2025-03-27`

核心内容：

- 论文给出 non-Abelian lattice gauge theory 中 robust quantum many-body scarring 的证据
- 强调某些低实验开销的积态淬火后，可以看到长寿命振荡、fidelity revival，以及和 meson / baryon-antibaryon 激发相关的非阿贝尔特征
- 文章页面显示方法关键词里同时出现了 `Exact diagonalization` 和 `Matrix product states`

我对它的理解：

- 这篇说明 Halimeh 不只是做 Abelian gauge theory
- 他在明显往 non-Abelian 和更高结构复杂度推进

可复现性评估：

- `可以做有限尺寸复现`

复现难度：

- 小系统 scar dynamics：`中等到偏难`
- 接近论文完整层级：`偏难`

建议工具：

- ED 起步
- 再逐步上 MPS

我会不会把它当第一批复现：

- 不会
- 但如果你目标是往 non-Abelian LGT 走，这篇会比一般 DQPT 文章更值得提前读

### 2.8 A universal framework for the quantum simulation of Yang-Mills theory

时间：

- Communications Physics 9, 67
- published `2026-02-19`

核心内容：

- 这篇不是 DQPT paper，而是更高层的框架论文
- 核心主张是：用 orbifold lattice formulation 把任意 gauge group 和维度的 Yang-Mills 理论都压成统一且更易数字量子模拟的 Hamiltonian 形式
- 文中强调只需标准门操作，并给出 time evolution 的资源估计

我对它的理解：

- 这篇几乎直接告诉你 Halimeh 的野心已经不再局限在 1D Abelian dynamics
- 目标是通向普适的 Yang-Mills quantum simulation framework

可复现性评估：

- `不适合当第一篇“物理现象复现”`

但有两个层面可复现：

- 小规模电路构造与资源估计：`可复现`
- 文章真正想宣传的通用框架价值：`更像方法学与架构工作，不是简单跑数值图`

复现难度：

- 小电路验证：`中等`
- 完整框架级复现：`很难`

建议工具：

- 量子电路模拟器
- 符号推导与 Hamiltonian 映射

我会不会把它当第一批复现：

- 不会
- 它更适合做“路线研判”，不适合做“快速起手复现”

### 2.9 Anatomy of dynamical quantum phase transitions

时间：

- Phys. Rev. Research 5, 033090
- published `2023-08-08`

核心内容：

- 这篇虽然不是最新，但我还是把它放进来
- 因为它仍然是读 Halimeh 这条线的最好入口之一
- 文章讨论 global quench 下不同类型 DQPT 的结构，并把其中一类 periodic DQPT 和 Landau order parameter 的零点直接联系起来

我对它的理解：

- 这篇像是 Halimeh 在 DQPT 本体论上的“说明书”
- 后面的很多扩展工作，都是在这个基础上往外走

可复现性评估：

- `适合复现`

复现难度：

- `中等`

建议工具：

- 先用有限链 ED 复现定性结构
- 再决定要不要往更大尺寸或 MPS 推

我会不会把它当早期复现：

- 会
- 如果你想先把“他到底怎么理解 DQPT”这件事吃透，这篇很合适

## 3. 哪些最值得你现在就复现

如果按“成功率高、物理信号清楚、和 Halimeh 主线关系强”来排，我建议：

### 第一梯队

- `Unifying finite-temperature dynamical and excited-state quantum phase transitions`  
  原因：模型友好，计算成本低，最容易做出完整闭环

- `Mass-assisted local deconfinement in a confined lattice gauge theory`  
  原因：1D、物理命题清晰、和他未来主线高度一致

### 第二梯队

- `Anatomy of dynamical quantum phase transitions`  
  原因：是 DQPT 理论入口，但可能要更耐心地区分不同类型定义

- `Hilbert space fragmentation at the origin of disorder-free localization in the lattice Schwinger model`  
  原因：很适合你从 DQPT 旁边切入 Halimeh 的非热化主线

### 第三梯队

- `Suppressing nonperturbative gauge errors in the thermodynamic limit using local pseudogenerators`  
  原因：如果你偏量子计算会升到第二梯队；如果你偏 many-body numerics，则放后面

- `Probing confinement through dynamical quantum phase transitions`  
  原因：重要，但不适合第一枪

### 暂时不建议作为第一复现

- `Large-scale 2 + 1D U(1) gauge theory with dynamical matter in a cold-atom quantum simulator`
- `A universal framework for the quantum simulation of Yang-Mills theory`

## 4. 直接给你一个复现路线

如果你想沿着 Halimeh 这条线真正动手，我建议顺序是：

1. `LMG + finite-temperature DPT / ESQPT`
2. `1D Z2 lattice gauge theory + local deconfinement`
3. `DQPT taxonomy / Anatomy`
4. `Schwinger model fragmentation`
5. `confinement through DQPT` 的 1D 部分

这么排的原因：

- 从低门槛模型起步，先把非平衡相变的数值工作流跑顺
- 再进入 1D gauge theory
- 最后再挑战 Halimeh 近年最有代表性的“大题目”

## 5. 我现在给你的直接建议

如果你问我“下一篇该复现哪篇”，我的答案是：

- 如果你要最稳：`2024 PRR on finite-temperature DPT / ESQPT`
- 如果你要最贴近他未来主线：`2025 PRB on mass-assisted local deconfinement`
- 如果你要最贴近 DQPT 本体：`2023 PRR Anatomy of DQPT`

## 6. 来源

- Halimeh MPQ group page  
  https://www.mpq.mpg.de/7009415/halimeh

- Probing confinement through DQPTs, accepted 2025-07-24  
  https://journals.aps.org/prresearch/accepted/10.1103/rnv5-f32k

- Unifying finite-temperature dynamical and excited-state quantum phase transitions, published 2024-11-01  
  https://journals.aps.org/prresearch/abstract/10.1103/PhysRevResearch.6.043080

- Mass-assisted local deconfinement in a confined lattice gauge theory, published 2025-07-01  
  https://journals.aps.org/prb/abstract/10.1103/mfg2-t6gb

- Hilbert space fragmentation at the origin of disorder-free localization in the lattice Schwinger model, published 2025-04-18  
  https://www.nature.com/articles/s42005-025-02039-8

- Suppressing nonperturbative gauge errors in the thermodynamic limit using local pseudogenerators, published 2025-03-18  
  https://www.nature.com/articles/s42005-025-02035-y

- Large-scale 2 + 1D U(1) gauge theory with dynamical matter in a cold-atom quantum simulator, published 2025-07-02  
  https://www.nature.com/articles/s42005-025-02144-8

- Quantum many-body scarring in a non-Abelian lattice gauge theory, published 2025-03-27  
  https://journals.aps.org/prresearch/abstract/10.1103/PhysRevResearch.7.013322

- A universal framework for the quantum simulation of Yang-Mills theory, published 2026-02-19  
  https://www.nature.com/articles/s42005-025-02421-6

- Anatomy of dynamical quantum phase transitions, published 2023-08-08  
  https://journals.aps.org/prresearch/abstract/10.1103/PhysRevResearch.5.033090

- Cold-atom quantum simulators of gauge theories, review, published 2025-01-15  
  https://www.nature.com/articles/s41567-024-02721-8
