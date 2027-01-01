# 实验源码与离线交互页

[复算说明](../README.md) · [实验数据](../数据/README.md)

- [recover.py](recover.py.md)　从后继状态探针和联合预算问答恢复操作表，运行问题树、噪声、学习路径与穷举实验。
- [anonymous.py](anonymous.py.md)　仅用最终输出列反演最大相容系统，另用深度搜索核验五元最优题数。
- [selectors_test.py](selectors_test.py.md)　枚举每列的最优提升，计算全部能力极小解释。
- [pair_test.py](pair_test.py.md)　比较整体平移与单点变换，检查单点和两点实验的识别能力。
- [verify.py](verify.py.md)　无需调用模拟器，直接利用导出的表核查历史答案、复合表和问题树。
- [demo.html](demo.html.md)　离线交互实验室，包含四人辨识、111 张成本表与隐藏缩放三个实验。还原后可直接用浏览器打开。
