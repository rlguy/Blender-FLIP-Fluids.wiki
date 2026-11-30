This documentation topic will detail the settings, info, and links in the FLIP Fluids Preferences Menu. This menu can be found in Blender's Add-on preferences menu.

- [How do I find the FLIP Fluids Preferences Menu?](#how-do-i-find-the-flip-fluids-preferences-menu-)
- [Addon Info](#addon-info)
- [General Preferences](#general-preferences)
  * [UI Options](#ui-options)
    + [Tabbed Domain Settings](#tabbed-domain-settings)
    + [FLIP Fluids Helper Menu](#flip-fluids-helper-menu)
  * [Command Line Tools](#command-line-tools)
  * [Sounds](#sounds)
    + [Customize your own alarm sound](#customize-your-own-alarm-sound)
  * [Experimental and Extra Features](#experimental-and-extra-features)
    + [Save Blender Installation and Simulation Info to Blend File](#save-blender-installation-and-simulation-info-to-blend-file)
    + [Technical Support Tools](#technical-support-tools)
  * [Warnings and Errors](#warnings-and-errors)
- [Mixbox Installation](#mixbox-installation)
- [Presets Installation](#presets-installation)
- [Help and Support](#help-and-support)
- [Info and Links](#info-and-links)

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/4db0f0e0-38b5-4354-9bd1-1e9d5651364f)

# How do I find the FLIP Fluids Preferences Menu?

Navigate to the Blender Add-ons preferences with **Edit > Preferences** and select the **Add-ons** tab. You will be able to find the FLIP Fluids addon preferences by entering **FLIP Fluids** in the search box.

_**Shortcut:**_ Use the **Help > FLIP Fluids > FLIP Fluids Preferences** operator to quickly navigate to the addon preferences menu.

![preferences_shortcut](https://user-images.githubusercontent.com/4285191/188977261-246a7b39-f39d-4d03-be5c-80b0fc02c17d.jpg)

# Addon Info

This section is common to all addons and displays information about the installed addon. If you are sending us a message and are not sure which version of the addon you have installed, send us a screenshot of this info section. Feel free to send us a message at support[at]flipfluids.com anytime!

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/6e16c866-f1f1-4d4b-a8a5-f820f594decc)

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

# General Preferences

The **General** tab displays the main preferences settings of the FLIP Fluids addon.

<img width="721" height="466" alt="image" src="https://github.com/user-attachments/assets/770ddf6b-42fd-4c4a-bca7-44baacdcd83b" />

## UI Options

UI options to control how to display the Domain settings, documentation links, and the FLIP Fluids sidebar Helper Menu.

<img width="387" height="81" alt="image" src="https://github.com/user-attachments/assets/75e35ccf-5d08-4358-afb0-5a3ec904754e" />

### Tabbed Domain Settings

The simulation _Domain_ object contains many settings to customize and control the simulation. Two domain settings view modes are offered in the preferences. The default tabbed view displays a single panel category at a time and the panel to display can be selected in the tab selection. The older classic view lists all of the settings in a vertical stack of panel categories.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/a4f21b90-4b62-4bfb-9ac1-85fc2aba26d2)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Tabbed Domain Settings</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the tabbed domain settings view. If enabled, domain panel categories will be displayed using a tab header selector. If disabled, the classic default view will display all domain panel categories in a vertical stack.</sub></td>
  </tr>
</table>

### FLIP Fluids Helper Menu

The [[FLIP Fluids Helper Menu|Helper-Menu-Settings]] contains helpful operators and settings to enhance your workflow. The Helper Menu can be found in the FLIP Fluids tab within Blender's sidebar area in the 3d viewport (expand with the hotkey '**N**').

![flip_fluids_sidebar](https://user-images.githubusercontent.com/4285191/188979556-0786cad3-574c-4ca9-9c15-181e9c5a0688.jpg)  
<img width="387" height="81" alt="image" src="https://github.com/user-attachments/assets/729f598b-35b3-49c7-a081-d031cde4a30b" />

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

## Command Line Tools

Preferences related to the FLIP Fluids sidebar [[Command Line Tools|Helper-Menu-Settings#command-line-tools]].

<img width="384" height="96" alt="image" src="https://github.com/user-attachments/assets/ff13b8f4-709b-423a-bc54-11855722d492" />

<table>
    <tr>
    <td align="right" width="200"><b><sub>Autosave Blend file before launching command line operators</sub></b></td>
    <td align="left"  width="600px"><sub>Command line operators require the Blend file to be saved for changes to take effect in the command line process. If enabled, the Blend file will be automatically saved when using command line operators so that manual saving is not necessary. Enabling this option is recommended to prevent accidental render issues.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Linux Flatpak Compatibility</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, command line tools will launch Blender using the <flatpak run org.blender.Blender> command instead of using Blender's binary path. This option is only relevant and supported on Linux OS.<br>
<b>Notes and Limitations:</b> Due to the sandboxed nature of Flatpak installations of Blender, full command line tools compatibility may not be possible without additional system configurations. Command line tool operators rely on accessing either the <i>gnome-termal</i> and <i>sh</i>, or <i>xterm</i> programs within Blender in order to automatically launch the generated shell scripts. Due to sandboxing, it may not be possible to access these programs within Blender. In these cases where cmd features are not supported within a Flatpak installation, it will be required to use the copy command operators and manually paste the command into a terminal. Some cmd features will require access to the <i>flatpak</i> program in order to launch Blender instances, which may not be possible due to sandboxing. Permissions to access the <i>flatpak</i> program will be required to use these features.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Re-launch Bake After Crash</sub></b></td>
    <td align="left"  width="600px"><sub>When using the command line bake operator, if a bake fails due to a crash or an error, attempt to automatically re-launch and resume the baking process. This value is the maximum number of attempts that the addon will try to resume the baking process. Set to a value greater than 0 to activate.</sub></td>
  </tr>
</table>

## Sounds

![sounds_preferences](https://user-images.githubusercontent.com/4285191/188981370-2aab2280-7c6a-42e3-9dbf-475757f98c3c.jpg)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Play alarm after simulation finishes</sub></b></td>
    <td align="left"  width="600px"><sub>Play an alarm sound when the simulation baking process completes. The alarm will sound on both a successful bake as well as a bake where an error is encountered. This feature may not work correctly if a Blender crash is encountered. The alarm may not sound when running a command line bake depending on OS version and/or Blender version.</sub></td>
  </tr>
    <tr>
    <td align="right" width="200"><b><sub>Test Alarm (operator)</sub></b></td>
    <td align="left"  width="600px"><sub>Click to test and play the alarm sound.</sub></td>
  </tr>
</table>

### Customize your own alarm sound

You can replace the sound file with your own custom alarm sound:
- Navigate to your Blender addons folder. The exact location of the addon files can be found in the _Addon Info > File_ section above.
- Place your sound file in the ```extensions/user_default/flip_fluids_addon/resources/sounds/alarm/``` directory.
    - Not all file formats and encodings have been tested and support may be limited. Use the Ogg or Wav format if possible.
- Edit the ```sound_data.json``` file with a text editor and set the **filename** and **length** (in seconds).

![customize_alarm_sound](https://user-images.githubusercontent.com/4285191/188982819-513d814d-4ab1-4e7e-8483-889b4616ca3e.jpg)

## Experimental and Extra Features

<img width="374" height="73" alt="image" src="https://github.com/user-attachments/assets/e13c42d4-e0fd-49a6-81ff-51f75a74c12a" />

### Save Blender Installation and Simulation Info to Blend File

If enabled, save information about your system hardware, Blender installation, and simulation setup into the Blend file. Saving this info into the Blend file helps improve turnaround time when requesting technical support and improves accuracy when diagnosing issues. To view the type of info that is saved, use the **Help > FLIP Fluids > Copy System & Blend Info** operator. If disabled, this info will be cleared upon the next save of your Blend file, but it may be required to provide additional items and info when requesting support.

### Technical Support Tools

This option enables features used by the developers to assist in technical support request but may also be useful to you during issue troubleshooting. If enabled, some of these features will be included as operators under the **[[FLIP Fluids sidebar > Technical Support Tools|Helper-Menu-Settings#technical-support-tools]]** menu.

## Warnings and Errors

<img width="720" height="70" alt="image" src="https://github.com/user-attachments/assets/b4adbf67-c172-4c9c-a4e5-177d5d831e56" />

<table>
<tr>
    <td align="right" width="200"><b><sub>Dismiss 'Export Animated Mesh' parented relation hint</sub></b></td>
    <td align="left"  width="600px"><sub>Dismiss hints about enabling the 'Export Animated Mesh' option in the FLIP object type UI when parented relations are detected. The 'Export Animated Mesh' option is required for any animation that is more complex than just keyframed loc/rot/scale or F-Curves, such as parented relations, armatures, animated modifiers, deformable meshes, etc. This option is not needed for static objects.</sub></td>
  </tr>
</table>

# Mixbox Installation

The FLIP Fluids Mixbox plugin is an optional feature set that simulates the physically based mixing of colors to help you create vibrant multi-color simulations. Refer to the [[FLIP Fluids Mixbox Installation Instructions|Mixbox-Installation-and-Uninstallation]].

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/64dbdcad-b2c5-435b-980c-323af547616e)

# Presets Installation

The FLIP Fluids Addon preset scenes library package can now be installed into the [Blender Asset Browser](https://docs.blender.org/manual/en/latest/editors/asset_browser.html). This addon feature is currently in an initial test phase. Refer to the [[Preset Library Installation and Uninstallation Instructions|Preset-Library-Installation-and-Uninstallation]] for more information.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/ea74505e-af33-403a-bc79-458598523025)

# Help and Support

This section contains useful support links as well as operators to help [[report a bug|Guidelines-for-Reporting-Bugs-and-Issues]] to GitHub and for retrieving your system information. Reports can also be sent through the marketplace messaging systems or to support[at]flipfluids.com.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/1e7a1896-c9de-4de3-8e18-ebf9e71495ba)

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

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/5ca94ed1-cb6b-4d68-a026-402302d289fa)

- [[Documentation and Wiki|home]]
- [[Recommended Documentation Topics|home#the-most-important-documentation-topics]]
- [FLIP Fluids Homepage](https://flipfluids.com/)
- [Facebook](https://www.facebook.com/FLIPFluids/) | [Twitter](https://twitter.com/FLIPFluids) | [Instagram](https://www.instagram.com/flip.fluids) | [YouTube](https://www.youtube.com/FLIPFluids)
- [Discord Server](https://discord.gg/bNQPjmgt6k)