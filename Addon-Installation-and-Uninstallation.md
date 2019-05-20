These instructions will detail how to install or uninstall the [Blender Market](https://www.blendermarket.com/products/flipfluids) version of the FLIP Fluids addon. 

- [[How do I download the FLIP Fluids addon from the Blender Market?|Frequently-Asked-Questions#how-do-i-download-the-flip-fluids-addon-from-the-blender-market]]
- [[What is available in the FLIP Fluids product downloads?|FLIP-Fluids-Downloads]]

## Installing the Addon

Only one version of the addon should be installed at a time. If you are updating the addon to a new version, the previous version must be first [[uninstalled|Addon-Installation-and-Uninstallation#uninstalling-the-addon]].

The easiest way to install the FLIP Fluids addon is to do so through directly through Blender:

1. Open the _Blender User Preferences_ menu and select the _Add-ons_ tab (**_File > User Preferences > Add-ons_**)
2. Click the **_Install Add-on from File..._** button at the bottom of the _Add-ons_ menu. This will open a file menu where you can select the FLIP Fluids addon file. If your browser automatically extracts .zip files, you will need to re-compress the addon folder before installing.

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/install_addon_from_file.jpg" width="600px">
</p>

3. After installing the addon file, Blender will filter the addons list to only show the FLIP Fluids addon. Click the checkbox next to the title to **_enable the addon_**

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/enable_addon.jpg" width="600px">
</p>

5. Click the **_Save User Settings_** button to save your addon preferences.

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/addon_save_user_settings.jpg" width="600px">
</p>

6. Restart Blender. A Blender restart is required to complete the installation.

## Uninstalling the Addon

Only one version of the addon should be installed at a time. If you are updating the addon to a new version, the previous version must be first uninstalled. The easiest way to uninstall the addon is to do do directly through Blender:

1. **_Restart Blender_**. To ensure that the addon uninstalls correctly and without errors, Blender should be restarted after using the addon.
2. Open the _Blender User Preferences_ menu and select the _Add-ons_ tab (**_File > User Preferences > Add-ons_**)
3. Search for the FLIP Fluids addon and click the checkbox next to the addon title to disable the addon
4. Click the **_Remove_** button to remove the addon from Blender

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/remove_addon.jpg" width="600px">
</p>

5. Click the **_Save User Settings_** button in the lower left area of the addon menu to save your addon preferences.

_Note: If you are updating the addon to a new version, Blender should be restarted after uninstalling the previous version. This will ensure that all loaded scripts from the previous version are properly unloaded and do not cause any conflicts with the new version._

## Updating the Addon

Before updating to a new version, you must first uninstall the previous version. The safest way to update to a new version is to:

1. Restart Blender
2. Uninstall previous version
3. Restart Blender
4. Install new version
5. Restart Blender

## Troubleshooting

#### Installation error: 'RNA_Types' object has no attribute 'PHYSICS_PT_add'

This error is caused by a conflict with the Blend4Web addon. You will need to disable the Blend4Web addon to use the FLIP Fluids addon. This error has been reported to the Blend4Web developers [here](https://github.com/TriumphLLC/Blend4Web/issues/21).

#### Installation error: 'cannot import name MappingProxyType'

This error can be caused by placing the FLIP Fluids addon files in the incorrect location, such as directly in the ```scripts/addons``` directory instead of in the correct ```scripts/addons/flip_fluids_addon``` subfolder. To fix this error, delete the file ```scripts/addons/types.py``` which is causing a conflict with Blender's script files.

#### Installation errors or simulation errors in Blender 2.80

Update to a newer version of Blender 2.80.  Blender 2.80 is constantly changing and we try to keep up with these changes to continue supporting Blender 2.80. Sometimes a version of the FLIP Fluids addon is only compatible with newer versions of of Blender 2.80.

If you still receive the error, please contact us at flip.fluids@gmail.com or [file a bug report](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Guidelines-for-Reporting-Bugs-and-Issues) with the error message.

Tip: you may retrieve the full error message by opening the Blender System Console. You can open this in Windows with Blender > Window > Toggle System Console or on Linux/MacOS by running Blender from the terminal.

#### Uninstallation error: '_[WinError 5]_ Access is Denied'

This error means that the fluid engine is in use and Blender is unable to remove it. Simply restart Blender and try again.
