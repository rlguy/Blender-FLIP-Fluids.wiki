This page documents the domain settings for the 'FLIP Fluid World' panel.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

### World Size

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable World Scaling</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the domain to be scaled to a real world size.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>World Size</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the domain size to this value in meters. The longest side of the domain bounding box will be scaled to fit this value. This setting is only active if <b>Enable World Scaling</b> is enabled.</sub></td>
  </tr>
</table>

### Gravity

<table>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The value of gravity that will be used in this simulation.<br>
<b>Scene</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use the gravity vector defined in the <i>Blender > Properties > Scene</i> tab.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a custom defined gravity vector.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gravity</sub></b></td>
    <td align="left"  width="600px"><sub>Gravity vector value to use if <b>Gravity Mode</b> is set to <b>Custom</b>.</sub></td>
  </tr>
</table>

### Viscosity

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Viscosity</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the viscosity solver.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viscosity</sub></b></td>
    <td align="left"  width="600px"><sub>The value of viscosity to use in this simulation. A higher viscosity value relates to a 'thicker' fluid.<br>
<b><i>TIP:</i></b> The visual 'thickness' of the fluid is dependant on the size of the simulation domain. For example, a viscosity value may appear 'thick' in a small domain size, but if the same value is used in a larger domain, the fluid may appear visually 'thin'.<br>
<b><i>TIP:</i></b> The viscosity method is highly accurate for high viscosity fluids that buckle and coil and this level of accuracy will increase simulation time. For very low viscosity or thin fluids, enabling the viscosity solver can be overkill. A trick to bypass the solver for very low viscosity fluids is to instead increase the [[PIC/FLIP Ratio setting in the Advanced Panel|Domain-Advanced-Settings#simulation-stability]]. This will lower the accuracy of the simulation which naturally results in a more viscous looking fluid. Try comparing the default value of 0.05 with a value of 1.0 to get an idea for how this changes the behaviour of the fluid.<br>
<b><i>NOTE:</i></b> The viscosity value does not correspond to any real-life physical quantity. It is just a number that specifies the amount of viscosity.</sub></td>
  </tr>
</table>

### Surface Tension

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Surface Tension</sub></b></td>
    <td align="left"  width="600px"><sub>Enabled the surface tension solver. Surface tensions forces help create realistic small-scale effects by simulating the natural cohesion of surface molecules that cause fluids to form into beads, drip, and add an elastic look to splashes.<br>
<b><i>TIP:</i></b> Fluid sheeting in combination with surface tension can help create beautiful splashing effects! <a href="https://youtu.be/1IDQSGk7rcA">See comparison video</a><br>
<b><i>NOTE:</i></b> The visual amount of tension on the fluid is dependant on the size of the simulation domain. For example, a surface tension value may appear large in a small domain size, but if the same value is used in a larger domain, the fluid may appear with a visually low amount of surface tension.<br>
<b><i>NOTE:</i></b> The surface tension value does not correspond to any real-life physical quantity. It is just a number that specifies the amount of surface tension.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Accuracy</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of accuracy when calculating surface tension. Increasing accuracy will produce more accurate simulation results and can help eliminating surface 'oscillation' artifacts but will require more simulation substeps which will lead to longer baking times.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Estimated Substeps (Info)</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the estimated number of substeps per frame that the simulator will run in order to keep simulation stable during surface tension computation. This number will depend on domain resolution and size, framerate, amount of surface tension, and surface tension accuracy.</sub></td>
  </tr>
</table>

### Sheeting Effects

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Sheeting Effects</sub></b></td>
    <td align="left"  width="600px"><sub>Enables sheeting/gap-filling feature. Fluid sheeting fills in gaps between particles to help preserve this fluid sheets and splashes.<br>
<b><i>TIP:</i></b> Fluid sheeting in combination with surface tension can help create beautiful splashing effects! <a href="https://youtu.be/1IDQSGk7rcA">See comparison video</a></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Sheeting Strength</sub></b></td>
    <td align="left"  width="600px"><sub>The rate at which new sheeting particles are added. A higher value will add sheeting particles more often and fill in gaps more quickly.<br>
<b><i>TIP:</i></b> The sheeting effects feature is an artificial simulation technique that fills in gaps by adding more fluid to the domain. Prolonged use of sheeting in a simulation can result in an increased volume of generated fluid. Sheeting effects should be used sparingly and only when needed. A technique of keyframing the <i>Sheeting Strength</i> parameter down to 0.0 after the sheeting effect is no longer needed (such as after a splash) can be used to reduce the amount of newly generated fluid.<br>
<b><i>TIP:</i></b> The amount of sheeting strength against an obstacle object can be scaled by setting the sheeting strength multiplier in the [[Obstacle Properties|Obstacle-Object-Settings#obstacle-properties]].</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Sheeting Thickness</sub></b></td>
    <td align="left"  width="600px"><sub>How thick to fill in gaps.<br>
<b><i>TIP:</i></b> Using a thickness that is too low may reduce how well the simulator is able to fill in gaps. Values less than <b>0.05</b> are not recommended.</sub></td>
  </tr>
</table>

### Boundary Friction

<table>
  <tr>
    <td align="right" width="200"><b><sub>Boundary Friction</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of friction on the domain boundary walls.</sub></td>
  </tr>
</table>