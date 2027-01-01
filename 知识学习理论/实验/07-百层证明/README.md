# 百层证明 · 实验材料

[研究笔记](../../HuST-07.md) · [还原与运行](../../../实验/README.md)

在仓库根目录按[还原说明](../../../实验/README.md)运行 `python restore.py 07`。还原后在 `复算/07` 目录使用以下脚本与数据。

[旧版完整压缩包](https://github.com/299792458-Feynman/HuST/blob/40dc13383a1c554108fd56e55c8355dcc472c10e/知识学习理论/experiments/HuST-07-experiments.zip) 仅用于核对历史快照。

## 程序和输入

[源码与运行文件](源码.md)　base.py、bound.py、discover.py、extra.py、reader.py、requirements.txt、route.py、run.sh、semantic.py、test.cjs、verify.py

## 完整数表和输出

- [actions.csv](数据/actions.csv.md)
- [annotate.tsv](数据/annotate.tsv.md)
- [audit.json](数据/audit.json.md)
- [candidates.csv](数据/candidates.csv.md)
- [certified.json](数据/certified.json.md)
- [exact.json](数据/exact.json.md)
- [layers.csv](数据/layers.csv.md)
- [portfolios.json](数据/portfolios.json.md)
- [probes.csv](数据/probes.csv.md)
- [route_bounds.csv](数据/route_bounds.csv.md)
- [routes.json](数据/routes.json.md)
- [semantic.csv](数据/semantic.csv.md)
- [text_pairs.csv](数据/text_pairs.csv.md)
- [text_triangles.csv](数据/text_triangles.csv.md)

## 百层证明的输入与阅读页

原始输入 source.html 由还原脚本从指定的 Git 历史对象读取并核验。reader.py 可重新生成交互阅读页。原文、重读版和自测已合并到[五次方程](../../../五次方程/README.md)。

## 原实验说明

## HuST 07　复算说明

本包保留输入快照、人工标注和已跑出的结果。先读 HuST-07.md，阅读原文及对照路线可直接打开 HuST-07.html。

在 Python 3.12 和 NumPy 2.3.5 测试，需 NumPy 2 以上。可选 Node.js 用于检查导航。使用 Bash 时，在此目录运行

```bash
python -m pip install -r requirements.txt
bash run.sh
```

如无 Bash，依次运行 discover.py、route.py、bound.py、extra.py、semantic.py、verify.py、reader.py。输出覆盖包内同名实验结果。原文以 Git blob SHA-1 核验，未使用网络。若要改图，请先复制目录。verify.py 中最后的固定答案断言用于原样复现，改图后应检查新结果。路由脚本中固定的 5 对回看约束和两处远距先借也只适合这份标注。

### 文件与解释

- source.html 是原网页快照，原站其他页面的外链没有随包下载。annotate.tsv 每行依次为原编号、直接前提和本次标的局部目标，短横线表示无前提。base.py 解析。layers.csv 中 back 为 0 表示无回看，prevF 是网页给出的上一层主线数值，0 用于没有对应记录的行。正文去除 HTML 标签后上下标会展平，精读以阅读页为准。
- discover.py 输出 portfolios.json，每行一个参数情形，base 是 54 种网格。选取 budget 12、horizon 24、price 8 查看主结果。group、field、links、alternative 和 prefix 分别为群论先验、域论先验、回看、改图和留出。candidates.csv 的 fee 是输出个数，learning 为学习费用，future 是单独选择时 99 题合计省步。probes.csv 给出逐题开销。
- route.py 输出 routes.json，第一项是原序，末项是先补依据版，中间为不同权重的探索性版本。bound.py 生成 certified.json 和 route_bounds.csv。列 upper 是用原词元统计推得的上界，非重新分词值。gap 统计内部依赖的总跨度，debt 是提前使用距离的总和，peak_live 是仍有后续用途的节点数峰值。
- extra.py 生成 text_pairs.csv、text_triangles.csv（前三元组至第 100 名）、actions.csv 和 audit.json。only_final 项单独按只做第 100 题的 24 次收益计。early 下的 value 是前段训练净值。
- semantic.py 输出 semantic.csv。tag 用竖线分开各组。整数是事后用各反应行在输入 1 上的输出加的名字。verify.py 对 99 题主结果和九次模型三种设定做精确数值比较，生成 exact.json。
- reader.py 用原正文和路线结果生成阅读页，20 条自测为另写的教学内容。test.cjs 用最小 DOM 模拟验证三个次序、前后链接和跳转，没有做浏览器截图测试。
