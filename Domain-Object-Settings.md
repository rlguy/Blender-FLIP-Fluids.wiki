This page documents settings for the **FLIP Fluid Domain** object. The simulation domain is the volume where the fluid will be simulated. Fluid cannot exist outside of the domain object. The domain object contains a large number of settings to control the fluid simulation.

Need help with how to create a FLIP Fluid Domain? Take a look at our getting started guide: [[Creating Your First FLIP Fluids Simulation|Creating-Your-First-FLIP-Fluids-Simulation]].

- [Domain Object Requirements](#domain-object-requirements)
- [Domain Settings Panels](#domain-settings-panels)
- [Simulation Meshes](#simulation-meshes)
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
* To export an animated simulation for archiving simulations, for exporting to other software, or for sending to a render farm, use Blender's Alembic exporter. See [[Alembic Export Support|Alembic-Export-Support]].

## Geometry Nodes Modifiers

The fluid surface, whitewater, and fluid particle simulation meshes are initialized with geometry node modifiers that can be used to customize the display and render of the simulation. These modifiers can be found in the Modifier Properties panel (wrench icon) are prefixed with the name _FF\_GeometryNodes_.

<img width="1656" height="675" alt="image" src="https://github.com/user-attachments/assets/1f9f598d-8d05-4a4e-b74c-e5a7b6183a6b" />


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
