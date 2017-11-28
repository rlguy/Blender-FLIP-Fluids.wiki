This page documents the domain settings for the 'FLIP Fluid Surface' panel.

Parameters
---

<table>
  <tr>
    <td align="right" width="200"><b><sub>Subdivisions</sub></b></td>
    <td align="left"  width="600px"><sub>The level of detail of the generated surface mesh. This value is the number of times that the simulation grid cells are split. For example, a subdivision of 1 splits each grid cell into 2x2x2 blocks, and a subdivision of 2 splits each grid cell into 3x3x3 blocks. Higher subdivision levels result in a higher resolution mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Compute Chunks</sub></b></td>
    <td align="left"  width="600px"><sub>The number of chunks to break up the surface generation computation into. Increasing this number may decrease mesh generation performance slightly, but will decrease the amount of RAM usage drastically for high resolution meshes.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale</sub></b></td>
    <td align="left"  width="600px"><sub>The particle scaling factor to use for mesh generation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Smoothing Factor</sub></b></td>
    <td align="left"  width="600px"><sub>The amount of mesh smoothing when generating the surface mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Smoothing Repetitions</sub></b></td>
    <td align="left"  width="600px"><sub>The number of smoothing repetitions.</sub></td>
  </tr>
</table>