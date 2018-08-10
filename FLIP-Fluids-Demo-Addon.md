The **FLIP Fluids Demo** addon is a very limited version of the full release addon. The demo will only allow you to run predefined scenes at preset resolutions called _**test cases**_. The demo will still allow you to playback and render your test case simulation. This version of the addon was used during the beta to test the simulator on beta testers' machines and diagnose hardware compatibility issues.

The **FLIP Fluids Demo Addon** may be downloaded [here (**flip_fluids_demo-0.0.4d-Win-OSX-Linux.zip**)](https://www.dropbox.com/s/jy45ac8etfekwtu/flip_fluids_demo-0.0.4d-Win-OSX-Linux.zip?dl=1). 

The **FLIP Fluids Demo Scenes** may be downloaded [here (**flip_fluids_demo_scenes-0.0.4d.zip**)](https://www.dropbox.com/s/vsvvjyp51xmxcsc/flip_fluids_demo_scenes-0.0.4d.zip?dl=1).

## How to Run a Demo Test Case

This guide will detail how to run a demo test case.

### 1. Install the **_FLIP Fluids Demo_** addon

The **FLIP Fluid Demo** is a specialized version of the addon that will help you run predefined simulation scenes. The demo addon can be found inside the **FLIP Fluids Demo Package**.

[[How to Install/Uninstall the Addon|Addon-Installation-and-Uninstallation]]

_Warning: Only one version of the **FLIP Fluids** addon may be installed at a time. If you currently have another **FLIP Fluids** addon installed, it must first be uninstalled._

### 2. Select a test case scene

Select a test case simulation scene (.blend file) to run. The test case scenes can be found inside the **FLIP Fluids Demo Package**. You will find descriptions of each demo scene [[here|Demo-Scene-Descriptions]].

### 3. Open and run a test case scene

Open the selected test case scene. If the **FLIP Fluids Demo** installed correctly, you should see the test case panel on the right side of the screen under the _Blender Physics Properties_ menu.

<table>
<tr>
<td width="60%" valign="top">
  <ol>
    <li><b>Select Test Case Cache Directory:</b> Simulation data files such as meshes and logs will be written to this directory. By default, this directory will be located in the same folder as your downloaded test case scene.<br><sub><b><i>WARNING: The cache directory should not be set to a location inside of a Dropbox folder. You may get 'Access Denied' errors when the addon attempts to access cache files that the Dropbox application is also accessing.</i></b></sub></li>
    <li><b>Select Test Case Resolution:</b> Select one of the preset simulation resolutions. The resolution is the level of detail of the simulation. Higher resolutions will take longer to compute.</li>
    <li><b>Run Test Case:</b> This operator will begin 'baking' the simulation. This process may take a few minutes to many hours depending on your system and the selected scene and resolution. It is not required run the entire simulation at once. You may pause the simulation, close Blender, and resume the simulation at your convenience.<br>Wait until the simulation is complete before moving on to the next step. While you wait, you may scroll through the Blender timeline to view your generated meshes!</li>
    <li><b>Export Test Case Results:</b> This operator will export a .zip file of your test case results. More on this step is detailed in the next section.</li>
  </ol>
</td>
<td><p align="center"><img src="http://rlguy.com/blender_flip_fluids/images/test_case_scene_ui.jpg" width="300"></p></td>
</tr>
</table>

### 4. Export test case results

If you have encountered an error or the simulation stopped unexpectedly, you should export your test case results and let us know that the test case failed. You may let us know by messaging us on the [Blender Market](https://www.blendermarket.com/products/flipfluids) or emailing us at _flip.fluids[at]gmail.com_. If you are unsure if the test case ran successfully, feel free to send us the results and we can look over them for you!

<table>
<tr>
<td width="45%" valign="top">
  <ol>
    <li><b>Select a location to save the test case results:</b> The results will be saved as a .zip file. Please do not change the file name if you can avoid it.</li>
    <li><b>Click the <i>Export Test Case</i> button</b>: A popup menu will be displayed. Fill out your system information and click <i>OK</i> to export your results.</li>
  </ol>
</td>
<td><p align="center"><img src="http://rlguy.com/blender_flip_fluids/images/export_test_case_popup.jpg"></p></td>
</tr>
</table>
