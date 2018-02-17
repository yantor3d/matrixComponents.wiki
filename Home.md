# matrixComponents
Utility nodes for extracting individual transform components from a matrix.

## Description
A matrix represents the position, orientation, scale, and shear of a transform. In order to be usable to drive transform nodes, these components must be extracted. The nodes in this plugin each extract a different transform component. 

> If you want to extract all the transform components at once, use the built-in `decomposeMatrix` node in Maya's `matrixNodes` plugin.

## Plugin Contents
### Nodes
- [matrixToEuler](https://github.com/yantor3d/matrixComponents/wiki/Matrix-To-Euler)
- [matrixToPosition](https://github.com/yantor3d/matrixComponents/wiki/Matrix-To-Position)
- [matrixToQuaternion](https://github.com/yantor3d/matrixComponents/wiki/Matrix-To-Quaternion)
- [matrixToRows](https://github.com/yantor3d/matrixComponents/wiki/Matrix-To-Rows)
- [matrixToScale](https://github.com/yantor3d/matrixComponents/wiki/Matrix-To-Scale)
- [matrixToShear](https://github.com/yantor3d/matrixComponents/wiki/Matrix-To-Shear)