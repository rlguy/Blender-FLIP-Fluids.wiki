This documentation topic will detail the settings, info, and links in the FLIP Fluids Preferences Menu. This menu can be found in Blender's Add-on preferences menu.

- [How do I find the FLIP Fluids Preferences Menu?](#how-do-i-find-the-flip-fluids-preferences-menu)
- [Addon Info](#addon-info)
- [UI Options](#ui-options)
  * [FLIP Fluids Helper Menu](#flip-fluids-helper-menu)
  * [Tabbed Domain Settings](#tabbed-domain-settings)
- [Command Line Tools](#command-line-tools)
- [Sounds](#sounds)
  * [Customize your own alarm sound](#customize-your-own-alarm-sound)
- [Experimental and Debug Tools](#experimental-and-debug-tools)
  * [Developer Tools](#developer-tools)
  * [Engine Mode](#engine-mode)
  * [Allow Addon Directory Renaming](#allow-addon-directory-renaming)
  * [Save Blender Installation and Simulation Info to Blend File](#save-blender-installation-and-simulation-info-to-blend-file)
  * [Technical Support Tools](#technical-support-tools)
- [Mixbox Color Blending Plugin](#mixbox-color-blending-plugin)
- [FLIP Fluids Preset Library](#flip-fluids-preset-library)
- [Help and Support](#help-and-support)
- [Info and Links](#info-and-links)
- [Warnings and Errors](#warnings-and-errors)

# How do I find the FLIP Fluids Preferences Menu?

Navigate to the Blender Add-ons preferences with **Edit > Preferences** and select the **Add-ons** tab. You will be able to find the FLIP Fluids addon preferences by entering **FLIP Fluids** in the search box.

_**Shortcut:**_ Use the **Help > FLIP Fluids > FLIP Fluids Preferences** operator to quickly navigate to the addon preferences menu.

![preferences_shortcut](https://user-images.githubusercontent.com/4285191/188977261-246a7b39-f39d-4d03-be5c-80b0fc02c17d.jpg)

# Addon Info

This section is common to all addons and displays information about the installed addon. If you are sending us a message and are not sure which version of the addon you have installed, send us a screenshot of this info section. Feel free to send us a message at support[at]flipfluids.com anytime!

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/d4c3b16f-d45a-4d69-90d3-577319e9dadb)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Description</sub></b></td>
    <td align="left"  width="600px"><sub>This field will display a description label of our addon: <i>A FLIP Fluid Simulation Tool for Blender</i>. This label will be followed by the exact version number, release type (such as release, demo, or experimental), and the release date.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Location</sub></b></td>
    <td align="left"  width="600px"><sub>This field displays where you can find our addon within Blender. Most of the addon's operations can be accessed using the FLIP Fluid operator found in the physics properties menu: <b><i>Properties > Physics > FLIP Fluid</i></b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>File</sub></b></td>
    <td align="left"  width="600px"><sub>This field displays the location of the addon files on your computer.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Author</sub></b></td>
    <td align="left"  width="600px"><sub>This field displays the names and contact info of the authors of the FLIP Fluids addon!</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Version</sub></b></td>
    <td align="left"  width="600px"><sub>This field displays the version number of the addon.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Internet</sub></b></td>
    <td align="left"  width="600px"><sub>Links to our documentation/wiki.</sub></td>
  </tr>
 </table>

# UI Options

UI options to control how to display the Domain settings, documentation links, and the FLIP Fluids sidebar Helper Menu.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/53b32af7-ba91-4b10-91d5-6be058a122c5)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Display Documentation Links in UI</sub></b></td>
    <td align="left"  width="600px"><sub>Display relevant documentation and troubleshooting links in the UI. Documentation links will open in your default web browser. Reading the documentation links will help you understand common fluid simulation concepts and help you master the addon!</sub></td>
  </tr>
</table>

These settings can also be activated through the [[FLIP Fluids Helper Menu|Helper-Menu-Settings]].

## FLIP Fluids Helper Menu

The [[FLIP Fluids Helper Menu|Helper-Menu-Settings]] contains helpful operators and settings to enhance your workflow. The Helper Menu can be found in the FLIP Fluids tab within Blender's sidebar area in the 3d viewport (expand with the hotkey '**N**').

![flip_fluids_sidebar](https://user-images.githubusercontent.com/4285191/188979556-0786cad3-574c-4ca9-9c15-181e9c5a0688.jpg)  
![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/875a05df-b9c8-412e-ba61-d1c9b26bc736)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Helper Sidebar</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the FLIP Fluids Helper Sidebar menu.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Panel Category</sub></b></td>
    <td align="left"  width="600px"><sub>Set the name of the helper toolbox tab (FLIP Fluids by default).<br>
        <b><i>Tips:</i></b> If you have many addons installed, the sidebar menu can become cluttered with many tabs. If this is the case, you may want to shorten the name of our helper menu, to <i>FF</i> for example. You may also insert the helper menu into an existing tab by using the same name as that tab. For example, setting the name to <i>Tool</i> will place our helper menu within Blender's <i>Tool</i> tab.</sub></td>
  </tr>
</table>

## Tabbed Domain Settings

The simulation _Domain_ object contains many settings to customize and control the simulation. Two domain settings view modes are offered in the preferences. The default view lists all of the settings in a vertical stack of panel categories. The tabbed view displays a single panel category at a time and the panel to display can be selected in the tab selection.

If you are new to the FLIP Fluids addon, we recommend the default view as this will match the UI more closely in many of the tutorials you may view. The tabbed view is a good choice if you are familiar with the FLIP Fluids addon domain settings and can be quicker to navigate to different settings categories. The tabbed mode can help reduce the amount of scrolling when searching for a setting.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/05de392c-0cf2-4e60-994b-0449bcc68471)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Tabbed Domain Settings</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the tabbed domain settings view. If enabled, domain panel categories will be displayed using a tab header selector. If disabled, the classic default view will display all domain panel categories in a vertical stack.</sub></td>
  </tr>
</table>

# Command Line Tools

Preferences related to the FLIP Fluids sidebar [[Command Line Tools|Helper-Menu-Settings#command-line-tools]].

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/f706f25e-fc1e-4176-8369-6ef4211e4ae0)

<table>
    <tr>
    <td align="right" width="200"><b><sub>Autosave Blend file before launching command line operators</sub></b></td>
    <td align="left"  width="600px"><sub>Command line operators require the Blend file to be saved for changes to take effect in the command line process. If enabled, the Blend file will be automatically saved when using command line operators so that manual saving is not necessary. Enabling this option is recommended to prevent accidental render issues.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Re-launch Bake After Crash</sub></b></td>
    <td align="left"  width="600px"><sub>When using the command line bake operator, if a bake fails due to a crash or an error, attempt to automatically re-launch and resume the baking process. This value is the maximum number of attempts that the addon will try to resume the baking process. Set to a value greater than 0 to activate.</sub></td>
  </tr>
</table>

# Sounds

![sounds_preferences](https://user-images.githubusercontent.com/4285191/188981370-2aab2280-7c6a-42e3-9dbf-475757f98c3c.jpg)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Play alarm after simulation finishes</sub></b></td>
    <td align="left"  width="600px"><sub>Play an alarm sound when the simulation baking process completes. The alarm will sound on both a successful bake as well as a bake where an error is encountered. This feature may not work correctly if a Blender crash is encountered.</sub></td>
  </tr>
    <tr>
    <td align="right" width="200"><b><sub>Test Alarm (operator)</sub></b></td>
    <td align="left"  width="600px"><sub>Click to test and play the alarm sound.</sub></td>
  </tr>
</table>

## Customize your own alarm sound

You can replace the sound file with your own custom alarm sound:
- Navigate to your Blender addons folder. The location of the addon files can be found in the _Addon Info > File_ section above.
- Place your sound file in the ```addons/flip_fluids_addon/resources/sounds/alarm/``` directory.
    - Not all file formats and encodings have been tested and support may be limited. Use the Ogg or Wav format if possible.
- Edit the ```sound_data.json``` file with a text editor and set the **filename** and **length** (in seconds).

![customize_alarm_sound](https://user-images.githubusercontent.com/4285191/188982819-513d814d-4ab1-4e7e-8483-889b4616ca3e.jpg)

# Experimental and Debug Tools

![image](https://user-images.githubusercontent.com/4285191/203869407-42400289-5db1-4ab5-914f-d89c2d4474d8.png)

## Developer Tools

Current bugs in Blender or stability issues in Blender can affect some features of the FLIP Fluids addon. Since these features are affected by an issue that is outside of our control, these features will be hidden by default. Some experimental addon features or newer features that are currently in a test-phase will also be hidden by default. Enable the developer tools option to unhide these features.

**Current Issues:** An open bug in Blender ([T88811 (03-jun-2021)](https://developer.blender.org/T88811)) that can cause frequent render crashes or incorrect renders will affect the following features of the FLIP Fluids addon and are hidden by default: 
- Rendering of surface, whitewater, or fluid particle attributes including color blending simulations and motion blur rendering.
    - These features are located in the _**Domain > Surface > Geometry Attributes**_ panel, _**Domain > Whitewater > Geometry Attributes**_ panel, _**Domain > Particles**_ panel, and in the _**Fluid**_ and _**Inflow**_ object properties.
    - [[See Domain Attributes documentation|Domain-Attributes-and-Data-Settings]] for more information on attributes in Blender.
- Rendering variable viscosity simulation features.
    - These features are located in the _**Domain > FLIP Fluid World > Viscosity**_ panel as well as in the _**Fluid**_ and _**Inflow**_ object properties.

**Workaround:** When using these features, rendering from the command line will be necessary to prevent this bug and for complete render stability. The FLIP Fluids sidebar helper menu contains command line tools to help you automatically set up and launch a command line render ([read more](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Helper-Menu-Settings#command-line-tools)).

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Developer Tools</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to unlock features that may be affected by issues related to known bugs in Blender, issues related to Blender stability, or addon features that are experimental or in a test phase.</sub></td>
  </tr>
</table>

## Engine Mode

The FLIP Fluids addon contains two versions of the simulation engine:
1. **The Debug Engine**: This engine is slightly slower, but is able to generate errors that may be helpful to us if you are experiencing a sudden crash during simulation.
2. **The Release Engine (default)**: This engine is faster, about 10% - 15% faster than the debug engine for medium to large simulations. However, this version of the engine may be unable to generate any errors after a simulation crash. If you are experiencing a persistent simulation crash at the same point in a simulation, this is likely a bug and you may be able to generate an error message by switching to the debug engine. You may also send us a .blend file that reproduces the crash to support[at]flipfluids.com and we would be glad to check it out!

Our FLIP Fluids simulation engine is incredibly stable and simulation crashes unrelated to hardware issues are quite rare. You will likely never need to switch to debug mode - this setting is mainly for the developers.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Engine Debug Mode</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to switch to using the debug version of the engine. When disabled, the faster release mode of the engine will be used. This value must be set before starting or resuming a bake.</sub></td>
  </tr>
</table>

## Allow Addon Directory Renaming

- Enables functionality to rename the addon folder from the default ```flip_fluids_addon``` name in the Blender addons directory.
- For advanced installation only. Can result in errors or incorrect behavior if misused.
- Directory name must not include special characters, including periods ('.').
- Can be used to install multiple versions of the FLIP Fluids addon alongside each other.
    - It is very important that only one version of the addon is ever enabled at any time, or errors and incorrect behavior can result.
    - To switch between versions, first disable the current version, enable the desired version, and either restart Blender or reload the .blend file.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Allow Addon Directory Renaming</sub></b></td>
    <td align="left"  width="600px"><sub>Enable to allow renaming of the default FLIP Fluids addon folder name.</sub></td>
  </tr>
</table>

## Save Blender Installation and Simulation Info to Blend File

If enabled, save information about your system hardware, Blender installation, and simulation setup into the Blend file. Saving this info into the Blend file helps improve turnaround time when requesting technical support and improves accuracy when diagnosing issues. To view the type of info that is saved, use the **Help > FLIP Fluids > Copy System & Blend Info** operator. If disabled, this info will be cleared upon the next save of your Blend file, but it may be required to provide additional items and info when requesting support.

## Technical Support Tools

This option enables features used by the developers to assist in technical support request but may also be useful to you during issue troubleshooting. If enabled, some of these features will be included as operators under the **[[FLIP Fluids sidebar > Technical Support Tools|Helper-Menu-Settings#technical-support-tools]]** menu.

# Mixbox Color Blending Plugin

The FLIP Fluids Mixbox plugin is an optional feature set that simulates the physically based mixing of colors to help you create vibrant multi-color simulations. Refer to the [[FLIP Fluids Mixbox Installation Instructions|Mixbox-Installation-and-Uninstallation]].

![mixbox_color_blending_plugin](https://user-images.githubusercontent.com/4285191/188985383-660de3c1-3531-4c5e-9e97-be8cae5fe421.jpg)

# FLIP Fluids Preset Library

The FLIP Fluids Addon preset scenes library package can now be installed into the [Blender Asset Browser](https://docs.blender.org/manual/en/latest/editors/asset_browser.html). This addon feature is currently in an initial test phase. Refer to the [[Preset Library Installation and Uninstallation Instructions|Preset-Library-Installation-and-Uninstallation]] for more information.

![image](https://user-images.githubusercontent.com/4285191/203870138-81d69123-f90c-4dbc-8241-c7c04e7da449.png)

# Help and Support

This section contains useful support links as well as operators to help [[report a bug|Guidelines-for-Reporting-Bugs-and-Issues]] to GitHub and for retrieving your system information. Reports can also be sent through the marketplace messaging systems or to support[at]flipfluids.com.

![help_and_support](https://user-images.githubusercontent.com/4285191/188985917-3bd859b4-618b-4f3f-8278-23ffaaf96b03.jpg)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Report a Bug (GitHub)</sub></b></td>
    <td align="left"  width="600px"><sub>This operator will open the <a href="https://github.com/rlguy/Blender-FLIP-Fluids/issues">FLIP Fluids GitHub issue tracker</a> and pre-fill the _New Issue_ form with your system and version information. Not all information may be found out depending on system and Blender version. A GitHub account is required to post on the issue tracker. This operator can also be found in the <i><b>Blender > Help > FLIP Fluids</b></i> menu.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Copy System & Blend Info</sub></b></td>
    <td align="left"  width="600px"><sub>This operator will copy information about your system hardware, Blender installation, Blend file, and simulation setup to the clipboard. Paste this info when sending us a message through the marketplace messaging systems, support[at]flipfluids.com, or elsewhere. Not all information may be found depending on system and Blender version. Some information is related to the current Blend file and is recommended to use within the Blend file that you are experiencing an issue. This operator can also be found in the <i><b>Blender > Help > FLIP Fluids</b></i> menu.</sub></td>
  </tr>
</table>

# Info and Links

Info and links about the FLIP Fluids addon and our social media pages.

![info_and_links](https://user-images.githubusercontent.com/4285191/188986096-62f10d3c-f2a1-4862-b3c6-d15a77081eb2.jpg)

- [[Documentation and Wiki|home]]
- [[Recommended Documentation Topics|home#the-most-important-documentation-topics]]
- [FLIP Fluids Homepage](https://flipfluids.com/)
- [Facebook](https://www.facebook.com/FLIPFluids/) | [Twitter](https://twitter.com/FLIPFluids) | [Instagram](https://www.instagram.com/flip.fluids) | [YouTube](https://www.youtube.com/FLIPFluids)

# Warnings and Errors

Some features of the FLIP Fluids addon may be affected by current bugs in Blender. If these features are detected as being used, an info box containing information, workarounds, and links will be displayed in the addon UI. These options can be enabled to dismiss these warning or errors and prevent them from being displayed.

![warnings_and_errors](https://user-images.githubusercontent.com/4285191/188988865-6117ccb2-4be0-4868-b0b8-560d44ad299e.jpg)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Dismiss render crash bug warnings</sub></b></td>
    <td align="left"  width="600px"><sub>Dismiss warnings in UI when features are enabled that can trigger a bug in Blender (<a href="https://developer.blender.org/T88811">T88811</a>) that can cause frequent render crashes or incorrect renders. The workaround to this issue is to render from the command line. See the <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Helper-Menu-Settings#command-line-tools">FLIP Fluids sidebar helper menu for tools to help automatically launch a cmd render.</a></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dismiss persistent data warnings</sub></b></td>
    <td align="left"  width="600px"><sub>Dismiss warning in the UI when the Cycles Persistent Data option is enabled. This render option is not compatible with the simulation meshes and can cause render crashes, incorrect renders, or static renders. The workaround to this issue is to render from the command line. See the <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Helper-Menu-Settings#command-line-tools">FLIP Fluids sidebar helper menu for tools to help automatically launch a cmd render.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Dismiss 'Export Animated Mesh' parented relation hint</sub></b></td>
    <td align="left"  width="600px"><sub>Dismiss hints about enabling the 'Export Animated Mesh' option in the FLIP object type UI when parented relations are detected. The 'Export Animated Mesh' option is required for any animation that is more complex than just keyframed loc/rot/scale or F-Curves, such as parented relations, armatures, animated modifiers, deformable meshes, etc. This option is not needed for static objects.</sub></td>
  </tr>
</table>