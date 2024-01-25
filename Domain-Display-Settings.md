This page documents the domain settings for the **FLIP Fluid Display Settings** panel. These settings will control how the simulation is displayed in the viewport and rendered.

- [Parameters](#parameters)
  * [Simulation Visibility](#simulation-visibility)
  * [Surface Display Settings](#surface-display-settings)
  * [Fluid Particle Display Settings](#fluid-particle-display-settings)
    + [Fluid Particle Object Settings](#fluid-particle-object-settings)
  * [Whitewater Display Settings](#whitewater-display-settings)
    + [Particle Display Settings](#particle-display-settings)
    + [Particle Object Settings](#particle-object-settings)

# Parameters

All parameters in this panel can be set before or after baking a simulation.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/5bfac57e-5171-4de5-90ed-66ebdb838191)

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

## Surface Display Settings

![image](https://user-images.githubusercontent.com/4285191/189237348-f5b0b8fd-0b2d-4537-8c50-a803e67e86ed.png)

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

## Fluid Particle Display Settings

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/31338594-6c33-46d4-913b-273518a36d02)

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

### Fluid Particle Object Settings

By default, fluid particles are rendered as a Point Cloud object that is generated in a Geometry Nodes modifier. This section contains settings to adjust the particle scale and motion blur. For more settings and customization, see the Geometry Node modifier or node group on the _fluid\_particles_ object.

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/b966f682-ade3-422b-ba6c-9bede20daa29)

## Whitewater Display Settings

![image](https://user-images.githubusercontent.com/4285191/189237413-f2ccea36-8624-4c6c-8693-b3a7044040f9.png)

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

### Particle Display Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Display Settings Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How display settings will be applied to the whitewater particles.<br>
<b>Whitewater</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Adjust display settings for all whitewater particles.<br>
<b>Foam Bubble Spray Dust</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Adjust display settings for foam, bubble, spray, and dust particles separately.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of all whitewater particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Whitewater</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Foam Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of foam particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray Dust</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of bubble particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray Dust</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of spray particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray Dust</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of dust particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray Dust</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of all whitewater particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Whitewater</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Foam Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of foam particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray Dust</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of bubble particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is  set to <b>Foam Bubble Spray Dust</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of spray particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray Dust</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Dust Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of dust particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray Dust</b>.</sub></td>
  </tr>
</table>

### Particle Object Settings

![image](https://user-images.githubusercontent.com/4285191/189237480-640a4064-5744-4cdb-bf72-8b6c5f5b78d9.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Object Settings Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How particle object settings will be applied to the whitewater particles.<br>
<b>Whitewater</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Adjust particle object settings for all whitewater particles.<br>
<b>Foam Bubble Spray</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Adjust particle object settings for foam, bubble, spray, and dust particles separately.</sub></td>
  </tr>
</table>

**Note:** If you have converted the whitewater meshes to the Point Cloud object type, the geometry node settings will override these particle object settings. See this topic for more information: [Domain Attributes > Whitewater Point Clouds](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Attributes-and-Data-Settings#whitewater-point-clouds).

#### Whitewater Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Whitewater</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Type of whitewater particle geometry to display during render.<br>
<b>Icosphere</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 20-sided icosphere.<br>
<b>Cube</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 6-sided cube.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a custom object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Particle Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the whitewater particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Hide particles in viewport</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only display whitewater particle objects during render. Hiding particles in the viewport will improve viewport performance.</sub></td>
  </tr>
</table>



#### Foam Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Foam Bubble Spray Dust</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Foam Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Type of whitewater particle geometry to display during render.<br>
<b>Icosphere</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 20-sided icosphere.<br>
<b>Cube</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 6-sided cube.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a custom object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the foam particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Hide particles in viewport</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only display whitewater particle objects during render. Hiding particles in the viewport will improve viewport performance.</sub></td>
  </tr>
</table>

#### Bubble Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Type of whitewater particle geometry to display during render.<br>
<b>Icosphere</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 20-sided icosphere.<br>
<b>Cube</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 6-sided cube.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a custom object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the bubble particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Hide particles in viewport</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only display whitewater particle objects during render. Hiding particles in the viewport will improve viewport performance.</sub></td>
  </tr>
</table>

#### Spray Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Spray Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Type of whitewater particle geometry to display during render.<br>
<b>Icosphere</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 20-sided icosphere.<br>
<b>Cube</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 6-sided cube.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a custom object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the spray particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Hide particles in viewport</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only display whitewater particle objects during render. Hiding particles in the viewport will improve viewport performance.</sub></td>
  </tr>
</table>

#### Dust Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Dust Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Type of whitewater particle geometry to display during render.<br>
<b>Icosphere</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 20-sided icosphere.<br>
<b>Cube</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a 6-sided cube.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Render whitewater particles as a custom object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the dust particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Hide particles in viewport</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only display whitewater particle objects during render. Hiding particles in the viewport will improve viewport performance.</sub></td>
  </tr>
</table>