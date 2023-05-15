**Force Field** objects generate a force vector field around or near the object that can be used to direct fluid motion, typically attracting fluid towards or repelling fluid away from the object.

**Related Topics** 
- Force fields are generated on a grid and use a resolution that is separate from the domain resolution. See the [[Domain > FLIP Fluid World > Force Field Resolution|Domain-World-Settings#force-field-resolution]] documentation.
    - [[What is the simulation grid?|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]
- Video guide: [FLIP Fluids Complete Guide Episode 4: Mastering Force Fields](https://youtu.be/bXhMpzERHpk)
- Video guide: [Pixel Planet Studios | Intro to FLIP Fluids - Part 3: Force Field Objects](https://youtu.be/dfhpNkuib3U)

---

- [Creating a Force Field](#creating-a-force-field)
  * [Can the built-in Blender force fields be added as a FLIP Fluid Force Field?](#can-the-built-in-blender-force-fields-be-added-as-a-flip-fluid-force-field)
- [Parameters](#parameters)
  * [Force Field Modes](#force-field-modes)
  * [Common Force Field Settings](#common-force-field-settings)
    + [Terminology: What does distance mean for each force field mode?](#terminology-what-does-distance-mean-for-each-force-field-mode)
  * [Point Force](#point-force)
    + [Point Force Object Requirements](#point-force-object-requirements)
    + [Point Force Parameters](#point-force-parameters)
  * [Surface Force](#surface-force)
    + [Surface Force Object Requirements](#surface-force-object-requirements)
    + [Surface Force Parameters](#surface-force-parameters)
      - [Enabled Sides](#enabled-sides)
      - [Anti Gravity](#anti-gravity)
    + [Tips for fluid adhesion](#tips-for-fluid-adhesion)
  * [Volume Force](#volume-force)
    + [Volume Force Object Requirements](#volume-force-object-requirements)
    + [Volume Force Parameters](#volume-force-parameters)
    + [Fluid Control Objects](#fluid-control-objects)
  * [Curve Guide Force](#curve-guide-force)
    + [Curve Guide Force Object Requirements](#curve-guide-force-object-requirements)
    + [Curve Force Parameters](#curve-force-parameters)
    + [Notes on Flow and Spin Strength](#notes-on-flow-and-spin-strength)
    + [Creating a Vortex Using a Curve Guide Force Field](#creating-a-vortex-using-a-curve-guide-force-field)

# Creating a Force Field

Creating a force field object is similar to creating other object types in the simulator (Fluid/Inflow/Outflow/Obstacle): 
1. Add a Blender object to your scene.
2. Add this object is a _FLIP Fluid_ object by clicking the _FLIP Fluid_ operator in the physics panel.
3. Set the _Type_ of this object to _Force Field_.
4. Set the Force Field _Mode_ for this object.

![image](https://user-images.githubusercontent.com/4285191/189426602-acb0ff19-02d6-4737-af2f-284ac8b48922.png)

## Can the built-in Blender force fields be added as a FLIP Fluid Force Field?

No, the built-in Blender force fields are not compatible with the FLIP Fluids addon. Our addon has limited access to Blender's force field system and due to this, we are not able to use these force fields within the simulator. Our force field system is a separate and custom built physics system that is implemented directly within our simulation engine.

In addition to the limitations of Blender's force field system, many of the force field modes we have implemented are for creating popular effects that are not possible using Blender's internal force fields. Our force field modes differ from Blender's in that they are specifically designed towards use in liquid physics and creating popular liquid effects.

# Parameters

## Force Field Modes

![image](https://user-images.githubusercontent.com/4285191/189426707-f35c7394-b23d-4a25-b13f-f42721b3132c.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Type of forcefield to generate around the object.<br>
<b>Point Force</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Force field directed towards a single point.<br>
<b>Surface Force</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Force field directed towards an object's surface.<br>
<b>Volume Force</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Force field directed to fill an object's volume.<br>
<b>Curve Guide Force</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Force field directed along a curve object.<br>
</tr>
</table>

## Common Force Field Settings

Most force field modes will contain the same set of settings, even though each mode can act very differently. This section will detail the common force field settings you will find. For settings specific to an individual force field mode, see the sections below detailing each type of mode.

![image](https://user-images.githubusercontent.com/4285191/189426826-4cf2166f-d122-4f97-b1de-b69451326f39.png)

![image](https://user-images.githubusercontent.com/4285191/189427259-709afbd2-7fe2-46e9-bf49-1768676b886b.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enabled</sub></b></td>
    <td align="left"  width="600px"><sub>Whether the force field object is active in the simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Strength</sub></b></td>
    <td align="left"  width="600px"><sub>The base strength of the force field. A negative strength attracts fluid towards the object while a positive strength will repel fluid away from the object. For reference, a strength of 9.81 will be equivalent to the default gravitational force.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Falloff Power</sub></b></td>
    <td align="left"  width="600px"><sub>How the force strength decreases with distance away from the object. If <b>r</b> is the distance from the object, the force strength changes with <b>(1 / r<sup>power</sup>)</b>. A power of 0.0 = constant force, 1.0 = linear falloff, 2.0 = gravitational falloff.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Min Distance</sub></b></td>
    <td align="left"  width="600px"><sub>Use a minimum distance for the force field falloff.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Min Distance</sub></b></td>
    <td align="left"  width="600px"><sub>The distance from the force object at which the force begins to falloff. The strength of the force field when the distance is less than the min distance will be <b>(1 / min_distance<sup>power</sup>)</b>. Only takes effect if <b>Enable Min Distance</b> is set to <i><b>Enabled</b></i>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Max Distance</sub></b></td>
    <td align="left"  width="600px"><sub>Use a maximum distance for the force field to work.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Distance</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum distance from the force object that the force field will have an effect on the simulation. The strength of the force field when the distance is greater than that max distance will be <b>0.0</b>. Limiting max distance can help speed up force field calculations. Only takes effect if <b>Enable Max Distance</b> is set to <i><b>Enabled</b></i>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Force Limit Factor</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum force strength magnitude generated by this field will be limited to the absolute <b>Strength</b> value multiplied by this value. For example, if Strength = -9.81 and the Limit Factor = 3.0, the maximum strength magnitude in the field will be limited to <b>9.81 * 3.0 = 29.43</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Force (Info Display)</sub></b></td>
    <td align="left"  width="600px"><sub>This value estimates the maximum possible force field magnitude generated by this object, taking the <b>Max Force Limit Factor</b> into account. Force field strengths are inversely proportional to the distance from the object and can become very large when distances decrease. Use the <b>Max Force Limit Factor</b> to reduce the maximum force. For reference, a value of 9.81 is equal to the default strength of gravity.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export Animated Mesh</sub></b></td>
    <td align="left"  width="600px"><sub>Export the force field object mesh as an animated one.<br>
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

This operator will copy the Force Field settings of the active object (highlighted object) to all other selected FLIP objects of the same type. Hint: The settings displayed in this UI panel will be the settings of the active FLIP object.

Notes: 
- Keyframed settings will not be copied - these will need to be copied manually, such as through the Blender graph editor. 
- Settings cannot be copied to an object that has not already been set as a Force Field type object. You will first need to set non-FLIP objects to a FLIP type. Tip: to set multiple objects to a FLIP object quickly, use the [[FLIP Fluids sidebar > Add Objects|Helper-Menu-Settings#addremove-objects]] operators.

### Terminology: What does distance mean for each force field mode?

Depending on the selected force field mode, the _Distance_ term in the above settings will have different meanings. Here is what we mean by _Distance_ for the applicable force field modes:
- **Point Force:** The distance from the center of the object.
- **Surface and Volume Force:** The distance from the closest point on the object's surface.
- **Curve Guide Force:** The distance from the closest point on the object's curve.

**_Note:_** Distance values are measured in meters. By default, 1 Blender Unit is equal to 1 meter in the simulation. Distance measurements may differ if you have altered the _Relative_ or _Absolute_ world scaling settings in the [[FLIP Fluid World panel|Domain-World-Settings#world-size]].

---

## Point Force

A **Point Force** directs fluid towards or away from a single point. Point forces are one of the quickest types of force fields to compute.

A **Point Force** object can be created from a Blender Empty object or a Blender Mesh object. If a mesh object is used, the origin point of the force field will use the centroid of the object's vertices. The point force mesh object may contain [[non-manifold geometry|Manifold-Meshes]]. We recommend using an Empty object for point forces as there are slight performance gains for these objects.

### Point Force Object Requirements

- Point force objects can be either Blender Empty type or Mesh type objects. If a mesh object is used, the origin point of the force field will use the centroid of the object's vertices.
- Unlike other simulation objects, the mesh object may contain [[non-manifold geometry|Manifold-Meshes]] or dynamic topology. 
- If the object animation is more complex than keyframed location/rotation/scale, enabling the [[Export Animation Mesh|Force-Field-Object-Settings#common-force-field-settings]] option will be required.
- We recommend using an Empty type object for point forces as there are slight performance gains for these objects.

### Point Force Parameters

Parameters that are specific to the Point Force Field mode. For settings that are common to all force fields, refer to the [[Common Force Field Settings|Force-Field-Object-Settings#common-force-field-settings]] section.

![image](https://user-images.githubusercontent.com/4285191/189427370-cd6c36a9-f5f7-4aab-abee-0ddb46184ca0.png)

<table>

<!--
	<tr>
    <td align="right" width="200"><b><sub>Falloff Shape</sub></b></td>
    <td align="left"  width="600px"><sub>Specifies the shape of the point force field. Only takes effect is the <b>Falloff</b> is greater than 0.0.<br>
<b>Sphere</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Field strength falloff is uniform is all directions, as in a sphere.<br>
<b>Tube</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Field strength falloff results in a tube-shaped force field. Direction of the tube uses the object local Z-axis.<br>
<b>Cone</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Field strength falloff results in a cone-shaped force field. Direction of the cone uses the object local Z-axis.<br>
</sub></td>
  </tr>
-->
  <tr>
    <td align="right" width="200"><b><sub>Gravity Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the force of gravity around this point by this value. A scale of <b>0.0</b> is zero-gravity while a value of <b>1.0</b> will be the full gravity strength.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Scale Width</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum distance around this point where gravity scaling will take effect. The gravity scale will transition linearly by distance. At a distance of 0.0, the gravity will be scaled by the <b>Gravity Scale</b> value, and up until a distance of <b>Width</b>, the gravity will be scaled linearly up to the full strength of 1.0.</sub></td>
  </tr>
</table>

---

## Surface Force

A **Surface Force** directs fluid towards or away from the surface of an object in the direction perpendicular to the surface. Surface forces are one of the more expensive types of force fields to compute.

### Surface Force Object Requirements

- Surface force objects are required to be Blender mesh type objects.
- Unlike other simulation objects, the mesh object may contain [[non-manifold geometry|Manifold-Meshes]] or dynamic topology. This includes planar meshes.
- If the object animation is more complex than keyframed location/rotation/scale, enabling the [[Export Animation Mesh|Force-Field-Object-Settings#common-force-field-settings]] option will be required.

### Surface Force Parameters

Parameters that are specific to the Surface Force Field mode. For settings that are common to all force fields, refer to the [[Common Force Field Settings|Force-Field-Object-Settings#common-force-field-settings]] section.

![image](https://user-images.githubusercontent.com/4285191/189428513-1c6a32f5-1fdc-485c-bb40-efd7d24b1e2b.png)

#### Enabled Sides

<table>
  <tr>
    <td align="right" width="200"><b><sub>Front</sub></b></td>
    <td align="left"  width="600px"><sub>Enable force field on the front-facing polygons. This is the side where face normals point outwards.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Back</sub></b></td>
    <td align="left"  width="600px"><sub>Enable force field on the back-facing polygons. This is the side opposite of the face normal.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Edge</sub></b></td>
    <td align="left"  width="600px"><sub>Enable force field on planar edges. These are the edges of the surface that are not connected to any other polygons. Must have either one of <i>Back</i> or <i>Front<i> sides enabled for edge attraction to be enabled.<br> <b>Tip:</b> Disable this option if you want the fluid to be attracted to the surface while still being able to flow off the edges of the surface. This option is similar to the <i>Curve Guide Force</i> object <i>Endcaps</i> option.</sub></td>
  </tr>
</table>

#### Anti Gravity

<table>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the force of gravity around the surface of the mesh by this value. A scale of <b>0.0</b> is zero-gravity while a value of <b>1.0</b> will be the full gravity strength.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Scale Width</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum distance from the surface of the mesh where gravity scaling will take effect. The gravity scale will transition linearly by distance. At a distance of 0.0, the gravity will be scaled by the <b>Gravity Scale</b> value, and up until a distance of <b>Width</b>, the gravity will be scaled linearly up to the full strength of 1.0.</sub></td>
  </tr>
</table>

### Tips for fluid adhesion

Getting fluids to stick effectively to an object's surface can be difficult in fluid simulation. Use an obstacle object in combination with a surface force object to help the fluid stick to an object. Setting the _Gravity Scale_ value to 0.0 for a small width around the force field will negate gravity near the surface, which can help further aid fluid adhesion.

See our [[Fluid Adhesion Example Scene|Example-Scene-Descriptions#surface_force_fluid_adhesionblend]] for an example simulation setup.

---

## Volume Force

A **Volume Force** directs fluid towards the interior of the object's volume in the direction perpendicular to the object's surface. Volume forces are one of the more expensive types of force fields to compute.

### Volume Force Object Requirements

- Volume Force objects are required to be Blender mesh type objects.
- Object geometry is required to be [[Manifold/Closed/Watertight|Manifold-Meshes]] in order to work correctly and predictably within the FLIP Fluids simulator. The objects are required to have volume and planar surfaces cannot be used.
- The object should be sufficiently large/thick in order to be resolved on the simulation grid. The smallest/thinnest geometry features of the object should cover at least one voxel on the simulation grid ([What is the simulation grid?](Domain-Simulation-Settings#what-is-the-domain-simulation-grid)).
- Unlike other simulation objects, this mesh object is allowed to contain changing topology between frames.
- If the object animation is more complex than keyframed location/rotation/scale, enabling the [[Export Animation Mesh|Force-Field-Object-Settings#common-force-field-settings]] option will be required.

### Volume Force Parameters

Parameters that are specific to the Volume Force Field mode. For settings that are common to all force fields, refer to the [[Common Force Field Settings|Force-Field-Object-Settings#common-force-field-settings]] section.

![image](https://user-images.githubusercontent.com/4285191/189429103-fcd0cf8f-f76d-464f-9436-6acaaab106fb.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the force of gravity inside of the mesh by this value. A scale of <b>0.0</b> is zero-gravity while a value of <b>1.0</b> will be the full gravity strength.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Scale Width</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum distance from the outside of the mesh's surface where gravity scaling will take effect. The gravity scale will transition linearly by distance. At a distance of 0.0, the gravity will be scaled by the <b>Gravity Scale</b> value, and up until a distance of <b>Width</b>, the gravity will be scaled linearly up to the full strength of 1.0.</sub></td>
  </tr>
</table>

### Fluid Control Objects

[Fluid Control Objects](https://docs.blender.org/manual/en/2.79/physics/fluid/types/control.html) were a feature in the older Blender Elbeem simulator that could be used to create 3D fluid shapes. Since Blender 2.82+, this feature has been removed. Our FLIP Fluids volume force can be used to mimic and improve on the older control object feature.

Here are some tips on how to set up a volume force to behave similarly to a fluid control object:
- Enable a thin _Max Distance_ value so that the force field only affects fluid that is close to the object. Fluid further away from the object will be unaffected by the force field and will flows naturally with the regular scene gravity.
- Set the _Gravity Scale_ to a low value, such as 0.1. This reduces the gravity inside of the force field to help the fluid hold it's shape and stay inside of the object.
- Set the _Gravity Scale Width_ to a thin layer, such as 0.25. This results in the gravity scale extending outside of the object's surface, which can help draw fluid into the inside of the object.

See our [[Fluid Control Object Example Scene|Example-Scene-Descriptions#volume_force_control_objectblend]] for an example simulation setup.

See the BlenderPhysics video for a tutorial on how to use volume forces to transform liquid between different shapes: [Liquid Transformations Tutorial using FLIP Fluids Addon](https://youtu.be/5YrrAl07xDg).

---

## Curve Guide Force

A **Curve Guide Force** directs fluid along a curve. Curve forces can require a significant amount of computation, but are less intensive compared to _Surface Forces_ and _Volume Forces_.

### Curve Guide Force Object Requirements

- Curve Guide Force objects are required to be Blender Curve type objects.
- The curve object may be either open-ended or a closed-loop.
- The curve object should only consist of a single continuous curve. If the object is made up of multiple separate curves, only the first curve will be used in the simulation. Multiple curves should be separated into multiple objects.
- Unlike other simulation objects, the curve object may change topology between frames.
- If the object animation is more complex than keyframed location/rotation/scale, enabling the [[Export Animation Mesh|Force-Field-Object-Settings#common-force-field-settings]] option will be required.

### Curve Force Parameters

Parameters that are specific to the Curve Force Field mode. For settings that are common to all force fields, refer to the [[Common Force Field Settings|Force-Field-Object-Settings#common-force-field-settings]] section.

![image](https://user-images.githubusercontent.com/4285191/189430159-9f0114ff-f43f-4908-8038-37b8cc2d022a.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Strength</sub></b></td>
    <td align="left"  width="600px"><sub>The base strength of the force field. A negative strength attracts fluid towards the closest point on the curve while a positive strength will repel fluid away from the curve. For reference, a strength of 9.81 will be equivalent to the default gravitational force.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Flow Strength</sub></b></td>
    <td align="left"  width="600px"><sub>The strength of of the force that propels fluid along the curve. A positive strength will direct fluid in the direction from the first curve vertex to the last curve vertex. A negative strength will reverse the direction.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spin Strength</sub></b></td>
    <td align="left"  width="600px"><sub>The strength of of the force that propels fluid in a vortex around the curve. A positive strength spin direction uses the <i>Right Hand Rule</i>: take your right hand an point your thumb in the direction of the curve (fist vertex towards last vertex). Curling your right-hand fingers around the curve will be the direction of spin. A negative strength will reverse the spin direction.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable End Caps</sub></b></td>
    <td align="left"  width="600px"><sub>Whether fluid will be attracted to the end points of the curve segment. Disable to allow fluid to flow past the end of the end points of the curve segment.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the force of gravity near the curve by this value. A scale of <b>0.0</b> is zero-gravity while a value of <b>1.0</b> will be the full gravity strength.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Scale Width</sub></b></td>
    <td align="left"  width="600px"><sub>The maximum distance from the closest point on the curve where gravity scaling will take effect. The gravity scale will transition linearly by distance. At a distance of 0.0, the gravity will be scaled by the <b>Gravity Scale</b> value, and up until a distance of <b>Width</b>, the gravity will be scaled linearly up to the full strength of 1.0.</sub></td>
  </tr>
</table>

### Notes on Flow and Spin Strength

Due to the nature of how the physics of force fields work, fluid under the influence of a force will accelerate (speed up) over time, similar to how an object under the force of gravity will speed up the longer it falls. A _Flow Strength_ force will cause the fluid to accelerate in the dircetion of the curve. A _Spin Strength_ force will cause the fluid to accelerate around the curve and spin faster. If acceleration for Flow and Spin forces are not desired, you may want to use their strength for a short period of time, such as by keyframing the strength down to 0.0.

### Creating a Vortex Using a Curve Guide Force Field

The curve guide force can also be used to create a vortex-like force field. This can be done by using a curve that is a straight line while using a spin strength to have the fluid flow in a vortex pattern. Our [[Stairstep Ocean example scene file|Example-Scene-Descriptions#stairstep_oceanblend]] contains a portion showing how this works in the scene notes and setup.

For video guides on creating vortex simulations see these community tutorials: 

- Pixel Planet Studios: [Intro to FLIP Fluids - Part 1: Getting Started (timestamp: 7:40)](https://youtu.be/Iu_YxibkUn8?t=460).
- Olav3D Tutorials: [[3.5] Blender Tutorial: Water Vortex Spiral Simulation Using FLIP Fluids](https://youtu.be/_az0iv_rAA4)