This topic will detail how to troubleshoot addon installation issues and show how to:
- [[Verify your FLIP Fluids installation file|Addon-Installation-Troubleshooting#verifying-your-flip-fluids-installation-file]]
- [[Locate your Blender addons directory|Addon-Installation-Troubleshooting#finding-your-blender-addons-directory]]
- [[Verify your FLIP Fluids Blender installation|Addon-Installation-Troubleshooting#verifying-your-flip-fluids-blender-installation]]
- [[Cleanup your Blender addons directory|Addon-Installation-Troubleshooting#cleaning-up-your-blender-addons-directory]]
- [[Manually install the FLIP Fluids addon|Addon-Installation-Troubleshooting#manually-installing-the-flip-fluids-addon]]
- [[Create a Clean Installation of Blender|Addon-Installation-Troubleshooting#create-a-clean-installation-of-blender]]

Related topic: [[Addon Installation and Uninstallation instructions|Addon-Installation-and-Uninstallation]].

# Verifying Your FLIP Fluids Installation File

You may want to verify that the structure of your FLIP Fluids installation file is correct. If you are using a browser extension, a download manager, or a service to send the installation file via email, these tools may alter the structure of the file and could affect the success of installation.

Blender addons which contain multiple files are in the form of a **.zip** file. These files are used directly in the Blender install process and should not be unzipped before installing. Our FLIP Fluids addon installation files are typically named with a version number, version type, and release date:

```
FLIP_Fluids_addon_1.0.9_stable_(26_nov_2020).zip
```

It is not necessary for the FLIP Fluids addon to have this exact naming format, and this file can be renamed as you like.

### Now, let's verify that the structure of this installation file is correct:

1. If you open or unzip this installation file, there must be a single directory named ```flip_fluids_addon```. The naming of this directory is a strict requirement.

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_verifying_install/unpack_installation_file1.jpg" width="800px">
</p>

2. If you open the ```flip_fluids_addon``` directory, you should see multiple files and directories within. The number of files and names of the file contents may differ between FLIP Fluids addon versions, but the most important file that this directory must contain is the ```__init__.py``` file. This file is what contains the important addon info that Blender needs and is the file necessary to show up in Blender's addon list.

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_verifying_install/unpack_installation_file2.jpg" width="800px">
</p>

If the installation file contents do not contain the ```flip_fluids_addon``` directory or the ```__init__.py``` file, please re-download the FLIP Fluids addon installation file.

# Verifying Your FLIP Fluids Blender Installation

After installing the FLIP Fluids addon through Blender, you may want to verify that the addon actually installed correctly. This topic will show you how to check if your FLIP Fluids installation has been installed successfully.

### Finding Your Blender Addons Directory

First, locate your Blender addons directory depending on your operating system:
- **Windows:** ```C:\Users\username\AppData\Roaming\Blender Foundation\Blender\2.90\scripts\addons```
- **MacOS:** ```/Users/username/Library/Application Support/Blender/2.90/scripts/addons```
- **Linux:** ```/home/username/.config/blender/2.90/scripts/addons```

Replace ```username``` with your username and replace ```2.90``` with the Blender version that you are using.

### Now, let's verify that the structure of the addon installation is correct:

1. If you navigate to your Blender addons directory, there must be a directory named ```flip_fluids_addon```. The naming of this directory is a strict requirement for the FLIP Fluids addon to function correctly. You may see other directories/files, and these will correspond to your other installed addons.

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_verifying_install/addons_folder1.jpg" width="800px">
</p>

2. If you open the ```flip_fluids_addon``` directory, you should see multiple files and directories within. These files may differ between FLIP Fluids addon versions, but the most important file that this directory must contain is the ```__init__.py``` file. This file is what contains the important addon info that Blender needs and is the file necessary to show up in Blender's addon list.

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_verifying_install/addons_folder2.jpg" width="800px">
</p>

3. After verifying that your FLIP Fluids installation is correct, restart Blender and you will be able to find and enable the addon in the Blender addons menu by searching for _FLIP Fluids_:

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_verifying_install/addon_preferences.jpg" width="800px">
</p>

Make sure your addons filter has _Community_ addons enabled so that Blender does not filter out our FLIP Fluids addon. The addon can be enabled with the checkbox.

If your addon installation structure differs, or is missing, you may want to try verifying the FLIP Fluids installation file and trying to install again. If you are still experiencing issues with installing the FLIP Fluids addon to your Blender addons directory, you may want to try manually installing the addon.

# Cleaning Up Your Blender Addons Directory

If the FLIP Fluids addon is installed incorrectly, or there is an error with installation, this may leave unwanted files and directories in your Blender addons directory. These files can potentially cause problems within Blender.

Cleaning up your Blender addons directory will involve deleting files. You may want to create a backup of these files if you are concerned about data loss.

First, [[locate your Blender addons directory|Addon-Installation-Troubleshooting#finding-your-blender-addons-directory]].

### Cleaning up common addon installation mistakes

These are the most common installation errors or mistakes that we see. To clean up these errors, simply delete the following directories (or similarly named) if they appear in your addons directory:

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_verifying_install/installation_cleanup1.jpg" width="800px">
</p>

For a complete removal of the FLIP Fluids addon, also delete ```flip_fluids_addon```.

### Cleaning up the worst case scenario

The worst case cleanup scenario will occur if all of the ```flip_fluids_addon``` directory contents were installed into your Blender addons directory. This will cause problems with your Blender installation, and some issues in Blender may not become apparent immediately. It will be important to remove the following files and directories if they exist:

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_verifying_install/installation_cleanup2.jpg" width="800px">
</p>

# Manually Installing The FLIP Fluids Addon

Addons in Blender can also be installed without using the Blender installer. You may want to do this if you are experiencing issues with Blender's addon installer or if you find this method easier.

_**Note:**_ You will still need to open Blender to enable the addon.

First, [[locate your Blender addons directory|Addon-Installation-Troubleshooting#finding-your-blender-addons-directory]].

Blender's addon installer works by simply extracting the installation .zip file and copying the contents into your Blender addons directory. You can do the same by extracting the FLIP Fluids installation .zip file and copying the ```flip_fluids_addon``` directory to your Blender addons directory.

<p align="center">
  <img src="http://rlguy.com/blender_flip_fluids/images/wiki_verifying_install/installation_manual.jpg" width="800px">
</p>

After copying this directory, you can enable the addon by restarting Blender, and searching for _FLIP Fluids_ in the Blender addon preferences menu.

To ensure that your manual installation is correct, you can [[verify your FLIP Fluids Blender installation|Addon-Installation-Troubleshooting#verifying-your-flip-fluids-blender-installation]].

# Create a Clean Installation of Blender

In some cases, persistent issues can be related to the existing user preferences and configuration of Blender. If an issue persists, you may want to test the FLIP Fluids addon within a clean installation of Blender in order to isolate problems and remove external factors which can affect testing.

Simply reinstalling Blender will not provide you with a clean installation. Blender stores your user preferences such as settings, startup file, scripts, and addons in a location on your computer and these user preferences are not cleared when reinstalling Blender. Sometimes the Blender user preferences can become corrupted or put into a state that can affect how the FLIP Fluids addon runs, and can also affect regular Blender features and stability.

[[See this guide for how to test the FLIP Fluids addon within a clean installation of Blender|Baking-Crash-Troubleshooting#testing-the-flip-fluids-addon-in-a-clean-installation-of-blender]].