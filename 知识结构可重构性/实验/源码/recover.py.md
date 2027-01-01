# recover.py

[返回目录](README.md)

从后继状态探针和联合预算问答恢复操作表，运行问题树、噪声、学习路径与穷举实验。

<!-- hust-inverse {"name": "recover.py", "sha256": "3350c7bf24a8a329a2b3daa099e58477ee0203b97178330b0332c7230179dc9c", "crlf": true, "end": true} -->

```python
"""HuST inverse experiments. Python 3.10+, standard library only.
The learner sees reset labels, probes and a binary feasibility port. No field,
generator, transition table or candidate model is passed to discover().
"""
from itertools import product, combinations, permutations
from collections import Counter, defaultdict
from functools import lru_cache
from heapq import heappop, heappush
from random import Random
from math import inf, log2, ceil
from pathlib import Path
import csv, json, statistics, argparse
OUT=Path(__file__).resolve().parent/'data'
SEED=20270101

def after(g,h):
    return tuple(g[x] for x in h)

def lengths(n,library):
    """Dijkstra on words, by left composition, only for simulation and checks."""
    e=tuple(range(n))
    C={e:0}
    heap=[(0,e)]
    while heap:
        t,h=heappop(heap)
        if C[h]!=t: continue
        for g,c in library.items():
            f=after(g,h)
            if t+c<C.get(f,inf):
                C[f]=t+c
                heappush(heap,(t+c,f))
    return C

def atoms(C):
    B={f:c for f,c in C.items() if c>0}
    for g,c in C.items():
        if c==0: continue
        for h,d in C.items():
            if d==0: continue
            f=after(g,h)
            assert C[f]<=c+d
            if C[f]==c+d: B.pop(f,None)
    return B

def calibrate(preps,probes,read):
    # A supplied cover may contain any number of duplicate preparations.
    R=lru_cache(None)(read)
    E=['']
    while True:
        sig={p:tuple(R(p,e) for e in E) for p in preps}
        reps={s:p for p,s in sig.items()}
        new=None
        for a in probes:
            for e in E:
                w=a+e
                if any(R(p,w)!=R(reps[sig[p]],w) for p in preps):
                    new=w
                    break
            if new is not None:break
        if new is None:break
        E.append(new)
    signatures=list(reps)
    P=list(reps.values())
    ix={s:i for i,s in enumerate(signatures)}
    T={a:tuple(ix[tuple(R(p,a+e) for e in E)] for p in P) for a in probes}
    return P,signatures,E,T,R.cache_info().misses

def discover(preps,probes,read,can,H):
    """Adaptive reconstruction. can(tasks, E, budget) accepts a list of
    (reset label, required post-plan signature) pairs sharing ONE program.
    H is a known upper bound on every finite optimum. Costs are integers.
    """
    P,S,E,T,reads=calibrate(preps,probes,read)
    n=len(P)
    audit=[]
    @lru_cache(None)
    def ask(I,b):
        ans=can(tuple((P[x],S[y]) for x,y in I),tuple(E),b)
        audit.append((I,b,int(ans)))
        return ans
    domains=[[y for y in range(n) if y==x or ask(((x,y),),H)] for x in range(n)]
    C={}
    def visit(I):
        fixed=dict(I)
        for x in range(n):
            if x in fixed:continue
            yes=[]
            for i,y in enumerate(domains[x]):
                cond=tuple(sorted(I+((x,y),)))
                if (not yes and i==len(domains[x])-1) or ask(cond,H):
                    yes.append(y)
            if len(yes)==1: fixed[x]=yes[0]
            else:
                for y in yes:visit(tuple(sorted(I+((x,y),))))
                return
        f=tuple(fixed[x] for x in range(n))
        assert f not in C
        if f==tuple(range(n)):C[f]=0;return
        lo,hi=1,H
        while lo<hi:
            mid=(lo+hi)//2
            if ask(I,mid):hi=mid
            else:lo=mid+1
        C[f]=lo
    visit(())
    B=atoms(C)
    assert lengths(n,B)==C
    return dict(reps=P,signatures=S,suffixes=E,probes=T,reads=reads,
                C=C,B=B,audit=audit)

class World:
    """Simulation side only. Some reset labels are aliases. The observed
    probe may be a compound action. Only output values are visible."""
    def __init__(self,p,t,mode):
        self.p=p
        X=list(product(range(1,p),range(p)))
        # Keep (1,0) first, so it is a public reference; shuffle the rest.
        r=Random(SEED+p)
        tail=X[1:];r.shuffle(tail);X=[X[0]]+tail
        self.X=X
        n=len(X)
        self.labels={f'p{i}':i for i in range(n)}
        self.labels.update({'u':0,'v':n//2,'w':n-1})
        def arrow(h):return tuple(X.index(h(a,v)) for a,v in X)
        def shift(t):return arrow(lambda a,v:(a,(v+a*t)%p))
        self.lib={shift(t):1}
        self.probes={'q':shift(1)}
        if mode=='shortcut':
            self.lib[shift(3)]=2
            self.lib[shift(2)]=2  # tied direct operation
        if mode in ('scale','erase'):
            self.lib[arrow(lambda a,v:((2 if p==5 else 3)*a%p,v))]=2
        if mode=='erase':self.lib[arrow(lambda a,v:(a,0))]=3
        self.cost=lengths(n,self.lib)
    def read(self,label,word):
        x=self.labels[label]
        for a in word:x=self.probes[a][x]
        return self.X[x][1]
    @lru_cache(None)
    def masks(self,E):
        # Index only the answer port, isolated from the learner.
        masks=defaultdict(int)
        for i,(f,c) in enumerate(self.cost.items()):
            for label,x in self.labels.items():
                sig=tuple(self.read(f'p{f[x]}',w) for w in E)
                masks[label,sig]|=1<<i
        return masks
    @lru_cache(None)
    def under(self,b):
        return sum(1<<i for i,c in enumerate(self.cost.values()) if c<=b)
    def can(self,tasks,E,b):
        candidates=self.under(b)
        A=self.masks(E)
        for p,s in tasks:
            candidates &= A[p,s]
        return bool(candidates)

def write_csv(name,headers,rows):
    with (OUT/name).open('w',encoding='utf-8-sig',newline='') as f:
        w=csv.writer(f);w.writerow(headers);w.writerows(rows)
def save(name,obj):
    (OUT/name).write_text(json.dumps(obj,ensure_ascii=False,indent=None if "audit" in obj else 1,allow_nan=False),encoding='utf8')
def worlds():
    rows=[]
    for p,t,mode in [(5,i,'single') for i in range(1,5)]+[
            (5,1,'shortcut'),(5,1,'scale'),(5,1,'erase'),(7,1,'scale'),(7,1,'erase')]:
        sim=World(p,t,mode)
        name=f'{mode}-{p}-{t}'
        d=discover(list(sim.labels),list(sim.probes),sim.read,sim.can,32)
        P,S,E,T,reads,C,B,log=(d[x] for x in ('reps','signatures','suffixes','probes','reads','C','B','audit'))
        n=len(P)
        rename=[sim.labels[label] for label in P]
        def relabel(f):return tuple(rename.index(f[x]) for x in rename)
        assert C=={relabel(f):v for f,v in sim.cost.items()}
        assert B=={relabel(f):v for f,v in atoms(sim.cost).items()}
        assert all(T[q]==relabel(sim.probes[q]) for q in T)
        F=sorted(C,key=lambda f:(C[f],f));idx={f:i for i,f in enumerate(F)}
        save(name+'.json',dict(reps=P,signatures=S,suffixes=E,probes=T,
             arrows=F,costs=[C[f] for f in F],atoms=sorted(idx[f] for f in B),
             compose_row_after_column=[[idx[after(g,h)] for h in F] for g in F],
             audit_columns=['state_pairs','budget','yes'],audit=log))
        rows.append([name,n,len(sim.lib),len(C),len(B),max(C.values()),reads,
                     len(log),max(len(i) for i,b,a in log),sum(len(i) for i,b,a in log)])
    write_csv('worlds.csv',['case','states','direct','arrows','atoms','max_cost',
              'scalar_reads','binary_tests','max_width','total_pairs'],rows)
    return rows

def restrictions(n,k):
    return tuple(combinations(range(n),k))
def proj(f,I):return tuple(f[x] for x in I)
def shadow(C,R):
    D={}
    for f,c in C.items():
        for I in R:
            key=(I,proj(f,I))
            if c<D.get(key,inf):D[key]=c
    return D
def envelope(D,F,R):
    L={}
    for f in F:
        val=max(D.get((I,proj(f,I)),inf) for I in R)
        if val<inf:L[f]=val
    return L
def unexposed(L,R):
    return [b for b,c in atoms(L).items() if all(any(
          g!=b and v<=c and proj(g,I)==proj(b,I) for g,v in L.items()) for I in R)]
def small():
    rows=[];example=None
    for n in [2,3]:
        F=list(product(range(n),repeat=n));e=tuple(range(n))
        if n==2:
            systems=[{e:0,**{f:v for f,v in zip([g for g in F if g!=e],z) if v<inf}}
                     for z in product([1,2,3,inf],repeat=3)]
            systems=[dict(z) for z in sorted({tuple(sorted(lengths(n,C).items())) for C in systems})]
        else:
            # All submonoids with unit cost outside identity, via one-generator extensions.
            sets={frozenset([e])};todo=[frozenset([e])]
            while todo:
                M=todo.pop()
                for f in F:
                    if f not in M:
                        N=frozenset(lengths(n,dict.fromkeys(M|{f},1)))
                        if N not in sets:sets.add(N);todo.append(N)
            systems=[{f:int(f!=e) for f in M} for M in sorted(sets,key=lambda M:sorted(M))]
        for k in range(1,n+1):
            R=restrictions(n,k)
            classes=defaultdict(list)
            for C in systems:classes[tuple(sorted(shadow(C,R).items()))].append(C)
            unique=0;restricted=0
            for key,models in classes.items():
                D=dict(key);L=envelope(D,F,R)
                assert L in models and shadow(L,R)==D
                bad=unexposed(L,R)
                assert bad or len(models)==1
                if len(models)==1:restricted+=1
                if n==2: assert bool(bad)==(len(models)>1)
                if bad:
                    B=atoms(L);b=bad[0];del B[b]
                    alt=lengths(n,B)
                    assert alt!=L and shadow(alt,R)==D
                    if n==3 and len(models)==1 and example is None:example=[n,k,str(L),str(alt),str(b)]
                else:unique+=1
            rows.append([n,k,len(systems),len(classes),unique,len(classes)-unique,
                         max(map(len,classes.values())),restricted])
    write_csv('exhaustive.csv',['n','k','systems','fibers','singletons','ambiguous','max_fiber','restricted_singletons'],rows)
    save('counterexample.json',example)
    return rows

def parity():
    rows=[]
    for n in range(3,8):
        S={g:int(g!=tuple(range(n))) for g in permutations(range(n))}
        A={g:v for g,v in S.items() if sum(g[i]>g[j] for i in range(n) for j in range(i+1,n))%2==0}
        for k in (n-2,n-1):
            R=restrictions(n,k)
            D=shadow(S,R);E=shadow(A,R)
            rows.append([n,k,len(A),len(S),len(D),len(E),len(D.keys()-E.keys())])
            assert (D==E)==(k==n-2)
    write_csv('parity.csv',['n','k','A','S','S_rows','A_rows','missing'],rows)
    return rows

def cyclic(p,L):
    dist=[0]+[inf]*(p-1)
    todo=[(0,0)]
    while todo:
        d,x=heappop(todo)
        if d!=dist[x]:continue
        for t,w in enumerate(L,1):
            y=(x+t)%p
            if d+w<dist[y]:
                dist[y]=d+w;heappush(todo,(d+w,y))
    return tuple(dist[1:])

def grid(p):
    return sorted({cyclic(p,z) for z in product((1,2,3,inf),repeat=p-1)
                   if min(z)<inf})
def partition_cost(p,t):
    X=list(product(range(1,p),range(p)))
    return tuple(next((j for j in range(p) if (v+a*t*j-w-b*t*j)%p),inf)
                 for (a,v),(b,w) in combinations(X,2))

def decision(H,exact=False):
    # Every bit index represents a possible optimal cost profile.
    m=len(H)
    tests=[(j,v) for j,col in enumerate(zip(*H)) for v in sorted(set(col))[:-1]]
    masks=[sum(1<<i for i,h in enumerate(H) if h[j]<=v) for j,v in tests]
    @lru_cache(None)
    def splits(S):
        Z={}
        for i,M in enumerate(masks):
            A=M&S
            if A and A!=S:Z.setdefault(min(A,S^A),i)
        return sorted(Z.values(),key=lambda i:abs(S.bit_count()-2*(masks[i]&S).bit_count()))
    @lru_cache(None)
    def opt(S):
        if S.bit_count()==1:return 0,-1
        lb=(S.bit_count()-1).bit_length()
        best=(S.bit_count()+1,-1)
        for i in splits(S):
            A=S&masks[i];B=S^A
            if (max(A.bit_count(),B.bit_count())-1).bit_length()+1>=best[0]:continue
            if A.bit_count()<B.bit_count():A,B=B,A
            left=opt(A)[0]
            if 1+left>=best[0]:continue
            val=1+max(left,opt(B)[0])
            if val<best[0]:best=val,i
            if val==lb:break
        return best
    def tree(S,mode):
        if S.bit_count()==1:return [0],{'profile':H[S.bit_length()-1]}
        if mode=='opt':i=opt(S)[1]
        elif mode=='first':i=min(splits(S))
        else:i=splits(S)[0]
        A=S&masks[i];da,a=tree(A,mode);db,b=tree(S^A,mode)
        j,v=tests[i]
        return [d+1 for d in da+db],dict(target=j+1,budget=v,yes=a,no=b,count=S.bit_count())
    output={};besttree=None
    for mode in (['first','greedy','opt'] if exact else ['first','greedy']):
        depth,besttree=tree((1<<m)-1,mode)
        output[mode]=[max(depth),round(statistics.mean(depth),5)]
    assert not exact or opt((1<<m)-1)[0]==output['opt'][0]
    return output,besttree

def affine():
    P=[partition_cost(5,t) for t in range(1,5)]
    assert all(x==P[0] for x in P)
    H=[cyclic(5,[1 if j==t else inf for j in range(1,5)]) for t in range(1,5)]
    assert [h[0] for h in H]==[1,3,2,4]
    rows=[]
    for tag,X,all_count in [('single',H,4),('p5',grid(5),255),('p7',grid(7),4095)]:
        stats,tree=decision(X,tag!='p7')
        rows.append([tag,all_count,len(X),len(set(map(min,X))),ceil(log2(len(X))),
                     *stats['first'],*stats['greedy'],*stats.get('opt',['',''])])
        if tag!='p7':save('tree-'+tag+'.json',tree)
    write_csv('decision.csv',['family','libraries','profiles','tau_classes','info_lb',
             'lex_max','lex_mean','greedy_max','greedy_mean','opt_max','opt_mean'],rows)
    save('affine.json',dict(costs=H,pair_counts={str(x):n for x,n in Counter(P[0]).items()},
          entropy=[log2(5),log2(20)]))
    return rows

def replay(tree,h):
    while 'profile' not in tree:
        tree=tree['yes' if h[tree['target']-1]<=tree['budget'] else 'no']
    return tuple(tree['profile'])
def noise():
    r=Random(SEED)
    H=grid(5)
    tree=json.loads((OUT/'tree-p5.json').read_text(encoding='utf8'))
    assert all(replay(tree,h)==h for h in H)
    rows=[]
    for eta in (.1,.25):
        for rep in [1,3,7,15,31]:
            hit=used=0
            for _ in range(4000):
                h=r.choice(H);t=tree
                while 'profile' not in t:
                    truth=h[t['target']-1]<=t['budget']
                    wrong=sum(r.random()<eta for _ in range(rep))>rep//2
                    used+=rep
                    t=t['yes' if truth!=wrong else 'no']
                hit+=tuple(t['profile'])==h
            rows.append([eta,rep,hit,4000,hit/4000,used/4000])
    write_csv('noise.csv',['flip','repeats','correct','trials','accuracy','mean_bits'],rows)
    drift=[]
    # Abrupt forgetting of T1 shortcut: T2 remains. Cost of T1 jumps from 1 to 3.
    assert cyclic(5,(1,1,inf,inf))[0]==1 and cyclic(5,(inf,1,inf,inf))[0]==3
    for w in (1,5,15,31,61,121):
        stable=early=late=0
        for _ in range(1500):
            y=[(1 if j<120 else 3)+r.gauss(0,.9) for j in range(240)]
            z=[abs(statistics.fmean(y[i-w+1:i+1])-(1 if i<120 else 3))
               for i in range(w-1,240)]
            stable+=sum(z[-30:])/30
            early+=sum(z[121-w:131-w])/10
            late+=sum(z[151-w:181-w])/30
        drift.append([w,*[round(x/1500,5) for x in (stable,early,late)]])
    write_csv('drift.csv',['window','last30_mae','first10_after_jump_mae','days31_60_mae'],drift)
    return rows,drift

def plans():
    # Exact minimum number of unit-price lessons to reach a prescribed cost target.
    rows=[]
    for t in range(1,5):
        base=[1 if i==t else inf for i in range(1,5)]
        def solve(S):
            return cyclic(5,tuple(1 if j in S else base[j-1] for j in range(1,5)))
        def loss(h):return 4*h[0]+h[1]+h[2]+3*h[3]
        initial=solve(())
        pool=[i for i in range(1,5) if i!=t]
        valid=[(k,loss(solve(S)),S,solve(S)) for k in range(4)
               for S in combinations(pool,k) if max(solve(S))<=2 and loss(solve(S))<=12]
        k,score,S,h=min(valid)
        order=min(permutations(S),key=lambda P:sum(loss(solve(P[:i])) for i in range(1,k+1)))
        rows.append([t,str(initial),loss(initial),k,str(order),str(h),score])
    write_csv('lessons.csv',['t','before','loss','steps','order','after','loss_after'],rows)
    return rows
def interactive(name):
    path=OUT/f'tree-{name}.json'
    if not path.exists():affine()
    t=json.loads(path.read_text(encoding='utf8'))
    while 'profile' not in t:
        a=input(f"剩余 {t['count']} 种成本表。能用同一方案在预算 {t['budget']} 内实现 T_{t['target']} 吗？ [y/n] ").strip().lower()
        if a in ('y','n'):t=t['yes' if a=='y' else 'no']
    C=[0]+t['profile']
    B=[i for i in range(1,5) if all(C[i]<C[j]+C[(i-j)%5] for j in range(1,5) if j!=i)]
    print('在指定模型和无误答假设下，C(T1..4) =',C[1:],'极小保成本库下标',B)
if __name__=='__main__':
    parser=argparse.ArgumentParser(description=__doc__)
    parser.add_argument('--ask',choices=['p5','single'])
    parser.add_argument('--skip-worlds',action='store_true')
    args=parser.parse_args()
    OUT.mkdir(exist_ok=True)
    if args.ask:interactive(args.ask)
    else:
        for fn in [affine,noise,plans,small,parity]+([] if args.skip_worlds else [worlds]):
            print(fn.__name__,fn(),flush=True)
```
