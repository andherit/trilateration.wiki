# The trilateration module

The trilateration module is a Fortran 90 module containing tools to compute the geodesic distance on a 3D surface represented by an unstructured mesh. The name comes from the local scheme technique we use. It is a double [trilateration](https://en.wikipedia.org/wiki/Trilateration).

The aim is also to use the same technique for the shortest travelling time both on heterogeneous 3D surface and volume. The path will be computed _a posteriori_ with a back ray tracing technique based also on the trilateration.
