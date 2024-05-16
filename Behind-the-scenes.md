# Behind the scenes

This document explains some inner workings of the algorithm in more detail. This knowledge is not necessary to do the experiments in the notebooks, but can still be useful.

## Face lattices

A _face lattice_ is a finite, combinatorial representation of a CW complex $Y$, used by HAP. It consists of a nested list `fl`, where:

- `fl[0]` is a list of $0$-cells;
- `fl[1]` is a list of $1$-cells;
- ...
- `fl[d]` is a list of $d$-cells;
- `fl[d+1]` is the empty list `[]`.

Now, let's see how the cells themselves are represented. As a special case, every $0$-cell is represented by the list `[1,0]`.
For $k>0$, every $k$-cell $C$ is represented by a list `[m, a_1, a_2, ..., a_m]`.

This means that $\partial C$ contains $m$ cells of dimension $(k-1)$, which are the $a_1$-th, $a_2$-th, ..., $a_m$-th cell in `fl[k-1]`. There's a catch: the $a_1$-th cell really refers to `fl[k-1][a_1-1]`. This is because indices start from $1$ in GAP and from $0$ in Python.

This is enough data to recover the CW complex $Y$, provided that it is _regular_ (i.e. the inclusion of any cell extends to an embedding of the closed ball $D^k \rightarrow Y$).

An example of a face lattice for a $2$-sphere obtained by doubling a triangle along its boundary:

```python
[
    [[1,0], [1,0], [1,0]],       # three points: A, B, C
    [[2,1,2], [2,1,3], [2,2,3]], # three edges:  AB, AC, BC
    [[3,1,2,3], [3,1,2,3]],      # two faces:    (face bounded by AB, AC, BC), (face bounded by AB, AC, BC)
    []
]
```
