On this page you will find details about the example scenes included with the **FLIP Fluids** addon. You may download the example scenes from the **FLIP Fluids** Blender Market page after purchasing the addon. Some scenes include full render setups including textures. Minimal versions of the scenes without textures are also available for download.

### Blender 2.80 Support

The example scenes were created in Blender 2.79. You may experience problems when loading or running these scenes within Blender 2.80. Blender 2.80 is constantly changing and it is now known that some recent changes have caused some example scenes to no longer work. We will need to wait until Blender 2.80 is more stable until we can guarantee that these scenes will work within Blender 2.80.

# Test Case Examples

The following four example scenes were used during the beta to test performance and features on users' systems. These scenes were created during early development of the simulator and some became popular posts on the Reddit [/r/Simulated](https://reddit.com/r/Simulated/) subreddit.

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

# Surface Tension Examples

The following five scenes showcase the FLIP Fluids surface tension solver, first introduced in version 1.0.5 and in experimental builds.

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

# Miscellaneous Examples

## my_first_simulation.blend

<table>
<tr>
<td width="60%" valign="top">
The simple scene used in the [[Creating Your First FLIP Fluids Simulation|Creating-Your-First-FLIP-Fluids-Simulation]] guide. An inflow emits fluid towards an obstacle.
</td>
<td width="60%" valign="top">
<img src="http://rlguy.com/blender_flip_fluids/images/first_simulation_guide/simple_scene.jpg">
</sub></td>
</table>