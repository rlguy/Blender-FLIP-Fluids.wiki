What are the Compositing Tools?
The Compositing Tools are designed to simplify the process of combining simulated/rendered FLIP Fluids animations with real-world video footage.

![image](https://github.com/user-attachments/assets/4385f397-944f-4d4f-a7a6-115090a36c46)

The primary functionality revolves around advanced fading techniques, allowing the fluid and all particle types (such as foam, spray, and bubbles) to transition seamlessly into transparency.
This ensures a more realistic and professional visual integration of simulations into live-action scenes.

These tools work behind the scenes by setting up complex shader and geometry node networks. The provided operators automatically build these setups, so users don’t need to spend time constructing custom node groups manually.

Depending on your workflow, you can either:

Render the final composited result directly, including all fade and integration effects,
or

Split the effects into individual render passes, which can then be recombined and fine-tuned in a separate compositing step (e.g. using Blender’s Compositor or external tools).



A quick first video introduction can be seen in our Development Update Video:
- [Compositing tools video overview (beginning 14:37)](https://youtu.be/GOuV0loiH2M?t=877)



## Table of Contents

- [Requirements](#requirements)
- [Preperation](#preperation)
  - [1. Create a Domain Box](#1-create-a-domain-box)
  - [2. Run the Initialization Routine](#2-run-the-initialization-routine)
  - [3. Add a CameraScreen Object](#3-add-a-camerascreen-object)
  - [4. Load your Footage](#4-load-your-Footage)
    - [The CameraScreen Object](#the-camerascreen-object)
    - [CameraScreen Fading](#camerascreen-fading)
- [Overview](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Compositing-Tools-Overview#overview)
  - The Passes Area (available passes)
  - The CameraScreen Area
    - Functions (Desitance, Opacity, etc...)
    - Still Image Mode (quick introduction with links)
  - The Objects List and operators
    - Adding/Removing Objects
    - Adding/Removing Elements
       - FG Elements
       - BG Elements
       - REF Elements
       - Ground Objects
       - Import Images as Elements (Still Image Mode, quick introduction with links)
  - The FADER Area
    - Enabling/Disabling fading methods
    - Advanced Fader Settings
    - Buttons and Sliders
  - Comfort Area (Select Domain, etc...)
- Creating a first Compositing Scene
- Creating 2.5D Animations with the Still Image Mode


## Requirements
The Compositing Tools were introduced in **FLIP Fluids Addon version 1.8.3**.

Since these tools rely on specific Shader and Geometry Nodes that were added in recent Blender releases, **Blender 4.1 or higher** is required to use the tools correctly. Please ensure that both your FLIP Fluids Addon and Blender installation are up to date before using the Compositing Tools.

## Preperation
_**Important:**_ Always start with a fresh Blender scene in which no FLIP Fluids domain has been created (or deleted) before.
Leftover data in memory from previously existing domains can cause unexpected behavior and conflicts.

The Compositing Tools panel is located at the bottom of the Helper Addon Panel in Blender's Tool Sidebar:

![image](https://github.com/user-attachments/assets/18136166-ac79-407e-8038-8e67d656b3aa)

Before the full compositing interface becomes available, a guided initial setup routine must be completed.
In just a few clicks, this routine automatically applies important simulation and render settings in the background, including:

- Activating required FLIP Fluids simulation attributes
- Enabling internal features needed for compositing
- Adjusting render settings for proper transparency and integration

_You are free to modify the render settings afterward to suit your project._

Required Setup Steps (in order):

### 1. Create a Domain Box
Start by creating a FLIP Fluids domain in the scene using the regular domain creation method:

![image](https://github.com/user-attachments/assets/4a3e9cc5-605f-40a5-986b-05d1e6ef5ecd)

### 2. Run the Initialization Routine
This will execute the setup mentioned above – enabling attributes, activating features, and modifying render settings:

![image](https://github.com/user-attachments/assets/3a40b7f1-17dc-4ea9-8aa7-118d4e778539)

### 3. Add a CameraScreen Object
The CameraScreen is used to display and align your real-world footage in 3D space:

![image](https://github.com/user-attachments/assets/ee85105e-04ce-4d62-ad8f-094f48af6b48)

### 4. Load your Footage
After clicking Add CameraScreen, a file browser will open.
Here, you can load your footage – whether it's a single image, an image sequence, or a video file – to be used as background for blending your FLIP Fluids simulation with live-action content:

![image](https://github.com/user-attachments/assets/f5b20b92-0748-4a67-b7b1-e459f93f8ad4)

#### The CameraScreen Object

Once imported, the footage is stored in memory and becomes accessible to other compositing operations.
For this reason, the footage import is considered an essential part of the initialization process.

💡 This also means that the frame range and resolution in Blender have been automatically adjusted to match the imported footage.
The only thing you still need to verify manually is whether the FPS (frames per second) setting in Blender matches your footage.
(The addon currently cannot read this information automatically.)

Once the CameraScreen object has been created, it acts as a virtual screen within the 3D scene. When rendering is enabled in the viewport, your loaded footage will now appear on this surface:

![image](https://github.com/user-attachments/assets/23887bd2-50da-483b-9a99-f480b4198bfe)

#### CameraScreen Fading

Surrounding the CameraScreen, you will notice a visible border – this is a special Fading Object.

Fading Objects are used throughout the entire compositing setup. They give users a powerful way to control the fade behavior of objects or simulation elements directly in the 3D viewport, without needing to touch any settings inside complex node networks.
For the CameraScreen, this means that the edge fading of the footage can be easily adjusted interactively by scaling the border object:

![image](https://github.com/user-attachments/assets/5302a1a5-5538-4a8c-a3fb-1a30181134c5)

💡 Why is fading applied to the CameraScreen?
In some scenarios, the visible edges of the screen were reflected too prominently within the simulation (especially in reflections on the fluid surface).
Applying a subtle fade to the screen helps hide these edges and prevents this visual distraction – making the compositing look much cleaner.

The CameraScreen is automatically parented to the camera, ensuring it stays perfectly aligned during camera movement or animation:

![image](https://github.com/user-attachments/assets/a3accf7d-84bf-415e-8154-31787b99933a)

This setup is especially important when working with tracked footage, where real-world camera motion is matched in the 3D scene – a standard workflow in VFX production. No matter how the camera moves or rotates, the CameraScreen will follow precisely, keeping the footage correctly positioned behind the simulation.

## Overview
Once the initialization steps are completed, the full Compositing Tools interface becomes visible within the FLIP Fluids panel.
This interface is divided into several sections, each providing tools for specific stages of the compositing workflow:

![image](https://github.com/user-attachments/assets/0ba9b8e4-7e7a-42fa-8031-f4c780d3802c)

In the following sections, we will take a closer look at each part of the interface and explain its purpose and functionality.

