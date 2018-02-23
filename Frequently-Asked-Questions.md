The purpose of this page is to provide responses to questions that we are frequently asked.

- [Can I share images/animations created with the addon?](#can-i-share-imagesanimations-created-with-the-addon)
- [Will this be a paid addon? How much will it cost?](#will-this-be-a-paid-addon-how-much-will-it-cost)
- [Why only support Windows? Do you plan to support OS X and Linux operating systems in the future?](#why-only-support-windows-do-you-plan-to-support-os-x-and-linux-operating-systems-in-the-future)
- [Will the code be open source?](#will-the-code-be-open-source)
- [My CPU is running under 100% usage while simulating. Is this normal?](#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal)
- [My GPU usage is very low. Is this normal?](#my-gpu-usage-is-very-low-is-this-normal)

***

### Can I share images/animations created with the addon?

Yes! Whatever you create with the addon is yours to do whatever you want with. There are no restrictions on what you can post about the addon so feel free to share your renders. We would love to see what you have created, so consider posting to this discussion thread: [Post your animations and renders here!](https://github.com/rlguy/Blender-FLIP-Fluids-Beta/issues/116)

***

### Will this be a paid addon? How much will it cost?

Yes, this will be a paid addon. When released, we will be selling this addon on the [Blender Market](https://www.blendermarket.com/). Purchasing the addon will entitle you to tool support, updates, and helps ensure the continued development of the addon. 

Our goal is to provide a high quality liquid fluid simulation solution at a price that is affordable to beginners and hobbyists. We do not yet have a set price, but we can say that the addon will cost less than $100 (USD).

***

### Why only support Windows? Do you plan to support OS X and Linux operating systems in the future?

At the moment, only the Windows operating system is supported. This is because we are currently developing on the Windows platform and it is easy for us to create and distribute builds of the addon for Windows users.

We do hope to support OS X and Linux operating systems in the future. The fluid engine code is written to be cross platform and should theoretically run on OS X and Linux, but will require testing to ensure that it does. We also need to find a reliable way of testing and creating builds for OS X and Linux.

**OS X Support**

At the moment we do not have access to a system with the OS X  operating system installed. This will be required to create OS X builds and for testing 

**Linux Support**

In order for us to support Linux, we will need to find a way to reliably test and create builds that will work on the many distributions of Linux.

***

### Will the code be open source?

Yes! After release we will be publishing the code to the GitHub project page. We will be using the following licenses:

- The Blender addon code, by requirement, will be licensed under the [GPL](https://www.gnu.org/licenses/gpl-3.0.html).
- The fluid engine will be licensed under the [MIT](https://en.wikipedia.org/wiki/MIT_License) license. This means that you will be free to separate the engine code from the rest of the addon code and use it in your own projects for whatever purpose- even to create commercial plugins for other software!
- Some addon content will be using a [Standard Royalty Free](https://en.wikipedia.org/wiki/Royalty-free) license. This license may cover content such as media (images/textures/videos), Blend files, materials, presets. This content will only be included within the paid addon and will not be available on the GitHub project page.

***

### My CPU is running under 100% usage while simulating. Is this normal?

Yes, it is normal for your CPU to run under 100% usage on average. CPU usage may be low on lower resolution simulations and is generally higher on high resolution simulations. Here are some explanations why the simulator is not running at 100% usage:

- Fluid simulation is very memory heavy problem and memory access is slow compared to how fast your CPU is. In the simulator, there are many threads accessing large amounts of memory at the same time. The CPU threads must occasionally stop calculations and wait for memory to be fetched from memory and this is what commonly causes decreased CPU usage in the simulator. 
- Some calculations in the simulator are not able to be multithreaded efficiently and must be run on a single core. These sections of calculations create a bottleneck which lowers average CPU usage.
- The simulator may be running with too many threads enabled. It is possible that simulations could slow down from the overhead of running more threads than the simulator can handle efficiently. Some users with certain hardware (e.g. Intel Xeon CPU) may benefit from simulating with less threads enabled. You may experiment by changing the number of enabled threads in the [FLIP Fluid Advanced Settings](https://github.com/rlguy/Blender-FLIP-Fluids-Beta/wiki/Domain-Advanced-Settings). Try using half the number of threads and test whether you experience a speed-up in baking times.

***

### My GPU usage is very low. Is this normal?

Yes, low GPU usage is normal in this simulator. GPU usage will generally increase with higher resolutions, but it is normal for the usage to be under 5%.

The simulator uses the GPU to accelerate some calculations but is not used for ALL fluid calculations. Mainly the GPU is used to generate the surface mesh. Some whitewater calculations are also GPU accelerated.

The FLIP simulation method is not very suitable to be run on the GPU. The GPU is used to boost calculations that have been tested to run faster on the GPU rather than CPU. Most calculations are better run on the CPU. It is normal for the GPU usage to be under 5%. The main reason for low GPU usage is that FLIP calculations require traversing a massive amount of memory compared to how many actual calculations are performed. GPUs tend to run better with calculations that use low amounts of memory that require many actual calculations (Cycles rendering for example).

The amount of acceleration provided by the GPU will depend on your hardware. It is possible that switching GPU calculations to CPU could actually be faster. You can test whether the GPU is actually boosting your sim times by disabling the _GPU particle advection_ and _GPU scalar field_ options in the [FLIP Fluid Advanced Settings](https://github.com/rlguy/Blender-FLIP-Fluids-Beta/wiki/Domain-Advanced-Settings) settings panel and comparing timing results.

In the future we plan to optimize the GPU code better and find more calculations that can be boosted by GPU processing. Some future planned features have types of calculations that are perfect for being run on the GPU.