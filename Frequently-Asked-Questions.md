The purpose of this page is to provide responses to questions that we are frequently asked.

- [Can I use the addon for commercial purposes?](#can-i-use-the-addon-for-commercial-purposes)
- [How is the FLIP Fluids addon licensed?](#how-is-the-flip-fluids-addon-licensed)
- [Is the FLIP Fluids addon supported on Mac OS X and Linux?](#is-the-flip-fluids-addon-supported-on-mac-os-x-and-linux)
- [How can I tell if the simulator is working in the Demo?](#how-can-i-tell-if-the-simulator-is-working-in-the-demo)
- [Can the fluid simulation push around rigid body objects?](#can-the-fluid-simulation-push-around-rigid-body-objects)
- [Does the FLIP Fluids simulator support Blender forces and force fields?](#does-the-flip-fluids-simulator-support-blender-forces-and-force-fields)
- [Do you plan to support Blender 2.8](#do-you-plan-to-support-blender-28)
- [My CPU is running under 100% usage while simulating. Is this normal?](#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal)
- [My GPU usage is very low. Is this normal?](#my-gpu-usage-is-very-low-is-this-normal)

***

### Can I use the addon for commercial purposes?

Yes! Everything that you create with the addon is completely owned by you. There are no restrictions for what you can and cannot do with the content that you create.

***

### How is the FLIP Fluids addon licensed?

The FLIP Fluids addon and content uses multiple licenses: **GPL**, **MIT**, and **Standard Royalty Free**. In general:

- The Blender addon code is licensed under the **GPL**.
- The fluid engine is licensed under the **MIT license**.
- Some addon and product content will be using a **Standard Royalty Free** license. This license may cover content such as media (images/textures/videos), Blend files, materials, presets.
Source code files will state their license at the top of the file. Assets will include a license file and information in their containing directory.

***

### Is the FLIP Fluids addon supported on Mac OS X and Linux?

At this moment, support for Mac OS X and Linux is experimental. This means that the addon has not yet undergone extensive testing on OS X and Linux operating systems. For the current status of Mac OS X and Linux support, see this [[document|Operating-System-Support]].

If you are planning to purchase the addon for use on OS X or Linux we first **highly recommend** trying the [[FLIP Fluids Demo|FLIP-Fluids-Demo-Addon]] to test if the simulator will work on your system.

***

### How can I tell if the simulator is working in the Demo?

If you are able to begin baking a simulation and can view the simulation meshes, that is a good indicator that there are no compatibility issues with the simulator and your operating system. Running the [[Fluid in and Invisible Box|Demo-Scene-Descriptions#fluid_in_an_invisible_boxblend]] and [[Viscous Net|Demo-Scene-Descriptions#viscous_netblend]] demo scenes will test all major features of the simulation engine.

***

### Can the FLIP Fluids simulator push around rigid body objects?

The fluid simulator is not able to affect the motion of rigid body objects. Obstacle objects can push around the fluid, but fluid is not able to push around obstacles. This is because there is not a way to communicate fluid forces with Blender's rigid body simulator.

***

### Does the FLIP Fluids simulator support Blender forces and force fields?

At the moment, the simulator does not support Blender forces or force fields. However, this is a popular feature request and we do plan to add this in a future update! See the feature request here: [#269](https://github.com/rlguy/Blender-FLIP-Fluids/issues/269).

***

### Do you plan to support Blender 2.8?

Yes, we do plan to support Blender 2.8. We are waiting until 2.8 becomes more stable until we start implementing the required changes into the addon. There are also some features in 2.8 not yet implemented by the Blender developers that we require for full functionality.

***

### My CPU is running under 100% usage while simulating. Is this normal?

Yes, it is normal for your CPU to run under 100% usage on average. CPU usage may be low on lower resolution simulations and is generally higher on high resolution simulations. Here are some explanations why the simulator is not running at 100% usage:

- Fluid simulation is very memory heavy problem and memory access is slow compared to how fast your CPU is. In the simulator, there are many threads accessing large amounts of memory at the same time. The CPU threads must occasionally stop calculations and wait for data to be fetched from memory and this is what commonly causes decreased CPU usage in the simulator. 
- Some calculations in the simulator are not able to be multithreaded efficiently and must be run on a single core. These sections of calculations create a bottleneck which lowers average CPU usage.
- The simulator may be running with too many threads enabled. It is possible that simulations could slow down from the overhead of running more threads than the simulator can handle efficiently. Some users with certain hardware (e.g. Intel Xeon CPU) may benefit from simulating with less threads enabled. You may experiment by changing the number of enabled threads in the [FLIP Fluid Advanced Settings](https://github.com/rlguy/Blender-FLIP-Fluids-Beta/wiki/Domain-Advanced-Settings). Try using half the number of threads and test whether you experience a speed-up in baking times.

***

### My GPU usage is very low. Is this normal?

Yes, low GPU usage is normal in this simulator. GPU usage will generally increase with higher resolutions, but it is normal for the usage to be under 5%.

The simulator uses the GPU to accelerate some calculations but is not used for ALL fluid calculations. Mainly the GPU is used to generate the surface mesh. Some whitewater calculations are also GPU accelerated.

The FLIP simulation method is not very suitable to be run on the GPU. The GPU is used to boost calculations that have been tested to run faster on the GPU rather than CPU. Most calculations are better run on the CPU. It is normal for the GPU usage to be under 5%. The main reason for low GPU usage is that FLIP calculations require traversing a massive amount of memory compared to how many actual calculations are performed. GPUs tend to run better with calculations that use low amounts of memory that require many actual calculations (Cycles rendering for example).

The amount of acceleration provided by the GPU will depend on your hardware. It is possible that switching GPU calculations to CPU could actually be faster. You can test whether the GPU is actually boosting your sim times by disabling the _Enable GPU Features_ option in the [FLIP Fluid Advanced Settings](https://github.com/rlguy/Blender-FLIP-Fluids-Beta/wiki/Domain-Advanced-Settings) settings panel and comparing timing results.

In the future we plan to optimize the GPU code better and find more calculations that can be boosted by GPU processing. Some future planned features have types of calculations that are perfect for being run on the GPU.