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

## Equivariant chain complexes

The main algorithm needs to manipulate chain complexes of universal covers of spaces. Concretely, they are lists of matrices over the group algebra $\mathbb Q[G]$, where $G$ is the fundamental group of our space.

We use the convention where matrices act by right multiplication, so that such a chain complex `cc` may look like this:

- `cc[0]` (first differential): a $4\times 1$ matrix;
- `cc[1]` (second differential): a $5\times 4$ matrix;
- `cc[2]` (third differential): a $2\times 5$ matrix;
- and so on.

SageMath supports arithmetic in $\mathbb Q[G]$, but some computations require an equality test between elements of $G$ (the [_word problem_](https://en.wikipedia.org/wiki/Word_problem_(mathematics)#The_word_problem_for_groups)),
which is impractical or even impossible in general. So we represent our chain complexes as matrices over $\mathbb Q[F]$, where $F$ is a free group over the generators of $G$.

SageMath has two kinds of free groups: `FreeGroup(n)`, using GAP, and `Groups().free(IntegerRange(n))`, which is the native `IndexedFreeGroup`.
For performance reasons we use the latter.

## The GAP interface

Sage has a seamless interface to GAP which encapsulates GAP objects into _wrappers_. GAP functions (e.g. `AbelianInvariants`) are available as members of the `libgap` object:

```python
G                             # Sage group
libgap(G)                     # G as a GAP group
libgap.AbelianInvariants(G)  
libgap(G).AbelianInvariants() # alternate syntax
```

Wrappers of GAP lists, integers, etc. can be converted to equivalent Sage/Python objects by calling `.sage()`.
GAP _records_ are the equivalent of Python dictionaries and their members can be accessed as `record["member"]` in Sage.

A problem arises with the so-called _component objects_. These are similar to Python class instances, but their members are accessed in GAP as `obj!.member`. Sage has no equivalent syntax, so we provide a utility function:

```python
twisted_l2.gap_member = libgap.eval("function(obj, str) return obj!.(str); end;")
```

so we can call `gap_member(obj, "member")` on the wrapper. This can still be cumbersome when many member accesses are needed, so we provide a class `ComponentObjectWrapper` that converts the component object to a Python object with members, as follows:

```python
# Before
gap_member(obj, "member1")
gap_member(obj, "member2")
...
# After
wrap = twisted_l2.ComponentObjectWrapper(obj)
wrap.member1
wrap.member2
...
```
This class is not recursive, so if `member1` is itself a component object, we have to access its members as `gap_member(wrap.member1, "member11")`.
