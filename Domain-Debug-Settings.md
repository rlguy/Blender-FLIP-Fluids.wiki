This page documents the domain settings for the **FLIP Fluid Debug** panel.

- [Parameters](#parameters)
  * [Grid Display Settings](#grid-display-settings)
  * [Fluid Particle Display Settings](#fluid-particle-display-settings)
  * [Force Field Display Settings](#force-field-display-settings)
  * [Misc. Debug Settings](#misc-debug-settings)

Parameters
---

The **Enable Fluid Particle Debugging**, **Enable Force Field Debugging**, and **Enable Obstacle Debugging** parameters in this panel must be set **before** baking for changes in the simulation to take effect.

### Grid Display Settings

Visualize the domain grids using this helpful tool.

**Related Topics:**
- [[What is the simulation grid?|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]
- [[How large should I make my domain object?|Domain-Object-Settings#how-large-should-i-make-my-domain-object]]

![image](https://user-images.githubusercontent.com/4285191/189230058-05ceb927-2466-4c97-bee7-ed771e1dfc8c.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Display Grid</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to visualize the domain simulation or meshgrid.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Grid Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The type of grid to display in the viewport.<br>
<b>Simulation Grid</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display the domain simulation grid.<br>
<b>Final Mesh Grid</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display the final quality domain mesh grid.<br>
<b>Preview Mesh Grid</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display the preview quality domain mesh grid.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Draw Scale</sub></b></td>
    <td align="left"  width="600px"><sub>The number of voxels that a single voxel (grid spacing) in the viewport represents. For example, if set to 1, the viewport will display a 1:1 mapping of voxels. If set to 2, each viewport voxel will represent a 2x2x2 block of voxels. If set to 3, each viewport voxel will represent a 3x3x3 block of voxels.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Grids</sub></b></td>
    <td align="left"  width="600px"><sub>Select which of the X/Y/Z grids are displayed in the viewport.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Grid Colors</sub></b></td>
    <td align="left"  width="600px"><sub>Display colors of the X/Y/Z grids.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Grid Offsets</sub></b></td>
    <td align="left"  width="600px"><sub>The axis draw offsets of each X/Y/Z grid.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Snap Offsets to Grid</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, each of the X/Y/Z grids will be drawn so that they are aligned to the domain voxel locations.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Display Bounds</sub></b></td>
    <td align="left"  width="600px"><sub>Display the true bounds of the domain. The outside of the domain object is coated with a thin solid layer. The thickness of this layer depends on the domain resolution. Enabling this option will visualize the actual bounds of the domain fluid region.<br><b>TIP:</b> This visualization is useful for setting an object as a ground/floor for rendering.</sub></td>
  </tr>
</table>

### Fluid Particle Display Settings

This tool helps visualize the underlying fluid particles of the simulation.

**_TIP:_** If enabling fluid particle debugging, the fluid surface will block your view of the fluid particles. Hide the fluid surface object, or set the object draw type to _wireframe_ to get a better view of the particles.

![image](https://user-images.githubusercontent.com/4285191/189230499-9ace948a-4829-448f-b0b2-44460ecc55e3.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Fluid Particle Debugging</sub></b></td>
    <td align="left"  width="600px"><sub>Enable simulator to export fluid particle data and to visualize and debug problems with fluid particles. This setting must be enabled before baking a fluid simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Low Color Speed</sub></b></td>
    <td align="left"  width="600px"><sub>The low speed value used for visualizing fluid particle velocities. Speed units are in <i>m/s</i>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>High Color Speed</sub></b></td>
    <td align="left"  width="600px"><sub>The high speed value used for visualizing fluid particle velocities. Speed units are in <i>m/s</i>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Low Speed Color</sub></b></td>
    <td align="left"  width="600px"><sub>The colour to be used for visualizing low speed fluid particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>High Speed Color</sub></b></td>
    <td align="left"  width="600px"><sub>The colour to be used for visualizing high speed fluid particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gradient Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The type of gradient to use for visualizing fluid particle velocities.<br>
<b>No Gradient</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Do not interpolate between colours. Fluid particles with speed less than the<br> 
&nbsp;&nbsp;&nbsp;&nbsp;<b>High Color Speed</b> value will be drawn with the <b>Low Speed Color</b>. Fluid particles<br>
&nbsp;&nbsp;&nbsp;&nbsp;with speed greater than or equal to the <b>Low Color Speed</b> value will be drawn<br>
&nbsp;&nbsp;&nbsp;&nbsp;with the <b>High Speed Color</b>.<br>
<b>RGB Gradient</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Interpolate between colours in the RGB colourspace.<br>
<b>HSV Gradient</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Interpolate between colours in the HSV colourspace.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Size</sub></b></td>
    <td align="left"  width="600px"><sub>Draw size of the fluid particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Draw Bounds</sub></b></td>
    <td align="left"  width="600px"><sub>If an object is set for this parameter, only draw fluid particles that are inside of the object's axis-aligned bounding box.</sub></td>
  </tr>
</table>

### Force Field Display Settings

This tool helps visualize the the vector field of [[Force Field Objects|Force-Field-Object-Settings]].

**Related Topics**
- [[Force Field Resolution|Domain-World-Settings#force-field-resolution]]
- [Video Guide: Mastering Force Fields (timestamp: 7:03)](https://youtu.be/bXhMpzERHpk?t=423)

![image](https://user-images.githubusercontent.com/4285191/189230782-4c27da84-e61a-43c7-bacc-da0e72618d60.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Force Field Debugging</sub></b></td>
    <td align="left"  width="600px"><sub>Enable simulator to export vector field data and to visualize and debug problems with force fields. This setting must be enabled before baking a fluid simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Low Color Force</sub></b></td>
    <td align="left"  width="600px"><sub>The low force strength value used for visualizing vector field forces. Force strength units are in <i>m/s^2</i> (a value of 9.8 m/s^2 is roughly equivilant to the strength of gravity).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>High Color Force</sub></b></td>
    <td align="left"  width="600px"><sub>The high force strength value used for visualizing vector field forces. Force strength units are in <i>m/s^2</i> (a value of 9.8 m/s^2 is roughly equivilant to the strength of gravity).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Low Force Color</sub></b></td>
    <td align="left"  width="600px"><sub>The colour to be used for visualizing low force strength vector field forces.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>High Force Color</sub></b></td>
    <td align="left"  width="600px"><sub>The colour to be used for visualizing high force strength vector field forces.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gradient Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The type of gradient to use for visualizing vector field forces.<br>
<b>No Gradient</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Do not interpolate between force strengths. Forces with strength less than the<br> 
&nbsp;&nbsp;&nbsp;&nbsp;<b>High Color Force</b> value will be drawn with the <b>Low Force Color</b>. Forces<br>
&nbsp;&nbsp;&nbsp;&nbsp;with strength greater than or equal to the <b>Low Color Force</b> value will be drawn<br>
&nbsp;&nbsp;&nbsp;&nbsp;with the <b>High Force Color</b>.<br>
<b>RGB Gradient</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Interpolate between colours in the RGB colourspace.<br>
<b>HSV Gradient</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Interpolate between colours in the HSV colourspace.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Display Amount</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of vector field data to display in the viewport.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Line Size</sub></b></td>
    <td align="left"  width="600px"><sub>Line thickness for vector field visualization.</sub></td>
  </tr>
</table>

### Misc. Debug Settings

![image](https://user-images.githubusercontent.com/4285191/189231257-25d938fc-7234-4fa7-b5be-9e7d2c6d32a2.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Obstacle Debugging</sub></b></td>
    <td align="left"  width="600px"><sub>Enable simulator to export obstacle data and to visualize and debug problems with obstacle. This setting must be enabled before baking a fluid simulation.<br>
<b><i>TIP:</i></b> If enabling obstacle debugging, the obstacle objects will block the view of the obstacle visualization. Hide the obstacle objects to get a better view of the debug visualization.<br>
See the first tip in our <a href="https://blendermarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow">10 Tips to Improve Your FLIP Fluids Workflow</a> article/video for how to effectively use this feature to debug issues with obstacles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Display Console Output</sub></b></td>
    <td align="left"  width="600px"><sub>Display simulation info and progress in the Blender System Console window. This window can be opened in the Windows OS with "Blender > Window > Toggle System Console" or by launching Blender from the terminal or command line on MacOS/Linux.</sub></td>
  </tr>
</table>