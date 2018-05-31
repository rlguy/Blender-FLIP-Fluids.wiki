This page documents the domain settings for the 'FLIP Fluid Surface' panel.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Subdivisions</sub></b></td>
    <td align="left"  width="600px"><sub>The level of detail of the generated surface mesh. This value is the number of times that the simulation grid cells are split. For example, a subdivision of 1 splits each grid cell into 2x2x2 blocks, and a subdivision of 2 splits each grid cell into 3x3x3 blocks. Higher subdivision levels result in a higher resolution mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale</sub></b></td>
    <td align="left"  width="600px"><sub>The particle scaling factor to use for mesh generation.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Compute Chunk Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Specify how to choose the number of chunks to break up the surface generation computation into. Increasing this number may decrease mesh generation performance slightly, but will decrease the amount of RAM usage drastically for high resolution meshes.<br>
<b>Auto</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Automatically determine the number of compute chunks based on mesh grid dimensions.<br>
<b>Fixed</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Manually set the number of compute chunks.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Smoothing Factor</sub></b></td>
    <td align="left"  width="600px"><sub>The amount of mesh smoothing when generating the surface mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Smoothing Repetitions</sub></b></td>
    <td align="left"  width="600px"><sub>The number of smoothing repetitions.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Mesh Around Obstacles</sub></b></td>
    <td align="left"  width="600px"><sub>Generate surface mesh around obstacles by creating a smooth fluid-obstacle interface. If disabled, the surface mesh will be allowed to penetrate through obstacle surfaces.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Invert Fluid-Obstacle Contact Normals</sub></b></td>
    <td align="left"  width="600px"><sub>Invert surface mesh normals that contact obstacle surfaces. Enable for correct refraction rendering with water-glass interfaces. If enabling this setting, the <b>Mesh Around Obstacles</b> settings should also be enabled.<br>
See this article for more information about rendering water-glass interfaces: <a href="http://adaptivesamples.com/2013/10/19/fluid-in-a-glass/">Fluid in a Glass</a></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Generate Motion Blur Vectors</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid surface speed vectors for Cycles motion blur rendering. Rendering with motion blur enabled in Cycles may drastically increase render times. Additional notes on motion blur support can be found <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Motion-Blur-Support">here</a>.</sub></td>
  </tr>
</table>