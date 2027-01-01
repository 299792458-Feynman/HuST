# 实验材料与复算

[返回 HuST](../README.md)

仓库用 Markdown 保存源码、原始输入与输出。各实验的“源码”页逐文件列出程序，在“数据”目录保留完整数表。为避免重复，原笔记只保留在研究目录，交互页由生成脚本还原。

## 选择实验

- [知识结构可重构性](../知识结构可重构性/实验/README.md)　使用该页独立的还原脚本处理分卷数据、程序与排版文件。

以下八组实验使用本页脚本。

- [推理成本 · 知识分层与推理成本](../知识分层与推理成本/实验/README.md)　使用编号 `推理成本`。

- [本次 · 知识几何与成本重构](../知识几何与成本重构/实验/README.md)
- [02-动态响应](../知识学习理论/实验/02-动态响应/README.md)
- [03-多前提盲重建](../知识学习理论/实验/03-多前提盲重建/README.md)
- [04-匿名表达](../知识学习理论/实验/04-匿名表达/README.md)
- [05-最小补充](../知识学习理论/实验/05-最小补充/README.md)
- [06-层熵](../知识学习理论/实验/06-层熵/README.md)
- [07-百层证明](../知识学习理论/实验/07-百层证明/README.md)

## 还原方式

下载或克隆仓库。在仓库根目录将下方代码单独保存为 restore.py，然后使用 Python 3.10 或以上执行。脚本只写出所选实验的文件，不自动执行这些程序。为保护已有复算成果，目标目录必须尚不存在。

```bash
python restore.py 本次
```

将“本次”换成“推理成本”或 02 至 07 之一可还原对应的单个历史项目。第一次运行也可使用 `python restore.py all` 一次还原本页脚本支持的全部项目。04 的矩阵需要 NumPy。07 优先读取本地 Git 历史，缺少对象时从对应提交下载原始 HTML 并核验文件标识。其他还原过程均可离线进行。运行各实验所需环境见相应说明。

## 还原脚本

```python
"""Save as restore.py at the HuST repository root and run Python 3.10+."""
from pathlib import Path
import json, re, sys, subprocess, hashlib, urllib.request

root=Path(__file__).resolve().parent
selected=sys.argv[1:] or ['本次']
packs=list(root.glob('知识学习理论/实验/*/README.md'))+[root/'知识几何与成本重构/实验/README.md']
available={'本次' if p.parent.name=='实验' else p.parent.name[:2]:p.parent for p in packs}
available['推理成本']=root/'知识分层与推理成本/实验'
if selected==['all']:
    selected=sorted(available)
if not set(selected)<=set(available):
    raise SystemExit('可选实验编号为 '+', '.join(available))
for key in selected:
    folder=available[key]
    dest=root/'复算'/key
    dest.mkdir(exist_ok=False,parents=True)
    count=0
    for p in sorted(folder.rglob('*.md')):
        text=p.read_text(encoding='utf8')
        for meta,block in re.findall(r'<!-- hust-file (.+?) -->\n\n\x60{3}[\w-]*\n(.*?)\n\x60{3}(?:\n|$)',text,re.S):
            spec=json.loads(meta)
            filename=spec['name']
            assert Path(filename).name==filename
            out=dest/filename
            if spec.get('numpy'):
                import numpy as np
                arrays=json.loads(block)
                np.savez_compressed(out,**{n:np.asarray(a,dtype='int64') for n,a in arrays.items()})
            else:
                if spec.get('default_json'):block=json.dumps(json.loads(block))
                if spec.get('end'):block+='\n'
                if spec.get('crlf'):block=block.replace('\n','\r\n')
                raw=block.encode('utf8')
                if hashlib.sha256(raw).hexdigest()!=spec['sha256']:
                    raise ValueError('请核对文件内容或换行符 '+filename)
                out.write_bytes(raw)
            count+=1
    if key=='07':
        oid='988f564b6a9a3df1e4376c65c2724b04bd619f8d'
        try:
            b=subprocess.check_output(['git','cat-file','blob',oid],cwd=root,stderr=subprocess.DEVNULL)
        except (OSError,subprocess.CalledProcessError):
            url='https://raw.githubusercontent.com/299792458-Feynman/HuST/40dc13383a1c554108fd56e55c8355dcc472c10e/25.html'
            b=urllib.request.urlopen(url,timeout=30).read()
        if hashlib.sha1(b'blob '+str(len(b)).encode()+b'\0'+b).hexdigest()!=oid:
            raise ValueError('原始百层证明校验失败')
        (dest/'source.html').write_bytes(b)
    print(dest,count,'files extracted from Markdown')
```
