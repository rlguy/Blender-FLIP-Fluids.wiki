This page documents the domain settings for the **FLIP Fluid Simulation** panel. This is one of the panels you will find yourself visiting frequently as it contains important settings for setting up your simulation!

- [Parameters](#parameters)
- [Bake Operators](#bake-operators)
  * [Is your simulation bake running slowly?](#is-your-simulation-bake-running-slowly)
  * [Baking from the Command Line](#baking-from-the-command-line)
- [Domain Simulation Grid](#domain-simulation-grid)
  * [Resolution](#resolution)
    + [Resolution Side Effects](#resolution-side-effects)
    + [Upscaling a simulation to a higher resolution](#upscaling-a-simulation-to-a-higher-resolution)
- [Grid Info](#grid-info)
  * [What is the domain simulation grid?](#what-is-the-domain-simulation-grid)
- [Simulation Method](#simulation-method)
- [World Scale](#world-scale)
- [Domain Boundary Collisions](#domain-boundary-collisions)
- [Frame Rate and Time Settings](#frame-rate-and-time-settings)
  * [Frame Rate and Time Settings Side Effects](#frame-rate-and-time-settings-side-effects)
- [More Bake Settings](#more-bake-settings)
  * [Frame Range](#frame-range)
  * [Settings and Mesh Export](#settings-and-mesh-export)
    + [Skip Mesh Re-Export](#skip-mesh-re-export)
  * [Savestates](#savestates)

# Parameters

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/a5e1a5f9-d898-40da-8035-b31708d3ee63)

# Bake Operators

Operators to control simulation baking. Tip: The [[FLIP Fluids Helper Sidebar menu|Helper-Menu-Settings]] also contains a copy of these operators as a convenient way to control baking without needing to select the domain.

![image](https://user-images.githubusercontent.com/4285191/189234016-e6f5854e-a8b2-42dd-a4b0-1e8e165cd768.png)

![image](https://user-images.githubusercontent.com/4285191/189233101-9b360d3a-68b8-4478-a070-6d4f4f041bb6.png)

![image](https://user-images.githubusercontent.com/4285191/189234081-03214c3c-33e8-41a5-9adf-04fe5e71e901.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Bake</sub></b></td>
    <td align="left"  width="600px"><sub>Start running a simulation.<br>
<b><i>Notes: </i></b>Blender will not be able to autosave your scene while the bake process is running. If you make any changes to your scene while the simulator is running, it is advised to save manually and not to rely on the Blender autosave feature. You are not required to save your scene in order to save the simulation progress. If you close your scene without saving, the simulator can be resumed from the last computed frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Stop / Pause</sub></b></td>
    <td align="left"  width="600px"><sub>Stop running the current simulation. The simulation can be resumed at a later time with the <b>Resume Baking</b> operator. This operator is only available if a simulation is currently running.<br>
<b><i>Notes:</i></b> The simulator must wait until the current frame is finished computing to completely terminate the simulation process. The simulation process can be terminated immediately by exiting Blender. To ensure that the cache does not become corrupted, only terminate the simulation if the operator displays <b><i>Safe to quit Blender</i></b>. Avoid exiting Blender if the operator displays <b><i>Do NOT quit Blender</i></b> as there is a small chance that this could corrupt the simulation cache.
 </sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Resume Baking</sub></b></td>
    <td align="left"  width="600px"><sub>Resume running a simulation from the last completed frame. If the <b>Enable Savestates</b> checkbox is enabled, you will be able to select the frame to resume the simulation from. This operator is only available if the last simulation was stopped or terminated after completing at least one frame.<br>
<b><i>Notes:</i></b> If Blender has crashed or was shut down during a simulation, baking can still be resumed from the last computed frame!</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Reset</sub></b></td>
    <td align="left"  width="600px"><sub>Reset the simulation and clear the simulation mesh and data cache. This operator is only available if the last simulation was stopped or terminated after completing at least one frame.</sub></td>
  </tr>
</table>

See the [[More Bake Settings|Domain-Simulation-Settings#more-bake-settings]] topic lower in this document for more settings to customize your simulation bake.

## Is your simulation bake running slowly?

See this documentation topic for tips on how to optimize your simulation setup: [[Simulation baking is taking too long to compute!|Scene-Troubleshooting#simulation-baking-is-taking-too-long-to-compute]]

## Baking from the Command Line

It is possible to bake a simulation from the command line. See the [[Baking from the Command Line|Baking-from-the-Command-Line]] documentation for details.

# Domain Simulation Grid

The FLIP Fluids simulator is a grid based simulator where physics calculations are run and stored on a 3D grid of voxels. This group of settings defines the resolution and physical size of the simulation grid, and may be some of the most important settings in your simulation. See the [[Grid Info|Domain-Simulation-Settings#grid-info]] topic below for a more detailed explanation of the grid.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/1887fa44-1c79-45c5-ba67-17a53d8b0358)

## Resolution

The resolution settings define how the domain grid is divided into voxels. These settings define how much '_physics_' detail can be resolved in your simulation. 

<table>
  <tr>
    <td align="right" width="200"><b><sub>Resolution</sub></b></td>
    <td align="left"  width="600px"><sub>The domain grid resolution. This value specifies the number of voxels on the longest side of the domain bounding box. See the [[Debug Panel for grid visualization tools|Domain-Debug-Settings#grid-display-settings]].<br><b><i>Related Topic:</i></b> [[How to size your domain to maximize grid detail and simulation performance|Domain-Object-Settings#how-large-should-i-make-my-domain-object]].</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Preview Resolution</sub></b></td>
    <td align="left"  width="600px"><sub>The resolution to use for generating lower quality meshes for the preview fluid surface.<br><b><i>Notes:</i></b> If set too low, the preview mesh may not be detailed enough to capture any details of full resolution simulation and may not be a usable representation of the final mesh. In most cases, it is recommended to use a preview resolution that is half that of the full resolution. Increasing preview resolution will not take longer to simulate, but will increase cache size.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Use Recommended Preview Resolution</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically set preview resolution based on recommendations.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Lock Voxel Size</sub></b></td>
    <td align="left"  width="600px"><sub>Lock the current voxel size. If the domain bounding box is scaled to a different size, the domain <b>Resolution</b> will be automatically updated to maintain the current voxel size when this option is enabled.<br>
<b><i>TIP:</i></b> enable this setting to maintain the same level of simulation detail when scaling the domain smaller/larger.</sub></td>
  </tr>
</table>

### Resolution Side Effects

Changing the simulation resolution can cause side effects that affect the simulation result. Changes in resolution will affect the level detail and accuracy of the physics calculations which can affect the result of the simulation. Changes in resolution can also affect the number of [[simulation substeps|Domain-Advanced-Settings#frame-substeps]] required which also affects calculation frequency and accuracy. For more information, see this topic: [[Scene Troubleshooting: Fluid behaviour changes when increasing resolution|Scene-Troubleshooting#fluid-behaviour-changes-when-increasing-resolution]].

### Upscaling a simulation to a higher resolution

![image](https://user-images.githubusercontent.com/4285191/189233233-0e9469a7-a00a-40cd-8730-ffac4666422f.png)

When resuming a bake from a paused state, the simulation can be upscaled to a higher resolution. Simply stop/pause your simulation, increase resolution, and then resume baking. The simulator will automatically upscale the simulation data to the new resolution.

This is a helpful workflow feature to save time for certain simulation effects. Useful for if you have a simulation that takes some time to generate motion before you want to render the animation. For example, the initial motion and fill of a river could be simulated at a low resolution quickly, and then upscaled and continued at a higher final resolution.

<a href="https://user-images.githubusercontent.com/4285191/275605056-d0529d32-6a46-4b6a-b297-669f226e4530.mp4">Animation Example</a>

# Grid Info

## What is the domain simulation grid?

This section displays information about your simulation grid and contains tooltips to help explain the important aspects of the grid.

![image](https://user-images.githubusercontent.com/4285191/189233371-ef49f7d8-499a-40a5-b370-e680f68e6578.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Voxels 3D</sub></b></td>
    <td align="left"  width="600px"><sub>The FLIP Fluids Domain is a 3D grid of cubes called voxels, or cells. This info displays the number of voxels on each of the X/Y/Z axis of the domain. The number of voxels on the longest side of the domain is controlled by the <b>Resolution</b> setting. Voxels in the 3D grid are similar to the 2D pixels in an image. Instead of storing color data, the voxels store physics data that are used to run the fluid simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dimensions 3D</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the physical size of the domain on the X/Y/Z axis in meters. The physical size is controlled by the <b>World Scale</b> settings. Setting an appropriate scale can be an important factor for realistic motion and speed of your simulated fluid. Liquid in a glass of water will ripple more quickly than compared to water in a swimming pool, for example.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Voxels Size</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the physical size of a single voxel. A voxel is always a 3D cube with equal width on each side. You can think of a voxel as being the 3D version of a 2D image pixel. In an image, the pixel size is the minimum amount of detail that can be resolved or seen in the picture. In the domain, the size of a voxel is the minimum amount of physics detail that can be resolved in the simulation, such as the smallest droplets and ripples, or the thinnest splashes.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Voxels Count</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the total number of voxels in the domain. The fluid physics are computed for each voxel and the total count can be a good measure for how much work your system will be doing. The resolution value is often not a good measure for the size of the simulation workload. For example, a 300 resolution cube domain (300x300x300=27M) will contain so many more voxels compared to a 300 resolution thin rectangle domain (300x100x25=0.75M). That's 36 times more voxels! In general, this is how we describe the workload size of a simulation:<br><br>
      <b>Small simulation</b> - less than 2M (million) voxels<br>
      <b>Medium simulation</b> - 2M to 10M voxels<br>
      <b>Large simulation</b> - 10M to 40M voxels<br>
      <b>Very large simulation</b> - over 80M voxels</sub></td>
  </tr>
<table>

Related topic: [[How large should I make my domain object?|Domain-Object-Settings#how-large-should-i-make-my-domain-object]]. Setting a domain grid that fits tightly around your fluid effect maximizes performance and detail.

# Simulation Method

Select which simulation method to use, FLIP or APIC.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/1545e15d-ff49-427e-993e-14eecd8a88fb)

- Choose FLIP for high energy, noisy, and chaotic simulations. Generally better for large scale simulations where noisy splashes are desirable.
- Choose APIC for high vorticity, swirly, and stable simulations. Generally better for small scale simulations where reduced surface noise is desirable or for viscous simulations.

Refer to the [[Domain > Advanced > Simulation Method|Domain-Advanced-Settings#simulation-method]] and [[FLIP vs APIC|Domain-Advanced-Settings#flip-vs-apic]] documentation topics for more info on these settings and for examples and comparisons.

# World Scale

The world scale settings define the physical size of the domain grid, which is an important factor for realistic and predictable results in your simulation. These settings help make sure that your liquids flow at realistic speeds. Refer to the [[World Size|Domain-World-Settings#world-size]] documentation for a detailed explanation for how these settings work.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/e392feaa-da2c-4b00-afa1-a0416167ccc7)

# Domain Boundary Collisions

Settings used to set open or closed boundaries for each side of the domain. By default, whitewater particles will use the same boundary collisions, but custom collisions can be set for each whitewater particle type (See [[Whitewater Boundary Collisions|Domain-Whitewater-Settings#domain-boundary-collisions]]).

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/e8e28b7f-a052-4e6b-abb2-7bc9c1775517)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enabled Collisions</sub></b></td>
    <td align="left"  width="600px"><sub>Enable or disable collisions for each side of the domain. For example, <b>X-</b> represents the side of the domain that is in the negative X direction and <b>X+</b>, the side of that is in the positive X direction. If enabled, this side of the domain will be closed and fluid will collide with this boundary. If disabled, this side of the domain will be open and fluid will flow out of this boundary similar to an outflow object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Open Boundary Width</sub></b></td>
    <td align="left"  width="600px"><sub>The distance (in number of voxels) from the domain boundary that fluid will be removed for open boundary sides (disabled collisions). If fluid is flowing out of the domain too slowly, try increasing this value up to 5. Note: This setting is currently for testing purposes and may be removed in a future update if not needed.</sub></td>
  </tr>
</table>

# Frame Rate and Time Settings

Setting a correct frame rate ensures that your rendered simulation will run at the desired speed. Adjusting _time scale_ controls the simulation speed and can help with creating nice slow motion effects.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/24a96b82-1870-4a04-b381-22277d5f9416)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Frame Rate Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The frame rate that will be used in the simulation.<br>
<b>Scene</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use the frame rate defined in the Blender Render/Output properties.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a custom defined frame rate.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Frame Rate</sub></b></td>
    <td align="left"  width="600px"><sub>Frame rate value to use if <b>Frame Rate Mode</b> is set to <b>Custom</b>. The frame rate is in frames per second</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Time Scale Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the frame timestep by this value. If set to less than 1.0, the simulation will appear in slow motion. If set to greater than 1.0, the simulation will appear sped up. A custom time scale value may be used or the simulation can match the time scale of another simulation type.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a custom defined time scale.<br>
<b>Rigid</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Match the rigid body simulation time scale in the Rigid Body World.<br>
<b>Soft</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Match the soft body simulation time scale of a soft body object.<br>
<b>Cloth</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Match the cloth simulation time scale of a cloth object.<br>
<b>Fluid</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Match the Blender Mantaflow fluid simulation time scale of a Mantaflow Domain.</sub></td>
  </tr>
</table>

## Frame Rate and Time Settings Side Effects

Changing the simulation frame rate and time scale settings between simulations can cause side effects that affect the simulation result. Changes in these settings will affect the frequency of physics calculations which affect the accuracy of the simulation. For more information, see this topic: [[Scene Troubleshooting: Fluid behavior changes when changing Frame Rate, Time Scale, or Substeps|Scene-Troubleshooting#fluid-behaviour-changes-when-changing-frame-rate-speed-or-substeps]].

The frame rate and time scale will also affect the speed at which objects are moving within the simulation. For example if an object animation does not change but frame rate is increased for slow-motion, this will result in higher object velocities within the simulation. And if lowering the framerate for fast-motion, this will result in lower object velocities within the simulation. When adjusting framerate or time scale, you may want to also adjust the animation speed of moving objects for consistent velocities within the simulation. Use the [[FLIP Fluids Sidebar > Measure Object Speed Tool|Helper-Menu-Settings#measure-object-speed-tool]] to measure the speed of your moving objects within the simulation.

# More Bake Settings

This section will describe the settings under the expandable **More Bake Settings** section.

![image](https://user-images.githubusercontent.com/4285191/189233672-4d6242dd-41f4-4d6e-852f-9db38e18513c.png)

## Frame Range

<table>
  <tr>
    <td align="right" width="200"><b><sub>Frame Range Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Frame range to use for baking/caching the simulation.<br>
<b>Timeline</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use the start and end frame range from the timeline.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a custom start and end frame range.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Start Frame</sub></b></td>
    <td align="left"  width="600px"><sub>First frame of the simulation cache.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>End Frame</sub></b></td>
    <td align="left"  width="600px"><sub>Final frame of the simulation cache.</sub></td>
  </tr>
</table>

## Settings and Mesh Export

Before a simulation starts running, the addon exports all simulation settings and mesh data into files that the fluid engine can use to run the simulation. This section can be used to finer control which objects are exported, and which objects to skip if they have already been exported.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Update Settings on Resume</sub></b></td>
    <td align="left"  width="600px"><sub>Update Simulation settings and meshes when resuming a bake. If enabled, the addon will re-export all simulation settings and mesh data. If disabled, the simulator will use the original settings and meshes from when the bake was last started.</sub></td>
  </tr>
</table>

### Skip Mesh Re-Export

In this section, you can filter simulation objects by motion type and contains an overview of which objects will be skipped, or forced to re-export on next bake. The options to skip or force export can also be found in the individual FLIP Fluid Object settings

- **Static** - Objects that do not move
- **Keyframed** - Objects with simple keyframed location/rotation/scale or f-curves
- **Animated** - Objects with complex motion such as parented animation or armatures. These are objects whose simulation properties have the _Export Animated Mesh_ option enabled.

![image](https://user-images.githubusercontent.com/4285191/189233797-568eb8f9-df74-4fd3-90ce-a397bb1a73bf.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Export Animated Mesh</sub></b></td>
    <td align="left"  width="600px"><sub>Export the simulation object mesh as an animated one.<br>
<b><i>TIP:</i></b> Animated objects can be slower to export, so use this option only if necessary, such as for armatures or parented objects. Objects with keyframed position/rotation/scale do not require this option to be enabled.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Skip re-export</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, the addon will skip re-exporting this mesh when starting or resuming a bake. If this mesh has not been exported or is missing files, the addon will automatically export the required files.<br>
<b><i>Notes:</i></b> Animated mesh export can slow down the export stage if the mesh is complex and contains a lot of geometry. Skipping mesh export for animated meshes will speed up export and help your simulation start quicker. If your animated mesh geometry or motion has changed, you will need to disable this option or force the object to export so that the addon will re-export the mesh geometry.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Force Re-Export On Next Bake</sub></b></td>
    <td align="left"  width="600px"><sub>When enabled, this option will force the addon to re-export the object’s mesh data the next time that the user bakes or resumes the simulation. This option overrides the <i>Skip Re-Export</i> option. After the object has been re-exported, the force export option will be automatically disabled so that subsequent bakes will continue skipping the mesh for export. This option is only applicable if the <i>Skip Re-Export</i> option is enabled.<br>
<b><i>TIP:</i></b> Useful for if you have a complex animation or object with a lot of geometry with the <i>Skip Re-Export</i> option enabled to save time during export. Use this option if you make an change to your mesh geometry and want to easily mark the object to update the next time you bake/resume the simulation.</sub></td>
  </tr>
</table>

## Savestates

A **Savestate** is a set of files that stores the current state of a simulation at the end of a frame. Savestate files are used inside the addon to resume a simulation instead of starting from the beginning. The addon will always store the savestate for the last computed frame. This is how the addon is able resume a simulation where you last left off.

The savestates feature can really help speed up your workflow when you want to see how the effects of changing settings will affect the result in the middle of the simulation. By using this workflow feature effectively and in appropriate situations, you can save a lot of time by avoid having to re-simulate from the beginning of the simulation. This feature is also helpful for correcting errors in the middle of a simulation, such as if you forgot to enable an object as an obstacle for example.

![image](https://user-images.githubusercontent.com/4285191/189233957-e416bdbe-4dca-44c9-a921-b19bc060b578.png)

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/4e3e544e-72eb-4baa-a5f9-43cda8fb103a)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Savestates</sub></b></td>
    <td align="left"  width="600px"><sub>Generate savestates/checkpoints as the simulation progresses. Savestates will allow you to rollback the simulation to an earlier point so that you can re-simulate from a previous frame.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Savestate Interval</sub></b></td>
    <td align="left"  width="600px"><sub>The number of frames between each generated savestate.<br>
<b><i>Notes:</i></b> The size of a savestate file is proportional to the amount of fluid/whitewater particles. Saving state every frame can create a large cache if there is a lot of fluid. Specifically, each million fluid particles requires 24MB to store, and each million whitewater particles requires 30MB to store. The number of fluid/whitewater particles can be found in the [[Domain Stats Panel|Domain-Stats-Settings]].</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Delete Outdated Savestates on Resume</sub></b></td>
    <td align="left"  width="600px"><sub>When resuming a simulation from a previous frame, delete all savestates that are ahead in the timeline.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Delete Outdated Meshes on Resume</sub></b></td>
    <td align="left"  width="600px"><sub>When resuming a simulation from a previous frame, delete all cached meshes that are ahead in the timeline.</sub></td>
  </tr>
</table>

<!--
For an example of how you can use our savestates feature in your workflow, see this blog post: [Weekly Development Notes #8 – Using Savestates In Your Workflow](https://flipfluids.com/weekly-development-notes-8-using-savestates-in-your-workflow-and-blender-2-82-mantaflow-release/)
-->