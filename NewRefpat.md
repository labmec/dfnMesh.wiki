# Separating the refpattern definition from actual refinement

## Objectives

New datastructure should now enable the conceptualization of a refinement pattern to be created and manipulated before the creation of subelements takes place.
Our goal is to use this datastructure to manipulate and optimize intersections between fractures and mesh to handle degenerate cases.

## Related methods

```cpp
namespace DFNFractureMesh
	AddRib();
	AddMidFace();
	AddEndFace();
	AddFace();
	SplitFaces();
	SplitRibs();

namespace DFNRibs
	SetChildren();
	DivideRib();
	DFNRibs(int index, bool inplane); //default constructor

namespace DFNFace
	SetChildren();
	DivideSurface();
	GetSplitPattern();
```

## New datastructures

```cpp
class  DFNRib
{
private:
	// pointer to its original geometric element
	TPZGeoEl *fGeoEl;

	// status vector describes how the sides of this element have been intersected
	TPZManVector<int, 3> fStatus;

	// Anticipated coordinates of intersection (may not be real coordinates)
	TPZManVector<REAL, 3> fCoord;
	
	// Index of intersection node
	int64_t fIntersectionIndex = -1;
// [...]
}
```

```cpp
class  DFNFace
{
private:
	/// pointer to its original geometric element
	TPZGeoEl *fGeoEl;

	/// status vector describes the topology of the intersection
	TPZManVector<int, 9> fStatus;

	/// Anticipated coordinates of in-plane intersection (may not be real coordinates)
	TPZManVector<REAL, 3> fCoord;
	
	/// Index of in-plane intersection
	int64_t fIntersectionIndex = -1;
	
	/// Pointer to a fracture mesh
	DFNFractureMesh *fFracMesh = nullptr;

	/// Vector with indices of its ribs
	TPZManVector<int64_t, 4> fRibs;
// [...]
}
```

```cpp
class  DFNFracture
{
private:
	/// Map of intersected ribs
	std::map<int64_t, DFNRibs> fRibs;

	/// Map of intersected faces
	std::map<int64_t, DFNFace> fFaces;

	/// A planar convex polygon that indicates an insertion location for a fracture
	DFNFracPlane fFracplane;
	
	/// Map of elements on fracture surface
	std::map<int64_t, TPZGeoEl *> fSurface;

	/// Pointer for the geometric mesh
	TPZGeoMesh *fGMesh;

	///

	/// Material id of elements at fracture surface
	int fSurfaceMaterial = 40;

	/// Material id of mesh elements cut by fracture
	int fTransitionMaterial = 18;
// [...]
}
```
<!--stackedit_data:
eyJoaXN0b3J5IjpbLTI4MzUzNjU5OSwtNjI3MTI1NzIyLDMzNj
E2MjAzMSwtNzM5Nzk0NzIzLC05ODc3NjI3MjIsLTcxMTU5NzIx
NSwtMTkyOTgxNDY1OSw4NDA1ODcxODVdfQ==
-->