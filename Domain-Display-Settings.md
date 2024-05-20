This page documents the domain settings for the **FLIP Fluid Display Settings** panel. These settings will control how the simulation is displayed in the viewport and rendered.

- [Parameters](#parameters)
  * [Simulation Visibility](#simulation-visibility)
  * [Surface Display and Render Settings](#surface-display-and-render-settings)
  * [Fluid Particle Display and Render Settings](#fluid-particle-display-and-render-settings)
    + [Fluid Particle Display Settings](#fluid-particle-display-settings)
  * [Whitewater Display and Render Settings](#whitewater-display-and-render-settings)
    + [Whitewater Particle Display Settings](#whitewater-particle-display-settings)

# Parameters

All parameters in this panel can be set before or after baking a simulation.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/c1c09b85-e1c7-4d6d-8695-a8e836d8ea1d)

## Simulation Visibility

![image](https://user-images.githubusercontent.com/4285191/189237330-005d3510-db0d-44dd-a24b-d99231c43d5e.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Show In Viewport</sub></b></td>
    <td align="left"  width="600px"><sub>If disabled, the addon will not load the simulation results into the viewport. Disable to speed up timeline playback when you are working on other areas of your scene.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Show In Render</sub></b></td>
    <td align="left"  width="600px"><sub>If disabled, the addon will not load the simulation results into the render. Disable to speed up render tests when the simulation does not need to be visible.</sub></td>
  </tr>
</table>

## Surface Display and Render Settings

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/f7f6c704-3674-4bb5-9da8-6486bb071e09)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Render Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to display the fluid surface mesh for rendering.<br>
<b>Final</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display final mesh quality results.<br>
<b>Preview</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display preview mesh quality results.<br>
<b>None</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display nothing</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viewport Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to display the fluid surface mesh in the viewport.<br>
<b>Final</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display final mesh quality results.<br>
<b>Preview</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display preview mesh quality results.<br>
<b>None</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display nothing</sub></td>
  </tr>
</table>

## Fluid Particle Display and Render Settings

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/2f3ccf2f-fd49-4ed7-b2f3-17e1463e28ce)

Fluid particle data can be large and slow to load into the frame. From this reason, the preview display is set as the default for the viewport. By setting a low display amount, the fluid can playback quickly - and sometimes much faster than the preview surface mesh.

**Tip:** For rendering you may want to set the Surface, Boundary, and Interior fluid particles to have the same display amounts. This prevents particles from flickering out between frames as they transition between particles types. In close-up shots, the flickering may be more noticeable compared to shots viewed from a distance.

<table>
  <tr>
    <td align="right" width="200"><b><sub>Render Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to display the fluid particles for rendering.<br>
<b>Final</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display final quality results.<br>
<b>Preview</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display preview quality results.<br>
<b>None</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display nothing</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viewport Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to display the fluid particles in the viewport.<br>
<b>Final</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display final quality results.<br>
<b>Preview</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display preview quality results.<br>
<b>None</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display nothing</sub></td>
  </tr>
</table>

<table>
<tr>
    <td align="right" width="200"><b><sub>Surface Display Amount (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of total surface fluid particles to display during render. Surface particles are near the fluid surface and border empty air, but are not near the domain boundary.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Boundary Display Amount (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of total boundary fluid particles to display during render. Boundary particles are located near the the domain boundary.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Interior Display Amount (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of total interior fluid particles to display during render. Interior particles are within the fluid and are particles that have not been classified as either surface or boundary particles.</sub></td>
  </tr>

<tr>
    <td align="right" width="200"><b><sub>Surface Display Amount (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of total surface fluid particles to display in the viewport. Surface particles are near the fluid surface and border empty air, but are not near the domain boundary.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Boundary Display Amount (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of total boundary fluid particles to display in the viewport. Boundary particles are located near the the domain boundary.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Interior Display Amount (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of total interior fluid particles to display in the viewport. Interior particles are within the fluid and are particles that have not been classified as either surface or boundary particles.</sub></td>
  </tr>
</table>

### Fluid Particle Display Settings

By default, fluid particles are rendered as a Point Cloud object that is generated in a Geometry Nodes modifier. This section contains settings to adjust the particle scale and motion blur settings.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/7adae4b3-ab3e-4763-a692-4cab84c35ebf)

For more settings, see the Geometry Node modifier on the _fluid\_particles_ object.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/918e5513-6d3b-4bd0-af25-50b84d1e9967)

**Custom Geometry Node Notes:** If you would like to customize the geometry node setup, we do not recommend directly editing the geometry nodes modifier created by the FLIP Fluids addon. Instead, a new geometry nodes modifier should be added to the bottom of the modifier stack.

**EEVEE Support Notes:** The EEVEE render engine does not current support rendering Point Cloud objects. For rendering particles in EEVEE, use the **Enable Particle Instancing** option to convert the whitewater meshes to instanced icospheres. However, rendering a large amount of particles in EEVEE can be very slow and use more resources compared to the Cycles render engine.

**Related Topic:** Setting up [[Motion Blur Rendering|Domain-Attributes-and-Data-Settings#motion-blur-rendering-automatic-setup]]

## Whitewater Display and Render Settings

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/6eec7987-3c08-479e-a6a7-0dd376b8e095)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Render Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to display the whitewater particles for rendering.<br>
<b>Final</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display final quality results.<br>
<b>Preview</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display preview quality results.<br>
<b>None</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display nothing</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viewport Display Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How to display the whitewater particles in the viewport.<br>
<b>Final</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display final quality results.<br>
<b>Preview</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display preview quality results.<br>
<b>None</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Display nothing</sub></td>
  </tr>
</table>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Foam Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of foam particles to display when the display mode is set to <b>Final</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of bubble particles to display when the display mode is set to <b>Final</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of spray particles to display when the display mode is set to <b>Final</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of dust particles to display when the display mode is set to <b>Final</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Foam Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of foam particles to display when the display mode is set to <b>Preview</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of bubble particles to display when the display mode is set to <b>Preview</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of spray particles to display when the display mode is set to <b>Preview</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of dust particles to display when the display mode is set to <b>Preview</b>.</sub></td>
  </tr>
</table>

### Whitewater Particle Display Settings

By default, whitewater particles are rendered as Point Cloud objects that are generated in a Geometry Nodes modifier. This section contains settings to adjust the particle scale and motion blur settings for each whitewater particle type.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/43996bb8-b8c1-4e38-83a4-36ce510a05bf)

For more settings, see the Geometry Node modifier on the _whitewater\_foam_, _whitewater\_bubble_, _whitewater\_spray_, _whitewater\_dust_ objects.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/7166f270-8eb5-4252-acad-87f36ccb2ee0)

**Custom Geometry Node Notes:** If you would like to customize the geometry node setup, we do not recommend directly editing the geometry nodes modifier created by the FLIP Fluids addon. Instead, a new geometry nodes modifier should be added to the bottom of the modifier stack.

**EEVEE Support Notes:** The EEVEE render engine does not current support rendering Point Cloud objects. For rendering particles in EEVEE, use the **Enable Particle Instancing** option to convert the whitewater meshes to instanced icospheres. However, rendering a large amount of particles in EEVEE can be very slow and use more resources compared to the Cycles render engine.

**Related Topics:** 

- Setting up [[Motion Blur Rendering|Domain-Attributes-and-Data-Settings#motion-blur-rendering-automatic-setup]]
- [[Whitewater Rendering Tips|Domain-Whitewater-Settings#whitewater-rendering-tips]]
