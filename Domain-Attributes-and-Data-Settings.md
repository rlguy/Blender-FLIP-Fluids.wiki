This page documents the current simulation attributes that can be generated for the fluid surface and whitewater particles during simulation baking.

- [Introduction](#introduction)
  * [Enabling Attribute Features](#enabling-attribute-features)
  * [Compatibility Notes](#compatibility-notes)
    + [Render Compatibility Notes](#render-compatibility-notes)
- [Attribute Properties](#attribute-properties)
  * [Surface Attributes](#surface-attributes)
    + [Velocity Based Attributes](#velocity-based-attributes)
    + [Surface Color Attributes and Color Attribute Mixing](#surface-color-attributes-and-color-attribute-mixing)
    + [Other Attributes](#other-attributes)
    + [Surface Attribute Limitations](#surface-attribute-limitations)
  * [Fluid Particle Attributes](#fluid-particle-attributes)
    + [Built-In Fluid Particle Attributes](#built-in-fluid-particle-attributes)
    + [Fluid Particle Attribute Limitations](#fluid-particle-attribute-limitations)
  * [Whitewater Attributes](#whitewater-attributes)
    + [Whitewater Point Clouds](#whitewater-point-clouds)
- [How to Use Attributes](#how-to-use-attributes)
  * [Motion Blur Rendering: Automatic Setup](#motion-blur-rendering-automatic-setup)
  * [Motion Blur Rendering: Manual Setup](#motion-blur-rendering-manual-setup)
  * [Vortex Fluid Enhancements Shader](#vortex-fluid-enhancements-shader)

# Introduction

An attribute in the FLIP Fluids addon can be thought of as an extra layer of data values that are attached to the vertices of the surface mesh, or attached to the whitewater particles. These attributes can then be accessed in Blender within a shader using the [Attribute Node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/attribute.html), or within Geometry nodes, or in other areas of Blender where attributes are supported.

Attributes allow for the creation of interesting effects. For example, you can shade the liquid based on fluid speed, use the velocity attribute for motion blur rendering, use the ID attribute to randomize whitewater particle size, use the lifetime attribute to fade out whitewater particles as they despawn, and much more.

## Enabling Attribute Features

A current bug in Blender can cause frequent render crashes or incorrected renders when using these attribute features. Since these features are affected by an issue that is outside of our control, these features will be hidden by default. Enable the developer tools option to unhide these features.

See the [[FLIP Fluids Preferences > Developer Tools|Preferences-Menu-Settings#developer-tools]] documentation for affected features, a workaround to this bug, and how to enable these features.

## Compatibility Notes

For the full FLIP Fluids addon attribute feature set, an installation of FLIP Fluids version 1.5.0 or later and an installation of Blender 3.1 or later is required. Attributes can also be used in Blender 2.93 and Blender 3.0, but their applications are limited (only supported on liquid surface, motion blur for whitewater is not supported).

### Render Compatibility Notes

- Attribute rendering is currently supported in both the Cycles and Eevee renderer. However, motion blur rendering is only supported in the Cycles renderer. Attributes are not supported on volumetric materials.
- Motion blur will not be visible in the viewport render mode and is only supported in full image or animation renders.
- Attribute rendering for whitewater particles are only supported on Blender Point Cloud object types. See the [[Whitewater Point Clouds|Domain-Attributes-and-Data-Settings#whitewater-point-clouds]] topic below for more information.
- A current bug in Blender can cause frequent render crashes or incorrect renders when using attribute features. Rendering form the command line is necessary to fully prevent these issues. See the [[FLIP Fluids Preferences > Developer Tools|Preferences-Menu-Settings#developer-tools]] documentation for affected features and a workaround to this bug.
    - The FLIP Fluids sidebar helper menu contains [[command line tool operators|Helper-Menu-Settings#command-line-tools]] to help you automatically launch a command line render:
    - ![command_line_tools](https://user-images.githubusercontent.com/4285191/188955742-cfbd8fe2-325b-49d6-af20-506ae46382c7.jpg)

# Attribute Properties

## Surface Attributes

Surface attributes are generated on the vertices of the fluid surface mesh. The options to generate surface attributes are located in the [[Domain > FLIP Fluid Surface > Geometry Attributes|Domain-Surface-Settings#surface-geometry-attributes]] panel with the exception of the variable viscosity attribute which can be enabled in the [[Domain > FLIP Fluid World > Viscosity|Domain-World-Settings#viscosity]] panel.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/21090c2a-3953-496e-9075-efa8f96ed6c9)

### Velocity Based Attributes

This set of attributes are based on and derived from the fluid velocity data within the simulation. 

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/25d00eb1-fcca-4879-a383-c19696cb5e9d)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Velocity Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid 3D vector velocity attributes for the fluid surface. After baking, the velocity vectors (in m/s) can be accessed in Blender using the name <b><i>flip_velocity</i></b>. If using in an Attribute Node, this attribute can be accessed from the <b><i>Vector</i></b> output. Export this attribute if motion blur rendering is required. If the 3D velocity direction is not needed, use the <b><i>Generate Speed Attributes</i></b> option instead.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Speed Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid speed attributes for the fluid surface. After baking, the speed values (in m/s) can be accessed in Blender using the name <b><i>flip_speed</i></b>. If using in a Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Generate Vorticity Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid 3D vorticity vector attributes for the fluid surface. After baking, the vorticity vectors can be accessed in Blender using the name <b><i>flip_vorticity</i></b>. If using in an Attribute Node, this attribute can be accessed from the <b><i>Vector</i></b> output.<br> Fluid vorticity can be thought of as a measure of rotation, where the length of the vector is local rotation speed and the direction is the axis of rotation. The magnitude of vorticity (vector math length node) can be helpful for determining areas where the liquid is in turbulent motion.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Initialize Motion Blur operator</sub></b></td>
    <td align="left"  width="600px"><sub>Refer to the <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Helper-Menu-Settings#geometry-node-tools">FLIP Fluids sidebar > Geometry Node Tools</a> documentation.</sub></td>
  </tr>
</table>

### Surface Color Attributes and Color Attribute Mixing

This section enables generation of the color attribute as well as parameters to control how colors are blended/mixed within the simulator.

**Related Documentation**
- [[Mixbox Installation and Usage Guide|Mixbox-Installation-and-Uninstallation]]

![image](https://user-images.githubusercontent.com/4285191/189220409-d2ff5140-e3a1-4a37-a26f-d15707aadc9d.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Color Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid color attributes for the fluid surface. Each Inflow/Fluid object can be set to assign color to the generated fluid. After baking, the color values (RGB, each in range 0.0 - 1.0) can be accessed in Blender using the name <b><i>flip_color</i></b>. If using in a Cycles Attribute Node, this attribute can be accessed from the <b><i>Color</i></b> output.<br></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Color Attribute Smoothing</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of smoothing when transferring the age attribute to the surface mesh. Higher values result in smoother attribute transitions at the cost of simulation performance. The smoothing value represents the search radius for nearby particles in number of voxels.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Mixing</sub></b></td>
    <td align="left"  width="600px"><sub>Simulate color mixing/blending. If enabled, particles will absorb color attributes from nearby particles. If disabled, particles will hold a static color value that does not change.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Mix Rate</sub></b></td>
    <td align="left"  width="600px"><sub>Controls how quickly particles will absorb color from nearby particles. Higher values will cause colors to mix and spread more quickly. Lower values will cause colors to mix and spread more slowly. Changing this value from the default is not often needed.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Mix Radius</sub></b></td>
    <td align="left"  width="600px"><sub>Radius in which a particle can absorb color from nearby particles. Increasing this value can result in smoother mixing transitions at the cost of simulation performance. This value is the search radius of nearby particles in number of voxels. Changing this value from the default is not often needed.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Mixing Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The method that color attributes are mixed/blended.<br>
<b>RGB</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;The RGB mode blends colors using RGB additive blending, which is not physically accurate. Due to this, colors may not mix accurately compared to real-life color mixing such as paints. For example, mixing blue and yellow paint results in a green tone, but with RGB additive mixing this results in a shade of grey. RGB mixing can still produce acceptable results if the selected colors are closer or next to each other on the color wheel, such as Red/Orange/Yellow or Blue/Light-Blue. Colors that are on opposite sides will not mix well and will average to the center of the wheel to result in a shade of grey.<br>
<b>Mixbox (recommended)</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;The Mixbox mode blends colors by simulating the physically accurate mixing of colors to help you create vibrant multi-color simulations. This mode requires the FLIP Fluids Mixbox plugin to be installed.</sub></td>
  </tr>
<table>

### Other Attributes

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/d178afa5-c390-4bb1-99df-d100cf931dab)

<table>
 <tr>
    <td align="right" width="200"><b><sub>Age Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid age attributes for the fluid surface. After baking, the age values (in seconds) can be accessed in Blender using the name <b><i>flip_age</i></b>. If using in an Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output. Fluid is spawned with an initial age of 0.0 and increases according to time within the simulation.</sub></td>
  </tr>
 <tr>
    <td align="right" width="200"><b><sub>Lifetime Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid lifetime attributes for the fluid surface. This attribute allows the fluid to start with a lifetime value that counts down in seconds and once the lifetime reaches 0, the fluid is removed from the simulation. Each Inflow/Fluid object can be set to assign a starting lifetime to the generated fluid. After baking, the lifetime remaining values can be accessed in a Cycles Attribute Node or in Geometry Nodes with the the name <b><i>flip_lifetime</i></bb> from the <b><i>Fac</i></b> output.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Base Death Time</sub></b></td>
    <td align="left"  width="600px"><sub>Base time in seconds at which the fluid is removed from the simulation. At the default of 0.0, fluid will be removed when their lifetime attribute counts down to 0.0. Increase or decrease this value to offset the base time of death. Increasing will result in fluid dying earlier. Decreasing will result in fluid dying later.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Whitewater Proximity Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate whitewater proximity attributes for the fluid surface. The attribute values represent how many foam, bubble, or spray particles are near the surface mesh and can be used in a material to shade parts of the surface that are near whitewater particles. After baking, the proximity attribute can be accessed in a Cycles Attribute Node or in Geometry Nodes with the names <b><i>flip_foam_proximity</i></b>, <b><i>flip_bubble_proximity</i></b>, and <b><i>flip_spray_proximity</i></b> from the <b><i>Fac</i></b> output.<br>
    <b>Notes:</b> Since this attribute measures the number of local whitewater particles, the attribute values can be quite large and vary a large amount between resolutions. To get an idea for the range of values and how to map the range, scan the Blender Spreadsheet Editor for these attributes.<br>
    There is not a separate proximity attribute for dust particles and dust particles are added to the <b><i>flip_bubble_proximity</i></b> attribute.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Source ID Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate fluid source identifiers for the fluid surface. Each Inflow/Fluid object can be set to assign a source ID value to the generated fluid. This attribute can be used to identify fluid from different sources in a material or geometry node group. After baking, the ID values (integers) can be accessed in Blender using the name <b><i>flip_source_id</i></b>. If using in an Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output.<br>
    <b>Warning:</b> This attribute is not supported with sheeting effects or resolution upscaling features.</sub></td>
  </tr>
  </table>

**Note:** A viscosity attribute can also be generated by enabling the _Variable Viscosity_ feature in the [[Domain > FLIP Fluid World > Viscosity|Domain-World-Settings#viscosity]] settings. After enabling this feature, the attribute can be accessed with the name _**flip_viscosity**_.

### Surface Attribute Limitations

- The following surface attributes are not currently supported when using the [[sheeting effects feature|Domain-World-Settings#sheeting-effects]]: **Source ID**.
- The following surface attributes are not currently supported when using the [[upscale simulation to a higher resolution feature|Domain-Simulation-Settings#upscaling-a-simulation-to-a-higher-resolution]]: **Source ID**.
- Surface attributes are not supported for the surface preview mesh. Only the final surface mesh can hold attribute data.

## Fluid Particle Attributes

Fluid particle attributes are generated on the vertices of the fluid particle mesh. The options to generate fluid particle attributes are located in the [[Domain > FLIP Fluid Particles > Geometry Attributes|Domain-Particle-Settings#fluid-particle-geometry-attributes]] panel.

The fluid particles contain the same set of attributes as the fluid surface: _**Velocity**_, _**Speed**_, _**Vorticity**_, _**Color**_, _**Age**_, _**Lifetime**_, _**Whitewater Proximity**_, and _**Source ID**_. For details on these attributes, refer to the [[Surface Attributes documentation|Domain-Attributes-and-Data-Settings#surface-attributes]] above.

![image](https://github.com/user-attachments/assets/fb7f4f33-c9fa-4785-828a-0f6cd81d4973)

<table>
  <tr>
    <td align="right" width="200"><b><sub>UID Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate Unique IDs for fluid particles. After baking, the UID values can be accessed in a Cycles Attribute Node or in Geometry Nodes with the name <i>flip_uid</i> from the <i>Fac</i> output. This can be used to uniquely select and track particles which can be useful for attribute storage and tracking in simulation nodes. Generated UID values start at 1 and count upwards.<br>
<b>Tip:</b> There may be situations where you will want to reduce the maximum UID value, such as for use in simulation nodes to reduce the amount of geometry required to manage a UID table. Enabling <b>Reuse UIDs</b> can help in this situation, if applicable to the effect. Limiting the amount of fluid particles exported can also be a good idea to prevent amount of UIDs - only fluid particles that are exported to the cache will generate a UID. Depending on the effect, you may not require all fluid particles to be visualized. Sometimes you may only need to export less than 1% of fluid particles for the effect.<br>
<b>Warning:</b> This attribute can require a larger amount of cache storage compared to the built-in <i>flip_id</i> attribute. If unique IDs are not required, leave this attribute disabled.<br>
<b>Limitation:</b> Due to a 32-bit value limitation in geometry nodes, the maximum UID value that can be used within geometry nodes will be 2,147,483,647 (2<sup>31</sup>-1). You may reach this number in high resolution simulation when cycling fluid with an inflow/outflow. To avoid this limitation, you may want to reduce the amount of fluid particles exported.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Reuse UIDs</sub></b></td>
    <td align="left"  width="600px"><sub>Reuse UID attribute values. If enabled, particles that are removed from the simulation may have their UID reused in a later frame. If a particle is removed from the simulation, the UID will not be reused until at least a 1 frame gap has passed. If enabled, UID values will only be unique to a single frame. Enabling is recommended for use in simulation nodes to reduce resource usage and amount of storage geometry required. If disabled, UID values will be unique to the entire simulation. Disabling is recommended for tracking individual particles in geometry nodes when simulation zones are not used.</sub></td>
  </tr>
</table>

### Built-In Fluid Particle Attributes

In addition to having the same attributes as the fluid surface, the fluid particles also have built-in attributes that are automatically loaded.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/387ed60e-8010-44d8-9eac-c7aff4e6e733)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Particle ID</sub></b></td>
    <td align="left"  width="600px"><sub>The fluid particle ID values can be accessed in Blender using the name <b><i>flip_id</i></b>. If using in an Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output. Use where consistent particle attributes are needed between frames, such as for varying particle size or varying color.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Is Surface Particle</sub></b></td>
    <td align="left"  width="600px"><sub>These attribute values can be accessed in Blender using the name <b><i>flip_is_surface_particle</i></b> and is true if the particle is near the fluid surface. If using in an Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output.</sub></td>
  </tr>
</tr>
  <tr>
    <td align="right" width="200"><b><sub>Is Boundary Particle</sub></b></td>
    <td align="left"  width="600px"><sub>These attribute values can be accessed in Blender using the name <b><i>flip_is_boundary_particle</i></b> and is true if the particle is near the domain boundary. If using in an Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output.</sub></td>
  </tr>
</tr>
  <tr>
    <td align="right" width="200"><b><sub>Is Interior Particle</sub></b></td>
    <td align="left"  width="600px"><sub>These attribute values can be accessed in Blender using the name <b><i>flip_is_interior_particle</i></b> and is true if the particle is within the interior of the fluid. If using in an Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output.</sub></td>
  </tr>
</table>

### Fluid Particle Attribute Limitations

- The following fluid particle attributes are not currently supported when using the [[sheeting effects feature|Domain-World-Settings#sheeting-effects]]: **Source ID**.
- The following surface attributes are not currently supported when using the [[upscale simulation to a higher resolution feature|Domain-Simulation-Settings#upscaling-a-simulation-to-a-higher-resolution]]: **Source ID**.

## Whitewater Attributes

Whitewater attributes are generated on the vertices of the whitewater meshes. The options to generate whitewater attributes are located in the [[Domain > FLIP Fluid Whitewater > Geometry Attributes|Domain-Whitewater-Settings#whitewater-geometry-attributes]] panel.

![image](https://user-images.githubusercontent.com/4285191/189222192-f5b4bcf3-3b4b-4013-b405-4f1967553142.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Generate Velocity Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate 3D vector velocity attributes for the whitewater particles. After baking, the velocity vectors (in m/s) can be accessed in Blender using the name <b><i>flip_velocity</i></b>. If using in an Attribute Node, this attribute can be accessed from the <b><i>Vector</i></b> output. Export this attribute if motion blur rendering is required. Not supported on instanced particles, only supported on point clouds.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Generate ID Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate stable ID attributes for the whitewater particles. After baking, the ID values can be accessed in Blender using the name <b><i>flip_id</i></b>. If using in an Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output. Use where consistent particle attributes are needed between frames, such as for varying particle size or varying color. Not supported on instanced particles, only supported on point clouds.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Generate Lifetime Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Generate lifetime attributes for the whitewater particles. After baking, the lifetime values can be accessed in Blender using the name <b><i>flip_lifetime</i></b>. If using in an Attribute Node, this attribute can be accessed from the <b><i>Fac</i></b> output. The lifetime of a particle starts with a value determined by the whitewater simulator and counts down to 0.0. When the lifetime of a particle reaches 0.0, it will be removed from the simulation. Not supported on instanced particles, only supported on point clouds.</sub></td>
  </tr>
</table>

### Whitewater Point Clouds

Attributes for whitewater particles are only supported with Blender Point Cloud objects, which are available in Blender 3.1 or later. The FLIP Fluids addon whitewater meshes can be converted to a point cloud using the [Mesh to Points](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/mesh/mesh_to_points.html) geometry node. At the moment, only spherical points are supported when using point clouds.

The Point Cloud object type will also make rendering many points much more efficient in terms of render speed and memory usage, and viewport performance compared to default whitewater particle instancing.

**Related Documentation**
- See the [[Attribute and Motion Blur Example Scenes|Example-Scene-Descriptions#attribute-and-motion-blur-examples]] for basic Blend file setups and how to use attributes on whitewater particles.
- Whitewater Point Clouds can also be set up automatically with the [[Initialize Motion Blur operator|Helper-Menu-Settings#geometry-node-tools]] operator in the FLIP Fluids Helper sidebar menu. If you do not wish to render with motion blur, you may disable velocity attribute, disable motion blur rendering, or set the motion blur scale to 0.

**Particle scale and materials note:** Once the whitewater meshes have been converted to point cloud objects, the geometry node group's particle scale/radius/materials will override the FLIP Fluids whitewater particle scale settings and material settings. To change the whitewater particle scale/radius or materials, adjust the settings in the geometry node modifier or in the geometry node group.

![whitewater_particle_scale](https://user-images.githubusercontent.com/4285191/188954302-cf74ec2e-3d5f-40fb-af98-d4e0f6de322f.jpg)

# How to Use Attributes

Our [[Attribute and Motion Blur Example Scenes|Example-Scene-Descriptions#attribute-and-motion-blur-examples]] provide simple and quick demonstrations for how to use Blender's attribute features in applications such as motion blur rendering, attribute based shading, and for use in geometry nodes. The basic setups example scenes contains detailed notes.

**Video Guides**
- Overview of simulation attributes: **2021 - 2022 FLIP Fluids Addon Development Video ([beginning at timestamp 7:06](https://youtu.be/icoPAy2BEYE?t=426))**.
- [FLIP Fluids: Installing and Using Mixbox Color Blending Features](Example-Scene-Descriptions#attribute-and-motion-blur-examples).
- Olav3D Tutorials: [[3.2] Blender Tutorial: Mixing Paint Colors With FLIP Fluids](https://youtu.be/_uG6qUYGyBE).

**Tips:**
- If you are new to attributes and geometry nodes in Blender, searching for a guide on how to use Blender's geometry nodes can help with understanding how attributes can be interacted with and used in Blender. Make sure to search for a guide that uses Blender 3.0 or later, as the geometry node workflow had some large changes since this version.
- When using attributes in a shader, the following nodes can be useful:
    - [Vector Math Node](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/vector/vector_math.html#vector-math-node) - Setting this node to compute the vector length will be useful to convert a 3D vector attribute to a scalar value (such as converting velocity to speed).
    - [Map Range Node](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/utilities/map_range.html) - Useful for mapping from one range of values to a [0.0 - 1.0] range of values. For example, you may want to converts a large range of speed values to a range between 0.0 and 1.0 to be input into another node.
    - [Color Ramp Node](https://docs.blender.org/manual/en/latest/modeling/geometry_nodes/color/color_ramp.html) - Useful for converting a range of [0.0 - 1.0] to a color gradient.
- [Blender's Spreadsheet Editor](https://docs.blender.org/manual/en/latest/editors/spreadsheet.html) window can be useful for verifying that attributes are being correctly added to your object. When viewing attributes on the fluid surface make sure you are viewing the Mesh Vertex data. When viewing attributes on whitewater make sure you are viewing the Point Cloud data.

## Motion Blur Rendering: Automatic Setup

This guide will provide instructions for how to quickly set up your simulation for motion blur rendering. [Watch the video guide on YouTube: How to Use Motion Blur in the FLIP Fluids Addon](https://youtu.be/pUOPlN45U30?si=-cCRmiX4wuq4jjrG).

Setting up motion blur rendering is a bit more involved than just enabling motion blur in the render settings. Motion blur rendering requires a geometry node setup on the fluid surface, fluid particles, and whitewater particles, and will require a workaround for stable rendering due to an open bug in Blender ([T88811 03-jun-2021](https://developer.blender.org/T88811)). The FLIP Fluids addon contains tools to help you automatically set up motion blur rendering and for starting a stable render. 

1. Open the FLIP Fluids addon preferences with **Help > FLIP Fluids > FLIP Fluids Preferences** and activate the **[[Enable Developer Tools option|Preferences-Menu-Settings#developer-tools]]**. This option unhides hidden features that are affected by bugs that are outside of our control.

    ![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/66df84b4-a34c-47ac-a1d9-68ba941c6f38)
2. In the FLIP Fluids sidebar menu, activate the [[Initialize Motion Blur operator|Helper-Menu-Settings#geometry-node-tools]]. This operator enables all options necessary for motion blur rendering and generates the geometry node groups on the fluid surface mesh and whitewater meshes if the whitewater feature is enabled.
    
    ![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/cc91f0dc-a445-4c64-b610-c4c37d6586b3)
3. Bake or Re-bake the simulation. Baking the simulation is necessary in order to generate the motion blur data.
4. To render without crashes, rendering from the command line is necessary. The FLIP Fluids sidebar menu contains [[command line tools|Helper-Menu-Settings#command-line-tools]] to automatically launch a cmd render processes. Note: saving the Blend file will be necessary before using these operators for render setting changes to take effect.

    ![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/a2096946-9106-446f-8437-92fc34e6250a)

## Motion Blur Rendering: Manual Setup

Manually setting up the simulation for motion blur rendering involves: 

- Enabling motion blur in the Cycles render settings.
- Enabling motion blur in the surface/whitewater mesh object settings.
- Enabling the domain surface and whitewater velocity attributes before baking.
- Adding a geometry node group to the fluid surface to transfer the FLIP Fluids velocity attribute to Blender's velocity attribute.
- Adding a geometry node group to the whitewater mesh objects to convert the meshes to Point Clouds and to transfer the FLIP Fluids velocity attribute to Blender's velocity attribute.

Refer to the [[Basic Surface and Whitewater Motion Blur example scene|Example-Scene-Descriptions#1_surface_and_whitewater-basic_motion_blurblend]] in the product downloads for details on how to set up your simulation for motion blur rendering.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/4f0a764e-79ec-422d-a0a2-5e7f95b4d92a)

## Vortex Fluid Enhancements Shader

The [Vortex Fluid Enhancements](https://blendermarket.com/products/vortex) shader procedurally adds animated detail to the liquid, using the velocity attribute data of the fluid surface. The waves and ripples added by this shader move along with the flow of the liquid, forming realistic shapes and patterns that you would normally only get if the fluid resolution was much, much higher.

To use Vortex with the FLIP Fluids addon, simply connect the ```flip_velocity``` attribute from a Cycles Attribute Node to the Vortex Flow shader. Refer to the [Vortex Documentation](https://blendermarket.com/products/vortex/docs) for details.

[Vortex - Fluid Enhancements by Emiel Witting](https://blendermarket.com/products/vortex) is available on the Blender Market.