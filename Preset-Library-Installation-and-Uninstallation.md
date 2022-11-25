- [What is the FLIP Fluids Preset Library?](#what-is-the-flip-fluids-preset-library)
- [Installation Instructions](#installation-instructions)
  * [Quick Installation Instructions](#quick-installation-instructions)
  * [Detailed Installation Instructions](#detailed-installation-instructions)
- [Installing an Existing Preset Library Folder](#installing-an-existing-preset-library-folder)
- [Uninstallation Instructions](#uninstallation-instructions)
- [Update Instructions](#update-instructions)
- [Using the FLIP Fluids Addon Presets](#using-the-flip-fluids-addon-presets)
  * [Known Limitations and Notes](#known-limitations-and-notes)
  * [Viewing Full Simulation and Render Setups](#viewing-full-simulation-and-render-setups)

# What is the FLIP Fluids Preset Library?

The FLIP Fluids Addon Preset Library is a package of supplementary Blend files containing full simulation setups that showcase popular features of the FLIP Fluids Addon. [View the YouTube playlist of preset scenes here](https://www.youtube.com/watch?v=7oSWpinc_-I&list=PL62tDrdcQTmc9C4TO7lkz-8QJmhIalNB6&ab_channel=FLIPFluids).

The FLIP Fluids Addon preset scenes library package can now be installed into the [Blender Asset Browser](https://docs.blender.org/manual/en/latest/editors/asset_browser.html). This addon feature is currently in an initial test phase.

Blender's asset browser feature is a work-in-progress and the Blender developers are working on adding more features and improvements ([View the project workboard here](https://developer.blender.org/project/board/132/)). There are some necessary features of the asset browser that will be required for improving the integration of our preset scenes in future development.

This document will detail how to install, uninstall, and update the FLIP Fluids Preset Library as well as provide notes on the [[current limitations of this feature|Preset-Library-Installation-and-Uninstallation#known-limitations-and-notes]].

# Installation Instructions

Installing the FLIP Fluids Preset Library is quick and easy! You will need the preset library zip file in order to proceed with the installation. This file can be found in the product downloads and is labelled as ```FLIP_Fluids_Addon_Presets_[version]_([date]).zip```.

The Preset Library features require FLIP Fluids version 1.6.0 or later and Blender 3.3 or later.

**Related Documentation and Links:**
- [[How do I install the FLIP Fluids addon?|Addon-Installation-and-Uninstallation]]
- [[How do I download the FLIP Fluids addon product files?|Official-Marketplaces-of-the-FLIP-Fluids-Addon#how-do-i-download-the-flip-fluids-addon-product-files]]
- [Example Simulation Renders](https://www.youtube.com/watch?v=7oSWpinc_-I&list=PL62tDrdcQTmc9C4TO7lkz-8QJmhIalNB6&ab_channel=FLIPFluids)
- [Video Guide (Timestamp: 0:59)](https://youtu.be/Z5zJfY8jxPs?t=59)

## Quick Installation Instructions

The following steps are brief instructions for how to install the FLIP Fluids Mixbox plugin. For detailed instructions with screenshots, see the [Detailed Installation Instructions](#detailed-installation-instructions) below.

1. Download the preset library zip file from the FLIP Fluids addon product downloads.
2. Open the FLIP Fluids addon preferences menu and navigate to the _Install Preset Scenes Library_ section in the addon preferences.
3. Select an install location.
4. Click the _**Install Preset Scenes Library**_ operator and select the preset library zip file.

The FLIP Fluids Preset Library has now been installed into the Blender Asset Browser. The downloaded preset library zip file is no longer needed and you may delete or archive this file.

## Detailed Installation Instructions

1. Download the preset library zip file from the FLIP Fluids addon product downloads. This file is labelled as ```FLIP_Fluids_Addon_Presets_[version]_([date]).zip```
    - [[How do I download the FLIP Fluids addon product files?|Official-Marketplaces-of-the-FLIP-Fluids-Addon#how-do-i-download-the-flip-fluids-addon-product-files]]
2. Open the FLIP Fluids addon preferences menu.
    - Open the addon preferences by selecting **_Help > FLIP Fluids > FLIP Fluids Preferences_**.

![open_flip_fluids_preferences](https://user-images.githubusercontent.com/4285191/187743316-cd5bf0d0-cdd9-4ad6-afad-693dae6bf046.jpg)

3. In the preferences menu, scroll down to the _**Mixbox Color Blending Plugin**_ options.

![image](https://user-images.githubusercontent.com/4285191/203853232-84b840f4-ca3b-4eac-9a00-82c666f461c4.png)

4. Select the _**Install Preset Library Zip File**_ option. This installation method is used if the preset library has not been installed into a another version of Blender already.

![image](https://user-images.githubusercontent.com/4285191/203853425-f02d50f7-2c04-4b73-a092-c4782bea6abf.png)

5. Select an install location by clicking on the file folder icon. The installer will place the preset library files into this location within a folder named ```FLIP_Fluids_Addon_Presets```

![image](https://user-images.githubusercontent.com/4285191/203854212-4b96ef78-49cd-4dd4-97bf-356be3b3df70.png)

6. Install the preset library into the above location by clicking on the _**Install Preset Scenes Library**_ operator and selecting the preset library zip file.

![image](https://user-images.githubusercontent.com/4285191/203854398-35a9315f-cea7-4dec-a09e-386d57861136.png)

7. After a successful installation, the status will be marked as _**✔️Installed**_ and details of the installation will be listed below.

![image](https://user-images.githubusercontent.com/4285191/203854612-b43f7377-68bb-42ff-97fe-841a2bdca0ad.png)

The FLIP Fluids Preset Library features have now been installed into the Blender Asset Browser. The Blender Asset Browser and preset library assets can be opened by setting a window to the _**Asset Browser**_ editor and selecting the _**FLIP Fluids Addon Presets (version)**_ library.

![image](https://user-images.githubusercontent.com/4285191/203854952-4d9f44c8-5095-45a5-895d-6c5f881b7014.png)

# Installing an Existing Preset Library Folder

An existing FLIP Fluids Addon Preset Library installation can be added using the alternative installation method _**Install Existing Preset Library Folder**_

Use this installation method if the preset library has already been installed to another installation of Blender (or the library has been manually unzipped to a location) and you want to add this library to your current Blender installation.

1. Open the FLIP Fluids addon preferences menu.
2. Select the _**Installing Existing Preset Library Folder**_ installation method.

![image](https://user-images.githubusercontent.com/4285191/203856870-52a4f772-899b-49ba-81da-f00bef14d9bc.png)

3. Click the _**Select Preset Library Folder**_ operator and select the existing location of the preset library.

![image](https://user-images.githubusercontent.com/4285191/203856986-3da05fe1-6229-43a3-b2df-5c47a1ed1500.png)

![image](https://user-images.githubusercontent.com/4285191/203857185-f048d9a4-3390-42db-8cbb-f701441d48e1.png)

The existing preset library folder has now been added to your current installation of Blender.

![image](https://user-images.githubusercontent.com/4285191/203857257-818845f3-283c-48d9-a85d-e389f61187d9.png)


# Uninstallation Instructions

To uninstall the FLIP Fluids Addon Preset Library, simply click on the _**Uninstall**_ operator in _Preset Library Installation_ list. This operator will remove all the preset Blend files and other assets of the preset library. If you have created duplicates of the preset Blend files or have saved your own files into the preset library folder, these will not be deleted and your files will be safe.

![image](https://user-images.githubusercontent.com/4285191/203855483-c93251e9-ccef-46ce-a733-661fe1f2bf71.png)

# Update Instructions

To update the FLIP Fluids Addon Preset Library to a newer version:

1. Download the updated preset library zip file from the FLIP Fluids addon product downloads.

2. Click the current installation _**Copy Install Location**_ operator. This will copy the location of the install to the install location field above.

![image](https://user-images.githubusercontent.com/4285191/203856029-7bf75bb1-0aa7-49e0-8344-1dc1c48bedc2.png)

3. Click the _**Install Preset Scenes Library**_ operator and select the updated preset library zip file. This will update the preset library installation and overwrite the current installation with updated files.

![image](https://user-images.githubusercontent.com/4285191/203856206-2a0191b6-7d7c-4e8f-94f3-76e13f75a477.png)

Alternatively, the preset library can be updated by first uninstalling the current installation, and installing the updated preset library zip file.

# Using the FLIP Fluids Addon Presets

This section will contain tips and notes on how to use the FLIP Fluids Addon Preset Library as well as detail known limitations and issues of the preset library and Blender Asset Browser.

For an overview of how to use the preset library, watch our video guide: [New Asset Library (Timestamp: 0:59)](https://youtu.be/Z5zJfY8jxPs?t=59)

## Known Limitations and Notes

The Blender Asset Browser feature is a work-in-progress and the Blender developers are working on adding more features and improvements. There are some necessary features of the asset browser that are in development and will be required for improving the integration of our preset scenes in future development. In this section we will add notes on the known issues and limitations when using the asset browser with the FLIP Fluids Preset Library.

- **Set the asset browser import method to _Append_** - The default import method of _**Append (Reuse Data)**_ may cause problems with FLIP Fluids addon assets. The default option will have simulation assets share data between each other. This is something that can cause unexpected side effects such as deleting one object resulting in deleting multiple objects, or changing options of one object that affect multiple objects. The **_Append_** method will import copies of assets that do not share data and avoid this issue.
    
    ![image](https://user-images.githubusercontent.com/4285191/203858813-14f639d1-f392-4cbc-99df-0c4e5e0fe3c0.png)

- **Set the Domain Cache Directory** - If importing a domain, the simulation cache directory will be the same as the original asset in the preset library. You may want to set the cache directory to match the name of your Blend file to prevent the possibility of overwriting an existing cache. The cache directory can be changed in the **[[Domain > FLIP Fluid Cache panel|Domain-Cache-Settings]]** or by using the quick **Cache > Match Filename** operator in the FLIP Fluids Sidebar menu.
    ![image](https://user-images.githubusercontent.com/4285191/203859083-6685600a-2e90-4431-8333-6486d2331d6b.png)
- **Asset Browser Crashes** - As the Blender Asset Browser is in development, there may be some bugs that can cause crashes when importing or removing assets. We recommend using stable release versions of Blender or the latest alpha/beta builds of upcoming versions of Blender that include potential bug fixes. Until the asset browser is more stable, we also recommend saving Blend files frequently when using the asset browser to avoid lost work. For some of these issues, we may need to find a way to report these to the Blender developers.
- **Only One Domain Per Blend File is Supported** - As always, a limitation of the FLIP Fluids addon is that a Blend file is limited to a single domain. Multiple domains will likely result in incorrect behavior of the addon or errors. The addon will normally try to prevent you from creating multiple domains, but will not be able to prevent this when importing domains from the asset browser. This is something to keep in mind when using the asset browser.

    Tip: Deleting a domain within the viewport may result in leaving behind stray child objects in the scene. To delete a domain and clean up all child objects, use the sidebar _**Delete Domain**_ operator:
    
    ![image](https://user-images.githubusercontent.com/4285191/203860046-e4dc1062-faa9-44ea-a6a3-1f7564fb1aae.png)


## Viewing Full Simulation and Render Setups

The asset browser will list all of the simulation assets of the preset scene Blend files, but will not contain fully assembled simulation and render setups ([View renders of the preset scenes here](https://www.youtube.com/watch?v=7oSWpinc_-I&list=PL62tDrdcQTmc9C4TO7lkz-8QJmhIalNB6&ab_channel=FLIPFluids).). The installation location of the preset library will contain Blend files with full setups. To view these Blend files, either navigate tot he installation location or click the current installation folder icon in the preferences menu to open your OS filebrowser to this location:

![image](https://user-images.githubusercontent.com/4285191/203857878-c190f7db-252e-4d29-ad1f-3714a492774f.png)

![image](https://user-images.githubusercontent.com/4285191/203857937-cce01fcd-ad6a-4a99-8095-9d1dd1d59de6.png)

To avoid altering the original assets, we recommend creating a copy of these files before editing. 