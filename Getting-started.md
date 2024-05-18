This page expands on the README and briefly explains how to use the algorithm.

## The main functions

The `twisted_l2` package provides two main functions: `twisted_l2_characteristic` (which is aliased by `characteristic`) and `von_neumann_rank`.

You can call `twisted_l2_characteristic` as follows:

```python
twisted_l2_characteristic(G, v, cc, n, exps)
characteristic(G, v, cc, n, exps)
```

The parameters are:
- `G`, the fundamental group of your space;
- `v`, a list of integer coordinates for the character $\phi \in H^1(G)$ in some basis;
- `cc`, a chain complex for the universal cover of your space;
- `n`, the matrix expansion parameter for Oki's algorithm;
- `exps`, a list of integers controlling the finite quotient:
      $[c_2, c_3, c_5, c_7, c_{11}, \dots]$.

> **_Note:_** The algorithm first computes a finite quotient of `G`, which is a product of (nilpotent) $p$-groups;
the parameter $c_p$ is the nilpotency class of the $p$-group factor ($0$ denotes the trivial group).
A subgroup of this quotient, called `L`, is used for the Lück approximation step.

You can call `von_neumann_rank` as follows:

```python
von_neumann_rank(G, M, exps)
```

While `G` and `exps` are the same as before, the chain complex `cc` is replaced by a matrix `M`,
and there are no `v` and `n`.

## How to compute `G` and `cc`

If you have a SnapPy $3$-manifold or a Regina triangulation in dimension $\le 4$, you can use `regina_tri_to_face_lattice`:

```python
# closed 3-manifold
mfd = snappy.Manifold("v1539(5,1)")
tri = regina.Triangulation3(mfd.filled_triangulation())
fl = twisted_l2.regina_tri_to_face_lattice(tri, ideal=False)
```
```python
# cusped 3-manifold (link complement)
mfd = snappy.Manifold("L6a5")
tri = regina.Triangulation3(mfd)
fl = twisted_l2.regina_tri_to_face_lattice(tri, ideal=True)
```
> **_Note:_** Setting `ideal=True` truncates the cusps, and is equivalent to first calling `tri.idealToFinite()`.

> **_Note:_** The object `fl` is a _face lattice_ (see [Behind the scenes](Behind-the-scenes#face-lattices) for more details).

You can still use the algorithm in other cases (e.g. free-by-cyclic groups, dimension $\ge 5$), if you have the face lattice of your CW complex. From this object you can obtain `G` and `cc`:

```python
twisted_l2.load_hap()

cw = twisted_l2.cw_complex(fl)
chain_complex = twisted_l2.equivariant_cc(cw, gap=False)
G = twisted_l2.get_fundamental_group(chain_complex)
cc = twisted_l2.get_differentials(chain_complex)
```

> **_Note:_** The convention here is that `chain_complex` is a wrapper around a GAP object, which contains the matrices of the differentials (along with more information), while `cc` is simply a list of matrices that can be passed to `twisted_l2_characteristic`.