This page documents the domain settings for the 'FLIP Fluid Surface' panel.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

## Mesh Generation Quality

<table>
  <tr>
    <td align="right" width="200"><b><sub>Subdivisions</sub></b></td>
    <td align="left"  width="600px"><sub>The level of detail of the generated surface mesh. This value is the number of times that the simulation voxels are split. For example, a subdivision of 1 splits each voxel into 2x2x2 blocks, and a subdivision of 2 splits each voxel into 3x3x3 blocks. Higher subdivision levels result in a higher resolution mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale</sub></b></td>
    <td align="left"  width="600px"><sub>The particle scaling factor to use for mesh generation. Values less than 1.0 are not recommended and could result in incomplete meshes or produce meshing artifacts.</sub></td>
  </tr>
<table>

## Meshing Volume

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

<table>
  <tr>
    <td align="right" width="200"><b><sub>Remove Mesh Near Boundary</sub></b></td>
    <td align="left"  width="600px"><sub>Remove parts of the surface mesh that are near the domain boundary. If a meshing volume object is set, parts of the mesh that are near the volume object boundary will also be removed.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Distance</sub></b></td>
    <td align="left"  width="600px"><sub>Distance from domain boundary to remove mesh parts. This value is in number of voxels. If a meshing volume object is set, this distance will be limited to 1 voxel. This setting is only available if the <b><i>Remove Mesh Near Boundary</i></b> checkbox is <b><i>Enabled</i></b>.</sub></td>
  </tr>
</table>

## Meshing Against Obstacles

The mesh generator creates a smooth interface between the fluid and obstacles, a nice improvement over the voxelization of the built-in Elbeem fluid simulator. For most cases, the default settings will generate the desired mesh result.

See this image post for a comparison between meshing modes: [Twitter: FLIPFluids](https://twitter.com/FlipFluids/status/1113907615271145480).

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

This submenu contains options to enable exporting simulation attributes for the surface mesh vertices. After baking, these attributes can then be accessed in a shader, in a geometry node network, or in other areas of Blender. 

_**Warning:**_ These features are currently considered _unstable_ due to a bug in Blender which can cause frequent render crashes when using these features ([T88811](https://developer.blender.org/T88811)). [[Rendering from the command line|Rendering-from-the-Command-Line]] is necessary to fully prevent render crashes. To unhide these features from the UI, enable the [[Developer Tools option in the FLIP Fluids addon preferences menu|Preferences-Menu-Settings#experimental-and-debug-tools]].

Refer to the [[Attributes and Data|Domain-Attributes-and-Data-Settings]] documentation for more information.

## Mesh Smoothing
- To produce a smoother mesh surface, try adding a [Blender Smooth Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/deform/smooth.html) to the fluid surface object.
- When the meshing subdivision level is set higher than 0, you might start seeing bumps in the surface mesh. This is caused by individual fluid particles being defined due to higher mesh quality. To smooth out these bumps, increase the number of repetitions using a smooth modifier.
