# pair_test.py

[返回目录](README.md)

比较整体平移与单点变换，检查单点和两点实验的识别能力。

<!-- hust-inverse {"name": "pair_test.py", "sha256": "13787f991ee56894ea9238f9d4c2b4f96386f19a4f8c4e28b6bf71de53b744f8", "crlf": true, "end": true} -->

```python
"""Independent verification of section 09. The local maps are singular,
so nonempty composites cannot be the bijective global T_r."""
from recover import OUT, combinations, product, write_csv
from collections import deque
def bfs(images,start):
    D={start:0}
    Q=deque([start])
    while Q:
        z=Q.popleft()
        for f in images:
            v=tuple(f[i] for i in z)
            if v not in D:D[v]=D[z]+1;Q.append(v)
    return D
def main():
    X=list(product(range(1,5),range(5)))
    rangeX=range(len(X))
    def F(t,d):return tuple(X.index((a*d%5,(v+a*t)%5)) for a,v in X)
    def table(gens,I):
        D={}
        for z,c in bfs(gens,I).items():
            y=tuple(X[i][1] for i in z)
            D[y]=min(D.get(y,1000),c)
        return D
    rows=[]
    for r in range(1,5):
        t=F(r,1)
        local=[tuple(t[i] if i==j else i for i in rangeX) for j in rangeX]
        assert all(len(set(f))==19 for f in local)
        assert all(table([t],(i,))==table(local,(i,)) for i in rangeX)
        subsets=list(combinations(rangeX,2))
        same=0; good=0
        for I in subsets:
            a=table([t],I);b=table(local,I)
            assert a=={tuple(X[F(j*r,1)[i]][1] for i in I):j for j in range(5)}
            good+=len(a)
            same+=int(a==b)
        assert same==0
        root=[d for d in range(1,5) if max((1+d*j)%5-j for j in range(5))<=1]
        assert root==[1]
        rows.append([r,len(X),len(local),len(subsets),same,good,root[0]])
    write_csv('pair.csv',['r','same_unary','singular_generators','tested_pairs',
              'same_pairs','feasible_global_pair_rows','forced_d'],rows)
    return rows
if __name__=='__main__':
    OUT.mkdir(exist_ok=True)
    print(main())
```
