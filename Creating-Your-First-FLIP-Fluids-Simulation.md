- [Introduction](#introduction)
  * [Prerequisites](#prerequisites)
- [Creating Your First FLIP Fluids Addon Simulation](#creating-your-first-flip-fluids-addon-simulation)
  * [Step 1. Start a new Blend file](#step-1-start-a-new-blend-file)
  * [Step 2. Create the FLIP Fluids Domain object](#step-2-create-the-flip-fluids-domain-object)
  * [Step 3. Create a FLIP Fluids Inflow object](#step-3-create-a-flip-fluids-inflow-object)
  * [Step 4. Create a FLIP Fluids Obstacle object](#step-4-create-a-flip-fluids-obstacle-object)
  * [Step 5. Run the simulation](#step-5-run-the-simulation)
- [Modifying Your First FLIP Fluids Addon Simulation](#modifying-your-first-flip-fluids-addon-simulation)
- [Example 1: Smooth Viscous Liquids](#example-1--smooth-viscous-liquids)
  * [Introduction](#introduction-1)
  * [Step 1. Enable the Viscosity Feature](#step-1-enable-the-viscosity-feature)
  * [Step 2. Smoothing the Fluid Surface](#step-2-smoothing-the-fluid-surface)
  * [Step 3. Enable the Surface Tension Feature](#step-3-enable-the-surface-tension-feature)
  * [Step 4. Increasing Resolution and Simulation Detail](#step-4-increasing-resolution-and-simulation-detail)
      - [A note on increasing resolution](#a-note-on-increasing-resolution)
- [Example 2: Thick Viscous Liquids](#example-2--thick-viscous-liquids)
  * [Introduction](#introduction-2)
  * [Step 1. Adjust Simulation Settings](#step-1-adjust-simulation-settings)
  * [Step 2. Add Friction to the Obstacle](#step-2-add-friction-to-the-obstacle)
  * [Step 3. Increasing resolution to prevent mesh flickering](#step-3-increasing-resolution-to-prevent-mesh-flickering)
  * [Step 4. Using a Cylinder Inflow to Prevent Stuttering](#step-4-using-a-cylinder-inflow-to-prevent-stuttering)
- [Conclusion](#conclusion)
  * [What to Try Next?](#what-to-try-next)

# Introduction

In this guide, you will learn how to create a basic fluid simulation scene using the FLIP Fluids addon. In this simple scene, we will show you how to create a FLIP Fluid Domain, add an Inflow object that emits fluid, and add a solid Obstacle that the fluid can interact with. We will also show you some basic modifications to the simulation settings that affect how the liquid will look and behave, and how to solve common issues that you may encounter.

At the end of each step of this guide, a Blend file will be supplied just in case you get stuck on a step or lose progress though the guide.

This guide will cover just a small number of settings in the FLIP Fluids addon. Our video guides and tutorials cover many more topics, concepts, and tips for how to use the FLIP Fluids addon. Check out our [[Video Learning Series|Video-Learning-Series]]!

## Prerequisites

To follow this guide effectively, you will need:

- An installation of Blender.
    - [Download Blender here](https://www.blender.org/download/).
- A basic understanding of how to use Blender and the user interface.
- [[An installation of the FLIP Fluids addon|Addon-Installation-and-Uninstallation]].
    - This guide is also compatible with the free [[FLIP Fluids Demo addon|FLIP-Fluids-Demo-Addon]].

# Creating Your First FLIP Fluids Addon Simulation

Lets get started! In this guide, we will mainly be focusing on interacting with the following areas of the Blender user interface:

1. **The 3D Viewport** - For adding, selecting, and manipulating scene objects.
2. **The Physics Properties Panel** - For interacting with the FLIP Fluids addon simulation settings.

    - ![blender_interface](https://user-images.githubusercontent.com/4285191/188005669-3fb02bf9-8ab4-45b5-8850-d3a13494183e.jpg)

## Step 1. Start a new Blend file

First, we will start off with opening a new Blend file. We will save this file as _**my_first_simulation.blend**_. Saving the Blend file is not necessary, but will ensure we don't lose any simulation progress if we accidentally close the .blend file.

## Step 2. Create the FLIP Fluids Domain object

Next, we will create the simulation _**Domain**_ object. The simulation domain is the volume where the fluid will be simulated. Fluid cannot exist outside of the domain object. The domain object must be cuboid shaped and aligned to the Blender x/y/z axis'.

1. **Select the default cube**
    - We will use this cube object as our domain. If your scene does not have a default cube, create a cube and select it.
    - To keep our scene organized, let's rename this object to _**Domain**_.

    - ![select_default_cube](https://user-images.githubusercontent.com/4285191/188007030-9f176c5a-b4b7-45fa-8e6b-a5cb027d8738.jpg)

2. **Set this object as a FLIP Fluid object**
    - In the _**Physics Properties**_ panel, click the _**FLIP Fluid**_ button. This will set the selected object as a FLIP Fluid simulation object.

    - ![add_flip_fluid_object](https://user-images.githubusercontent.com/4285191/188007598-3af1b65e-10f3-46f4-bac1-a9b19734deba.jpg)

3. **Set FLIP Fluid object type to Domain**
    - In the _**Type**_ dropdown list, select _**Domain**__. This will activate the object as a domain object. 
    - The physics panel will now contain many panels and settings to control the simulation. We will only need to focus on small number of these settings in this guide.

    - ![set_flip_fluid_domain](https://user-images.githubusercontent.com/4285191/188008449-489b98a3-834b-4cc3-8e7a-cbefcbbe8662.jpg)

4. **Set Domain Size and Location**
    - Now We will scale the domain object to the size we want. Let's scale the domain to be twice as large and move the domain so that the floor is touching the Z origin.
    - In this example, we have used _**scale = (x=2, y=2, z=2)**_ and _**location = (x=0, y=0, z=2)**_. Inside of the simulator, each Blender unit is considered to be 1 meter wide by default. The domain object in this example is 4 Blender units long, so the simulation size will be 4 meters long.

    - ![scale_and_move_domain](https://user-images.githubusercontent.com/4285191/188009758-3458552a-8258-430b-8bf0-a58c8566102a.jpg)

    - The exact physical dimensions and other properties of the of the simulation grid can be viewed in the _**Domain > FLIP Fluid Simulation > Grid Info**_ section. For more information and an explanation about the simulation grid, hover over the **?** icons for tooltips or visit the [[Domain Simulation Grid documentation|Domain-Simulation-Settings#grid-info]].

    - ![simulation_grid_info](https://user-images.githubusercontent.com/4285191/188011129-61437b03-973c-47dc-858c-7d4e969dc273.jpg)

Now we have finished creating our domain object.

**Blend File: [my_first_simulation_step_2.blend](https://www.dropbox.com/s/fgrdjjcswxsvnj3/my_first_simulation_step_2.blend?dl=1)**

## Step 3. Create a FLIP Fluids Inflow object

Next, we will create an _**Inflow**_ object. Inflow objects continuously emit fluid into the simulation domain. In this example, our inflow object will be spherical in shape. We will place the inflow object near the top of the domain and tell it to emit fluid downwards.

1. **Create an Icosphere object**
    - We will start by creating a new Blender Icosphere object that will act as our inflow. We will scale the object smaller place the object near the top of the domain.
    - In this example, we have used _**scale = (x=0.25, y=0.25, z=0.25)**_ and _**location = (x=0, y=0, z=3.5)**_.
    - To keep our scene organized, let's rename this object to _**Inflow**_.
    - ![add_icosphere](https://user-images.githubusercontent.com/4285191/188012985-3c157390-0161-4ca1-8d6a-debd461d1e9b.jpg)

2. **Set this object as a FLIP Fluid Inflow object**
    - Similarly to how we created the domain, we will select the Inflow object and then click the _**FLIP Fluid**_ button. This time, instead of setting the type as Domain, we will set the _**Type**_ to _**Inflow**_. The physics panel will now contain settings to configure the inflow object.
    - ![set_flip_fluid_inflow](https://user-images.githubusercontent.com/4285191/188013454-488ce56f-b669-4187-8909-f9cd4e373978.jpg)

3. **Set the direction of the inflow object**
    - By default, the inflow will emit fluid and drop it in the direction of gravity. We want to have the inflow emit fluid downwards a bit more quickly and we will do this by setting the _**Inflow Velocity**_ vector. 
    - In our example, the floor of the domain is in the _**Z-**_ direction, so we will set the _**Z**_ component of the _**Inflow Velocity**_ vector to a negative value of _**-2.0**_. Inflow velocity values are in units of meters per second (m/s).
    - ![set_inflow_velocity](https://user-images.githubusercontent.com/4285191/188014399-3b9600e6-99e6-4a99-b884-710a930b7f76.jpg)

Now we have finished creating our Inflow object.

**Blend File: [my_first_simulation_step_3.blend](https://www.dropbox.com/s/hsatnzn5eq8v97g/my_first_simulation_step_3.blend?dl=1)**

## Step 4. Create a FLIP Fluids Obstacle object

Next, we will create an **Obstacle** object. Obstacle objects act as solids for the fluid to interact with. In this example, our obstacle object will be spherical dome placed off-center at the domain floor.

1. **Create an icosphere object**
    - We will start by creating a new Blender Icosphere object that will act as our obstacle. We will want this object to be fairly smooth, so we will set the subdivisions to **5** in the _**Add Ico Sphere**_ properties. 
    - We will double the scale and place the object closer to one of the bottom corners of the domain. We will position the object so just a smaller portion of the sphere pokes through the domain floor. This will be our dome. 
    - In this example, we have used _**scale = (x=2, y=2, z=2)**_ and _**location = (x=0.5, y=0.5, z=-0.5)**_.
    - To keep our scene organized, let's rename this object to _**Obstacle**_.
    - ![add_icosphere_obstacle](https://user-images.githubusercontent.com/4285191/188016025-51f529a2-5c87-45f7-b1e2-fd02a9590323.jpg)

2. **Set the object as a FLIP Fluid Obstacle object**
    - Similarly to how we created the Inflow, we will select the Obstacle object and then click the _**FLIP Fluid**_ button. This time, instead of setting the type as Inflow, we will set the _**Type**_ to _**Obstacle**_. The physics panel will now contain settings to configure the obstacle object. We will just leave these settings as is.
    - ![set_flip_fluid_obstacle](https://user-images.githubusercontent.com/4285191/188016727-6d63369b-dc16-4a04-bdd9-badaf9048784.jpg)

Now we have finished creating our Obstacle object.

**Blend File: [my_first_simulation_step_4.blend](https://www.dropbox.com/s/j73lilveod5ln9k/my_first_simulation_step_4.blend?dl=1)**

## Step 5. Run the simulation

Next, we will run our simulation! This process is called _**Baking**_. The simulator will _**Bake*__ the fluid into an animated sequence of meshes that will become our fluid surface. Depending on how complex and detailed a simulation is, the baking time may range from a few minutes to many hours. Most of the simulations we will be running in this guide are simple with a low level of detail, so the baking process for these simulation should not take longer than a few minutes.

1. **Set the frame range**
    - By default, the simulator will bake the range of frames that are set in the Blender timeline. For now we will just leave these to the default values of _**Start=1**_ and _**End=250**_ for this guide.
    - ![blender_timeline](https://user-images.githubusercontent.com/4285191/188017915-a07d2c48-a356-4dd6-a623-f4eb4192e60d.jpg)

2. **Begin baking the simulation**
    - Select the Domain object to display the domain settings in the physics panel. Click the _**Bake**_ operator to begin baking the simulation.
    - ![start_bake_operator](https://user-images.githubusercontent.com/4285191/188018657-3d3fe632-dd65-4811-9c9b-cabb66181ded.jpg)

3. **Wait for the simulation to finish baking**
    - While you are waiting for the simulator to finish baking, let's take a look at and try out some of the baking features of the FLIP Fluids addon!
    - While the simulation is baking, you can play/scrub through the timeline to see how the simulation is progressing.
    - ![baking_scrub_timeline](https://user-images.githubusercontent.com/4285191/188019178-c72e9281-b313-4303-ab7f-2dd5a6ca8c56.jpg) 
    - The bake operator will display the percentage of the simulation that has been completed, the number of frames processed, and the most recent timeline frame that the simulator has finished.
    - ![bake_operator_progress](https://user-images.githubusercontent.com/4285191/188019882-51dd1c00-01e6-4049-aa92-84f51f8241b4.jpg)
    - You can stop/pause the simulator at any time.
    - ![stop_baking](https://user-images.githubusercontent.com/4285191/188020140-ea17e4d1-12a3-42be-9512-6c3f4103500e.jpg)
    - And resume baking at a later time. You can change most simulation settings before resuming the simulation.
    - ![resume_baking](https://user-images.githubusercontent.com/4285191/188020466-3bdfcf5a-8959-462c-b1d7-1ba34dfa658e.jpg)
    - You can even change the simulation settings and resume the simulation from an earlier frame. See the [[Savestates documentation|Domain-Simulation-Settings#savestates]] for more details.
    - ![resume_from_savestate](https://user-images.githubusercontent.com/4285191/188021067-b696b4fe-5297-400e-886c-a18b340d0fd0.jpg)
    - Or if you want to start over, you can use the _**Reset**_ operator to clear the simulation. This operator will give you a confirmation warning and once the simulation is reset, the simulation will have been deleted permanently.
    - ![reset_bake](https://user-images.githubusercontent.com/4285191/188021575-bcf8e88b-4595-45e2-b98b-15a8097aefe0.jpg)
    - The baked simulation results are stored in an external directory called the _**cache**_. Expand the the _**Domain > FLIP Fluid Cache**_ panel to view the current caching location and other settings. See the [[FLIP Fluid Cache documentation|Domain-Cache-Settings]] for more details.
    - By default, if the Blend file is saved before running a simulation, the cache directory will be named according to your Blend file name and located in the same location as your Blend file. Similar to other caching systems in Blender, if you move your Blend file, you will also want to move the cache directory. Alternatively, you may also set a specific cache directory location or load another cache by using the file selector icon.
    - ![cache_directory](https://user-images.githubusercontent.com/4285191/188022640-51b620b6-47ae-4a43-9967-9d7e82135e86.jpg)
    - While your simulation is running, or after it has finished, you can view statistics about the simulation for either the entire cache or a specific frame by expanding the _**Domain > FLIP Fluid Stats**_ panel. See the [[FLIP Fluid Stats documentation|Domain-Stats-Settings]] for more details.
    - ![flip_fluid_stats](https://user-images.githubusercontent.com/4285191/188023149-6ab5bb01-5b73-4ce1-8578-d1cb23b499ed.jpg)

**Congratulations!** You have just run your first FLIP Fluids simulation! It's not perfect and doesn't look too impressive, but this is just a simple example and a good start. In the next section, we will look at ways we can modify and improve our simple simulation scene to create different types of liquids.

![my_first_simulation_complete](https://user-images.githubusercontent.com/4285191/188024579-5106cc8b-5869-43b9-a4d2-b153f1b21144.jpg)

**Blend File: [my_first_simulation_step_5.blend](https://www.dropbox.com/s/5fjky0cqfl6jgij/my_first_simulation_step_5.blend?dl=1) | [Example Animation](https://user-images.githubusercontent.com/4285191/188025204-38282929-98cf-4791-9e41-694ad065a6b6.mp4)**

# Modifying Your First FLIP Fluids Addon Simulation

In this section we will guide you through some simple modifications to your simulation settings to improve on your first simulation and show you how to create different types of liquids.

# Example 1: Smooth Viscous Liquids

Let's build upon the _**my_first_simulation.blend**_ simulation setup and try out the viscosity feature! In this example, we'll show you how start with a basic viscosity simulation and incrementally transform it into a smooth flowing liquid paint by using basic features of the simulator.

![smooth_viscous_liquid_progress](https://user-images.githubusercontent.com/4285191/188225875-a27c2f1c-517b-4e60-afd7-1b71e807c0ea.jpg)

## Introduction

Viscosity in this simulator is a value that controls the liquid's resistance to flow. Our previous simulation had a lot of motion and was a bit chaotic. Adding some viscosity to the liquid creates internal friction within the liquid that has the effect of making the fluid look '_thin_' like oil or paint at low viscosity values or look '_thick_' like honey or molasses at higher viscosity values. Learn more about viscosity in the [[World > Viscosity documentation|Domain-World-Settings#viscosity]].

Our goal in this section will be to create a smooth liquid with a low viscosity that looks like flowing paint. We'll begin where we left off in the _**my_first_simulation.blend**_ guide. The final step of the previous simulation setup can be downloaded here: **[my_first_simulation_step_5.blend](https://www.dropbox.com/s/5fjky0cqfl6jgij/my_first_simulation_step_5.blend?dl=1)**.

In this setup we will set the Blender timeline range to _**Start=1**_ and _**End=120**_ to speed up baking, but you can set the frame range to be as short or as long as you like.

## Step 1. Enable the Viscosity Feature

1. **Open the Domain FLIP Fluid World panel**
    - Select the Domain object and expand the _**FLIP Fluid World**_ panel.
    - The World panel contains settings related to the physical properties of the liquid and how it will behave within the domain. Learn more in the [[Domain World Settings documentation|Domain-World-Settings]].
    - ![open_world_panel](https://user-images.githubusercontent.com/4285191/188203651-8dd9fa32-eef2-4755-9cf8-cb567fb6fd32.jpg)

2. **Enable and set the liquid viscosity**
    - Expand the _**Viscosity**_ menu and activate the _**Enable Viscosity**_ checkbox.
    - The default viscosity value of 5 will likely be too thick for a liquid that should look like paint. Let's try setting the _**Base**_ viscosity to a value of _**0.01**_.
    - ![enable_set_viscosity](https://user-images.githubusercontent.com/4285191/188204904-48fe2b36-78c3-40d9-9ee8-c0f1ca1317ef.jpg)

3. **Open the FLIP Fluids sidebar helper menu**
    - The FLIP Fluids addon includes a sidebar helper menu that contains common operators, settings, and tools to help you set up, run, and render your simulation. This step and menu is optional to use, but can be convenient to use in your workflow. For example, this sidebar menu contains a _Bake_ operator at the top that you may use instead of scrolling up and down through the domain settings and can also be used when the domain is not selected.
    - To open the Blender sidebar, press the hotkey _**N**_ or click this small arrow icon in the upper right corner of the viewport:
    - ![expand_sidebar](https://user-images.githubusercontent.com/4285191/188206284-48e7cedc-6608-4dcc-9b70-930d10a93512.jpg)
    - To display the FLIP Fluids addon sidebar, select the _**FLIP Fluids**_ tab.
    - ![flip_fluids_sidebar](https://user-images.githubusercontent.com/4285191/188206598-07d2b1be-b075-498b-b93a-f7e29d9424fd.jpg)
    - Learn more about this sidebar menu in the [[FLIP Fluids Helper Menu documentation|Helper-Menu-Settings]].

4. **Bake the Simulation**
    - Let's begin baking the simulation using the sidebar _**Bake**_ operator to see how the simulation looks. Reset the bake if needed.
    - ![bake_simulation_sidebar](https://user-images.githubusercontent.com/4285191/188207636-6dcfd3ce-a01a-41c3-a6ff-9b0fdcc2c8ba.jpg)

5. **Result** 
    - The baked simulation looks okay, but does not look necessarily like paint. The viscous motion looks alright, but fluid surface looks '_bumpy_' or ' _chunky_', not really like a smooth flowing paint liquid at all. In the following sections we will show you ways to improve on this result.
    - ![smooth_viscous_liquid_result_step_1](https://user-images.githubusercontent.com/4285191/188209429-5db38746-0472-40b8-b480-35212766ab1e.jpg)

**Blend File: [my_first_simulation_smooth_viscous_liquid_step_1.blend](https://www.dropbox.com/s/vamud1s7gnon9pz/my_first_simulation_smooth_viscous_liquid_step_1.blend?dl=1) | [Viewport Animation](https://user-images.githubusercontent.com/4285191/188209308-f105a6f5-ac6f-4cfd-91f4-021821391734.mp4)**

## Step 2. Smoothing the Fluid Surface

1. **Access the fluid surface smooth modifier**
    - The Blender _**Smooth Modifier**_ can be used to add some smoothing to the geometry of objects. The FLIP Fluids surface mesh object is automatically set up with a smooth modifier as smoothing is commonly used in liquid simulations.
    - To access the smooth modifier, select the _**fluid_surface**_ object and select the _**Modifier Properties**_ tab.
    - ![fluid_surface_smooth_modifier](https://user-images.githubusercontent.com/4285191/188210883-6d4038ed-a5ff-4c64-af02-78169614d9c9.jpg)

2. **Increase Smooth Modifier Settings**
    - By default, the smooth modifier will be set to add no amount of smoothing to the surface mesh.
    - The amount of smoothing can be adjusted with the _**Factor**_ and _**Repeat**_ values. The values used will depend on the effect and desired results, but in general a larger repeat value will be needed for meshes that have denser polycounts such is in higher detailed simulations. Adjusting the modifier values do not require re-baking the simulation, so it is quick and easy to experiment with the values.
    - In this example we have set _**Factor = 1.5**_ and _**Repeat = 8**_.
    - ![fluid_surface_smooth_modifier_values](https://user-images.githubusercontent.com/4285191/188212227-db31dff3-451d-4e58-ad64-6ef94e9ed6c1.jpg)

5. **Result** 
    - The surface is certainly smoother than the last result and is starting to looking more like liquid paint, but there are still some problems. It would be a lot nicer if the surface was even smoother, but increasing the smooth modifier values further does not fix this. The motion of the liquid could be smoother as well and notice how the edges of the fluid look a bit jagged as it flows across the obstacle - in a liquid paint, you would expect the edges to be more rounded. In the next section, we'll show you how to adjust the simulation settings to improve on this result.

**Blend File: [my_first_simulation_smooth_viscous_liquid_step_2.blend](https://www.dropbox.com/s/sbcurlptivlpgb8/my_first_simulation_smooth_viscous_liquid_step_2.blend?dl=1) | [Viewport Animation](https://user-images.githubusercontent.com/4285191/188213627-bc5762de-f0a2-4308-ba07-cc9ba58dfac5.mp4)**

## Step 3. Enable the Surface Tension Feature

The Surface tension feature in this simulator is another _World_ property of the liquid and this feature simulates the natural cohesion of surface molecules that cause fluids to form into beads, drip, and add an elastic look to splashes. Depending the the type of liquid, surface tension can be an important property of the liquid for realism and often works well in combination with low viscosity liquids. In this example, surface tension will help smooth out the motion and shape of our liquid paint simulation. Learn more about surface tension in the [[World > Surface Tension documentation|Domain-World-Settings#surface-tension]].

1. **Enable and set the liquid surface tension**
    - Navigate to the _**Domain > FLIP Fluid World**_ panel and expand the _**Surface Tension**_ menu.
    - Activate the _**Enable Surface Tension**_ checkbox.
    - In this example, we'll set the _**Base**_ surface tension value to _**0.5**_.
    - ![enable_set_surface_tension](https://user-images.githubusercontent.com/4285191/188216095-207fcaca-ce70-4f7d-8a37-59379c192635.jpg)

2. **Bake the simulation**
    - Reset the simulation if needed and begin baking the simulation.
    - ![surface_tension_result](https://user-images.githubusercontent.com/4285191/188216504-e74c67c4-7688-4aae-bd68-89e61f4a8976.jpg)

3. **Result:**
    - The simulation is looking a lot more like liquid paint now! Surface tension really helped smooth out the liquid motion and curvature of the edges. There's one last thing we can do in the next section, and that is to increase the simulation detail for a final finished result.

**Blend File: [my_first_simulation_smooth_viscous_liquid_step_3.blend](https://www.dropbox.com/s/iw2yrihaivizcuc/my_first_simulation_smooth_viscous_liquid_step_3.blend?dl=1) | [Viewport Animation](https://user-images.githubusercontent.com/4285191/188217866-7e52b21a-5aac-4a51-8b0b-f8819b523312.mp4)**

## Step 4. Increasing Resolution and Simulation Detail

In the previous examples we were using the default simulation resolution of 65 which is often quick to compute but can be low in detail. Initial experimentation at a low resolution is usually a good idea for speeding up iteration and testing a simulation effect. Physics simulations can often require a lot of testing with different values and setups, and being able to test an idea quickly can be very important for your workflow.

Once you're happy with the motion and look of your liquid, it is common to increase the simulation resolution and re-bake for a final result. The resolution value controls how finely the domain is split up into a 3D grid of voxels. Higher resolution values generate a more detailed grid, which results in more detailed physics calculations within the simulator which in turn produces a more detailed simulation result. Learn more about the simulation grid in this documentation topic: [[What is the domain simulation grid?|Domain-Simulation-Settings#what-is-the-domain-simulation-grid]]

Something to be aware of when increasing resolution, is that this can sometimes affect the behavior and result of the simulation - the fluid may not flow exactly the same as the low resolution simulation. This is due to the nature of how physics simulations are calculated and is something to keep in mind when working with simulations. In our example, increasing resolution should not change the motion very much. For more information, see this documentation topic: [[Scene Troubleshooting: Fluid behavior changes when increasing resolution|Scene-Troubleshooting#fluid-behaviour-changes-when-increasing-resolution]].

1. **Increase Domain resolution**
    - Select the Domain object and navigate to the _**FLIP Fluid Simulation**_ panel at the top of the domain settings.
    - Let's try increasing the _**Resolution**_ value to _**120**_. This will almost double the amount of physics detail compared to the original resolution of 65.
    - Alternatively, the resolution can also be set in the FLIP Fluids sidebar helper menu.
    - ![increase_domain_resolution](https://user-images.githubusercontent.com/4285191/188221273-28362d03-a340-4195-b3d7-1921ddfb5002.jpg)

2. **Bake the simulation**
    - Begin running the simulation.
    - As you increase resolution, the time required to bake the simulation will increase. As you raise the resolution higher, the bake time will increase quickly by a large factor.
    - The low detail simulations at 65 resolution took us less than a few minutes to run and increasing to 120 took about 15 minutes. This may be a good point to take a quick break and wait for the bake to finish!
    - ![smooth_viscous_liquid_120_res](https://user-images.githubusercontent.com/4285191/188222257-f793ad97-7a84-4f7c-8d4a-0bcbcfe5f39a.jpg)

3. **Result:**
    - The final result looks great! Increasing the simulation resolution resulted in an even smoother flow and I think it was worth the extra time to simulate. 
    - A next step could be to set up the scene to be rendered, but this will not be covered in this guide. Rendering and creating render setups is a huge topic in Blender and there are many resources to be found online to guide you through this process. Our [[beginner video tutorials|Video-Learning-Series]] also cover the basics of setting up your scenes and simulations for rendering. For the final .blend file in this example, we will include a very basic render setup for this scene.
    - ![smooth_viscous_liquid_render](https://user-images.githubusercontent.com/4285191/188223306-723ebf14-f0f8-4d40-be23-cc292bcf1af0.jpg)

**Blend File: [my_first_simulation_smooth_viscous_liquid_step_4.blend](https://www.dropbox.com/s/fd463endjb48ia7/my_first_simulation_smooth_viscous_liquid_step_4.blend?dl=1) | [Viewport Animation](https://user-images.githubusercontent.com/4285191/188223418-a6324c94-13e1-4b49-bded-da93601c48aa.mp4)** | **[Example Render](https://user-images.githubusercontent.com/4285191/188223458-ff963558-81da-4c99-8463-95adc6e4f097.mp4)**

#### A note on increasing resolution

After seeing the result of the simulation at 120 resolution, you may be tempted to further increase the resolution value to try for an even better result. Increasing resolution can increase simulation time by a huge amount, and depending on the effect, raising the resolution can result in greatly diminishing returns on quality. As an example, the 120 resolution test took us about **15 minutes** to simulate and a 250 resolution test took about **4.5 hours**! [Click here for the result](https://user-images.githubusercontent.com/4285191/188227009-5159ca34-8142-4bb0-acc3-e872240421d8.mp4). This render looks very similar to the 120 resolution render. Was the additional hours of simulation worth the added detail? Some may even prefer the 120 resolution result.

Sometimes creating a quick lower quality effect will be the right choice for you, and sometimes it's just fun to experiment with high resolutions and seeing the result after running a simulation overnight. It's up to you as the artist to decide what you prefer and on how much time to budget towards creating an effect.

# Example 2: Thick Viscous Liquids

In this example, we'll show you how modify the setup in last example to create a thick buckling paint simulation.

![thick_viscous_liquid_progress](https://user-images.githubusercontent.com/4285191/188241132-6db2395b-fa66-43e4-85f2-fb15c543ea2b.jpg)

## Introduction

Our goal in this example will be to create a thick liquid with a high viscosity that looks like thick buckling paint as if it was squeezed from a tube. Some of the instructions in this example will be similar to the previous examples and you may want to have followed the guide up to this point before starting this example as these instructions may be more brief and in less detail.

We will continue to use and modify the setup in the previous example. The final step of the previous simulation setup can be downloaded here: **[my_first_simulation_smooth_viscous_liquid_step_4.blend](https://www.dropbox.com/s/fd463endjb48ia7/my_first_simulation_smooth_viscous_liquid_step_4.blend?dl=1)**.

## Step 1. Adjust Simulation Settings

First, let's start by changing a few settings of the previous example.

1. **Adjust domain settings**
    - For this example, we will want a more narrow fluid stream like the nozzle of a paint tube. We will scale down the inflow object by half. In this example we have set the _**scale = (x=0.125, y=0.125, z=0.125)**_.
    - Set the domain resolution back to the default value of _**65**_ so we can test and iterate quickly.
    - Disable the **Surface Tension** feature. Surface tension forces will be less applicable to this thicker paint fluid and will not be needed.
    - We want to create a higher viscosity liquid, so we should raise the viscosity value. Let's start by trying a _**Base**_ viscosity value of _**10**_
    - ![thick_liquid_adjust_settings](https://user-images.githubusercontent.com/4285191/188232597-48267602-5bf2-4aef-9e22-92892a46692a.jpg)

2. **Bake the simulation**
   - Let's bake the simulation to see how this change of settings affected the simulation.
   - ![thick_viscous_liquid_step_1](https://user-images.githubusercontent.com/4285191/188233210-3f6410e7-0c0a-4b38-b77b-3c0d1524fd05.jpg)

3. **Result:**
   - This is a good start! The higher viscosity causes the fluid to buckle similar to a thick paint squeezed from a tube. Something that can be improved is that the liquid flows down the obstacle too quickly. Unlike the thin paint in the previous example, you would expect a thicker paint to be stickier and adhere more to the obstacle. In the next section we'll show you a setting to improve on this setup.

**Blend File: [my_first_simulation_thick_viscous_liquid_step_1.blend](https://www.dropbox.com/s/071ymmvjii88cds/my_first_simulation_thick_viscous_liquid_step_1.blend?dl=1) | [Viewport Animation](https://user-images.githubusercontent.com/4285191/188233966-a946def0-d34c-466e-8020-82b18ff4a7a7.mp4)**

## Step 2. Add Friction to the Obstacle

Adding friction to the obstacle (and also to the domain walls) will help fluid '_stick_' to solid surfaces.

1. **Set obstacle friction and re-bake the simulation**
    - Select the _**Obstacle**_ object.
    - In the physics properties, let's try a maximum _**Friction**_ value of _**1.0**_.
    - Re-bake the simulation and view the results.
    - ![set_obstacle_friction](https://user-images.githubusercontent.com/4285191/188234360-3e6ff09f-67f2-4917-8729-ce9c1db3bc2d.jpg)

2. **Result:**
    - The thick paint sticks much better to the obstacle and no longer runs down the side of the obstacle. But there are some problems with the mesh surface. Notice how there is a lot of flickering where different parts of the liquid stream touch and combine. This flickering is the result of low mesh detail due to a coarse simulation grid and we will show you how to improve this in the next section by increasing the simulation resolution.
    - ![thick_viscous_fluid_friction](https://user-images.githubusercontent.com/4285191/188249281-e65deaef-3a32-4cc1-b3ce-61b895651eef.jpg)

**Blend File: [my_first_simulation_thick_viscous_liquid_step_2.blend](https://www.dropbox.com/s/nb4zk9rl90aegn0/my_first_simulation_thick_viscous_liquid_step_2.blend?dl=1) | [Viewport Animation](https://user-images.githubusercontent.com/4285191/188235624-95bbb077-a5e2-4448-8dce-15f7efc56323.mp4)**

## Step 3. Increasing resolution to prevent mesh flickering

We will increase the simulation resolution to see if this fixes the surface flickering issue. Surface flickering is more noticeable in highly viscous fluids that move more slowly though the grid voxels. Increasing the simulation resolution results in smaller voxels which results in less noticeable flickering artifacts. 

_**Note:** In extreme cases, increasing resolution may not completely solve the flickering issue and if this is the case, the mesh generation quality should also be increased. This can be done by increasing the _**[Domain > FLIP Fluid Surface > Subdivisions](Domain-Surface-Settings#mesh-generation-quality)**_ value from the default _**1**_ to a value of _**2**_. We will not use this setting in this example, but it could be something to try in your experiments._

1. **Increase resolution and re-bake the simulation**
    - Let's try setting the domain _**Resolution**_ to _**120**_ and re-baking the simulation.

2. **Result:**
    - The reduced flickering is much better and the viscous buckling has more realistic motion due to the improved accuracy, but now there is a new problem. The surface appears to have many ridges along the fluid stream. In the next section we will show you how to solve this issue by using a different choice of inflow object shape.
    - ![stream_stuttering_ridges](https://user-images.githubusercontent.com/4285191/188239116-dfd7d398-70d4-4292-ade2-dde35f128379.jpg)

**Blend File: [my_first_simulation_thick_viscous_liquid_step_3.blend](https://www.dropbox.com/s/mxpb2ejqmucrtw2/my_first_simulation_thick_viscous_liquid_step_3.blend?dl=1) | [Viewport Animation](https://user-images.githubusercontent.com/4285191/188237729-945c32ae-7f4a-492a-ad92-e5b29465eadd.mp4)**

## Step 4. Using a Cylinder Inflow to Prevent Stuttering

The surface ridges and stuttering effect can be solved by using a different choice of object shape. This stuttering effect happens because fluid is only emitted from the inflow shape once per frame (or once per frame substep). If the fluid is being emitted too quickly or if the simulation is at a higher resolution, the curvature of the spherical inflow can be noticeable as it is emitted in discrete steps, especially if the inflow is a smaller size.

To solve this issue, we will instead use a cylinder shape for an inflow. For thinner fluid streams, a cylinder shape is often a good choice for an inflow as there is no curvature along the length in the direction that the fluid is emitted.

1. **Replace the spherical inflow with a cylinder object**
    - Delete the inflow object and add a small cylinder shape in its place.
    - Set this cylinder as an inflow with the same velocity direction.
    - In this example we have set the _**scale = (x=0.125, y=0.125, z=0.2)**_, _**location = (x=0, y=0, z=3.5)**_, and _**Inflow Velocity = (x=0, y=0, z=-2)**_.
    - ![inflow_cylinder](https://user-images.githubusercontent.com/4285191/188239399-43aa774e-6547-4fee-a10d-3c3f71fbd01e.jpg)

2. **Bake the simulation**
    - Let's re-bake the simulation to see how this changes the result.
    - ![thick_viscous_liquid_step_4](https://user-images.githubusercontent.com/4285191/188239833-927273f1-17df-44ab-a169-7607a276f0e9.jpg)

3. **Result:**
    - That looks much better! The fluid stream now flows consistently and I think this is good as a final result.
    - For the final Blend file we will include a very basic render setup.
    - ![thick_viscous_liquid_render](https://user-images.githubusercontent.com/4285191/188239962-26e14e56-e618-4257-833a-757a8f599068.jpg)

**Blend File: [my_first_simulation_smooth_viscous_liquid_step_4.blend](https://www.dropbox.com/s/3fpgvpdq0c4bma8/my_first_simulation_thick_viscous_liquid_step_4.blend?dl=1) | [Viewport Animation](https://user-images.githubusercontent.com/4285191/188240294-cf227519-f6a3-4bc7-8db9-1b3912e9ee60.mp4)** | **[Example Render](https://user-images.githubusercontent.com/4285191/188240452-fdab94a0-3447-4bea-8870-c581815b8c14.mp4)**

There are a lot of additional changes that you can try out in your own experiments. Try lower or higher viscosity values, narrower or thicker inflows, or try using higher mesh quality settings as mentioned in the previous step. Try different inflow or obstacle shapes or different render setups and camera techniques. There are so many possibilities!

# Conclusion

This concludes the guide on creating your first FLIP Fluids simulation! There are many more simulation settings that can be used to customize and fine-tune the look and behavior of your fluid. With this guide, we have only experimented with just a small number of settings. There is much more to learn, so visit the [Documentation and Wiki](https://github.com/rlguy/Blender-FLIP-Fluids-Beta/wiki) to see more of what the FLIP Fluids addon can do!

Our video guides and tutorials cover many more topics, concepts, and tips for how to use the FLIP Fluids addon. Check out our [[Video Learning Series|Video-Learning-Series]]!

## What to Try Next?

There are a lot of features of the FLIP Fluids addon to experiment with and in this section, we'll add some notes and links to help give you ideas for what to try, what to experiment with, and what documentation topics to check out.

- Don't know where to start in the wiki? Here is a collection of our most recommended topics to help you learn how to use the FLIP Fluids simulator effectively: [[The Most Important Documentation Topics|home#the-most-important-documentation-topics]]
- Try using different shapes or more complex geometry for your Inflow and Obstacle objects.
    - To ensure that your objects work correctly with the simulation, make sure that the geometry is closed/manifold/watertight. We have info and tools to help you diagnose and debug issues related to geometry ([[more info|Manifold-Meshes]]).
    - In addition to the geometry requirement, thin parts of obstacles should also be sufficiently thick in order to be resolved on the simulation grid. This helps prevents leakage through obstacles ([[more info|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Scene-Troubleshooting#thin-obstacles-leaking-fluid]]).
- Try animating the motion of the Inflow and Obstacle objects. If the motion of your object animation is more complex than just keyframed location/rotation/scale such as with parented relations or armatures, make sure that the [[Export Animated Mesh option|Obstacle-Object-Settings#mesh-data-export]] is enabled so that the animation is correctly exported to the simulator.
- Try keyframing simulation settings. For example, to turn an inflow on and off, the _Enabled_ option can be keyframed. Almost all simulation settings can be keyframed! If you right click on a setting and an _Insert Keyframe_ option appears, keyframing this setting is supported.
- Try the [[Whitewater Simulation feature|Domain-Whitewater-Settings]] to simulate large scale water effects with foam, bubble, and spray particles. Our [[Complete Guide Series|Video-Learning-Series]] covers using and rendering with this feature and we even have a full episode specializing on how to use whitewater in your simulations.
- Experiment with rendering and baking from the command line. Fluid simulations can generate a lot of geometry and Blender can become unstable and crash when rendering huge scenes.
    - Rendering from the command line is the most stable method of rendering in Blender and prevents nearly all bugs in Blender related to render crashes or incorrect renders.
    - Using the command line may sound intimidating if you are not familiar with these Blender features, but we have a [[Command Line Toolset|Helper-Menu-Settings#command-line-tools]] in the FLIP Fluids sidebar menu that helps you automatically launch command line processes.
    - We highly recommend becoming comfortable with these tools!