This page documents the domain settings for the 'FLIP Fluid World' panel.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

### World Size

<table>
  <tr>
    <td align="right" width="200"><b><sub>World Scaling Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Which mode to use when setting the physical size of the domain. You can switch seamlessly between modes. When you update the world scale in one mode, the other mode will be automatically updated to be equivalent.<br>
<b>Relative</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Set the physical size of the domain relative to the size of a Blender Unit in meters. If set to 1.0, this will mean that 1 Blender unit will be equivalent to 1.0 meters in the simulation.<br>
<b>Absolute</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Set the physical size of the domain by specifying the size of the longest side of the domain in meters. If set to 12.0, the longest side of the domain will be equivalent to 12.0 meters long in the simulation.</sub></td>
</table>

#### The importance of scale

The simulation world size is an important factor for realistic and predictable results in simulation. The world size tells the simulator how large the physical domain space should be. Setting an appropriate scale will ensure that your fluid moves at realistic speeds and can make the difference between simulating a small mug of coffee and a large section of a beach.

Another important factor is to ensure that animated objects that interact with the fluid are also moving at realistic speeds. Be aware that changing the world size will also affect the calculated speeds of your objects.

#### How to use Relative and Absolute world scaling in your workflow

The world scaling UI has been designed so that you can switch seamlessly between Relative and Absolute mode. The UI will also display the exact X, Y, and Z dimensions of your domain in meters so that you can confirm the physical size of your domain.

Use **Absolute mode** to first set a known physical size for your domain and then switch to **Relative mode** for the rest of your simulation setup. By switching to **Relative Mode**, the scale will be consistent whenever you change the size of your domain.

Here is an example workflow. Let's say you have a boat model in your scene and that it is not modeled to the scale of 1 Blender Unit = 1 meter, but you know the boat should be 36 meters long in real life. Here's how you can use Absolute and Relative scaling in your workflow:

1. Create a domain and size the length of your domain to match the length of the boat model
2. Using **Absolute mode**, set the domain length to 36 meters
3. Switch to **Relative mode** and expand the domain to the size of your liking

Now that you have set the Absolute scale and switched to Relative scale, the domain will always have a consistent scale when resizing your domain where your boat is always simulated as 36.0 meters long. So easy!

#### When not to alter the world scaling option

The world scale should not be altered from the default if the fluid will react to other Blender simulation systems such as the rigid body simulator. In this case, the simulation should be modeled to scale where 1 Blender Unit = 1 Meter. This is so that the FLIP Fluids simulation will have the same simulation scale as the other Blender simulation systems. Keep in mind that the frame rate in all systems will need to be the same so that timing is also consistent.

#### Tips on simulating small world sizes

The FLIP simulation method excels at simulating large splashy bodies of water and the default settings are set up nicely for these types of large scale scenarios. For small world sizes that are roughly less than 0.5 meters, you may need to adjust some settings to achieve better results. Here are some tips on how to improve setups when using small world scales:
- The FLIP simulation method is naturally chaotic and splashy, which may not be ideal for small fluids. Increasing the [[PIC/FLIP Ratio in the Advanced Settings Panel|Domain-Advanced-Settings#simulation-stability]] will help calm down your fluids to look more realistic at small scales.
- Smaller world scales can often take longer to to compute. This is because computation time can be proportional to how quickly the fluid moves through the domain. Smaller scale fluids will move more quickly through the domain compared to large scale fluid. When fluid is moving quickly, the simulator will need to process extra substeps per frame in order to keep the simulation stable and accurate. See this documentation topic int he FLIP Fluid Advanced panel for a more in depth explanation on substeps: [[What are substeps, and how do the min, max, and CFL parameters relate to each other?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]].
- Small scale fluid effects are often animated in slow motion. At real-time speeds, small fluid effects will often move a large distance between frames which can result in a loss of visual detail for the viewer. Simulating in slow motion can help show the beautiful motion of your simulated fluid. Another benefit of slow motion fluid simulations is that they can be quicker to process due to less motion between frames resulting in a lower number of substeps (see above tip). The speed of the simulation can be adjusted using the [[Speed parameter in the FLIP Fluid Simulation panel|Domain-Simulation-Settings#time-settings]].
- As simulation scales become smaller, simulating surface tension forces become more important for realism. [[See the surface tension documentation below|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-World-Settings#surface-tension]].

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
<b><i>NOTE:</i></b> The visual 'thickness' of the fluid is dependant on the size of the simulation domain. For example, a viscosity value may appear 'thick' in a small domain size, but if the same value is used in a larger domain, the fluid may appear visually 'thin'.
<br>
<b><i>NOTE:</i></b> The viscosity value does not correspond to any real-life physical quantity. It is just a number that specifies the amount of viscosity.<br>
<b><i>TIP:</i></b> The viscosity method is highly accurate for high viscosity fluids that buckle and coil and this level of accuracy will increase simulation time. For very low viscosity or thin fluids, enabling the viscosity solver can be overkill. A trick to bypass the solver for very low viscosity fluids is to instead increase the [[PIC/FLIP Ratio setting in the Advanced Panel|Domain-Advanced-Settings#simulation-stability]]. This will lower the accuracy of the simulation which naturally results in a more viscous looking fluid. Try comparing the default value of 0.05 with a value of 1.0 to get an idea for how this changes the behaviour of the fluid.</sub></td>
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
    <td align="left"  width="600px"><sub>Displays the estimated number of substeps per frame that the simulator will run in order to keep simulation stable during surface tension computation. This number will depend on domain resolution and size, framerate, amount of surface tension, and surface tension accuracy.<br>
<b><i>NOTE:</i></b> The number of estimated substeps may exceed the <i>Max Substeps</i> value in the [[Advanced Settings panel|Domain-Advanced-Settings#frame-substeps]]. In this case, the <i>Max Substep</i> value should be increased to at least the number of estimated substeps.<br>
<b><i>Related Documentation:</i></b> [[What are substeps, and how do the min, max, and CFL parameters relate to each other?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]]. </sub></td>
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