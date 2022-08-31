_These instructions will detail how to install or uninstall the FLIP Fluids addon for **Blender 2.8+** or later using **FLIP Fluids addon versions 1.0.5 - 1.4.0**._
- _Instructions for FLIP Fluids version 1.5.0 or later can be found on this page: [[Addon Installation and Uninstallation|Addon-Installation-and-Uninstallation]]._
- _Instructions for Blender 2.79 can be found on this page: [[Addon Installation and Uninstallation (Blender 2.79)|Addon-Installation-and-Uninstallation-(Blender-2.79)]]._
---

- [Video Tutorial: Installing the FLIP Fluids addon in Blender 2.8](https://youtu.be/eaU9vb63lGw?t=95)
- [[How do I download the FLIP Fluids addon?|Official-Marketplaces-of-the-FLIP-Fluids-Addon#how-do-i-download-the-flip-fluids-addon-product-files]]
- [[What is available in the FLIP Fluids product downloads?|FLIP-Fluids-Downloads]]

## Installing the Addon

Only one version of the addon should be installed at a time. If you are updating the addon to a new version, the previous version must be first [[uninstalled|Addon-Installation-and-Uninstallation#uninstalling-the-addon]].

The easiest way to install the FLIP Fluids addon is to do so through directly through Blender:

1. Open the _Blender User Preferences_ menu and select the _Add-ons_ tab (**_Edit > Preferences... > Add-ons_**)
2. Click the **_Install..._** button at the top of the _Add-ons_ menu. This will open a file menu where you can select the FLIP Fluids addon installation .zip file. If you have a browser extension that automatically extracts .zip files, you will need to re-compress the addon folder into a .zip file before installing.

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_installation_blender28/install_from_file.jpg" width="800px">
</p>

3. After installing the addon file, Blender will filter the addons list to only show the FLIP Fluids addon. Click the checkbox next to the title to **_enable the addon_**

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_installation_blender28/install_enable_addon.jpg" width="800px">
</p>

4. Restart Blender. A Blender restart is required to complete the installation.

## Uninstalling the Addon

Only one version of the addon should be installed at a time. If you are updating the addon to a new version, the previous version must be first uninstalled. The easiest way to uninstall the addon is to do so directly through Blender:

1. **_Restart Blender_**. To ensure that the addon uninstalls correctly and without errors, Blender should be restarted after using the addon.
2. Open the _Blender User Preferences_ menu and select the _Add-ons_ tab (**_Edit > Preferences... > Add-ons_**)
3. Search for the FLIP Fluids addon and click the **_Remove_** button to remove the addon from Blender

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_installation_blender28/install_remove_addon.jpg" width="800px">
</p>

_Note: If you are updating the addon to a new version, Blender should be restarted after uninstalling the previous version. This will ensure that all loaded scripts from the previous version are properly unloaded and do not cause any conflicts with the new version._

## Updating the Addon

Before updating to a new version, you must first uninstall the previous version. The safest way to update to a new version is to:

1. Restart Blender
2. Uninstall previous version
3. Restart Blender
4. Install new version
5. Restart Blender

## Troubleshooting

See our [[Addon Installation Troubleshooting|Addon-Installation-Troubleshooting]] documentation for how to verify your FLIP Fluids installation file, verify your FLIP Fluids installation, and for how to manually install the FLIP Fluids addon.

#### Baking Error: AttributeError: 'array.array' object has no attribute 'tostring'

If you are receiving this error message in Blender 2.93 or later, this will indicate that there is a compatibility error between your installed FLIP Fluids addon version and installed Blender version. You will need to update your FLIP Fluids addon version to at least v1.0.9b or later. FLIP Fluids version 1.0.9b adds compatibility support for Blender 2.93. FLIP Fluids version 1.2.0 adds compatibility support for Blender 3.0.

#### Baking Error: 'The fluid engine version <0.0.9> is not compatible with the addon version <1.0.9>'

If you are receiving this error message (or a similar error) when trying to use the _Bake_ operator, this may indicate that multiple versions of the FLIP Fluids addon are installed on your version of Blender and that a new installation was not able to overwrite an older file due to the previous version being in use.

The first thing to try is to restart Blender and test if the error still persists. If you are still getting an error message, uninstall and reinstall the addon. Make sure to follow the installation guide of restarting Blender before and after installation (See [[Updating the Addon|Addon-Installation-and-Uninstallation#updating-the-addon]]).

#### Installation error: 'RNA_Types' object has no attribute 'PHYSICS_PT_add'

This error is caused by a conflict with the Blend4Web addon. You will need to disable the Blend4Web addon to use the FLIP Fluids addon. This error has been reported to the Blend4Web developers [here](https://github.com/TriumphLLC/Blend4Web/issues/21).

#### Installation error: 'cannot import name MappingProxyType'

This error can be caused by placing the FLIP Fluids addon files in the incorrect location, such as directly in the ```scripts/addons``` directory instead of in the correct ```scripts/addons/flip_fluids_addon``` subfolder. To fix this error, delete the file ```scripts/addons/types.py``` which is causing a conflict with Blender's script files.

#### Uninstallation error: '_[WinError 5]_ Access is Denied'

This error means that the fluid engine is in use and Blender is unable to remove it. Simply restart Blender and try again.

#### Other Installation Errors

Contact us on any of the [marketplaces](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Official-Marketplaces-of-the-FLIP-Fluids-Addon) where you have purchased the FLIP Fluids addon or at support[at]flipfluids.com. Please include the full error message. Error popups may not show the full error details. You can retrieve the full error message by opening the Blender System Console. You can open this in Windows with Blender > Window > Toggle System Console or on Linux/MacOS by running Blender from the terminal.