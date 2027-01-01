# HuST｜从自然性恢复到操作成本的可辨识性

对 [《知识的数学结构》](https://github.com/299792458-Feynman/HuST/blob/main/%E7%9F%A5%E8%AF%86%E7%9A%84%E6%95%B0%E5%AD%A6%E7%BB%93%E6%9E%84.html) 第 3—10 节的数学补论

本文仅以该文件为理论底稿，读取的 GitHub blob 为 `9bb14efb0ef0d43a65e5c7c2f950427f6b504f47`。下列定理在本文明确给定的模型内推导。文献列在文末，尚未建立首创性主张。数值例子用于检验数学命题，未采集真人数据。

## 研究结论

第 4 节的最小商刻画在允许任意长后续操作时必须保留的差别。引入第 6、7 节的个人调用成本以后，可以追问每个差别最早在哪个预算下显现。这个问题有两种相反方向的计算。

- 从操作到表现，可以唯一算出全部预算下的最小表达，以及一个操作在这些表达之间所需的最小预算位移。
- 从表现到操作，即使知道所有预算下的完整分区，一般也只能确定成本下界。利用最短路的等号条件，可以列出与表现相容的全部精简操作库。
- 若另能测出每个指定语义操作的最小实现成本，有限、严格正成本的情形存在唯一的不可删操作库。这个结论依赖实验测到什么量。

这三点同时回答原文结尾的三个问题。下文中的“最小”始终注明比较的对象。

## 1 先区分三种压缩

| 原文位置 | 压缩掉什么 | 应保留什么 | 数学对象 |
|---|---|---|---|
| 第 3—5 节 | 情境间无关的区别 | 指定操作后的观察 | 行为商 |
| 第 6—7 节 | 同一操作的冗长实现 | 指定语义与最小实现成本 | 加权范畴 |
| 第 7—9 节 | 成本超过预算的检验 | 每个预算下仍可发现的差别 | 一族相互细化的分区 |

第 3 节的任意函子分解序与第 8 节随机变量的可恢复序需要一条桥梁。以下把表达限制为同一有限集合上的满射，允许集合映射作解码，概率分布取满支撑。此时可恢复、分区细化和条件熵为零三者等价。若解码还必须是某类合法程序或结构同态，熵为零本身不能证明存在这样的解码。

## 2 无预算的最小补充有一个泛性质

取小范畴 $\mathcal C$ 表示带类型的操作，函子 $F:\mathcal C\to\mathbf{Set}$ 给出每个类型的情境及操作的具体作用。初始观察只是一族函数 $o_A:F(A)\to Y_A$。令 $J:\mathcal C_{\rm disc}\to\mathcal C$ 为保留对象的离散子范畴嵌入，将 $Y$ 看成离散子范畴上的函子。

**定理 1**　右 Kan 扩张把这一族尚无更新规则的观察送到一个有更新规则的函子

$$
R(A)=(\operatorname{Ran}_JY)(A)
=\prod_{u:A\to B}Y_B.
$$

对 $f:A\to A'$，$R(f)$ 将元组 $z$ 变为 $(z_{v\circ f})_{v:A'\to B}$。由伴随 $J^*\dashv\operatorname{Ran}_J$，观察族对应的自然变换为

$$
\beta_A(x)=\big(o_B(F(u)x)\big)_{u:A\to B}.
$$

取逐点像 $Q(A)=\operatorname{im}\beta_A$。则 $F\twoheadrightarrow Q$ 是能够读出原观察的最粗自然商，在商映射相容的唯一同构意义下唯一。

