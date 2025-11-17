This page documents the statistics info for the Domain **FLIP Fluid Stats** panel.

- [Statistics Info](#statistics-info)
- [Cache Info](#cache-info)
  * [Cache Simulation Stats](#cache-simulation-stats)
  * [Cache Solver Stats](#cache-solver-stats)
    + [Additional Solver Notes](#additional-solver-notes)
  * [Cache Timing Stats](#cache-timing-stats)
  * [Cache Mesh Stats](#cache-mesh-stats)
- [Frame Info](#frame-info)
  * [Frame Simulation Stats](#frame-simulation-stats)
  * [Frame Solver Stats](#frame-solver-stats)
  * [Frame Timing Stats](#frame-timing-stats)
  * [Frame Mesh Stats](#frame-mesh-stats)
- [Info Types](#info-types)
  * [Simulation Stages](#simulation-stages)
  * [Mesh Types](#mesh-types)

# Statistics Info

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/ef6dd849-90fd-471f-a0ba-1464fa23d4e7)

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
    <td align="left"  width="600px"><sub>Export the simulation stats/info as a CSV file. Warning: this feature is out of date will not contain all of the simulation statistics that are currently available.</sub></td>
  </tr>
</table>

# Cache Info

Statistics for when the _**Inflow Display Mode**_ is set to _**Cache Info**_.  This view will display stats for the entire cache.

## Cache Simulation Stats

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/6f49ade3-fa11-49ce-9c8d-3c64e142dc52)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Completed Frames</sub></b></td>
    <td align="left"  width="600px"><sub>The current number of completed frames and total number of frames in the current simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Start Frame</sub></b></td>
    <td align="left"  width="600px"><sub>The starting timeline frame of the simulation cache. This is the first frame on the timeline that the simulation results will be available.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>End Frame</sub></b></td>
    <td align="left"  width="600px"><sub>The ending timeline frame of the simulation cache. This is the last frame on the timeline that the simulation results will be available.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Average Performance Score</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the average performance score across all frames of the cache. For more information on performance score, see <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Performance-Notes-and-Tips#performance-score-and-measuring-performance">Performance Notes > Performance Score and Measuring Performance</a>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Estimated Time Remaining</sub></b></td>
    <td align="left"  width="600px"><sub>Estimation of how much time is remaining in the current simulation. This is a very rough approximation based upon on the compute time of previous frames and may not reflect the actual time remaining.
 This setting is only displayed if a simulation is currently running.</sub></td>
  </tr>
</table>

## Cache Solver Stats

Statistics for the major solvers of the simulator. Currently this includes the pressure solver and viscosity solver if enabled. This section can be viewed to see a summary of the solver status.

![image](https://user-images.githubusercontent.com/4285191/189200749-3708e5bd-0ab8-4417-bc85-0cf92ca0e76a.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Solver Failures</sub></b></td>
    <td align="left"  width="600px"><sub>The number of times that the solver has failed out of the total solving steps run in the simulation. It is okay and normal for the solver to fail infrequently, but if it is failing on multiple consecutive frames, this may result in an unstable simulation. To reduce the chance of a solver failure, or to stabilize a simulation where the solver is failing frequently, increase the number of minimum substeps. Related topic: <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other">What are substeps?</a></sub></td>
<tr>    
    <td align="right" width="200"><b><sub>Max Iterations</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum number of iterations that the solver ran during a solving step in the simulation. The frame at which this maximum occurred is also displayed.</sub></td>
  </tr>
<tr>    
    <td align="right" width="200"><b><sub>Max Error</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum amount of estimated error resulting after a solving step in the simulation. The frame at which this maximum occurred is also displayed.</sub></td>
  </tr>
<tr>    
    <td align="right" width="200"><b><sub>Max Stress</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum amount of stress experienced by the solver during a solving step in the simulation. The frame at which this maximum occurred is also displayed. A stress value over 80% is considered high stress and once this value reaches 100%, the solver can fail which can result in an unstable simulation. To reduce the amount of stress, increase the number of minimum substeps. Related topic: <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other">What are substeps?</a></sub></td>
  </tr>
</table>

### Additional Solver Notes

- **Solver Failure** - When the solver iterations meet the maximum number of iterations (or when the stress level reaches 100%), the solver may fail, meaning that it has not found a suitable approximation to the fluid physics equations. It is normal and okay for a solver to fail infrequently and is sometimes unavoidable. However, if the solver fails frequently and on multiple consecutive frames, this can indicate that the simulation is too complex for the current settings. The solution to reduce solver failures is to increase the number of simulation substeps during a frame ([[What are substeps?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]]).
- **Solver Iterations** - The solvers approximate fluid physics equations by running calculations in a loop repeatedly, with each loop refining the solution until the solution is "accurate enough". Higher iteration numbers lead to longer simulation times and can mean that the solver is having difficulty finding a solution. Increasing substeps ([[What are substeps?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]]) can help the solver find a solution within a lower number of iterations. When the max iterations is reached, this can mean that a solution was not found, and can also sometimes mean that no solution exists. This is what is meant when the solver fails. The amount of iterations is capped to some maximum otherwise the simulator could spend way too long trying to solve the problem or possibly take an infinite amount of time if no solution exists. The maximum number of solver iterations can be increased in the [[Domain > Advanced Settings > Simulation Stability menu|Domain-Advanced-Settings#simulation-stability]].
- **Solver Stress** - The stress level is measured as the number of solver iterations over the maximum allowed solver iterations and is displayed as a percentage value. A value over 80% is considered high and once this value reaches 100%, the solver may fail.
    - Higher resolution simulations and simulations with more liquid generally result in higher solver stress levels.
    - The viscosity solver is much more likely to reach high stress levels compared to the pressure solver due to the nature and complexity of the calculations involved. Using variable viscosity features will often increase the amount of viscosity solver stress by a large amount.
    - Symptoms of an unstable viscosity simulation can be stuttering fluid motion, viscosity not being applied, fluid suspended in air, or other unexpected behavior.
    - Symptoms of an unstable pressure solver or variable density simulation can be fluid 'pops' or 'explosions', fluid collapsing in on itself, or other unexpected behavior.
    - Increasing simulation substeps will often be required to keep variable viscosity and variable density simulations stable. We would recommend increasing the minimum substeps to around 2 - 4 to start with, or higher depending on the complexity of the simulation.
    - Factors that can increase viscosity or variable density solver stress are: higher resolutions, larger differences between viscosity/density values, higher amounts of fluid motion, complexity of simulation (complex obstacle geometry and/or rapid motion of obstacles), and lower frame rates.
- **Estimated Error** - This number is the estimated amount of error of the found solution compared to a "perfect" solution. These numbers are usually small. If the max iterations is reached and the number is large (such as greater than 10.0), this usually indicates that a solution did not exist.

## Cache Timing Stats

![image](https://user-images.githubusercontent.com/4285191/189194443-09201434-e5ef-475f-9a78-110f2f3af145.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Simulation Stage</sub></b></td>
    <td align="left"  width="600px"><sub>The stage of the simulation calculations to display timing info about. The simulator runs dozens of different simulation calculations during a frame. These calculations are categorized into a few separate simulation stages. See <a href="#simulation-stages"><i>Simulation Stages</i></a>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Percentage</sub></b></td>
    <td align="left"  width="600px"><sub>The proportion of time spent calculating a <b>Simulation Stage</b> for all completed frames.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Time</sub></b></td>
    <td align="left"  width="600px"><sub>The cumulative time spent calculating a <b>Simulation Stage</b> for all completed frames.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Total</sub></b></td>
    <td align="left"  width="600px"><sub>The cumulative computation time of all completed frames.</sub></td>
  </tr>
</table>

## Cache Mesh Stats

![image](https://user-images.githubusercontent.com/4285191/189194855-5db5db55-abe3-495d-9371-814c87d9a2b2.png)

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
    <td align="left"  width="600px"><sub>The total file size of all meshes for all completed frames. Notes: this value is not the total file size of the simulation cache and is only the file size of the data that is generated by the simulator. The cache will also store other types of data for managing the simulation that is not accounted for in the simulation statistics. For an accurate cache size, view this information using the filesystem of your OS. Typically, the difference between the total mesh size and the total cache size is not significant.</sub></td>
  </tr>
</table>

# Frame Info

Statistics for when the _**Inflow Display Mode**_ is set to _**Frame Info**_. This view will display stats for a specific frame of the simulation cache.

## Frame Simulation Stats

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/f092de2b-1b85-4bb8-9af3-447443cbf8d6)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Frame ID</sub></b></td>
    <td align="left"  width="600px"><sub>The simulator frame ID number. The ID value starts counting at frame 0.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Time Step</sub></b></td>
    <td align="left"  width="600px"><sub>The incremental change in simulation time over the entire frame measured in seconds.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Substeps</sub></b></td>
    <td align="left"  width="600px"><sub>The number of substeps computed during the frame. Related topic: <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other">What are substeps?></a>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Particles</sub></b></td>
    <td align="left"  width="600px"><sub>The total number of fluid particles at the end of the frame computation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Particles</sub></b></td>
    <td align="left"  width="600px"><sub>The total number of whitewater particles and number of each foam/bubble/spray/dust particle type at the end of the frame computation.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Performance Score</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the performance score for the current frame. For more information on performance score, see <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Performance-Notes-and-Tips#performance-score-and-measuring-performance">Performance Notes > Performance Score and Measuring Performance</a>.</sub></td>
  </tr>
</table>

## Frame Solver Stats

Statistics for the major solvers of the simulator. Currently this includes the pressure solver and viscosity solver if enabled. This section can be viewed to see the solver status during a frame.

For additional notes and information on the solvers, see the topic above: [[Additional Solver Notes|Domain-Stats-Settings#additional-solver-notes]].

![image](https://user-images.githubusercontent.com/4285191/189206640-7fd52fc2-0f6b-442f-a4e2-3dce5a4a5378.png)

![image](https://user-images.githubusercontent.com/4285191/189207811-30b1624f-c906-4119-958d-e67db3865510.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Solver Status</sub></b></td>
    <td align="left"  width="600px"><sub>Whether or not the solver succeeded or failed during this frame. It is okay and normal for the solver to fail infrequently, but if it is failing on multiple consecutive frames, this may result in an unstable simulation. To reduce the chance of a solver failure, or to stabilize a simulation where the solver is failing frequently, increase the number of minimum substeps. Related topic: <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other">What are substeps?</a></sub></td>
<tr>    
    <td align="right" width="200"><b><sub>Iterations</sub></b></td>
    <td align="left"  width="600px"><sub>The number of iterations that the solver ran during this frame.</sub></td>
  </tr>
<tr>    
    <td align="right" width="200"><b><sub>Estimated Error</sub></b></td>
    <td align="left"  width="600px"><sub>The amount of estimated solver error during this frame.</sub></td>
  </tr>
<tr>    
    <td align="right" width="200"><b><sub>Stress Level</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum amount of stress experienced by the solver during this frame. A stress value over 80% is considered high stress and once this value reaches 100%, the solver can fail which can result in an unstable simulation. To reduce the amount of stress, increase the number of minimum substeps. Related topic: <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other">What are substeps?</a></sub></td>
  </tr>
</table>

## Frame Timing Stats

![image](https://user-images.githubusercontent.com/4285191/189195336-68701f9c-cb9d-47c4-b881-80403aa96329.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Simulation Stage</sub></b></td>
    <td align="left"  width="600px"><sub>The stage of the simulation calculations to display timing info about. The simulator runs dozens of different simulation calculations during a frame. These calculations are categorized into a few separate simulation stages. See <a href="#simulation-stages"><i>Simulation Stages</i></a>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Percentage</sub></b></td>
    <td align="left"  width="600px"><sub>The proportion of time spent calculating a <b>Simulation Stage</b> during the frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Time</sub></b></td>
    <td align="left"  width="600px"><sub>The time spent calculating a <b>Simulation Stage</b> during the frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Total</sub></b></td>
    <td align="left"  width="600px"><sub>The total computation time for the frame.</sub></td>
  </tr>
</table>

## Frame Mesh Stats

![image](https://user-images.githubusercontent.com/4285191/189195388-36f5b4f1-9550-4407-8da9-06e1002f8b89.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Mesh Type</sub></b></td>
    <td align="left"  width="600px"><sub>The type of mesh or mesh data to display info about. See <a href="#mesh-types"><i>Mesh Types</i></a>.</sub></td>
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

# Info Types

## Simulation Stages

The simulator will run dozens of different types of simulation calculations during a frame. These different calculations are timed and categorized into a few simulation stages.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Mesh Generation</sub></b></td>
    <td align="left"  width="600px"><sub>Generate simulation output meshes and data.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Velocity Advection</sub></b></td>
    <td align="left"  width="600px"><sub>Compute the initial velocity field of the simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Particles</sub></b></td>
    <td align="left"  width="600px"><sub>Update fluid particle velocities and attributes, and move fluid particles through the velocity field.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Pressure Solver</sub></b></td>
    <td align="left"  width="600px"><sub>Solve for pressure and adjust the velocity field for incompressible fluid.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Solver</sub></b></td>
    <td align="left"  width="600px"><sub>Simulate whitewater particles and whitewater particle generation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viscosity Solver</sub></b></td>
    <td align="left"  width="600px"><sub>Solve and adjust the velocity field according to fluid viscosity.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Simulation Objects</sub></b></td>
    <td align="left"  width="600px"><sub>Update fluid objects, inflows, outflows, and obstacles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Other</sub></b></td>
    <td align="left"  width="600px"><sub>All other simulation computations not listed above. This category includes, but is not limited to: surface tension calculations, particle sheeting, solid boundary and boundary correction handling, and curvature calculations.</sub></td>
  </tr>
</table>

## Mesh Types

The simulation cache will store mesh data and other types of data that will be loaded into Blender.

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
    <td align="right" width="200"><b><sub>Velocity</sub></b></td>
    <td align="left"  width="600px"><sub>Surface velocity attributes.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Speed</sub></b></td>
    <td align="left"  width="600px"><sub>Surface speed attributes.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Vorticity</sub></b></td>
    <td align="left"  width="600px"><sub>Surface vorticity attributes.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Age</sub></b></td>
    <td align="left"  width="600px"><sub>Surface age attributes.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Color</sub></b></td>
    <td align="left"  width="600px"><sub>Surface color attributes.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Source ID</sub></b></td>
    <td align="left"  width="600px"><sub>Surface source ID attributes.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater</sub></b></td>
    <td align="left"  width="600px"><sub>Whitewater vertex mesh for each particle type (foam/bubble/spray/dust).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Velocity</sub></b></td>
    <td align="left"  width="600px"><sub>Whitewater velocity attributes for each particle type (foam/bubble/spray/dust).</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Whitewater ID</sub></b></td>
    <td align="left"  width="600px"><sub>Whitewater ID attributes for each particle type (foam/bubble/spray/dust).</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Whitewater Lifetime</sub></b></td>
    <td align="left"  width="600px"><sub>Whitewater lifetime attributes for each particle type (foam/bubble/spray/dust).</sub></td>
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