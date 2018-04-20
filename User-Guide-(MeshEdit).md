When in MeshEdit mode, Cardinal3D provides a polygon-based 3D modeler with basic
subdivision capabilities. The central modeling paradigm is "box modeling", i.e.,
starting with a simple cube, you can add progressively more detail to produce
interesting 3D shapes. You can also use _subdivision_ to get smooth
approximations of these shapes.

MeshEdit supports three actions (NAVIGATE, EDIT, and BEVEL), plus a collection
of mesh editing commands that are available from any mode.

Note that MeshEdit (and more broadly, Cardinal3D) will only operate on meshes that
are _manifold_ (i.e., the union of faces containing any given vertex _v_ is a
topological disk). Likewise, all mesh operations in Cardinal3D will preserve the
manifold property, i.e., manifold input will always get mapped to manifold
output. This property is key for ensuring that many algorithms in Cardinal3D are
"well-behaved", and that it always produces nice output for other programs to
use.

### NAVIGATE

In this mode you can move the camera around, and inspect mesh elements by
left-clicking on vertices, edges, faces, and halfedges. Information about these
elements (including debugging information) will be shown in the _info panel_ in
the upper-right region of the screen. The camera can be manipulated in three
ways:

*   _Rotate_ - left-clicking on the background (i.e., not on any scene object)
and dragging will rotate the scene.
*   _Zoom_ - using the scroll wheel, or scrolling on your trackpad, will zoom
the scene in and out. 
*   _Translate_ - right-clicking on the background (or using multi-touch on a
trackpad, e.g., two-finger click-and-drag) will translate the camera around the
scene.

[[media/Cardinal3DNavigate.jpg]]

### EDIT

In this mode you can change the geometry (i.e., the shape) of a mesh by clicking
and dragging on mesh elements (vertices, edges, faces, and halfedges). Clicking
and dragging will translate an element in directions parallel to the view plane.
Clicking on an element will also invoke a _transformation widget_, which allows
elements to be manipulated with a respect to a particular coordinate axis. Note
that the transformation widget has three modes of operation, which you can
toggle through either by (i) repeatedly pressing the `e` key, or (ii) holding
down a modifier key: 
* _Translate (control)_ - move the selected element along X, Y, and Z axes.
Clicking the handle in the center will perform a free-translate (parallel to the
screen). 
* _Rotate (alt/option)_ - rotate the selected element around X, Y, and Z axes. 
* _Scale_ (shift) - perform a nonuniform scale along X, Y, and Z axes. Clicking
the handle in the center will scale the element uniformly.

Note that on some platforms, the modifier keys may not be interpreted
properly---in this case, you can still access the three tranformation modes by
repeatedly pressing the `e` key.

[[media/Cardinal3DTransform.jpg]]

### BEVEL

The bevel action creates a new copy of the selected element that is inset and
offset from the original element. Clicking and dragging on an element will
perform a bevel; the horizontal motion of the cursor controls the amount by
which the new element shrinks or expands relative to the original element, and
the vertical motion of the cursor controls the amount by which the new element
is offset (in the normal direction) from the original element. It is important
to note that a new element will be created upon click _even if no inset or
offset is applied_. Therefore, if you're not careful you may end up with
duplicate elements that are not immediately visible. (To check, you can drag one
of the vertices in Edit mode.)

[[media/Cardinal3DBevel.jpg]]

There are three possible types of bevels:

*   **VertexBevel** - The selected vertex _v_ is replaced by a face _f_ whose
vertices are connected to the edges originally incident on _v_. The new face is
inset (i.e., shunken or expanded) by a user-controllable amount, and also offset
by a user-controllable amount in the normal direction (not shown here).

    [[media/Cardinal3DVertexBevel.png]]

*   **EdgeBevel** - The selected edge _e_ is replaced by a face _f_ whose
vertices are connected to the edges originally incident on the endpoints of _e_.
The new face is inset and offset by some user-controllable amount, as with the
vertex bevel.

    [[media/Cardinal3DEdgeBevel.png]]

*   **FaceBevel** - The selected face _f_ is replaced by a new face _g_, as well
as a ring of faces around _g_, such that the vertices of _g_ connect to the
original vertices of _f_. The new face is inset and offset by some
user-controllable amount.

    [[media/Cardinal3DFaceBevel.png]]

### CONNECTIVITY EDITING

In addition to beveling, a variety of commands can be used to alter the
connectivity of the mesh (for instance, splitting or collapsing edges). These
commands are applied by selecting a mesh element (in any mode) and pressing the
appropriate key, as listed below. Local mesh editing operations include:

*   **EraseVertex** - The selected vertex _v_ together with all incident edges
and faces will be replaced with a single face _f_, that is the union of all
faces originally incident on _v_.

    [[media/Cardinal3DEraseVertex.png]]

