This page documents the domain settings for the 'FLIP Fluid World' panel.

# Parameters

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

## World Size

<table>
  <tr>
    <td align="right" width="200"><b><sub>World Scaling Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Which mode to use when setting the physical size of the domain. You can switch seamlessly between modes. When you update the world scale in one mode, the other mode will be automatically updated to be equivalent.<br>
<b>Relative</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Set the physical size of the domain relative to the size of a Blender Unit in meters. If set to 1.0, this will mean that 1 Blender unit will be equivalent to 1.0 meters in the simulation.<br>
<b>Absolute</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Set the physical size of the domain by specifying the size of the longest side of the domain in meters. If set to 12.0, the longest side of the domain will be equivalent to 12.0 meters long in the simulation.</sub></td>
 </tr>
</table>

### The importance of scale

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

## Gravity and Force Fields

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
  <tr>
    <td align="right" width="200"><b><sub>Set to Zero Gravity</sub></b></td>
    <td align="left"  width="600px"><sub>Operator automatically sets the <b>Gravity Mode</b> to <b>Custom</b> and <b>Gravity</b> to 0.0.</sub></td>
  </tr>
</table>

### Force Field Resolution

The _Force Field Resolution_ option is an optimization setting that can be used to speed up force field computation. Similar to many other simulation calculations, force fields calculations are stored on a 3D grid where the resolution value denotes how many voxels that the longest side of the domain is divided into. However, unlike many other simulation caclulations, the force field resolution can be lower than the domain resolution. A lower force field resolution will be quicker to compute as there are less grid voxels to calculate. 

_**Note:** The size of a voxel in a 3D simulation grid can be thought of as a single unit of detail, or the minimum amount of detail that the simulator will be able to resolve. Similar to how the size of a pixel in a 2D image defines the minimum amount of detail that can be seen in a picture._

The _Force Field Resolution_ option provides four level of detail presets for the force field grid:

<table>
  <tr>
    <td align="right" width="200"><b><sub>Force Field Resolution</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of grid resolution to use for force field calculations. Higher resolution improves simulation accuracy at the cost of speed and RAM. Increase to resolve smaller/sharper details in your force field setup. Decrease to lower force field detail, speed up computations, and lower RAM usage.<br>
<b>Low</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Low resolution force field grid. Domain resolution divided by 4.<br>
<b>Medium</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Medium resolution force field grid. Domain resolution divided by 3.<br>
<b>High</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;High resolution force field grid. Domain resolution divided by 2.<br>
<b>Ultra</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Very high resolution force field grid. Matches domain resolution.</sub></td>
  </tr>
</table>

### Which force field resolution should I choose?

Choosing the right force field resolution will optimize your simulation to maximize performance while keeping a sufficient level of physics detail. This section will provide general guidelines for which resolution mode to choose.

#### Static Force Field Objects

For force field objects that are static (not moving), force field calculations will only need to be computed once, typically on the first frame of a simulation. A single force field computation over the entire animation will not have a significant impact on the total bake time of the simulation. For simulations where all force field objects are static, choose **Ultra** for the highest level of detail and accuracy.

#### Dynamic Force Field Objects

For force field objects that are dynamic (animated/keyframed), force field calculations will need to be re-computed on every frame. Depending on the force field mode, dynamic objects can add a significant amount of time to the simulation due to their need to be re-computed.

##### Simple Force Fields

Some force fields are less computationally intensive to compute than others. The following force field modes are considered to be simple and relatively quick to compute: **Point Forces**, **Vortex Forces**, **Turbulence Force**. If your simulation contains only dynamic objects that are simple force fields, choose **Ultra** for the highest level of detail and accuracy.

##### Complex Force Fields

Some force fields can be computationally intensive to compute and add a significant amount of time to the simulation. The following force field modes are considered to be complex and can take a long time to compute: **Surface Forces**, **Volume Forces**, and less as much **Curve Guided Forces**. If your simulation contains at least one of these types of force field using a dynamic object, you will need to choose the right resolution to balance simulation performance and level of detail. Here are some general guidelines and tips for how to choose a suitable resolution:

