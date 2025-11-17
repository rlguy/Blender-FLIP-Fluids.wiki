**Fluid** objects emit fluid into the domain only once, either at the start of the simulation or on a specific frame. For objects that emit fluid continuously, use an [[Inflow Object|Inflow-Object-Settings]].

Need help with how to create simulation objects? Take a look at our getting started guide: [Creating Your First FLIP Fluids Simulation](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Creating-Your-First-FLIP-Fluids-Simulation).

Video Guide: [FLIP Fluids Guide Episode 2A: Domain, Fluid, Obstacles objects](https://youtu.be/qEZR5xNmRCo).

Fluid object settings can be viewed in the _Physics Properties_ by selecting the object.

- [Fluid Object Requirements](#fluid-object-requirements)
- [Parameters](#parameters)
  * [Fluid Trigger](#fluid-trigger)
  * [Fluid Velocity](#fluid-velocity)
  * [Geometry Attributes](#geometry-attributes)
  * [Mesh Data Export](#mesh-data-export)

# Fluid Object Requirements

- Fluid objects are required to be Blender mesh type objects.
- Object geometry is required to be [[Manifold/Closed/Watertight|Manifold-Meshes]] in order to work correctly and predictably within the FLIP Fluids simulator. The objects are required to have volume and planar surfaces cannot be used.
- The object should be sufficiently large/thick in order to be resolved on the simulation grid. The smallest/thinnest geometry features of the object should cover at least one voxel on the simulation grid ([What is the simulation grid?](Domain-Simulation-Settings#what-is-the-domain-simulation-grid)).
- If the object is animated, the mesh geometry must not change topology between frames if the _Add Object Velocity to Fluid_ is enabled. This means that each frame of the animation must have the same number of vertices and triangles and that the vertices are always connected to the same neighboring vertices.
- If the object animation is more complex than keyframed location/rotation/scale, enabling the [[Export Animation Mesh|Fluid-Object-Settings#mesh-data-export]] option will be required.

# Parameters

![image](https://user-images.githubusercontent.com/4285191/189414899-e9109869-1ee7-48d0-8310-1500f1feeb60.png)

## Fluid Trigger

Control when the fluid object is triggered to emit fluid.

![image](https://user-images.githubusercontent.com/4285191/189413666-756fc201-c1e4-4a02-adff-4bc1de5d637e.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Trigger Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The frame offset that the fluid object will be added to the simulation domain.<br>
<b>Frame Offset</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Trigger the fluid object a frame offset from the first frame of the simulation.<br>
<b>Timeline Offset</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Trigger the fluid object at a frame in the Blender timeline.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Priority Level</sub></b></td>
    <td align="left"  width="600px"><sub>Priority that this fluid object is added to the simulation during a frame. If multiple fluid/inflow objects are adding fluid to the simulation during a frame, the object with the higher priority value will be added first. Use to control which velocity or fluid attributes are prioritized and set first such as with intersecting objects or nested objects.<br>Example: This feature can be used to create a variable viscosity simulation where a sphere has a high viscosity shell on the outside and a low viscosity fluid on the inside. In this scenario, a smaller fluid sphere would be nested within a larger fluid sphere. The priority level of the smaller sphere can be set higher to ensure that this low viscosity fluid is prioritized and added before the higher viscosity fluid of the larger sphere.</sub></td>
  </tr>
</table>

## Fluid Velocity

Control the velocity that the fluid is emitted from this object.

![image](https://user-images.githubusercontent.com/4285191/189413853-fea16cc3-837d-405f-8d1f-52d9cf64ab51.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Velocity Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The method in which the initial fluid velocity will be set.<br>
<b>Manual</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Set the initial fluid velocity vector manually.<br>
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

## Geometry Attributes

Assign attribute values to the fluid generated by this object.

**Related Topics**
- [[Domain Attributes Documentation|Domain-Attributes-and-Data-Settings]]
- [[FLIP Fluids Mixbox Color Blending Plugin|Mixbox-Installation-and-Uninstallation]]
- [[Variable Viscosity Documentation|Domain-World-Settings#viscosity]]
- [[Variable Density Documentation|Domain-World-Settings#variable-density]]

<img width="434" height="187" alt="image" src="https://github.com/user-attachments/assets/499d2bfe-ccbc-428c-88e5-8b75469f4547" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Color Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Assign this color to the fluid generated by this object. After baking, the color attribute values can be accessed in an Attribute Node with the name <b>flip_color</b> from the <b>Color</b> output. This can be used to create multi-color liquid effects. This attribute can be enabled in the <b>Domain > FLIP Fluid Surface panel</b> or if a domain already exists, by using the operator to the right of this setting.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viscosity Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Assign this viscosity to the fluid generated by this object. After baking, the viscosity attribute values can be accessed in an Attribute Node with the name <b>flip_viscosity</b> from the <b>Fac</b> output. This can be used to create variable viscosity liquid effects. The variable viscosity feature can be enabled in the <b>Domain > FLIP Fluid World > Viscosity</b> panel or if a domain already exists, by using the operator to the right of this setting.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Density Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Assign this density value in g/cm³ to the fluid generated by this object. After baking, the density attribute values can be accessed in an Attribute Node with the name <b>flip_density</b> from the <b>Fac</b> output. This feature can be used to create variable density liquids that float or sink. The variable density feature can be enabled in the <b>Domain > FLIP Fluid World > Variable Density</b> panel or if a domain already exists, by using the operator to the right of this setting.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Lifetime Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Assign this starting lifetime value to the fluid generated by this object. This value is the amount of time remaining (in seconds) before the fluid is removed from the simulation. After baking, the lifetime attribute values can be accessed in an Attribute Node with the name <b>flip_lifetime</b> from the <b>Fac</b> output. This attribute can be enabled in the <b>Domain > Surface</b> and/or <b>Domain > Particles</b> panel, or if a domain already exists, by using the operator to the right of this setting.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Source ID</sub></b></td>
    <td align="left"  width="600px"><sub>Assign this ID value to the fluid generated by this object. After baking, the source ID attribute values can be accessed in an Attribute Node with the name <b>flip_source_id</b> from the <b>Fac</b> output. This can be used to create basic multi-material liquid effects. This attribute can be enabled in the <b>Domain > Surface</b> and/or <b>Domain > Particles</b> panel, or if a domain already exists, by using the operator to the right of this setting.</td>
  </tr>
</table>

## Mesh Data Export

In the first stage of simulation baking, the addon will begin by exporting all object geometry for the animation. These settings allow for control on how and if the geometry should be exported. These settings are only applicable to the object's mesh geometry and do not apply to the object's options and parameters.

![image](https://user-images.githubusercontent.com/4285191/189414226-05126eaa-9e21-49b9-b9c8-25ac8b2fa594.png)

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

## Copy Active Object Settings to Selected Objects

This operator will copy the Fluid settings of the active object (highlighted object) to all other selected FLIP objects of the same type. Hint: The settings displayed in this UI panel will be the settings of the active FLIP object.

Notes: 
- Keyframed settings will not be copied - these will need to be copied manually, such as through the Blender graph editor. 
- Settings cannot be copied to an object that has not already been set as a Fluid type object. You will first need to set non-FLIP objects to a FLIP type. Tip: to set multiple objects to a FLIP object quickly, use the [[FLIP Fluids sidebar > Add Objects|Helper-Menu-Settings#addremove-objects]] operators.