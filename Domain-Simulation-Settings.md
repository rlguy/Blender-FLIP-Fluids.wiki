This page documents the domain settings for the 'FLIP Fluid Simulation' panel.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

### Bake Operators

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

#### Is your simulation bake running slowly?

See this documentation topic for tips on how to optimize your simulation setup: [[Simulation baking is taking too long to compute!|Scene-Troubleshooting#simulation-baking-is-taking-too-long-to-compute]]

#### Baking from the Command Line

It is possible to bake a simulation from the command line. See the [[Baking from the Command Line|Baking-from-the-Command-Line]] documentation for details.

### Domain Resolution Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Resolution</sub></b></td>
    <td align="left"  width="600px"><sub>The domain grid resolution. This value specifies the number of grid cells on the longest side of the domain bounding box. See the [[Debug Panel for grid visualization tools|Domain-Debug-Settings#grid-display-settings]].<br><b><i>Related Topic:</i></b> [[How to size your domain to maximize grid detail and simulation performance|Domain-Object-Settings#how-large-should-i-make-my-domain-object]].</sub></td>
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
    <td align="right" width="200"><b><sub>Lock Cell Size</sub></b></td>
    <td align="left"  width="600px"><sub>Lock the current grid cell size. If the domain bounding box is scaled to a different size, the domain <b>Resolution</b> will be automatically updated to maintain the current grid cell size when this option is enabled.<br>
<b><i>TIP:</i></b> enable this setting to maintain the same level of simulation detail when scaling the domain smaller/larger.</sub></td>
  </tr>
</table>

### Time Settings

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
    <td align="right" width="200"><b><sub>Speed</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the frame timestep by this value. If set to less than 1.0, the simulation will appear in slow motion. If set to greater than 1.0, the simulation will appear sped up.</sub></td>
  </tr>
</table>

## More Bake Settings

This section will descibe the settings under the expandable **More Bake Settings** section.

### Frame Range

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

### Settings and Mesh Export

Before a simulation starts running, the addon exports all simulation settings and mesh data into files that the fluid engine can use to run the simulation.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Update Settings on Resume</sub></b></td>
    <td align="left"  width="600px"><sub>Update Simulation settings and meshes when resuming a bake. If Aenabled, the addon will re-export all simulation settings and mesh data. If disabled, the simulator will use the original settings and meshes from when the bake was last started.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Skip animated mesh re-export</sub></b></td>
    <td align="left"  width="600px"><sub>This section will list all objects that have their <b>Export Animated Mesh</b> checkbox enabled. When the <i>skip</i> option is enabled, the addon will skip re-exporting this mesh when starting or resuming a bake. If this mesh has not been exported or is missing files, the addon will automatically export the required files.<br>
<b><i>Notes:</i></b> Animated mesh export can slow down the export stage if the mesh is complex and contains a lot of geometry. Skipping mesh export for animated meshes will speed up export and help your simulation start quicker. If your animated mesh geometry or motion has changed, you will need to disable this option so that the addon will re-export the mesh geometry.</sub></td>
  </tr>
</table>

#### Notes on updating settings on resume

- It is not advised to change the domain resolution. This can lead to unpredictable results.
- If you want to bake more frames after a simulation ends, you may extend the timeline range. When resuming the baking process, the simulator will finish processing the remaining frames.

### Savestates

A **Savestate** is a set of files that stores the current state of a simulation at the end of a frame. Savestate files are used inside the addon to resume a simulation instead of starting from the beginning. The addon will always store the savestate for the last computed frame. This is how the addon is able resume a simulation where you last left off.

The savestates feature can really help speed up your workflow when you want to see how the effects of changing settings will affect the result in the middle of the simulation. By using this workflow feature effectively and in appropriate situations, you can save a lot of time by avoid having to re-simulate from the beginning of the simulation. This feature is also helpful for correcting errors in the middle of a simulation, such as if you forgot to enable an object as an obstacle for example.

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

For an example of how you can use our savestates feature in your workflow, see this blog post: [Weekly Development Notes #8 – Using Savestates In Your Workflow](https://flipfluids.com/weekly-development-notes-8-using-savestates-in-your-workflow-and-blender-2-82-mantaflow-release/)