- **Visualizing the force field grid:** Enable the _**Display Grid**_ option in the [[Debug panel grid visualizer|Domain-Debug-Settings#grid-display-settings]]. By setting the _**Grid Display Mode**_ to _**Force Field Grid**_, you will be able to view the grid and voxel size for the selected resolution mode. 

    Your force field object will be converted into voxel data within the simulator with the voxel size shown in the visualizer. Choose a force field resolution that gives sufficient voxel coverage over your object. Any object geometry details smaller than a single voxel will not be resolved in the simulator. For a reference on voxel coverage, see this [blog post on force field resolution comparisons](https://flipfluids.com/weekly-development-notes-22-debugging-optimizing-and-testing-volume-forces/).
- **Low Resolution Domains:** A low resolution domain, such as resolutions less than 150, contain a relatively low amount of voxels compared to higher resolution domains. A low amount of voxels can be quite quick to compute the force field calculations. If your domain is low resolution, setting the force field resolution to _**High**_ or _**Ultra**_ can often be a good choice.
- **High Resolution Domains:** A high resolution domain, such as resolutions greater than 250, contain a much larger amount of voxels compared to lower resolutions. A high amount of voxels can take quite a long time to compute. If your domain is high resolution, setting the force field resolution to _**Low**_ or _**Medium**_ can often be a good choice.

## Viscosity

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
  <tr>
    <td align="right" width="200"><b><sub>Accuracy</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of accuracy of the viscosity solver. Decrease to speed up baking at the cost of viscosity accuracy. Increase to improve accuracy at the cost of baking speed. High viscosity thick or stiff fluids benefit the most from increasing accuracy. Low viscosity thin fluids can often work well at the lowest accuracy. Setting above a value of 4 may have greatly diminishing returns on improvement and is not recommended.</sub></td>
  </tr>
</table>

## Surface Tension

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Surface Tension</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the surface tension solver. Surface tensions forces help create realistic small-scale effects by simulating the natural cohesion of surface molecules that cause fluids to form into beads, drip, and add an elastic look to splashes.<br>
<b><i>TIP:</i></b> Fluid sheeting in combination with surface tension can help create beautiful splashing effects! <a href="https://youtu.be/1IDQSGk7rcA">See comparison video</a><br>
<b><i>NOTE:</i></b> The visual amount of tension on the fluid is dependant on the size of the simulation domain. For example, a surface tension value may appear large in a small domain size, but if the same value is used in a larger domain, the fluid may appear with a visually low amount of surface tension.<br>
<b><i>NOTE:</i></b> The surface tension value does not correspond to any real-life physical quantity. It is just a number that specifies the amount of surface tension.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Accuracy</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of accuracy when calculating surface tension. Increasing accuracy will produce more accurate simulation results and can help eliminating surface 'oscillation' artifacts but will require more simulation substeps which will lead to longer baking times.<br>
    <b><i>TIP:</i></b> The amount of accuracy required for a smooth surface tends to increase as the amount of surface tension increases. For high surface tension effects, you may need to increase this value to 100% in order to reduce surface artifacts.</sub></td>
  </tr>
    <tr>
    <td align="right" width="200"><b><sub>Surface Tension Solver</sub></b></td>
    <td align="left"  width="600px"><sub>Surface tension solving method to use.<br>
<b>Regular</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Choose for general purpose surface tension effects.<br>
<b>Smooth</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Choose for improved stability, smoother results, and improved cohesion in small-scale effects. Good for thin streams/strands of liquid and for high surface tension effects. Not recommended for highly chaotic fluid motion or large volumes of liquid as this can result in volume increase issues.</sub></td>
 </tr>
<tr>
    <td align="right" width="200"><b><sub>Estimated Substeps (Info)</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the estimated number of substeps per frame that the simulator will run in order to keep simulation stable during surface tension computation. This number will depend on domain resolution and size, framerate, amount of surface tension, and surface tension accuracy.<br>
<b><i>NOTE:</i></b> The number of estimated substeps may exceed the <i>Max Substeps</i> value in the [[Advanced Settings panel|Domain-Advanced-Settings#frame-substeps]]. In this case, the <i>Max Substep</i> value should be increased to at least the number of estimated substeps.<br>
<b><i>Related Documentation:</i></b> [[What are substeps, and how do the min, max, and CFL parameters relate to each other?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]]. </sub></td>
  </tr>
</table>

## Sheeting Effects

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

## Boundary Friction

<table>
  <tr>
    <td align="right" width="200"><b><sub>Boundary Friction</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of friction on the domain boundary walls.</sub></td>
  </tr>
</table>