**证明**　上述公式直接给出 $R(f)\beta_A=\beta_{A'}F(f)$，故像在更新下封闭。恒等态射坐标读出初始观察。任取另一个逐点满射的自然变换 $p:F\twoheadrightarrow P$，且 $o_A=e_Ap_A$。若 $p_A(x)=p_A(y)$，则任意 $u:A\to B$ 下有

$$
o_B(F(u)x)=e_BP(u)p_A(x)=e_BP(u)p_A(y)=o_B(F(u)y).
$$

故 $p_A(x)\mapsto\beta_A(x)$ 良定义，给出唯一的自然满射 $P\twoheadrightarrow Q$。满射性保证唯一。证毕。

右 Kan 扩张装下所有形式可能的答案，取像删除不可能由真实情境产生的答案。这里的结论与自动机函子化最小化和抽象解释的最小完备细化有关 [1,2]。它唯一确定的是需要保留哪些差别。不同的概念命名、坐标选择和教学顺序仍可能表达同一商。

## 3 给观察加预算后，操作会移动分层

以下先取一个对象的情形。设 $X$ 为有限情境集，$o:X\to Y$ 为即时观察，$\mathcal B$ 为有限个确定性全函数 $a:X\to X$，每次调用的成本 $c(a)>0$ 与输入无关。允许重复调用，按串行加法计费，空操作成本为零。相同函数的不同实现按函数外延相等合并。固定个人学习状态，省略下标 $s$。

用 $C(f)$ 表示实现整个函数 $f$ 的最小成本，不可实现时记为 $\infty$。有限性和正成本保证可实现时最小值达到。对 $b\ge0$ 定义

$$
P_b(x)=\big(o(u(x))\big)_{C(u)\le b},
\qquad
Q_b=\operatorname{im}P_b.
$$

不同操作库的元组坐标可能不同，比较时只比较它们在 $X$ 上诱导的分区。$P_b$ 是能回答每个成本不超过 $b$ 的指定检验的最粗表达，证明与定理 1 相同，只需逐坐标因子分解。预算限制的是单项检验，得到整张答案表的总成本另计。

若 $b'\ge b$，有唯一投影 $Q_{b'}\to Q_b$。若 $C(f)=r<\infty$，则有唯一函数

$$
\bar f_b:Q_{b+r}\longrightarrow Q_b,\qquad
\bar f_b P_{b+r}=P_b f .
$$

因为 $C(u\circ f)\le b+r$ 对所有 $C(u)\le b$ 成立。这些函数与预算投影相容。对 $g$ 的成本 $t$，按预算上界 $r+t$ 计，复合由 $\bar g_b\bar f_{b+t}$ 给出。若 $C(gf)<r+t$，则先投影到 $Q_{b+C(gf)}$ 可得到同一结果。

因此固定预算下，一般不能要求每个操作在同层闭合。自然的对象是逆向投影组成的函子 $Q:[0,\infty)^{\rm op}\to\mathbf{Set}$，态射可以携带预算位移。相关背景见加权范畴、分级语义和广义持久性 [3–5]。

## 4 同一个量的三种计算方法

记 $p=(x,y)$，$fp=(f(x),f(y))$。定义

$$
\tau(p)=\min\{C(u):o(u(x))\ne o(u(y))\},
\qquad \min\varnothing=\infty .
$$

则 $P_b(x)=P_b(y)$ 当且仅当 $\tau(p)>b$。原文第 4 节的最终等价关系就是 $\tau=\infty$。注意 $\tau$ 大说明更难辨别，故它本身不满足通常距离的对角线约定。

规定 $s\mathbin{\dot{-}} t=\inf\{r\ge0:s\le r+t\}$，特别地 $\infty\mathbin{\dot{-}}\infty=0$。对任意候选函数 $f$，定义

$$
\lambda(f)=\max_{p\in X^2}\big(\tau(p)\mathbin{\dot{-}}\tau(fp)\big).
$$

**定理 2**　令 $\xi$ 为 $X$ 上满支撑的随机输入，则

$$
\begin{aligned}
\lambda(f)
&=\inf\{r\ge0:\ \forall b\ge0,\ P_b f\text{ 可由 }P_{b+r}\text{ 确定}\}\\
&=\inf\{r\ge0:\ \forall b\ge0,\
H(P_b(f(\xi))\mid P_{b+r}(\xi))=0\}\\
&\le C(f).
\end{aligned}
$$

