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

### Animated Mesh Export

<table>
  <tr>
    <td align="right" width="200"><b><sub>Export Animated Mesh</sub></b></td>
    <td align="left"  width="600px"><sub>Export the outflow object mesh as an animated one.<br>
<b><i>TIP:</i></b> Animated objects can be slower to export, so use this option only if necessary, such as for armatures or parented objects. Objects with keyframed position/rotation/scale do not require this option to be enabled.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Skip re-export</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, the addon will skip re-exporting this mesh when starting or resuming a bake. If this mesh has not been exported or is missing files, the addon will automatically export the required files.<br>
<b><i>Notes:</i></b> Animated mesh export can slow down the export stage if the mesh is complex and contains a lot of geometry. Skipping mesh export for animated meshes will speed up export and help your simulation start quicker. If your animated mesh geometry or motion has changed, you will need to disable this option so that the addon will re-export the mesh geometry.</sub></td>
  </tr>
</table>
