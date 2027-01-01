# anonymous.py

[返回目录](README.md)

仅用最终输出列反演最大相容系统，另用深度搜索核验五元最优题数。

<!-- hust-inverse {"name": "anonymous.py", "sha256": "e9c0e9ff26a6ce2157e08277ea844713137b6dce6c1ff8ad7bc11a1d3e947c26", "crlf": true, "end": true} -->

```python
"""Only reset names, output alphabet, initial readout and a binary port.
No probes, state names, latent actions, affine coordinates or composition law
are supplied to infer(). See the paper for the experimental interpretation."""
from recover import (product, World, lengths, atoms, save, write_csv, OUT,
                     inf, lru_cache, grid, Counter)
def columns(P,Y,read,accept,H):
    init=tuple(read(p) for p in P)
    audit=[]
    def ask(prefix,b):
        ans=accept(tuple(zip(P,prefix)),b)
        audit.append((prefix,b,int(ans)))
        return ans
    U={}
    def visit(v):
        if len(v)==len(P):
            if v==init:U[v]=0;return
            lo,hi=1,H
            while lo<hi:
                m=(lo+hi)//2
                if ask(v,m):hi=m
                else:lo=m+1
            U[v]=lo
            return
        for y in Y:
            child=v+(y,)
            if child==init[:len(child)] or ask(child,H):visit(child)
    visit(())
    return init,U,audit

def infer(P,Y,read,accept,H):
    init,U,audit=columns(P,Y,read,accept,H)
    # The quotient's classes are given by equal vectors of column values.
    def signatures(cols):return [tuple(u[i] for u in cols) for i in range(len(P))]
    rows=signatures(U)
    keep=list(dict.fromkeys(rows))
    reps=[rows.index(r) for r in keep]
    code=[]
    while len(set(signatures(code)))<len(reps):
        code.append(max(U,key=lambda u:len(set(signatures(code+[u])))))
    index={s:i for i,s in enumerate(dict.fromkeys(signatures(code)))}
    def project(u):return tuple(u[i] for i in reps)
    d={project(u):v for u,v in U.items()};o=project(init)
    e=tuple(range(len(reps)))
    L={}
    for images in product(d,repeat=len(code)):
        try:
            f=tuple(index[tuple(a[i] for a in images)] for i in e)
        except KeyError:continue
        c=max([int(f!=e)]+[d.get(tuple(u[q] for q in f),inf)-v for u,v in d.items()])
        if c<inf:L[f]=c
    B=atoms(L)
    assert lengths(len(e),B)==L
    witnesses={u:[f for f,c in L.items() if tuple(o[i] for i in f)==u and c==v]
               for u,v in d.items()}
    assert all(witnesses.values())
    forced=[b for b in B if any(A==[b] for A in witnesses.values())]
    return dict(reps=reps,codes=len(code),o=o,d=d,L=L,B=B,forced=forced,audit=audit)

def experiment():
    rows=[]
    for p,t,mode in [(5,i,'single') for i in range(1,5)]+[(5,1,'shortcut'),(5,1,'scale'),(5,1,'erase'),(7,1,'single')]:
        sim=World(p,t,mode)
        def read(x):return sim.read(x,'')
        def accept(tasks,b):
            return any(c<=b and all(sim.X[f[sim.labels[x]]][1]==y for x,y in tasks)
                       for f,c in sim.cost.items())
        P=list(sim.labels)
        r=infer(P,list(range(p)),read,accept,32)
        reps,codes,o,d,L,B,forced,audit=r.values()
        assert len(reps)==len(sim.X)
        assert all(L[f]<=c for f,c in sim.cost.items())
        assert all(f in sim.lib and L[f]==sim.lib[f] for f in forced)
        if mode=='single':
            assert len(L)==p*(p-1) and set(forced)==set(sim.lib)
        rows.append([mode,p,t,len(P),len(reps),codes,len(d),len(sim.cost),len(L),len(B),
                   len(forced),len(audit),max(len(x) for x,b,y in audit)])
        save(f'raw-{mode}-{p}-{t}.json',dict(P=P,reps=reps,o=o,columns=list(d.items()),
            envelope=list(L.items()),atoms=list(B.items()),forced=forced,
            audit_fields=['target_on_prefix','budget','yes'],audit=audit))
    write_csv('raw.csv',['mode','p','t','labels','states','code_size','columns','true_m',
              'max_m','max_atoms','forced_atoms','tests','max_width'],rows)
    return rows

def verify_minimax():
    # Independent feasibility recursion, does not use the optimal-tree algorithm.
    H=grid(5)
    pools=[frozenset(i for i,h in enumerate(H) if h[j]<=b) for j in range(4)
           for b in range(1, max(h[j] for h in H))]
    counts=Counter()
    @lru_cache(None)
    def feasible(S,k):
        counts[k]+=1
        if len(S)<=1:return True
        if len(S)>2**k:return False
        for P in pools:
            A=P&S;B=S-A
            if not A or not B or max(len(A),len(B))>2**(k-1):continue
            if len(A)<len(B):A,B=B,A
            if feasible(A,k-1) and feasible(B,k-1):return True
        return False
    allS=frozenset(range(len(H)))
    cert={'root_counts':[len(P) for P in pools[:max(h[0] for h in H)-1]],
          'possible_7':feasible(allS,7),'possible_8':feasible(allS,8),
          'states_by_remaining_depth':dict(counts)}
    assert not cert['possible_7'] and cert['possible_8']
    save('minimax-check.json',cert)
    return cert
if __name__=='__main__':
    OUT.mkdir(exist_ok=True)
    print(verify_minimax(),flush=True)
    print(experiment(),flush=True)
```
