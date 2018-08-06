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
    <td align="left"  width="600px"><sub>Resume running a simulation from the last completed frame. This operator is only available if the last simulation was stopped or terminated after completing at least one frame.<br>
<b><i>Notes:</i></b> If Blender has crashed or was shut down during a simulation, baking can still be resumed from the last computed frame!</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Reset</sub></b></td>
    <td align="left"  width="600px"><sub>Reset the simulation and clear the simulation mesh and data cache. This operator is only available if the last simulation was stopped or terminated after completing at least one frame.</sub></td>
  </tr>
</table>

#### Baking from the Command Line

It is possible to bake a simulation from the command line. See the [[Baking from the Command Line|Baking-from-the-Command-Line]] documentation for details.

### Bake Export Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Settings Export Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How the simulator will export simulation settings and object mesh data before running the simulation.<br>
<b>Default</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Only export simulation settings and object mesh data at the start of a bake. Skip<br>
&nbsp;&nbsp;&nbsp;&nbsp;re-exportation when resuming a paused simulation.<br>
<b>Skip</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Skip re-exportation if simulation settings and object mesh data from a previous<br>
&nbsp;&nbsp;&nbsp;&nbsp;simulation are found.<br>
<b>Force</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Always re-export simulation settings and object mesh data when starting/resuming<br>
&nbsp;&nbsp;&nbsp;&nbsp;a simulation. Use this option for changed settings/meshes to take effect when<br> 
&nbsp;&nbsp;&nbsp;&nbsp;resuming a simulation. </sub></td>
  </tr>
</table>

#### Notes on using the _Force_ Settings Export Mode

Setting the _Settings Export Mode_ to _Force_ allows you to change simulation settings before resuming a bake. This will force the addon to export new settings so that your changes will take effect after resuming the simulation. The following are some tips and tricks to keep in mind when using this feature:
- It is not advised to change the domain resolution. This can lead to unpredictable results.
- If you want to bake more frames after a simulation ends, you may extend the timeline range. When resuming the baking process, the simulator will finish processing the remaining frames.
- If you are updating the frame range, make sure to also update the simulation **start** and **end** times so that the simulation continues baking at the correct speed. These times are automatically updated if the **Use Frame Rate** option is enabled.

### Domain Resolution Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Resolution</sub></b></td>
    <td align="left"  width="600px"><sub>The simulation domain resolution. This value is the number of grid cells along the longest side of the domain bounding box.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Preview Resolution</sub></b></td>
    <td align="left"  width="600px"><sub>The resolution to use for generating lower quality meshes for the preview fluid surface.<br><b><i>Notes:</i></b> If set too low, the preview mesh may not be detailed enough to capture any details of full resolution simulation and may not be a usable representation of the final mesh. It is recommended to use a preview resolution that is half that of the full resolution.</sub></td>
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
    <td align="right" width="200"><b><sub>Use Frame Rate</sub></b></td>
    <td align="left"  width="600px"><sub>Calculate the frame timestep using the <b>Frame Rate</b> value. If this setting is disabled, the <b>Start</b> and <b>End</b> time values will be used to calculate the frame timestep.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Frame Rate</sub></b></td>
    <td align="left"  width="600px"><sub>Frame rate in frames per second. This setting is only available if <b>Use Frame Rate</b> is enabled.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Start</sub></b></td>
    <td align="left"  width="600px"><sub>The start time of the first simulation frame in seconds. This setting is only available if <b>Use Frame Rate</b> is disabled.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>End</sub></b></td>
    <td align="left"  width="600px"><sub>The end time of the last simulation frame in seconds. This setting is only available if <b>Use Frame Rate</b> is disabled.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Speed</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the frame timestep by this value. If set to less than 1.0, the simulation will appear in slow motion. If set to greater than 1.0, the simulation will appear sped up.</sub></td>
  </tr>
</table>