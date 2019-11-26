This page documents the domain settings for the 'FLIP Fluid Stats' panel.

Parameters
---

<table>
  <tr>
    <td align="right" width="200"><b><sub>Info Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The type of simulation stats/info to display.<br>
<b>Cache Info</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display stats/info about the entire simulation cache.<br>
<b>Frame Info</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display stats/info about a specific frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Frame</sub></b></td>
    <td align="left"  width="600px"><sub>Frame number to use when the <b>Info Display Mode</b> is set to <b>Frame Info</b></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Lock to Timeline</sub></b></td>
    <td align="left"  width="600px"><sub>Lock the <b>Frame</b> setting to the current position in the Blender timeline. This setting is only active when the <b>Info Display Mode</b> is set to <b>Frame Info</b></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export to CSV</sub></b></td>
    <td align="left"  width="600px"><sub>Export the simulation stats/info as a CSV file.</sub></td>
  </tr>
</table>

Info Display
---

### Cache Info

#### Cache Simulation Stats

<table>
  <tr>
    <td align="right" width="200"><b><sub>Completed Frames</sub></b></td>
    <td align="left"  width="600px"><sub>The current number of completed frames and total number of frames in the current simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Estimated Time Remaining</sub></b></td>
    <td align="left"  width="600px"><sub>Estimation of how much time is remaining in the current simulation. This is a very rough approximation based upon on the compute time of previous frames and may not reflect the actual time remaining.
 This setting is only displayed if a simulation is currently running.</sub></td>
  </tr>
</table>

#### Cache Timing Stats

<table>
  <tr>
    <td align="right" width="200"><b><sub>Simulation Step</sub></b></td>
    <td align="left"  width="600px"><sub>The step of the simulation to display timing info about. See <a href="#simulation-steps"><i>Simulation Steps</i></a>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Percentage</sub></b></td>
    <td align="left"  width="600px"><sub>The proportion of time spent calculating a <b>Simulation Step</b> for all completed frames.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Time</sub></b></td>
    <td align="left"  width="600px"><sub>The cumulative time spent calculating a <b>Simulation Step</b> for all completed frames.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Total</sub></b></td>
    <td align="left"  width="600px"><sub>The cumulative computation time of all completed frames.</sub></td>
  </tr>
</table>

#### Cache Mesh Stats

<table>
  <tr>
    <td align="right" width="200"><b><sub>Mesh Type</sub></b></td>
    <td align="left"  width="600px"><sub>The type of mesh to display info about. See <a href="#mesh-types"><i>Mesh Types</i></a>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Size</sub></b></td>
    <td align="left"  width="600px"><sub>The cumulative file size of all meshes of <b>Mesh Type</b> for all completed frames.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Total</sub></b></td>
    <td align="left"  width="600px"><sub>The total file size of all meshes for all completed frames.</sub></td>
  </tr>
</table>

### Frame Info

#### Frame Simulation Stats

<table>
  <tr>
    <td align="right" width="200"><b><sub>Frame ID</sub></b></td>
    <td align="left"  width="600px"><sub>The simulator frame number.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Time Step</sub></b></td>
    <td align="left"  width="600px"><sub>The incremental change in simulation time over the entire frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Substeps</sub></b></td>
    <td align="left"  width="600px"><sub>The number of substeps computed for the frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Particles</sub></b></td>
    <td align="left"  width="600px"><sub>The total number of fluid particles at the end of the frame computation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Particles</sub></b></td>
    <td align="left"  width="600px"><sub>The total number of whitewater particles at the end of the frame computation.</sub></td>
  </tr>
</table>

#### Frame Timing Stats

<table>
  <tr>
    <td align="right" width="200"><b><sub>Simulation Step</sub></b></td>
    <td align="left"  width="600px"><sub>The step of the simulation to display timing info about. See <a href="#simulation-steps"><i>Simulation Steps</i></a>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Percentage</sub></b></td>
    <td align="left"  width="600px"><sub>The proportion of time spent calculating a <b>Simulation Step</b> during the frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Time</sub></b></td>
    <td align="left"  width="600px"><sub>The time spent calculating a <b>Simulation Step</b> during the frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Total</sub></b></td>
    <td align="left"  width="600px"><sub>The total computation time for the frame.</sub></td>
  </tr>
</table>

#### Frame Mesh Stats

<table>
  <tr>
    <td align="right" width="200"><b><sub>Mesh Type</sub></b></td>
    <td align="left"  width="600px"><sub>The type of mesh to display info about. See <a href="#mesh-types"><i>Mesh Types</i></a>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Verts</sub></b></td>
    <td align="left"  width="600px"><sub>The number of vertices that the frame mesh contains.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Faces</sub></b></td>
    <td align="left"  width="600px"><sub>The number of triangles that the frame mesh contains.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Size</sub></b></td>
    <td align="left"  width="600px"><sub>The file size of frame mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Total</sub></b></td>
    <td align="left"  width="600px"><sub>The total file size of all meshes for the frame.</sub></td>
  </tr>
</table>

Info Types
---

### Simulation Steps

<table>
  <tr>
    <td align="right" width="200"><b><sub>Mesh Generation</sub></b></td>
    <td align="left"  width="600px"><sub>Generate simulation output meshes and data.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Velocity Advection</sub></b></td>
    <td align="left"  width="600px"><sub>Advect the velocity field.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Particles</sub></b></td>
    <td align="left"  width="600px"><sub>Update fluid particle velocities and advect fluid particles through the velocity field.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Pressure Solver</sub></b></td>
    <td align="left"  width="600px"><sub>Solve pressure for incompressible fluid.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Solver</sub></b></td>
    <td align="left"  width="600px"><sub>Simulate whitewater particles and whitewater particle generation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viscosity Solver</sub></b></td>
    <td align="left"  width="600px"><sub>Solve viscosity system</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Simulation Objects</sub></b></td>
    <td align="left"  width="600px"><sub>Update fluid objects, inflows, outflows, and obstacles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Other</sub></b></td>
    <td align="left"  width="600px"><sub>All other simulation computations not listed above.</sub></td>
  </tr>
</table>

### Mesh Types

<table>
  <tr>
    <td align="right" width="200"><b><sub>Surface</sub></b></td>
    <td align="left"  width="600px"><sub>Final quality fluid surface mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Preview</sub></b></td>
    <td align="left"  width="600px"><sub>Preview quality fluid surface mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Foam</sub></b></td>
    <td align="left"  width="600px"><sub>Whitewater foam particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble</sub></b></td>
    <td align="left"  width="600px"><sub>Whitewater bubble particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray</sub></b></td>
    <td align="left"  width="600px"><sub>Whitewater spray particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust</sub></b></td>
    <td align="left"  width="600px"><sub>Whitewater dust particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particles</sub></b></td>
    <td align="left"  width="600px"><sub>Fluid particles and fluid particle debug info.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Obstacle</sub></b></td>
    <td align="left"  width="600px"><sub>Solid obstacles and solid obstacle debug info.</sub></td>
  </tr>
</table>