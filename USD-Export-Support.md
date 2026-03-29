The Universal Scene Description (USD, .usdc) format is designed for storing generic scene data and is the preferred format to export a FLIP Fluids addon simulation. Exporting to USD can be useful for archiving simulation data or for submitting jobs to render farms that do not support the FLIP Fluids addon.

FLIP Fluids simulations can also be [[exported to the Alembic (.abc) format|Alembic-Export-Support]], however, exporting to USD is preferred as Blender's USD exporter supports more features and full FLIP Fluids export compatibility.

- [How to export to a USD file](#how-to-export-to-a-usd-file)
- [How to import a USD file](#how-to-import-a-USD-file)
- [Important Notes and Known Issues](#important-notes-and-known-issues)
- [USD export for use in other software](#usd-export-for-use-in-other-software)

## How to export to a USD file

Use the **File > Export > FLIP Fluids Universal Scene Description (.usd\*)** operator to automatically set up the USD export and to ensure a stable and correct export of the simulations. This operator also adds optimizations that can speed up the export process compared to using the default Blender USD exporter, and works around current bugs in Blender that affect export correctness and stability.

<img width="553" height="559" alt="image" src="https://github.com/user-attachments/assets/6ce6fb94-052d-4529-9605-1c6e09ec3116" />

<img width="831" height="711" alt="image" src="https://github.com/user-attachments/assets/d66ac847-5cb4-48c2-b28e-35cd8ffdea31" />

<table>
  <tr>
    <td align="right" width="200"><b><sub>Export FF USD</sub></b></td>
    <td align="left"  width="600px"><sub>Automatically launch a new command line window and start the USD export. After launching the export task, you may close Blender and the exporter will keep running. The command line window will display info about the export and the progress of the export.<br>
<b><i>Notes:</i></b> Depending on system security settings, this automatic command line export feature may be considered a security risk and may not start. If this is the case, use the <i>Copy Command to Clipboard</i> operator (see below).</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy Command to Clipboard</sub></b></td>
    <td align="left"  width="600px"><sub>Click to copy the command line USD export command to your system clipboard. After copying the command, you may paste this into your system's command line terminal to start the export task.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Frame Range Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Frame range to use for USD export.<br>
<b>Timeline</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use the start and end frame range from the timeline.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a custom start and end frame range.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export Meshes</sub></b></td>
    <td align="left"  width="600px"><sub>Select the fluid surface, fluid particles, and whitewater foam/bubble/spray/dust meshes that will be exported. If the surface, fluid particles, or whitewater features are disabled, any enabled meshes in this section will be exported with empty data.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Export Attributes</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to include the corresponding simulation attribute in the USD export. Attribute data will be available under the vertex or point cloud attributes of the USD export. Attributes are required to be baked before export. Tip: to verify that the USD export contains an attribute, this data can be viewed in the Blender Spreadsheet Editor after importing the USD file.</sub></td>
  </tr>
</table>

## How to import a USD file

Use the **File > Import > FLIP Fluids Universal Scene Description (.usd\*)** operator to import and set up a USD cache. This operator automatically sets up the import with geometry node modifiers for rendering the simulation meshes and transferring enabled attributes. 

<img width="546" height="555" alt="image" src="https://github.com/user-attachments/assets/a8783524-8e82-4d62-af43-f62ed5186741" />

<img width="1917" alt="image" src="https://github.com/user-attachments/assets/fed9f2c3-babc-4642-8ec9-f3408cd11f55" />

## Important Notes and Known Issues

There are known issues and limitations in Blender that can affect USD export of simulation meshes:

- A current bug in Blender is resulting in the entire USD export being stored in RAM. If the FLIP Fluids cache is larger than the amount of system RAM, the export will run out of memory before completion. This issue has been reported and confirmed here, and a fix appears to be in development: [#156402](https://projects.blender.org/blender/blender/issues/156402).
- The USD exporter will export the simulation geometry based on what is loaded into the viewport and is not aware of any render display settings. To ensure that the simulation is fully exported, set the [[viewport display/visibility settings|Domain-Display-Settings]] to load the **_Final_** version of the mesh.
- Blender's USD exporter can only export _Mesh_ type data for the fluid surface and _Point Cloud_ type data for the fluid and whitewater particles. If you have any custom geometry node modifiers that convert the objects to another data type, you will be required to remove these modifiers manually before using the export tool.
- The USD exporter supports exporting generic attributes and all FLIP Fluids addon attributes. If you have custom geometry node modifiers that add attributes to the simulation objects, these will automatically be exported.
- If you receive warnings during export similar to `WARN (io.usd): ... update_bounding_box: Bounding box is null!`, these can be ignored. These are harmless warnings generated by Blender that one of the meshes contains no geometry and a null bounding box, which is common for simulation meshes.

## USD export for use in other software

USD export support is a new feature as of FLIP Fluids 1.8.6 and had not yet been tested in other software.

The resulting USD file after export works well for importing back into Blender, but we cannot guarantee that this will work for importing into other software that use different standards for how the USD export is structured. As USD is a generic container for storing scene data, you may be required to develop your own pipeline for transferring USD files from Blender to another software.

If you would like to test USD export using the FLIP Fluids addon in your workflow, [try our free demo](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/FLIP-Fluids-Demo-Addon).