**证明**　若 $\tau(p)\le r+\tau(fp)$，则 $\tau(p)>b+r$ 蕴含 $\tau(fp)>b$，正好是因子分解所需的核包含关系。反过来，若 $\tau(fp)<\infty$，取 $b=\tau(fp)$ 即得必要不等式。若 $\tau(fp)=\infty$，该不等式自动成立。有限满支撑下，条件熵为零等价于全部输入上可确定。先执行 $f$，再执行最便宜的后续检验，给出最后一个上界。证毕。

这里的熵只用来判定是否丢失了必要区别。预算位移仍用操作成本计量。若有限样本上没有观测到反例，不能直接断言总体的条件熵为零。

**几何解释**　选定成本单位 $u_0>0$，定义 $\rho(x,y)=\exp(-\tau(x,y)/u_0)$。因每一层都是等价关系，

$$
\tau(x,z)\ge\min\{\tau(x,y),\tau(y,z)\}.
$$

所以 $\rho$ 是伪超度量，除掉永远不可分的点后成为超度量。令 $\mathrm{Lip}_\rho(f)$ 为满足 $\rho(fx,fy)\le L\rho(x,y)$ 的最小非负常数，若不存在有限常数取无穷，则

$$
\lambda(f)=u_0\log\max\{1,\mathrm{Lip}_\rho(f)\}.
$$

这把加法型操作成本映到乘法型放大率。直接推出 $\lambda(gf)\le\lambda(g)+\lambda(f)$ 和 $\lambda(\mathrm{id})=0$。对全部候选函数保留各自权重，比只保留对象之间的最短距离更有信息。

**一个关键区别**　$\lambda(f)$ 只要求所有预算层上均存在集合意义的解码。它不要求解码由主体会用的操作实现。因此即使 $\lambda(f)=0$，也可能 $C(f)>0$，甚至 $C(f)=\infty$。这正是原文第 8 节“信息确定，但推理困难”的操作版本。

## 5 熟练化何时能被观察到

**定理 3**　保持旧操作和成本不变，新增一个可任意重复调用的操作 $f$，每次成本 $k>0$，新旧区分成本分别为 $\tau'$ 和 $\tau$。则

