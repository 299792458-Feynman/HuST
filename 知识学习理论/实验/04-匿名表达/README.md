# 匿名表达 · 实验材料

[研究笔记](../../04.md) · [还原与运行](../../../实验/README.md)

在仓库根目录按[还原说明](../../../实验/README.md)运行 `python restore.py 04`。还原后在 `复算/04` 目录使用以下脚本与数据。

[旧版完整压缩包](https://github.com/299792458-Feynman/HuST/blob/40dc13383a1c554108fd56e55c8355dcc472c10e/知识学习理论/experiments/latent_knowledge.zip) 仅用于核对历史快照。

## 程序和输入

[源码与运行文件](源码.md)　holdout.py、infer.py、test.py、world.py

## 完整数表和输出

- [algebra_all_0.npz](数据/algebra_all_0.npz.md)
- [algebra_all_1.npz](数据/algebra_all_1.npz.md)
- [algebra_bundles_0.npz](数据/algebra_bundles_0.npz.md)
- [algebra_bundles_1.npz](数据/algebra_bundles_1.npz.md)
- [holdout.txt](数据/holdout.txt.md)
- [log.txt](数据/log.txt.md)
- [normal_all_0.npz](数据/normal_all_0.npz.md)
- [normal_all_1.npz](数据/normal_all_1.npz.md)
- [normal_bundles_0.npz](数据/normal_bundles_0.npz.md)
- [normal_bundles_1.npz](数据/normal_bundles_1.npz.md)
- [results.json](数据/results.json.md)
- [topology_all_0.npz](数据/topology_all_0.npz.md)
- [topology_all_1.npz](数据/topology_all_1.npz.md)
- [topology_bundles_0.npz](数据/topology_bundles_0.npz.md)
- [topology_bundles_1.npz](数据/topology_bundles_1.npz.md)

## 原实验说明

## 从匿名响应恢复表达结构
Python 3.10+，依赖 numpy scipy。在本目录依次运行 python test.py 和 python holdout.py。log.txt 与 holdout.txt 是本次输出。不要使用 python -O，验证使用 assert。
infer.py 的 infer(raw) 只读取匿名响应矩阵。行是给定表达，列为请求表达。二者独立置乱，分别随机重复19和23项。模拟同义表达具有完全相同的受控语义。all 包含所有表达组合；bundles 删除全部单项表达。0/1 是训练前/后。npz 的 responses 是输入；row_key、col_key 只供事后审计。world.py 保存基准和群论、根追踪计算；test.py 负责生成、核验、两次带噪重排和不可辨识反例。测试规则以 [来源掩码,新增位掩码,成本] 输出，实际目标为二者按位或；新增位在受限接口下不一定能独立表达。最低位为 a。results.json 中的 history 是训练历史，模拟第2次后切换，找差值最大的任务，不证明真实学习发生。
holdout.py 仅获得零成本矩阵，并调用接口查询单项非零成本，不查看其余数值。它在完整布尔表达、单输出无副作用的正成本模型中工作。所有成本为模拟单位。主实验核对全矩阵重构，留出实验核对未读取的正值。两次带噪运行均有界于 0.49，基于整数取整；不表示统计置信度。
### 证书语义（独立问题允许单独提供任意已验证中间结论）
normal：a,b 分别检查 (12),(1234) 保持 V4，c 检查它们生成 S4，d 两者生成的群保持 V4，e 整个 S4 保持 V4，f 正规。训练加 c→e（将本题生成元检查与推广封装）。
algebra：a 对称有理函数固定域，b 一般五次伽罗瓦群 S5，c 计算 S5 导群 A5，d 证明 S5 导出列不终止，e 目标群不可解，f 根式可解要求群可解，g 矛盾。训练加 空→d。
topology：a 无碰撞根配置到系数的覆盖，b 相邻交换闭路可实现，c 根单值群 S5，d 单层根式在下层返回的路径上给出循环相位，e 逐层交换子消除有限根式塔，f 若存在根式公式则该 S5 作用必须在某阶导出群消失，g S5 导出列保留 A5，h 矛盾。训练加 a→c。默认在复数一般位置避开辅助分支和极点，使用小扰动及覆盖理论。程序追踪四条相邻交换和一条交换子闭路，并枚举有限群。未形式化证明覆盖、固定域及根式塔定理。计算只验证编码后的规则及这些子步骤。
参考 https://arxiv.org/abs/2006.02978 , https://arxiv.org/abs/1503.09025 , https://arxiv.org/abs/2309.07806 , https://arxiv.org/abs/2202.09989 , https://www.jmilne.org/math/CourseNotes/FT.pdf , https://www.math.ru.nl/~mueger/THESES/Mereyn_Vrij_Bachelor_2022.pdf
本次不采用前一实验的已知原子查询算法，沿用其三个真值生成模型。主要文献 https://arxiv.org/abs/1503.06647 https://arxiv.org/abs/1302.4370 https://arxiv.org/abs/2007.06031 https://arxiv.org/abs/2104.02143
