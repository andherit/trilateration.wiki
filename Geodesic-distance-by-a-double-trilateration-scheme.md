# The fortran trilateration module

The trilateration module is a Fortran 90 module containing tools to compute the geodesic distance on a 3D surface represented by an unstructured mesh. The name comes from the local scheme technique we use. It is a double [trilateration](https://en.wikipedia.org/wiki/Trilateration).

The aim is also to use the same technique for the shortest travelling time both on heterogeneous 3D surface and volume. The path will be computed _a posteriori_ with a back ray tracing technique based also on the trilateration.

## What is a trilateration ?
The trilateration technique determines a position using distances, while triangulation relies on azimuths. Our approach, termed a _double-trilateration scheme_, employs the trilateration equations twice.

The first application of trilateration places the cell of interest within a local Cartesian reference system. The second application locates the virtual source point within this local reference system, from which we compute the distances.
## What is the fast option ?
## Examples
### The Stanford bunny
<img src="https://github.com/andherit/trilateration/blob/master/bunny/bunny.png" alt="bunny" width="200" align="right">

The [Stanford bunny](https://en.wikipedia.org/wiki/Stanford_bunny) is a test model developed by Greg Turk and Marc Levoy in 1994 at Stanford University. The files may be found at this address : http://graphics.stanford.edu/data/3Dscanrep/

We use the original mesh containing 69,451 faces. However we have cancelled few orphan vertices which were not linked to any face.

On an average PC, the fast computation is done in 0.35 sec (CPU time). The slow option, taking into account more accurately the diffraction, needs a time roughly equals to the number of vertices times the fast option CPU time. On the same PC, it takes 9 min. The maximum difference between both runs is 0.7% .