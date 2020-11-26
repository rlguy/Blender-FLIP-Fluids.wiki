This page documents the domain settings for the 'FLIP Fluid Advanced' panel. Although it may be intimidating the adjust settings labelled as _Advanced_, we do recommend learning about some of these settings and understanding how they can affect the simulation. We recommend paying attention to the _Min/Max Substeps_, _Safety Factor (CFL Number)_, and _PIC/FLIP Ratio_ parameters especially.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

### Frame Substeps

<table>
  <tr>
    <td align="right" width="200"><b><sub>Min Substeps</sub></b></td>
    <td align="left"  width="600px"><sub>Minimum number of substeps per frame calculatation. See the <i>What are substeps?</i> topic below for a detailed explainanation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Substeps</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum number of substeps per frame calculatation. See the <i>What are substeps?</i> topic below for a detailed explainanation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Adaptive Time Stepping for Obstacles</sub></b></td>
    <td align="left"  width="600px"><sub>Take into account obstacle velocities when calculating the number of frame substeps. Enabling may improve the accuracy of fluid-solid interactions for fast moving obstacles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Adaptive Time Stepping for Force Fields</sub></b></td>
    <td align="left"  width="600px"><sub>Take into account force field velocities when calculating the number of frame substeps. Enabling may improve the accuracy of fluid-forcefield interactions for fast moving animated forces objects, or animated force field parameters.<br><br>
<b><i>Note:</i></b> This option is rarely needed and can add a lot of extra time to the simulation. The force field physics are often quite forgiving for fast moving force fields, unlike fast moving obstacles.</sub></td>
  </tr>
</table>

### Simulation Stability

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Jitter</sub></b></td>
    <td align="left"  width="600px"><sub>The amount of random jitter that is added to newly spawned fluid particles. Higher values may improve simulation accuracy. Lower values may introduce symmetric artifacts into the resulting simulation.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Jitter Surface Particles</sub></b></td>
    <td align="left"  width="600px"><sub>If disabled, only fluid that is within the interior of the fluid or inflow object will be jittered. Enabling this object will jitter both surface and interior particles and may cause bumpy mesh artifacts.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>PIC/FLIP Ratio</sub></b></td>
    <td align="left"  width="600px"><sub>The ratio of PIC velocity to FLIP velocity to use when updating particle velocities.
 The PIC method is not very accurate, but stable. The FLIP velocity method is very accurate, but less stable. Using a value of 0.0 results in a completely FLIP simulation, while using a value of 1.0 results in a completely PIC simulation.<br><br>
<b><i>TIP:</i></b> If you are simulating a very low viscosity fluid, try increasing this value instead of using the [[viscosity solver in the World Panel|Domain-World-Settings#viscosity]]. For very low viscosity or thin fluids, enabling the viscosity solver can be overkill. A trick to bypass the solver for very low viscosity fluids is to instead increase the PIC/FLIP Ratio. This will lower the accuracy of the simulation which naturally results in a more viscous looking fluid. Try comparing the default value of 0.05 with a value of 1.0 to get an idea for how this changes the behaviour of the fluid.<br><br>
<b><i>TIP:</i></b> If your simulation is too splashy, try increasing this value. A higher PIC/FLIP Ratio will damp/dissipate the motion of the fluid which will help the fluid settle more quickly. The default value of 0.05 is good for a large splashy ocean, but you may want to increase this value to 0.5 or higher for simulating a small scale glass of water.<br></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>CFL Condition Number (Safety Factor)</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum number of grid cells that a particle may travel in a single time step.
 A larger number may speed up simulation computation time by reducing the number of required substeps at the cost of accuracy. A smaller number may slow down simulation computation time by increasing the number of required substeps, but may produce a more accurate simulation. See the <i>What are substeps?</i> topic below for a detailed explainanation</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Remove Particles With Extreme Velocities</sub></b></td>
    <td align="left"  width="600px"><sub>Attempt to remove particles with extreme velocities that would cause the simulator to exceed the maximum number of allowed frame substeps. Enabling this option may prevent simulation blow-up in extreme cases. Disable this option if fast moving fluid is disappearing from the simulation domain.</sub></td>
  </tr>
</table>

### Multithreading Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Threading Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Specify how to choose the number of simulation threads.<br>
<b>Auto-detect</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Automatically determine the number of threads to use based on CPU.<br>
<b>Fixed</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Manually set the number of simulation threads to use.</sub></td>
  </tr>
</table>

### Warnings and Errors:

<table>
  <tr>
    <td align="right" width="200"><b><sub>Disable Changing Topology Warning</sub></b></td>
    <td align="left"  width="600px"><sub>If attemping to use an animated mesh that changes topology between frames, the addon will display a warning and stop the baking process. Enable this option to bypass the changing topology warning.<br>
    <b>WARNING:</b> Mesh data velocity cannot and will not be computed for meshes that change topology between frames. This may result in innacurate fluid-solid interaction since these objects will not be able to effectively push around the fluid.</sub></td>
  </tr>
</table>

## What are substeps, and how do the min, max, and CFL parameters relate to each other?

Substeps are the number of times that the fluid solver will perform calculations during a frame. Sometimes the fluid solver will only require one substep during a frame. Sometimes multiple substeps will be needed in order to keep the simulation accurate and stable.

The simulator automatically figures out how many substeps to calculate during a frame. The number of substeps required is based on the velocity of the fluid and the density of the simulation grid. The faster the fluid particles, the more substeps the simulator will take. The simulator calculates the fluid physics equations on a grid and if fluid particles are moving fast, they will be travelling over multiple grid cells during a frame. The grid cells that the particles travel over are 'skipped' in calculations and this is what leads to decreased accuracy. The skipped grid cells could have important data that would  have altered the trajectory of the particle, such as velocity data telling the particle to move away from an obstacle instead of passing through it. Taking more substeps leads to particles skipping less grid cells and also leads to more consistent physics.

In general, more substeps during a frame increases simulation accuracy. The **Min Substeps** and **Max Substeps** parameters are guidelines for the simulator on the range of substeps it should take during a frame. 
- The **Min Substeps** parameter is like a minimum threshold of accuracy that will force the simulator to take at least this many substeps during a frame.
- The **Max Substeps** parameter sets the limit for how many substeps the simulator is allowed to take during a frame. If some fluid particles are moving fast enough so that the required number of substeps exceeds this parameter, the simulator will remove these particles from the simulation. The reason for having this parameter is to prevent simulation 'blow ups' in extreme cases. There is a chance that a particle may become unstable and take on an extremely high velocity. This could cause the simulator to require a very large number of substeps during a frame, blowing up the baking time. There is also a chance this particle could affect the data of other particles leading to a chain reaction. Having a limit for the number of substeps will eliminate this unstable particle before it can cause any trouble.
- The **CFL Number** (which is short for Courant–Friedrichs–Lewy condition number and is a common parameter in simulation) is a constraint on how the simulator figures out how many substeps to take during a frame. This number is the maximum number of grid cells a particle can travel in a single substep. So if the CFL is set to two, the simulator will perform enough substeps so that the fastest moving particle travels no more than two grid cells during a single substep. 
    - **Tip**: for large scale simulations, such as oceans, beaches, or other slow moving bodies of water, you can often get away with a higher CFL number such as 10 or 15 without affecting results. This can greatly improve simulation baking time, and even double or triple the speed in high resolution simulations. However, if you have thin obstacles or very quick moving obstacles, this may affect accuracy or [[result in leakage|Scene-Troubleshooting#thin-obstacles-leaking-fluid]]. A thick obstacle, such as a ship's hull moving through the water is a good situation for increasing the CFL number.