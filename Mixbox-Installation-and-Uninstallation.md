- [What is the FLIP Fluids Mixbox Plugin?](#what-is-the-flip-fluids-mixbox-plugin)
- [Installation Instructions](#installation-instructions)
  * [Quick Installation Instructions](#quick-installation-instructions)
  * [Detailed Installation Instructions](#detailed-installation-instructions)
  * [Uninstallation Instructions](#uninstallation-instructions)
- [How do I use the Mixbox color blending feature?](#how-do-i-use-the-mixbox-color-blending-feature)

# What is the FLIP Fluids Mixbox Plugin?

The **FLIP Fluids Mixbox plugin** is an optional feature set that simulates the physically based mixing of colors to help you create vibrant multi-color simulations. 

The Mixbox pigment mixing technology is developed by Secret Weapons. Learn more about Mixbox here: https://scrtwpns.com/mixbox/

Without the the Mixbox color blending feature, liquid colors will be mixed by using additive RGB blending, which can produce incorrect results. For example, mixing blue and yellow using RGB blending results in a shade of grey when in reality the mix of these colors should produce a shade of green:

<a href="https://user-images.githubusercontent.com/4285191/275606986-b30e148f-53fd-4795-852d-56adeb484d1c.mp4">Example Animation</a>

![rgb_vs_mixbox](https://user-images.githubusercontent.com/4285191/187748680-14d0bc72-3360-4833-80b3-262d1e3fbfed.jpeg)

# Installation Instructions

Installing the FLIP Fluids plugin is quick and easy! You will need the Mixbox plugin file in order to proceed with the installation. This file can be found in the product downloads and is labelled as ```Mixbox.plugin```.

The Mixbox color blending features require FLIP Fluids version 1.5.0 or later and Blender 2.93 or later. These features are only available in the full version of the FLIP Fluids addon ([See supported marketplaces](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Official-Marketplaces-of-the-FLIP-Fluids-Addon)).

**Related Documentation:**
- [[How do I install the FLIP Fluids addon?|Addon-Installation-and-Uninstallation]]
- [[How do I download the FLIP Fluids addon product files?|Official-Marketplaces-of-the-FLIP-Fluids-Addon#how-do-i-download-the-flip-fluids-addon-product-files]]
- Video Guide: [FLIP Fluids YouTube: Installing and Using the Mixbox Plugin](https://youtu.be/uuPNqYvjc9g)
- [[Why is this feature hidden behind the Developer Tools option?|Preferences-Menu-Settings#developer-tools]]

## Quick Installation Instructions

The following steps are brief instructions for how to install the FLIP Fluids Mixbox plugin. For detailed instructions with screenshots, see the [Detailed Installation Instructions](#detailed-installation-instructions) below.

1. Download the ```Mixbox.plugin``` file from the FLIP Fluids addon product downloads.
    - Note: If the file downloads as ```Mixbox.zip```, rename the file to ```Mixbox.plugin```.
2. Open the FLIP Fluids addon preferences menu.
3. Activate the _**Enable Developer Tools**_ option to enable the Mixbox plugin features.
4. Click the _**Install Mixbox Plugin**_ operator and select the ```Mixbox.plugin``` file.

The FLIP Fluids Mixbox plugin features have now been installed and can be used immediately. The downloaded Mixbox plugin file is no longer needed and you may delete or archive this file.

## Detailed Installation Instructions

1. Download the ```Mixbox.plugin``` file from the FLIP Fluids addon product downloads.
    - [[How do I download the FLIP Fluids addon product files?|Official-Marketplaces-of-the-FLIP-Fluids-Addon#how-do-i-download-the-flip-fluids-addon-product-files]]
    - Note: If the file downloads as ```Mixbox.zip```, rename the file to ```Mixbox.plugin```.
2. Open the FLIP Fluids addon preferences menu.
    - Open the addon preferences by selecting **_Help > FLIP Fluids > FLIP Fluids Preferences_**.

![open_flip_fluids_preferences](https://user-images.githubusercontent.com/4285191/187743316-cd5bf0d0-cdd9-4ad6-afad-693dae6bf046.jpg)

3. In the preferences menu, select the _**Mixbox Installation**_ tab and activate the _**Enable Developer Tools**_ option to enable the Mixbox plugin features.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/066d07ab-b99e-4f8d-82d1-2335a367f818)

4. Click the _**Install Mixbox Plugin**_ operator.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/7073eeb7-1524-4888-86d1-2305bc142e54)

5. Select the downloaded ```Mixbox.plugin``` file and click _**Install Mixbox**_

![select_mixbox_plugin](https://user-images.githubusercontent.com/4285191/187744204-b3fe58d3-22be-4156-a564-31f62fa950c2.jpg)

6. The FLIP Fluids Mixbox plugin features have now been installed and a _Status: Installed_ message will be displayed.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/8777b868-0a11-4398-865f-cbc1750052d7)

7. (Optional) The Mixbox plugin can be tested by expanding the _**Test Mixbox**_ submenu. This section lets you test and compare gradients between the Mixbox color blending and basic RGB color blending.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/b94b6086-4b88-47ee-aa20-2112a4d80dca)

The FLIP Fluids Mixbox plugin features have now been installed and can be used immediately. The downloaded Mixbox plugin file is no longer needed and you may delete or archive this file.

## Uninstallation Instructions

The Mixbox plugin and features can be uninstalled in the FLIP Fluids addon preferences menu.

1. Open the FLIP Fluids addon preferences menu.
    - Open the addon preferences by selecting **_Help > FLIP Fluids > FLIP Fluids Preferences_**.
2. In the _**Mixbox Installation**_ tab, click the _**Uninstall Mixbox Plugin**_ operator.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/dc99c9f7-3c11-490e-90b6-19ae48f00c93)

The FLIP Fluids Mixbox plugin has now been uninstalled and the Mixbox features have now been deactivated.

# How do I use the Mixbox color blending feature?

This section will provide a brief overview of how to enable the FLIP Fluids Mixbox color blending feature and how to create a basic material shader for rendering. The Mixbox color blending feature is a part of the attributes feature set. Refer to the [[Domain Attribute and Data Settings|Domain-Attributes-and-Data-Settings]] documentation for more information.

**Video Guides:**
- FLIP Fluids YouTube: [Installing and Using the Mixbox Plugin](https://youtu.be/uuPNqYvjc9g)
- Olav3D Tutorials: [[3.2] Blender Tutorial: Mixing Paint Colors With FLIP Fluids](https://youtu.be/_uG6qUYGyBE)

1. Enable Mixbox color mixing in the Domain settings.
    - Select the Domain object.
    - Select the physics properties tab.
    - Enable _**Color Attributes**_ in the _**FLIP Fluid Surface > Color and Mixing Attributes**_ options. This option will set the simulator to generate color attributes during simulation. The color attribute can be accessed within a shader, in geometry nodes, or other areas of Blender using the name _**flip_color**_
    - Enable _**Color Mixing**_. This option will set the simulator to simulate the blending of colors.
    - Set the _**Mixing Mode**_ to _**Mixbox**_. This will set the simulator to blend colors using the Mixbox plugin features.
    - Note: These options must be set before baking the simulation for these settings to take effect.

![enable_domain_mixbox_color_mixing](https://user-images.githubusercontent.com/4285191/187753985-65e0b861-b98f-4241-ba41-e5ecd13c33cc.jpg)

2. After enabling the color attributes, each Fluid or Inflow object can be set to emit a different color.
    - Select a Fluid or Inflow type object.
    - Select the physics properties tab.
    - Set the _**Color Attribute**_ color in the _**Geometry Attributes**_ options. This is the color of fluid that the object will emit. Keyframing this color value is supported within the simulator.
    - Note: This option must be set before baking the simulation for the setting to take effect.

![set_color_attribute](https://user-images.githubusercontent.com/4285191/187754714-a67a5938-4f57-4015-8495-8ac0b0769226.jpg)

3. Begin baking the simulation. 
    - The simulator will now simulate the blending of colors using the Mixbox plugin and will generate color attributes which can be used within a material shader.

![bake_simulation_operator](https://user-images.githubusercontent.com/4285191/187762077-f5afd945-68d6-490a-bf54-797188f4d2e1.jpg)

4. Set up a material shader for rendering.
    - Add a material shader to the _**fluid_surface**_ object.
    - In the shader node network, add an [Attribute Node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/attribute.html).
    - Set the Attribute Node name value to _**flip_color**_.
    - Connect the color output of the Attribute Node to the base color input of a Principled BSDF shader.
    - The material can now be viewed in the viewport by setting the [Viewport Shading Mode](https://docs.blender.org/manual/en/latest/editors/3dview/display/shading.html) to _**Rendered**_ or _**Material Preview**_.
    - Note: Attributes are only supported on the final version of the fluid_surface object. Attributes are not supported on the preview version of the mesh.

![flip_color_shader_preview](https://user-images.githubusercontent.com/4285191/187758331-4775e52c-261e-4d95-8da1-40960bdb0e29.jpg)

5. Render the simulation.
    - Due to an open bug in Blender (reported here: [T88811](https://developer.blender.org/T88811)), rendering attributes within the Blender UI can result in frequent crashes or incorrect rendered frames.
    - To work around this issue, rendering from the command line is necessary for complete render stability.
    - The FLIP Fluids sidebar menu contains [[Command Line Tools|Helper-Menu-Settings#command-line-tools]] to help you automatically launch a command line animation or frame render.

![command_line_tools](https://user-images.githubusercontent.com/4285191/187760789-db5c5c8b-6ad3-47c5-9c0d-aa6308c814df.jpg)

![command_line_render_window](https://user-images.githubusercontent.com/4285191/187761320-037901ef-e49f-43f5-9daf-395d4285a4ff.jpg)
