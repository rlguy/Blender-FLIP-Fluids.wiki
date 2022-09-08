This page documents the domain settings for the **FLIP Fluid Display Settings** panel. These settings will control how the simulation is displayed in the viewport and rendered.

- [Parameters](#parameters)
  * [Simulation Visibility](#simulation-visibility)
  * [Surface Display Settings](#surface-display-settings)
  * [Whitewater Display Settings](#whitewater-display-settings)
    + [Particle Display Settings](#particle-display-settings)
    + [Particle Object Settings](#particle-object-settings)
      - [Whitewater Object Settings](#whitewater-object-settings)
      - [Foam Object Settings](#foam-object-settings)
      - [Bubble Object Settings](#bubble-object-settings)
      - [Spray Object Settings](#spray-object-settings)
      - [Dust Object Settings](#dust-object-settings)
  * [Render Tools](#render-tools)

# Parameters

All parameters in this panel can be set before or after baking a simulation.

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

![image](https://user-images.githubusercontent.com/4285191/189237442-68c3507f-51be-42ba-9a0d-8d82d7daac80.png)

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

## Render Tools

![image](https://user-images.githubusercontent.com/4285191/189237532-30a97d74-4f61-46dc-ae9a-be55a36eb368.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Stable Rendering</sub></b></td>
    <td align="left"  width="600px"><sub>When activated, this operator will automatically configure Blender settings to ensure stable rendering and prevent incorrect render results and crashes.<br>
<b>Blender 2.80</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Activation will automatically lock the Blender interface during render (<i>Blender > Render > Lock Interface</i>) and is highly recommended to prevent crashes. Note: due to severe bugs in Blender 2.80, stable rendering may not be possible. Blender version 2.81 or higher is recommended.<br>
<b>Blender 2.81 or higher</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Activation will automatically lock the Blender interface during render (<i>Blender > Render > Lock Interface</i>) and is highly recommended to prevent crashes.</sub></td>
  </tr>
</table>