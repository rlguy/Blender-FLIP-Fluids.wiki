- [FLIP Fluids 2.0 - 2025 Development Update](#flip-fluids-20---2025-development-update)
- [FLIP Fluids 2.0 - 2024 Development Update](#flip-fluids-20---2024-development-update)
  * [FLIP Fluids 2.0 Sparse Domain](#flip-fluids-20-sparse-domain)
- [FLIP Fluids 2.0 - 2023 Development Update](#flip-fluids-20---2023-development-update)
  * [How is the development of FLIP Fluids 2.0 progressing?](#how-is-the-development-of-flip-fluids-20-progressing)
  * [Why re-write the FLIP Fluids addon and simulator?](#why-re-write-the-flip-fluids-addon-and-simulator)
  * [Will the FLIP Fluids 2.0 codebase be open source?](#will-the-flip-fluids-20-codebase-be-open-source)
  * [Will you develop simulation systems outside of liquid simulation?](#will-you-develop-simulation-systems-outside-of-liquid-simulation)
  * [Will the FLIP Fluids 2.0 engine be GPU accelerated?](#will-the-flip-fluids-20-engine-be-gpu-accelerated)
  * [What types of features can be expected in FLIP Fluids 2.0?](#what-types-of-features-can-be-expected-in-flip-fluids-20)

# FLIP Fluids 2.0 - 2025 Development Update

Just a short update for this year, but we'll answer a question that we're often asked: Yes, the FLIP Fluids 2.0 project is still active and under development! The project is progressing slow but steady, and at the moment, we do not have a planned release date.

A video update covering the 2025 year of development will not be produced for this year - these videos take time away from development and we have decided to portion more time resources towards developing FLIP Fluids 2.0 during 2026. As a small team, we need all the time we can get.

Much of the 2025 year of development has not been very visually interesting - most of the development has been related to code design, architecture, and infrastructure work. If there is interest, I (rlguy) may put together a writeup more targeted towards developers.

# FLIP Fluids 2.0 - 2024 Development Update

**_The following text is an edited transcript from the [FLIP Fluids Addon Development Update 2024 video (timestamp 00:00 - 04:00)](https://youtu.be/GOuV0loiH2M)_**.

Hello and welcome to this video!
This time, it's a bit later than usual – and for a good reason. As you’ve probably noticed, we’ve been working hard on Version 2.0 of the FLIP Fluids Addon. And to be upfront: we’re far from done!

Our goal is to push performance and features to the max, and that requires a lot of research, coding, debugging, and testing. Let’s start with some visual examples before we move on to the latest numbers and development updates for FLIP Fluids Version 1.

In the background, you can already see an animation – the first-ever visualized simulation from FLIP Fluids 2.0!
Let me explain what this is all about...

## FLIP Fluids 2.0 Sparse Domain

As was mentioned in our last development update, one of the core design features of the FLIP Fluids 2.0 engine is a fully sparse domain system. This sparse domain is a major improvement for both performance and resource usage compared to the current engine.

But what exactly is a sparse domain? Let's first explain how the FLIP Fluids 1.0 domain works.

![image](https://github.com/user-attachments/assets/56f67e83-549b-4c4d-a16e-f3c730f86d2e)

In 1.0, the domain is a static grid that fills the entire domain box. The benefit of this dense domain is that it was simple to implement, but the downside is that this can be an excessive waste of system resources. All of that empty space requires memory and extra computations that harm performance. This is why we have always recommended to size the domain in a way that reduces empty space as much as possible.

![image](https://github.com/user-attachments/assets/2268d22a-4208-40e5-b051-2da29fc10be0)

For FLIP Fluids 2.0, we are building a smarter domain. A domain that is dynamic and changes shape from frame-to-frame. With this new domain system, resources are only used and computed over where the fluid exists. This is what we mean by a "sparse domain".

![image](https://github.com/user-attachments/assets/be51ed37-7f07-46da-bbe2-b9331ef1afe5)

Decreasing resource usage in this way will enable you to create larger, more detailed, and more complex simulations.

![image](https://github.com/user-attachments/assets/e7c9896c-a4a9-45d4-bc7c-0565e440a4e3)

In this 2D visualization, you can see that the sparse domain requires about half of the resources compared to a dense domain. But in 3D, the benefits can be larger in certain situations.

![image](https://github.com/user-attachments/assets/9f03ea6a-74ab-4ce2-8921-88abba319cc0)

In 2D, this narrow stream uses about 30% of the domain area while in 3D, only 7% of the domain volume is used.

And the savings can improve even more in higher detail and larger simulations.

![image](https://github.com/user-attachments/assets/ccd6163d-cad6-4990-8874-a2b087d2ebd5)

After doubling the resolution detail and scale of this setup, less than 3% of the domain volume is used.

![image](https://github.com/user-attachments/assets/c239093f-83d0-4f15-aa41-8b8f2d30993e)

With a sparse domain, you can create a domain box as large as you want and you will not see any resource penalty from empty space. In this example, it is like you can create a moving domain.

![image](https://github.com/user-attachments/assets/cfdfe779-d31b-419f-aa26-64c824e9885c)

A sparse domain doesn't just improve memory usage. There are also huge performance and speed benefits. A dense domain requires traversing a large memory footprint. Accessing memory in RAM is slow, and if there is a lot of empty space, the CPU can spend a long time waiting until there is a piece of fluid to operate on.

With a sparse domain, the simulator is only focusing on areas where the fluid exists. This reduces the amount of RAM accesses and also helps keep more relevant fluid data in the CPU cache. CPU cache memory is so much faster to access compared to RAM, and efficient cache usage results in less CPU downtime and increased CPU utilization.

# FLIP Fluids 2.0 - 2023 Development Update

**_The following text is an edited transcript from the [FLIP Fluids Addon Development Update 2022-2023 video (timestamp 11:15)](https://youtu.be/CQ3wpIyZlm4?si=LC1pHEoE83Jt_YOt&t=675)_**.

As was mentioned in the last development video, we had been working on a new project to expand the simulation and visual effects capabilities of Blender. We have now been developing this project for a bit over two years and we want to share more details with you about this project.

Beginning in May 2021 we had started a complete re-write and re-design of both the liquid simulation engine and FLIP Fluids addon. This project will be released as a ~free update to the FLIP Fluids addon~* and we are currently naming this project **FLIP Fluids 2.0**.

> \***Update April 21 2026:** Due to a change in marketplace policy, whether FLIP Fluids 2.0 will be included as a free update will depend when a FLIP Fluids addon license was purchased. In short, licenses purchased before May 12 2026 will include FLIP Fluids 2.0 as a free update. Purchases on or after May 12 2026 will adopt the Superhive Market "Support Period" policy. Read more here: [[FAQ: Are future version updates free?|Frequently-Asked-Questions#are-future-version-updates-free]]

This is an ongoing project and there are still a lot of unknowns to us for what some aspects of this project will become. We will only be updating you with details on our solid plans for this project. We won't be speaking on features that are currently in an experimental stage or features that may not end up working out in the end in order to avoid disappointment if we are unable to reach those goals.

You may have some questions about this project, and we have seen a few from you since our last development video. We are now ready to share with you some more quick details about FLIP Fluids 2.0.

## How is the development of FLIP Fluids 2.0 progressing?

Development of FLIP Fluids 2.0 has been slow but steady. Over the last year, we have been portioning a larger amount of development time towards the FLIP Fluids 2.0 project versus the current FLIP Fluids addon in order to accelerate development. This has meant that the current FLIP Fluids addon has received less development attention in large new features, but we are still continuing to maintain, update, fix bugs, and add smaller improvements in each version release.

There is still a long way to go in development before the FLIP Fluids 2.0 project will be ready for launch and we do not have a set timeline at this moment. Keep in mind that the we had also spent a few years on development and testing of the current FLIP Fluids addon before the product was able to meet our high standard of quality. We will let you know when we are more certain of a date for a beta release or a full launch of the FLIP Fluids 2.0 project.

## Why re-write the FLIP Fluids addon and simulator?

There are a few reasons why the simulator and addon are undergoing a re-write instead of modifying the current FLIP Fluids addon:

- When we first created the FLIP Fluids addon, we had never expected the addon to grow as large or as popular as it is today in the Blender community. We have learned a lot about simulation and Blender addon development since the initial release over the last five years. Some design decisions made early on and some developments of Blender that we did not expect have resulted in deep design issues within the addon that have impacted our development in a negative way. These design issues have limited our ability to progress on some of the most requested features and improvements, especially in improving performance. Our long-term goals for the FLIP Fluids addon have outgrown the current engine and a re-write is the best path for us towards meeting these goals.
- One of the largest design changes for FLIP Fluids 2.0 will be that the simulation engine will run outside of Blender rather than directly inside of Blender's Python environment. This gives us more control over how we can ensure stability while the simulation is running, allows us to work around limitations of running the simulator directly within Blender, and allows us to further improve performance. Moving the engine outside of Blender is just a technical detail - the integration with the addon will still feel the same to the artist. The only difference that you will see is that running a simulation will start a separate application that runs in the background.

## Will the FLIP Fluids 2.0 codebase be open source?

FLIP Fluids 2.0 will continue to be an open source project. Moving the simulation engine outside of Blender technically allows for closing the source code of the engine, but we have zero interest in doing this. We are committed to open source development and will continue to distribute the source code under open source licenses such as the GPL and MIT licenses.

## Will you develop simulation systems outside of liquid simulation?

After FLIP Fluids 2.0 is launched, we do plan to extend the engine to handle other types of simulations outside of liquid simulation. A large part of the design of the new simulation engine is to allow for us to more easily extend the codebase to handle other types of simulations in future development. We are not certain which types of simulations we will start on first, but any simulations outside of liquids will be released as a separate product in order to fund development.

## Will the FLIP Fluids 2.0 engine be GPU accelerated?

We are experimenting with speeding up some computations using the GPU, but GPU acceleration will not be a major feature of the FLIP Fluids 2.0 engine. A real-time simulator that runs fully on the GPU is not something that is realistic for us to develop at the moment. For the initial release, GPU acceleration features may be limited to NVIDIA hardware.

## What types of features can be expected in FLIP Fluids 2.0?

Our primary goals for the FLIP Fluids 2.0 engine are to greatly improve performance and to remove design limitations that have prevented us from developing some of the most requested features and improvements. Here are some quick notes on some of the more important features that we are designing into the engine:

- Sparse and adaptive domain simulation to improve performance and reduce resource usage, allowing for much larger simulation effects.
- Ability to animate the domain position and dimensions to reduce the amount of simulated liquid in effects that require moving over large distances.
- Improvements on domain boundary conditions. For example, setting domain walls with inflow or outflow speeds, setting a water level to maintain, generating ocean waves, and more.
- Decoupled baking workflow to optionally separate the baking and re-baking of different simulation components: fluid particle simulation, mesh generation, whitewater generation, and other simulation processes.
- Updated whitewater simulator. Blender has massively improved the efficiency of particle rendering in both speed and resource usage. Being able to generate and render more particles allows us to make some nice improvements in realism for how whitewater can be generated.
- Support for multiple simulation domains within a Blend file.
- Possible particle system support. Depending on the development of simulation nodes or Blender's plans for a new particle system, we may be able to add support for particles systems as inputs into the simulator.
- These are just a few, and there will be many more changes, improvements, workflow features, and surprises for FLIP Fluids 2.0.

Thank you for taking time to listen about what we have been working on. The Blender community has been so friendly and supportive during the development of the FLIP Fluids addon project and it has been a real pleasure to develop this tool for the community. We are looking forward to the day we can launch the FLIP Fluids 2.0 project and are so excited to see all of the animations and effects that you will create. We are certain that the wait will be worth it.