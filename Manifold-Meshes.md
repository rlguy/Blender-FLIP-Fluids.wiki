- [Examples of Manifold Meshes](#examples-of-manifold-meshes)
- [Examples of Non-Manifold Meshes](#examples-of-non-manifold-meshes)
- [Detecting Non-manifold geometry](#detecting-non-manifold-geometry)
  * [Addon: 3D-Print Toolbox](#addon-3d-print-toolbox)
- [Debugging issues with obstacles](#debugging-issues-with-obstacles)

A mesh is manifold if it has a clearly defined inside and outside. A manifold mesh is watertight and contains no holes or missing faces that would cause leaks into the interior of the shape's volume. For a mesh to be manifold, every edge must have exactly two adjacent faces.

A non-manifold mesh is a mesh that cannot exist in real life. All real life objects have a volume that can be considered the inside of that object.

For the simulator to run correctly and predictably, it is important that the meshes for [[fluid|Fluid-Object-Settings]], [[obstacle|Obstacle-Object-Settings|]], [[inflow|Inflow-Object-Settings]], and [[outflow|Outflow-Object-Settings]] simulation objects must be manifold. For the simulator to make calculations correctly, it must be able to determine what parts of a mesh are 'inside' and what parts are 'outside'. This can only be done if the mesh is manifold.

_**Warning**:_ The addon will export meshes with modifiers applied and some Blender modifiers can result in non-manifold geometry. An example is the [Edge Split](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/edge_split.html) modifier. The edge split modifier will split edges and faces into separate components, which will result in non-manifold geometry.

_**Note**:_ In addition to manifold geometry, all parts of an object should also have [[sufficient thickness in order to be resolved on the simulation grid|Scene-Troubleshooting#thin-obstacles-leaking-fluid]].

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

## Detecting Non-manifold geometry

Non-manifold parts of a mesh (vertices or edges) can be highlighted in Blender object edit mode with **Select > Select All by Trait > Non Manifold**. 

_**Important Note:** this operator will not select intersecting faces which are also considered non-manifold geometry. For detecting intersecting faces, use Blender's built-in 3D-Print Toolbox described in the next topic._

![image](https://user-images.githubusercontent.com/4285191/189245788-0cd9784a-ad06-40d7-ba0b-e540d01ea0d1.png)

### Addon: 3D-Print Toolbox

Blender's built-in **3D-Print Toolbox** addon can also be used to check for non-manifold geometry, and also checks for other mesh issues such as intersecting faces (of which can cause problems within the simulator). This addon also can be enabled in **Blender > Edit > Preferences > Addons** by searching for _3D-Print Toolbox_. The addon operators can be found in the sidebar menu.

**Tips:**

- Geometry issues produced by modifiers in the modifier stack will not be detected. You may be required to apply all modifiers in order to accurately detect geometry issues.
- The _3D-Print Toolbox_ can also automatically repair non-manifold geometry using the _Make Manifold_ operator. The _Make Manifold_ operator needs to make a guess on how to repair your geometry and may not produce desirable or correct results if the geometry of your mesh is complex.

![image](https://user-images.githubusercontent.com/4285191/189245841-449d51db-e668-4529-9d6d-f6691306ce0e.png)

![image](https://user-images.githubusercontent.com/4285191/189245898-7f3b33af-d241-49c6-8899-843050d5c558.png)

![image](https://user-images.githubusercontent.com/4285191/189245703-48e2c099-b3be-499b-a732-ea395d5006ac.png)

## Debugging issues with obstacles

The FLIP Fluids addon contains an obstacle debug visualizer (see [[FLIP Fluid Debug panel|Domain-Debug-Settings#misc-debug-settings]]) to display how the simulator is converting your obstacle objects into solid volumes within the simulator. See the first tip in our [10 Tips to Improve Your FLIP Fluids Workflow in Blender article/video](https://blendermarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow) for a guide on how to debug issues with obstacle objects.

![image](https://user-images.githubusercontent.com/4285191/189245945-776b07b8-1ca6-48bd-9a1a-e6a71c6e085e.png)
