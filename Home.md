Welcome to the **FLIP Fluids** Wiki! Here you will find user documentation for how to use the **FLIP Fluids** addon for Blender.

## What is FLIP Fluids?

**FLIP Fluids** is a powerful liquid simulation plugin that gives you the ability to create high quality fluid effects all within [Blender](https://www.blender.org/), the free and open source 3D creation suite. Created by Ryan Guy and Dennis Fassbaender ([Check out our interview with the Blender Market!](https://blendermarket.com/posts/flip-fluids-creators-blender-is-becoming-incredibly-powerful)).

The core fluid engine, a modern FLIP-based fluid solver, has been under development for over four years with over two years of development focused on tightly integrating the simulator into Blender as an addon. Thanks to the amazing support of the Blender community, we have been able to further develop the addon on a full-time basis for over a year!

The **FLIP Fluids** simulator was created to improve on many aspects of Blender's internal Elbeem fluid simulation system such as speed, performance, accuracy, customizability, and user experience. We use a familiar and intuitive simulation workflow, so if you have experience with the internal fluid simulator or other fluid simulation software, you will be able to get yourself up and running with **FLIP Fluids** in no time!

## User Documentation

#### The Most Important Documentation Topics

Don't know where to start in the wiki? Here is a collection of our most recommended topics to help you learn how to use the FLIP Fluids simulator effectively.

| | |
| --- | --- |
| **[How large should I make my domain object?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Object-Settings#how-large-should-i-make-my-domain-object)** | A domain that fits as tight as possible around your fluid effect maximizes detail and performance. |
| **[Why is manifold geometry important?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Manifold-Meshes)** | For objects to work correctly within the simulator, their geometry must be manifold/closed/watertight. |
| **[The Importance of Scale](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-World-Settings#world-size)** | Setting an appropriate scale will ensure that your fluid moves at realistic speeds and can make the difference between simulating a small mug of coffee and a large section of a beach. |
| **[Containing Fluid Inside of an Object](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Obstacle-Inverse-Workflow)** | Easily contain fluid inside of an object using our _Obstacle Inverse Workflow_. |
| **[Simulation baking is taking too long to compute!](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Scene-Troubleshooting#simulation-baking-is-taking-too-long-to-compute)** | Tips for optimizing your simulation set up to improve performance. |
| **[How to debug problems with obstacles](https://blendermarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow)** | The first tip in this article/video will teach you how the FLIP Fluids debugging tools can be used to diagnose issues with your obstacle objects. |
| **[What are substeps?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other)** | Fluid simulations are calculated by taking small steps through time. The smaller the timestep, the more accurate the simulation. Sometimes multiple substeps/timesteps during a frame are needed. |
| **[What is the PIC/FLIP Ratio?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#simulation-stability)** | Take a look at the documentation for the _PIC/FLIP Ratio_, an interesting setting that has applications in faking viscosity and dampening fluid motion. |
| **[What does the Inflow Constrain Fluid Velocity option do?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Inflow-Constrain-Fluid-Velocity-Additional-Notes)** | A powerful Inflow option that has applications in slowing down inflow emission, pushing around fluid when submerged, or filling up a tank when submerged. |
| **[How to export to Alembic (.abc) for render farms](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Alembic-Export-Support)** | Not all render farms support the FLIP Fluids addon. Here is how to export the FLIP Fluids simulation to the Alembic format for use on render farms. |
| **[Rendering from the Command Line](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Rendering-from-the-Command-Line)** | Are you rendering a huge simulation? Rendering from the command line is the quickest and most stable way to render massive animations in Blender, and it's easier than you may think! |

#### Guides and Info

* [[How to Install the Addon|Addon-Installation-and-Uninstallation]]
* [[Creating Your First FLIP Fluids Simulation|Creating-Your-First-FLIP-Fluids-Simulation]]
* [[Frequently Asked Questions|Frequently-Asked-Questions]]
* [[Scene Troubleshooting|Scene-Troubleshooting]]
* [[Example Scene Descriptions|Example-Scene-Descriptions]]
* [[Video Tutorial Series|Video-Learning-Series]]
    * [Episode One: Get Started](https://youtu.be/Gg2-cDs6qYk)
    * [Episode Two: Create a Magical Scene](https://youtu.be/RknFvqTlMJQ)
    * [Episode Three: SlowMotion Sphere](https://youtu.be/7_ufHGwhzDA)
    * [Episode Four: Splash Along a Path](https://youtu.be/ED1JA6iNs_U)
    * [Episode Five: Fluids and Fracturing](https://youtu.be/oU8MFHH6FxE)
    * [Episode Six: Wetmaps in Blender 2.8](https://youtu.be/GYGNoTmZSN0)
    * [Episode Seven: Buoyancy Tricks](https://youtu.be/JyfMQ6RX6nA)

#### Settings Documentation

* [[FLIP Fluid Objects|FLIP Fluid Object Types]]
  * [[Domain|Domain Object Settings]]
      * [[Simulation|Domain Simulation Settings]]
      * [[Cache|Domain Cache Settings]]
      * [[Display|Domain Display Settings]]
      * [[Surface|Domain Surface Settings]]
      * [[Whitewater|Domain Whitewater Settings]]
      * [[World|Domain World Settings]]
      * [[Presets|Domain Preset Settings]]
      * [[Materials|Domain Material Settings]]
      * [[Advanced|Domain Advanced Settings]]
      * [[Debug|Domain Debug Settings]]
      * [[Stats|Domain Stats Settings]]
  * [[Fluid|Fluid Object Settings]]
  * [[Obstacle|Obstacle Object Settings]]
  * [[Inflow|Inflow Object Settings]]
  * [[Outflow|Outflow Object Settings]]

#### Technical Support
* [[Technical Support Guidelines|Technical-Support-Guidelines]]
  * [[Reporting Bugs/Issues|Guidelines-for-Reporting-Bugs-and-Issues]]
  * [[Scene Troubleshooting Help|Guidelines-for-Requesting-Scene-Troubleshooting-Help]]
  * [[Feature Requests|Guidelines-for-Feature-Requests]]
  * [[Questions or Comments|Technical-Support-Guidelines#have-any-questions-or-comments]]