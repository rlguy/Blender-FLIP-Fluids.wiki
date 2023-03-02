This page documents the domain settings for the **FLIP Fluid Whitewater** panel. All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

Video Guides: **[Part A: Mastering Foam](https://youtu.be/RLPPS_w8Bjo) | [Part B: Mastering Bubbles/Spray/Dust](https://youtu.be/ni5vUSQXmHI)**

- [Parameters](#parameters)
  * [Whitewater Particles](#whitewater-particles)
  * [Whitewater Emission Settings](#whitewater-emission-settings)
    + [Side effects that affect whitewater emission](#side-effects-that-affect-whitewater-emission)
  * [Whitewater Particle Settings](#whitewater-particle-settings)
    + [Foam](#foam)
    + [Bubble](#bubble)
    + [Spray](#spray)
    + [Dust](#dust)
    + [Particle Lifespan Settings](#particle-lifespan-settings)
    + [Particle Behavior at Domain Boundary](#particle-behavior-at-domain-boundary)
  * [Obstacle Settings](#obstacle-settings)
  * [Particle Display Settings](#particle-display-settings)
  * [Whitewater Geometry Attributes](#whitewater-geometry-attributes)
  * [Whitewater Rendering Tips](#whitewater-rendering-tips)

# Parameters

![image](https://user-images.githubusercontent.com/4285191/189227710-93a56055-47f0-43e1-87d6-2c6bcc504c5a.png)

<table>
  <tr>
    <td align="right" width="200px"><b><sub>Enable Whitewater Simulation</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the whitewater foam/bubble/spray particle solver</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Settings View Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to display the settings in the panel UI.<br>
<b>Basic</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display only the basic and most important whitewater settings. Most simulation scenarios will only need to adjust these parameters.<br>
<b>Advanced</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display all parameters for full customization of whitewater behaviour. Settings in this documentation will denote an advanced setting with an <sup>(A)</sup> symbol next to the parameter name.</sub></td>
  </tr>
<tr>
    <td align="right" width="200px"><b><sub>Highlight Advanced Settings</sub></b></td>
    <td align="left"  width="600px"><sub>Enabling this option will highlight advanced settings with a red color in the UI. This setting is only available if <b>Settings View Mode</b> is set to <b>Advanced</b>. Settings in this documentation will denote an advanced setting with an <sup>(A)</sup> symbol next to the parameter name.</sub></td>
  </tr>
</table>

## Whitewater Particles

![image](https://user-images.githubusercontent.com/4285191/189227909-46f02539-8905-421b-8847-d9541327a338.png)

<table>
  <tr>
    <td align="right" width="200px"><b><sub>Foam</sub></b></td>
    <td align="left"  width="600px"><sub>Enable solving for foam particles. Foam particles form a layer on the fluid surface and are advected with the fluid velocity. If disabled, any particles that enter the foam layer will be destroyed.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200px"><b><sub>Bubble</sub></b></td>
    <td align="left"  width="600px"><sub>Enable solving for bubble particles. Bubble particles below the foam layer are advected with the fluid velocity and float towards the foam layer against gravity. If disabled, any particles that move below the foam layer will be destroyed.<br> <i><b>TIP:</b> Bubble particles are a large contributor to the foam layer and disabling may severely limit the amount of generated foam</i></sub></td>
  </tr>
  <tr>
    <td align="right" width="200px"><b><sub>Spray</sub></b></td>
    <td align="left"  width="600px"><sub>Enable solving for spray particles. Spray particles above the foam layer are simulated ballistically with gravity. If disabled, any particles that move above the foam layer will be destroyed.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200px"><b><sub>Dust</sub></b></td>
    <td align="left"  width="600px"><sub>Enable solving for dust particles. Dust particles are generated near obstacle surfaces and are advected with the fluid velocity while sinking towards the ground. Unlike foam/bubble/spray particles that are part of a lifecycle, dust particles will remain dust particles for the entire simulation and do not transform into other particles.</sub></td>
  </tr>
</table>

## Whitewater Emission Settings

![image](https://user-images.githubusercontent.com/4285191/189227957-c563328a-0591-4d16-ab7b-43a2994b00f8.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Whitewater Emission</sub></b></td>
    <td align="left"  width="600px"><sub>Allow whitewater emitters to generate new foam/bubble/spray particles</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Emitter Generation Rate<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>Amount of whitewater emitters that the solver may generate. Emitters are generated within the fluid at wavecrests and in areas of high turbulence.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Wavecrest Emission Rate</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum number of whitewater particles that a wavecrest emitter may generate per simulation second.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Turbulence Emission Rate</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum number of whitewater particles that a turbulence emitter may generate per simulation second.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust Emission Rate</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum number of whitewater dust particles that a dust emitter may generate per simulation second.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Min Curvature<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>When the wavecrest curvature around an emitter is less than this value, the emitter will generate no whitewater particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Curvature<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>When the wavecrest curvature around an emitter lies in the range of <b>Min Wavecrest Curvature</b> up to this value, proportionally increase the rate of generated whitewater particles up to the <b>Wavecrest Emission Rate.</b></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Min Turbulence<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>When the fluid turbulence around an emitter is less than this value, the emitter will generate no whitewater particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Turbulence<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>When the fluid turbulence around an emitter lies in the range of <b>Min Turbulence</b> up to this value, proportionally increase the rate of generated whitewater particles up to the <b>Turbulence Emission Rate.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Min Energy Speed</sub></b></td>
    <td align="left"  width="600px"><sub>When the fluid speed around an emitter is less than this value, the emitter will generate no whitewater particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Energy Speed</sub></b></td>
    <td align="left"  width="600px"><sub>When the fluid speed around an emitter lies in the range of <b>Min Energy Speed</b> up to this value, proportionally increase the rate of generated whitewater particles up to the emitter's generation rate.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Particles</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum number of particles (in millions) that the whitewater solver is allowed to simulate. The solver will stop generating new whitewater particles to prevent exceeding this limit.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable Emission Near Domain Boundary<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>Enable whitewater emitters to generate particles at the edges of the domain bounding box.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Enable dust emission near domain floor</sub></b></td>
    <td align="left"  width="600px"><sub>Allow whitewater emitters to generate dust near the domain floor.</sub></td>
  </tr>
</table>

### Side effects that affect whitewater emission

There are other simulation settings and set ups that can cause side effects and affect the amount of whitewater generated. Specifically, settings that affect the frequency of physics calculations such as simulation resolution, frame rate, and speed/timescale can affect whitewater generation. It is possible that changes in settings that increase the frequency of simulation calculation can result in less whitewater being generated.

For more information on settings that affect simulation behaviour, see this topic: [[Scene Troubleshooting: Fluid behaviour changes when changing Frame Rate, Speed, or Substeps|Scene-Troubleshooting#fluid-behaviour-changes-when-changing-frame-rate-speed-or-substeps]].

**Explanation:** Whitewater generation works by scattering emitters throughout the fluid in areas where whitewater is likely to be generated, such as in areas of high turbulence or at wavecrests. Each emitter is calculated to emit particles at a certain rate in particles per second based on the emission rates, fluid speed, turbulence, and sharpness of wavecrests. The minimum number of particles that an emitter can generate during a single simulation substep is one particle. 

It is possible that a change in settings that results more frequent substeps can cause emitters no longer generating particles ([[What are substeps?|Domain-Advanced-Settings#what-are-substeps-and-how-do-the-min-max-and-cfl-parameters-relate-to-each-other]]). For example, if an emitter regularly generates 1 particle/substep at the current settings, a change that doubles the number of substeps will now generate 0.5 particles/substep which rounds down to 0, or no particles emitted.

**Solution:** If this is an issue, this may indicate that the current whitewater emission settings are not optimal for this set up. The solution is to increase the amount of whitewater generation either by increasing _Wavecrest/Turbulence Emission Rates_ or by Lowering the __Min/Max Energy Speed_ thresholds. For more information on these solutions, see this topic: [[Scene Troubleshooting: Simulation not generating enough whitewater|Scene-Troubleshooting#simulation-not-generating-enough-whitewater-foambubblespray]].

## Whitewater Particle Settings

### Foam

![image](https://user-images.githubusercontent.com/4285191/189228040-d1a4d85f-d393-4265-9083-5753c87512cc.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Advection Strength</sub></b></td>
    <td align="left"  width="600px"><sub>The strength of the advection force that carries the foam with the fluid velocity. High values cause tighter streaks of foam that closely follow the fluid motion. Lower values will cause more diffuse and spread-out foam.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Depth<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>The thickness of the foam layer.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Offset<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>The height offset of the foam layer in relation to the fluid surface. If set to a value of 1.0, the foam layer will rest entirely above the fluid surface. If set to a value of -1.0, the foam layer will rest entirely below the fluid surface.</sub></td>
  </tr>
</table>

### Bubble

![image](https://user-images.githubusercontent.com/4285191/189228074-2402ed6e-4f07-4dd2-9ef5-42c96c887052.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Drag Coefficient</sub></b></td>
    <td align="left"  width="600px"><sub>Controls how quickly bubble particles are dragged along with the fluid velocity.
 If set to 1.0, bubble particles will be immediately dragged into the flow direction of the fluid.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Buoyancy Coefficient</sub></b></td>
    <td align="left"  width="600px"><sub>Controls how quickly bubble particles float towards the fluid surface against gravity. If set to a negative value, bubbles will sink away from the fluid surface with gravity.</sub></td>
  </tr>
</table>

### Spray

![image](https://user-images.githubusercontent.com/4285191/189228100-b179fe1b-24af-4712-aed2-242181d1303c.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Drag Coefficient</sub></b></td>
    <td align="left"  width="600px"><sub>The amount of air resistance on a spray particle.</sub></td>
  </tr>
</table>

### Dust

![image](https://user-images.githubusercontent.com/4285191/189228131-030bc1ec-2159-4642-ac3e-e735404dca77.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Drag Coefficient</sub></b></td>
    <td align="left"  width="600px"><sub>Controls how quickly dust particles are dragged along with the fluid velocity.
 If set to 1.0, dust particles will be immediately dragged into the flow direction of the fluid.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Buoyancy Coefficient</sub></b></td>
    <td align="left"  width="600px"><sub>Controls how quickly dust particles sink towards the ground along with gravity. Decreasing this value will cause dust particles to sink more quickly. If set to a positive value, dust will float towards the fluid surface against gravity.</sub></td>
  </tr>
</table>

### Particle Lifespan Settings

![image](https://user-images.githubusercontent.com/4285191/189228160-d4fbfe5e-17c1-41c4-b55e-4c3aeb0676cc.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Min Lifespan</sub></b></td>
    <td align="left"  width="600px"><sub>Minimum whitewater particle lifespan in seconds.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Lifespan</sub></b></td>
    <td align="left"  width="600px"><sub>Maximum whitewater particle lifespan in seconds.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Lifespan Variance</sub></b></td>
    <td align="left"  width="600px"><sub>A random number of seconds in this range will be added or subtracted from the whitewater particle lifespan.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Foam Lifespan Modifier</sub></b></td>
    <td align="left"  width="600px"><sub>Multiply the lifespan of foam particles by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Lifespan Modifier</sub></b></td>
    <td align="left"  width="600px"><sub>Multiply the lifespan of bubble particles by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray Lifespan Modifier</sub></b></td>
    <td align="left"  width="600px"><sub>Multiply the lifespan of spray particles by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust Lifespan Modifier</sub></b></td>
    <td align="left"  width="600px"><sub>Multiply the lifespan of dust particles by this value.</sub></td>
  </tr>
</table>

### Particle Behavior at Domain Boundary

![image](https://user-images.githubusercontent.com/4285191/189228241-14b08fe7-347d-41e8-9880-1a87de7a4138.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Foam Boundary Behaviour<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>Specifies foam particle behaviour when hitting the domain boundary.<br>
<b>Collide</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Collide with boundary limits.<br>
<b>Ballistic</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Make foam particle follow ballistic trajectory when outside of boundary limits.<br>
<b>Kill</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Kill foam particles when outside of boundary limits.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Boundary Behaviour<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>Specifies bubble particle behaviour when hitting the domain boundary.<br>
<b>Collide</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Collide with boundary limits.<br>
<b>Ballistic</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Make bubble particle follow ballistic trajectory when outside of boundary limits.<br>
<b>Kill</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Kill bubble particles when outside of boundary limits.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray Boundary Behaviour<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>Specifies spray particle behaviour when hitting the domain boundary.<br>
<b>Collide</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Collide with boundary limits.<br>
<b>Ballistic</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Make spray particle follow ballistic trajectory when outside of boundary limits.<br>
<b>Kill</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Kill spray particles when outside of boundary limits.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Active Foam Behaviour Sides<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>Specify the sides of the domain where the <b>Foam Boundary Behaviour</b> is active. When a side is not active, <b>Collide</b> behaviour will be used. This setting only applies to <b>Ballistic</b> and <b>Kill</b> behaviours.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Active Bubble Behaviour Sides<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>Specify the sides of the domain where the <b>Bubble Boundary Behaviour</b> is active. When a side is not active, <b>Collide</b> behaviour will be used. This setting only applies to <b>Ballistic</b> and <b>Kill</b> behaviours.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Active Spray Behaviour Sides<sup> (A)</sup></sub></b></td>
    <td align="left"  width="600px"><sub>Specify the sides of the domain where the <b>Spray Boundary Behaviour</b> is active. When a side is not active, <b>Collide</b> behaviour will be used. This setting only applies to <b>Ballistic</b> and <b>Kill</b> behaviours.</sub></td>
  </tr>
</table>

## Obstacle Settings

This UI section lists the [[FLIP Fluid Obstacle|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Obstacle-Object-Settings]] objects present in the scene with their corresponding [[Whitewater Influence and Dust Emission Strength|https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Obstacle-Object-Settings#parameters]] parameters.

![image](https://user-images.githubusercontent.com/4285191/189228316-1e5ef90b-6ab1-40d8-9b7e-5d989100e5f9.png)

## Particle Display Settings

This section is a simplified copy of the whitewater particle display settings in the [[Domain > FLIP Fluid Display Settings panel|Domain-Display-Settings]].

Note: If you have converted the whitewater meshes to the Point Cloud object type, the geometry node settings will override these display settings. See this topic for more information: [[Domain Attributes > Whitewater Point Clouds|Domain-Attributes-and-Data-Settings#whitewater-point-clouds]].

![image](https://user-images.githubusercontent.com/4285191/189228915-8697f797-6377-476c-bd01-97a4e5f05c4a.png)

## Whitewater Geometry Attributes

This submenu contains options to enable exporting simulation attributes for the whitewater particles. After baking, these attributes can then be accessed in a shader, in a geometry node network, or in other areas of Blender. Refer to the [[Attributes and Data|Domain-Attributes-and-Data-Settings]] documentation for more information.

These features are currently affected by a bug in Blender and are hidden by default. Unhide this feature by enabling the _Developer Tools_ option in the addon preferences. See the [[Preferences > Developer Tools documentation|Preferences-Menu-Settings#developer-tools]] for more information on how to enable this feature, the features affected by this bug, and how to work around this issue.

![image](https://user-images.githubusercontent.com/4285191/189228981-9b91adb4-d545-4144-991d-9086750cd066.png)

## Whitewater Rendering Tips

Whitewater in the FLIP Fluids addon, Blender's fluid simulators, and many other simulation systems are simulated and rendered using particles, and are also often rendered as spheres. In your render, you may be seeing the individual spheres of the whitewater particles that are being simulated. The trick to getting good looking whitewater renders are a combination of high resolution (high detail simulation), simulating a large number of whitewater particles, and rendering the particles as very small spheres. Here are some tips:

- You will often want to simulate a large number of particles, generally in the range of 2 million to 6+ million particles. See this topic for how to generate more particles: [[Scene Troubleshooting: Simulation not generating enough whitewater|Scene-Troubleshooting#simulation-not-generating-enough-whitewater-foambubblespray]].
    - We often suggest simulating a higher resolution simulation, which generates more whitewater and improves detail of whitewater motion. For example, beach simulations are often in the range of 300 - 400 resolution (or even higher!)
    - We also suggest increasing the Wavecrest/Turbulence emission rates if your simulation is not generating enough whitewater. It is often good to set these both as the same value.
    - Tip: If you end up simulating too much whitewater, you can always reduce the amount of particles rendered by adjusting the display percentages in the [[FLIP Fluid Display Settings > Whitewater Diplay menu|Domain-Display-Settings#particle-display-settings]]
    - Tip: you can see how many whitewater particles are contained in each frame by viewing the [[FLIP Fluid Stats > Frame Info panel|Domain-Stats-Settings#frame-info]].
    - Point Clouds: Blender 3.1's new point cloud object type make rendering many points much more efficient in both render speed and memory usage compared to default particle instancing. Point clouds will allow you to render more particles than you ever could before. Point clouds also add support motion blur and attribute rendering, allowing for interesting effects. Refer to the [[point cloud, attributes, and motion blur example scenes|Example-Scene-Descriptions#attribute-and-motion-blur-examples]] for examples on how to use point clouds.
- For rendering, you will want to set the size of the particles so that they are quite small. Often small enough so that individual particle floating by themselves are barely visible in the render. This helps the particles blend into each other during rendering and helps hide the fact that they are just a large amount of separate spheres. This option can be found in the [[FLIP Fluid Display Settings > Particle Scale menu|Domain-Display-Settings#whitewater-object-settings]].
- The camera angle and distance can also play a very large role in rendering your effect. Whitewater is often best rendered at a distance, which makes the individual spheres less noticeable. 
- A very popular trick is to use post-processing software to quickly add motion blur to the rendered animation. Post-processed motion blur helps smooth the particle motion which has the effect of blending the particles into each other. Post-processed motion blur also helps with video compression as a bonus! Common software for post-processing motion blur are [Adobe After Effects](https://www.adobe.com/ca/products/aftereffects.html), [DaVinci Resolve](https://www.blackmagicdesign.com/ca/products/davinciresolve/), and [ReelSmart Motion Blur](https://revisionfx.com/products/rsmb/).
    - Related topic: [[FLIP Fluids Motion Blur Support|Motion-Blur-Support]]