# 从区分时间到操作成本 · 实验材料

[报告](../README.md) · [有限实例](../04-有限模型.md) · [还原与运行](../../实验/README.md)

在仓库根目录按[还原说明](../../实验/README.md)运行 `python restore.py 本次`。还原后在 `复算/本次` 目录使用以下脚本与数据。

## 程序和输入

[源码与运行文件](源码.md)　lab-template.html、model.py、test-lab.cjs、test_inverse.py

## 完整数表和输出

- [results.json](数据/results.json.md)

## 本次实验的复算方式

Python 3.10 或以上，无需安装第三方包。在还原目录中依次运行下列命令，保持断言开启。

```bash
python model.py
python test_inverse.py
```

第一条命令生成完整数表和可离线打开的 lab.html。第二条检查 28,080 种三点配置。安装 Node.js 后可另运行 `node test-lab.cjs`，检查 2,176 组操作与预算设置及 7 组课程约束。程序会遍历 177 条学习路径，按 360 个均匀世界计算条件熵和条件惊讶量方差。

## 数表字段


| 字段 | 内容 |
| --- | --- |
| S3.H 与 S3.A3 | 非正规和正规陪集模型，含成本、位移、差额、分层和商乘法检查 |
| operations.upper | 允许全部操作作为按钮时的逐操作上端点 |
| fixed_generators.bounds | 已知原始生成集时的逐操作精确相容区间 |
| C3 与 C4_jump | 三点可辨识例和四点不连续例，四点例的费用须除以 10 |
| V4 与 Aff5 | 三个二元商的联合信息及五次单位根作用的误算统计 |
| derived | 三、四、五次对称群导列。orders 不重复最后的稳定项，stationary 单独记录 |
| learning | 先修下集、预算边界、课程最优路径、校准常数与时间能量前沿 |
| learning.step_statistics | 键为按字母排序的已学项目与下一行动，值为条件熵和条件惊讶量方差 |
| kernel_checks | 三点信息核复合检查次数 |

课程的先修条件、执行时间、学习时间与能量分别在 `req`、`execution` 和 `actions` 中。若改写示例设定，请同步更新对应的预期值断言和网页图表轴范围。
