This document details additional notes and applications for the Inflow object [[Constrain Fluid Velocity|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Inflow-Object-Settings#parameters]] parameter.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/60db17fe-fac4-4383-9792-90d7acf4d705)

- [What does this setting do?](#what-does-this-setting-do)
- [What are the applications of enabling this setting?](#what-are-the-applications-of-enabling-this-setting)
  * [Slowing Inflow Fluid Emission](#slowing-inflow-fluid-emission)
  * [Pushing Around Fluid When Submerged](#pushing-around-fluid-when-submerged)
  * [Creating a Submerged Pipe That Fills a Tank](#creating-a-submerged-pipe-that-fills-a-tank)

## What does this setting do?

By default (when this option is disabled), an inflow object works by filling empty space with fluid. After the fluid is spawned, the simulation immediately takes control of the fluid and drops the fluid according to the force of gravity.

When this option is enabled, instead of giving control completely to the simulation, the inflow will force the fluid inside of the object to match the inflow emission velocity. This is what is meant by _constraining_ the fluid velocity.

## What are the applications of enabling this setting?

This section will detail a few interesting use cases for enabling this setting.

### Slowing Inflow Fluid Emission

When this option is disabled, spawned fluid immediately begins dropping to the ground due to gravity. This speed may be too fast, producing too much fluid for the effect you want to achieve. By enabling this option and setting a low inflow velocity, you can force the fluid to emit from the inflow more slowly.

**Tip:** The liquid can still flow out of the inflow even when set at (0, 0, 0) velocity. To slow down the stream further, increasing the [[Domain > Advanced > Min Substeps|Domain-Advanced-Settings#frame-substeps]] value can help by enforcing the constrained velocity more frequently.

<p align="center"><img width="600px" src="http://rlguy.com/blender_flip_fluids/images/constrain_fluid_velocity_enabled_vs_disabled.jpg"></p>

### Pushing Around Fluid When Submerged

Inflow objects only emit fluid where there is empty space. When this option is disabled, the inflow will do nothing when completely submerged. By enabling this option, you can use a submerged inflow to push around fluid, since this option forces fluid to match its emission velocity. 

<a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/275599097-ab7b2e74-6efc-4dd8-9031-fcf43ba298d1.mp4">Example Animation</a>

### Creating a Submerged Pipe That Fills a Tank

A common fluid simulation idea is to create an inflow to fill an object from the bottom up. But when enabling the constrain fluid velocity, the submerged inflow will only push around fluid. No new fluid will be created! It will take some modifications to make this work.

A solution is to create an actual pipe! In real life, a tank would be filled using a pipe where the fluid is sourced elsewhere and perhaps uses a machine to 'pump' the liquid into the tank.To create a scenario within the simulator where an inflow can fill up a tank, a pipe obstacle object will need to be created with an inflow located inside of the pipe object. The inflow velocity setting will act as the 'pump' that pushes fluid through the pipe and fills up the tank.

<p align="center"><img width="600px" src="http://rlguy.com/blender_flip_fluids/images/constrain_fluid_velocity_pipe_example.jpg"></p>

_**Important Note:** That gap between the inflow and the back of the 'pipe' is necessary for fluid to flow. If there was no gap, the fluid simulation solver would treat the fluid is if it was stuck against a vacuum and the fluid would 'stick' to the back of the pipe. It can be a good idea to additionally place an outflow at the back of the pipe to ensure that there is always an airgap and fluid does not fill the gap._

Using this pipe setup, the inflow is now able to push out fluid and fill up the tank, even when submerged. The pipe object that surrounds the inflow prevents outside fluid from entering the inflow object and being recirculated.

<a href="https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/5bc68065-20f4-49ab-baa5-354c4689829b">Example Animation</a>
