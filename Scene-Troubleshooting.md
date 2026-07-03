This document will detail common scene and simulation problems and how they can be resolved. Related information may also be found in this documentation page: [[Frequently Asked Questions|Frequently-Asked-Questions]].

* [[Simulation baking is taking too long to compute!|Scene-Troubleshooting#simulation-baking-is-taking-too-long-to-compute]]
* [[Low CPU usage|Scene-Troubleshooting#low-cpu-usage]]
* [[Render crashes or incorrect frame renders|Scene-Troubleshooting#render-crashes-or-incorrect-frame-renders]]
* [[Thin obstacles, leaking fluid|Scene-Troubleshooting#thin-obstacles-leaking-fluid]]
* [[Thick obstacles, leaking fluid, unexpected behaviour|Scene-Troubleshooting#thick-obstacles-leaking-fluid-unexpected-behaviour]]
* [[Large domain with a high resolution takes a long time to bake|Scene-Troubleshooting#large-domain-with-a-high-resolution-takes-a-long-time-to-bake]]
* [[Animated obstacle is static when running the simulation|Scene-Troubleshooting#animated-obstacle-is-static-when-running-the-simulation]]
* [[Simulation not generating enough whitewater (foam/bubble/spray)|Scene-Troubleshooting#simulation-not-generating-enough-whitewater-foambubblespray]]
* [[Whitewater particles are too large/small when rendered|Scene-Troubleshooting#whitewater-particles-are-too-largesmall-when-rendered]]
* [[Inflow will not fill up a tank when submerged|Scene-Troubleshooting#inflow-will-not-fill-up-a-tank-when-submerged]]
* [[Small inflow not emitting fluid (low resolution simulation)|Scene-Troubleshooting#small-inflow-not-emitting-fluid-low-resolution-simulation]]
* [[Mesh banding artifacts against curved obstacles|Scene-Troubleshooting#mesh-banding-artifacts-against-curved-obstacles]]
* [[Fluid behaviour changes when changing Frame Rate, Speed, or Substeps|Scene-Troubleshooting#fluid-behaviour-changes-when-changing-frame-rate-speed-or-substeps]]
* [[Fluid behaviour changes when increasing resolution|Scene-Troubleshooting#fluid-behaviour-changes-when-increasing-resolution]]
* [[Fast moving fluid disappears from simulation|Scene-Troubleshooting#fast-moving-fluid-disappears-from-simulation]]
* [[Volume Loss - Fluid amount shrinking|Scene-Troubleshooting#volume-loss---fluid-amount-shrinking]]
* [[Volume Loss - Fluid amount shrinking while liquid is settling|Scene-Troubleshooting#volume-loss---fluid-amount-shrinking-while-liquid-is-settling]]
* [[Difficulty achieving small scale fluid effects with small World Size|Scene-Troubleshooting#difficulty-achieving-small-scale-fluid-effects-with-small-world-size]]
* [[Simulation meshes are not appearing in the viewport and/or render|Scene-Troubleshooting#simulation-meshes-are-not-appearing-in-the-viewport-andor-render]]
* [[Simulation does not render with motion blur|Scene-Troubleshooting#simulation-does-not-render-with-motion-blur]]
* [[Baking errors: sqlite3 OperationalError type errors|Scene-Troubleshooting#baking-errors-sqlite3-operationalerror-type-errors]]

---

### Simulation baking is taking too long to compute!

See: [[Performance Notes and Tips > Simulation Optimization Tips|Performance-Notes-and-Tips#simulation-optimization-tips]].

---

### Low CPU usage

Refer to this topic on CPU usage and performance information: [[Performance Notes and Tips > Performance FAQ|Performance-Notes-and-Tips#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal]]

---

### Render crashes or incorrect frame renders

#### Symptoms

- Crashes before, during, or after a frame renders
- Incorrect object transforms (location/rotation/scale)
- Very large whitewater particles (icospheres)
- Rendering artifacts, animation flickering, incorrect shading

These issues can be caused by instability handling large meshes in the 3D viewport. At the moment the cause is understood to be a deep design issue in Blender. For complete render stability, rendering from the command line may be necessary as command line rendering is the most stable method of rendering in Blender. See this topic for more information: [[Why render from the command line?|Helper-Menu-Settings#why-render-from-the-command-line]]

The FLIP Fluids sidebar menu contains helpful tools to [[automatically launch a command line render|Helper-Menu-Settings#command-line-tools]] with the press of a button:

![image](https://github.com/user-attachments/assets/68d2a1a9-fa1b-4d7f-9f61-08c43563984c)

---

### Thin obstacles, leaking fluid

Fluid leaking through thin obstacles is a common issue with FLIP simulations. The simulator runs on a grid where the domain resolution controls how the domain box is split into a grid of voxels. Obstacles are handled by converting their geometry to a volume on the grid. If the obstacle is too thin, there may not be enough voxel coverage and the smaller details of the obstacle may not show up effectively on the grid. This can cause fluid to leak through the obstacle.

In most cases, the thinnest or smallest details of the obstacle should be at least 1 voxel thick in order to be resolved on the grid, but a thickness of at least 2 voxels is best to be fully resolved in all cases (Related topic: [[What is the domain simulation grid?|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]).

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/ee1a20b1-9752-4095-a954-6a4829ad328c)
<br><sub><i>Visualization of how an obstacle with thin walls is converted into a volume on a grid. On the left, a low resolution results in an incomplete volume due to low voxel coverage. On the right, a higher resolution results in a fully resolved volume.</i></sub>

There are two solutions for this type issue:

1. **Increase domain resolution ([[Simulation Panel|Domain-Simulation-Settings]])** - A domain with a higher resolution will help the obstacle show up better on the simulation grid due to increased voxel coverage, but this solution will take longer to simulate.
2. **Increase obstacle thickness** - An obstacle with thicker walls will show up better on the simulation grid at lower resolutions due to increased voxel coverage. When possible, this is the preferred solution as it does not add extra time to simulate. Tip: Use a thick object for simulation and the original thin object for rendering.

Related Resources:
- For the obstacle to work correctly within the simulator, the object geometry must be **[[Manifold|Manifold-Meshes]]**.
- See the first tip in our **[10 Tips to Improve Your FLIP Fluids Workflow in Blender](https://blendermarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow)** article/video for tips on visualizing how the obstacle is being treated by the simulator and how to debug issues with obstacle objects.
- Depending on your simulation scenario, you may be able to avoid all issues related to thin obstacle objects using the **[[Inverse Obstacle Workflow|Obstacle-Inverse-Workflow]]**.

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
4. **Lower Min/Max Energy Speed ([[Whitewater Panel|Domain-Whitewater-Settings]])** - These are the minimum and maximum speeds of the fluid (in m/s) that will trigger whitewater generation. Set these to values appropriate to your domain size. By default, one Blender unit is equal to one meter. Note that large domains will generally have higher speed fluid and smaller domains will generally have lower speed fluid. **Tip:** The default settings are often a good range for larger scale simulations within a 5m+ domain size. For smaller scale simulations, lower range values can help generate more whitewater.

Related topic: [[Whitewater Rendering Tips|Domain-Whitewater-Settings#whitewater-rendering-tips]]

---

### Whitewater particles are too large/small when rendered

Adjust the whitewater particle scale in the **[[Domain Display Settings|Domain-Display-Settings#whitewater-particle-display-settings]]**.

---

### Inflow will not fill up a tank when submerged

See this document for how to use the Inflow **[[Constrain Fluid Velocity|Inflow-Object-Settings#parameters]]** setting to fill up a tank: **[[Creating a submerged pipe to fill a tank|Inflow-Constrain-Fluid-Velocity-Additional-Notes#creating-a-submerged-pipe-that-fills-a-tank]]**.

---

### Small inflow not emitting fluid (low resolution simulation)

If the domain resolution is low and the inflow mesh is small/narrow, fluid may not be emitted when baking the simulation. This is because inflow calculations are run on a grid where the [[domain resolution|Domain-Simulation-Settings#domain-resolution-settings]] defines how detailed the grid is ([[What is the simulation grid?|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]). If the domain resolution is too low, then calculations might not show up effectively on the grid and the inflow will not emit fluid. The solution is to either increase the size of the inflow mesh or increase the the simulation resolution.

The inflow thickness/size should be at least one voxel large to begin emitting fluid. _Tip_: You can visualize the domain grid by enabling the [[Display Grid setting in the Debug Panel|Domain-Debug-Settings#grid-display-settings]].

[Video guide (timestamp 9:10)](https://youtu.be/NjV9C2NZy6c?si=Y4WmLsLvd29L_zrr&t=550)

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

### Difficulty achieving small scale fluid effects with small _World Size_

See our tips on **[[simulating small scale fluid effect|Domain-World-Settings#tips-on-simulating-small-world-sizes]]**.

---

### Simulation meshes are not appearing in the viewport and/or render

See these steps for troubleshooting this issue:

**1. Check that the viewport/render display modes are set correctly in the [[FLIP Fluid Display Settings panel|Domain-Display-Settings]]:**

![image](https://github.com/user-attachments/assets/03b399e9-df63-432d-a87e-b4a7506dfcb5)

**2. Check that FLIP Fluid Domain is enabled for the viewport/render:**

![domain_display_enabled](http://rlguy.com/blender_flip_fluids/images/wiki_general/domain_display_enabled.jpg)

**3. Check that FLIP Fluid Meshes are enabled in the outliner for viewport/render:**

![outliner_display_settings](http://rlguy.com/blender_flip_fluids/images/wiki_general/outliner_display_settings.jpg)

**4. Verify that simulation geometry has been generated in the current frame by checking if there is mesh data in the [[FLIP Fluid Stats panel|Domain-Stats-Settings]]:**

![image](https://github.com/user-attachments/assets/5b93d8ab-ee2e-45ce-9556-14a24c17e355)

If there is no geometry generated when there should be, there may be issues unrelated to rendering. If you are still experiencing issues, feel free to contact us at support@flipfluids.com for [[Scene Troubleshooting Help|Guidelines-for-Requesting-Scene-Troubleshooting-Help]].

**5. Test playback within a factory clean Blender environment:**

If the above steps do not show issue and playback within the viewport is still not working as expected, this could indicate a problem contained within the Blender userdata. In this case, playback should be tested within a factory clean environment to help isolate the issue. This test involves temporarily renaming the Blender userdata folder. More information and a guide on this test can be found here [[Create a Clean Installation of Blender|Addon-Installation-Troubleshooting#create-a-clean-installation-of-blender]].

If viewport playback is still not working correctly, this could indicate an unknown issue. If you are still experiencing issues, feel free to contact us at support@flipfluids.com for [[Scene Troubleshooting Help|Guidelines-for-Requesting-Scene-Troubleshooting-Help]].

---

### Simulation does not render with motion blur

Setting up motion blur rendering is a bit more involved than just enabling motion blur in the render settings. The FLIP Fluids addon contains tools to help you automatically set up motion blur rendering and for starting a stable motion blur render. 

See this topic for how to quickly set up your simulation for motion blur rendering: [[Domain Attribute and Data Settings > Motion Blur Rendering: Automatic Setup|Domain-Attributes-and-Data-Settings#motion-blur-rendering-automatic-setup]].

---

### Baking errors: SQLite3 OperationalError type errors

Possible error messages during simulation baking:
- `sqlite3.OperationalError: attempt to write a readonly database`
- `sqlite3.OperationalError: database is locked`
- `sqlite3.OperationalError: unable to open database file`

**Reason for error:** The addon requires managing and updating a database of geometry that is located in the simulation cache. These types of SQLite3 Operational Errors are rare and indicate that the addon has encountered an issue when attempting to accessing this database file. These types of errors are typically triggered when another system process is accessing or locking the database file, or when transferring the simulation cache to another system or OS that is running a different Blender version.

**Possible Solutions:**
- Ensure that the [[simulation cache directory|Domain-Cache-Settings#current-cache-directory]] is not located inside of a network storage or cloud storage folder (ex: Dropbox, Google Drive, OneDrive, iCloud Drive, Backblaze). Network or cloud storage applications may lock files in the cache directory during backup procedures, preventing the addon from accessing and updating the database file.
- Antivirus software may also lock files in the cache directory. If this is the case, try setting the cache directory to a location that is not being managed by antivirus software, or add a location to the antivirus allowlist.
- These types of errors can also be triggered when setting the cache directory to a location where Blender does not have permissions to write or modify files. If this is the case, try setting the cache directory to another location.
- If these errors are occurring after transferring the simulation cache to another system, this could indicate an issue related to a different OS or Blender version. The database file format may not always be compatible when transferring to another system or OS. If this is the case, deleting the cache or database file can be a solution:
    - To reset the cache and also delete the geometry database, enable the [[Domain > Cache > Free export files|Domain-Cache-Settings#cache-operators]] option and use the cache _Reset_ or _Free_ operator. If the addon is not able to delete the cache due to file access issues, manually delete the cache directory through your filesystem. Note: this will also delete the baked simulation.
    - To delete the geometry database file without deleting the baked simulation, manually delete the `cache_directory/export` directory through your filesystem.
