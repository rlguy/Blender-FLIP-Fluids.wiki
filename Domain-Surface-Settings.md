This page documents the domain settings for the **FLIP Fluid Surface** panel.

- [Parameters](#parameters)
  * [Surface Mesh](#surface-mesh)
  * [Meshing Volume](#meshing-volume)
  * [Meshing Against Boundary](#meshing-against-boundary)
  * [Meshing Against Obstacles](#meshing-against-obstacles)
    + [Which offset mode to use?](#which-offset-mode-to-use)
  * [Surface Geometry Attributes](#surface-geometry-attributes)
  * [Mesh Smoothing](#mesh-smoothing)

# Parameters

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/779481ac-e73f-461b-916e-3a41a128b3ad)

## Surface Mesh

This section contains settings to control the mesh generation quality.

[Video: Comparing Surface Mesh Subdivisions](https://youtu.be/OOJw7FbaOhk)

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/ff7bcffc-f239-47f6-8a50-4644156989fd)

<table>
<tr>
    <td align="right" width="200"><b><sub>Enable Surface Mesh Generation</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the generation of the liquid surface mesh. If disabled, the surface mesh and any surface attributes will not be generator or exported to the simulation cache.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Subdivisions</sub></b></td>
    <td align="left"  width="600px"><sub>The level of detail of the generated surface mesh. This value is the number of times that the simulation voxels are split. For example, a subdivision of 1 splits each voxel into 2x2x2 blocks, and a subdivision of 2 splits each voxel into 3x3x3 blocks. Higher subdivision levels result in a higher resolution mesh. In general our advice is:<br>- A value of 0 is good for speeding up the simulation while testing or for situations where high detail is not needed such as effects viewed from a distance <br>- A value of 1 is good for a final simulation result and is the default value<br>- A value of 2 is good in situations where very high detail is needed such as in slow motion simulations or high viscosity simulations where flickering artifacts can be noticeable<br>- Higher values can help with further reducing flickering issues but at a large added cost of simulation performance and diminishing returns in quality</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale</sub></b></td>
    <td align="left"  width="600px"><sub>The particle scaling factor to use for mesh generation. The surface mesh generation works by converting the internal fluid particles into a triangle mesh. This is done by giving the particles a size, merging them together into a volume, and then creating a mesh around the volume. A larger particle scale value such as around 1.0 - 1.5 can help smooth out the surface mesh, but also can result in a more 'blobby' mesh with less detail. Values lower than 1.0 are not recommended and can result in a mesh with holes and gaps. For most situations, this setting does not need to be adjusted.</sub></td>
  </tr>
<table>

## Meshing Volume

This section contains settings to control what areas of the domain or which portions of fluid are converted to a surface mesh.

![image](https://user-images.githubusercontent.com/4285191/189225953-eb020be9-28c6-4c67-b7ef-a4b7be0be56b.png)

<table>
<tr>
    <td align="right" width="200"><b><sub>Meshing Volume Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Determine what volume of the fluid will be converted into a mesh.<br>
<b>Domain Volume</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Mesh all fluid that is inside of the domain.<br>
<b>Object Volume</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Mesh only fluid that is inside of a custom object.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Object</sub></b></td>
    <td align="left"  width="600px"><sub>An object selector for the custom meshing volume. Only fluid that is inside of this object will be meshed. This setting is only available if the <b><i>Meshing Volume Mode</i></b> is set to <b><i>Object Volume</i></b>.<br>
<b><i>Note:</i></b> This object must have [[manifold/watertight|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Manifold-Meshes]] geometry.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Export Animated Mesh</sub></b></td>
    <td align="left"  width="600px"><sub>Export the custom object mesh as an animated one. This setting is only available if the <b><i>Meshing Volume Mode</i></b> is set to <b><i>Object Volume</i></b>.<br>
<b><i>TIP:</i></b> Animated objects can be slower to export, so use this option only if necessary, such as for armatures or parented objects. Objects with keyframed position/rotation/scale do not require this option to be enabled.</sub></td>
  </tr>
<table>

## Meshing Against Boundary

Settings to control weather or not the surface that touches the domain boundary walls will be meshed.

This feature can also be enabled/disabled after the simulation is baked in the [[fluid surface geometry nodes modifier|Domain-Object-Settings#meshing]].

![image](https://github.com/user-attachments/assets/bcc09092-1921-4628-8b03-c0de73faca7a)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Remove Mesh Near Boundary</sub></b></td>
    <td align="left"  width="600px"><sub>Remove parts of the surface mesh that are near the domain boundary. If a meshing volume object is set, parts of the mesh that are near the volume object boundary will also be removed.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Removed Sides</sub></b></td>
    <td align="left"  width="600px"><sub>Enable or disable removing the fluid surface against this side of the domain. For example, X- represents the side of the domain that is in the negative X direction and X+, the side of that is in the positive X direction. If enabled, the fluid surface against this side of the mesh will be removed.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Distance</sub></b></td>
    <td align="left"  width="600px"><sub>Distance from domain boundary to remove mesh parts. This value is in number of voxels. If a meshing volume object is set, this distance will be limited to 1 voxel. This setting is only available if the <b><i>Remove Mesh Near Boundary</i></b> checkbox is <b><i>Enabled</i></b>.</sub></td>
  </tr>
</table>

## Meshing Against Obstacles

These options control how the surface mesh is generated against solid obstacle boundaries and can sometimes have consequences on the render result. The mesh generator creates a smooth interface between the fluid and obstacles, a nice improvement over the voxelization artifacts that often appear when using the built-in Blender Mantaflow fluid simulator. For most cases, the default settings will generate the desired mesh result.

![image](https://user-images.githubusercontent.com/4285191/189226589-1cca1fda-75b9-4a42-8f96-15af40d9d5d3.png)

<table>
<tr>
    <td align="right" width="200"><b><sub>Enable</sub></b></td>
    <td align="left"  width="600px"><sub>Enable smooth meshing against obstacles. If disabled, obstacles will not be considered during meshing and all fluid particles will be converted to a mesh.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Meshing Offset Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How the fluid will be meshed against obstacles.<br>
<b>Inside Surface</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Generate fluid-solid interface on the inside of the obstacle. The fluid surface will penetrate the obstacle.<br>
<b>On Surface</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Generate fluid-solid interface directly on the obstacle surface. This may lead to rendering artifacts if using a transparent material due to overlapping triangles between the fluid and obstacle object.<br>
<b>Ouside Surface</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Generate fluid-solid interface on the outside of the obstacle. This will leave a gap between the fluid surface and obstacle.<br></sub></td>
  </tr>
<table>

### Which offset mode to use?

The choice meshing offset mode will affect how the fluid-solid interface appears when rendering your simulation. In general we recommend:

- **Inside Surface** - Use when the obstacle is opaque and the fluid is transparent. This will result in a more clear and bright obstacle underneath the liquid. If _Outside Surface_ is chosen for this case, the obstacle can often look too dark.
- **On Surface** - Use when both the obstacle and fluid are opaque or if the obstacle is not rendered. If this option is chosen when either the surface or obstacle is transparent, artifacts at the fluid-solid interface may appear due to z-fighting.
- **Outside Surface** - Use when both the obstacle and fluid are transparent or if the obstacle is transparent and the fluid is opaque. If _Inside Surface_ is chosen for this case, the fluid penetration of the obstacle will be apparent.

## Surface Geometry Attributes

This submenu contains options to enable exporting simulation attributes for the surface mesh vertices. After baking, these attributes can then be accessed in a shader, in a geometry node network, or in other areas of Blender. Refer to the [[Attributes and Data|Domain-Attributes-and-Data-Settings]] documentation for more information.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/c9ff8ea0-6313-4818-97c5-fb2bd77d1da2)

## Mesh Smoothing
- To produce a smoother mesh surface, try increasing the [Blender Smooth Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/deform/smooth.html) values on the fluid surface object.
- When the meshing subdivision level is set higher than 0, you might start seeing bumps in the surface mesh. This is caused by individual fluid particles being defined due to higher mesh quality. To smooth out these bumps, increase the number of repetitions using a smooth modifier.
- The values used on the smooth modifier will depend on the effect and desired results, but in general a larger repeat value will be needed for meshes that have denser polycounts such is in higher detailed simulations. Adjusting the modifier values do not require re-baking the simulation, so it is quick and easy to experiment with the values.
