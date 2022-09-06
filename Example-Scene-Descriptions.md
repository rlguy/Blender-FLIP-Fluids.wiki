# FLIP Fluids Addon Example Scenes

On this page you will find details about the example scenes included with the **FLIP Fluids** addon. You may download the example scenes from the [[FLIP Fluids product downloads|FLIP-Fluids-Downloads]] after purchasing the addon. Many scenes include full render setups and detailed notes.

- [Getting Started Guide](Example-Scene-Descriptions#getting-started-guide)
- [Surface Tension Examples](Example-Scene-Descriptions#surface-tension-examples)
  * [daredevil_dripping_wax_effect.blend](Example-Scene-Descriptions#daredevil-dripping-wax-effectblend)
  * [flip_text_sheeting_splash.blend](Example-Scene-Descriptions#flip-text-sheeting-splashblend)
  * [strawberry_splash.blend](Example-Scene-Descriptions#strawberry-splashblend)
  * [surface_tension_zero_gravity_splash.blend](Example-Scene-Descriptions#surface-tension-zero-gravity-splashblend)
  * [surface_tension_pour.blend](Example-Scene-Descriptions#surface-tension-pourblend)
  * [zero_gravity_blobs.blend](Example-Scene-Descriptions#zero-gravity-blobsblend)
- [Force Field Examples](Example-Scene-Descriptions#force-field-examples)
  * [point_force_rhino.blend](Example-Scene-Descriptions#point-force-rhinoblend)
  * [surface_force_mobius_strip.blend](Example-Scene-Descriptions#surface-force-mobius-stripblend)
  * [surface_force_fluid_adhesion.blend](Example-Scene-Descriptions#surface-force-fluid-adhesionblend)
  * [surface_force_curved_ocean.blend](Example-Scene-Descriptions#surface-force-curved-oceanblend)
  * [volume_force_control_object.blend](Example-Scene-Descriptions#volume-force-control-objectblend)
  * [volume_force_animated_character.blend](Example-Scene-Descriptions#volume-force-animated-characterblend)
  * [curve_guide_force_field.blend](Example-Scene-Descriptions#curve-guide-force-fieldblend)
  * [stairstep_ocean.blend](Example-Scene-Descriptions#stairstep-oceanblend)
  * [boat_race.blend](Example-Scene-Descriptions#boat-raceblend)
- [Camera Tracked Footage Examples](Example-Scene-Descriptions#camera-tracked-footage-examples)
  * [stairstep_tracked_footage.blend](Example-Scene-Descriptions#stairstep-tracked-footageblend)
- [Attribute and Motion Blur Examples](Example-Scene-Descriptions#attribute-and-motion-blur-examples)
  * [Basic Setups](Example-Scene-Descriptions#basic-setups)
    + [0_basic_pointcloud.blend](Example-Scene-Descriptions#0-basic-pointcloudblend)
    + [1_basic_motion_blur.blend](Example-Scene-Descriptions#1-basic-motion-blurblend)
    + [2_velocity_shader.blend](Example-Scene-Descriptions#2-velocity-shaderblend)
    + [3_id_random_point_size.blend](Example-Scene-Descriptions#3-id-random-point-sizeblend)
    + [4_lifetime_based_point_size.blend](Example-Scene-Descriptions#4-lifetime-based-point-sizeblend)
  * [Full Setups](Example-Scene-Descriptions#full-setups)
    + [surface_age.blend](Example-Scene-Descriptions#surface-ageblend)
    + [surface_color.blend](Example-Scene-Descriptions#surface-colorblend)
    + [surface_velocity.blend](Example-Scene-Descriptions#surface-velocityblend)
    + [surface_vorticity.blend](Example-Scene-Descriptions#surface-vorticityblend)
    + [whitewater_lifetime.blend](Example-Scene-Descriptions#whitewater-lifetimeblend)
    + [whitewater_velocity.blend](Example-Scene-Descriptions#whitewater-velocityblend)
- [Test Case Examples](Example-Scene-Descriptions#test-case-examples)
  * [cascading_water_feature.blend](Example-Scene-Descriptions#cascading-water-featureblend)
  * [fluid_in_an_invisible_box.blend](Example-Scene-Descriptions#fluid-in-an-invisible-boxblend)
  * [viscous_net.blend](Example-Scene-Descriptions#viscous-netblend)
  * [lighthouse.blend](Example-Scene-Descriptions#lighthouseblend)


# Getting Started Guide

Step-by-step Blend file examples can be found in our beginner-friendly written tutorial: **[[Creating Your First FLIP Fluids Simulation|Creating-Your-First-FLIP-Fluids-Simulation]]**.

![smooth_viscous_liquid_progress](https://user-images.githubusercontent.com/4285191/188757257-11ea77b1-6f8c-42f7-bb99-39831e5bee53.jpg)

# Surface Tension Examples

The following scenes showcase the FLIP Fluids surface tension solver, first introduced in version 1.0.5. These scenes are compatible with Blender 2.8 or later.

## daredevil_dripping_wax_effect.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate a similar effect as seen in the first shot of the <a href="https://youtu.be/KFYFh8w4758">Daredevil television show intro</a>.<br>

Estimated bake time: 1h40m run on an Intel i7-7700 @ 3.60GHz CPU at a resolution of 220.<br>

Estimated cache size: 7.7 GB.

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-daredevil.jpg">
<p align="center"><a href="https://gfycat.com/teemingfrigidchihuahua">Example Render</a></p>
</sub></td>
</table>

## flip_text_sheeting_splash.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate a similar text-splash effect as seen in our sheeting effects announcement video.<br>

Estimated bake time: 10m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 350.<br>

Estimated cache size: 1.2 GB.

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-flip_sheet.jpg">
<p align="center"><a href="https://twitter.com/FlipFluids/status/1089914805761331205">Example Render</a></p>
</sub></td>
</table>

## strawberry_splash.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate the strawberry splash effect in the forground of the example render.<br>

Estimated bake time: 1h00m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 320.<br>

Estimated cache size: 3.3 GB.

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-strawberry.jpg">
<p align="center"><a href="https://gfycat.com/BeautifulWealthyFreshwatereel">Example Render</a></p>
</sub></td>
</table>

## surface_tension_zero_gravity_splash.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate the surface tension splash effect in the forground of the example render.<br>

Estimated bake time: 57m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 300.<br>

Estimated cache size: 1.5 GB.

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-zerog_splash.jpg">
<p align="center"><a href="https://gfycat.com/AnimatedOccasionalGlassfrog">Example Render</a></p>
</sub></td>
</table>

## surface_tension_pour.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate the pouring effect with dripping strands as seen in the example render.<br>

Estimated bake time: 2h15m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 350.<br><br>
Estimated cache size: 4.5 GB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-pour.jpg">
<p align="center"><a href="https://gfycat.com/ScaredMediumHydra">Example Render</a></p>
</sub></td>
</table>

<!--
Comment: file needs to be reworked to be compatible with latest surface tension changes
## zero_gravity_blobs.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate the high surface tension zero gravity effect as seen in the example render.<br>

Estimated bake time: 11h30m run on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 180.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-blobgrid.jpg">
<p align="center"><a href="https://gfycat.com/AdorableAffectionateInsect">Example Render</a></p>
</sub></td>
</table>
-->

# Force Field Examples

The following scenes showcase the [[FLIP Fluids force field feature set|Force-Field-Object-Settings]] first introduced in version 1.0.9. These scenes are only compatible with Blender 2.82 or later.

All force field example scenes contain detailed notes about the simulation setup and settings.

## point_force_rhino.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, a repelling point force is used to agitate the shape of a rhino. A volume force is used to mold fluid into the shape of the rhino.<br>

Estimated bake time: 41m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 150.<br><br>
Estimated cache size: 1.00 GB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-point_rhino.jpg">
<p align="center"><a href="https://gfycat.com/activegrippingafricanaugurbuzzard">Example Render</a></p>
</sub></td>
</table>

## surface_force_mobius_strip.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, a surface force is used to attract fluid to flow along the side of a Möbius Strip, a one sided object with non-manifold geometry.<br>

Estimated bake time: 28m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 120.<br><br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-mobius_strip.jpg">
<p align="center"><a href="https://gfycat.com/blueunevenlamprey">Example Render</a></p>
</sub></td>
</table>

## surface_force_fluid_adhesion.blend

<table>
<tr>
<td width="60%" valign="top">

Getting fluid to effectively stick to a moving object can be difficult in fluid simulation. In this example scene, an attractive surface force is used to aid in fluid adhesion against animated obstacle.<br>

Estimated bake time: 23m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 140.<br><br>
Estimated cache size: 622 MB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-fluid_adhesion.jpg">
<p align="center"><a href="https://gfycat.com/cloudythirdhoiho">Example Render</a></p>
</sub></td>
</table>

## surface_force_curved_ocean.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, a surface force is used to align the direction of gravity to a curved triangle surface to create a warped section of an ocean.<br>

Estimated bake time: 4h02m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 400.<br><br>
Estimated cache size: 28.3 GB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-curved_ocean.jpg">
<p align="center"><a href="https://gfycat.com/idioticposhfallowdeer">Example Render</a></p>
</sub></td>
</table>

## volume_force_control_object.blend

<table>
<tr>
<td width="60%" valign="top">

[Fluid Control Objects](https://docs.blender.org/manual/en/2.79/physics/fluid/types/control.html) were a feature in the older Blender Elbeem simulator that could be used to create 3D fluid shapes. Since Blender 2.82+, this feature has been removed. Our FLIP Fluids volume force can be used to mimic and improve on the older control object feature. In this example scene, an animated volume force is used to mold the fluid into the shape of Blender's Suzanne Monkey model rising out of a pool of liquid.<br>

Estimated bake time: 28m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 100.<br><br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-control_object.jpg">
<p align="center"><a href="https://gfycat.com/readyhairydutchshepherddog">Example Render</a></p>
</sub></td>
</table>

## volume_force_animated_character.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, an animated character is used as a volume force to create a powerful fluid monster. This scene uses EEVEE for a quick render.<br>

Estimated bake time: 10h20m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 450.<br><br>
Estimated cache size: 50.8 GB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-animated_character.jpg">
<p align="center"><a href="https://gfycat.com/adorableflusteredasianconstablebutterfly">Example Render</a></p>
</sub></td>
</table>

## curve_guide_force_field.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, a curve guided force field is used to direct fluid to flow along and spin around a Bézier Curve object.<br>

Estimated bake time: 17m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 250.<br><br>
Estimated cache size: 875 MB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-curve_guide.jpg">
<p align="center"><a href="https://gfycat.com/alertnewcoral">Example Render</a></p>
</sub></td>
</table>

## stairstep_ocean.blend

<table>
<tr>
<td width="60%" valign="top">

Added by popular request!<br>

In this example scene, a pool of splashy fluid grows into the shape of a cornered stairstep before fluid balls drop in the direction of the step shaped normals. The fluid then shrinks back down into the original pool shape where a vortex is then created to remove the fluid.<br>

As a whole, this simulation setup is more complex than our other example scenes, containing many keyframes, moving parts, and multiple force fields, but when broken down into parts it is actually not all the complicated and just use the fundamentals displayed in our other force field scenes.<br>

Estimated bake time: 10h10m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 418.<br><br>
Estimated cache size: 96.20 GB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-stairstep_ocean.jpg">
<p align="center"><a href="https://gfycat.com/warlikesecondaryfieldmouse">Example Render</a></p>
</sub></td>
</table>

## boat_race.blend

<table>
<tr>
<td width="60%" valign="top">

Added by popular request!<br>

In this example scene, a surface force is used to attract fluid and align to the curved race track geometry while two boats race around the track. The track model and racing animation are based on <a href="https://youtu.be/zUYjVAsIpwM">Derek Elliott's "Racing Cars in Blender 2.8!" tutorial</a>.<br>

Due to the high final resolution of 800, 32 GB of RAM is recommended to run this simulation.<br>

Estimated bake time: 11h21m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 800.<br><br>
Estimated cache size: 28.70 GB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-boat_race.jpg">
<p align="center"><a href="https://gfycat.com/thirstyhalfduck">Example Render</a></p>
</sub></td>
</table>

# Camera Tracked Footage Examples

The following scenes supply camera tracked footage and scale models so that you can experiment with compositing!

## stairstep_tracked_footage.blend

<table>
<tr>
<td width="60%" valign="top">

Added by popular request!<br>

In this example scene, a staircase is modeled to scale to match camera tracked footage of a real life staircase. A fluid simulation is then run and composited over the camera tracked footage. In the animation, fluid spreads along the surface of the stairwell and up walls before a strange force pulls and pushes around the fluid.<br>

Estimated bake time: 10h45m on an Intel i7-7700 @ 3.60GHz CPU at a final resolution of 420.<br><br>
Estimated cache size: 17.70 GB.<br>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-camera_tracked_steps.jpg">
<p align="center"><a href="https://gfycat.com/happyimmediatehind">Example Render</a></p>
</sub></td>
</table>

# Attribute and Motion Blur Examples

The following scenes provide simple and quick demonstrations for how to use Blender's recent attribute features in applications such as motion blur rendering, attribute based shading, and for use in geometry nodes. The features used in these example files require an installation of Blender 3.1 or later.

## Basic Setups

These scenes provide minimal and basic setups that contain detailed notes - useful for learning the fundamentals of how to use attributes in Blender! These scenes focus on attribute setups for whitewater particles, but the same concepts apply to the liquid surface.

Refer to the [[Domain Attribute Documentation|Domain-Attributes-and-Data-Settings]] for more information on attributes and the FLIP Fluids addon.

### 0_basic_pointcloud.blend

<table>
<tr>
<td width="60%" valign="top">

<p>This example .blend file demonstrates a basic set up for converting
the whitewater simulation meshes to pointcloud objects using a
geometry node group.</p>

<p>Blender 3.1's new pointcloud object type make rendering many points
much more efficient in both render speed and memory usage compared
to default particle instancing. Pointclouds will allow you to render
more particles than you ever could before.</p>

<p>Pointclouds also add support motion blur and attribute rendering,
allowing for interesting effects.</p>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/0_basic_pointcloud_thumbnail.jpg">
</sub></td>
</table>

### 1_basic_motion_blur.blend

<table>
<tr>
<td width="60%" valign="top">
<p>This example .blend file demonstrates a basic motion blur set up
for both the fluid surface and whitewater particles using geometry
nodes. This type of motion blur is only available for the Cycles
render engine.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/1_basic_motion_blur_thumbnail.jpg">
<p align="center"><a href="https://gfycat.com/tastydishonestamericanshorthair">Example Render</a></p>
</sub></td>
</table>

### 2_velocity_shader.blend

<table>
<tr>
<td width="60%" valign="top">
<p>This example .blend file demonstrates a basic velocity based shader set 
up for whitewater particles using attributes. This type of feature is 
only available for the Cycles render engine.</p>

<p>In addition to the velocity based shader, the velocity is also used
to render the particles with motion blur.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/2_whitewater_velocity_attribute_thumbnail.jpg">
<p align="center"><a href="https://gfycat.com/necessarywhisperedbarbet">Example Render</a></p>
</sub></td>
</table>

### 3_id_random_point_size.blend

<table>
<tr>
<td width="60%" valign="top">
<p>This example .blend file demonstrates a basic geometry node set up
for randomizing particle sizes using a FLIP ID attribute. This 
Attribute is also used in a shader to randomize particle color. 
This type of feature is only available for the Cycles render engine.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/3_whitewater_id_attribute_thumbnail.jpg">
<p align="center"><a href="https://gfycat.com/deliciousactualamericanlobster">Example Render</a></p>
</sub></td>
</table>

### 4_lifetime_based_point_size.blend

<table>
<tr>
<td width="60%" valign="top">
<p>This example .blend file demonstrates a basic geometry node set up
for using the FLIP Lifetime attribute to scale down particles before
they despawn.</p>

<p>The lifetime attribute values are the time remaining before a particle 
is removed from the simulation. When the lifetime value reaches 0.0, 
the particle is removed. This attribute is also used in a shader to 
change the color of the particle as its lifetime progresses. This type 
of feature is only available for the Cycles render engine.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/4_whitewater_lifetime_attribute_thumbnail.jpg">
<p align="center"><a href="https://gfycat.com/portlyhoarsechipmunk">Example Render</a></p>
</sub></td>
</table>

## Full Setups

Scenes from our **2021 - 2022 FLIP Fluids Addon Development Video ([beginning at timestamp 7:06](https://youtu.be/icoPAy2BEYE?t=426))**.

These scenes provide full render setups and more complex node groups that expand on the concepts within our basic attribute examples. For notes on the basics of attributes, refer to the _Basic Setups_ example scenes.

Refer to the [[Domain Attribute Documentation|Domain-Attributes-and-Data-Settings]] for more information on attributes and the FLIP Fluids addon.

### surface_age.blend

<table>
<tr>
<td width="60%" valign="top">
<p>Example using the Surface Age attribute.</p>

<p>The age attribute measures how long the fluid has existed in the simulation. Age values are measured in seconds and start at a value of 0.0s when the fluid is spawned from a Fluid or Inflow object.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/surface_age_attribute_thumbnail.jpg">
<p align="center"><a href="https://youtu.be/icoPAy2BEYE?t=532">Timestamp at 8:52</a></p>
</sub></td>
</table>

### surface_color.blend

<table>
<tr>
<td width="60%" valign="top">
<p>Example using the Surface Color attribute including color blending and mixing.</p>

<p>Color attributes allow for you to set a color for each Fluid or Inflow object. Enabling the color mixing feature allows for colors to blend together!</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/surface_color_attribute_thumbnail.jpg">
<p align="center"><a href="https://youtu.be/icoPAy2BEYE?t=545">Timestamp at 9:05</a></p>
</sub></td>
</table>

### surface_velocity.blend

<table>
<tr>
<td width="60%" valign="top">
<p>Example using the Surface Velocity attribute.</p>

<p>In this shader, fast moving fluid glows a bright green.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/surface_velocity_attribute_thumbnail.jpg">
<p align="center"><a href="https://youtu.be/icoPAy2BEYE?t=606">Timestamp at 10:06</a></p>
</sub></td>
</table>

### surface_vorticity.blend

<table>
<tr>
<td width="60%" valign="top">
<p>Example using the Surface Vorticity attribute.</p>

<p>Fluid vorticity can be thought of as a measure of rotation - or how swirly or turbulent the liquid is in an area. In this shader, the glowing red color shows where the liquid is most turbulent.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/surface_vorticity_attribute_thumbnail.jpg">
<p align="center"><a href="https://youtu.be/icoPAy2BEYE?t=623">Timestamp at 10:23</a></p>
</sub></td>
</table>

### whitewater_lifetime.blend

<table>
<tr>
<td width="60%" valign="top">
<p>Example using the Whitewater Lifetime attribute.</p>

<p>The lifetime attribute values are the time remaining before a particle is removed from the simulation. When the lifetime value reaches 0.0, 
the particle is removed. In this shader, whitewater particles transition from blue to green as their lifetimes decrease.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/whitewater_lifetime_attribute_thumbnail.jpg">
<p align="center"><a href="https://youtu.be/icoPAy2BEYE?t=644">Timestamp at 10:44</a></p>
</sub></td>
</table>

### whitewater_velocity.blend

<table>
<tr>
<td width="60%" valign="top">
<p>Example using the Whitewater Velocity attribute.</p>

<p>Similar to the velocity attribute on the fluid surface, whitewater particles can also be shaded based on their motion.</p>
</td>
<td width="60%" valign="top">
<img src="https://rlguy.com/blender_flip_fluids/images/attribute_example_scenes/whitewater_velocity_attribute_thumbnail.jpg">
<p align="center"><a href="https://youtu.be/icoPAy2BEYE?t=717">Timestamp at 11:57</a></p>
</sub></td>
</table>

# Test Case Examples

The following four example scenes were used during the beta to test performance and features on users' systems. These scenes were created during early development of the simulator and some became popular posts on the Reddit [/r/Simulated](https://reddit.com/r/Simulated/) subreddit. These scenes are compatible with Blender 2.8 or later.

## cascading_water_feature.blend

<table>
<tr>
<td width="60%" valign="top">
A basic fluid simulation scene. Water cascades over a series of obstacles before flooding the base of the water feature.<br><br>
<table>
<tr><th><sub>Resolution</sub></th><th><sub>100</sub></th><th><sub>200</sub></th><th><sub>300</sub></th><th><sub>400</sub></th></tr>
<tr><th><sub>Bake Time</sub></th><td><sub>8m</sub></td><td><sub>52m</sub></td><td><sub>3h59m</sub></td><td><sub>10h24m</sub></td></tr>
<tr><th><sub>Mesh Size</sub></th><td><sub>2.0 GB</sub></td><td><sub>6.3 GB</sub></td><td><sub>15.8 GB</sub></td><td><sub>26.6 GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 @ 3.60GHz CPU<br> GTX 1070 8GB GPU</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/test_case-cascading_water_feature.png">
<p align="center"><a href="https://gfycat.com/pinkinsecurearachnid">Example Render (711 frames @ 60fps)</a></p>
</sub></td>
</table>

## fluid_in_an_invisible_box.blend

<table>
<tr>
<td width="60%" valign="top">
An invisible box tumbles over pillar supports while an inflow fills it with water. This simulation features fluid interaction with an animated rigid body obstacle and showcases the whitewater feature.<br><br>

<table>
<tr><th><sub>Resolution</sub></th><th><sub>100</sub></th><th><sub>200</sub></th><th><sub>300</sub></th><th><sub>400</sub></th></tr>
<tr><th><sub>Bake Time</sub></th><td><sub>9m</sub></td><td><sub>47m</sub></td><td><sub>3h02m</sub></td><td><sub>7h32m</sub></td></tr>
<tr><th><sub>Mesh Size</sub></th><td><sub>1.2 GB</sub></td><td><sub>5.5 GB</sub></td><td><sub>14.5 GB</sub></td><td><sub>31.4 GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 @ 3.60GHz CPU<br> GTX 1070 8GB GPU</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/test_case-fluid_in_an_invisible_box.jpg">
<p align="center"><a href="https://gfycat.com/SpryIllCicada">Example Render (901 frames @ 60fps)</a></p>
</sub></td>
</table>

## viscous_net.blend

<table>
<tr>
<td width="60%" valign="top">
A sticky grid drapes over a set of floating orbs. The orbs drop to the ground and the viscous net suddenly turns inviscid. This simulation features high quality mesh generation and showcases high viscosity buckling effects.<br><br>

<table>
<tr><th><sub>Resolution</sub></th><th><sub>65</sub></th><th><sub>100</sub></th><th><sub>150</sub></th><th><sub>200</sub></th></tr>
<tr><th><sub>Bake Time</sub></th><td><sub>18m</sub></td><td><sub>48m</sub></td><td><sub>2h31m</sub></td><td><sub>5h44m</sub></td></tr>
<tr><th><sub>Mesh Size</sub></th><td><sub>5.4 GB</sub></td><td><sub>11.6 GB</sub></td><td><sub>25.2 GB</sub></td><td><sub>45.0 GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 @ 3.60GHz CPU<br>  GTX 1070 8GB GPU</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/test_case-viscous_grid.jpg">
<p align="center"><a href="https://gfycat.com/ReflectingPointlessGadwall">Example Render (901 frames @ 60fps)</a></p>
</sub></td>
</table>

## lighthouse.blend

<table>
<tr>
<td width="60%" valign="top">

A massive wave splashes against a lighthouse. This scene will stress test the simulator. At the highest resolution, over 48 million fluid particles and 12 million whitewater particles will be simulated.<br>

<table>
<tr><th><sub>Resolution</sub></th><th><sub>125</sub></th><th><sub>250</sub></th><th><sub>375</sub></th><th><sub>500</sub></th></tr>
<tr><th><sub>Bake Time</sub></th><td><sub>21m</sub></td><td><sub>2h29m</sub></td><td><sub>9h05m</sub></td><td><sub>27h02m</sub></td></tr>
<tr><th><sub>Mesh Size</sub></th><td><sub>9.4 GB</sub></td><td><sub>42.3 GB</sub></td><td><sub>68.8 GB</sub></td><td><sub>104.3 GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 @ 3.60GHz CPU<br>GTX 1070 8GB GPU</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/test_case-lighthouse.jpg">
<p align="center"><a href="https://youtu.be/5s7L3ruVaXk?t=10s">Example Render (501 frames @ 25fps)</a></p>
</sub></td>
</table>