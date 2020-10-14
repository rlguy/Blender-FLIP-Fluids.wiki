The FLIP Fluids Helper Menu contains helpful operators and settings to enhance your workflow. The Helper Menu can be found in the FLIP Fluids tab within Blender's toolshelf area.

### How can I find the Blender Toolshelf?

The Blender Toolshelf area is part of the 3D viewport.

- **Blender 2.8+**: Expand the toolshelf area with the hotkey **N**. The toolshelf menus and tabs will be found on the right side of the viewport.
- **Blender 2.79**: Expand the toolshelf area with the hotkey **T**. The toolshelf menus and tabs will be found on the left side of the viewport.

## Helper Menu Operators and Settings

This section will detail the operators and settings of the FLIP Fluids Helper Menu.

### Bake Simulation

The bake simulation operators (Start, resume, and reset simulation) are a copy of the bake operators found in the [[Domain Simulation panel|Domain-Simulation-Settings]]. This section of the Helper Menu is handy if you want to control your simulation baking without having the domain object selected!

### Add/Remove Objects

This set of operators will help you create a domain object or add all selected objects as a FLIP Fluid simulation type. If you have many objects that you want to set as a FLIP Fluid object type, use these operators so that you will not have to set each object one by one.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Create Domain</sub></b></td>
    <td align="left"  width="600px"><sub>Generate a domain object depending on the context of what objects are selected and what type of objects you have in your scene. See additional notes bellow for more information on how the domain will be created.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Obstacle</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as an Obstacle type object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as a Fluid type object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Inflow</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as an Inflow type object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Outflow</sub></b></td>
    <td align="left"  width="600px"><sub>Add all selected objects as an Outflow type object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Remove</sub></b></td>
    <td align="left"  width="600px"><sub>Remove all selected objects from the FLIP Fluids simulation.</sub></td>
  </tr>
 </table>

#### Create Domain Operator (Additional Notes)

This operator is currently experimental and only available in the [[Force Field Experimental Builds Package|Force-Field-Experimental-Builds]].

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

**Example usage:** FLIP Fluid Obstacle objects are displayed in solid mode by default, but if your object is set as an [Inverse Obstacle|Obstacle-Inverse-Workflow], you might want to see inside of this object. Simply click the _Wireframe_ operator to quickly toggle the object's viewport display to wireframe mode!

<table>
  <tr>
    <td align="right" width="200"><b><sub>Solid</sub></b></td>
    <td align="left"  width="600px"><sub>Set the viewport display of all selected object to solid mode.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid</sub></b></td>
    <td align="left"  width="600px"><sub>Set the viewport display of all selected object to wireframe mode.</sub></td>
  </tr>
 </table>

### Organize Outliner

These operators are currently experimental and only available in the [[Force Field Experimental Builds Package|Force-Field-Experimental-Builds]].

Use these operators to quickly organize your FLIP Fluid objects and simulation meshes into separate collections (or unlink objects from these collections back into a flat list).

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

### Quick Select

Use these operators to quickly select FLIP Fluid simulation objects or simulation mesh objects. If you have a large simulation or a heavy scene, the viewport can become laggy and responsiveness of selecting objects in your scene can suffer. These operators will select these common objects faster than selecting by hand in the viewport. Being able to select the simulation meshes quickly will be helpful for setting materials, for example.

The operators marked as _Experimental_ are currently only available in the [[Force Field Experimental Builds Package|Force-Field-Experimental-Builds]].

<table>
  <tr>
    <td align="right" width="200"><b><sub>Domain</sub></b></td>
    <td align="left"  width="600px"><sub>Select the simulation Domain object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Obstacle (Experimental)</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Obstacle type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid (Experimental)</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Fluid type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Inflow (Experimental)</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Inflow type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Outflow (Experimental)</sub></b></td>
    <td align="left"  width="600px"><sub>Select all Outflow type objects.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Force (Experimental)</sub></b></td>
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

### Command Line Tools

These are my favorite tools! The most stable way to bake and render a simulation or scene in Blender is through the command line. Baking and rendering from the command line bypasses the need for Blender to load and manage the viewport and graphical interface. This reduces RAM usage and improves stability since potential conflicts with the interface are eliminated. Baking and rendering from the command line can also be faster! 

However, if you are not familiar with the command line, this can be intimidating or complicated. Our command line operators help automate the process of launching a simulation baking or rendering task as easy as possible. The command line rendering tool doesn't just apply for a FLIP Fluids simulation, you can use these operators in other scenes too!

<table>
  <tr>
    <td align="right" width="200"><b><sub>Lauch Bake (Windows OS only)</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically launch a new command line window and start baking the simulation. You will need to save your .blend file before running this operator. Any unsaved changes will not take effect in the command line bake. After launching the baking task, you may close Blender and the bake will keep running. If you want to view your simulation progress, you can open your scene and scrub through the timeline as you normally would.<br>
