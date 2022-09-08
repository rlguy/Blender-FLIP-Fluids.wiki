This page lists the different types of FLIP Fluid objects that you will use to setup your simulation. Click on an object type to view detailed documentation of the object's parameters and tips for how to use the object.

Set a Blender object in your scene as a FLIP Fluid object by clicking the **FLIP Fluid** operator in the _Blender Properties_ editor under the _Physics_ tab and setting an object _Type_. 

![image](https://user-images.githubusercontent.com/4285191/189241776-d43d9836-9113-46c4-a60e-d39679cc21ec.png)

Need help getting started? Check out the **[[Creating Your First FLIP Fluids Simulation|Creating-Your-First-FLIP-Fluids-Simulation]]** guide!

# Object Types

<table>
  <tr>
    <td align="right" width="200"><b><sub><a href="Domain-Object-Settings">Domain Object</a></sub></b></td>
    <td align="left"  width="600px"><sub>This object will become the simulation domain boundary and will contain many parameters to control how the fluid is simulated, displayed, and rendered. The domain should be a cuboid shaped object and aligned to Blender's X/Y/Z axis'.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Fluid-Object-Settings">Fluid Object</a></sub></b></td>
    <td align="left"  width="600px"><sub>Fluid objects convert the mesh shape into liquid that is added to the simulation.</sub></td>
  </tr>  <tr>
    <td align="right" width="200"><b><sub><a href="Obstacle-Object-Settings">Obstacle Object</a></sub></b></td>
    <td align="left"  width="600px"><sub>Obstacle objects are solids that the fluid can interact with.</sub></td>
  </tr>  <tr>
    <td align="right" width="200"><b><sub><a href="Inflow-Object-Settings">Inflow Object</a></sub></b></td>
    <td align="left"  width="600px"><sub>Inflow objects are fluid sources that continuously emit liquid into the simulation.</sub></td>
  </tr>  <tr>
    <td align="right" width="200"><b><sub><a href="Outflow-Object-Settings">Outflow Object</a></sub></b></td>
    <td align="left"  width="600px"><sub>Outflow objects act as a drain that removes fluid that enter this object.</sub></td>
  </tr>
  <tr>
    <td align="right" width="200"><b><sub><a href="Force-Field-Object-Settings">Force Field Object</a></sub></b></td>
    <td align="left"  width="600px"><sub>Force Field objects generate forces to repel or attract fluid.</sub></td>
  </tr>
</table>