# selectors_test.py

[返回目录](README.md)

枚举每列的最优提升，计算全部能力极小解释。

<!-- hust-inverse {"name": "selectors_test.py", "sha256": "6ab1ad098568db2fa7add53caafa45c461e814c7bae8f6fa5da7c6c9b66b6223", "last_crlf": true, "end": true} -->

```python
"""Enumerate the minimal realizations for fixed finite column data."""
from recover import OUT,product,after,inf,save,write_csv,atoms
import json
from heapq import heappop,heappush
def check(path):
    data=json.loads(path.read_text(encoding='utf8'))
    d={tuple(u):v for u,v in data['columns']}
    L={tuple(f):v for f,v in data['envelope']}
    o=tuple(data['o']);F=list(L);idx={f:i for i,f in enumerate(F)}
    initial=idx[tuple(range(len(o)))]
    table=[[idx[after(g,h)] for h in F] for g in F]
    obs=[tuple(o[x] for x in f) for f in F]
    cost=[L[f] for f in F]
    W=[[i for i,x in enumerate(obs) if x==u and cost[i]==v] for u,v in d.items()]
    def close(B):
        t=[inf]*len(F);t[initial]=0
        heap=[(0,initial)]
        while heap:
            r,h=heappop(heap)
            if r>t[h]: continue
            for g in B:
                f=table[g][h]
                if cost[g]+r<t[f]:
                    t[f]=cost[g]+r;heappush(heap,(t[f],f))
        assert all(c<=v for c,v in zip(cost,t))
        assert all(min(t[i] for i in A)==d[u] for u,A in zip(d,W))
        return tuple(t)
    spectra=set();count=0
    for S in product(*W):
        count+=1;spectra.add(close(S))
    # Maximal costs in the pointwise order, with infinite costs allowed.
    frontier=[]
    for a in sorted(spectra,reverse=True):
        if not any(all(x<=y for x,y in zip(a,b)) for b in frontier):frontier.append(a)
    common=maxima=tuple(map(max,zip(*frontier)))
    least=all(min(common[i] for i in A)==d[u] for u,A in zip(d,W))
    assert least==(len(frontier)==1)
    def export(a):
        A={f:c for f,c in zip(F,a) if c<inf}
        return dict(costs=list(A.items()),atoms=list(atoms(A).items()))
    save('minimal-'+path.stem[4:]+'.json',[export(a) for a in frontier])
    sizes=[sum(c<inf for c in a) for a in frontier]
    return [path.stem,count,len(spectra),len(frontier),int(least),min(sizes),
            max(sizes),sum(c<inf for c in maxima)]
if __name__=='__main__':
    rows=[check(p) for p in sorted(OUT.glob('raw-*.json'))]
    write_csv('minimal.csv',['experiment','selections','distinct','minimal','least',
              'min_arrows','max_arrows','common_arrows'],rows)
    print(rows)
```
