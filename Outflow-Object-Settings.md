**Outflow** objects remove fluid from the domain. Outflow objects must be Blender mesh objects and must be [[Manifold|Manifold-Meshes]] in order to work correctly and predictably within the FLIP Fluids simulator. If the mesh object is animated, the mesh must not change topology between frames. This means that the mesh vertices are always connected to the same neighbouring vertices.

Parameters
---

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enabled</sub></b></td>
    <td align="left"  width="600px"><sub>Whether the outflow object is active and removing fluid material from the simulation domain.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Remove Fluid</sub></b></td>
    <td align="left"  width="600px"><sub>Allow the outflow object to remove fluid particles from the simulation domain.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Remove Whitewater</sub></b></td>
    <td align="left"  width="600px"><sub>Allow the outflow object to remove whitewater particles from the simulation domain.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Inverse</sub></b></td>
    <td align="left"  width="600px"><sub>Turn the outflow object 'inside-out'. If enabled, the outflow will remove fluid that is outside of the mesh instead of fluid that is inside of the mesh.</sub></td>
  </tr>
</table>

### Mesh Data Export

In the first stage of simulation baking, the addon will begin by exporting all object geometry for the animation. These settings allow for control on how and if the geometry should be exported. These settings are only applicable to the object's mesh geometry and do not apply to the object's options and parameters. 

<table>
  <tr>
    <td align="right" width="200"><b><sub>Export Animated Mesh</sub></b></td>
    <td align="left"  width="600px"><sub>Export the outflow object mesh as an animated one.<br>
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
