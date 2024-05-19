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

You can still use the algorithm in other cases (e.g. [free-by-cyclic groups](#free-by-cyclic-groups), dimension $\ge 5$), if you have the face lattice of your CW complex. From this object you can obtain `G` and `cc`:

```python
twisted_l2.load_hap()

cw = twisted_l2.cw_complex(fl)
chain_complex = twisted_l2.equivariant_cc(cw, gap=False)
G = twisted_l2.get_fundamental_group(chain_complex)
cc = twisted_l2.get_differentials(chain_complex)
```

> **_Note:_** The convention here is that `chain_complex` is a wrapper around a GAP object, which contains the matrices of the differentials (along with more information), while `cc` is simply a list of matrices that can be passed to `twisted_l2_characteristic`.

## Free-by-cyclic groups

The class `FreeByCyclic` provides a way to create random examples of free-by-cyclic groups:

```python
from twisted_l2 import FreeByCyclic
f, phi, inv = FreeByCyclic.random_automorphism(3, length=20,
                                               seed=int(3219093496288654859),
                                               print_latex=True)
```

Here `f` is a free group and `phi` is an automorphism of `f` with inverse `inv`. The argument `seed` allows the consistent construction of a specific example. To find new examples, `seed` can be omitted: a random value will be chosen, which is saved in `FreeByCyclic.random_automorphism.seed`. Finally, `print_latex` prints a LaTeX-formatted definition of `phi`, in terms of the generators $\tau_i$, $\sigma_{i,j}$, $\eta_{i,j}$. In this case, the output is $\eta_{2,1} \cdot \sigma_{1,3} \cdot \eta_{2,1} \cdot \eta_{3,2} \cdot \eta_{3,1}$.

There are two main ways to make an equivariant chain complex for (the classifying space of) a free-by-cyclic group.

The first, and by far the simplest, uses the fact that an equivariant chain complex for $K(G, 1)$ is the same as a free $\mathbb Z[G]$-resolution of $\mathbb Z$. We can use the HAP function `ResolutionAsphericalPresentation` and obtain it directly, as shown in the notebooks `free-by-cyclic-1.ipynb` and `free-by-cyclic-2.ipynb`.

The second is to create an instance of `FreeByCyclic`, make its face lattice, and then proceed as [before](#how-to-compute-g-and-cc):

```python
fbc = FreeByCyclic(f, phi)
fl = twisted_l2.face_lattice_to_hap(fbc.make_fl())
```

This method usually generates more complicated chain complexes, and has the disadvantage of losing track of which group element is the stable letter (since the fundamental group is computed anew); this information can be retrieved, but it's somewhat tricky.
This method is also provided in the two notebooks for illustration purposes.