This class implements the basic structure for the voxel grid. Every voxel is represented by a struct containing the voxel's intrinsic dynamic parameters. Which these need to be is to be determined later. The structs are stored in a vector which in turn is located in the class Voxelgrid. The class Voxelgrid so far only contains functions to retrieve pointers to each voxel struct.

## Size
The size of the Voxelgrid depends on the number of voxels and the number of parameters in each voxel. Basic testing shows that a 500^3 grid of voxels will hava an approximate size according to size = (number of float parameters)*0,5 GB. The size will then also scale linearly with the number of voxels.

## Suggested alternative structure
As for now the size of the voxelgrid is static and predetermined. An alternative to this approach is to dynamically create voxel when these become relevant to the simulation (and thus also dynamically allocate memory). This would then create the need for a lookup table (pointer structure).