<b><i>Notes:</i></b> Depending on system security settings, this automatic command line baking feature may be considered a security risk and may not start. If this is the case, see the documentation below on copying the baking command and starting the command line bake manually.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy Bake Command</sub></b></td>
    <td align="left"  width="600px"><sub>Click to copy the command line baking command to your system clipboard. After copying the command, you may paste this into your system's command line window to start the baking task. You will need to save your .blend file before running this command. This feature is supported on Windows/MacOS/Linux.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Lauch Render (Windows OS only)</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically launch a new command line window and start rendering the scene. You will need to save your .blend file before running this operator. Any unsaved changes will not take effect in the command line render. After launching the render, you may close Blender and the render will keep running.<br>
<b><i>Notes:</i></b> Depending on system security settings, this automatic command line rendering feature may be considered a security risk and may not start. If this is the case, see the documentation below on copying the rendering command and starting the command line render manually.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy Render Command</sub></b></td>
    <td align="left"  width="600px"><sub>Click to copy the command line rendering command to your system clipboard. After copying the command, you may paste this into your system's command line window to start the rendering task. You will need to save your .blend file before running this command. This feature is supported on Windows/MacOS/Linux.</sub></td>
  </tr>
 </table>

#### Related Documentation:
- [[Baking from the command line|Baking-from-the-Command-Line]]
- [[Rendering from the command line|Rendering-from-the-Command-Line]]

### Render Tools

This operator helps ensure stable rendering. In order to render a FLIP Fluids simulation with correct results and without crashes in Blender 2.8+, it is a requirement that the Blender interface must be locked during render. This is due to a design flaw in Blender that the [developers will fix during regular development](https://developer.blender.org/T60094#773490).

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Stable Rendering</sub></b></td>
    <td align="left"  width="600px"><sub>Click to automatically lock the Blender interface during render <b><i>(Blender > Render > Lock Interface)</i></b>.<br>
        <b><i>Notes:</i></b> The lock interface option will automatically be enabled upon the creation of a FLIP Fluids Domain object.</sub></td>
  </tr>
 </table>

### Miscellaneous Tools

<table>
  <tr>
    <td align="right" width="200"><b><sub>Check for Updates</sub></b></td>
    <td align="left"  width="600px"><sub>Click to check for newer versions of the FLIP Fluids addon. If there is a newer version of the addon, a popup will display the release notes for the msot recent versions. Related Documentation:<br><a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Frequently-Asked-Questions#how-do-i-download-the-flip-fluids-addon-from-the-blender-market">How do I download the FLIP Fluids addon from the Blender Market?</a><br><a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Frequently-Asked-Questions#how-do-i-update-the-flip-fluids-addon-to-a-new-version">How do I update the FLIP Fluids addon to a new version?</a>
        </sub></td>
  </tr>
</table>

**Highly recommended for beginners:**

<table>
  <tr>
    <td align="right" width="200"><b><sub>Beginner Friendly Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Beginner Friendly Mode will show only the most important settings used in basic simulations and hide the more advanced settings. Enabling this mode will simplify the UI which will help you focus on the settings that matter the most while you learn.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Display Documentation Links in UI</sub></b></td>
    <td align="left"  width="600px"><sub>Display relevant documentation and troubleshooting links in the UI. Documentation links will open in your default web browser. Reading the documentation links will help you understand common fluid simulation concepts and help you master the addon!</sub></td>
  </tr>
</table>

### Viewport Display Operators

These operators help you control how the simulation results are displayed in viewport.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Display Final</sub></b></td>
    <td align="left"  width="600px"><sub>Click to display final mesh quality results in the viewport.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Display Preview</sub></b></td>
    <td align="left"  width="600px"><sub>Click to display preview mesh quality results in the viewport.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Display None</sub></b></td>
    <td align="left"  width="600px"><sub>Click to disable simulation results from loading into the viewport.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Reload Frame</sub></b></td>
    <td align="left"  width="600px"><sub>Reload the current frame in the timeline.<br>
        <b><i>Notes:</i></b> If you have changed any display settings, you will need to click this operator (or set the timeline frame) to reload the frame and refresh the simulation results. Simulation results are not automatically refreshed as this can be an expensive operation to reload all of the simulation meshes.</sub></td>
  </tr>
</table>

<table>
<tr>
    <td align="right" width="200"><b><sub>Load Last Frame</sub></b></td>
    <td align="left"  width="600px"><sub>Load the most recently simulated frame into the viewport.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Auto-Load Baked Frames</sub></b></td>
    <td align="left"  width="600px"><sub>Enable this option to automatically load newly baked frames as they finish simulating. I like enabling this option to see how the simulation is running while I'm sitting on my couch away from the computer.</sub></td>
  </tr>
</table>

### Simulation Playback

Controls how the simulation animation is played back int he viewport or render.

This menu currently experimental and only available in the [[Force Field Experimental Builds Package|Force-Field-Experimental-Builds]].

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

#### Override Frame Settings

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

#### Hold Frame Settings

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

#### Playback Offset Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Frame Offset</sub></b></td>
    <td align="left"  width="600px"><sub>Frame offset for simulation playback. For example, setting this value to -10 will shift the simulation playback backwards by 10 frames.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Current Simulation Frame (info)</sub></b></td>
    <td align="left"  width="600px"><sub>Displays the current simulation frame with the _Playback Mode_ and _Frame Offset_ applied.</sub></td>
  </tr>
</table>