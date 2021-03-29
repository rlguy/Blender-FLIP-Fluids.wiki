**Fluid** objects emit fluid into the domain only once. Fluid objects must be Blender mesh objects and must be [[Manifold|Manifold-Meshes]] in order to work correctly and predictably within the FLIP Fluids simulator. If the mesh object is animated, the mesh must not change topology between frames. This means that the mesh vertices are always connected to the same neighbouring vertices.

Parameters
---

### Fluid Trigger

<table>
  <tr>
    <td align="right" width="200"><b><sub>Trigger Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The frame offset that the fluid object will be added to the simulation domain.<br>
<b>Frame Offset</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Trigger the fluid object a frame offset from the first frame of the simulation.<br>
<b>Timeline Offset</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Trigger the fluid object at a frame in the Blender timeline.</sub></td>
  </tr>
</table>

### Fluid Velocity

<table>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Velocity Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The method in which the initial fluid velocity will be set.<br>
<b>Axis</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Set the initial fluid velocity in the direction of the object's local X, Y, or Z axis.<br>
<b>Target</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Set the initial fluid velocity vector towards a target object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Velocity</sub></b></td>
    <td align="left"  width="600px"><sub>The initial fluid velocity vector (in m/s). This setting is only available if the <b>Fluid Velocity Mode</b> is set to <b>Manual</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Speed</sub></b></td>
    <td align="left"  width="600px"><sub>The initial fluid speed towards the target object (in m/s). This setting is only available if the <b>Fluid Velocity Mode</b> is set to <b>Axis</b> or <b>Target</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Target Object</sub></b></td>
    <td align="left"  width="600px"><sub>The target object that will be used to calculate the fluid velocity direction.
 This setting is only available if the <b>Fluid Velocity Mode</b> is set to <b>Target</b>.<br>
<b><i>Notes:</i></b> Target objects may be located outside of the simulation domain. <i>Empty</i> objects may be used as target objects. If the target object has non-zero size, the fluid velocity will be directed towards the center of the target bounding box.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export Animated Target</sub></b></td>
    <td align="left"  width="600px"><sub>Export the target object mesh as an animated one. This setting is only available if the <b>Fluid Velocity Mode</b> is set to <b>Target</b>.<br>
<b><i>TIP:</i></b> Animated objects can be slower to export, so use this option only if necessary, such as for armatures or parented objects. Objects with keyframed position/rotation/scale do not require this option to be enabled.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Add Object Velocity to Fluid</sub></b></td>
    <td align="left"  width="600px"><sub>Add the object velocity to the initial velocity of the fluid. The object mesh must be rigid (non-deformable) for this option to work correctly.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Object Velocity Influence</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of velocity that is added to the fluid. A value of 1.0 is normal, less than 1.0 will dampen the velocity, greater than 1.0 will exaggerate the velocity, negative values will reverse velocity direction. This setting is only available if the <b>Add Object Velocity to Fluid</b> setting is enabled.</sub> 
    </td>
  </tr>
</table>

### Mesh Data Export

In the first stage of simulation baking, the addon will begin by exporting all object geometry for the animation. These settings allow for control on how and if the geometry should be exported. These settings are only applicable to the object's mesh geometry and do not apply to the object's options and parameters.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Export Animated Mesh</sub></b></td>
    <td align="left"  width="600px"><sub>Export the fluid object mesh as an animated one.<br>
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