The Alembic (.abc) format is designed for storing animated simulation data and is one of the supported formats to export a FLIP Fluids addon simulation. Exporting to Alembic can be useful for archiving simulation data or for submitting jobs to render farms that do not support the FLIP Fluids addon.

FLIP Fluids simulations can also be [[exported to the Universal Scene Description (.usdc) format|USD-Export-Support]]. USD is the preferred export format as Blender's USD exporter supports more features and full FLIP Fluids export compatibility.

- [How to export to an Alembic file](#how-to-export-to-an-alembic-file)
- [How to import an Alembic file](#how-to-import-an-alembic-file)
- [Important Notes and Known Issues](#important-notes-and-known-issues)
- [Alembic export for use in other software](#alembic-export-for-use-in-other-software)

## How to export to an Alembic file

Use the **File > Export > FLIP Fluids Alembic (.abc)** operator to automatically set up the Alembic export and to ensure a stable and correct export of the simulations. This operator also adds optimizations that can speed up the export process compared to using the default Blender Alembic exporter, and works around current bugs in Blender that affect export correctness and stability.

<img width="496" height="556" alt="image" src="https://github.com/user-attachments/assets/e332bdf1-b751-4531-9399-55368946feff" />

<img width="764" height="517" alt="image" src="https://github.com/user-attachments/assets/bfdb34e7-51c2-4c94-b87b-cdff1e6b835f" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Export FF Alembic</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically launch a new command line window and start the Alembic export. After launching the export task, you may close Blender and the exporter will keep running. The command line window will display info about the export and the progress of the export.<br>
<b><i>Notes:</i></b> Depending on system security settings, this automatic command line export feature may be considered a security risk and may not start. If this is the case, use the <i>Copy Command to Clipboard</i> operator (see below).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy Command to Clipboard</sub></b></td>
    <td align="left"  width="600px"><sub>Click to copy the command line Alembic export command to your system clipboard. After copying the command, you may paste this into your system's command line terminal to start the export task.</sub></td>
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
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale value by which to enlarge or shrink the simulation meshes with respect to the world's origin.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Include Mesh Export</sub></b></td>
    <td align="left"  width="600px"><sub>Select the fluid surface, fluid particles, and whitewater foam/bubble/spray/dust meshes that will be exported. If the surface, fluid particles, or whitewater features are disabled, any enabled meshes in this section will be ignored.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export Velocity</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to include velocity data in the Alembic export. This data will be available under the <i>velocity</i> vertex attribute of the Alembic export and can be used for motion blur rendering. Velocity attributes for the surface and/or whitewater are required to be baked before export. Tip: to verify that the Alembic export contains a velocity attribute, this data can be viewed in the Blender Spreadsheet Editor after importing the Alembic file.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export Color</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to include color data in the Alembic export. This data will be available under the <i>color</i> face corner attribute of the Alembic export and can be used for motion blur rendering. Color attributes are only supported for the fluid surface mesh and are required to be baked before export. Tip: to verify that the Alembic export contains a color attribute, this data can be viewed in the Blender Spreadsheet Editor after importing the Alembic file.</sub></td>
  </tr>
</table>

## How to import an Alembic file

Use the **File > Import > FLIP Fluids Alembic (.abc)** operator to import and set up an Alembic cache. This operator automatically sets up the import with geometry node modifiers for rendering the simulation meshes and transferring enabled velocity/color attributes. 

If the velocity or color attributes were enabled in the export, these attributes can be used in a shader or geometry nodes with the **flip_velocity** and **flip_color** vertex attribute names. These attributes are also available in the Alembic import under the **velocity** and **color** attribute names, but these cannot be used directly in a shader or geometry nodes as these are special internal attributes for Blender.

<img width="516" height="570" alt="image" src="https://github.com/user-attachments/assets/16fc5af4-600d-4677-b5c3-d019b362072f" /> 

<img width="513" height="678" alt="image" src="https://github.com/user-attachments/assets/d7fd22a2-f681-4469-bac7-a2fe0d5203a8" />

## Important Notes and Known Issues

There are known issues and limitations in Blender that can affect Alembic export of simulation meshes:

- The Alembic exporter will export the simulation geometry based on what is loaded into the viewport and is not aware of any render display settings. To ensure that the simulation is fully exported, set the [[viewport display/visibility settings|Domain-Display-Settings]] to load the **_Final_** version of the mesh.
- Exporting the simulation with velocity or color data requires the addon to be able to remove any geometry node setups and to be able to add its own Alembic export geometry node setups. If the simulation meshes contain any custom geometry nodes modifiers, this tool is not guaranteed to work correctly and you may be required to manually remove any custom geometry node modifiers.
- Blender's Alembic exporter can only export _Mesh_ type data for simulation meshes. If you have any custom geometry node modifiers that convert the meshes to another data type, such as Point Clouds or Volumes, you will be required to remove these modifiers manually before using the export tool.
- The Alembic exporter is not able to export generic attributes, so most of the attributes generated by the FLIP Fluids addon attributes will not be exported ([[Attribute documentation|Domain-Attributes-and-Data-Settings]]). 
    - Blender's Alembic exporter currently only supports exporting the _velocity_ attribute for usage in motion blur rendering, and the _color_ attribute for shading. 
    - Exporting the color attribute is currently affected by a bug ([issue #99293](https://projects.blender.org/blender/blender/issues/99293)) which will result in the color attribute only exporting for the fluid surface mesh. Due to this bug, it is not possible to export the color attribute for the fluid particles.
    - A developer task discussion for adding generic attribute export features can be found on the Blender tracker here: [Alembic/USD Attribute Export #101092](https://projects.blender.org/blender/blender/issues/101092).
- Alembic is a time-based format and has no concept of frames or framerate. This means that simulation meshes are exported at time values in seconds instead of frame values. To ensure correct playback when importing an Alembic file, the import scene framerate must match the export scene frame rate ([see Blender Manual](https://docs.blender.org/manual/en/latest/files/import_export/alembic.html#handling-time)).
- If you receive warnings during export similar to `WARN (io.alembic): ... update_bounding_box: Bounding box is null!`, these can be ignored. These are harmless warnings generated by Blender that one of the meshes contains no geometry and a null bounding box, which is common for simulation meshes.

## Alembic export for use in other software

The resulting Alembic cache after export works well for importing back into Blender, but we cannot guarantee that this will work for importing into other software that use different standards for how the Alembic cache is structured. However, many users have had success in exporting a FLIP Fluids simulation to Alembic for use in other software.

A common problem with exporting FLIP Fluids whitewater meshes is that some third-party softwares cannot import this data properly. The Blender Alembic exporter does not support exporting particles or instances, so whitewater simulation meshes are structured as vertex-only meshes where each vertex represents the position of a whitewater particle. Some softwares do not recognize vertex-only meshes as valid geometry.

If you would like to test Alembic export using the FLIP Fluids addon in your workflow, [try our free demo](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/FLIP-Fluids-Demo-Addon).

