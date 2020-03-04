This page documents the domain settings for the 'FLIP Fluid Cache' panel.

Parameters
---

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

### Cache Operators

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