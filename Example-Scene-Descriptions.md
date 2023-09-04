# FLIP Fluids Addon Example Scenes

On this page you will find details about the example scenes included with the **FLIP Fluids** addon. You may download the example scenes from the [[FLIP Fluids product downloads|FLIP-Fluids-Downloads]] after purchasing the addon. Many scenes include full render setups and detailed notes.

- [Getting Started Guide](#getting-started-guide)
- [Surface Tension Examples](#surface-tension_examples)
  - [daredevil_dripping_wax_effect.blend](#daredevil_dripping_wax_effectblend)
  - [flip_text_sheeting_splash.blend](#flip_text_sheeting_splashblend)
  - [strawberry_splash.blend](#strawberry_splashblend)
  - [surface_tension_zero_gravity_splash.blend](#surface_tension_zero_gravity_splashblend)
- [Force Field Examples](#force-field-examples)
  - [point_force_rhino.blend](#point_force_rhinoblend)
  - [surface_force_mobius_strip.blend](#surface_force_mobius_stripblend)
  - [surface_force_fluid_adhesion.blend](#surface_force_fluid_adhesionblend)
  - [surface_force_curved_ocean.blend](#surface_force_curved_oceanblend)
  - [volume_force_control_object.blend](#volume_force_control_objectblend)
  - [volume_force_animated_character.blend](#volume_force_animated_characterblend)
  - [curve_guide_force_field.blend](#curve_guide_force_fieldblend)
  - [stairstep_ocean.blend](#stairstep_oceanblend)
  - [boat_race.blend](#boat_raceblend)
- [Camera Tracked Footage Examples](#camera-tracked-footage-examples)
  - [stairstep_tracked_footage.blend](#stairstep_tracked_footageblend)
- [Attribute and Motion Blur Examples](#attribute-and-motion-blur-examples)
  - [Basic Setups](#basic-setups)
    - [0_basic_pointcloud.blend](#0_basic_pointcloudblend)
    - [1_basic_motion_blur.blend](#1_basic_motion_blurblend)
    - [2_velocity_shader.blend](#2_velocity_shaderblend)
    - [3_id_random_point_size.blend](#3_id_random_point_sizeblend)
    - [4_lifetime_based_point_size.blend](#4_lifetime_based_point_sizeblend)
  - [Full Setups](#full-setups)
    - [surface_age.blend](#surface_ageblend)
    - [surface_color.blend](#surface_colorblend)
    - [surface_velocity.blend](#surface_velocityblend)
    - [surface_vorticity.blend](#surface_vorticityblend)
    - [whitewater_lifetime.blend](#whitewater_lifetimeblend)
    - [whitewater_velocity.blend](#whitewater_velocityblend)
- [Test Case Examples](#test-case-examples)
  - [cascading_water_feature.blend](#cascading_water_featureblend)
  - [fluid_in_an_invisible_box.blend](#fluid_in_an_invisible_boxblend)
  - [viscous_net.blend](#viscous_netblend)
  - [lighthouse.blend](#lighthouseblend)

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

<table>
<tr><th><sub>Resolution</sub></th><td><sub>220</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223807775-98f14f9b-3611-416c-8abc-f4de8e413110.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>6h21m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>1h40m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>16.1GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>


</sub></td>
<td width="60%" valign="top">
<p align="center"><a href="https://user-images.githubusercontent.com/4285191/265226677-069b9211-10e9-4e0a-81d3-0ea8feb5c008.mp4">Example Render</a></p>
</sub></td>
</table>

## flip_text_sheeting_splash.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate a similar text-splash effect as seen in our sheeting effects announcement video.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>350</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223808184-d4ae79d1-c805-47b9-8c38-9c328bd4a2f3.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>10m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>2m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>0.9GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-flip_sheet.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265521919-2402de4f-9d17-4ea7-b926-798ae98d0146.mp4">Example Render</a></p>
</sub></td>
</table>

## strawberry_splash.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate the strawberry splash effect in the foreground of the example render.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>320</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223808595-fe0ac611-8997-4dca-a28c-fb9e61ef86ae.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>1h00m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>27m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>4.1GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-strawberry.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265522208-8f52ac4e-7864-4551-a485-cc4c41437ca4.mp4">Example Render</a></p>
</sub></td>
</table>

## surface_tension_zero_gravity_splash.blend

<table>
<tr>
<td width="60%" valign="top">

This example .blend file will recreate the surface tension splash effect in the foreground of the example render.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>300</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223809169-fc754c4e-57a5-4bb9-a850-9d050b87ea1e.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>57m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>15m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>2.6GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/surface_tension_example-zerog_splash.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265522412-50a4ba4c-bcd9-486d-8afd-5dec5762b00f.mp4">Example Render</a></p>
</sub></td>
</table>

<!--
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
-->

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

<table>
<tr><th><sub>Resolution</sub></th><td><sub>160</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222817857-bac9488f-8258-471a-b341-58001f780297.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>41m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>15m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>1.8GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-point_rhino.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265522802-a78cb8f6-670c-46cc-8e00-dc673e8f201f.mp4">Example Render</a></p>
</sub></td>
</table>

## surface_force_mobius_strip.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, a surface force is used to attract fluid to flow along the side of a Möbius Strip, a one sided object with non-manifold geometry.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>120</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222818490-0b65e629-db79-476c-9113-fd7d6e7d8434.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>28m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>7m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>1.0GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-mobius_strip.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265522921-142a436b-6ca4-4053-a7d4-3c9abb5ce7b2.mp4">Example Render</a></p>
</sub></td>
</table>

## surface_force_fluid_adhesion.blend

<table>
<tr>
<td width="60%" valign="top">

Getting fluid to effectively stick to a moving object can be difficult in fluid simulation. In this example scene, an attractive surface force is used to aid in fluid adhesion against animated obstacle.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>140</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222820639-b835757d-e596-4f41-b037-65b8cb9875f6.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>23m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>8m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>0.65GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>


</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-fluid_adhesion.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523020-1047c0a7-3a0c-483b-aa55-c59b68fcb388.mp4">Example Render</a></p>
</sub></td>
</table>

## surface_force_curved_ocean.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, a surface force is used to align the direction of gravity to a curved triangle surface to create a warped section of an ocean.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>400</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222819361-5ff2b465-4a64-48fe-ab27-9cbe02cdf303.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>4h02m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>1h10m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>28.3GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-curved_ocean.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523119-e23ea18d-3e6b-45b1-a3a8-8abd8fed5a0c.mp4">Example Render</a></p>
</sub></td>
</table>

## volume_force_control_object.blend

<table>
<tr>
<td width="60%" valign="top">

[Fluid Control Objects](https://docs.blender.org/manual/en/2.79/physics/fluid/types/control.html) were a feature in the older Blender Elbeem simulator that could be used to create 3D fluid shapes. Since Blender 2.82+, this feature has been removed. Our FLIP Fluids volume force can be used to mimic and improve on the older control object feature. In this example scene, an animated volume force is used to mold the fluid into the shape of Blender's Suzanne Monkey model rising out of a pool of liquid.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>100</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222819851-3c91b831-12b5-4fe2-ab32-072dc4597b6b.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>28m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>8m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>1.8GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-control_object.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523213-078bdd62-fb9d-43d7-afd7-cebaf9b2dcd3.mp4">Example Render</a></p>
</sub></td>
</table>

## volume_force_animated_character.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, an animated character is used as a volume force to create a powerful fluid monster. This scene uses EEVEE for a quick render.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>450</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222820359-0f4ba93d-315c-4420-9a04-313997bf808e.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>10h20m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>3h20m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>50.8GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-animated_character.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523280-39aef5f2-cc82-47bb-b0a6-a1bb74a5a322.mp4">Example Render</a></p>
</sub></td>
</table>

## curve_guide_force_field.blend

<table>
<tr>
<td width="60%" valign="top">

In this example scene, a curve guided force field is used to direct fluid to flow along and spin around a Bézier Curve object.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>250</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222820773-32ce108a-b04a-424b-8ff1-626bb8d0a9b6.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>17m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>3m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>0.80GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-curve_guide.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523362-1cedff8f-e407-44fa-9ea2-fb697d86c575.mp4">Example Render</a></p>
</sub></td>
</table>

## stairstep_ocean.blend

<table>
<tr>
<td width="60%" valign="top">

Added by popular request!<br>

In this example scene, a pool of splashy fluid grows into the shape of a cornered stairstep before fluid balls drop in the direction of the step shaped normals. The fluid then shrinks back down into the original pool shape where a vortex is then created to remove the fluid.<br>

As a whole, this simulation setup is more complex than our other example scenes, containing many keyframes, moving parts, and multiple force fields, but when broken down into parts it is actually not all the complicated and just use the fundamentals displayed in our other force field scenes.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>418</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222820893-331812df-4fc4-4728-8a45-10315e6462c1.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>10h10m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>3h09m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>96.2GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-stairstep_ocean.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523588-05fae36c-f900-4013-982a-b92e884e5592.mp4">Example Render</a></p>
</sub></td>
</table>

## boat_race.blend

<table>
<tr>
<td width="60%" valign="top">

Added by popular request!<br>

In this example scene, a surface force is used to attract fluid and align to the curved race track geometry while two boats race around the track. The track model and racing animation are based on <a href="https://youtu.be/zUYjVAsIpwM">Derek Elliott's "Racing Cars in Blender 2.8!" tutorial</a>.<br>

Due to the high final resolution of 800, 32 GB of RAM is recommended to run this simulation.<br>

<table>
<tr><th><sub>Resolution</sub></th><td><sub>800</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222820977-54938949-70d9-44ed-b34d-ebcfc91a5493.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>11h21m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>5h23m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>29.4GBGB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-boat_race.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523662-c40683e5-d50f-4784-aac2-15d41f8b0f5d.mp4">Example Render</a></p>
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

<table>
<tr><th><sub>Resolution</sub></th><td><sub>420</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223811463-9fae4eb2-a93b-474e-a21c-aa6f1469cc9a.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>10h45m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>2h45m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>18.9GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/force_field_example-camera_tracked_steps.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523727-02e50f07-de82-4438-a035-f9714e542788.mp4">Example Render</a></p>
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
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523837-030665a9-b29d-4f3f-a5f2-ac1724ade497.mp4">Example Render</a></p>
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
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265523937-521058fe-7376-4e20-93eb-a5a0223e82cc.mp4">Example Render</a></p>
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
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265524023-7be86973-2128-45d4-8782-bc0e7fa0bb8d.mp4">Example Render</a></p>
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
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265524115-5f2eb201-7250-4a52-9b5c-7ce749aa1b69.mp4">Example Render</a></p>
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

<table>
<tr><th><sub>Resolution</sub></th><td><sub>250</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223813293-ccc0609d-c76c-40f0-ae3e-e37defa3468b.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>2h31m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>1h13m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>2.9GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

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

<table>
<tr><th><sub>Resolution</sub></th><th><sub>64</sub></th><th><sub>100</sub></th><th><sub>200</sub></th><th><sub>300</sub></th><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223819740-8cb290ba-a222-471a-9ecb-b9e7508b232d.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>8m</sub></td><td><sub>25m</sub></td><td><sub>4h42m</sub></td><td><sub>23h08</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>4m</sub></td><td><sub>8m</sub></td><td><sub>1h16m</sub></td><td><sub>6h18m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>0.7GB</sub></td><td><sub>1.7GB</sub></td><td><sub>7.3GB</sub></td><td><sub>16.9GB</sub></td></tr>
<tr><td colspan="6" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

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

<table>
<tr><th><sub>Resolution</sub></th><td><sub>300</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223814500-2d7f08de-d074-4025-87fd-0ab12994555a.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>6h56m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>1h46m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>17.0GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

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

<table>
<tr><th><sub>Resolution</sub></th><th><sub>150</sub></th><th><sub>250</sub></th><th><sub>350</sub></th><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223822861-69ed3626-9368-4d78-bf40-ea2a361ceec1.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>22m</sub></td><td><sub>3h01m</sub></td><td><sub>11h39m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>6m</sub></td><td><sub>50m</sub></td><td><sub>3h11m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>0.5GB</sub></td><td><sub>2.2GB</sub></td><td><sub>4.5GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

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

<table>
<tr><th><sub>Resolution</sub></th><td><sub>100</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223815940-09517ce1-8aab-4375-9adf-120a04dbaf73.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>43m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>13m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>45.9GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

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

<table>
<tr><th><sub>Resolution</sub></th><td><sub>100</sub></td><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/223818287-3a3c3185-c16d-483c-b1c0-41c687b97be8.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>34m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>10m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>5.0GB</sub></td></tr>
<tr><td colspan="5" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads</i></sub></sub></td></tr>
</table>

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
<tr><th><sub>Resolution</sub></th><th><sub>100</sub></th><th><sub>200</sub></th><th><sub>300</sub></th><th><sub>400</sub></th><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222821615-c2f8c4fe-f2e8-4562-a548-c9457d14ff47.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>8m</sub></td><td><sub>52m</sub></td><td><sub>3h59m</sub></td><td><sub>10h24m</sub></td></tr>
<tr><th><sub>Bake Time (Apple M2 8-core)</sub></th><td><sub>4m</sub></td><td><sub>38m</sub></td><td><sub>2h15m</sub></td><td><sub>8h39m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>5m</sub></td><td><sub>20m</sub></td><td><sub>1h10m</sub></td><td><sub>4h01m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>2.0 GB</sub></td><td><sub>6.3 GB</sub></td><td><sub>15.8 GB</sub></td><td><sub>26.6 GB</sub></td></tr>
<tr><td colspan="6" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads<br>Macbook Air M2 CPU: Base Freq 3.49GHz, 8-core, 8 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/test_case-cascading_water_feature.png">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265524273-71948f1a-9e5f-4cab-b54d-ea7ac55f81c0.mp4">Example Render (711 frames @ 60fps)</a></p>
</sub></td>
</table>

## fluid_in_an_invisible_box.blend

<table>
<tr>
<td width="60%" valign="top">
An invisible box tumbles over pillar supports while an inflow fills it with water. This simulation features fluid interaction with an animated rigid body obstacle and showcases the whitewater feature.<br><br>

<table>
<tr><th><sub>Resolution</sub></th><th><sub>100</sub></th><th><sub>200</sub></th><th><sub>300</sub></th><th><sub>400</sub></th><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222822290-eee7febd-0191-4ac2-a86a-2a7a55815d6d.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>9m</sub></td><td><sub>47m</sub></td><td><sub>3h02m</sub></td><td><sub>7h32m</sub></td></tr>
<tr><th><sub>Bake Time (Apple M2 8-core)</sub></th><td><sub>3m</sub></td><td><sub>17m</sub></td><td><sub>1h01m</sub></td><td><sub>2h48m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>5m</sub></td><td><sub>13m</sub></td><td><sub>44m</sub></td><td><sub>1h38m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>1.2 GB</sub></td><td><sub>5.5 GB</sub></td><td><sub>14.5 GB</sub></td><td><sub>31.4 GB</sub></td></tr>
<tr><td colspan="6" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads<br>Macbook Air M2 CPU: Base Freq 3.49GHz, 8-core, 8 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/test_case-fluid_in_an_invisible_box.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265524357-fc456a1f-cb43-4359-96fc-52328d3f42b2.mp4">Example Render (901 frames @ 60fps)</a></p>
</sub></td>
</table>

## viscous_net.blend

<table>
<tr>
<td width="60%" valign="top">
A sticky grid drapes over a set of floating orbs. The orbs drop to the ground and the viscous net suddenly turns inviscid. This simulation features high quality mesh generation and showcases high viscosity buckling effects.<br><br>

<table>
<tr><th><sub>Resolution</sub></th><th><sub>65</sub></th><th><sub>100</sub></th><th><sub>150</sub></th><th><sub>200</sub></th><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222822408-482fe38c-8813-426a-b9b8-7ab061772459.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>18m</sub></td><td><sub>48m</sub></td><td><sub>2h31m</sub></td><td><sub>5h44m</sub></td></tr>
<tr><th><sub>Bake Time (Apple M2 8-core)</sub></th><td><sub>8m</sub></td><td><sub>26m</sub></td><td><sub>1h37m</sub></td><td><sub>4h26m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>13m</sub></td><td><sub>27m</sub></td><td><sub>1h01m</sub></td><td><sub>2h32m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>5.4 GB</sub></td><td><sub>11.6 GB</sub></td><td><sub>25.2 GB</sub></td><td><sub>45.0 GB</sub></td></tr>
<tr><td colspan="6" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads<br>Macbook Air M2 CPU: Base Freq 3.49GHz, 8-core, 8 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/test_case-viscous_grid.jpg">
<p align="center"><a href="https://github-production-user-asset-6210df.s3.amazonaws.com/4285191/265524446-02547149-38b6-4c3d-ae17-aaed7063cef5.mp4">Example Render (901 frames @ 60fps)</a></p>
</sub></td>
</table>

## lighthouse.blend

<table>
<tr>
<td width="60%" valign="top">

A massive wave splashes against a lighthouse. This scene will stress test the simulator. At the highest resolution, over 48 million fluid particles and 12 million whitewater particles will be simulated.<br>

<table>
<tr><th><sub>Resolution</sub></th><th><sub>125</sub></th><th><sub>250</sub></th><th><sub>375</sub></th><th><sub>500</sub></th><td rowspan="4"><img src="https://user-images.githubusercontent.com/4285191/222822552-bc6a4f86-46f6-4f71-90b0-df83a0698d98.png"></td></tr>
<tr><th><sub>Bake Time (Intel i7-7700)</sub></th><td><sub>21m</sub></td><td><sub>2h29m</sub></td><td><sub>9h05m</sub></td><td><sub>27h02m</sub></td></tr>
<tr><th><sub>Bake Time (Apple M2 8-core)</sub></th><td><sub>11m</sub></td><td><sub>1h20m</sub></td><td><sub>4h47m</sub></td><td><sub>15h16m</sub></td></tr>
<tr><th><sub>Bake Time (Intel i9-13900K)</sub></th><td><sub>7m</sub></td><td><sub>42m</sub></td><td><sub>2h24m</sub></td><td><sub>7h31m</sub></td></tr>
<tr><th><sub>Estimated Cache Size</sub></th><td><sub>9.4 GB</sub></td><td><sub>42.3 GB</sub></td><td><sub>68.8 GB</sub></td><td><sub>104.3 GB</sub></td></tr>
<tr><td colspan="6" align="center"><sub><i>Intel Core i7-7700 CPU: Base Freq 3.60GHz, Max Freq 4.20GHz, 8 threads<br> Intel Core i9-13900K CPU: Base Freq 3.00GHz, Max Freq 5.80GHz, 32 threads<br>Macbook Air M2 CPU: Base Freq 3.49GHz, 8-core, 8 threads</i></sub></sub></td></tr>
</table>

</sub></td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/test_case-lighthouse.jpg">
<p align="center"><a href="https://youtu.be/5s7L3ruVaXk?t=10s">Example Render (501 frames @ 25fps)</a></p>
</sub></td>
</table>