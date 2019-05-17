- [Stable Releases](Release-Notes#stable-releases)
- [Experimental Releases](Release-Notes#experimental-releases)

## Stable Releases

The next stable release (1.0.5) will coincide with the official stable release of Blender 2.80 planned for July 2019. Until the release of Blender 2.80, try out the [Experimental Releases](Release-Notes#experimental-releases) for the latest features and improvements!

- **version 1.0.4a (Aug 24 2018)**
    - Fixed bug that would cause holes (missing triangles) in the surface mesh ([issue #372](https://github.com/rlguy/Blender-FLIP-Fluids/issues/372))
    - Fixed bug that would cause missing chunks near the boundary of the surface mesh ([issue #376](https://github.com/rlguy/Blender-FLIP-Fluids/issues/376))
    - Fixed bug that would cause banding artifacts in the surface mesh ([issue #377](https://github.com/rlguy/Blender-FLIP-Fluids/issues/377))
    - Fixed bug where using world scaling would cause incorrect distribution of generated whitewater particles ([issue #373](https://github.com/rlguy/Blender-FLIP-Fluids/issues/373))
- **version 1.0.4 (Aug 09 2018)**
    - Added support for baking from the command line ([issue #329](https://github.com/rlguy/Blender-FLIP-Fluids/issues/329)) - [See Notes](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Baking-from-the-Command-Line)
    - Added debug functionality to visualize the true domain bounds ([issue #299](https://github.com/rlguy/Blender-FLIP-Fluids/issues/299))
    - Added functionality to restrict viewport/render fluid display from the 'FLIP Fluid' physics button ([issue #222](https://github.com/rlguy/Blender-FLIP-Fluids/issues/222))
    - Added Inflow option to constrain fluid inside of an inflow object to match the inflow emission velocity. Allows inflow to work when submerged ([issue #322](https://github.com/rlguy/Blender-FLIP-Fluids/issues/322)). Allows low velocity emission values to have the effect of slowing down inflow emission ([issue #90](https://github.com/rlguy/Blender-FLIP-Fluids/issues/90)) - [See Notes](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Inflow-Constrain-Fluid-Velocity-Additional-Notes)
    - Added volumetric water shader 'Water (volumetric)' courtesy of Grant Wilk of [Remington Graphics](https://remingtongraphics.net/)
    - Added optimization to skip frame calculations if time step is zero-length ([issue #350](https://github.com/rlguy/Blender-FLIP-Fluids/issues/350))
    - Fixed bug that would require reloading a scene if an invalid cache directory was set before baking ([issue #330](https://github.com/rlguy/Blender-FLIP-Fluids/issues/330))
    - Addon will now display popup error message when exporting a preset package to an invalid directory ([issue #320](https://github.com/rlguy/Blender-FLIP-Fluids/issues/320))
    - Fixed incorrect surface motion blur rendering method that would result in a hard edge of the surface mesh instead of a fully blurred edge ([issue #87](https://github.com/rlguy/Blender-FLIP-Fluids/issues/87))
    - Fixed bug that would trigger an error if a deformable inflow was located outside of the domain
    - Fixed UI issue to disable ability to insert keyframes into 'Hold Frame' option ([issue #340](https://github.com/rlguy/Blender-FLIP-Fluids/issues/340))
    - Removed 'Invert Surface-Contact Normals' option in 'FLIP Fluid Surface' settings. This option does not work as intended and is not useful.
    - Fixed bug where whitewater particles would be killed when boundary behaviour was set to 'Ballistic' ([issue #354](https://github.com/rlguy/Blender-FLIP-Fluids/issues/354))
    - Fixed bug where changes to whitewater particle scale would not be reloaded in the viewport ([issue #339](https://github.com/rlguy/Blender-FLIP-Fluids/issues/339))
    - Fixed bug where renaming Inflow/Fluid target object in outliner would not rename object in Inflow/Fluid settings ([issue #356](https://github.com/rlguy/Blender-FLIP-Fluids/issues/356))
    - Improved forward/backward compatibility of .blend files between addon versions
    - Improved performance of surface mesh generation
    - Improved compatibility with various Linux distributions
    - Removed GPU acceleration features. GPU methods have been entirely replaced with higher performance CPU methods.
    - Removed 'Enable Experimental Optimization Features' setting from Advanced panel. These features are no longer experimental and are now fully integrated into the fluid engine.
- **version 1.0.3 (Jun 01 2018)**
    - Added operator to preferences menu to check for version updates ([issue #314](https://github.com/rlguy/Blender-FLIP-Fluids/issues/314))
    - Added support for fluid surface motion blur rendering ([issue #87](https://github.com/rlguy/Blender-FLIP-Fluids/issues/87)) - [See Notes](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Motion-Blur-Support)
    - Fixed bug where editing a preset would display an error ([issue #301](https://github.com/rlguy/Blender-FLIP-Fluids/issues/301))
    - Fixed bug that prevented viscous fluids from sticking to obstacles
    - Fixed bug that caused 'Out of Memory' error when an Inflow or Outflow was located outside of the domain ([issue #316](https://github.com/rlguy/Blender-FLIP-Fluids/issues/316))
    - Fixed bug that would cause meshes to be misaligned if world scaling was enabled ([issue #315](https://github.com/rlguy/Blender-FLIP-Fluids/issues/315))
    - Fixed bug that caused mesh artifacts when 'GPU Features' was disabled ([issue #317](https://github.com/rlguy/Blender-FLIP-Fluids/issues/317))
- **version 1.0.2 (May 16 2018)**
    - Added support for OS X and Linux - [See Notes](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Operating-System-Support)
    - Fixed bug where addon would crash if Inflow/Outflow was outside of Domain
- **version 1.0.1 (May 04 2018)**
    - Added full preset library
    - Added full material library
    - Added functionality to invert fluid surface-obstacle interface normals
    - Fixed bug where stats could stop being processed ([issue #280](https://github.com/rlguy/Blender-FLIP-Fluids/issues/280))
    - Improved fluid particle stability

## Experimental Releases

Experimental releases will give you access to the latest updates and features, but these builds may contain bugs and lack documentation. Please let us know what you think of the experimental builds or notice any problems, we love to hear your feedback! 

The features and improvements in the experimental releases will be included in the next stable release. The next stable release (1.0.5) will coincide with the official stable release of Blender 2.80 planned for July 2019.

- **version 9.0.5.5 (May 17 2019)**
    - Try it out! This version is considered stable and 'production ready' as long as you are using Blender 2.79. [See Blender 2.80 known issues](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Frequently-Asked-Questions#known-issues).
    - Fixed addon errors in Blender 2.80 due to recent API change ([issue #448](https://github.com/rlguy/Blender-FLIP-Fluids/issues/448))
- **version 9.0.5.4 (May 09 2019)**
    - Try it out! This version is considered stable and 'production ready' as long as you are using Blender 2.79. [See Blender 2.80 known issues](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Frequently-Asked-Questions#known-issues).
    - This versions is NOT compatible with older FLIP Fluids cache directories. Please use a newly create cache directory when testing this version.
    - Added meshing options to remove parts of surface mesh near the domain boundary
    - Added meshing options to set offset for fluid-solid mesh interface
    - Added meshing feature to set a custom object as a meshing volume. Only fluid inside of this object will be meshed.
    - Added advanced option to enable particle jittering for surface particles ([issue #435](https://github.com/rlguy/Blender-FLIP-Fluids/issues/435))
    - Added option to skip re-exporting animated meshes
    - Added settings and option to set a custom baking frame range instead of using the timeline start/end values
    - Added a savestates feature which gives the ability to rollback a simulation and resimulate from an earlier frame
    - Added functionality to set a sheeting effect strength multiplier against individual obstacles
    - Added a 'Beginner Friendly Mode' to preferences that limits UI to only show the most basic and commonly used parameters
    - Fixed bug where custom particle drawing would not be reset after a cache reset ([issue #422](https://github.com/rlguy/Blender-FLIP-Fluids/issues/422))
    - Fixed bug that could cause a sudden Blender crash when using 'Enable Sheeting Effects' ([issue #425](https://github.com/rlguy/Blender-FLIP-Fluids/issues/425))
    - Fixed bug where custom logo icon would not be loaded ([issue #427](https://github.com/rlguy/Blender-FLIP-Fluids/issues/427))
    - Fixed bug where the intersection between inversed obstacles would be computed as solid instead of empty
    - Fixed issue where Blender could crash during animated mesh export ([issue #401](https://github.com/rlguy/Blender-FLIP-Fluids/issues/401))
    - Fixed bug where surface tension simulations could 'explode' ([issue #420](https://github.com/rlguy/Blender-FLIP-Fluids/issues/420))
    - Fixed Linux/MacOS bug where a simulation could stop in the middle of baking. Huge thanks to Christian Schwarz for helping us solve this issue!
    - Improved support and compatibility for loading .blend files created in older FLIP Fluids versions
    - Improved speed and stability of animated mesh export ([issue #401](https://github.com/rlguy/Blender-FLIP-Fluids/issues/401))
    - Performance improvements
    - Simulation stability improvements
- **version 9.0.5.3 (Feb 01 2019)**
    - Added support for missing features in Blender 2.80 ([issue #404](https://github.com/rlguy/Blender-FLIP-Fluids/issues/404))
    - Added sheeting effects feature to World panel ([Documentation](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-World-Settings#sheeting-effects))
    - Added 'Surface Tension Stability' parameter to World panel ([Documentation](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-World-Settings#surface-tension))
    - Misc material and preset library fixes
    - Fixed bug where particles could escape the domain and trigger an 'Out of Range' error ([issue #415](https://github.com/rlguy/Blender-FLIP-Fluids/issues/415))
    - Fixed precision error what could cause fluid meshes to be scaled incorrectly ([issue #414](https://github.com/rlguy/Blender-FLIP-Fluids/issues/414))
    - Fixed bug where debug information would be drawn when domain object is hidden or not on selected layer ([issue #416](https://github.com/rlguy/Blender-FLIP-Fluids/issues/416))
    - Fixed bug where estimated surface tension substeps could have a negative value ([issue #417](https://github.com/rlguy/Blender-FLIP-Fluids/issues/417))
    - Fixed bug where the 'Reload Frame' operator could ignore reloading a frame ([issue #419](https://github.com/rlguy/Blender-FLIP-Fluids/issues/419))
    - Fixed bug where simulation could crash when resuming a bake
    - Setting inflow 'Substep Emissions' to 0 will cause the inflow only emit fluid on the first substep of a frame ([Documentation](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Inflow-Object-Settings#parameters))
    - Updated surface tension parameter to a more appropriate/stable default value
    - Moved 'Surface Tension Safety Factor' to World panel as 'Surface Tension Accuracy' ([Documentation](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-World-Settings#surface-tension)
    - Obstacle 'Expand' setting now has small soft min/max value restrictions to guide users towards smaller values ([Documentation](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Obstacle-Object-Settings)
    - Improved collisions with animated obstacles
- **version 9.0.5.2 (Dec 24 2018)**
    - Fixed addon install error in Blender 2.80 due to API change ([issue #408](https://github.com/rlguy/Blender-FLIP-Fluids/issues/408))
    - Fixed 'Value must be greater or equal to zero' error that could be triggered if domain bounding box is too thin ([issue #397](https://github.com/rlguy/Blender-FLIP-Fluids/issues/397))
    - Fixed bug where deleted objects could be exported to the simulator ([issue #405](https://github.com/rlguy/Blender-FLIP-Fluids/issues/405))
    - Improved simulation handling of thin obstacles to prevent leaking
    - 'Check for Updates' operator now displays release notes for experimental versions
    - Performance improvements
- **version 9.0.5.1 (Dec 13 2018)**
    - Added support for Blender 2.80 ([issue #404](https://github.com/rlguy/Blender-FLIP-Fluids/issues/404))
    - Fixed bug where Blender could crash while rendering in Cycles with the viewport open ([issue #403](https://github.com/rlguy/Blender-FLIP-Fluids/issues/403))
    - Fixed bug where copper preset could be loaded as coffee preset
    - Added checkbox to Presets Panel to allow auto assigning presets
    - Updated default whitewater spray drag coefficient to add more drag to spray particles
    - Rolled back some stability improvements that were causing volume increase ([issue #326](https://github.com/rlguy/Blender-FLIP-Fluids/issues/326))
    - Meshing improvements
    - Performance improvements
- **version 9.0.5.0 (Nov 19 2018)**
    - Added feature to control amount of whitewater generated by Obstacle objects ([issue #385](https://github.com/rlguy/Blender-FLIP-Fluids/issues/385))
    - Added a surface tension solver ([issue #388](https://github.com/rlguy/Blender-FLIP-Fluids/issues/388))
    - Added new surface tension example scenes ([Documentation](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Example-Scene-Descriptions#surface-tension-examples))
    - Updated Whitewater panel UI with Basic/Advanced settings modes ([issue #384](https://github.com/rlguy/Blender-FLIP-Fluids/issues/384))
    - Fixed 'ResourceWarning' error when disabling and re-enabled addon
    - Fixed bug that would cause bumpy mesh artifacts on edges of domain ([issue #380](https://github.com/rlguy/Blender-FLIP-Fluids/issues/380))
    - Fixed bug where bake would continue to run after closing Blender ([issue #361](https://github.com/rlguy/Blender-FLIP-Fluids/issues/361))
    - Performance improvements
    - Simulation stability improvements
    
## Related Topics

- [[How do I download the FLIP Fluids addon from the Blender Market?|Frequently-Asked-Questions#how-do-i-download-the-flip-fluids-addon-from-the-blender-market]]
- [[How do I install the FLIP Fluids addon?|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Addon-Installation-and-Uninstallation]]
- [[How do I update the FLIP Fluids addon?|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Frequently-Asked-Questions#how-do-i-update-the-flip-fluids-addon-to-a-new-version]]