This page documents the domain settings for the 'FLIP Fluid Whitewater' panel.

Parameters
---

<table>
  <tr>
    <td align="right" width="200px"><b><sub>Enable Whitewater Simulation</sub></b></td>
    <td align="left"  width="600px"><sub>Enable the whitewater foam/bubble/spray particle solver</sub></td>
  </tr>
</table>

### Whitewater Particles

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
</table>

### Emitter Settings

<table>
  <tr>
    <td align="right" width="200"><b><sub>Enable Whitewater Emission</sub></b></td>
    <td align="left"  width="600px"><sub>Allow whitewater emitters to generate new foam/bubble/spray particles</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Emitter Generation Rate</sub></b></td>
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
    <td align="right" width="200"><b><sub>Min Curvature</sub></b></td>
    <td align="left"  width="600px"><sub>When the wavecrest curvature around an emitter is less than this value, the emitter will generate no whitewater particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Curvature</sub></b></td>
    <td align="left"  width="600px"><sub>When the wavecrest curvature around an emitter lies in the range of <b>Min Wavecrest Curvature</b> up to this value, proportionally increase the rate of generated whitewater particles up to the <b>Wavecrest Emission Rate.</b></sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Min Turbulence</sub></b></td>
    <td align="left"  width="600px"><sub>When the fluid turbulence around an emitter is less than this value, the emitter will generate no whitewater particles.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub>Max Turbulence</sub></b></td>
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
    <td align="right" width="200"><b><sub>Enable Emission Near Domain Boundary</sub></b></td>
    <td align="left"  width="600px"><sub>Enable whitewater emitters to generate particles at the edges of the domain bounding box.</sub></td>
  </tr>
</table>