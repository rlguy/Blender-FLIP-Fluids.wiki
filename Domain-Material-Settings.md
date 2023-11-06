This page documents the domain settings for the **FLIP Fluid Materials** panel.

- [Parameters](#parameters)
  * [Fluid Materials](#fluid-materials)
  * [Material Library](#material-library)

Parameters
---

### Fluid Materials

![image](https://github.com/rlguy/Blender-FLIP-Fluids/assets/4285191/d13c60a2-3351-47c7-89f2-00d06afd27a5)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Surface</sub></b></td>
    <td align="left"  width="600px"><sub>Material to use for the fluid surface mesh.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Fluid Particles</sub></b></td>
    <td align="left"  width="600px"><sub>Material to use for the fluid particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Foam</sub></b></td>
    <td align="left"  width="600px"><sub>Material to use for the whitewater foam particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Bubble</sub></b></td>
    <td align="left"  width="600px"><sub>Material to use for the whitewater bubble particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Spray</sub></b></td>
    <td align="left"  width="600px"><sub>Material to use for the whitewater spray particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Whitewater Dust</sub></b></td>
    <td align="left"  width="600px"><sub>Material to use for the whitewater dust particles.</sub></td>
  </tr>
</table>

_**Tip:** Materials can also be set by applying a material directly to the fluid surface or whitewater objects._

_**Tip:** A good material in general for whitewater particles is a white Diffuse shader. This shader is quick to compute in Cycles. Another good alternative to increase the brightness of whitewater particles is to use an emission shader._

**Note:** If the whitewater simulation meshes or fluid particle meshes have been converted to a Blender Point Cloud object type, the material set in the geometry node network will override the material set in both these settings and the material set on the objects. In this case, the material will need to be set in either the geometry node modifier or geometry node group. For more information, see the [[Attributes > Whitewater Point Clouds|Domain-Attributes-and-Data-Settings#whitewater-point-clouds]] documentation.

### Material Library

![image](https://user-images.githubusercontent.com/4285191/189236421-1de260cb-3772-430c-b570-ac1a58b2893d.png)

<table>
  <tr>
    <td align="right" width="200"><b><sub>Import</sub></b></td>
    <td align="left"  width="600px"><sub>Import the specified material from the material library into the scene. If <b><i>All Materials</i></b> is selected, then all materials in the material library will be imported into the scene. If a material has already been imported into the scene, it will not be re-imported.</sub></td>
  </tr>
<tr>
    <td align="right" width="200"><b><sub>Import Copy</sub></b></td>
    <td align="left"  width="600px"><sub>Import a copy of the specified material from the material library into the scene. If <b><i>All Materials</i></b> is selected, then all materials in the material library will be imported as a copy into the scene.</sub></td>
  </tr>
</table>
