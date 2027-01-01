# verify.py

[返回目录](README.md)

无需调用模拟器，直接利用导出的表核查历史答案、复合表和问题树。

<!-- hust-inverse {"name": "verify.py", "sha256": "f740dbb381cc8add09a9c4bd7a1610e1245e55b4a8c3e4df2e9a037409726cc5", "crlf": true, "end": true} -->

```python
"""Verify recorded experiment answers from exported tables, without accessing World.
Run after the four simulation scripts. Python 3.10+, no external dependencies.
"""
from pathlib import Path
import csv,json
from collections import Counter
D=Path(__file__).resolve().parent/'data'
def read(name):return json.loads((D/name).read_text(encoding='utf8'))
def table(name):
    with (D/name).open(encoding='utf-8-sig',newline='') as r:return list(csv.DictReader(r))
def action(g,h):return tuple(g[i] for i in h)
def check(name):
    a=read(name+'.json');M=list(map(tuple,a['arrows']));C=a['costs']
    n=len(a['signatures']);m=len(M)
    assert len(set(M))==m==len(C)
    assert M[0]==tuple(range(n)) and C[0]==0 and all(c>0 for c in C[1:])
    necessary=set(range(1,m))
    for i,row in enumerate(a['compose_row_after_column']):
        for j,k in enumerate(row):
            assert action(M[i],M[j])==M[k] and C[k]<=C[i]+C[j]
            if i and j and k and C[k]==C[i]+C[j]:necessary.discard(k)
    assert sorted(necessary)==a['atoms']
    # Use sets of arrows for each specified input-output pair. Intersect for the joint test.
    P=[[set(i for i,g in enumerate(M) if g[x]==y) for y in range(n)] for x in range(n)]
    A=set(range(m))
    for I,b,ans in a['audit']:
        poss=A.intersection(*(P[x][y] for x,y in I))
        assert ans==any(C[i]<=b for i in poss)
    return len(a['audit'])
def raw(name):
    a=read(name+'.json')
    labels=[int(s[1:]) if s[0]=='p' else {'u':0,'v':len(a['o'])//2,'w':len(a['o'])-1}[s]
            for s in a['P']]
    d={tuple(u):c for u,c in a['columns']};o=tuple(a['o'])
    assert d[o]==0 and len(set(zip(*d)))==len(o)
    expanded={tuple(u[i] for i in labels):c for u,c in d.items()}
    for target,b,ans in a['audit']:
        assert ans==any(c<=b and u[:len(target)]==tuple(target) for u,c in expanded.items())
    candidates=read('minimal-'+name[4:]+'.json')
    L={tuple(f):c for f,c in a['envelope']}
    def columns(M):
        result={}
        for f,c in M.items():
            u=action(o,f);result[u]=min(result.get(u,float('inf')),c)
        return result
    assert columns(L)==d
    costs=[]
    for z in candidates:
        M={tuple(f):c for f,c in z['costs']}
        assert columns(M)==d
        assert all(L[f]<=v for f,v in M.items())
        assert all(M[action(g,h)]<=M[g]+M[h] for g in M for h in M)
        costs.append([M.get(f,float('inf')) for f in L])
    for i,x in enumerate(costs):
        for j,y in enumerate(costs):
            if i!=j:assert any(a>b for a,b in zip(x,y))
    return len(a['audit'])
def tree(which):
    root=read('tree-'+which+'.json');leaves=[]
    def visit(t,depth):
        if 'profile' in t:
            leaves.append((tuple(t['profile']),depth));return
        old=len(leaves)
        visit(t['yes'],depth+1);visit(t['no'],depth+1)
        assert len(leaves)-old==t['count']
    visit(root,0)
    for C,_ in leaves:
        t=root
        while 'profile' not in t:t=t['yes' if C[t['target']-1]<=t['budget'] else 'no']
        assert tuple(t['profile'])==C
    assert len(set(h for h,_ in leaves))==len(leaves)
    return len(leaves),max(d for _,d in leaves)
if __name__=='__main__':
    if not __debug__:raise SystemExit('Run without -O')
    assert tree('p5')==(111,8) and tree('single')==(4,2)
    X=table('worlds.csv')
    total=sum(check(r['case']) for r in X)
    assert total==sum(int(r['binary_tests']) for r in X)
    total2=sum(raw(r['experiment']) for r in table('minimal.csv'))
    assert total2==sum(int(r['tests']) for r in table('raw.csv'))
    assert Counter(len(z['costs']) for z in read('minimal-shortcut-5-1.json'))=={5:1,10:5,20:27}
    assert all(int(r['tested_pairs'])==190 and int(r['same_pairs'])==0 for r in table('pair.csv'))
    assert len(table('exhaustive.csv'))==5 and len(table('noise.csv'))==10
    print('OK. Checked',total,'state-readout answers and',total2,'raw-output answers.')
    print('All saved composition tables and two decision trees verified.')
```
