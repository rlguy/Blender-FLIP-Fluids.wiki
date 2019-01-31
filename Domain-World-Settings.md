This page documents the domain settings for the 'FLIP Fluid World' panel.

Parameters
---

All parameters in this panel must be set **before** baking for changes in the simulation to take effect.

### World Size

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable World Scaling</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the domain to be scaled to a real world size.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>World Size</sub></b></td>
    <td align="left"  width="600px"><sub>Scale the domain size to this value in meters. The longest side of the domain bounding box will be scaled to fit this value. This setting is only active if <b>Enable World Scaling</b> is enabled.</sub></td>
  </tr>
</table>

### Gravity

<table>
  <tr>
    <td align="right" width="200"><b><sub>Gravity Mode</sub></b></td>
    <td align="left"  width="600px"><sub>The value of gravity that will be used in this simulation.<br>
<b>Scene</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use the gravity vector defined in the <i>Blender > Properties > Scene</i> tab.<br>
<b>Custom</b><br>
&nbsp;&nbsp;&nbsp;&nbsp;Use a custom defined gravity vector.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Gravity</sub></b></td>
    <td align="left"  width="600px"><sub>Gravity vector value to use if <b>Gravity Mode</b> is set to <b>Custom</b>.</sub></td>
  </tr>
</table>

### Viscosity

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Viscosity</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the viscosity solver.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Viscosity</sub></b></td>
    <td align="left"  width="600px"><sub>The value of viscosity to use in this simulation. A higher viscosity value relates to a 'thicker' fluid.<br>
<b><i>TIP:</i></b> The visual 'thickness' of the fluid is dependant on the size of the simulation domain. For example, a viscosity value may appear 'thick' in a small domain size, but if the same value is used in a larger domain, the fluid may appear visually 'thin'.</sub></td>
  </tr>
</table>

### Sheeting Effects

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Sheeting Effects</sub></b></td>
    <td align="left"  width="600px"><sub>Enables sheeting/gap-filling feature. Fluid sheeting fills in gaps between particles to help preserve this fluid sheets and splashes.<br>
<b><i>TIP:</i></b> Fluid sheeting in combination with surface tension can help create beautiful splashing effects!</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Sheeting Strength</sub></b></td>
    <td align="left"  width="600px"><sub>The rate at which new sheeting particles are added. A higher value will add sheeting particles more often and fill in gaps more quickly.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Sheeting Thickness</sub></b></td>
    <td align="left"  width="600px"><sub>How thick to fill in gaps.<br>
<b><i>TIP:</i></b> Using a thickness that is too low may reduce how well the simulator is able to fill in gaps. Values less than <b>0.05</b> are not recommended.</sub></td>
  </tr>
</table>

### Boundary Friction

<table>
  <tr>
    <td align="right" width="200"><b><sub>Friction</sub></b></td>
    <td align="left"  width="600px"><sub>Amount of friction on the domain boundary walls.</sub></td>
  </tr>
</table>