<img src="https://github.com/LLNL/scaleupROM/assets/16692800/f9f07a03-ebc3-48e1-a3f1-186bd71b7bb3" width=75%>

scaleupROM exploits "attribute" feature of MFEM [mesh format](https://mfem.org/mesh-format-v1.x/#general-mfem-mesh-format).

# SubMesh topology handler
If the global mesh file is provided, MFEM's `SubMesh` supports splitting the global mesh into smaller child meshes, based on its domain attributes. As long as the mesh file specifies the attributes for all elements, no more information is needed for the global configuration.

# Component topology handler
For component topology handler, only reference components are provided with MFEM meshes. Domain attributes in mesh files are not used. Global configuration and connection of the reference components are specified using the boundary attributes of the reference meshes.

## Global configuration hdf5 data structure
The global configuration data is stored in HDF5 format. The hierarchy of the data structure is:
```
GROUP "/"
|- GROUP "components"
|  |- ATTRIBUTE "number_of_components": integer, number of components
|  |- ATTRIBUTE "0": string, name of 0-th component
|  |- ATTRIBUTE "1": string, name of 1st component
|  |- ...
|  |- DATASET "meshes": Array of integers, component index of each subdomain mesh
|  |- DATASET "configurations": 2d-array of doubles, global location of each subdomain mesh
|- DATASET "boundary": 2d-array of doubles, global boundary attributes of each subdomain mesh
|- GROUP "ports"
   |- ATTRIBUTE "number_of_references": integer, number of reference interfaces
   |- ATTRIBUTE "0": string, name of 0-th reference interface
   |- ATTRIBUTE "1": string, name of 1st reference interface
   |- ...
   |- DATASET "interface": 2d array of integers, interface information of all global interfaces
```