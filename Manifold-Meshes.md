A mesh is manifold if it has a clearly defined inside and outside. A manifold mesh is watertight and contains no holes or missing faces that would cause leaks into the interior of the shape's volume. For a mesh to be manifold, every edge must have exactly two adjacent faces.

A non-manifold mesh is a mesh that cannot exist in real life. All real life objects have a volume that can be considered the inside of that object.

For the simulator to run correctly and predictably, it is important that the meshes for [[fluid|Fluid-Object-Settings]], [[obstacle|Obstacle-Object-Settings|]], [[inflow|Inflow-Object-Settings]], and [[outflow|Outflow-Object-Settings]] simulation objects must be manifold. For the simulator to make calculations correctly, it must be able to determine what parts of a mesh are 'inside' and what parts are 'outside'. This can only be done if the mesh is manifold.

_**Tip**:_ Non-manifold parts of a mesh (vertices/edges) can be highlighted in Blender object edit mode with the hotkey **_ctrl+alt+shift+m_** (Blender 2.79) or with **Select > Select All by Trait > Non Manifold** (Blender 2.8+).

_**Warning**:_ The addon will export meshes with modifiers applied and some Blender modifiers can result in non-manifold geometry. An example is the [Edge Split](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/edge_split.html) modifier. The edge split modifier will split edges and faces into separate components, which will result in non-manifold geometry.

## Examples of Manifold Meshes

<table>
<tr>
<td width="60%" valign="top">
<b>Cube</b><br>
It is easy to see that a cube is a manifold mesh. Each edge is connected to exactly two faces, and it is simple to tell if a point is on the inside or outside.
</td>
<td>
<img src="http://rlguy.com/blender_flip_fluids/images/manifold_cube.jpg">
</td>
</tr>

<tr>
<td width="60%" valign="top">
<b>Torus</b><br>
A torus has a hole, but it is still manifold because the hole does not 'leak' into the inside volume.
</td>
<td>
<img src="http://rlguy.com/blender_flip_fluids/images/manifold_torus.jpg">
</td>
</tr>

<tr>
<td width="60%" valign="top">
<b>Two Separate Icospheres</b><br>
Alone, each sphere is manifold, but if they were joined into the same object, would it remain manifold? Yes! Every edge in the joined mesh is still connected to exactly two faces and it is simple to determine what points are on the inside or outside of the mesh.
</td>
<td>
<img src="http://rlguy.com/blender_flip_fluids/images/manifold_disjoint_icospheres.jpg">
</td>
</tr>
</table>

## Examples of Non-Manifold Meshes

<table>
<tr>
<td width="60%" valign="top">
<b>Plane</b><br>
A plane is an example of non-manifold geometry. Every edge is connected to only one face. A plane is infinitely thin, has no volume, and cannot exist in real life. Even the thinnest piece of paper has a thickness. 
</td>
<td>
<img src="http://rlguy.com/blender_flip_fluids/images/nonmanifold_plane.jpg">
</td>
</tr>

<tr>
<td width="60%" valign="top">
<b>Icosphere With a Missing Face</b><br>
An icosphere is manifold, but once you remove a single face it becomes non-manifold. The edges around the hole are only connected to one face. The object no longer has an inside and becomes an infinitely thin shell.
</td>
<td>
<img src="http://rlguy.com/blender_flip_fluids/images/nonmanifold_icosphere_with_hole.jpg">
</td>
</tr>

<tr>
<td width="60%" valign="top">
<b>Monkey (Suzzanne)</b><br>
Blender's Monkey object might look like a regular manifold mesh, but if you look at the mesh closely, you'll see that the eyes are disjointed from the head and are actually infinitely thin shells. This causes the mesh to be classified as non-manifold.
</td>
<td>
<img src="http://rlguy.com/blender_flip_fluids/images/nonmanifold_monkey.jpg">
</td>
</tr>
</table>
