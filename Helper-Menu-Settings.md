- [FLIP Fluids Sidebar Helper Menu](#flip-fluids-sidebar-helper-menu)
  * [How can I find the Blender Sidebar?](#how-can-i-find-the-blender-sidebar)
- [Helper Menu Operators and Settings](#helper-menu-operators-and-settings)
  * [Bake Simulation](#bake-simulation)
    + [Render Output Operators](#render-output-operators)
  * [Prepare Geometry Tools](#prepare-geometry-tools)
  * [Add/Remove Objects](#add-remove-objects)
    + [Create Domain Operator (Additional Notes)](#create-domain-operator--additional-notes)
    + [Object Display](#object-display)
  * [Select Objects](#select-objects)
  * [Organize Outliner](#organize-outliner)
  * [Command Line Tools](#command-line-tools)
    + [Why render from the command line?](#why-render-from-the-command-line)
    + [Command Line Bake](#command-line-bake)
    + [Command Line Animation Render](#command-line-animation-render)
    + [Command Line Frame Render](#command-line-frame-render)
    + [Command Line Alembic Export](#command-line-alembic-export)
      - [Command Line Alembic Export Additional Notes](#command-line-alembic-export-additional-notes)
    + [Command Line Tools Additional Notes](#command-line-tools-additional-notes)
      - [Linux Support](#linux-support)
  * [Geometry Node Tools (Initialize Motion Blur)](#geometry-node-tools)
  * [Measure Object Speed Tool](#measure-object-speed-tool)
  * [Beginner Tips](#beginner-tips)
  * [Disable Addon](#disable-addon)
  * [Compositing Tools](#compositing-tools)
  * [Viewport Display Operators](#viewport-display-operators)
    + [Simulation Visibility](#simulation-visibility)
    + [Load Frame](#load-frame)
  * [Simulation Playback](#simulation-playback)
    + [Override Frame Settings](#override-frame-settings)
    + [Hold Frame Settings](#hold-frame-settings)
    + [Playback Offset Settings](#playback-offset-settings)
  * [Technical Support Tools](#technical-support-tools)

---

# FLIP Fluids Sidebar Helper Menu

The FLIP Fluids Sidebar Helper Menu contains helpful operators and settings to enhance your workflow. The Helper Menu can be found in the **FLIP Fluids** tab within Blender's sidebar area.

![flip_fluids_sidebar](https://user-images.githubusercontent.com/4285191/188996330-8ccfb629-90d4-4311-9a69-14251e3f7c50.jpg)

## How can I find the Blender Sidebar?

The Blender Sidebar area is part of the 3D viewport. Expand the sidebar area with the hotkey **N** or click this small arrow icon in the upper right corner of the viewport:

![expand_sidebar_icon](https://user-images.githubusercontent.com/4285191/188991338-53581e4e-2906-429a-b5af-cb68a1f5e131.jpg)

# Helper Menu Operators and Settings

This section will detail the operators and settings of the FLIP Fluids Helper Menu.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/ca8e0287-5131-4af8-8680-51ef03a04ab3)

- [Bake Simulation](#bake-simulation)
- [Add/Remove Objects](#addremove-objects)
- [Select Objects](#select-objects)
- [Organize Outliner](#organize-outliner)
- [Command Line Tools](#command-line-tools) <- _(Highly Recommended!)_
- [Measure Object Speed Tool](#measure-object-speed-tool)
- [Geometry Node Tools (Initialize Motion Blur)](#geometry-node-tools)
- [Beginner Tips](#beginner-tips)
- [Disable Addon](#disable-addon)
- [Viewport Display Operators](#viewport-display-operators)
- [Simulation Playback](#simulation-playback)
- [Technical Support Tools](#technical-support-tools)

## Bake Simulation

The bake simulation operators (Start, resume, and reset simulation) are a copy of the bake operators and resolution setting found in the [[Domain Simulation panel|Domain-Simulation-Settings]], multithreading settings found in the [[Domain Advanced Settings panel|Domain-Advanced-Settings#multithreading-settings]], cache directory location and operators found in the [[Domain Cache panel|Domain-Cache-Settings#current-cache-directory]], and the render output location. This section of the Helper Menu is handy if you want to control your simulation baking without having the domain object selected!

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/5aa52080-a16e-4a6c-ace7-20081cdaccd8)

### Cache and Render Output Operators

<table>
  <tr>
    <td align="right" width="200"><b><sub>Set Relative to Blend</sub></b></td>
    <td align="left"  width="600px"><sub>Set the render output directory relative to the Blend file to a location named <i><b>render_[blendfilename]</b></i>. This render output folder will be located in the same directory as your saved Blend file.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Set Prefix as Filename</sub></b></td>
    <td align="left"  width="600px"><sub>Set the prefix name of the image sequence files match the Blend filename with a trailing underscore. For example, if your Blend file is named <i><b>my_first_simulation.blend</b></i> and is set to render PNG images, the sequence will be output as <i>my_first_simulation_0001.png</i>, <i>my_first_simulation_0002.png</i>, <i>my_first_simulation_0003.png</i>, <i>...</i></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Cache and Render Output Decrease/Increase version</sub></b></td>
    <td align="left"  width="600px"><sub>Increase or decrease the version suffix to both the cache directory and render output directory. These operators are equivalent to using the -/+ operators on both of the cache and render output directories. Note: these operators will not rename an existing cache or render output directory.</sub></td>
  </tr>
<table>

## Prepare Geometry Tools

This section contains an operator to help automate the process of preparing a collection of complex geometry for use in simulation, such as collections from [Blender Kit](https://www.youtube.com/redirect?event=video_description&redir_token=QUFFLUhqa0FueFpUZkowLWhreEpLSUtUSmFsUlZiZ3YwZ3xBQ3Jtc0ttWmxLVWJ1ZFpkNWpzRjVOMHZ1bnJaYTJlOEtFSUlGZjFhUHNaV1JodlpaVjVpTU16X2ZfN19LcTdUblBiSS1mWVdhclNEUnA4NXRXZi0tcFdQWFBOOHh6aldULVNKZVhmeVJGSVlXV1Zab0JoQ203bw&q=https%3A%2F%2Fwww.blenderkit.com%2Fr%2Fblenderphysics&v=6o4UI7Km-rg) for example. The **FLIP Fluids Remesh Collection** operator optionally converts all objects in a collection to the Blender Mesh type object, applies object modifiers, joins the objects into a single mesh, and finally adds a [Remesh Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/remesh.html) to generate a single manifold mesh.

Learn how to effectively use this feature in our [Mastering Geometry Import episode (Timestamp 10:36)](https://youtu.be/6o4UI7Km-rg?t=636).

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/50c20026-294c-4ef3-b76c-662955817126)

**FLIP Fluids Remesh Collection operator options:**

<table>
  <tr>
    <td align="right" width="200"><b><sub>Convert Objects to Mesh</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically convert non-mesh type objects in the active collection to a mesh type if applicable. If an object cannot be convert to a mesh (empties, armatures, etc.), the object will be skipped from the remeshing process. If disabled, non-mesh type objects will need to be manually converted to a mesh or excluded from the viewport (disable outliner monitor icon) before proceeding with the remesh process.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Apply Object Modifiers</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically apply modifiers to objects in the active collection. If disabled, objects with modifiers will need to have their modifiers applied manually or excluded from the viewport (disable outliner monitor icon) before proceeding with the remesh process. Important Note: Modifiers may not be applied in the intended order and objects with complex modifier dependencies may need to be applied manually for accuracy.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Skip Hidden Render Objects</sub></b></td>
    <td align="left"  width="600px"><sub>Skip remeshing objects in the active collection that are hidden from the render (outliner camera icon).</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Active collection (info)</sub></b></td>
    <td align="left"  width="600px"><sub>This UI section will display the name of the actively selected collection in the outliner.</sub></td>
  </tr>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>FLIP Fluids Remesh Collection (operator)</sub></b></td>
    <td align="left"  width="600px"><sub>Running this operator will combine object geometry within a collection and remesh into a single manifold object for use in the simulator. Optionally convert non-mesh objects to mesh, apply modifier, and skip object hidden from the render. Saving is recommended before using this operator - this process may take some time to compute depending on the complexity or amount of the input geometry.</sub></td>
  </tr>
</table>

**FLIP Fluids Remesh Collection note and tips:**

- Saving is recommended before using this operator. Depending on the complexity of the input geometry and amount of geometry, converting the meshes, applying modifier, and remeshing may take some time and cause Blender to hang.
- To refine the detail of the remeshed object, the _Voxel Size_ on the object [Remesh Modifier](https://docs.blender.org/manual/en/latest/modeling/modifiers/generate/remesh.html) can be lowered to increase the detail and polycount. Note that lowering the voxel size by too small of a number may result in long processing times.\
   ![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/7778454f-858c-4fcf-a857-b5ec28b9dc34)
- Not all types of geometry inputs may be suitable for using in this remeshing operator. Depending on the situation, the only solution may be to remodel the object manually.
    - Modifiers will be applied to each object before joining which creates a single mesh. If modifiers are required for the animation of the object, this operator will not capture this type of animation.
    - If the collection contains objects that have deformable animation, such as a character animation with an armature, this operator may not capture this type of animation accurately.
    - If the collection contains a large amount of planar geometry, such as a tree with many leaves, the Remesh Modifier may not be able to process the geometry in a reasonable amount of time or may run out of system resources.
- Related topics:
    - [[Obstacle Object Requirements|Obstacle-Object-Settings]]
    - [[Manifold Meshes|Manifold-Meshes]] - Information about correct manifold geometry, how to analyze and detect geometry issues, and how to debug and visualize issues with objects.
    - [Complete Guide Episode 5: Mastering Imported Geometry](https://youtu.be/6o4UI7Km-rg) - All about working with geometry in the FLIP Fluids addon.

## Add/Remove Objects

This set of operators will help you create a domain object or add all selected objects as a FLIP Fluid simulation type. If you have many objects that you want to set as a FLIP Fluid object type, use these operators so that you will not have to set each object one by one.

![image](https://user-images.githubusercontent.com/4285191/203870642-5b61fd17-1864-4a8b-8696-fad21c8bfb52.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Create Domain</sub></b></td>
    <td align="left"  width="600px"><sub>Generate a domain object depending on the context of what objects are selected and what type of objects you have in your scene. See additional notes below for more information on how the domain will be created.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Obstacle</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as an Obstacle type object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as Fluid type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Inflow</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as Inflow type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Outflow</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as Outflow type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Force</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as Force type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Remove</sub></b></td>
    <td align="left"  width="600px"><sub>Remove all selected objects from the FLIP Fluids simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Delete Domain</sub></b></td>
    <td align="left"  width="600px"><sub>Delete selected domain objects and remove simulation meshes. This operator will not delete the cache directory. This operator is recommended for deleting domains as deleting within the viewport may leave behind stray child objects such as simulation meshes.</sub></td>
  </tr>
 </table>

### Create Domain Operator (Additional Notes)

The '_smart_' **Create Domain** operator will generate a domain object depending on the context of what objects are selected and what type of objects are in your scene. Here are the specific details for how this operator will generate your domain:

- **When no objects are selected:**
    - If there are FLIP Fluid objects in your scene, a new domain object will be created to contain all of these objects
    - If there are no FLIP Fluid objects in your scene, a new empty domain will be created
- **When one object is selected:**
    - If the object is already set as a FLIP Fluid object type, a new domain object will be created to contain this object
    - If the selected object is not set as a FLIP Fluid object, and this object is a valid domain shape (Cube/Rectangle, aligned to X/Y/Z axis), this object will be converted into a domain object
    - If the selected object is not a valid domain shape, this object will be converted into an [[Inverse Obstacle|Obstacle-Inverse-Workflow]] in wireframe mode and a new domain will be created to contain this object
- **When multiple objects are selected**:
    - A new domain will be created to contain all selected objects
- **More Notes:**
    - This operator will only be available if there is no domain object set in the .blend file
    - When objects are selected, this operator will only consider objects that possible to use as a simulation object (Mesh, Empty, or Curve type objects). A camera or light source type object would not be considered a valid simulation type object and would be ignored, for example.
    - Helpful feature: If there are FLIP Fluid objects present in your scene that are too small to show up on the simulation grid ([[See this topic|Scene-Troubleshooting#small-inflow-not-emitting-fluid-low-resolution-simulation]]), the domain resolution will be automatically increased so that the smallest object will have enough grid coverage.
        - This is just a simple method that uses the object's bounding box and works best on basic geometry (ex: icospheres, cubes). This feature may not work as well for more complex geometry and is unable to detect thin-walled objects in many cases.

### Object Display

Use these operators to quickly toggle between _solid_ or _wireframe_ viewport display for an object.

**Example usage:** FLIP Fluid Obstacle objects are displayed in solid mode by default, but if your object is set as a fluid container using an [[Inverse Obstacle|Obstacle-Inverse-Workflow]], you might want to see the fluid inside of this object. Simply click the _Wireframe_ operator to quickly toggle the object's viewport display to wireframe mode!

<table>
  <tr>
    <td align="right" width="200"><b><sub>Solid</sub></b></td>
    <td align="left"  width="600px"><sub>Set the viewport display of all selected objects to solid mode.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Wireframe</sub></b></td>
    <td align="left"  width="600px"><sub>Set the viewport display of all selected objects to wireframe mode.</sub></td>
  </tr>
 </table>

 <table>
  <tr>
    <td align="right" width="200"><b><sub>Show Render</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the render visibility display of all selected objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Hide Render</sub></b></td>
    <td align="left"  width="600px"><sub>Disable the render visibility display of all selected objects.</sub></td>
  </tr>
 </table>

## Select Objects

Use these operators to quickly select FLIP Fluid simulation objects or simulation mesh objects. If you have a large simulation or a heavy scene, the viewport can become laggy and responsiveness of selecting objects in your scene can suffer. These operators will select these common objects faster than selecting by hand in the viewport. Being able to select the simulation meshes quickly will be helpful for setting materials, for example.

![select_objects](https://user-images.githubusercontent.com/4285191/188993791-d6b950a3-c6c4-444b-8af9-c7027e36d263.jpg)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Domain</sub></b></td>
    <td align="left"  width="600px"><sub>Select the simulation Domain object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Obstacle</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Obstacle type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Fluid type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Inflows</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Inflow type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Outflows</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Outflow type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Forces</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Force Field type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Surface</sub></b></td>
    <td align="left"  width="600px"><sub>Select the fluid surface mesh (fluid_surface).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Foam</sub></b></td>
    <td align="left"  width="600px"><sub>Select the simulation foam mesh (whitewater_foam).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble</sub></b></td>
    <td align="left"  width="600px"><sub>Select the simulation bubble mesh (whitewater_bubble).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray</sub></b></td>
    <td align="left"  width="600px"><sub>Select the simulation spray mesh (whitewater_spray).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust</sub></b></td>
    <td align="left"  width="600px"><sub>Select the simulation dust mesh (whitewater_dust).</sub></td>
  </tr>
 </table>

## Organize Outliner

Use these operators to quickly organize your FLIP Fluid objects and simulation meshes into separate collections (or unlink objects from these collections back into a flat list).

![organize_outliner](https://user-images.githubusercontent.com/4285191/188993938-e2aa2a4f-a9b6-4dcd-ae60-85d83aa45e2a.jpg)

<table>
  <tr>
    <td align="right" width="200"><b><sub>FLIP Objects to Collections</sub></b></td>
    <td align="left"  width="600px"><sub>Organize all FLIP Fluid simulation objects into separate collections based on the object type.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Unlink FLIP Object Collections</sub></b></td>
    <td align="left"  width="600px"><sub>Unlink all FLIP Fluid simulation objects from their organized collections and place into a flat list within the default FLIPFluid collection. This operator will not delete any objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>FLIP Meshes to Collections</sub></b></td>
    <td align="left"  width="600px"><sub>Organize each generated fluid surface and whitewater meshes into separate collections. Useful for quickly creating separate view and render layers for the simulation results.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Unlink FLIP Mesh Collections</sub></b></td>
    <td align="left"  width="600px"><sub>Unlink all fluid surface and whitewater meshes from their organized collections. This operator will not delete any objects.</sub></td>
  </tr>
 </table>

## Command Line Tools

These are our favorite tools! The most stable way to bake and render a simulation or scene in Blender is through the command line. Rendering through the command line prevents nearly all bugs and crashes related to rendering in Blender. Baking and rendering from the command line bypasses the need for Blender to load and manage the viewport and graphical interface. This reduces RAM usage and improves stability since potential conflicts with the interface are eliminated. Baking and rendering from the command line can also be faster! 

However, if you are not familiar with the command line, this can be intimidating or complicated. Our command line operators help automate the process of launching a simulation baking or rendering task as easy as possible. The command line rendering tool doesn't just apply for a FLIP Fluids simulation, you can use these operators in other scenes too!

**Related Documentation**
- [[Baking from the command line|Baking-from-the-Command-Line]]
- [[Rendering from the command line|Rendering-from-the-Command-Line]]

### Why render from the command line?

There can be render instabilities in Blender that may cause crashes, result in incorrect renders, or result in whitewater particles not rendering when rendering FLIP Fluids addon simulations. This is caused by a design issue in Blender where the viewport and render threads do not sync correctly and can cause a crash ([Issue T60094](https://developer.blender.org/T60094) and [Issue T88811](https://projects.blender.org/blender/blender/issues/88811)). This becomes more troublesome as amount of geometry increases. This issue is the reason why the viewport needs to be locked during render to improve stability. Rendering from the command line will bypass this design issue since the viewport is no longer needed.

Unfortunately this issue is outside of our control and will need to be fixed by the Blender developers. There is a [comment here](https://projects.blender.org/blender/blender-addons/issues/60094#issuecomment-39925) in the issue thread where a Blender developer mentions the design issues will need to be handled in regular development:

> **From Sergey:** _Currently it's as stable as we can make it. It is indeed true that interface is better be locked, otherwise render thread might cause conflicts with the viewport (due to python handlers possibly modifying data while it's being drawn by the viewport)._  
> _There are ways around it, but needs some design changes. Will be handled outside of the bug tracker as a regular development._

This issue can be highly dependent on the system. Some artists will experience this issue frequently while others may never experience this issue. Due to this issue, we highly recommend becoming familiar with the command line rendering tools.

---

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/88bd7db7-c73d-4f66-82ce-0cb616ebdc47)

### Command Line Bake

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/c4f26dd3-d854-4ffb-a56e-3f44e0395ece)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Launch Bake</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically launch a new command line window and start baking the simulation. You will need to save your .blend file before running this operator. Any unsaved changes will not take effect in the command line bake. After launching the baking task, you may close Blender and the bake will keep running. If you want to view your simulation progress, you can open your scene and scrub through the timeline as you normally would.<br>
<b><i>Notes:</i></b> Depending on system security settings, this automatic command line baking feature may be considered a security risk and may not start. If this is the case, see the documentation below on copying the baking command and starting the command line bake manually.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy Bake Command</sub></b></td>
    <td align="left"  width="600px"><sub>Click to copy the command line baking command to your system clipboard. After copying the command, you may paste this into your system's command line window to start the baking task. You will need to save your .blend file before running this command.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bake and Render</sub></b></td>
    <td align="left"  width="600px"><sub>Enable both baking and rendering in the command line process.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bake and Render Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to bake and render the simulation<br>
<b>Render After Bake</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Start a command line animation render after the command line bake process is completed. This option also offers a selection between a normal command line render or to launch a frame by frame batch file render.<br>
<b>Render During Bake</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Start command line rendering the simulation as frames are completed while baking. This mode will require more system memory. Tip: When starting or resuming the command line process, the render will begin from the first frame by default. If you want to skip already rendered frames, disable the <i>Blender Output Properties > Output > Overwrite</i> setting.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Render Instances</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum number of render instances to run simultaneously. This number is how many frames are allowed to be rendered at the same time. More render instances maximizes system resource usage if the simulation is running faster than the render, but will require more RAM and also GPU VRAM if rendering on the GPU. Only available in <i>Render After Bake</i> mode.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Continue render from last rendered frame</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, already rendered frames will not be overwritten and the render will begin after the last rendered frame and any already rendered frames will be skipped. If disabled, frames will be overwritten and rendering will begin from the first frame. Only available in <i>Render After Bake</i> mode.</sub></td>
  </tr>
</table>

### Command Line Animation Render

![image](https://user-images.githubusercontent.com/4285191/188994840-8a2008d1-c5f2-414c-9197-7b6878646261.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Launch Render</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically launch a new command line window and start rendering the scene. You will need to save your .blend file before running this operator. Any unsaved changes will not take effect in the command line render. After launching the render, you may close Blender and the render will keep running.<br>
<b><i>Notes:</i></b> Depending on system security settings, this automatic command line rendering feature may be considered a security risk and may not start. If this is the case, see the documentation below on copying the rendering command and starting the command line render manually.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy Render Command</sub></b></td>
    <td align="left"  width="600px"><sub>Click to copy the command line animation rendering command to your system clipboard. After copying the command, you may paste this into your system's command line window to start the rendering task. You will need to save your .blend file before running this command.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Generate Batch File (Windows OS only)</sub></b></td>
    <td align="left"  width="600px"><sub>Click to generate a Windows batch (.bat) file set up to render each frame one by one. The .bat file will be saved in the same directory as your .blend file and will be labeled in the form: <i>RENDER_[blend_filename].bat</i>.<br>
<b><i>Notes:</i></b> This operator will detect already rendered frames in the output directory and disregard these from the batch file. To re-render all frames, make sure to delete the rendered frames in the output directory.<br> 
<b><i>Notes:</i></b> Upon a render crash, the batch file will start up Blender again and begin rendering the next frame. In this way, you can minimize unrendered frames if your system is prone to render crashes.<br>
<b><i>Notes:</i></b> This operator can also be used outside of the FLIP Fluids addon to render a sequence of frames individually. There are some bugs in Blender which can cause an animation to be rendered incorrectly and a workaround to these issues is to render each frame one by one.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Launch Batch File Render (Windows OS only)</sub></b></td>
    <td align="left"  width="600px"><sub>(Play icon) Automatically launch the generated batch file. If no file has been generated yet, the <i>Generate Batch File</i> operator will be run before launching.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Open Output Folder (Windows OS only)</sub></b></td>
    <td align="left"  width="600px"><sub>(Folder icon) Open the render output folder in your Windows filebrowser.</sub></td>
  </tr>
</table>

### Command Line Frame Render

![image](https://user-images.githubusercontent.com/4285191/188994874-69cc2b5f-74c9-4a1f-b868-1f0a9cacd607.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Launch Frame Render</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically launch a new command line window and begin rendering a single frame. This operator will render the current timeline frame.<br>
    <i><b>Notes:</b></i> The .blend file should be saved before using this operator in order for render and simulation settings to take effect. However, it is not required to save the .blend file if you are only changing a frame in the timeline or if changing the <i>Open Image After Render</i> or <i>Close CMD Window After Render</i> options. 
        Depending on system security settings, this automatic command line rendering feature may be considered a security risk and may not start. If this is the case, see the documentation below on copying the rendering command and starting the command line render manually.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy Render Command</sub></b></td>
    <td align="left"  width="600px"><sub>Click to copy the command line single frame rendering command to your system clipboard. After copying the command, you may paste this into your system's command line window to start the rendering task. You will need to save your .blend file before running this command.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Open Image After Render</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, the command line script will automatically open the image using the default image program of your OS after the render is completed.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Close CMD Window After Render (Windows OS only)</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, the command line window will be automatically closed after the render is completed.</sub></td>
  </tr>
 </table>

### Command Line Alembic Export

The Alembic (.abc) format is designed for storing animated simulation data and is the best format to export a FLIP Fluids addon simulation. Exporting to Alembic can be useful for archiving simulation data or for submitting jobs to render farms that do not support the FLIP Fluids addon.

The Blender Alembic Exporter can suffer from instability and incorrect mesh export due to the same issue described in the above [Why render from the command line](#why-render-from-the-command-line) topic. Use the command line Alembic export tool to ensure a stable and correct export. This tool automatically sets up the simulation meshes for export and can also export the [[surface velocity|Domain-Attributes-and-Data-Settings#velocity-based-attributes]], [[whitewater velocity|Domain-Attributes-and-Data-Settings#whitewater-attributes]], and [[fluid particle velocity|Domain-Attributes-and-Data-Settings#fluid-particle-attributes]] attributes for motion blur rendering. This tool also adds optimizations that can speed up the export process compared to using the default Blender Alembic exporter.

Related topic: [[Alembic Export Support|Alembic-Export-Support]]

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/2d8da7c1-7456-4eb8-975c-4f9fc3fad00b)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Launch Alembic Export</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically launch a new command line window and start the Alembic export. You will need to save your .blend file before running this operator. Any unsaved changes will not take effect in the command line export. After launching the export task, you may close Blender and the exporter will keep running. The command line window will display info about the export and the progress of the export.<br>
<b><i>Notes:</i></b> Depending on system security settings, this automatic command line export feature may be considered a security risk and may not start. If this is the case, see the documentation below on copying the export command and starting the command line export manually.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy Alembic Export Command</sub></b></td>
    <td align="left"  width="600px"><sub>Click to copy the command line Alembic export command to your system clipboard. After copying the command, you may paste this into your system's command line window to start the export task. You will need to save your .blend file before running this command.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Mesh Export</sub></b></td>
    <td align="left"  width="600px"><sub>Select the fluid surface, fluid particles, and whitewater foam/bubble/spray/dust meshes that will be exported. If the surface, fluid particles, or whitewater features are disabled, any enabled meshes in this section will be ignored.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export Velocity</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to include velocity data in the Alembic export. This data will be available under the <i>velocity</i> attribute of the Alembic export and can be used for motion blur rendering. Velocity attributes for the surface and/or whitewater are required to be baked before export. Tip: to verify that the Alembic export contains a velocity attribute, this data can be viewed in the Blender Spreadsheet Editor after importing the Alembic file.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale value by which to enlarge or shrink the simulation meshes with respect to the world's origin.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Frame Range Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Frame range to use for Alembic export.<br>
<b>Timeline</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use the start and end frame range from the timeline.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a custom start and end frame range.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Alembic Output</sub></b></td>
    <td align="left"  width="600px"><sub>Set the output path for the Alembic file. Remember to save the Blend file before running the export operator for any changes to take effect.</sub></td>
  </tr>
</table>

#### Command Line Alembic Export Additional Notes

Exporting the simulation with velocity data requires the addon to be able to remove any geometry node motion blur setups and to be able to add its own Alembic velocity export geometry node setups. This tool will work best if you use the [[Initialize Motion Blur|Helper-Menu-Settings#geometry-node-tools]] tool to set up motion blur. If the motion blur set up is created manually or uses a custom node group, this tool is not guaranteed to work correctly and you may be required to manually remove the geometry node groups.

Blender's Alembic exporter can only export _Mesh_ type data for simulation meshes. If you have any custom geometry node groups that convert the meshes to another data type, such as Point Clouds or Volumes, you will be required to remove these node groups manually before using the export tool.

### Command Line Tools Additional Notes

#### Linux Support

On Linux, command line operators will launch a new terminal window and will start executing commands in the [Bash Unix Shell](https://www.gnu.org/software/bash/), which is a popular default shell among many Linux distributions. The [```gnome-terminal```](https://help.gnome.org/users/gnome-terminal/index.html.en_GB) command is required to launch the Bash shell. If either Bash or gnome-terminal is not available on the system path, command line operators will fallback to launching the [xterm](https://en.wikipedia.org/wiki/Xterm) terminal emulator. If there are no available tools to launch a new terminal window, you should use the _Copy Command to Clipboard_ operators and paste the commands manually in the terminal program of your choice.

The _Render Frame_ operator requires the [```xdg-open```](https://linux.die.net/man/1/xdg-open) command to open frame renders in the default image program. This command may not always function correctly depending on distribution or system configuration. If this operation fails, the frame will still be available to be opened manually.

#### Turbo Tools Addon Support

If an installation of the [Turbo Tools Addon by 3d illusions](https://blendermarket.com/products/turbo-tools-v3---turbo-render-turbo-comp-temporal-stabilizer) is detected, an additional menu for launching a command line animation or frame render will be displayed. These operators will launch a render using the Turbo Tools render operators rather than the default Blender render operators. For more information on Turbo Tools command line rendering and for more options, refer to their [documentation](https://blendermarket.com/products/turbo-tools-v3---turbo-render-turbo-comp-temporal-stabilizer/docs).

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/95d76cc7-1161-4598-be49-73e8e6164306)

## Geometry Node Tools

This section contains operations related to geometry nodes. These features require an installation of Blender 3.1 or later.

**Related Documentation**
- [[Domain Attributes Documentation|Domain-Attributes-and-Data-Settings]].
- For details on what this operator does and how to set up motion blur rendering manually, refer to the [[Basic Motion Blur example scene|Example-Scene-Descriptions#1_basic_motion_blurblend]].

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/f89eb0fa-4296-4dae-a940-36ddcb0e1edb)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Initialize Motion Blur</sub></b></td>
    <td align="left"  width="600px"><sub>This operator will automatically set up everything necessary for motion blur rendering. This operator checks that the render engine is set to Cycles, that Cycles  motion blur rendering is enabled, that necessary FLIP Fluids attributes are enabled, will initialize basic geometry node set ups on the fluid surface and whitewater, and will check that the simulation mesh objects have motion blur rendering enabled.<br>
    The operator will also display what changes were made to the .blend file in the Blender System Console window. On Windows, this window can be opened with <i>Window > Toggle System Console</i> or by running Blender from the terminal on MacOS/Linux.<br>
    This operator is best used before baking a simulation, as the attribute data may need to be baked.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Toggle Motion Blur Rendering ON/OFF</sub></b></td>
    <td align="left"  width="600px"><sub>Toggle Motion blur rendering for the simulation meshes on or off. This operator will enable or disable the simulation mesh object and geometry node settings for motion blur rendering.</sub></td>
  </tr>
</table>

## Measure Object Speed Tool

The _Measure Object Speed_ tool can be used to measure the speed of the active selected object within the simulation at the current frame. Ensuring a realistic movement speed for an object can be important for realism and predictable results for your effect. The measured speed of an object depends on the object animation, simulation world scale, simulation time scale, and the simulation frame rate.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/27f181d3-48bc-4ef7-a07d-b2c0e4cc25bf)

**Notes and Info**

- The _Measure Object Speed_ operator will measure the actively selected object at the current frame. Using this operator on an object with complex geometry or a high polycount may cause Blender to pause momentarily during computation. If you are unsure how long this process will take, save your Blend file just in case.
- This operator is limited to Mesh, Empty, or Curve type Blender objects.
- Speed measurements:
    - Center speed: The speed that the center of the object is moving.
    - Min Vertex speed: The lowest measured speed of all object vertices.
    - Max Vertex speed: The highest measured speed of all object vertices.
- Speed measurements can be displayed in metric units (meters per second, kilometers per hour) or in imperial units (feet per second, miles per hour).
- An information header will display the last measured object name, frame, number of vertices processed, and time to compute the measurement in milliseconds.
- An information footer will display the current simulation values that are used when calculating speed: world scale, time scale, and frame rate. When changing these settings, the displayed speed measurements will be automatically updated.
- Enabling the _Update on frame change_ option will automatically re-measure the actively selected object speed after changing the timeline frame. Not recommended to leave this option enabled when not in use as this could slow down blender when measuring complex or high polycount geometry.
- FLIP objects are not required to have their _Export Animated Mesh_ option enabled for accurate speed measurement.
- This tool does not require a FLIP Fluids Domain object to be present in the scene and can be used as a general purpose speed measurement tool. If there is no domain, the world/time scale will be set to 1.0 and the frame rate will match the scene frame rate.

**Related Topics**

- [[The importance of scale|Domain-World-Settings#the-importance-of-scale]]
- [[Domain > Simulation > Frame Rate and Time Settings|Domain-Simulation-Settings#frame-rate-and-time-settings]]

## Beginner Tips

This section contains options and links that are helpful to beginners (and experienced users too!). Refer to the [[Preferences: UI Options|Preferences-Menu-Settings#ui-options]] topic for documentation on these options.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/de9224f2-f8ac-4c11-a771-dbf2d1adb578)

- [[Video Learning Series|Video-Learning-Series]]
- [[Documentation and Wiki|home]]
- [[Recommended Topics|home#the-most-important-documentation-topics]]
- [[Frequently Asked Questions|Frequently-Asked-Questions]]
- [[Scene Troubleshooting|Scene-Troubleshooting]]

## Disable Addon

The FLIP Fluids addon is continuously running scripts in order to manage all of the functionality of the addon. These scripts can add overhead and can slow down the Blend file, especially if there are many objects contained in the file. Use the _Disable FLIP Fluids in Blend File_ operator to temporarily disable the addon to speed up the Blend file when you are not actively using the addon.

While the addon is disabled, all functionality will be disabled. To continue using the addon, simply re-enable the addon using _Enable FLIP Fluids in Blend File_ operator displayed in the FLIP Fluids sidebar or the Physics Properties panel.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/d4c861d2-0530-476c-8bab-3334375abb25)

## Compositing Tools

The Compositing Tools feature set is located in this section. Documentation and video productions for this feature are in progress.

Placeholder documentation: [[Compositing Tools|Compositing-Tools]]

## Viewport Display Operators

These operators help you quickly control how the simulation results are displayed in viewport.

![image](https://user-images.githubusercontent.com/4285191/188995496-e2dc39db-4fc3-44f1-b51b-d844824e37b0.png)

For the surface and whitewater display settings, refer to the FLIP Fluid Display panel [[Surface Viewport Display Mode|Domain-Display-Settings#surface-display-settings]] and [[Whitewater Viewport Display Mode|Domain-Display-Settings#whitewater-display-settings]]

### Simulation Visibility

<table>
  <tr>
    <td align="right" width="200"><b><sub>Show In Viewport</sub></b></td>
    <td align="left"  width="600px"><sub>Display the simulation in the viewport. Disable to speed up playback while working on other areas of your scene.</sub></td>
  </tr>
</table>

### Load Frame

<table>
  <tr>
    <td align="right" width="200"><b><sub>Reload Frame</sub></b></td>
    <td align="left"  width="600px"><sub>Reload the current frame in the timeline.<br>
        <b><i>Notes:</i></b> If you have changed any display settings, you will need to click this operator (or set the timeline frame) to reload the frame and refresh the simulation results. Simulation results are not automatically refreshed as this can be an expensive operation to reload all of the simulation meshes.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Load Last Frame</sub></b></td>
    <td align="left"  width="600px"><sub>Load the most recently simulated frame into the viewport.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Auto-Load Baked Frames</sub></b></td>
    <td align="left"  width="600px"><sub>Enable this option to automatically load newly baked frames as they finish simulating. We like enabling this option to see how the simulation is running while we're away from the computer.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Sync With CMD Bake</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically load frames as they finish baking when running a command line bake. Note: this feature may decrease Blender performance and responsiveness when a CMD bake is not running. If this is an issue, it is recommended to disable this option when a CMD bake is not running.</sub></td>
  </tr>
</table>

## Simulation Playback

Controls how the simulation animation is played back in the viewport or render.

![image](https://user-images.githubusercontent.com/4285191/188995934-29c89563-8a09-43ce-9417-bdf3e6a67502.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Playback Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to playback the simulation animation.<br>
<b>Timeline</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use the current timeline frame for the simulation playback.<br>
<b>Override Frame</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a custom frame for simulation playback instead of the current timeline frame. <b><i>TIP:</i></b> The overridden frame value can be keyframed for complex control over animation playback.<br>
<b>Hold Frame</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Hold a single frame in place, regardless of timeline position.<br></sub></td>
  </tr>
</table>

### Override Frame Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Override Frame Number</sub></b></td>
    <td align="left"  width="600px"><sub>The custom frame number to override. If this value is not a whole number, the frame to be loaded will be rounded down. This option is only available if <b><i>Override Frame</i></b> is selected. <b><i>TIP:</i></b> The overridden frame value can be keyframed for complex control over animation playback.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Make Keyframes Linear (operator)</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically set the <i>Override Frame</i> interpolation mode to <i>Linear</i>. This operator is only applicable if the <i>Override Frame</i> value is keyframe animated. This option is only available if <b><i>Override Frame</i></b> is selected. <b><i>TIP:</i></b> The interpolation mode can also be adjusted in the Blender Graph Editor when selecting the domain object.</sub></td>
  </tr>
</table>

### Hold Frame Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Hold Frame Number</sub></b></td>
    <td align="left"  width="600px"><sub>The timeline frame to be held in place. This option is only available if <b><i>Hold Frame</i></b> is selected.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Delete Other Cache Files (operator)</sub></b></td>
    <td align="left"  width="600px"><sub>Delete all cache files except the held frame. This option is only available if <b><i>Hold Frame</i></b> is selected.</sub></td>
  </tr>
</table>

### Playback Offset Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Frame Offset</sub></b></td>
    <td align="left"  width="600px"><sub>Frame offset for simulation playback. For example, setting this value to -10 will shift the simulation playback backwards in the timeline by 10 frames. Setting this value to +10 will shift the simulation playback forwards in the timeline by 10 frames.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Current Simulation Frame (info)</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the current simulation frame with the <i>Playback Mode</i> and <i>Frame Offset</i> applied.</sub></td>
  </tr>
</table>

## Technical Support Tools

These are features used by the developers to assist in technical support requests but may also be useful to you during issue troubleshooting. Requires the [[Preferences > Enable Technical Support Tools|Preferences-Menu-Settings#technical-support-tools]] option to be enabled.

Notes:
 
- These features may not be as robust as other operators in the sidebar menu and may fail if in an incorrect context. It is recommended to use these operators in the viewport Object Mode.
- Some operators will print to the Blender System Console Window. This window can be opened on Windows in Blender with **Window > Toggle System Console** or on MacOS/Linux but running Blender from a terminal.

![image](https://user-images.githubusercontent.com/4285191/203869463-48db4dc8-3c12-4f00-ba66-ae83f89d9140.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Print System & Blend Info</sub></b></td>
    <td align="left"  width="600px"><sub>Print information embedded in the Blend file about the artist's system hardware, Blender installation setup, and simulation setup to the Blender System Console.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Standardize Blend File</sub></b></td>
    <td align="left"  width="600px"><sub>Standardizes settings within a Blend file for improved compatibility and consistency when sharing Blend files. Sets the cache/render output to a relative path location based on the Blend file name, Enable simulation visibility within the viewport, and sets the surface/whitewater visibility to final.</sub></td>
</tr>
<tr>
    <td align="right" width="200"><b><sub>Display Overlay Stats</sub></b></td>
    <td align="left"  width="600px"><sub>Enable viewport overlays and display the stats overlay (number of objects, geometry counts). Used to get a rough idea for how much geometry there is in a scene.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Select All Simulation Objects</sub></b></td>
    <td align="left"  width="600px"><sub>Selects all objects related to the simulation. These are FLIP objects, fluid/inflow targets, domain meshing volume object, and simulation meshes.<br> <b>Notes:</b> This may not select all objects related to the simulation as some objects may have dependencies that cannot be easily detected such as parented relations or objects that affect modifiers. This will also not select objects hidden from the viewport as these are unselectable.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Print Hidden Simulation Objects</sub></b></td>
    <td align="left"  width="600px"><sub>Prints a list of simulation objects hidden in the viewport to the system console.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Show and Select Hidden Simulation Objects</sub></b></td>
    <td align="left"  width="600px"><sub>Enables all simulation objects to display in the viewport and select these objects. A common mistake is setting a FLIP object as hidden and forgetting about this object that would still affect the simulation.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Print Inverse Obstacles</sub></b></td>
    <td align="left"  width="600px"><sub>Print a list of <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Obstacle-Inverse-Workflow">inverse obstacles</a> to the system console.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Select Inverse Obstacles</sub></b></td>
    <td align="left"  width="600px"><sub>Select all inverse obstacles. Similar to other selection operators, this will not select hidden objects. A common mistake is setting an inverse obstacle when it is not needed and forgetting about this obstacle, which can cause unexpected results in the simulation.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Invert Selection</sub></b></td>
    <td align="left"  width="600px"><sub>Select all objects that are not currently selected. Can be useful after using _Select Simulation Objects_ operator to get all objects that are not related to the simulation and begin deleting these objects to unclutter the scene for a minimal troubleshooting Blend file. Similar to other selection operators, this selection may not be accurate due to unevaluated dependencies.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Increment Version and Save Blend File</sub></b></td>
    <td align="left"  width="600px"><sub>Quickly increase the file number version in the filename and saves without opening a window dialog. Useful to use often when removing objects when creating a minimal Blend file that reproduces an issue.</sub></td>
  </tr>
</table>