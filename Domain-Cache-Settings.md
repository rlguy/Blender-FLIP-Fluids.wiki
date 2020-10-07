This page documents the domain settings for the 'FLIP Fluid Cache' panel.

Parameters
---

## Current Cache Directory

<table>
  <tr>
    <td align="right" width="200"><b><sub>Cache Directory</sub></b></td>
    <td align="left"  width="600px"><sub>The directory that will be used for reading/writing simulation meshes and data. This directory should contain only files that are created by the simulator. Each .blend file should have its own separate cache directory. If multiple .blend files share the same cache directory, cache files will be overwritten if one .blend file resets or re-bakes the simulation.<br><b><i>WARNING: The cache directory should not be set to a location inside of a Dropbox folder. You may get 'Access Denied' errors when the addon attempts to access cache files that the Dropbox application is also accessing.</i></b></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Make Relative</sub></b></td>
    <td align="left"  width="600px"><sub>Convert the cache directory path to a path relative to the .blend file. The .blend file must be saved before this operation can be performed.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Make Absolute</sub></b></td>
    <td align="left"  width="600px"><sub>Convert the cache directory path to an absolute path.</sub></td>
  </tr>
</table>

## Link Existing Exported Geometry

This feature is currently experimental and only available in the [[Force Field Experimental Builds Package|Force-Field-Experimental-Builds]].

<table>
  <tr>
    <td align="right" width="200"><b><sub>Linked Geometry Cache Directory</sub></b></td>
    <td align="left"  width="600px"><sub>Select an existing cache directory. If a directory is set, the addon will link exported geometry data from another cache directory. Use if you want to re-use exported geometry data from another cache. Useful if you have a lot of animated geometry data in your scene that you do not want to re-export. Useful for if you have multiple caches from the same scene for testing different simulation settings.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Make Relative</sub></b></td>
    <td align="left"  width="600px"><sub>Convert the linked cache directory path to a path relative to the .blend file. The .blend file must be saved before this operation can be performed.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Make Absolute</sub></b></td>
    <td align="left"  width="600px"><sub>Convert the linked cache directory path to an absolute path.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Clear</sub></b></td>
    <td align="left"  width="600px"><sub>Clear the linked geometry cache directory field. This operator will not delete any files.</sub></td>
  </tr>
</table>

**TIP:** Use this feature in combination with our **[[Skip Re-Export|Obstacle-Object-Settings#parameters]]** option for FLIP Fluid objects to avoid re-exporting data.

> **Skip Re-Export**
>
> If enabled, the addon will skip re-exporting this mesh when starting or resuming a bake. If this mesh has not been exported or is missing files, the addon will automatically export the required files.
>
> **Notes:** Animated mesh export can slow down the export stage if the mesh is complex and contains a lot of geometry. Skipping mesh export for animated meshes will speed up export and help your simulation start quicker. If your animated mesh geometry or motion has changed, you will need to disable this option so that the addon will re-export the mesh geometry.

## Cache Operators

<table>
  <tr>
    <td align="right" width="200"><b><sub>Free</sub></b></td>
    <td align="left"  width="600px"><sub>Delete cache files excluding logfiles and exported settings/meshes.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Clear log files</sub></b></td>
    <td align="left"  width="600px"><sub>Enable this option to also delete logfiles when freeing the cache directory.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Clear export files</sub></b></td>
    <td align="left"  width="600px"><sub>Enable this option to also delete exported simulation settings and exported meshes when freeing the cache directory.</sub></td>
  </tr>
</table>

### Moving, renaming, and copying the cache

Moving, renaming, or copying your cache directory is simple! Use your operating system's filebrowser for these operations. Just remember to update your **Cache Directory** to the updated name or location in the panel settings. The addon will automatically load the new cache data into your scene quickly.