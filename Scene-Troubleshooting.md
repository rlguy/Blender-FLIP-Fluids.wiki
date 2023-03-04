This document will detail common scene and simulation problems and how they can be resolved. Related information may also be found in this documentation page: [[Frequently Asked Questions|Frequently-Asked-Questions]].

* [[Simulation baking is taking too long to compute!|Scene-Troubleshooting#simulation-baking-is-taking-too-long-to-compute]]
* [[Low CPU usage|Scene-Troubleshooting#low-cpu-usage]]
* [[Thin obstacles, leaking fluid|Scene-Troubleshooting#thin-obstacles-leaking-fluid]]
* [[Thick obstacles, leaking fluid, unexpected behaviour|Scene-Troubleshooting#thick-obstacles-leaking-fluid-unexpected-behaviour]]
* [[Large domain with a high resolution takes a long time to bake|Scene-Troubleshooting#large-domain-with-a-high-resolution-takes-a-long-time-to-bake]]
* [[Animated obstacle is static when running the simulation|Scene-Troubleshooting#animated-obstacle-is-static-when-running-the-simulation]]
* [[Simulation not generating enough whitewater (foam/bubble/spray)|Scene-Troubleshooting#simulation-not-generating-enough-whitewater-foambubblespray]]
* [[Whitewater particles are too large/small when rendered|Scene-Troubleshooting#whitewater-particles-are-too-largesmall-when-rendered]]
* [[Whitewater particles are not rendered when viewport shading is set to Rendered|Scene-Troubleshooting#whitewater-particles-are-not-rendered-when-viewport-shading-is-set-to-rendered]]
* [[Inflow will not fill up a tank when submerged|Scene-Troubleshooting#inflow-will-not-fill-up-a-tank-when-submerged]]
* [[Small inflow not emitting fluid (low resolution simulation)|Scene-Troubleshooting#small-inflow-not-emitting-fluid-low-resolution-simulation]]
* [[Mesh banding artifacts against curved obstacles|Scene-Troubleshooting#mesh-banding-artifacts-against-curved-obstacles]]
* [[Fluid behaviour changes when changing Frame Rate, Speed, or Substeps|Scene-Troubleshooting#fluid-behaviour-changes-when-changing-frame-rate-speed-or-substeps]]
* [[Fluid behaviour changes when increasing resolution|Scene-Troubleshooting#fluid-behaviour-changes-when-increasing-resolution]]
* [[Fast moving fluid disappears from simulation|Scene-Troubleshooting#fast-moving-fluid-disappears-from-simulation]]
* [[Volume Loss - Fluid amount shrinking|Scene-Troubleshooting#volume-loss---fluid-amount-shrinking]]
* [[Volume Loss - Fluid amount shrinking while liquid is settling|Scene-Troubleshooting#volume-loss---fluid-amount-shrinking-while-liquid-is-settling]]
* [[Simulator does not continue baking after increasing frame range|Scene-Troubleshooting#simulator-does-not-continue-baking-after-increasing-frame-range]]
* [[Difficulty achieving small scale fluid effects with small World Size|Scene-Troubleshooting#difficulty-achieving-small-scale-fluid-effects-with-small-world-size]]
* [[Simulation meshes are not appearing in the viewport and/or render|Scene-Troubleshooting#simulation-meshes-are-not-appearing-in-the-viewport-andor-render]]
* [[Blender often crashes suddenly or does not apply transforms while rendering|Scene-Troubleshooting#blender-often-crashes-suddenly-or-does-not-apply-transforms-while-rendering]]
* [[Blender crashes frequently while baking a simulation|Scene-Troubleshooting#blender-crashes-frequently-while-baking-a-simulation]]
* [[Export to Alembic cache is not exporting animated meshes|Scene-Troubleshooting#export-to-alembic-cache-is-not-exporting-animated-meshes]]

---

### Simulation baking is taking too long to compute!

High quality fluid simulations are known to take a long time to compute, but there are ways to optimize your simulation setup to maximize performance:
- Does your domain have a lot of empty space? Try resizing your domain to fit tightly around your fluid effect to maximize simulation detail and performance. This is the most common problem we see in simulation setups that are running slowly. See this documentation topic: [How large should I make my domain object?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Object-Settings#how-large-should-i-make-my-domain-object)
- Does your simulation contain a large volume of fluid? More fluid will lead to longer baking times. Reducing the volume of fluid in your domain will help speed up simulation times. Is simulating a deep pool of liquid necessary? Simulating a more shallow body of liquid is a common way to speed up your fluid simulation.
- Do your keyframe/animated objects contain a lot of geometry? Moving objects need to be re-computed every frame and substep of the simulation. If your moving objects contain a lot of geometry, this can greatly slow down simulation. Often we see animated objects that contain way more geometry detail than is necessary. A common workflow in simulation is to use simpler low detail objects for simulation and high detail objects for rendering.
- Are all of the enabled features necessary? Enabling the following features can add a lot to the simulation time
  - **Mesh Generation Subdivisions** - We usually recommend increasing the mesh subdivision level to 1 for a final simulation. This will take longer to generate but will result in a higher detail mesh. If you are just testing your simulation setup, set the subdivisions to 0 to speed up testing and iteration.
  - **Whitewater Solver** - Enabling whitewater simulation can often double the base simulation time.
  - **Viscosity solver** - There is a trick to simulate low viscosity fluids at no extra cost using the [[PIC/FLIP Ratio setting|Domain-Advanced-Settings#simulation-stability]].
  - **Surface tension and sheeting solver** - These features are usually only applicable to small scale fluid effects. Enabling these features in large scale fluid effects will add a lot of simulation time and the effect on the simulation will often not be very noticeable.
- Are you able to lower your domain resolution? Not all simulation effects need to be incredibly detailed. If you can get away with simulating at a lower resolution, this will help speed up baking.
- **Related topic on CPU usage and performance:** [[My CPU is running under 100% usage while simulating. Is this normal?|Frequently-Asked-Questions#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal]]

#### Exporting animated objects are taking a long time!

When any FLIP Fluid objects have the _Export Animated Mesh_ option enabled, the addon will need to export this animation frame by frame. Here are some reasons why this process could be taking a long time:
- Does your object need to be exported as an animated mesh? The _Export Animated Mesh_ option is only needed for objects that have animation more complex than than keyframed location/rotation/scale or f-curve animation, such as armatures or parented objects. The addon will be able export simple keyframed animation very quickly.
- Do your animated objects contain a lot of geometry? Excessive geometry can take more time to export. If your exported mesh sizes are a few megabytes each frame, this can really add up and take a long time to export! **Tip:** you can view detailed info on the export size and progress by enabling the [[Display Console Output (Debug panel)|Domain-Debug-Settings#misc-debug-settings]] option and opening the Blender System Console. This window can be opened on Windows with **Blender > Window > Toggle System Console** or on MacOS/Linux by launching Blender from the command line.
- Don't want to take the time to re-export when starting a new bake? If your animated object has already been exported and the motion hasn't changed, you can skip re-exporting this object by enabling the [[Skip animated mesh re-export|Domain-Simulation-Settings#settings-and-mesh-export]] option for the object.
- Is playback slow in your scene? To export animated meshes, Blender needs to evaluate and playback each frame using the rendered quality in order to fully evaluate the object meshes. If you have other baked data or objects in your scene that take a long time to evaluate, disabling these objects from loading (such as by disabling modifiers) will speed up playback, and thus will speed up animated mesh export.

---

### Low CPU usage

Refer to this topic on CPU usage and performance information: [[FAQ: My CPU is running under 100% usage while simulating. Is this normal?|Frequently-Asked-Questions#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal]]

---

### Thin obstacles, leaking fluid

Fluid leaking through thin obstacles is a common issue with FLIP simulations. The simulator uses particles to track where the fluid exists and if particles are moving quickly, they may clip through the walls of a thin obstacles and a collision won't be detected. The simulation works on a grid, and if the obstacle is too thin, it may not show up effectively on the simulation grid. This will cause fluid to slip through the obstacle. Some fixes for this include:

1. **Increase domain resolution ([[Simulation Panel|Domain-Simulation-Settings]])** - This will increase grid detail to help the object show up better on the simulation grid.
2. **Increase obstacle thickness** - A thicker obstacle will show up better on the simulation grid.
3. **Use a thick object for simulation and a thin object for rendering** - This will depend on what kind of animation you are trying to achieve.
4. **Reduce the CFL Safety Factor number ([[Advanced Panel|Domain-Advanced-Settings]])** - This will limit how far fluid can move in a time step and may prevent fluid from passing through the obstacle.

Related Resources:
- For the obstacle to work correctly within the simulator, the object geometry must be **[[Manifold|Manifold-Meshes]]**.
- See the first tip in our **[10 Tips to Improve Your FLIP Fluids Workflow in Blender](https://blendermarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow)** article/video for tips to debug issues with obstacle objects.
- Depending on our simulation scenario, you may be able to avoid all issues related to thin obstacle objects using the **[[Inverse Obstacle Workflow|Obstacle-Inverse-Workflow]]**.
- [[What is the domain simulation grid?|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]

---

### Thick obstacles, leaking fluid, unexpected behaviour

Make sure that your object mesh is **[[Manifold|Manifold-Meshes]]**.

See the first tip in our **[10 Tips to Improve Your FLIP Fluids Workflow in Blender](https://blendermarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow)** article/video for tips to debug issues with obstacle objects.

---

### Large domain with a high resolution takes a long time to bake

Consider making your domain smaller to fit tightly around your fluid effect. See this topic on [[how large your domain should be|Domain-Object-Settings#how-large-should-i-make-my-domain-object]].

---

### Animated obstacle is static when running the simulation

If your object has animation more complex than keyframed location/rotation/scale, you will need to enable the _Export Animated Mesh_ option (**[[Obstacle Settings|Obstacle-Object-Settings]]**).

---

### Simulation not generating enough whitewater (foam/bubble/spray)

1. **Increase domain resolution ([[Simulation Panel|Domain-Simulation-Settings]])** - In general, higher resolution simulations will produce higher detail and larger quantities of whitewater
2. **Increase Wavecrest Emission Rate ([[Whitewater Panel|Domain-Whitewater-Settings]])** - This will increase the amount of whitewater at wavecrests and will generally produce more foam particles. Try values in the range of _100 - 1000_.
3. **Increase Turbulence Emission Rate ([[Whitewater Panel|Domain-Whitewater-Settings]])** - This will increase the amount of whitewater in areas of high turbulence and will generally produce more bubble particles. Note that bubble particles rise to the surface and become foam, so this will also increase the amount of foam over time. Try values in the range of _100 - 1000_.
4. **Lower Min/Max Energy Speed ([[Whitewater Panel|Domain-Whitewater-Settings]])** - These are the minimum and maximum speeds of the fluid (in m/s) that will trigger whitewater generation. Set these to values appropriate to your domain size. By default, one Blender unit is equal to one meter. Note that large domains will generally have higher speed fluid and smaller domains will generally have lower speed fluid.

---

### Whitewater particles are too large/small when rendered

Adjust the whitewater particle scale in the **[[Display Settings|Domain-Display-Settings#whitewater-object-settings]]**.

---

### Whitewater particles are not rendered when viewport shading is set to _Rendered_

Whitewater particles are rendered using instanced particle geometry and are not loaded in the 3D viewport by default to keep the viewport responsive. 

Uncheck the _Hide particle in viewport_ setting in the **[[Domain > Display Settings > Whitewater Display Settings|Domain-Display-Settings#whitewater-object-settings]]** and reload the frame. This will make the particles visible in the 3D viewport.

![image](https://user-images.githubusercontent.com/4285191/219497614-a1881ca0-cb0b-4812-8ac0-6ef4713495fb.png)

---

### Inflow will not fill up a tank when submerged

See this document for how to use the Inflow **[[Constrain Fluid Velocity|Inflow-Object-Settings#parameters]]** setting to fill up a tank: **[[Creating a submerged pipe to fill a tank|Inflow-Constrain-Fluid-Velocity-Additional-Notes#creating-a-submerged-pipe-that-fills-a-tank]]**.

---

### Small inflow not emitting fluid (low resolution simulation)

If the domain resolution is low and the inflow mesh is small/narrow, fluid may not be emitted when baking the simulation. This is because inflow calculations are run on a grid where the [[domain resolution|Domain-Simulation-Settings#domain-resolution-settings]] defines how detailed the grid is ([[What is the simulation grid?|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]). If the domain resolution is too low, then calculations might not show up effectively on the grid and the inflow will not emit fluid. The solution is to either increase the size of the inflow mesh or increase the the simulation resolution.

The inflow thickness/size should be at least one voxel large to begin emitting fluid. _Tip_: You can visualize the domain grid by enabling the [[Display Grid setting in the Debug Panel|Domain-Debug-Settings#grid-display-settings]].

---

### Mesh banding artifacts against curved obstacles

The mesh generator uses a grid to convert particles to a triangle mesh. When thin layers of fluid are against an obstacle, the particles may not show up well on the meshing grid. Some fixes for this include:

1. **Increase surface subdivision level ([[Surface Panel|Domain-Surface-Settings]])** - This will create a finer mesh grid and generate a higher quality fluid mesh. This will also take more time to compute but the result is often worth the extra time.
2. **Increase particle scale ([[Surface Panel|Domain-Surface-Settings]])** - This will increase particle size when meshing. The particles will show up better on the meshing grid. This does not take much more time to compute, but your fluid surface may end up looking 'blobby'. Try values in the range of _1.30 - 1.50_.

---

### Fluid behaviour changes when changing Frame Rate, Speed, or Substeps

The simulation **[[Frame Rate|Domain-Simulation-Settings#frame-rate-and-time-settings]]**, **[[Speed or Timescale|Domain-Simulation-Settings#frame-rate-and-time-settings]]**, and **[[Substeps|Domain-Advanced-Settings#frame-substeps]]** are values that affect how often the simulator performs physics calculations. Changes in these values will affect the accuracy of the simulation, which can result in different simulation results between values.

The following changes will result in more frequent calculations, which will increase the accuracy of the simulation:

- Increasing **Frame Rate**
- Decreasing **Speed**
- Increasing **Substeps**

For more information, see the topic below, [[Fluid behaviour changes when increasing resolution|Scene-Troubleshooting#fluid-behaviour-changes-when-increasing-resolution]].

### Fluid behaviour changes when increasing resolution

Do your simulation results drastically change after increasing resolution? Unfortunately, this is caused by the nature of how fluid simulations (and many other types of simulations) are calculated. Increasing the accuracy of a simulation can affect the outcome, so this is something to keep in mind when working with simulations. 

Resolution is not the only factor that affects the accuracy of the simulation. The simulation frame rate, speed, and substeps ([What are substeps?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other)) which are settings that change how often the simulation performs simulation calculations will also affect accuracy.

Increasing resolution increases the level of physics detail and accuracy, and as accuracy is increased in the simulation, you may find that new splashes form, or that the improved physics detail alters the trajectory of a splash. How drastically a simulation changes can depend on what kind of effect your are simulating. In general, simulations with large thin splashes will change more drastically compared to simulations that involve the motion of large volumes of fluid.

It is a good workflow to mix in a few medium resolution tests to make sure your simulation is behaving to your liking before simulating the final result. Keep in mind that just doubling the resolution of a simulation results in over 8x the amount of calculations, which increases simulation accuracy by quite a bit. Running a very low resolution simulation as a preview, then going straight to a final high resolution quality simulation can leave you wondering why the simulation has changed so much. 

Related topic: Working with fluid simulations can require some iteration and testing. Check out these [[tips on how to optimize your simulation setup|Scene-Troubleshooting#simulation-baking-is-taking-too-long-to-compute]] so you can iterate on your effects quickly.

#### Side effects of changing simulation accuracy

Changes in simulation accuracy or changes in the frequency of simulation calculations can cause side effects in other simulation settings:

- Increasing  simulation accuracy: 
    - Generally results in a higher amount of viscosity experienced. See: [[Side effects that affect viscosity|Domain-World-Settings#side-effects-that-affect-viscosity]].
    - Generally results in a higher amount of friction experienced: See: [[Side effects that affect friction|Domain-World-Settings#side-effects-that-affect-friction]].
- Increasing calculation frequency:
    - Generally results in a higher amount of sheeting strength experienced. See: [[Side effects that affect sheeting|Domain-World-Settings#side-effects-that-affect-sheeting]].
    - Can result in less whitewater generation. See: [[Side effects that affect whitewater emission|Domain-Whitewater-Settings#side-effects-that-affect-whitewater-emission]].

---

### Fast moving fluid disappears from simulation

When fluid is moving quickly across the domain, the simulator may need to remove fluid particles from the domain in order to keep the simulation stable. If fluid is moving very quickly, such as from a high speed inflow, it is possible the the simulator may be required to remove all fluid particles in order to keep a stable simulation.

The fix for this issue is to allow the simulator to take more frame substeps in order to keep the simulation stable and to prevent loss of quick moving fluid. This can be done by **increasing the _Max Frame Substeps_ value in the [Advanced Panel](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#frame-substeps)**. Try setting this to a high value such as 50. The simulator will only take as many substeps as it needs to keep the simulator stable, so setting this to a higher value will not increase baking time more than is necessary.

*Explanation:** In order to keep the fluid simulation stable, the simulator limits the maximum distance a fluid particle can travel in a single substep. A particle is limited to only travelling a certain number of voxels ([CFL Condition Number](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#simulation-stability)) in a substep. If a particle is moving quickly, the simulator will take additional substeps in a frame to make sure a particle does not exceed the voxel distance limit. The _Max Frame Substeps_ value limits the total number of substeps the simulator is allowed to take per frame. If particles are moving at a speed that cannot be resolved within the maximum number of substeps, the particles will be removed. Since this 'speed limit' is related to the number of voxels, the speed will be related to the grid resolution and this issue will become more prevalent in higher resolution simulations. Note that if using a a small domain or world size will also make this issue more prevalent since in general, fluid will move faster across a small domain than a large domain. 

Related topic: [[What are substeps, and how do the min, max, and CFL parameters relate to each other?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]]

---

### Volume Loss - Fluid amount shrinking

Volume loss is a common issue in FLIP-based simulation systems. See this topic for more information and tips to prevent this type of issue: [[Limitations of the FLIP Fluids Addon: Volume and Mass Preservation|Limitations-of-the-FLIP-Fluids-addon#volume-and-mass-preservation]].

---

### Volume Loss - Fluid amount shrinking while liquid is settling

Does your liquid appear to lose volume when the liquid motion is calm or settling? For example, is the water level in a container lowering after an inflow stops adding liquid?

This type of issue may be caused by a side effect of how the simulator computes how many substeps to run per frame (Related topic: [[What are substeps?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]]). By default, the simulator will tend to run a lower number of substeps when there is a low amount of motion in the liquid, such as when the liquid is calm or settling. This can lower the level of accuracy of the physics calculations, which can result in volume loss.

The fix for this type of issue is to increase the **[[Domain > Advanced > Min Substeps|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#frame-substeps]]** value. This will force the simulator to run more substeps and produce a more accurate simulation. **Tip:** Running more substeps will require longer simulation times, so you may want to keyframe the _Min Substeps_ value higher at the point where the liquid begins settling.

https://user-images.githubusercontent.com/4285191/222864417-f2962cc3-3916-4a5d-b01d-c6299ce9169b.mp4

<br>

**How many _Min Substeps_ should I use?** This will depend on the situation, but a general guideline is to take a look at the **[[Domain > Stats > Frame Info panel|Domain-Stats-Settings#frame-info]]** and check how many substeps the simulator is typically running during a frame with high motion. The _Min Substeps_ value should be set to this number or higher.

![image](https://user-images.githubusercontent.com/4285191/222865826-a5e71856-0f12-4df3-aa4d-6b4c970094df.png)

For more information on volume loss, refer to this topic: [[Limitations of the FLIP Fluids Addon: Volume and Mass Preservation|Limitations-of-the-FLIP-Fluids-addon#volume-and-mass-preservation]].

---

### Simulator does not continue baking after increasing frame range

To update the simulation settings, such as frame range, you will need to tell the addon to re-export the settings. This can be done by enabling the _Update Settings on Resume_ checkbox (**[[Simulation Panel|Domain-Simulation-Settings#settings-and-mesh-export]]**).

---

### Difficulty achieving small scale fluid effects with small _World Size_

See our tips on **[[simulating small scale fluid effect|Domain-World-Settings#tips-on-simulating-small-world-sizes]]**.

---

### Simulation meshes are not appearing in the viewport and/or render

See these steps for troubleshooting this issue:

**1. Check that the viewport/render display modes are set correctly in the [[FLIP Fluid Display Settings panel|Domain-Display-Settings]]:**

![display_settings_modes](http://rlguy.com/blender_flip_fluids/images/wiki_general/display_settings_modes.jpg)

**2. Check that FLIP Fluid Domain is enabled for the viewport/render:**

![domain_display_enabled](http://rlguy.com/blender_flip_fluids/images/wiki_general/domain_display_enabled.jpg)

**3. Check that FLIP Fluid Meshes are enabled in the outliner for viewport/render:**

![outliner_display_settings](http://rlguy.com/blender_flip_fluids/images/wiki_general/outliner_display_settings.jpg)

**4. Verify that simulation geometry has been generated in the current frame by checking if there is mesh data in the [[FLIP Fluid Stats panel|Domain-Stats-Settings]]:**

![stats_panel_geometry](http://rlguy.com/blender_flip_fluids/images/wiki_general/stats_panel_geometry.jpg)

If there is no geometry generated when there should be, there may be issues unrelated to rendering. If you are still experiencing issues, feel free to contact us at support@flipfluids.com for [[Scene Troubleshooting Help|Guidelines-for-Requesting-Scene-Troubleshooting-Help]].

---

### Blender often crashes suddenly or does not apply transforms while rendering

#### Symptoms

- Crashes before or after a frame renders
- Incorrect object transforms (location/rotation/scale)
- Very large whitewater particles (icospheres)
- Rendering artifacts, animation flickering, incorrect shading

These issues can be caused by instability handling large meshes in the 3D viewport. At the moment the cause is understood to be a [design problem in Blender](https://developer.blender.org/T60094#723914).

See the following workarounds for your Blender version. These workarounds can be automatically set by activating the **[[Enable Stable Rendering|Domain-Display-Settings#render-tools]]** operator in the FLIP Fluid Display panel.

#### Blender 2.81 or later

The Blender interface **must be locked** during render to prevent render crashes (**Blender > Render > Lock Interface**). This is a requirement according to the Blender developers.

#### Blender 2.80

Stable and crash-free rendering is not possible due to a severe bug in Blender 2.80. Blender version 2.81 or higher is recommended. A workaround that can help improve stability is to lock the Blender interface during render (**Blender > Render > Lock Interface**).

#### Rendering from the command line

The most stable way to render large simulations is to render from the command line. The FLIP Fluids sidebar menu contains command line tool operators to help you automatically set up a command line render. See this document for instructions: **[[Rendering from the Command Line|Rendering-from-the-Command-Line]]**.

---

### Blender crashes frequently while baking a simulation

**_This issue has been fixed (~January 2023) and is no longer an issue when using the latest NVIDIA GeForce RTX Game Ready Driver._** If you are experiencing frequent baking crashes, this may be caused by a currently unknown issue. Please contacts us at support[at]flipfluids.com.

#### Symptoms

- ~Frequent baking crashes closing Blender, typically within a few frames of beginning or resuming a simulation.~
- ~Issue began appearing in October 2022 or early November 2022.~
- ~System containing a NVIDIA GeForce RTX series video card.~
- ~Issue occurs on all versions of Blender and the FLIP Fluids addon.~
- ~Issue occurs in all Blend files: older files, newly created files, example files.~

~This issue may be caused by a NVIDIA GeForce RTX "Game Ready Driver" compatibility issue that can cause frequent Blender crashes. The fix for this issue is to update your NVIDIA GeForce RTX drivers to the "Studio Driver" version: https://www.nvidia.com/en-us/geforce/drivers/~

~See [issue #599](https://github.com/rlguy/Blender-FLIP-Fluids/issues/599) for more information.~

---

### Export to Alembic cache is not exporting animated meshes

Short answers: 
- Fluid surface and whitewater meshes must contain a modifier for Blender recognize these objects as animated meshes for export.
- In Blender 2.8x or later, the Blender interface must be locked during export to prevent crashes (**Blender > Render > Lock Interface**).

For full details, see this documentation topic: **[[Alembic Export Support|Alembic-Export-Support]]**.