$$
\boxed{\tau'=\tau\quad\Longleftrightarrow\quad k\ge\lambda(f).}
$$

**证明**　若 $k<\lambda(f)$，存在一对情境满足 $\tau(p)>k+\tau(fp)$。先调用新操作，再使用旧检验，即严格改善。若 $k\ge\lambda(f)$，对每个新旧基本操作 $a$ 都有 $\tau(p)\le c(a)+\tau(ap)$。对任一最终成功区分的操作序列逐步代入，最后一对的 $\tau$ 为零，故该序列成本至少为旧的 $\tau(p)$。旧程序仍可用，故新旧最优值相等。证毕。

这个等价式允许新操作被嵌进任意长的旧程序。只检查新操作能否立刻产生不同输出会遗漏某些情形。对一次加入多个操作，全部新操作都满足各自的旧下界，恰好等价于分区族不变。

若 $f$ 原先已经可实现，则有三个区间。

| 新成本 | 对实现指定 $f$ 的效果 | 对所有预算分区的效果 |
|---|---|---|
| $k\ge C(f)$ | 无改善 | 不变 |
| $\lambda(f)\le k<C(f)$ | 严格改善 | 全部不变 |
| $0<k<\lambda(f)$ | 严格改善 | 至少一层变细 |

任何包含新操作的程序至少花费 $k$，所以新实现成本恰为 $\min\{k,C(f)\}$。中间区间的长度 $C(f)-\lambda(f)$ 量化这组检验可能漏掉的熟练化幅度。

## 6 逆问题怎样精确求解

先假设可选的操作语义是已知的有限集合 $A\subseteq X^X$，允许取所有全函数。假设给定的 $\tau$ 非负，且 $\tau(p)=0$ 恰好对应即时观察已经区分的情境对。定义

$$
U=\{p:0<\tau(p)<\infty\},
$$

对 $0<\lambda(a)<\infty$ 定义

$$
E_a=\{p\in U:\tau(p)=\lambda(a)+\tau(ap)\}.
$$

其余 $E_a$ 为空。每个 $E_a$ 都列出该操作按最低相容正成本收费时，能充当最优检验第一步的情境对。

**定理 4**　操作库 $B\subseteq A$ 及其有限正价格 $c$ 恰好实现所给 $\tau$，当且仅当

$$
c(a)\ge\lambda(a)\quad(a\in B),\qquad
\bigcup_{\substack{a\in B\\c(a)=\lambda(a)}} E_a=U.
$$

**证明**　必要性来自定理 2 和最优序列的第一步。若 $a$ 是某个最优序列的第一步，有 $\tau(p)=c(a)+\tau(ap)$，故该对达到最大差额，且 $\lambda(a)=c(a)$。反之，全部操作的下界排除了更便宜的序列，包括把无穷成本变成有限成本。对每个 $p\in U$ 按覆盖选择第一步，每一步严格降低 $\tau$，在有限集合上必到达零。沿途等式相加即实现 $\tau(p)$。证毕。

**三个推论**

1. 给定候选操作族，存在性等价于所有 $E_a$ 能覆盖 $U$。与 $\tau$ 相容且不可再删的操作库恰好对应包含极小覆盖，每个保留操作的成本必为 $\lambda(a)$。包含极小与元素个数最少应分开。
2. 必须出现的操作恰好是拥有专属情境对的操作，即某个 $p$ 仅属于它的 $E_a$。存在解时，包含极小操作库唯一，当且仅当这些必选操作自身已经覆盖 $U$。因为没有专属情境对的操作可从全体候选集中删去，再精简到一个不含它的极小覆盖。
3. 对多种分开执行的观察实验 $o_j$，要求共享同一组操作与成本。把 $p$ 改成 $(j,p)$，以 $\tau_j$ 计算各自差额，在所有 $j,p$ 上取共同最大值。证明逐字适用。由此可以设计补充实验，专门让原来可相互替换的操作产生不同的最优第一步。

这里反推的是足以生成观测表现的操作库。即使极小库唯一，也无法排除一个人还持有从不进入最优检验的冗余操作。与逆最短路及自动机测试设计的关系见 [6,7]。

## 7 回到第 83 层，求出“必须补充多少”

原文给出 $h(\gamma)=u\gamma$、$g(\gamma)=v\gamma$ 及 $(gh)(\gamma)=g(u)v\gamma$。设 $\gamma\ne0$，记 $\alpha(g)=g(\gamma)/\gamma$。则

$$
\alpha(gh)=\alpha(g)\,g(\alpha(h)).
$$

这是交叉同态或 1-余循环的等式。在根式扩张相应条件下，参见 Kummer 余循环 [8]。不能仅凭普通乘法公式失效就断言存在非零上同调类。余循环是否为余边界是另一个问题。

### 7.1 一般群作用：用正规核算出最小补充

设有限群 $G$ 作用在 $\gamma$ 的轨道上，$H=\operatorname{Stab}_G(\gamma)$。情境是未知的 $g$，即时观察为 $g\gamma$。允许的后续检验是**右乘** $h$ 后读出 $(gh)\gamma$。若改成左乘，则 $(hg)\gamma=h(g\gamma)$ 已可从旧观察更新。复合方向决定是否需要补充。

在预算 $b$ 下令 $S_b=\{h:C(R_h)\le b\}$，其中 $R_h(g)=gh$。定义

$$
H_b=\bigcap_{h\in S_b}hHh^{-1}.
$$

因为 $gh\gamma=g'h\gamma$ 等价于 $g^{-1}g'\in hHh^{-1}$，所以

$$
Q_b\simeq G/H_b .
$$

这里 $G/H_b$ 是左陪集集合，未必是商群。若允许全部右乘，最终得到

$$
H_\infty=\operatorname{Core}_G(H),\qquad
Q_\infty\simeq G/\operatorname{Core}_G(H).
$$

正规核是 $H$ 内最大的正规子群 [9]。所以新表达只需记录 $g$ 在整条轨道上的作用。若所需后续操作仅涉及轨道的一部分，直接使用交集公式，不必额外保存全部单位根上的作用。

对均匀随机的 $g$ 和 $b\le b'$，由陪集等概率得到 [10]

$$
H(P_{b'}\mid P_b)=\log_2[H_b:H_{b'}].
$$

从零预算走到全部操作时，必须补充的条件信息量恰为 $\log_2[H:\operatorname{Core}_G(H)]$。取尽可能少的检验恢复最终商，相当于在有效置换群中寻找一个基，即逐点稳定子平凡的点集 [11]。即时观察已给出一个点时，可把这个点免费计入，另求补充点数。

### 7.2 一个可逐项检查的五元模型

取 $G=\operatorname{AGL}(1,5)$，写 $g(z)=az+v$，其中 $a\in\mathbb F_5^\times$，$v\in\mathbb F_5$，即时观察为 $g(0)=v$。这对应将根写作 $\zeta^z\gamma$，且 $g(\zeta)=\zeta^a$、$g(\gamma)=\zeta^v\gamma$ 的复合律。这里选取全部 20 种仿射变换作示例，未假定原文的一般五次方程具有这个伽罗瓦群。

若右乘平移 $z\mapsto z+t$，情境更新为

$$
T_t(a,v)=(a,v+at).
$$

给定非零 $t$，由两次读数 $v$ 和 $v+at$ 可恢复 $a$。只读 $v$ 时每类有四个情境，所以至少再需一次这样的检验。均匀分布下恰好补充 $\log_2 4=2$ 比特。这里“补充两比特”及“再做一次检验”回答不同问题。

设四位理想化主体各只会一种 $T_t$，每次成本 1。任意两个情境的最小区分成本只取决于它们的 $v$ 是否相等，与 $t$ 无关。每个主体都能通过重复调用生成全部平移。

| 唯一基本操作 | 零预算类别数 | 预算 1 类别数 | 指定实现 $T_1$ 的成本 | 从 $(1,0)$ 调用一次后读数 |
|---|---:|---:|---:|---:|
| $T_1$ | 5 | 20 | 1 | 1 |
| $T_2$ | 5 | 20 | 3 | 2 |
| $T_3$ | 5 | 20 | 2 | 3 |
| $T_4$ | 5 | 20 | 4 | 4 |

成本由 $nt=1\bmod 5$ 的最小正解计算。190 对不同情境中，160 对立即可分，30 对花费 1。四种操作都有 $\lambda(T_t)=1$，四个等号集合均覆盖全部 30 对。

让第四位主体练会成本 1 的 $T_1$。指定任务从 4 步缩至 1 步，全部分区和层熵均保持不变。若实验能强制从 $(1,0)$ 调用其唯一原始操作并保留输出，一次即可区分四个模型。这里增加的是带输入和输出的干预记录；若允许主体任意选择程序，识别结论不再自动成立。

## 8 更强的观察可以恢复哪一层结构

设能得到有限变换幺半群 $M$ 的复合表和每个指定函数的完整最优成本 $C$。设 $C(1)=0$，其余成本有限严格正，且 $C(gf)\le C(g)+C(f)$。定义

$$
B_*=\{f\ne1:\ C(f)< C(g)+C(h)
\text{ 对一切满足 }f=gh,\ g,h\ne1\text{ 的分解成立}\}.
$$

**定理 5**　$B_*$ 配以 $C$ 的限制是唯一的包含极小且保持全部操作实现成本的操作库。

**证明**　若一个操作 $f\in B_*$ 由两步以上最优序列给出，把序列切成第一步及其余步骤。两段均不能实现恒等，否则删掉会严格降低成本。次可加性和最优性迫使两段最优成本之和等于 $C(f)$，矛盾。因此任意保成本库都必须按价格 $C(f)$ 直接提供它。反过来，若 $f\notin B_*$ 且非恒等，则必有取等分解，两因子的最优成本都严格较小。对有限个不同成本值归纳即可得到完全由 $B_*$ 实现的最优序列。证毕。

**谁有权声称自己测到了 $C(f)$？** 只测一道题的最短解题时间，通常允许针对该输入选特制程序。$C(f)$ 要求一个程序在整个定义域实现同一函数。一个理想实验可让同一程序作用于枚举全部输入的元组 $(x_1,\ldots,x_n)$，要求得到 $(f(x_1),\ldots,f(x_n))$。若成本按共同程序的指令计一次，不允许按坐标改用不同程序，该目标的最小成本恰为 $C(f)$。因为两个函数在全部输入上取值相同恰好就是同一函数。对忠实的群作用，可把全部输入缩至一个基。这里提供的是可辨识性充分条件，尚不能据此假设人能并行免费执行任意多次运算。

两种极小库对应两种实验目标。定理 4 保持所有区分任务，定理 5 保持每个指定操作。前者允许多个同样简洁的解释，后者在较强假设下唯一。两者都无法单独判定主体实际上储存了哪些额外记忆或证明。

## 9 研究方向与可证伪预测

**先研究最小实验族。** 对候选操作族 $A$ 与可选观察族 $\mathcal O$，找出代价最小的实验子族，使定理 4 的必选操作覆盖全部待解释情境对。若目标是恢复真实操作成本，还需检查每个目标操作是否在某个实验中达到自身的成本下界，并排除冗余库。更严格的标准是实验映射在给定模型类上单射，或仅差允许的重新命名。主动自动机学习表明查询权限可以决定恢复能力 [12]。

**把学习投入单列。** 在无遗忘、未来只重复执行指定 $f$ 共 $N$ 次的简化场景中，学习一次花费 $L$，执行和学习已换算到共同单位。净收益为 $N(C(f)-k)_+-L$。若未来任务有分布，应对重新优化后的各任务成本减少量取期望。若只用层熵变化衡量收益，第 7.2 节最后的训练会被误估为零。学习状态间的距离 $D$ 仍需给出训练转移以及投入，无法从一个静态分区族直接导出。

**何时才上高阶范畴。** 当要比较同一结论的两份具体证明，保留证明为 1-态射，合法的证明改写为 2-态射。需分别给出竖直复合、水平复合、交换律或相干条件。若改写具有成本，还要说明放入更大证明上下文后成本如何变化。过早把所有语义相同的证明合并会消去这项研究需要的数据。当前第 4—8 节的确定性问题，普通范畴、加权态射和分区过滤已经可以处理。

**表示不变性的边界。** 同步重标记情境、观察值和操作，并保持复合与成本，以上定理中的所有最小值、分区、等号集合和极小库均由相应双射搬运。只保持可生成的函数集合，允许把长程序免费改写成单步，则成本一般改变。仅保持行为商也不能保证操作库相同，第 7.2 节已给出反例。

**经验边界。** 实际答题时间包含决策、误差、搜索和运动时间。有限次测得的最小值通常只能为理论最优值提供上界，不能直接把一次用时解释为 $\tau$。若实际操作依赖情境、会遗忘、可并行共享或价格非正，需另建模型。这里尚未建立原文弥散度约束的心理测量依据。

## 参考文献和对应工具

1. Colcombet & Petrişan. [Automata Minimization: a Functorial Approach](https://lmcs.episciences.org/6213), 2020. Kan 扩张、分解与自动机最小化。
2. Ranzato & Tapparo. [Generalized Strong Preservation by Abstract Interpretation](https://arxiv.org/abs/cs/0401016). 使抽象模型保留指定观察的最小细化。
3. Grandis. [Categories, Norms and Weights](https://eudml.org/serve/224503/accessibleLayeredPdf/0), 2007. 加法成本和乘法放大率。
4. Forster et al. [Quantitative Graded Semantics and Spectra of Behavioural Metrics](https://doi.org/10.4230/LIPIcs.CSL.2025.33), 2025. 分级行为语义。
5. Bubenik, de Silva & Scott. [Metrics for Generalized Persistence Modules](https://arxiv.org/abs/1312.3829). 预算平移与自然变换的相关结构。本文的单向位移不等于一般的双向交错距离。
6. Call. [Inverse Shortest Path Routing Problems in the Design of IP Networks](https://www.diva-portal.org/smash/get/diva2%3A403478/FULLTEXT01.pdf). 最短路势函数与等号边。
7. [Minimizing Characterizing Sets](https://www.sciencedirect.com/science/article/pii/S0167642321000381). 区分自动机状态的测试集问题，与本文反求生成操作库的任务有别。
8. Sharifi. [Group and Galois Cohomology, Chapter 2, Definition 2.5.6](https://math.ucla.edu/~sharifi/notes/groupcoh-ch02.html). Kummer 余循环。
9. [Lecture 05: A general equation for group actions](https://mathweb.ucsd.edu/~asalehig/math200a-17-f-lecture05.pdf). 陪集作用的核。
10. Chan & Yeung. [On a Relation Between Information Inequalities and Group Theory](https://www.mit.edu/~6.454/www_fall_2002/dslun/chan_yeung.pdf), 2002. 均匀群变量和陪集熵。
11. [On Pyber’s base size conjecture](https://arxiv.org/abs/1309.5584). 置换群基与逐点稳定子。
12. Angluin. [Learning Regular Sets from Queries and Counterexamples](https://www.sciencedirect.com/science/article/pii/0890540187900526), 1987. 主动查询条件与模型恢复。

## 附录｜可复核计算

下列 Python 3 程序只用标准库。先对 3 个状态、两个不同基本函数、成本分别任取 1 或 2、三种非平凡二分观察、一个成本为 1 的新增函数做穷举。共 $\binom{27}{2}\times4\times3\times27=113724$ 个配置，其中 30456 个改变了预算分区。再核对五元模型全部 190 对不同情境。断言均通过。穷举核对用于检查公式和边界条件，一般性由上文证明给出。

```python
from itertools import combinations, product
from math import inf
from collections import Counter

def dist(X,o,acts):
    pairs=list(combinations(X,2))
    d={(x,y): 0 if o(x)!=o(y) else inf for x in X for y in X}
    while True:
        cur={p:min([v]+[c+d[a[p[0]],a[p[1]]] for a,c in acts]) for p,v in d.items()}
        if d==cur: return d
        d=cur

def bound(d,a):
    return max([0]+[v-d[a[x],a[y]] for (x,y),v in d.items() if d[a[x],a[y]]!=inf])
X=range(3)
A=list(product(X,repeat=3))
count=changed=0
for acts in combinations(A,2):
    for cs in product((1,2),repeat=2):
        for i in X:
            o=lambda x: int(x==i)
            old=list(zip(acts,cs))
            d=dist(X,o,old)
            for f in A:
                r=bound(d,f)
                new=dist(X,o,old+[(f,1)])
                assert (new!=d)==(1<r)
                count+=1
                changed+=int(new!=d)
print('3 states checks, changed',count,changed)
Y=list(product(range(1,5),range(5)))
o=lambda x:x[1]
T={t:{(a,v):(a,(v+a*t)%5) for a,v in Y} for t in range(1,5)}
tables=[]
for t in T:
    d=dist(Y,o,[(T[t],1)])
    tables.append(d)
    print('t, pairs, lower bounds, cost T1, response on (1,0)',t, Counter(d[x,y] for x,y in combinations(Y,2)),[bound(d,a) for a in T.values()], next(i for i in range(1,5) if i*t%5==1),o(T[t][1,0]))
    assert len({(o(x),o(T[t][x])) for x in Y})==20
    assert dist(Y,o,[(T[t],1),(T[1],1)])==d
assert all(x==tables[0] for x in tables)
```
