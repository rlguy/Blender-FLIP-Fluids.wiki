This page documents the domain settings for the 'FLIP Fluid Advanced' panel.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

### Frame Substeps

<table>
  <tr>
    <td align="right" width="200"><b><sub>Min Substeps</sub></b></td>
    <td align="left"  width="600px"><sub>Minimum number of substeps per frame calculatation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Substeps</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum number of substeps per frame calculatation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Adaptive Time Stepping for Obstacles</sub></b></td>
    <td align="left"  width="600px"><sub>Take into account obstacle velocities when calculating the number of frame substeps. Enabling may improve the accuracy of fluid-solid interactions for fast moving obstacles.</sub></td>
  </tr>
</table>

### Simulation Stability

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Jitter</sub></b></td>
    <td align="left"  width="600px"><sub>The amount of random jitter that is added to newly spawned fluid particles. Higher values may improve simulation accuracy. Lower values may introduce symmetric artefacts into the resulting simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>PIC/FLIP Ratio</sub></b></td>
    <td align="left"  width="600px"><sub>The ratio of PIC velocity to FLIP velocity to use when updating particle velocities.
 The PIC method is not very accurate, but stable. The FLIP velocity method is very accurate, but less stable. Using a value of 0.0 results in a completely FLIP simulation, while using a value of 1.0 results in a completely PIC simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>CFL Condition Number (Safety Factor)</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum number of grid cells that a particle may travel in a single time step.
 A larger number may speed up simulation computation time by reducing the number of required substeps at the cost of accuracy. A smaller number may slow down simulation computation time by increasing the number of required substeps, but may produce a more accurate simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Remove Particles With Extreme Velocities</sub></b></td>
    <td align="left"  width="600px"><sub>Attempt to remove particles with extreme velocities that would cause the simulator to exceed the maximum number of allowed frame substeps. Enabling this option may prevent simulation blow-up in extreme cases. Disable this option if fast moving fluid is disappearing from the simulation domain.</sub></td>
  </tr>
</table>

### Multithreading and GPU Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Threading Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Specify how to choose the number of simulation threads.<br>
<b>Auto-detect</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Automatically determine the number of threads to use based on CPU.<br>
<b>Fixed</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Manually set the number of simulation threads to use.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>GPU Scalar Field</sub></b></td>
    <td align="left"  width="600px"><sub>Enable GPU accelerated scalar field computations. These computations are used during mesh generation and velocity field advection.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>GPU Particle Advection</sub></b></td>
    <td align="left"  width="600px"><sub>Enable GPU accelerated particle advection computations. These computations are used for integrating fluid and whitewater particles through the velocity field.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>CPU/GPU Ratio</sub></b></td>
    <td align="left"  width="600px"><sub>Ratio of CPU to GPU usage for calculations that can be run on both the CPU and GPU simultaneously.<br>
<b><i>TIP:</i></b> For users with a fast processor and multiple cores (at least 4), settings this value to 1.0 may maximize performance.</sub></td>
  </tr>
</table>

### Performance and Optimization

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Async Meshing</sub></b></td>
    <td align="left"  width="600px"><sub>Run the mesh generation process in a separate thread while the simulation is running. Enabling may increase simulation performance but will use more RAM.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Precompute Static Obstacles</sub></b></td>
    <td align="left"  width="600px"><sub>Precompute and save data for static obstacles. If enabled, the simulator will avoid recomputing data for non-animated obstacles. Enabling may increase simulation performance in scenes with both static and animated obstacles, but will use more RAM.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Reserve Temporary Grid Memory</sub></b></td>
    <td align="left"  width="600px"><sub>Reserve space in memory for temporary grids. If enabled, the simulator will avoid reallocating/deallocating memory for temporary grids. Enabling may increase performance in scenes with animated obstacles, but will use more RAM.</sub></td>
  </tr>
</table>