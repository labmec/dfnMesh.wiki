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

> Lines of the fracture surface and 1D sides of volumes
- [x] **Lines that should enter:** 
  - [x] If line has children, skip to next 
  - [x] Edges with material id == fracture; 
  - [x] Lines whose elder is an edge of an element with no father; 


<br>

> Faces of fracture surface and 2D sides of volumes
- [x] **Faces that should enter:** 
  - [x] // fracture surface elements 
  - [x] Faces with no children  
  - [x] + material id of fracture surface  
  - [x] + elder has no neighbour volume through (n-1)side; 
  - [x] // interface of macro elements 
  - [x] If(has father) continue; 
  - [x] material id intact → enters with old code → continue 
  - [x] If(does not have 3D neighbour through side (n-1)) continue; 

<br>


- [x] **Lines-in-Surface**  

> Lines of fracture surface whose elder does not have a mesh_dim neighbour without a father.

  - [x] Line{a,b,c} In Surface {x} (if this is the only way, code needs an std::set<int> to remove duplicates) 
  - [x] Loop over 2D elements; 
  - [x] HasFather → continue 
  - [x] !HasSubelements → continue 
  - [x] If mesh_dim == 3 && has no neighbour through side (n-1) → continue 
  - [x] Get youngestChildren 
  - [x] Std::set candidate_ribs 
  - [x] Loop through children and get all ribs of material fracture 
  - [x] Print "Curve{" 
  - [x] Loop through candidates 
  - [x] Get candidate elder 
  - [x] If elder has mesh_dim-D neighbour through side (n-1) with no father → continue 
  - [x] Print candidate 
  - [x] Print "In Surface{iel};\n" 

<br>

- [x] **Simplify surface loop**
- [x- [ ] **Lines that should enter:** 
  - [ ] If line has children, skip to next 
  - [ ] Edges with material id == fracture; 
  - [ ] Lines whose elder is an edge of an element with no father; 

<br>

- [ ] **Faces that should enter:** 
  - [ ] // fracture surface elements 
  - [ ] Faces with no children  
  - [ ] + material id of fracture surface  
  - [ ] + elder has no neighbour volume through (n-1)side; 
  - [ ] // interface of macro elements 
  - [ ] If(has father) continue; 
  - [ ] material id intact → enters with old code → continue 
  - [ ] If(does not have 3D neighbour through side (n-1)) continue; 

<br>


- [ ] **Lines-in-Surface**  
  - [ ] Line{a,b,c} In Surface {x} (if this is the only way, code needs an std::set<int> to remove duplicates) 
  - [ ] Loop over 2D elements; 
  - [ ] HasFather → continue 
  - [ ] !HasSubelements → continue 
  - [ ] If mesh_dim == 3 && has no neighbour through side (n-1) → continue 
  - [ ] Get youngestChildren 
  - [ ] Std::set candidate_ribs 
  - [ ] Loop through children and get all ribs of material fracture 
  - [ ] Print "Curve{" 
  - [ ] Loop through candidates 
  - [ ] Get candidate elder 
  - [ ] If elder has mesh_dim-D neighbour through side (n-1) with no father → continue 
  - [ ] Print candidate 
  - [ ] Print "In Surface{iel};\n" 

<br>

- [ ] **Simplify surface loop**
- [ ] Simplify volume
<!--stackedit_data:
eyJoaXN0b3J5IjpbNjExMzEyNjg5LC0yMDM0ODI5NTY5XX0=
-->