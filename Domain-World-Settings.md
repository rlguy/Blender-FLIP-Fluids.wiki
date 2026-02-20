This page documents the domain settings for the **FLIP Fluid World** panel. The World panel contains parameters that define the physical 'world' that the liquid lives in as well as properties of the liquid that affect it's behavior. All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

- [World Size](#world-size)
  * [The importance of scale](#the-importance-of-scale)
    + [How to use Relative and Absolute world scaling in your workflow](#how-to-use-relative-and-absolute-world-scaling-in-your-workflow)
    + [When not to alter the world scaling option](#when-not-to-alter-the-world-scaling-option)
    + [Tips on simulating small world sizes](#tips-on-simulating-small-world-sizes)
- [Gravity and Force Fields](#gravity-and-force-fields)
  * [Force Field Resolution](#force-field-resolution)
  * [Which force field resolution should I choose?](#which-force-field-resolution-should-i-choose)
    + [Static Force Field Objects](#static-force-field-objects)
    + [Dynamic Force Field Objects](#dynamic-force-field-objects)
      - [Simple Force Fields](#simple-force-fields)
      - [Complex Force Fields](#complex-force-fields)
  * [Force Field Weights](#force-field-weights)
- [Viscosity](#viscosity)
  * [Variable Viscosity Notes](#variable-viscosity-notes)
  * [Side effects that affect viscosity](#side-effects-that-affect-viscosity)
- [Surface Tension](#surface-tension)
- [Sheeting Effects](#sheeting-effects)
  * [Side effects that affect sheeting](#side-effects-that-affect-sheeting)
- [Variable Density](#variable-density)
  * [Variable Density Notes](#variable-density-notes)
- [Boundary Friction](#boundary-friction)
  * [Side effects that affect friction](#side-effects-that-affect-friction)

<img width="532" height="432" alt="image" src="https://github.com/user-attachments/assets/f8f0b0c8-4a89-484e-a5d0-373b0e13375a" />

# World Size

These parameters control the physical size of the domain that the liquid is simulated in. This is an important factor for accurate fluid motion and speed as liquid will be animated differently if simulated in a small glass versus a large swimming pool.

![image](https://user-images.githubusercontent.com/4285191/189213509-f7b6883e-fd83-4a43-984a-2d9b0f196bb3.png)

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

## The importance of scale

The simulation world size is an important factor for realistic and predictable results in simulation. The world size tells the simulator how large the physical domain space should be. Setting an appropriate scale will ensure that your fluid moves at realistic speeds and can make the difference between simulating a small mug of coffee and a large section of a beach.

Another important factor is to ensure that animated objects that interact with the fluid are also moving at realistic speeds. Be aware that changing the world size will also affect the calculated speeds of your objects. Use the [[FLIP Fluids Sidebar > Measure Object Speed Tool|Helper-Menu-Settings#measure-object-speed-tool]] to measure the speed of your moving objects within the simulation.

### How to use Relative and Absolute world scaling in your workflow

The world scaling UI has been designed so that you can switch seamlessly between Relative and Absolute mode. The UI will also display the exact X, Y, and Z dimensions of your domain in meters so that you can confirm the physical size of your domain.

Use **Absolute mode** to first set a known physical size for your domain and then switch to **Relative mode** for the rest of your simulation setup. By switching to **Relative Mode**, the scale will be consistent whenever you change the size of your domain.

Here is an example workflow. Let's say you have a boat model in your scene and that it is not modeled to the scale of 1 Blender Unit = 1 meter, but you know the boat should be 36 meters long in real life. Here's how you can use Absolute and Relative scaling in your workflow:

1. Create a domain and size the length of your domain to match the length of the boat model
<img width="1100" alt="image" src="https://github.com/user-attachments/assets/eaae0f1a-af0c-4747-b742-2920e656ff5e" />

2. Using **Absolute mode**, set the domain length to 36 meters
<img width="1100" alt="image" src="https://github.com/user-attachments/assets/108b77dd-859c-4f04-af03-3378b948856f" />

3. Switch to **Relative mode** and then expand the domain to the size of your liking
<img width="1100" alt="image" src="https://github.com/user-attachments/assets/7101d7b7-7ab9-43c6-8dcd-24e90f255442" />

Now that you have set the Absolute scale and switched to Relative scale, the domain will always have a consistent scale when resizing your domain where your boat is always simulated as 36.0 meters long. So easy!

### When not to alter the world scaling option

The world scale should not be altered from the default if the fluid will react to other Blender simulation systems such as the rigid body simulator. In this case, the simulation should be modeled to scale where 1 Blender Unit = 1 Meter. This is so that the FLIP Fluids simulation will have the same simulation scale as the other Blender simulation systems. Keep in mind that the frame rate in all systems will need to be the same so that timing is also consistent.

### Tips on simulating small world sizes

The FLIP simulation method excels at simulating large splashy bodies of water and the default settings are set up nicely for these types of large scale scenarios. For small world sizes that are roughly less than 0.5 meters, you may need to adjust some settings to achieve better results. Here are some tips on how to improve setups when using small world scales:
- The FLIP simulation method is naturally chaotic and splashy, which may not be ideal for small fluids. Increasing the [[PIC/FLIP Ratio in the Advanced Settings Panel|Domain-Advanced-Settings#simulation-method]] will help calm down your fluids to look more realistic at small scales.
- Smaller world scales can often take longer to to compute. This is because computation time can be proportional to how quickly the fluid moves through the domain. Smaller scale fluids will move more quickly through the domain compared to large scale fluid. When fluid is moving quickly, the simulator will need to process extra substeps per frame in order to keep the simulation stable and accurate. See this documentation topic int he FLIP Fluid Advanced panel for a more in depth explanation on substeps: [[What are substeps, and how do the min, max, and CFL parameters relate to each other?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]].
- Small scale fluid effects are often animated in slow motion. At real-time speeds, small fluid effects will often move a large distance between frames which can result in a loss of visual detail for the viewer. Simulating in slow motion can help show the beautiful motion of your simulated fluid. Another benefit of slow motion fluid simulations is that they can be quicker to process due to less motion between frames resulting in a lower number of substeps (see above tip). The speed of the simulation can be adjusted using the [[Time Scale in the FLIP Fluid Simulation panel|Domain-Simulation-Settings#frame-rate-and-time-settings]].
- As simulation scales become smaller, simulating surface tension forces become more important for realism. [[See the surface tension documentation below|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-World-Settings#surface-tension]].
- As simulation scales become smaller and if running at real world speed, you may need to simulate at a higher accuracy by increasing the _Domain > Advanced > Min Substeps_ value. Simulations that are run at too low of a _Min Substeps_ value may display jittering or unstable artifacts in the fluid motion.

# Gravity and Force Fields

These parameters control how forces generated by gravity or by [[Force Field Objects|Force-Field-Object-Settings]] are resolved on the simulation grid ([[What is the simulation grid?|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]).

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/f831ddbf-f356-4e0f-8020-ccd26af33f30)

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

## Force Field Resolution

The _Force Field Resolution_ option is an optimization setting that can be used to speed up force field computation. Similar to many other simulation calculations, force fields calculations are stored on a 3D grid where the resolution value denotes how many voxels that the longest side of the domain is divided into. However, unlike many other simulation caclulations, the force field resolution can be lower than the domain resolution. A lower force field resolution will be quicker to compute as there are less grid voxels to calculate. 

_**Note:** The size of a voxel in a 3D simulation grid can be thought of as a single unit of detail, or the minimum amount of detail that the simulator will be able to resolve. Similar to how the size of a pixel in a 2D image defines the minimum amount of detail that can be seen in a picture. [[Read more about the simulation grid here|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]._

The _Force Field Resolution_ option provides four level of detail presets for the force field grid:

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/148a93cc-85cd-46db-8be6-02fbc29f9415)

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

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/dd642f37-4d2e-454a-aa02-f68f47bba78a)

## Which force field resolution should I choose?

Choosing the right force field resolution will optimize your simulation to maximize performance while keeping a sufficient level of physics detail. This section will provide general guidelines for which resolution mode to choose.

### Static Force Field Objects

For force field objects that are static (not moving), force field calculations will only need to be computed once, typically on the first frame of a simulation. A single force field computation over the entire animation will not have a significant impact on the total bake time of the simulation. For simulations where all force field objects are static, choose **Ultra** for the highest level of detail and accuracy.

### Dynamic Force Field Objects

For force field objects that are dynamic (animated/keyframed), force field calculations will need to be re-computed on every frame. Depending on the force field mode, dynamic objects can add a significant amount of time to the simulation due to their need to be re-computed.

#### Simple Force Fields

Some force fields are less computationally intensive to compute than others. The following force field modes are considered to be simple and relatively quick to compute: **Point Forces**, **Vortex Forces**, **Turbulence Force**. If your simulation contains only dynamic objects that are simple force fields, choose **Ultra** for the highest level of detail and accuracy.

#### Complex Force Fields

Some force fields can be computationally intensive to compute and add a significant amount of time to the simulation. The following force field modes are considered to be complex and can take a long time to compute: **Surface Forces**, **Volume Forces**, and less as much **Curve Guided Forces**. If your simulation contains at least one of these types of force field using a dynamic object, you will need to choose the right resolution to balance simulation performance and level of detail. Here are some general guidelines and tips for how to choose a suitable resolution:

- **Visualizing the force field grid:** Enable the _**Display Grid**_ option in the [[Debug panel grid visualizer|Domain-Debug-Settings#grid-display-settings]]. By setting the _**Grid Display Mode**_ to _**Force Field Grid**_, you will be able to view the grid and voxel size for the selected resolution mode. 

    Your force field object will be converted into voxel data within the simulator with the voxel size shown in the visualizer. Choose a force field resolution that gives sufficient voxel coverage over your object. Any object geometry details smaller than a single voxel will not be resolved in the simulator. For a reference on voxel coverage, see this [blog post on force field resolution comparisons](https://flipfluids.com/weekly-development-notes-22-debugging-optimizing-and-testing-volume-forces/).
- **Low Resolution Domains:** A low resolution domain, such as resolutions less than 150, contain a relatively low amount of voxels compared to higher resolution domains. A low amount of voxels can be quite quick to compute the force field calculations. If your domain is low resolution, setting the force field resolution to _**High**_ or _**Ultra**_ can often be a good choice.
- **High Resolution Domains:** A high resolution domain, such as resolutions greater than 250, contain a much larger amount of voxels compared to lower resolutions. A high amount of voxels can take quite a long time to compute. If your domain is high resolution, setting the force field resolution to _**Low**_ or _**Medium**_ can often be a good choice.

## Force Field Weights

Force field weights control the amount of influence that force field objects have on the fluid and whitewater particles. The weight values scale the strength of the force fields, so a higher weight value will corresponds to a stronger force field. These weights will only control the forces generated by force field objects and do not apply to the force of gravity.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/2c985c69-1645-4888-b591-6badecd652a0)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Particles</sub></b></td>
    <td align="left"  width="600px"><sub>Force field object weight for the simulation fluid particles and resulting surface mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Foam</sub></b></td>
    <td align="left"  width="600px"><sub>Force field object weight for the whitewater foam particles. <br>
<b>Note:</b> This setting currently has no effect on the simulation and is just a placeholder setting. The movement of foam particles is controlled solely by the motion of the fluid surface. Force fields and gravity currently have no effect on foam particles, but this could be changes in future development.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Bubble</sub></b></td>
    <td align="left"  width="600px"><sub>Force field object weight for whitewater bubble particles.<br>
<b>Note:</b> Bubble particles are assumed to be at a lower density compared to the containing liquid and due to buoyancy, bubbles will drift in the opposite direction of the force fields. If you desire bubble particles to move with the direction of the force fields, set this weight to a negative value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Spray</sub></b></td>
    <td align="left"  width="600px"><sub>Force field object weight for whitewater spray particles.<br>
<b>Tip:</b> Spray particles are often at a lower density compared to the bulk liquid. Depending on the desired effect, setting a higher weight value for spray particles can be a good choice. For example, in a beach wave scene setup, a force field could act as a wind force where the spray weight would be high while other particles have a low or no weight.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Dust</sub></b></td>
    <td align="left"  width="600px"><sub>Force field object weight for whitewater dust particles.</sub></td>
  </tr>
</table>

# Viscosity

Viscosity in this simulator is a value that controls the liquid's resistance to flow. Adding some viscosity to the liquid creates internal friction within the liquid that has the effect of making the fluid look 'thin' like oil or paint at low viscosity values or look 'thick' like honey or molasses at higher viscosity values.

![image](https://user-images.githubusercontent.com/4285191/189214183-948bb6de-c236-4273-9e9d-a6af0047abe4.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Viscosity</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the viscosity solver.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Variable Viscosity</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the variable viscosity solver for mixed viscosity simulations. After enabling, each Fluid/Inflow object can be set to assign a viscosity value to the generated fluid. When enabled, viscosity value attributes will also be generated for the fluid surface. After baking, the viscosity values can be accessed in an Attribute Node with the name <b>flip_viscosity</b> from the <i>Fac</i> output. See the additional notes on variable viscosity for important information about this feature.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viscosity</sub></b></td>
    <td align="left"  width="600px"><sub>The value of viscosity to use in this simulation. A higher viscosity value relates to a 'thicker' fluid.<br>
<b><i>NOTE:</i></b> The visual 'thickness' of the fluid is dependent on the size of the simulation domain. For example, a viscosity value may appear 'thick' in a small domain size, but if the same value is used in a larger domain, the fluid may appear visually 'thin'.
<br>
<b><i>NOTE:</i></b> The viscosity value does not correspond to any real-life physical quantity. It is just a number that specifies the amount of viscosity.<br>
<b><i>TIP:</i></b> The viscosity method is highly accurate for high viscosity fluids that buckle and coil and this level of accuracy will increase simulation time. For very low viscosity or thin fluids, enabling the viscosity solver can be overkill. A trick to bypass the solver for very low viscosity fluids is to instead increase the [[PIC/FLIP Ratio setting in the Advanced Panel|Domain-Advanced-Settings#simulation-method]]. This will lower the accuracy of the simulation which naturally results in a more viscous looking fluid. Try comparing the default value of 0.05 with a value of 1.0 to get an idea for how this changes the behavior of the fluid.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Accuracy</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of accuracy of the viscosity solver. Decrease to speed up baking at the cost of viscosity accuracy. Increase to improve accuracy at the cost of baking speed. High viscosity thick or stiff fluids benefit the most from increasing accuracy. Low viscosity thin fluids can often work well at the lowest accuracy. Setting above a value of 4 may have greatly diminishing returns on improvement and is not recommended.</sub></td>
  </tr>
</table>

## Variable Viscosity Notes

- Variable viscosity simulations can put a lot of additional stress on the viscosity solver that 'solves' the fluid viscosity equations. When the solver becomes too stressed, it can fail. It is normal and okay for the solver to fail infrequently and is sometimes unavoidable. However, if the solver fails frequently and on multiple consecutive frames, this can indicate that the simulation is too complex for the current settings and can result in an unstable simulation. The solution to reduce solver failures is to increase the number of simulation substeps during a frame ([What are substeps?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other)).
- Symptoms of an unstable viscosity simulation can be stuttering fluid motion, viscosity not being applied, fluid suspended in air, or other unexpected behavior.
- The status of the viscosity solver can be viewed in the [[Domain > Stats > Solver Stats|Domain-Stats-Settings#cache-solver-stats]] info panel. 
- See the [[Stats > Additional Solver Notes|Domain-Stats-Settings#additional-solver-notes]] topic for more information and how to diagnose and resolve issues related to solver stress and solver failures.
- ![image](https://user-images.githubusercontent.com/4285191/189212430-77e6152c-33a2-4bc6-ade4-d46f0f6f6a6b.png)

## Side effects that affect viscosity

There are other simulation settings that can affect the amount of viscosity during a simulation when the viscosity solver is enabled. In general, settings that increase simulation accuracy such as resolution, frame rate, speed/timescale, and substeps can result in more viscosity experienced compared to lower accuracy simulations. For more information on settings that affect simulation accuracy, see this topic: [[Scene Troubleshooting: Fluid behavior changes when changing Frame Rate, Speed, or Substeps|Scene-Troubleshooting#fluid-behaviour-changes-when-changing-frame-rate-speed-or-substeps]].

# Surface Tension

Surface Tension in this simulator is a property of the liquid and simulates the natural cohesion of surface molecules that cause fluids to form into beads, drip, and add an elastic look to splashes. Depending the the type of liquid, surface tension can be an important property of the liquid for realism and often works well in combination with low viscosity liquids.

![image](https://user-images.githubusercontent.com/4285191/203870261-a73081a7-94fe-43f1-935a-ad6675d045fd.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Surface Tension</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the surface tension solver.<br>
<b><i>TIP:</i></b>Surface tension in combination with sheeting can help create beautiful splashing effects! <a href="https://youtu.be/1IDQSGk7rcA">See comparison video</a>. Surface tension in combination with low viscosity fluids can help create smooth small-scale liquid flows.<br>
<b><i>NOTE:</i></b> The visual amount of tension on the fluid is dependent on the size of the simulation domain. For example, a surface tension value may appear large in a small domain size, but if the same value is used in a larger domain, the fluid may appear with a visually low amount of surface tension.<br>
<b><i>NOTE:</i></b> The surface tension value does not correspond to any real-life physical quantity. It is just a number that specifies the amount of surface tension.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Accuracy</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of accuracy when calculating surface tension. Increasing accuracy will produce more accurate simulation results and can help eliminate surface 'oscillation' artifacts and improve the smoothness of the flow but will require more simulation substeps which will lead to longer baking times.<br>
    <b><i>TIP:</i></b> The amount of accuracy required for a smooth surface tends to increase as the amount of surface tension increases. For high surface tension effects, you may need to increase this value to 100% in order to reduce surface artifacts.</sub></td>
  </tr>
    <td align="right" width="200"><b><sub>Estimated Substeps (Info)</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the estimated number of substeps per frame that the simulator will run in order to keep simulation stable during surface tension computation. This number will depend on domain resolution and size, framerate, amount of surface tension, and surface tension accuracy.<br>
<b><i>NOTE:</i></b> The number of estimated substeps may exceed the <i>Max Substeps</i> value in the [[Advanced Settings panel|Domain-Advanced-Settings#frame-substeps]]. In this case, the <i>Max Substep</i> value should be increased to at least the number of estimated substeps or the amount of surface tension should be decreased.<br>
<b><i>TIP:</i></b> As a general guideline for typical liquids such as water or oil, set a low enough amount of surface tension so that the <i>Estimated Substeps</i> value displays in the range of 1 to 8. A lower number of substeps will bake more quickly, and outside of extreme cases, higher substep values are often not required.<br>
<b><i>NOTE:</i></b> Changing surface tension settings may change the number of substeps that the simulator is required to run. This can affect simulation accuracy which can affect the result of the simulation. For more information see this topic: <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Scene-Troubleshooting#fluid-behaviour-changes-when-changing-frame-rate-speed-or-substeps">Scene Troubleshooting: Fluid behavior changes when changing Frame Rate, Speed, or Substeps</a>.<br>
<b><i>Related Documentation:</i></b> [[What are substeps, and how do the min, max, and CFL parameters relate to each other?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]] </sub></td>
  </tr>
</table>

# Sheeting Effects

The Sheeting Effects feature fills in gaps between fluid particles to help preserve thin fluid sheets and splashes. This option helps prevent holes in the fluid surface as splashes stretch out and grow.

![image](https://user-images.githubusercontent.com/4285191/189214689-94d0bfe6-1ed7-4356-ad1d-20d6979c2720.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Sheeting Effects</sub></b></td>
    <td align="left"  width="600px"><sub>Enables sheeting/gap-filling feature. Fluid sheeting fills in gaps between particles to help preserve thin fluid sheets and splashes.<br>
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

## Side effects that affect sheeting

There are other simulation settings that can affect the amount of sheeting during a simulation when this feature is enabled. In general, settings that can increase the frequency of simulation calculations such as resolution, frame rate, speed/timescale, and substeps can result in higher sheeting strength experienced compared to simulations running at a lower frequency of calculations. For more information on settings that affect the frequency of simulation calculations, see this topic: [[Scene Troubleshooting: Fluid behavior changes when changing Frame Rate, Speed, or Substeps|Scene-Troubleshooting#fluid-behaviour-changes-when-changing-frame-rate-speed-or-substeps]].

# Variable Density

The variable density solver can be used to create mixed density liquids that float or sink.

<img width="481" height="115" alt="image" src="https://github.com/user-attachments/assets/a57f8c92-3de8-4bcb-8dee-58619a24e8d3" />

<table>
    <td align="right" width="200"><b><sub>Enable Variable Density</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the variable density solver for mixed density simulations. After enabling, each Fluid/Inflow object can be set to assign a density value to the generated fluid. When enabled, density value attributes will also be generated for the fluid surface and fluid particles. After baking, the viscosity values can be accessed in an Attribute Node with the name <b>flip_density</b> from the <i>Fac</i> output. See the additional notes on variable density for important information about this feature.</sub></td>
  </tr>
</table>

## Variable Density Notes

- This feature is not suitable for immiscible liquids that are insoluble and do not mix together, such as oil and water. Variable density simulations using this feature will not separate as cleanly into distinct layers like immiscible liquids would.
- The [[fluid particles|Domain-Particle-Settings]] feature can be useful for visualizing variable density simulations, such as by shading or hiding particles based on their density value.
- For single density simulations, the density value is not available and specifying a density value is not needed. The liquid in this simulator is simulated in a vacuum and does not support two-way obstacle coupling. In these conditions, the motion of the fluid will be the exactly the same no matter what density value would be chosen. 
- Variable density simulations can put some additional stress on the pressure solver that 'solves' the fluid pressure equations. When the solver becomes too stressed, it can fail. It is normal and okay for the solver to fail infrequently and is sometimes unavoidable. However, if the solver fails frequently and on multiple consecutive frames, this can indicate that the simulation is too complex for the current settings and can result in an unstable simulation. The solution to reduce solver failures is to increase the number of simulation substeps during a frame ([What are substeps?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other)).
    - Symptoms of an unstable variable density simulation can be fluid 'pops' or 'explosions', fluid collapsing in on itself, or other unexpected behavior.
    - The status of the pressure solver can be viewed in the [[Domain > Stats > Solver Stats|Domain-Stats-Settings#cache-solver-stats]] info panel. 
    - See the [[Stats > Additional Solver Notes|Domain-Stats-Settings#additional-solver-notes]] topic for more information and how to diagnose and resolve issues related to solver stress and solver failures.
    - <img width="835" height="169" alt="image" src="https://github.com/user-attachments/assets/1338221b-12d6-486d-b976-75dc31df065d" />


# Boundary Friction

This parameter controls the amount of friction on the boundary walls. Friction values for obstacle objects can be set in the [[Obstacle object settings|Obstacle-Object-Settings]].

![image](https://user-images.githubusercontent.com/4285191/189214819-02689853-c0f7-4e79-abec-469e867970c8.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Boundary Friction</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of friction on the domain boundary walls.</sub></td>
  </tr>
</table>

**Related topic:** Getting fluid to effectively stick to a moving object can be difficult in fluid simulation. For a trick to aid in fluid adhesion, see this example scene that uses an attractive surface force that helps liquid stick to a moving obstacle: [[Example Scenes: Surface Force Fluid Adhesion|Example-Scene-Descriptions#surface_force_fluid_adhesionblend]].

## Side effects that affect friction

There are other simulation settings that can affect the amount of friction during a simulation when the friction value is greater than 0.0. In general, settings that increase simulation accuracy such as resolution, frame rate, speed/timescale, and substeps can result in more friction experienced compared to lower accuracy simulations. For more information on settings that affect simulation accuracy, see this topic: [[Scene Troubleshooting: Fluid behavior changes when changing Frame Rate, Speed, or Substeps|Scene-Troubleshooting#fluid-behaviour-changes-when-changing-frame-rate-speed-or-substeps]].