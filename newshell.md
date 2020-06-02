# New volume shells definition
## Objective: 

New definition for volume shells. Now we're going to use original volume faces with lines-in-surface in order to define volume shells. 

The motivation is that this will improve sub-mesh quality by reducing number of sharp angles. 

"Although we could use the face refinements to define the volume shells, they are not necessarily required to describe a volume intersected by a plane. For that, all we need are the actual intersections of that plane and the faces that contour the volume, assuming the plane is not inhabiting the exact same plane of these faces." [I could use this in the dissertation] 

## Related methods
```cpp 
DFNMesh::ExportGMshCAD();
DFNMesh::Tetrahedralize();
```

## Logic summary
- [ ] Lines that should enter