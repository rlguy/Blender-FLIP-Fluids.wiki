The purpose of this page is to provide responses to questions that we are frequently asked.

- [Do you plan to support Blender 2.8?](Frequently-Asked-Questions#do-you-plan-to-support-blender-28)
- [How do I download the FLIP Fluids addon from the Blender Market?](Frequently-Asked-Questions#how-do-i-download-the-flip-fluids-addon-from-the-blender-market)
- [I have purchase the FLIP Fluids addon but the product is not in my account orders.](Frequently-Asked-Questions#i-have-purchased-the-flip-fluids-addon-but-the-product-is-not-in-my-account-orders)
- [Are future version updates free?](Frequently-Asked-Questions#are-future-version-updates-free)
- [How do I update the FLIP Fluids addon to a new version?](Frequently-Asked-Questions#how-do-i-update-the-flip-fluids-addon-to-a-new-version)
- [Can I use the addon for commercial purposes?](Frequently-Asked-Questions#can-i-use-the-addon-for-commercial-purposes)
- [How is the FLIP Fluids addon licensed?](Frequently-Asked-Questions#how-is-the-flip-fluids-addon-licensed)
- [What are the limitations of the FLIP Fluids addon?](Frequently-Asked-Questions#what-are-the-limitations-of-the-flip-fluids-addon)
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

### What are the limitations of the FLIP Fluids addon?

Is the **FLIP Fluids addon** right for your project? The FLIP Fluids addon is a liquid simulation tool based on the popular FLIP simulation method which is short for **FL**uid **I**mplicit **P**article. You should always choose the right tool for the job, and like a hammer, this addon might not always be the right tool to use. 

There may be limitations in the FLIP Fluids development project, limitations in the FLIP simulation method, or limitations of Blender that may affect success in creating your desired fluid effect. See this documentation topic that details common limitations of the FLIP Fluids addon and Blender: **[Limitations of the FLIP Fluids addon](Limitations-of-the-FLIP-Fluids-addon)**.

***

### Can the FLIP Fluids simulator push around rigid body objects?

See [[Limitations of the FLIP Fluids addon: Fluid and Rigid Body Interaction|Limitations-of-the-FLIP-Fluids-addon#fluid-and-rigid-body-interaction]]

***

### Can the FLIP Fluids simulator be used to produce scientific/engineering simulations?

See [[Limitations of the FLIP Fluids addon: Usage in Scientific or Engineering simulations|Limitations-of-the-FLIP-Fluids-addon#usage-in-scientific-or-engineering-simulations]]

***

### Does the FLIP Fluids simulator support Blender forces and force fields?

See [[Limitations of the FLIP Fluids addon: Force Field Support|Limitations-of-the-FLIP-Fluids-addon#force-field-support]]

***

### Does the FLIP Fluids simulator support mixing multiple fluids and materials?

See [[Limitations of the FLIP Fluids addon: Multiple Fluid Interaction and Mixing Fluid Materials|Limitations-of-the-FLIP-Fluids-addon#usage-in-scientific-or-engineering-simulations]]

***

### My CPU is running under 100% usage while simulating. Is this normal?

Yes, it is normal for your CPU to run under 100% usage on average. CPU usage may be low on lower resolution simulations and is generally higher on high resolution simulations. Here are some explanations why the simulator is not running at 100% usage:

- Fluid simulation is very memory heavy problem and memory access is slow compared to how fast your CPU is. In the simulator, there are many threads accessing large amounts of memory at the same time. The CPU threads must occasionally stop calculations and wait for data to be fetched from memory and this is what commonly causes decreased CPU usage in the simulator. 
- Some calculations in the simulator are not able to be multithreaded efficiently and must be run on a single core. These sections of calculations create a bottleneck which lowers average CPU usage.
- The simulator may be running with too many threads enabled. It is possible that simulations could slow down from the overhead of running more threads than the simulator can handle efficiently. Some users with certain hardware (e.g. Xeon/Threadripper CPUs) may benefit from simulating with less threads enabled. You may experiment by changing the number of enabled threads in the [FLIP Fluid Advanced Settings](https://github.com/rlguy/Blender-FLIP-Fluids-Beta/wiki/Domain-Advanced-Settings). Try using half the number of threads and test whether you experience a speed-up in baking times.

Many simulations can be optimized for performance and detail by sizing the domain to tightly fit around your fluid effect. See this documentation topic: [[How large should I make my domain object?|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Object-Settings#how-large-should-i-make-my-domain-object]]

#### What CPU works best with the FLIP Fluids simulator?

The simulation calculations alternate between single threaded and multithreaded calculations. Single threaded calculation performance depends on high clock speed as well as high single threaded clock speed. Multithreaded performance depends on high clock speed and multiple cores.

A good all around processor for FLIP Fluids simulation baking would would have 4 - 12 cores (or 8 - 24 threads) with a high clock speed as well as a high boosted single threaded clock speed. High clock speed is the most important aspect of a CPU for this type of simulator in terms of performance. After around 12 cores, you will generally start see diminishing returns on performance when adding more cores. 

For highly threaded CPUs (such as Xeon/Threadripper), these perform best for large simulations with a lot of fluid that spend greater than 1 minute per frame. For example, large simulations run on the Threadripper 1950X (32 threads) bake at over twice the speed of an i7-7700 (8 threads) in our benchmarks. These types of CPUs are very fast for the mulithreaded calculations, but for the single threaded calculations, they don’t perform much quicker than any other CPU with the same clock speed.

Highly threaded CPUs are extremely fast for the mulithreaded calculations, but for the single threaded calculations, they don’t perform much quicker than any other CPU with the same clock speed. They also perform very well for running multiple simulations simultaneously when splitting up the threads between simulations.

#### Does caching on a hard disk drive versus a solid state drive affect performance?

Whether you are caching your simulations on a hard drive (HDD) or a solid state drive (SSD) can affect how quickly your simulation runs. The simulator saves simulation files to your HDD or SSD at the end of each frame, and the CPU cannot continue calculations until the files are finished writing. Generally, file write speed on a HDD is much slower than on a SSD and for this reason it is recommended to cache to a SSD if possible. 

For large simulations there will be more data to save to your HDD or SSD. The amount of data can often exceed 300 MB per frame. To test write performance for large files on your HDD vs SSD, you can try copying a 300 MB file. If your HDD is taking 5 seconds to copy this file vs 0.5 seconds on a SSD, this time difference can really add up over a large number of frames. 5 seconds spent on each frame for 500 frames adds up to over 40 minutes spent on just writing files! 

***

### Is the FLIP Fluids simulator GPU accelerated?

The FLIP Fluids simulator is not GPU accelerated. As of addon version 1.0.4, GPU acceleration features using OpenCL have been removed and all GPU methods have been entirely replaced with higher performance CPU methods.

The FLIP (**FL**uid **I**mplicit **P**article) simulation method is not very suitable for GPU processing. This is due to the nature of the types of calculations that the simulator runs. Many calculations require traversing large amounts of memory which is slow for GPU processing and some calculations are not parallelizable enough to benefit from running on a GPU. 

GPU acceleration features may be added in future development if there are methods found that show large benefits in performance.