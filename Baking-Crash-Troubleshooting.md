[Work In Progress]

## Testing the FLIP Fluids addon in a clean installation of Blender

Testing within a clean installation will environment help isolate problems and will remove external factors which can affect testing. The process is relatively simple and involves renaming directories.

Simply reinstalling Blender will not provide you with a clean installation. Blender stores your user preferences such as settings, startup file, scripts, and addons in a location on your computer and these user preferences are not cleared when reinstalling Blender. Sometimes the Blender user preferences can become corrupted or put into a state that can affect how the FLIP Fluids addon runs, and can also affect regular Blender features and stability.

In this guide we will cover how to locate your user preferences, backup your user preferences, start from a clean installation for testing, and then finally restore your original user preferences.

### 1. Locate your Blender user preferences directory

The user preferences location will depend on which operating system you are using. [Blender's Directory Layout documentation](https://docs.blender.org/manual/en/latest/advanced/blender_directory_layout.html#linux) will detail where to find its _USER_ directories, but we will also show you below.

- **Windows:** ```C:\Users\username\AppData\Roaming\Blender Foundation\Blender\3.4```
- **MacOS:** ```/Users/username/Library/Application Support/Blender/3.4```
- **Linux:** ```/home/username/.config/blender/3.4```

In this guide we will be using Blender 3.4, but if you are using a different version of Blender, you can simply replace the version number.

If you are unclear of the exact location of your user preferences location, the path can also be viewed in the FLIP Fluids addon preferences menu. Open the preferences menu with **Help > FLIP Fluids > FLIP Fluids Preferences**. The path will be located under the _**File**_ entry:

![image](https://user-images.githubusercontent.com/4285191/200946890-41ce890a-8af2-47ea-9bea-2d63c9c932db.png)

### 2. Backup your user preferences directory

Your user preferences directory contains all of your Blender settings, defaults, and addons, so you will want to backup this directory so that you do not lose this data. We will begin by closing Blender.

A simple method of backing up the directory is to rename the ```3.4``` directory to ```3.4_backup```, but you can use whatever backup method that you prefer.

![image](https://user-images.githubusercontent.com/4285191/200948356-f9d4010b-cd5c-4241-a2d4-8fe254fb6830.png)

### 3. Test within a clean installation

Now that your user preferences are backed up, we can begin testing within a clean installation of Blender. You will not need to reinstall Blender. The next time that you open Blender, a brand new ```3.4``` user preferences directory will automatically be initialized.

![image](https://user-images.githubusercontent.com/4285191/200948780-56836d59-c94a-483d-8768-71adddc55248.png)

To begin testing the FLIP Fluids addon within a clean installation, open or restart Blender and install the addon according to the [[FLIP Fluids Installation Instructions|Addon-Installation-and-Uninstallation]].

If the issue is not present when testing within the clean installation, this would indicate that the issue is related to the original user preferences. The issue could be related to other addons, settings, or the startup file. Sometimes an unknown corruption of the user preferences can be the cause of the issue. Issues related to user preferences can be more likely to occur if the preferences have been carried over from previous versions of Blender.

### 4. Restore your user preferences directory

Once you are finished testing, you may want to restore your original user preferences. To restore your original user preferences:

1. Close Blender
2. Delete the ```3.4``` directory that was used for testing
3. Rename the backup ```3.4_backup``` directory to ```3.4```
4. Open Blender

Your Blender installation and user preferences are now restored back to their original state.

![image](https://user-images.githubusercontent.com/4285191/200952001-437994f2-a1a6-4c86-89e7-934c93ca304e.png)
