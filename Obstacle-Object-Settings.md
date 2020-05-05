**Obstacle** objects are solid objects for the fluid to interact with. Obstacle objects must be Blender mesh objects and must be [[Manifold|Manifold-Meshes]] in order to work correctly and predictably within the FLIP Fluids simulator. If the mesh object is animated, the mesh must not change topology between frames. This means that the mesh vertices are always connected to the same neighbouring vertices.

Parameters
---

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable</sub></b></td>
    <td align="left"  width="600px"><sub>Whether the object will be present in the simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Inverse</sub></b></td>
    <td align="left"  width="600px"><sub>Turn the object 'inside-out' within the simulation. The inside of the object will become hollow while the outside will become solid. This option can be used to contain fluid inside of a shape. See the <b><a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Obstacle-Inverse-Workflow">Inverse Obstacle Workflow</a></b> documentation topic for how to use this option in your projects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export Animated Mesh</sub></b></td>
    <td align="left"  width="600px"><sub>Export the obstacle object mesh as an animated one.<br>
<b><i>TIP:</i></b> Animated objects can be slower to export, so use this option only if necessary, such as for armatures or parented objects. Objects with keyframed position/rotation/scale do not require this option to be enabled.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Skip re-export</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, the addon will skip re-exporting this mesh when starting or resuming a bake. If this mesh has not been exported or is missing files, the addon will automatically export the required files.<br>
<b><i>Notes:</i></b> Animated mesh export can slow down the export stage if the mesh is complex and contains a lot of geometry. Skipping mesh export for animated meshes will speed up export and help your simulation start quicker. If your animated mesh geometry or motion has changed, you will need to disable this option so that the addon will re-export the mesh geometry.</sub></td>
  </tr>
</table>

### Obstacle Properties

<table>
  <tr>
    <td align="right" width="200"><b><sub>Friction</sub></b></td>
    <td align="left"  width="600px"><sub>The amount of friction between the fluid and the surface of the obstacle.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Influence</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the amount of whitewater generated near this obstacle by this value. A value of 1.0 will generate the normal amount of whitewater, a value greater than 1.0 will generate more, a value less than 1.0 will generate less. Whitewater simulation must be enabled for this setting to take effect. This parameter is also displayed in the [[Whitewater Panel|Domain-Whitewater-Settings#obstacle-settings]].</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust Emission Strength</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the amount of dust particles generated near this object by this value. A value of 1.0 will generate the normal amount of dust, a value greather than 1.0 will generate more, a value less than 1.0 will generate less. Whitewater dust simulation must be enabled for this setting to take effect. This parameter is also displayed in the [[Whitewater Panel|Domain-Whitewater-Settings#obstacle-settings]].</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Sheeting Strength Multiplier</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the amount of fluid sheeting strength against this obstacle by this value. The resulting sheeting strength after scaling will be clamped at a maximum of 1.0. This parameter will only take effect if the [[sheeting effects feature|Domain-World-Settings#sheeting-effects]] is enabled.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Expand</sub></b></td>
    <td align="left"  width="600px"><sub>Expand the obstacle mesh by this value. If the obstacle mesh is composed of multiple mesh pieces, each piece will be expanded separately.<br>
<b><i>TIP:</i></b> This setting can be used to prevent fluid from slipping through small cracks between obstacles, such as in fractured objects. Only a small value should be needed (e.g. <i>0.05</i>).</sub></td>
  </tr>
</table>

## Does my obstacle object need to be completely contained by the domain?

No, it is okay for your object to be larger than the domain. However, we do not recommend the object to be very large compared to the domain size. Objects much larger than the domain will require more RAM and can slow down computation or you may even run out of memory. For very large objects, you may want to create smaller trimmed down proxy object for use in the simulator.

## Debugging problems with obstacles

Is your obstacle not behaving as expected? See the first tip in our [10 Tips to Improve Your FLIP Fluids Workflow in Blender](https://blendermarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow) article/video.