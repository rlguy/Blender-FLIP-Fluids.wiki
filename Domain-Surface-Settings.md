This page documents the domain settings for the 'FLIP Fluid Surface' panel.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

### Mesh Generation Quality

<table>
  <tr>
    <td align="right" width="200"><b><sub>Subdivisions</sub></b></td>
    <td align="left"  width="600px"><sub>The level of detail of the generated surface mesh. This value is the number of times that the simulation grid cells are split. For example, a subdivision of 1 splits each grid cell into 2x2x2 blocks, and a subdivision of 2 splits each grid cell into 3x3x3 blocks. Higher subdivision levels result in a higher resolution mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale</sub></b></td>
    <td align="left"  width="600px"><sub>The particle scaling factor to use for mesh generation. Values less than 1.0 are not recommended and could result in incomplete meshes or produce meshing artifacts.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Compute Chunk Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Specify how to choose the number of chunks to break up the surface generation computation into. Increasing this number may decrease mesh generation performance slightly, but will decrease the amount of RAM usage drastically for high resolution meshes.<br>
<b>Auto</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Automatically determine the number of compute chunks based on mesh grid dimensions.<br>
<b>Fixed</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Manually set the number of compute chunks.</sub></td>
  </tr>
<table>

### Meshing Volume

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

### Meshing Against Boundary

<table>
  <tr>
    <td align="right" width="200"><b><sub>Remove Mesh Near Boundary</sub></b></td>
    <td align="left"  width="600px"><sub>Remove parts of the surface mesh that are near the domain boundary. If a meshing volume object is set, parts of the mesh that are near the volume object boundary will also be removed.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Distance</sub></b></td>
    <td align="left"  width="600px"><sub>Distance from domain boundary to remove mesh parts. This value is in number of grid cells. If a meshing volume object is set, this distance will be limited to 1 grid cell. This setting is only available if the <b><i>Remove Mesh Near Boundary</i></b> checkbox is <b><i>Enabled</i></b>.</sub></td>
  </tr>
</table>

### Meshing Against Obstacles

The mesh generator creates a smooth interface between the fluid and obstacles, a nice improvement over the voxelization of the built-in Elbeem fluid simulator. For most cases, the default settings will generate the desired mesh result.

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

### Mesh Smoothing

<table>
<tr>
    <td align="right" width="200"><b><sub>Smoothing Factor</sub></b></td>
    <td align="left"  width="600px"><sub>The amount of mesh smoothing when generating the surface mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Smoothing Repetitions</sub></b></td>
    <td align="left"  width="600px"><sub>The number of smoothing repetitions.</sub></td>
  </tr>
</table>

#### Mesh Smoothing Tips
- To produce a smoother mesh surface, rather than increasing these settings, try adding a [Blender Smooth Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/deform/smooth.html) to the fluid surface object. The benefit of using a smooth modifier is that you can increase/decrease the amount of smoothing after simulation.
- When the meshing subdivision level is set higher than 0, you might start seeing bumps in the surface mesh. This is caused by individual fluid particles being defined due to higher mesh quality. To smooth out these bumps, increase the number of repetitions using a smooth modifier.

### Motion Blur

<table>
  <tr>
    <td align="right" width="200"><b><sub>Generate Motion Blur Vectors</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid surface speed vectors for Cycles motion blur rendering. Rendering with motion blur enabled in Cycles may drastically increase render times and may render incorrectly if there is a lot of fluid geometry. Additional notes on motion blur support can be found <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Motion-Blur-Support">here</a>.</sub></td>
  </tr>
</table>