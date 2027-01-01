# 知识结构可重构性 · 实验与还原

[研究目录](../README.md) · [完整报告](../研究报告/README.md) · [程序和交互页](源码/README.md) · [数据与逐题记录](数据/README.md)

## 如何使用

下载或克隆完整仓库。将本页末尾的 Python 代码保存为仓库根目录下的 `restore_inverse.py`。运行时使用 Python 3.10 或更高版本，只需标准库。已在 Python 3.12.14 上验证。

```bash
python restore_inverse.py --check
python restore_inverse.py
```

第一条命令只校验。第二条还原到 `复算/知识结构可重构性`。脚本会先核验全部 53 份文件的 SHA-256，再创建新目录，不会覆盖已有复算成果。这个还原脚本也负责合并按题号拆分的大型数据文件，与仓库中早期实验的还原脚本各自独立。

- 想浏览互动实验，可在还原目录中直接打开 `demo.html`。
- 想检查已保存的 253,397 条预算答复，可在还原目录中只执行 `python verify.py`。
- 想重新计算，在还原目录中依次运行下列命令。重算会更新还原目录下的 `data` 文件，保留程序断言。

```bash
python recover.py
python anonymous.py
python selectors_test.py
python pair_test.py
python verify.py
```

运行 `python recover.py --ask single` 进入四人辨识，`python recover.py --ask p5` 进入 111 张最优成本表的提问树。两者均假设候选类正确且回答无误。直接回答 y 或 n。

## 实验接口和适用范围

* `anonymous.infer(P,Y,read,accept,H)` 接收制备名、输出字母表、当前读数函数和联合预算函数。后者输入一组“制备名与目标输出”和一个预算，判断同一个匿名方案能否满足它们。P 必须覆盖目标情境，可以有重复。测试中的输出列未知，行状态、变换与复合表由算法生成。
* `recover.discover(preps,probes,read,can,H)` 中 read 接收制备名和外部探针串。can 接收“制备名与目标后继行码”的序列、后缀集和预算。探针要能分离所需状态，或至少保证全部待测操作可下降到所得商。输入中没有模拟器的真变换库。预设的外部试验端口不意味着了解内部操作。
* 两个恢复器均使用已校准的有限正整数最优成本上界 H。模拟为 32。恒等操作为零。未知动作长度、学习中漂移、输入相关成本和任意缺失读数均需要单独建模。
* 实验不含真人数据。有限题数保证以共同方案可检验、稳定重置和最优性接口为条件。一名受试者尝试失败，不能据此判断预算内无解。请勿把演示页当成真人诊断量表。

## 数据说明

[数据目录](数据/README.md)按实验列出 40 份原始输出。作用均以像元组表示，状态编号从 0 起。`compose_row_after_column[i][j]` 为先做 j 再做 i 的态射编号。审计记录中的 1 表示可在给定预算内实现。`exhaustive.csv` 中 `singletons` 统计面向任意正成本系统的唯一数据类数，`restricted_singletons` 则限制在枚举范围内。

还原后的 `sources.csv` 与 `search-log.csv` 分别保存参考文献与查询记录。`HuST-inverse.tex` 及 `refs1.tex` 至 `refs4.tex` 是可编译的[排版源文件](../研究报告/排版源文件/README.md)。

[研究所用的理论原文](https://github.com/299792458-Feynman/HuST/blob/6a19e622bc999d23e194af386d475d554c8a12b2/知识的数学结构.html)的 SHA-256 为 `7E242C2F9054B344F1924E77F8A3A81638A32E53E57DACDD73F24047E0821FA8`。

## 还原脚本

```python
"""在 HuST 仓库根目录运行 python restore_inverse.py。只还原文件，不执行所还原的代码。"""
import hashlib, json, re, sys
from pathlib import Path

root = Path(__file__).resolve().parent
source = root / '知识结构可重构性'
target = root / '复算' / '知识结构可重构性'
entries = {}
for md in sorted(source.rglob('*.md')):
    txt = md.read_text(encoding='utf-8')
    for meta, body in re.findall(r'<!-- hust-inverse (.+?) -->\n\n\x60{3}\w*\n(.*?)\n\x60{3}(?:\n|$)', txt, re.S):
        spec = json.loads(meta)
        key = spec['name']
        if not re.fullmatch(r'(?:data/)?[A-Za-z0-9][A-Za-z0-9_.-]*',key):
            raise ValueError(key)
        n = spec.pop('part',0)
        original, pieces = entries.setdefault(key,(spec,{}))
        if original != spec or n in pieces:
            raise ValueError('文件信息不一致或数据块重复 '+key)
        pieces[n] = body
if len(entries) != 53:
    raise ValueError('缺少文件，完整研究包应有 53 份源文件与数据')
ready = {}
for filename,(spec,pieces) in entries.items():
    s = pieces[0]
    if 'parts' in spec:
        head = json.loads(s)
        records = []
        for n in range(1,spec['parts']+1):
            records.extend(json.loads(pieces[n]))
        head['audit'] = records
        s = json.dumps(head,ensure_ascii=False)
    elif spec.get('compact'):
        s = json.dumps(json.loads(s),ensure_ascii=False)
    if spec.get('end'):
        s += '\n'
    if spec.get('crlf'):
        s = s.replace('\n','\r\n')
    elif spec.get('last_crlf'):
        s = s.removesuffix('\n') + '\r\n'
    data = s.encode('utf-8-sig' if spec.get('bom') else 'utf-8')
    if hashlib.sha256(data).hexdigest() != spec['sha256']:
        raise ValueError('文件校验失败 '+filename)
    ready[filename] = data
if '--check' not in sys.argv:
    target.mkdir(parents=True,exist_ok=False)
    (target/'data').mkdir()
    for filename,data in ready.items():
        (target/filename).write_bytes(data)
    print('已还原到',target)
print('SHA-256 校验通过',len(ready),'个文件')
```