*   **EraseEdge** - The selected edge _e_ will be replaced with the union of the
faces containing it, producing a new face _e_ (if _e_ is a boundary edge,
nothing happens).

    [[media/Cardinal3DEraseEdge.png]]

*   **EdgeCollapse** - The selected edge _e_ is replaced by a single vertex _v_.
This vertex is connected by edges to all vertices previously connected to either
endpoint of _e_. Moreover, if either of the polygons containing _e_ was a
triangle, it will be replaced by an edge (rather than a degenerate polygon with
only two edges).

    [[media/Cardinal3DEdgeCollapse.png]]

*   **FaceCollapse** - The selected face _f_ is replaced by a single vertex _v_.
All edges previously connected to vertices of _f_ are now connected directly to
_v_.

    [[media/Cardinal3DFaceCollapse.png]]

*   **EdgeFlip** - The selected edge _e_ is "rotated" around the face, in the
sense that each endpoint moves to the next vertex (in counter-clockwise order)
along the boundary of the two polygons containing _e_.

    [[media/Cardinal3DEdgeFlip.png]]

*   **EdgeSplit** - [Note: this method is for triangle meshes only!] The
selected edge _e_ is split at its midpoint, and the new vertex _v_ is connected
to the two opposite vertices (or one in the case of a surface with boundary).

    [[media/Cardinal3DEdgeSplit.png]]

### GLOBAL MESH PROCESSING

A number of commands can be used to create a more global change in the mesh
(e.g., subdivision or simplification). These commands can be applied by
selecting any element in the target mesh (in any mode) and pressing the
appropriate key. Note that in scenes with multiple meshes, this command will
be applied only to the selected mesh.

*   **Triangulate** - Each polygon is split into triangles.

[[media/Cardinal3DTriangulate.jpg]]

*   **Linear subdivision** - Each polygon in the selected mesh is split into
quadrilaterals by inserting a vertex at the midpoint and connecting it to the
midpoint of all edges. New vertices are placed at the average of old vertices so
that, e.g., flat faces stay flat, and old vertices remain where they were.

[[media/Cardinal3DLinearSubdivision.jpg]]

*   **Catmull-Clark subdivision** - Just as with linear subdivision, each
polygon is split into quadrilaterals, but this time the vertex positions are
updated according to the [Catmull-Clark subdivision
rules](https://en.wikipedia.org/wiki/Catmull_Clark_subdivision_surface),
ultimately generating a nice rounded surface.

[[media/Cardinal3DCatmullClark.jpg]]

*   **Loop subdivision** - _[Note: this method is for triangle meshes only!]_
Each triangle is split into four by connecting the edge midpoints. Vertex
positions are updated according to the [Loop subdivision
rules](https://en.wikipedia.org/wiki/Loop_subdivision_surface).

[[media/Cardinal3DLoopSubdivision.jpg]]

*   **Isotropic Remeshing** - _[Note: this method is for triangle meshes only!]_
The mesh is resampled so that triangles all have roughly the same size and
shape, and vertex valence is close to regular (i.e., about six edges incident on
every vertex).

[[media/Cardinal3DIsotropicRemesh.jpg]]

*   **Simplification** - _[Note: this method is for triangle meshes only!]_ The
number of triangles in the mesh is reduced by a factor of about four, aiming to
preserve the appearance of the original mesh as closely as possible.

[[media/Cardinal3DSimplification.jpg]]

| Key                   | Command                                            |
| :-------------------: | :--------------------------------------------:     |
| `space`               | switch to navigate mode                            |
| `tab`                 | show/hide info panel                               |
| hold `control`        | temporarily switch to translation in edit mode     |
| hold `shift`          | temporarily switch to scaling in edit mode         |
| hold `alt/option`     | temporarily switch to rotation in edit mode        |
| `e`                   | cycle through **e**dit modes                       |
| `b`                   | toggle **b**evel mode                              |
| `n`                   | select **n**ext halfedge                           |
| `t`                   | select **t**win halfedge                           |
| `h`                   | select **h**alfedge of current element             |
| `T`                   | **T**riangulate mesh                               |
| `s`                   | **s**ubdivide Catmull-Clark                        |
| `S`                   | **S**ubdivide linear                               |
| `backspace/delete`    | erase selected edge                                |
| `f`                   | **f**lip selected edge                             |
| `c`                   | **c**ollapse selected edge                         |
| `p`                   | s**p**lit selected edge triangle meshes only!      |
| `u`                   | **u**psample triangle meshes only!                 |
| `i`                   | **i**sotropic remesh triangle meshes only!         |
| `d`                   | **d**ownsample triangle meshes only!               |
| `w` then `0--9`       | **w**rite scene to numbered buffer                 |
| `l` then `0--9`       | **l**oad scene from numbered buffer                |