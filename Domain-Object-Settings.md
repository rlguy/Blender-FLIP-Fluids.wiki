This page documents settings for the domain object.

Panels
---

<table>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Simulation-Settings">Simulation Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Adjust the domain resolution and frame rate, and begin running a fluid simulation.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Cache-Settings">Cache Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Set and manage the simulation cache directory.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Display-Settings">Display Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Adjust how the fluid and whitewater will be displayed in the viewport and during a render.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Surface-Settings">Surface Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Configure mesh generation settings for the fluid surface.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Whitewater-Settings">Whitewater Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Enable and configure the whitewater solver.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-World-Settings">World Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Adjust world size, gravity, and viscosity settings.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Preset-Settings">Preset Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Apply presets and create your own with the preset manager.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Material-Settings">Material Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Apply Blender materials to the fluid surface and whitewater particles</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Advanced-Settings">Advanced Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Configure frame substeps, stability, multithreading,
 GPU, performance, and optimization settings.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Debug-Settings">Debug Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>Tools for debugging the domain grid, fluid particles, and solid obstacles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Stats-Settings">Stats Settings</a></sub></b></td>
    <td align="left"  width="600px"><sub>View simulation, timing, and mesh statistics.</sub></td>
  </tr>
</table>

Cache Meshes
---

The fluid surface and whitewater meshes are loaded into Blender from the simulation cache and are stored into following child objects of the domain:

<table>
  <tr>
    <td align="right" width="200"><b><sub>fluid_surface</sub></b></td>
    <td align="left"  width="600px"><sub>Triangle meshes representing the fluid surface will be stored in this object.</sub></td>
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
</table>

### Notes:
* The _whitewater_foam_, _whitewater_bubble_, and _whitewater_spray_ objects will only be present if the whitewater simulation feature is enabled. See [[Domain Whitewater Settings|Domain-Whitewater-Settings]]
* To keep a persistent copy of a loaded frame mesh in your .blend file, you may simply copy and paste (CTRL+C, CTRL+V) the loaded mesh to create a separate Blender object. This can be useful for still rendering and for editing a single mesh that won't be reloaded from the simulation cache.
* Try to avoid applying location/scale transformations to the domain (_CTRL+A_). Applying location and scale transformations may cause the cache meshes to be loaded at an incorrect scale or location in the scene. If your cache meshes are loading at an incorrect scale/location, you may correct this by applying transformations (_CTRL+A_) to the cache mesh objects. Alternatively, you may delete the cache mesh objects and they will regenerate correctly when the frame is reloaded.