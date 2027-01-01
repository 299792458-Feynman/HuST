# 多前提盲重建 · 实验材料

[研究笔记](../../03.md) · [还原与运行](../../../实验/README.md)

在仓库根目录按[还原说明](../../../实验/README.md)运行 `python restore.py 03`。还原后在 `复算/03` 目录使用以下脚本与数据。

[旧版完整压缩包](https://github.com/299792458-Feynman/HuST/blob/40dc13383a1c554108fd56e55c8355dcc472c10e/知识学习理论/experiments/blind_horn_reconstruction.zip) 仅用于核对历史快照。

## 程序和输入

[源码与运行文件](源码.md)　run.py

## 完整数表和输出

- [results.json](数据/results.json.md)

## 原实验说明

## 多前提盲重建
运行 Python 3.10+，安装 numpy 和 scipy，在可写目录执行 python run.py。脚本重生成 results.json。所有成本均为模拟单位，非实测认知时间。
learn(n,ask) 只接收证书数和查询函数。假设每条规则最多两个前提、单输出、正整数成本、证书可共享。候选按成本和前提数递增，跳过已有子集成本为1的查询。dist 在集合格上向前松弛，再取超集最小值。验证器另外持有完整真值。witnesses 逐项检验通用下界的反例，所有直接成本为4到7，任意两步至少8。
JSON 各案例数组为训练前、后。每个字母按顺序占一个二进制位，a=1,b=2,c=4,ab=3,空集=0。规则为 [前提掩码,目标位,成本]。hidden 是生成规则，recovered 是规范规则，queries 是实际查询记录。joint_cost[S][T] 为从 S 达到至少 T 的最小累计代价。history 为按训练次数 0、1、2、3 取现在和再训练一次的成本。模拟器可重置，训练两次后切换，算法通过前五个训练前缀的学习结果选探针。每个快照100次独立噪声实验，另做一次置换检验。没有假设能从任意无界历史证明收敛。
### 证书语义（独立问题允许单独提供任意已验证中间结论）
normal：a,b 分别检查 (12),(1234) 保持 V4，c 检查它们生成 S4，d 两者生成的群保持 V4，e 整个 S4 保持 V4，f 正规。训练加 c→e（将本题生成元检查与推广封装）。
algebra：a 对称有理函数固定域，b 一般五次伽罗瓦群 S5，c 计算 S5 导群 A5，d 证明 S5 导出列不终止，e 目标群不可解，f 根式可解要求群可解，g 矛盾。训练加 空→d。
topology：a 无碰撞根配置到系数的覆盖，b 相邻交换闭路可实现，c 根单值群 S5，d 单层根式在下层返回的路径上给出循环相位，e 逐层交换子消除有限根式塔，f 若存在根式公式则该 S5 作用必须在某阶导出群消失，g S5 导出列保留 A5，h 矛盾。训练加 a→c。默认在复数一般位置避开辅助分支和极点，使用小扰动及覆盖理论。程序追踪四条相邻交换和一条交换子闭路，并枚举有限群。未形式化证明覆盖、固定域及根式塔定理。计算只验证编码后的规则及这些子步骤。
参考 https://arxiv.org/abs/2006.02978 , https://arxiv.org/abs/1503.09025 , https://arxiv.org/abs/2309.07806 , https://arxiv.org/abs/2202.09989 , https://www.jmilne.org/math/CourseNotes/FT.pdf , https://www.math.ru.nl/~mueger/THESES/Mereyn_Vrij_Bachelor_2022.pdf
