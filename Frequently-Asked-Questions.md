The purpose of this page is to provide responses to questions that we are frequently asked.

- [Do you plan to support Blender 2.8?](Frequently-Asked-Questions#do-you-plan-to-support-blender-28)
- [How do I download the FLIP Fluids addon from the Blender Market?](Frequently-Asked-Questions#how-do-i-download-the-flip-fluids-addon-from-the-blender-market)
- [I have purchase the FLIP Fluids addon but the product is not in my account orders.](Frequently-Asked-Questions#i-have-purchased-the-flip-fluids-addon-but-the-product-is-not-in-my-account-orders)
- [Are future version updates free?](Frequently-Asked-Questions#are-future-version-updates-free)
- [How do I update the FLIP Fluids addon to a new version?](Frequently-Asked-Questions#how-do-i-update-the-flip-fluids-addon-to-a-new-version)
- [Can I use the addon for commercial purposes?](Frequently-Asked-Questions#can-i-use-the-addon-for-commercial-purposes)
- [How is the FLIP Fluids addon licensed?](Frequently-Asked-Questions#how-is-the-flip-fluids-addon-licensed)
- [Can the fluid simulation push around rigid body objects?](Frequently-Asked-Questions#can-the-flip-fluids-simulator-push-around-rigid-body-objects)
- [Can the FLIP Fluids simulator be used to produce scientific/engineering simulations?](Frequently-Asked-Questions#can-the-flip-fluids-simulator-be-used-to-produce-scientificengineering-simulations)
- [Does the FLIP Fluids simulator support Blender forces and force fields?](Frequently-Asked-Questions#does-the-flip-fluids-simulator-support-blender-forces-and-force-fields)
- [Does the FLIP Fluids simulator support mixing multiple fluids and materials?](Frequently-Asked-Questions#does-the-flip-fluids-simulator-support-mixing-multiple-fluids-and-materials)
- [My CPU is running under 100% usage while simulating. Is this normal?](Frequently-Asked-Questions#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal)
- [Is the FLIP Fluids simulator GPU accelerated?](Frequently-Asked-Questions#is-the-flip-fluids-simulator-gpu-accelerated)

***

### Do you plan to support Blender 2.8?

Yes, the latest version of the FLIP Fluids addon is fully supported in Blender version 2.81 or higher. Blender 2.80 was released with severe bugs that could cause frequent crashes. For this reason, we recommend using Blender 2.81 or higher.

See this documentation for the known issues in Blender 2.80: [[Blender 2.8 Support|Blender-2.8-Support]].

***

### How do I download the FLIP Fluids addon from the Blender Market?

Upon purchase you will be given download links and receive an email receipt containing download links. If you need to download at a later time then you will find product downloads in your Blender Market account 'Orders' page: https://blendermarket.com/account/orders

![Blender Market Account Orders](http://rlguy.com/blender_flip_fluids/images/blender_market_account_orders.jpg "Blender Market Account Orders")

A list of the current product downloads can be found [[here|FLIP-Fluids-Downloads]]

If you have purchased the addon without an account, then you can use the Blender Market [Order Retrieval System](https://support.blendermarket.com/article/16-how-to-retrieve-your-purchase).

***

### I have purchased the FLIP Fluids addon, but the product is not in my account orders.

See this help topic for how to retrieve your product purchase: [Blender Market Support: How to retrieve your purchase](https://support.blendermarket.com/article/16-how-to-retrieve-your-purchase).

If you are still experiencing issues related to purchase orders or product downloads, you will need to contact the Blender Market administrators to resolve the problem. You may contact the Blender Market administrators at https://support.blendermarket.com/ by clicking the orange chat icon at the bottom right of the screen.

***

### Are future version updates free?

Yes! All future version updates for the product are provided at no extra cost.

***

### How do I update the FLIP Fluids addon to a new version?

Before updating to a new version, you must first uninstall the previous version. In short, the safest way to update to a new version is to:
1. Restart Blender
2. Uninstall previous version
3. Restart Blender
4. Install new version
5. Restart Blender

For detailed instructions on how to install or uninstall the addon, see: [[Addon Installation and Uninstallation|Addon-Installation-and-Uninstallation]].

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

### Can the FLIP Fluids simulator push around rigid body objects?

The fluid simulator is not able to affect the motion of rigid body objects. Obstacle objects can push around the fluid, but fluid is not able to push around obstacles. This is because there is not a way to communicate fluid forces with Blender's rigid body simulator.

However, there are some convincing tricks that you can use to create the illusion of buoyancy where objects are floating around on your liquid surface. See this episode of our tutorial series for a detailed guide and example animations: [Episode Seven: Buoyancy Tricks](https://youtu.be/JyfMQ6RX6nA).

***

### Can the FLIP Fluids simulator be used to produce scientific/engineering simulations?

In general, the simulator should not be used for scientific/engineering purposes where accuracy and validation is important. The simulator and simulation method is designed for use in computer graphics applications where complete accuracy is not needed and the fluid just needs to look 'good'. Many shortcuts are taken during simulation in order to reduce processing time which also reduces simulation accuracy.

Some of the features/parameters in the simulator are not physically based, do not correspond to real-world physical values, and are just graphics tricks to help produce visually pleasing results. The simulator will not contain many of the parameters that you would find in a simulator aimed towards producing scientific/engineering simulations.

For simulation systems targeted for use in scientific and engineering, check out software packages such as [OpenFOAM](https://www.openfoam.com/), [SOLIDWORKS Flow Simulation](https://www.solidworks.com/product/solidworks-flow-simulation), [XFlow](https://www.3ds.com/products-services/simulia/products/xflow/).

***

### Does the FLIP Fluids simulator support Blender forces and force fields?

At the moment, the simulator does not support Blender forces or force fields. However, this is a popular feature request and we do plan to add this in a future update! See the feature request here: [#269](https://github.com/rlguy/Blender-FLIP-Fluids/issues/269).

_Update: as of June 4th 2019, this feature has become the focus of our development and is the next large feature that we will add to the addon._

***

### Does the FLIP Fluids simulator support mixing multiple fluids and materials?

There is no support for multiple fluid and mixing fluids. This included simulating multiple fluids with different viscosities.

We do plan to support multi fluids in the future as it is one of the most popular requests. Simulating multiple mixing fluids is a complex subject in fluid simulation, so it will take some time to research and develop. We plan to begin experimenting with this after implementing support for Blender force fields.

***

### My CPU is running under 100% usage while simulating. Is this normal?

Yes, it is normal for your CPU to run under 100% usage on average. CPU usage may be low on lower resolution simulations and is generally higher on high resolution simulations. Here are some explanations why the simulator is not running at 100% usage:

- Fluid simulation is very memory heavy problem and memory access is slow compared to how fast your CPU is. In the simulator, there are many threads accessing large amounts of memory at the same time. The CPU threads must occasionally stop calculations and wait for data to be fetched from memory and this is what commonly causes decreased CPU usage in the simulator. 
- Some calculations in the simulator are not able to be multithreaded efficiently and must be run on a single core. These sections of calculations create a bottleneck which lowers average CPU usage.
- The simulator may be running with too many threads enabled. It is possible that simulations could slow down from the overhead of running more threads than the simulator can handle efficiently. Some users with certain hardware (e.g. Intel Xeon CPU) may benefit from simulating with less threads enabled. You may experiment by changing the number of enabled threads in the [FLIP Fluid Advanced Settings](https://github.com/rlguy/Blender-FLIP-Fluids-Beta/wiki/Domain-Advanced-Settings). Try using half the number of threads and test whether you experience a speed-up in baking times.

Many simulations can be optimized for performance and detail by sizing the domain to tightly fit around your fluid effect. See this documentation topic: [[How large should I make my domain object?|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Object-Settings#how-large-should-i-make-my-domain-object]]

***

### Is the FLIP Fluids simulator GPU accelerated?

The FLIP Fluids simulator is not GPU accelerated. As of addon version 1.0.4, GPU acceleration features using OpenCL have been removed and all GPU methods have been entirely replaced with higher performance CPU methods.

The FLIP (**FL**uid **I**mplicit **P**article) simulation method is not very suitable for GPU processing. This is due to the nature of the types of calculations that the simulator runs. Many calculations require traversing large amounts of memory which is slow for GPU processing and some calculations are not parallelizable enough to benefit from running on a GPU. 

GPU acceleration features may be added in future development if there are methods found that show large benefits in performance.