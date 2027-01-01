# 最小补充 · 实验材料

[研究笔记](../../HuST-05.md) · [还原与运行](../../../实验/README.md)

在仓库根目录按[还原说明](../../../实验/README.md)运行 `python restore.py 05`。还原后在 `复算/05` 目录使用以下脚本与数据。

[旧版完整压缩包](https://github.com/299792458-Feynman/HuST/blob/40dc13383a1c554108fd56e55c8355dcc472c10e/知识学习理论/experiments/HuST-05-experiments.zip) 仅用于核对历史快照。

## 程序和输入

[源码与运行文件](源码.md)　discovery.py、exhaustive.py、verify.py

## 完整数表和输出

- [action.csv](数据/action.csv.md)
- [audit.json](数据/audit.json.md)
- [cards.csv](数据/cards.csv.md)
- [certificates.json](数据/certificates.json.md)
- [discovery.json](数据/discovery.json.md)
- [motion_partitions.csv](数据/motion_partitions.csv.md)
- [motion_programs.csv](数据/motion_programs.csv.md)
- [motion_repairs.csv](数据/motion_repairs.csv.md)
- [results.json](数据/results.json.md)
- [subgroups.csv](数据/subgroups.csv.md)
- [word_search.csv](数据/word_search.csv.md)

## 复算

研究笔记保留了参数、方法和校验条件。请在还原目录中依次运行以下命令。

```bash
python verify.py
python discovery.py
python exhaustive.py
```
