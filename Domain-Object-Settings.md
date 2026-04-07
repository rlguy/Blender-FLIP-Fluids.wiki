This page documents settings for the **FLIP Fluid Domain** object. The simulation domain is the volume where the fluid will be simulated. Fluid cannot exist outside of the domain object. The domain object contains a large number of settings to control the fluid simulation.

Need help with how to create a FLIP Fluid Domain? Take a look at our getting started guide: [[Creating Your First FLIP Fluids Simulation|Creating-Your-First-FLIP-Fluids-Simulation]].

- [Domain Object Requirements](#domain-object-requirements)
- [Domain Settings Panels](#domain-settings-panels)
- [Simulation Meshes](#simulation-meshes)
- [Geometry Nodes Modifiers](#geometry-nodes-modifiers)
  * [Fluid Surface Geometry Nodes Modifier](#fluid-surface-geometry-nodes-modifier)
  * [Fluid Particle and Whitewater Geometry Nodes Modifier](#fluid-particle-and-whitewater-geometry-nodes-modifier)
  * [Fluid Particle Geometry Nodes Modifier](#fluid-particle-geometry-nodes-modifier)
- [Notes and Tips](#notes-and-tips)
  * [I am new to FLIP Fluids or fluid simulation, how do I start learning what all of these settings do?](#i-am-new-to-the-flip-fluids-addon-or-fluid-simulation-how-do-i-start-learning-what-all-of-these-settings-do)
    + [But there are so many domain settings! Which ones should I use?](#but-there-are-so-many-domain-settings-which-ones-should-i-use)
    + [What settings need to be set before baking?](#what-settings-need-to-be-set-before-baking)
  * [How large should I make my domain object?](#how-large-should-i-make-my-domain-object)
    + [Tips on reducing domain size](#tips-on-reducing-domain-size)

# Domain Object Requirements

- The domain object should be created from a cuboid shaped object.
- The domain object must be aligned to the Blender X/Y/Z axis' and cannot be rotated.
- The location and scale of the domain object cannot be keyframed or animated.
- The domain object should not contain any modifiers.
- There can only be one domain object in a single Blend file.

# Domain Settings Panels

The many domain settings are split into tabbed panels, each with their own documentation page.

<img width="490" height="423" alt="image" src="https://github.com/user-attachments/assets/143880a7-0599-4b5b-b879-b220c2a91a74" />

<table>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Simulation-Settings">Simulation Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Adjust the domain grid resolution, physical size, frame rate, begin running a fluid simulation, and control other important aspects of baking.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Cache-Settings">Cache Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Simulation results are stored in an external location called the "Cache". Set and manage the simulation cache directory in this panel.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Display-Settings">Display Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Adjust how the simulation will be displayed in the viewport and during a render.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Surface-Settings">Surface Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Configure mesh generation and data settings for the fluid surface.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Particle-Settings">Particle Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Enable and configure fluid particle export and data settings for fluid particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Whitewater-Settings">Whitewater Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Enable and configure the whitewater simulation to generate foam, bubbles, spray, and dust particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Attributes-and-Data-Settings">Attributes</a></sub></b></td>
    <td align="left"  width="600px"><sub>Generate simulation attributes for the fluid surface and whitewater particles for use in rendering and in Geometry Nodes. The attribute options are not contained in their own panel and are instead located across multiple panels: Surface Settings, Particle Settings, Whitewater Settings, and World (Viscosity) Settings.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-World-Settings">World Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Adjust settings related to the world that the fluid lives in as well as properties of the liquid will affect how the fluid behaves within the simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Material-Settings">Material Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Apply Blender materials to the fluid surface and whitewater particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Advanced-Settings">Advanced Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Configure frame substeps, stability, multithreading, performance, optimization settings, and more.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Debug-Settings">Debug Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Tools for debugging the domain grid, fluid particles, force fields, and solid obstacles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Stats-Settings">Stats Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>View simulation, solving status, timing, and mesh statistics.</sub></td>
  </tr>
</table>

# Simulation Meshes

The fluid surface, fluid particle, and whitewater meshes are loaded into Blender from the simulation cache and are stored in the _**FLIPMeshes**_ collection.

<img width="499" height="321" alt="image" src="https://github.com/user-attachments/assets/9357d6de-69ff-4619-947d-6841a0d69d69" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>fluid_surface</sub></b></td>
    <td align="left"  width="600px"><sub>Triangle meshes representing the fluid surface will be stored in this object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>fluid_particles</sub></b></td>
    <td align="left"  width="600px"><sub>Vertex only meshes representing the simulation fluid particles will be stored in this object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>whitewater_foam</sub></b></td>
    <td align="left"  width="600px"><sub>Vertex only meshes representing the whitewater foam particles will be stored in this object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>whitewater_bubble</sub></b></td>
    <td align="left"  width="600px"><sub>Vertex only meshes representing the whitewater bubble particles will be stored in this object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>whitewater_spray</sub></b></td>
    <td align="left"  width="600px"><sub>Vertex only meshes representing the whitewater spray particles will be stored in this object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>whitewater_dust</sub></b></td>
    <td align="left"  width="600px"><sub>Vertex only meshes representing the whitewater dust particles will be stored in this object.</sub></td>
  </tr>
</table>

**Simulation Mesh Notes**
* The _whitewater_foam_, _whitewater_bubble_, _whitewater_spray_, and _whitewater_dust_ objects will only be present if the whitewater simulation feature is enabled. See [[Domain Whitewater Settings|Domain-Whitewater-Settings]].
* To keep a persistent copy of a loaded frame mesh in your .blend file, you may simply duplicate the loaded mesh (SHIFT+D) to create a separate Blender object. This can be useful for still rendering and for editing a single mesh that won't be reloaded from the simulation cache. Alternatively, you may also export the frame mesh to one of [Blender's supported export formats](https://docs.blender.org/manual/en/latest/files/import_export/index.html) and import back into a Blend file.
* To export an animated simulation for archiving simulations, for exporting to other software, or for sending to a render farm, use Blender's USD or Alembic exporter. See [[USD Export Support|USD-Export-Support]] and [[Alembic Export Support|Alembic-Export-Support]].

# Geometry Nodes Modifiers

The fluid surface, whitewater, and fluid particle simulation meshes are initialized with geometry node modifiers that can be used to customize the display and render of the simulation. These modifiers can be found in the Modifier Properties panel (wrench icon) are prefixed with the name _FF\_GeometryNodes_.

**Updating Geometry Node Modifiers:** Newer versions of the addon may contain new features in the geometry node modifiers. For how to update these modifiers in an older Blend file, see the [[FLIP Fluids Sidebar > Geometry Node Tools > Update Geometry Node Modifiers operator|Helper-Menu-Settings#geometry-node-tools]].

<img width="1656" alt="image" src="https://github.com/user-attachments/assets/1f9f598d-8d05-4a4e-b74c-e5a7b6183a6b" />

# Fluid Surface Geometry Nodes Modifier

## Motion Blur

Rendering the simulation with motion blur requires additional configuration outside of this geometry nodes modifier. To automatically set up the simulation for motion blur rendering, use the [[FLIP Fluids Sidebar > Geometry Node Tools > Initialize Motion Blur operator|Helper-Menu-Settings#geometry-node-tools]].

<img width="516" height="135" alt="image" src="https://github.com/user-attachments/assets/c3c66648-164a-47e6-9804-5cd6f60239f1" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Motion Blur</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to transfer motion blur vectors to Blender's internal velocity attribute.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the amount of motion blur by this amount.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Apply Simulation Time Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically scale motion blur according to the baked simulation time scale for consistent screenspace motion blur. If applying simulation time scale to motion blur, you will not need to manually sync the motion blur scale to the simulation time scale for slowmotion effects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Apply Simulation World Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically scale motion blur according to the baked simulation world scale for consistent screenspace motion blur.</sub></td>
  </tr>
</table>

## Meshing

<img width="527" height="440" alt="image" src="https://github.com/user-attachments/assets/afadb22a-c991-4167-afcb-ef2cec267d9d" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Shade Smooth</sub></b></td>
    <td align="left"  width="600px"><sub>Shade smooth the fluid surface mesh. Disable this option for flat shading.</sub></td>
  </tr>
</table>

### Remove Mesh Near Domain Boundary

<img width="595" height="261" alt="image" src="https://github.com/user-attachments/assets/b603f544-e0b0-4f08-96d1-7ff77815aaf9" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Remove Mesh Near Domain Boundary</sub></b></td>
    <td align="left"  width="600px"><sub>Remove parts of the mesh near the domain boundary to create a surface-only mesh. This feature works similar to the <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Surface-Settings#meshing-against-boundary">Domain > Simulation > Meshing Against Boundary</a> feature except that the result is not baked into the mesh and can be applied after the simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>±X/Y/Z Removed Sides</sub></b></td>
    <td align="left"  width="600px"><sub>Enable or disable removing the fluid surface against this side of the domain. For example, X- represents the side of the domain that is in the negative X direction and X+, the side of that is in the positive X direction. If enabled, the fluid surface against this side of the mesh will be removed.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Distance</sub></b></td>
    <td align="left"  width="600px"><sub>Distance from domain boundary to remove parts of the mesh.</sub></td>
  </tr>
</table>

#### Should I enable this feature in the domain settings or in geometry nodes?

Removing parts of the surface mesh near the domain boundary can either be enabled in the _[[Domain > Surface > Meshing Against Boundary settings|Domain-Surface-Settings#meshing-against-boundary]]_ or in the _FF\_GeometryNodesSurface_ modifier. Each method has advantages and disadvantages.

**Enabling in Domain Settings:**
- **Pros:** When enabling in the domain settings, this feature is computed inside of the simulator and is quick to process. This reduces the simulation cache size as there is less geometry to store. Less geometry to load will result in quicker playback.
- **Cons:** These settings must be enabled before baking the simulation and the results are permanently baked into the surface mesh. Any changes to these settings will require re-baking the simulation.

**Enabling in Geometry Nodes:**
- **Pros:** When enabling in the geometry nodes modifies, this feature is computed as a post-processing effect after baking the simulation and is more flexible. You can enable, disable, and change settings at any time.
- **Cons:** The simulation cache size will be larger as the full surface geometry needs to be stored. More geometry to load will result in slower playback and there is also a small performance penalty to computing this feature inside of geometry nodes.

### Flatten Mesh Near Domain Boundary

<img width="1082" height="259" alt="image" src="https://github.com/user-attachments/assets/c0856a7f-fe17-4665-87ff-3c48770d3507" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Flatten Mesh Near Domain Boundary</sub></b></td>
    <td align="left"  width="600px"><sub>Flatten the surface mesh towards a water level near the edges of the domain boundary. By default, whitewater and fluid particles will also be displaced to match the flattened surface (<a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Object-Settings/_edit#displace">See particle Displace settings</a>). Useful for compositing or combining the surface mesh into a larger ocean plane. This feature should be used in combination with the <i>Remove Mesh Near Domain Boundary</i> feature, using geometry nodes or domain settings.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Water Level Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to set the Z value of the water level.<br>
<b>Value</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a Z value for the water level.<br>
<b>Object</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use Z value of an object's coordinates for the water level.<br></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Flattened Width</sub></b></td>
    <td align="left"  width="600px"><sub>Width of the flattened edge at the domain boundary.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Transition Width</sub></b></td>
    <td align="left"  width="600px"><sub>Width of the smoothed flattening transition.<br><b>Tip:</b> For best results, the surface mesh should not have any overlapping splashes inside of the transition width. For correct displacement, the surface should be a single layer of mesh geometry inside of the transition width.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Store Displacement Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Store amount of applied Z displacement as a <b>flip_displacement</b> named attribute. Enabling is required for matching displacement in the whitewater and fluid particle simulation meshes.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Store Transition Mask Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Store transition mask as a <b>flip_transition_mask</b> named attributes. Values are in the range [0.0, 1.0] where 0.0 is fully flattened and 1.0 is no flattening. Useful for fading out the edges of the fluid surface in a shader.</sub></td>
  </tr>
</table>

## Compositing

These parameters are used as part of the [[Compositing Tools|Compositing-Tools]] feature set.

<img width="513" height="84" alt="image" src="https://github.com/user-attachments/assets/fc41b029-5e21-4e5f-9f5c-6f8e04d15d9d" />

# Fluid Particle and Whitewater Geometry Nodes Modifier

The fluid particles and whitewater share some of the same geometry nodes features. The following features are supported on both the fluid particle and whitewater meshes.

## Material

A quirk of Blender's geometry nodes system is that a material needs to be specified within the node group when the geometry type changes. For fluid and whitewater particles, the geometry type may change between Vertices, Point Clouds, and Instances depending on the modifier settings. When the geometry type changes, the resulting geometry will not automatically inherit the material set in the simulation mesh material properties, which is why these modifier settings are needed.

<img width="523" height="79" alt="image" src="https://github.com/user-attachments/assets/af5c09f9-c7e9-400f-981d-401eadd4a040" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Apply Material</sub></b></td>
    <td align="left"  width="600px"><sub>Apply the specified material to the particles. Disable to inherit material from instances if object instancing is used.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Material</sub></b></td>
    <td align="left"  width="600px"><sub>Material to assign to the fluid particles when the <b>Apply Material</b> option is <i>Enabled</i>. When assigning the simulation mesh a material in the domain settings or in the material properties menu, the addon will try to automatically sync this modifier property to the set material. Depending on the Blender context, syncing this material may not always be possible. If the material is not displaying correctly in the render, the first thing to check is if this modifier value contains the correct material.</sub></td>
  </tr>
</table>

## Motion Blur

Refer to the [[Fluid Surface Modifier Motion Blur|Domain-Object-Settings#motion-blur]] documentation.

## Particles

<img width="1357" height="337" alt="image" src="https://github.com/user-attachments/assets/80a2f272-3074-4e91-ab43-f68e68a5fefe" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to display and render the particles.<br>
<b>None</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display the particles as raw vertices. Use this mode if customizing the particles in a custom geometry nodes modifier. Note: vertices are not renderable in Blender.<br>
<b>Point Cloud</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display the particles as a Point Cloud type object. This is the most performant method to render and display particles in Blender.<br>
<b>Instancing</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display the particles with object instances. This is the least performant method to render and display particles in Blender, but offers more customizations over the shape. Try to limit the amount of particles rendered using this method to avoid performance issues.</sub></td>
  </tr>
</table>

**Point Cloud and Instancing Options**

The following options are supported in both Point Cloud and Instancing particle display modes.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Object scale of particles in Blender Units.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale Multiplier</sub></b></td>
    <td align="left"  width="600px"><sub>Multiply particle scale by this value. Useful for precision scaling for small particle sizes.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale Random</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of linear randomized particle scaling.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Random Bias</sub></b></td>
    <td align="left"  width="600px"><sub>Random bias of particle scaling distribution. Values less than 1.0, bias towards small particles. Values greater than 1.0, bias towards large particles. Value equal to 1.0, no bias.</sub></td>
  </tr>
</table>

**Particle Instancing Options**

The following options are supported when the particle display mode is set to _Instancing_.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Instancing Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to instance objects on vertices.<br>
<b>Icosphere</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Instance icosphere objects over the particles.<br>
<b>Object</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Set a custom object to instance over the particles.<br>
<b>Collection</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Randomly instance objects from a collection over the particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Randomize Instance Rotation</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of random rotation for each particle instance.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Align Instance to Velocity</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of alignment of the instance Z axis to the particle velocity vector. Requires enabling the FLIP Velocity attribute before baking.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Shade Smooth Instances</sub></b></td>
    <td align="left"  width="600px"><sub>Option to specify whether to smooth shade or flat shade the instance objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Realize Instances</sub></b></td>
    <td align="left"  width="600px"><sub>Convert particle instances to mesh geometry. Required for transferring simulation or custom attributes the particle geometry. This option can generate a large amount of geometry and result in performance issues for large amounts of particles or for high geometry instances.</sub></td>
  </tr>
</table>

## Duplicate and Randomize Particles

Duplicate and randomize particles within a radius.

<img width="562" height="120" alt="image" src="https://github.com/user-attachments/assets/574231c2-1bcd-4c3d-aa2b-8161b5bb9b49" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Num Duplicates</sub></b></td>
    <td align="left"  width="600px"><sub>Number of particle duplicates to add to the geometry.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Distribution Radius</sub></b></td>
    <td align="left"  width="600px"><sub>Randomly distribute duplicates within this radius around the original point.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Distribution Radius Multiplier</sub></b></td>
    <td align="left"  width="600px"><sub>Multiply <i>Distribution Radius</i> by this value. Use for precision adjustments to the distribution radius.</sub></td>
  </tr>
</table>

## Displace

<img width="556" height="108" alt="image" src="https://github.com/user-attachments/assets/6085536f-3448-4b27-918f-86f10c8af6fd" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Match Flattened Surface Displacement</sub></b></td>
    <td align="left"  width="600px"><sub>If the <b>Surface Modifier > Flatten Mesh Near Domain Boundary</b> option is enabled, apply the same displacement to the particle Z level.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Store Transition Mask Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Store transition mask as a <i>flip_transition_mask</i> named attribute if the <i>FF_GeometryNodesSurface > Flatten Mesh Near Domain Boundary > Store Transition Mask Attribute</i> is enabled. Values are in range [0.0, 1.0] where 0.0 is fully flattened and 1.0 is no flattening.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale Particles With Transition Mask</sub></b></td>
    <td align="left"  width="600px"><sub>Scale particles towards this scale factor according to the transition mask attribute. Example: Set to 0.0 to scale down particles near the domain boundary, which can be useful for compositing or blending a simulation into a larger ocean plane. Requires matching flattened surface displacement and storing particle transition mask attribute.</sub></td>
  </tr>
</table>

## Lifetime Based Particle Scaling

This feature requires enabling the fluid particle and/or whitewater Lifetime attributes ([[See Attributes Documentation|Domain-Attributes-and-Data-Settings]]).

<img width="514" height="912" alt="image" src="https://github.com/user-attachments/assets/f618977e-9575-45c4-85b7-2a4008fac1ba" />

<img width="479" height="129" alt="image" src="https://github.com/user-attachments/assets/a7690f86-78a5-4bc5-808d-b5184a103e00" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Lifetime Based Particle Scaling</sub></b></td>
    <td align="left"  width="600px"><sub> Scale particles at the end of their lifetime. Requires enabling the FLIP Lifetime attribute before baking.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Final Scale Factor</sub></b></td>
    <td align="left"  width="600px"><sub>Particle scale factor at the end of the particle lifetime.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scaling Duration</sub></b></td>
    <td align="left"  width="600px"><sub>Duration of the scaling transition in simulation seconds.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Lifetime Offset</sub></b></td>
    <td align="left"  width="600px"><sub>Time offset for when the scaling transition begins.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Store Lifetime Scaling Transition Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Store transition values as a <b>flip_lifetime_transition</b> named attribute. Values are in range [0.0, 1.0], starting at 0.0 before scaling transition begins and ending at 1.0 when scaling transition is complete. Useful for shading the particles based on scaling transition.</sub></td>
  </tr>
</table>

## Compositing

These parameters are used as part of the [[Compositing Tools|Compositing-Tools]] feature set.

<img width="451" height="112" alt="image" src="https://github.com/user-attachments/assets/13882ff5-06fb-4bf9-9a84-cf9663d3a5ea" />

# Fluid Particle Geometry Nodes Modifier

The following features are supported only on the fluid particle simulation meshes.

## Age Based Particle Scaling

Scaling particle based on age requires enabling the fluid particle Age attribute ([[See Attributes Documentation|Domain-Attributes-and-Data-Settings]]).

<img width="580" height="810" alt="image" src="https://github.com/user-attachments/assets/3e7289ac-c87b-436f-a92d-35ecec043f0b" />

<img width="483" height="133" alt="image" src="https://github.com/user-attachments/assets/682e4b7f-3a68-4a71-bb8d-6fdfc326bfa7" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Age Based Particle Scaling</sub></b></td>
    <td align="left"  width="600px"><sub>Scale particles at the beginning of their age. Requires enabling the FLIP Age attribute before baking.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Starting Scale Factor</sub></b></td>
    <td align="left"  width="600px"><sub>Particle scale factor at the start of the particle age.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scaling Duration</sub></b></td>
    <td align="left"  width="600px"><sub>Duration of the scaling transition in simulation seconds.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Age Offset</sub></b></td>
    <td align="left"  width="600px"><sub>Time offset for when the scaling transition begins.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Store Age Scaling Transition Attribute</sub></b></td>
    <td align="left"  width="600px"><sub>Store transition values as a <b>flip_age_transition</b> named attribute. Values are in range [0.0, 1.0], starting at 0.0 before scaling transition begins and ending at 1.0 when scaling transition is complete. Useful for shading the particles based on scaling transition.</sub></td>
  </tr>
</table>

## Filter Particles by Source ID

Filtering particles based on Source ID requires enabling the fluid particle Source ID attribute ([[See Attributes Documentation|Domain-Attributes-and-Data-Settings]]).

<img width="485" height="260" alt="image" src="https://github.com/user-attachments/assets/444d5e07-fcd4-4563-a8ba-fd800813dc70" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Filter Particles by Source ID</sub></b></td>
    <td align="left"  width="600px"><sub>Show or hide particles based on Source ID attribute. Requires enabling the FLIP Source ID attribute. Useful for selectively rendering particles based on the Fluid/Inflow object that they are emitted from. As an example: in a variable density simulation, you may only want to display the lower density particles that float to the surface. This can be done by assigning Source ID values to the Fluid/Inflow objects and setting this modifier to only display the Source ID of the lower density particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Source IDs 0 - 8</sub></b></td>
    <td align="left"  width="600px"><sub>Checkboxes from 0 to 8 to control whether to show or hide particles with the corresponding Source ID. For example, disabling checkbox 2 will hide particles with Source ID = 2.</sub></td>
  </tr>
</table>

# Notes and Tips

## I am new to the FLIP Fluids addon or fluid simulation, how do I start learning what all of these settings do?

We suggest starting with small simple experiments and not to get too ambitious with your first project. You might have the urge to jump right in and create a huge complex simulation scene, but we suggest scaling back and learning the basics first. Learning a new tool can take a bit of time and jumping into a large project right away can lead to frustration.

We suggest beginning with our getting started guide: [[Creating Your First FLIP Fluids Simulation|Creating-Your-First-FLIP-Fluids-Simulation]].

To learn what a setting does, start by creating a basic scene. Maybe just a ball of fluid dropping, or an inflow pouring into a cube. Read along with the documentation to get an idea of what the parameter does and try only adjusting a single parameter at a time to test how it works. Lowering the resolution to speed up simulation will help you test and compare different parameter values quickly.

In addition to learning through experimentation and documentation, you can check out our [[Video Tutorial Series and Learning Resources|Video-Learning-Series]] page.

### But there are so many domain settings! Which ones should I use?

The FLIP Fluids addon contains a lot of different settings to customize how the fluid looks and behaves. Many of the settings are for specific use cases and do not need to be changed for most scenarios and effects. The default values are set up so that they work well with a domain that is roughly the width of four Blender units or more. For many simulation setups, you'll not need to change very many settings outside the default values.

With all of these settings, the UI can be intimidating to a new user of the addon. For beginners, you may enable the _Beginner Friendly Mode_ in the addon preferences. This option will hide all but the most basic and commonly used settings.

### What settings need to be set before baking?

In general, all panels except the [[Display Panel|Domain-Display-Settings]] and [[Material Panel|Domain-Material-Settings]] need to be set before baking. The display and material panel all contain settings for viewport display and render setup which can be changed after baking a simulation. The exception is the [[Debug Panel|Domain-Debug-Settings]] which contains a mixture of simulation and display settings.

If you are unclear whether a setting must be set before baking, the top of the documentation for each panel will state which parameters must be set before baking.

## How large should I make my domain object?

Ideally, the domain should fit as tightly as possible around the fluid effect that you are trying to achieve. A tight fitting domain maximizes performance.

Why should I make my domain fit more tightly around the effect? The simulator makes calculations over the entire domain/grid volume. If there is a lot of empty space in the domain, this can lead to more calculations and longer simulation times.

A tighter fitting domain can also concentrate the grid resolution. A tighter fitting domain at the same resolution may have smaller voxels. This can help obstacles and other simulation objects show up better on the grid. This will also increase voxel coverage for fluid generating objects, leading to larger amounts of fluid particles and more fluid particles can help produce high quality motion and detail. 

**Related Topics:**
- See the **[[Simulation: Grid Info|Domain-Simulation-Settings#grid-info]]** topic which explains the simulation grid in detail.
- See the first topic in our **['10 Tips' article/video](https://blendermarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow)** to learn more about the simulation grid and how to visualize and debug the grid.
- For more tips on improving simulation performance, see this topic: **[[Scene Troubleshooting: Simulation baking is taking too long to compute!|Scene-Troubleshooting#simulation-baking-is-taking-too-long-to-compute]]**

### Tips on reducing domain size
- Is your fluid never going to reach the top of your domain? Reduce empty space by lowering the domain ceiling.
- Will splashes not reach the sides of your domain? Consider closing in the sides of your domain to reduce the empty space.
- Are you beginning your simulation by dropping fluid from a large height? If the motion of the fall is predictable, consider animating the fall instead and beginning the simulation right before the fluid hits the ground. You may be able to lower the ceiling if you take this route, and you will avoid having to calculate the simulation frames during the fall. Make sure to emit the fluid at a speed downwards as if it were falling.
- Are you simulating a deep ocean or pool of liquid? Think about whether you can get away with simulating a more shallow body of water. Will there be motion deep under the water that will affect the surface? Will you be able to see the bottom of the liquid in the render? If not, consider raising the domain floor and simulating a thinner layer of water. This will also reduce the amount of fluid that needs to be simulated which will speed up baking times.
- Do you need to resize your domain, but don't want to change the voxel size so that the simulation maintains a constant level of detail? Enable the [[Lock Voxel Size|Domain-Simulation-Settings#domain-resolution-settings]] before resizing your domain. When enabled, this option will automatically update the simulation resolution setting so that the voxel size is the same before and after resizing.
