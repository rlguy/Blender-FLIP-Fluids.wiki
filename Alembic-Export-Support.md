Exporting to the Alembic (.abc) cache can be useful for archiving simulation data or for submitting jobs to render farms that do not support the FLIP Fluids addon.

- [How to export to Alembic: Automatic Method](#how-to-export-to-alembic-automatic-method)
- [How to export to Alembic: Manual Method](#how-to-export-to-alembic-manual-method)
- [Important Notes and Known Issues](#important-notes-and-known-issues)
- [Alembic export for use in other software](#alembic-export-for-use-in-other-software)
- [Rendering Alembic Whitewater](#rendering-alembic-whitewater)
  * [Rendering Using Point Clouds](#rendering-using-point-clouds)
  * [Rendering Using Instancing](#rendering-using-instancing)

## How to export to Alembic: Automatic Method

Use the [[FLIP Fluids Sidebar > Command Line Alembic Export tool|Helper-Menu-Settings#command-line-alembic-export]] to automatically set up the Alembic export and to ensure a stable and correct export of the simulation.

This tool automatically sets up the simulation meshes for export and can also export the surface/whitewater velocity attributes for motion blur rendering. This tool also adds optimizations that can speed up the export process compared to using the default Blender Alembic exporter.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/c86675ab-f9ea-420e-b1c5-e86bd078f467)

## How to export to Alembic: Manual Method

_**Warning:** The Blender Alembic Exporter can suffer from instability and incorrect mesh export due to the [[same issue that can result in incorrect or unstable renders|Helper-Menu-Settings#why-render-from-the-command-line]]. We recommend using the automatic method in the above topic to ensure a stable and correct export._

The FLIP Fluids simulation meshes can be exported through the Blender topbar with **_Blender > File > Export > Alembic (.abc)_**.

![image](https://user-images.githubusercontent.com/4285191/211090411-1eaeafc1-0f4b-41a8-a053-85544d9b0f77.png)

**Tip:** Often you will only want the simulation surface or whitewater meshes exported and to ignore the other scene objects. This can be done by selecting the objects you want exported and enabling **Only Selected Objects** in the Alembic Export Settings.

![image](https://user-images.githubusercontent.com/4285191/211090303-85ea9bd7-250d-44b2-8455-c5717d2dac28.png)

## Important Notes and Known Issues

There are known issues in Blender that can affect Alembic export of simulation meshes. The FLIP Fluids addon will automatically initialize the Blend file and simulation meshes to work around these issues:

- To prevent crashes during Alembic export in Blender 2.81 or later, the Blender interface must be locked (**Blender > Render > Lock Interface**). This option is automatically set by default when creating a new FLIP Fluids Domain object.
- To have Blender correctly identify the simulation mesh objects as animated meshes for export, a modifier is required to be placed on the object (any modifier should work). The addon will automatically place a smooth modifier with zero smoothing on the fluid surface and whitewater objects upon initializing the meshes.

## Alembic export for use in other software

The resulting Alembic cache after export works well for importing back into Blender, but we cannot guarantee that this will work for importing into other software that use different standards for how the Alembic cache is structured. However, many users have had success in exporting a FLIP Fluids simulation to Alembic for use in other software.

A common problem with exporting FLIP Fluids whitewater meshes is that some third-party softwares cannot import this data properly. The Blender Alembic exporter does not support exporting particles or instances, so whitewater simulation meshes are structured as vertex-only meshes where each vertex represents the position of a whitewater particle. Some softwares do not recognize vertex-only meshes as valid geometry.

Another limitation is that the Alembic exporter does not have features to export generic attributes, so most of the FLIP Fluids addon attributes will not be exported ([[Attribute documentation|Domain-Attributes-and-Data-Settings]]). The Alembic exporter currently only supports exporting the _velocity_ attribute for usage in motion blur rendering and this attribute must be named exactly as ```velocity``` on the mesh to be exported. A developer task discussion for adding generic attribute export features can be found on the Blender tracker here: [Alembic/USD Attribute Export #101092](https://projects.blender.org/blender/blender/issues/101092).

If you would like to test Alembic export using the FLIP Fluids addon in your workflow, [try our free demo](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/FLIP-Fluids-Demo-Addon).

## Rendering Alembic Whitewater

The whitewater Alembic meshes are vertex-only meshes where each vertex represents the location of a particle. When rendering a FLIP Fluids simulation, the addon will automatically set up whitewater rendering. An important note for rendering the Alembic whitewater meshes is that you will need to set up particle rendering manually since the addon does not have control over these objects.

### Rendering Using Point Clouds

In Blender 3.1 or later, vertex meshes can be converted to a new Point Cloud object type as an alternative to instancing. Rending point clouds greatly improves render efficiency in both render time and resource requirements compared to instancing, and also improves render stability. This will allow you to render a much larger amount of whitewater particles that requires less time to render and less memory requirements compared to instancing. Another benefit of Point Clouds is that the viewport can remain responsive when there are a large number of particles.

See the [[Domain Attributes > Whitewater Point Clouds|Domain-Attributes-and-Data-Settings#whitewater-point-clouds]] topic for more information.

Basic point cloud setup:

![image](https://user-images.githubusercontent.com/4285191/216837147-28d15b59-217b-44c2-9737-89420b87e27d.png)

### Rendering Using Instancing

This particle rendering method uses instancing to place icospheres (or another object) over the mesh vertices.

Blender Documentation for how to instance particles over an object vertices can be found here: https://docs.blender.org/manual/en/latest/scene_layout/object/properties/instancing/verts.html

Basic instancing setup:

![image](https://user-images.githubusercontent.com/4285191/216836808-f6d30b4c-eb4e-4540-a222-3a6bd1630a1b.png)
