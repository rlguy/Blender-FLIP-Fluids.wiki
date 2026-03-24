## What is the FLIP Fluids addon?

The **FLIP Fluids addon** is a tool that helps you set up, run, and render liquid simulation effects. Our custom built fluid engine is based around the popular FLIP simulation technique that is also found in many other professional liquid simulation tools. The FLIP Fluids engine has been in constant development since 2016 with a large focus on tightly integrating the simulator into Blender as an addon. It just feels like a native Blender tool!

With our reputation for delivering high quality software and outstanding customer support, the FLIP Fluids addon is one of the best selling products on [Superhive (_formerly Blender Market_)](https://superhivemarket.com/products/flipfluids?ref=2685). See all [official marketplaces where the FLIP Fluids addon is sold](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Official-Marketplaces-of-the-FLIP-Fluids-Addon).

Fluid simulation software can be intimidating, complex, and difficult to work with, but it does not need to be. We believe that usability should come first when designing a simulation tool. A simulator might contain the most advanced technology in the world, but if it is not usable, reliable, and flexible, it will not be a tool that is useful or enjoyable to the artist.

Our goal is to improve on many aspects of the built-in Blender fluid simulator such as usability, stability, customization, and to prevent common problems that we see artists encounter when working with simulation systems. We want to provide you with the tools, learning resources, and workflows to assist you in creating beautiful effects as quickly and as painlessly as possible.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/53714857-6f04-45c8-8c97-694e37cfb6b9)

## User Documentation

### Guides and Info

* [[How to Install the Addon|Addon-Installation-and-Uninstallation]]
    * [[How to Install the Mixbox Plugin|Mixbox-Installation-and-Uninstallation]]
* **[[Getting Started Guide: Creating Your First FLIP Fluids Simulation|Creating-Your-First-FLIP-Fluids-Simulation]]**
* **[[Video Tutorial Series|Video-Learning-Series]]**
* [[Frequently Asked Questions|Frequently-Asked-Questions]]
* [[Scene Troubleshooting|Scene-Troubleshooting]]
* [[Example Scene Descriptions|Example-Scene-Descriptions]]

### Settings Documentation

* [[FLIP Fluid Objects|FLIP Fluid Object Types]]
  * [[Domain|Domain Object Settings]]
      * [[Simulation|Domain Simulation Settings]]
      * [[Cache|Domain Cache Settings]]
      * [[Display|Domain Display Settings]]
      * [[Surface|Domain Surface Settings]]
      * [[Particles|Domain-Particle-Settings]]
      * [[Whitewater|Domain Whitewater Settings]]
      * [[Attributes|Domain-Attributes-and-Data-Settings]]
      * [[World|Domain World Settings]]
      * [[Materials|Domain Material Settings]]
      * [[Advanced|Domain Advanced Settings]]
      * [[Debug|Domain Debug Settings]]
      * [[Stats|Domain Stats Settings]]
  * [[Fluid|Fluid Object Settings]]
  * [[Obstacle|Obstacle Object Settings]]
  * [[Inflow|Inflow Object Settings]]
  * [[Outflow|Outflow Object Settings]]
  * [[Force Field|Force-Field-Object-Settings]]

### Menu Documentation

* [[FLIP Fluids Helper Menu (Sidebar)|Helper-Menu-Settings]]
* [[FLIP Fluids Preferences|Preferences-Menu-Settings]]

### Technical Support
* [[Technical Support Guidelines|Technical-Support-Guidelines]]
  * [[Support Status and Development Hours|Technical-Support-Guidelines#support-and-development-hours]]
  * [[Reporting Bugs/Issues|Guidelines-for-Reporting-Bugs-and-Issues]]
  * [[Scene Troubleshooting Help|Guidelines-for-Requesting-Scene-Troubleshooting-Help]]
  * [[Feature Requests|Guidelines-for-Feature-Requests]]
  * [[Questions or Comments|Technical-Support-Guidelines#have-any-questions-or-comments]]

### The Most Important Documentation Topics

Don't know where to start in the wiki? Here is a collection of our most recommended topics to help you learn how to use the FLIP Fluids simulator effectively.

| | |
| --- | --- |
| **[Grid Info - What is the simulation grid?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Simulation-Settings#grid-info)** | The FLIP Fluids simulator is a grid-based simulator, but what is the grid? |
| **[How large should I make my domain object?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Object-Settings#how-large-should-i-make-my-domain-object)** | A domain that fits as tight as possible around your fluid effect maximizes detail and performance. |
| **[Why is manifold geometry important?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Manifold-Meshes)** | For objects to work correctly within the simulator, their geometry must be manifold/closed/watertight. |
| **[The Importance of Scale](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-World-Settings#world-size)** | Setting an appropriate scale will ensure that your fluid moves at realistic speeds and can make the difference between simulating a small mug of coffee and a large section of a beach. |
| **[Containing Fluid Inside of an Object](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Obstacle-Inverse-Workflow)** | Easily contain fluid inside of an object using our _Obstacle Inverse Workflow_. |
| **[Performance Notes and Tips](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Performance-Notes-and-Tips#simulation-optimization-tips)** | Frequently asked questions related to performance, notes and tips for optimizing your simulation set up to improve performance, and how to measure simulation performance score. |
| **[How to debug problems with obstacles](https://superhivemarket.com/posts/flip-fluids-10-tips-to-improve-your-blender-workflow)** | The first tip in this article/video will teach you how the FLIP Fluids debugging tools can be used to diagnose issues with your obstacle objects. |
| **[What are substeps?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other)** | Fluid simulations are calculated by taking small steps through time. The smaller the timestep, the more accurate the simulation. Sometimes multiple substeps/timesteps during a frame are needed. |
| **[What is the PIC/FLIP Ratio?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Advanced-Settings#simulation-stability)** | Take a look at the documentation for the _PIC/FLIP Ratio_, an interesting setting that has applications in faking viscosity and dampening fluid motion. |
| **[What does the Inflow Constrain Fluid Velocity option do?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Inflow-Constrain-Fluid-Velocity-Additional-Notes)** | A powerful Inflow option that has applications in slowing down inflow emission, pushing around fluid when submerged, or filling up a tank when submerged. |
| **[How do I use attributes?](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Attributes-and-Data-Settings)** | Attributes attach extra simulation information to the fluid surface and whitewater particles which can be used to create interesting effects when used in shaders or geometry nodes. |
| **[How to export to Universal Scene Description (.usdc) for render farms](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/USD-Export-Support)** | Not all render farms support the FLIP Fluids addon. Here is how to export the FLIP Fluids simulation to the USD format for use on render farms. |
| **[How to export to Alembic (.abc) for render farms](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Alembic-Export-Support)** | Not all render farms support the FLIP Fluids addon. Here is how to export the FLIP Fluids simulation to the Alembic format for use on render farms. |
| **[Rendering from the Command Line](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Rendering-from-the-Command-Line)** | Are you rendering a huge simulation? Rendering from the command line is the quickest and most stable way to render massive animations in Blender, and it's easier than you may think! |
| **[Rendering with motion blur](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Attributes-and-Data-Settings#motion-blur-rendering-automatic-setup)** | Rendering simulations with true motion blur is a relatively new feature in Blender. See this page for how to quickly get started with motion blur rendering. |
| **[Limitations of the FLIP Fluids addon](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Limitations-of-the-FLIP-Fluids-addon)** | There may be limitations in the FLIP Fluids development project, limitations in the FLIP simulation method, or limitations of Blender that may affect success in creating your desired fluid effect. This document will detail common limitations of the FLIP Fluids addon and Blender. |