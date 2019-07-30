The purpose of this page is to provide responses to questions that we are frequently asked.

- [Do you plan to support Blender 2.8?](Frequently-Asked-Questions#do-you-plan-to-support-blender-28)
- [How do I download the FLIP Fluids addon from the Blender Market?](Frequently-Asked-Questions#how-do-i-download-the-flip-fluids-addon-from-the-blender-market)
- [I have purchase the FLIP Fluids addon but the product is not in my account orders.](Frequently-Asked-Questions#i-have-purchased-the-flip-fluids-addon-but-the-product-is-not-in-my-account-orders)
- [Are future version updates free?](Frequently-Asked-Questions#are-future-version-updates-free)
- [How do I update the FLIP Fluids addon to a new version?](Frequently-Asked-Questions#how-do-i-update-the-flip-fluids-addon-to-a-new-version)
- [Can I use the addon for commercial purposes?](Frequently-Asked-Questions#can-i-use-the-addon-for-commercial-purposes)
- [How is the FLIP Fluids addon licensed?](Frequently-Asked-Questions#how-is-the-flip-fluids-addon-licensed)
- [Is the FLIP Fluids addon supported on Mac OS X and Linux?](Frequently-Asked-Questions#is-the-flip-fluids-addon-supported-on-mac-os-x-and-linux)
- [How can I tell if the simulator is working in the Demo?](Frequently-Asked-Questions#how-can-i-tell-if-the-simulator-is-working-in-the-demo)
- [Can the fluid simulation push around rigid body objects?](Frequently-Asked-Questions#can-the-flip-fluids-simulator-push-around-rigid-body-objects)
- [Can the FLIP Fluids simulator be used to produce scientific/engineering simulations?](Frequently-Asked-Questions#can-the-flip-fluids-simulator-be-used-to-produce-scientificengineering-simulations)
- [Does the FLIP Fluids simulator support Blender forces and force fields?](Frequently-Asked-Questions#does-the-flip-fluids-simulator-support-blender-forces-and-force-fields)
- [Does the FLIP Fluids simulator support mixing multiple fluids and materials?](Frequently-Asked-Questions##does-the-flip-fluids-simulator-support-mixing-multiple-fluids-and-materials)
- [My CPU is running under 100% usage while simulating. Is this normal?](Frequently-Asked-Questions#my-cpu-is-running-under-100-usage-while-simulating-is-this-normal)
- [Is the FLIP Fluids simulator GPU accelerated?](Frequently-Asked-Questions#is-the-flip-fluids-simulator-gpu-accelerated)

***

### Do you plan to support Blender 2.8?

Yes, we do plan to support Blender 2.8! We have added support for Blender 2.8 in versions 1.0.5 or later. You can find the latest releases in the product downloads.

#### Known Issues

We are fully committed to supporting FLIP Fluids within Blender 2.80. Unfortunately there are some serious issues within Blender 2.80 that prevent us from fully supporting the addon in Blender 2.80. These issues can cause crashes during render and Alembic export. We will need to be patient and wait for the Blender developers to fix these issues. Here are the current known issues:
- The FLIP Fluids addon requires a build of Blender 2.80 more recent than May 16th 2019. The FLIP Fluids addon will not work in older versions of Blender 2.80.
- A bug in Blender 2.80 will cause Cycles/EEVEE crashes for most users. This bug has been reported to the developers here: [T60094](https://developer.blender.org/T60094). This bug has been confirmed and set as a _high priority_. The developers stated that they will fix all high priority bugs before the release of Blender 2.80 (_Update: they did not fix this bug_). See our issue tracker for [what we know about this bug](https://github.com/rlguy/Blender-FLIP-Fluids/issues/403#issuecomment-511663031).
- A bug in Blender 2.80 will prevent other simulations (rigid body, cloth) from running if there is a FLIP Fluids simulation present in the scene. This bug has been reported to the developers here: [T60136](https://developer.blender.org/T60136). This bug is related to the issue above and has been confirmed as _medium priority_.
- Two bugs in Blender 2.80 will make it not possible to export a FLIP Fluids simulation to Alembic. This bug has been reported to the developers here: [T65816](https://developer.blender.org/T65816) and here: [T67627](https://developer.blender.org/T67627)

***

### How do I download the FLIP Fluids addon from the Blender Market?

Upon purchase you will be given download links and receive an email receipt containing download links. If you need to download at a later time then you will find product downloads in your Blender Market account 'Orders' page: https://blendermarket.com/account/orders

![Blender Market Account Orders](http://rlguy.com/blender_flip_fluids/images/blender_market_account_orders.jpg "Blender Market Account Orders")

A list of the current product downloads can be found [[here|FLIP-Fluids-Downloads]]

If you have purchased the addon without an account, then you can use the Blender Market [Order Retrieval System](https://support.blendermarket.com/buying/how-to-retrieve-your-purchase).

***

### I have purchased the FLIP Fluids addon, but the product is not in my account orders.

See this help topic for how to retrieve your product purchase: [Blender Market Support: How to retrieve your purchase](https://support.blendermarket.com/buying/how-to-retrieve-your-purchase).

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

### Can the FLIP Fluids simulator be used to produce scientific/engineering simulations?

In general, the simulator should not be used for scientific/engineering purposes where accuracy and validation is important. The simulator and simulation method is designed for use in computer graphics applications where complete accuracy is not needed and the fluid just needs to look 'good'. Many shortcuts are taken during simulation in order to reduce processing time which also reduces simulation accuracy.

Some of the features/parameters in the simulator are not physically based, do not correspond to real-world physical values, and are just graphics tricks to help produce visually pleasing results. The simulator will not contain many of the parameters that you would find in a simulator aimed towards producing scientific/engineering simulations.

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

***

### Is the FLIP Fluids simulator GPU accelerated?

The FLIP Fluids simulator is not GPU accelerated. As of addon version 1.0.4, GPU acceleration features using OpenCL have been removed and all GPU methods have been entirely replaced with higher performance CPU methods.