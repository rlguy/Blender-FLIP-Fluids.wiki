This page documents the domain settings for the 'FLIP Fluid Display Settings' panel.

Parameters
---

### Surface Display Settings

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
  <tr>
    <td align="right" width="200"><b><sub>Render Motion Blur</sub></b></td>
    <td align="left"  width="600px"><sub>Enable surface motion blur rendering in Cycles. Motion blur vector generation must be enabled before baking in order to render motion blur (see [[Surface Settings|Domain-Surface-Settings#parameters]]). Motion blur must also be enabled in the Cycles render properties.<br><b>Note:</b> the Cycles motion blur <i>Shutter</i> value must be less than or equal to 1.0 for surface motion blur to be rendered correctly. Rendering with motion blur enabled may drastically increase render times. Additional notes on motion blur support can be found <a href="https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Motion-Blur-Support">here</a>.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Motion Blur Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale of the motion blur vectors. Increasing this value will increase the amount of motion blur. Negative values will reverse the direction of motion blur.</sub></td>
  </tr>
</table>

### Whitewater Display Settings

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

#### Particle Display Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Display Settings Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How display settings will be applied to the whitewater particles.<br>
<b>Whitewater</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Adjust display settings for all whitewater particles.<br>
<b>Foam Bubble Spray</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Adjust display settings for foam, bubble, and spray particles separately.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of all whitewater particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Whitewater</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Foam Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of foam particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of bubble particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray Display % (Final)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of spray particles to display when the display mode is set to <b>Final</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of all whitewater particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Whitewater</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Foam Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of foam particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Bubble Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of bubble particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is  set to <b>Foam Bubble Spray</b>.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Spray Display % (Preview)</sub></b></td>
    <td align="left"  width="600px"><sub>The percentage of spray particles to display when the display mode is set to <b>Preview</b>. This setting is only active when <b>Display Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub></td>
  </tr>
</table>

#### Particle Object Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Object Settings Mode</sub></b></td>
    <td align="left"  width="600px"><sub>How particle object settings will be applied to the whitewater particles.<br>
<b>Whitewater</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Adjust particle object settings for all whitewater particles.<br>
<b>Foam Bubble Spray</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Adjust particle object settings for foam, bubble, and spray particles separately.</sub></td>
  </tr>
</table>

##### Whitewater Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Whitewater</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Show this object in place of whitewater particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Use Icosphere</sub></b></td>
    <td align="left"  width="600px"><sub>Show a simple icosphere object in place of whitewater particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the whitewater particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Render Only</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only show whitewater particle objects during render.</sub></td>
  </tr>
</table>

##### Foam Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Show this object in place of foam particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Use Icosphere</sub></b></td>
    <td align="left"  width="600px"><sub>Show a simple icosphere object in place of foam particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the foam particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Render Only</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only show foam particle objects during render.</sub></td>
  </tr>
</table>

##### Bubble Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Show this object in place of bubble particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Use Icosphere</sub></b></td>
    <td align="left"  width="600px"><sub>Show a simple icosphere object in place of bubble particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the bubble particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Render Only</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only show bubble particle objects during render.</sub></td>
  </tr>
</table>

##### Spray Object Settings

<sub>The following settings are only active when <b>Particle Object Settings Mode</b> is set to <b>Foam Bubble Spray</b>.</sub>

<table>
  <tr>
    <td align="right" width="200"><b><sub>Particle Object</sub></b></td>
    <td align="left"  width="600px"><sub>Show this object in place of spray particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Use Icosphere</sub></b></td>
    <td align="left"  width="600px"><sub>Show a simple icosphere object in place of spray particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Scale</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the spray particle object by this value.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Render Only</sub></b></td>
    <td align="left"  width="600px"><sub>If enabled, only show spray particle objects during render.</sub></td>
  </tr>
</table>