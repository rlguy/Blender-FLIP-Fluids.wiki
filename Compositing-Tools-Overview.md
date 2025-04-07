# Compositing Tools Overview

![image](https://github.com/user-attachments/assets/4385f397-944f-4d4f-a7a6-115090a36c46)

## Table of Contents

- [The User Interface](#the-user-interface)
  - [The Passes Section](#the-passes-section)
  - [The CameraScreen Section](#the-camerascreen-section)
    - [Functions](#functions)
  - [The Objects List and Operators](#the-objects-list-and-operators)
    - [Adding/Removing Objects](#addingremoving-objects)
    - [Adding/Removing Elements](#addingremoving-elements)
      - [FG Elements](#fg-elements)
      - [BG Elements](#bg-elements)
      - [REF Elements](#ref-elements)
      - [Ground Objects](#ground-objects)
      - [Import Images as Elements](#import-images-as-elements)
  - [The FADER Section](#the-fader-section)
    - [Enabling & Disabling Fading Methods](#enabling--disabling-fading-methods)
    - [Advanced Fader Settings](#advanced-fader-settings)
    - [Buttons and Sliders](#buttons-and-sliders)
  - [Comfort Section](#comfort-section)

## The User Interface
Once the initialization steps are completed, the full Compositing Tools interface becomes visible within the FLIP Fluids panel.
This interface is divided into several sections, each providing tools for specific stages of the compositing workflow:

![image](https://github.com/user-attachments/assets/0ba9b8e4-7e7a-42fa-8031-f4c780d3802c)

In the following sections, we will take a closer look at each part of the interface and explain its purpose and functionality.

## The Passes Section
The Compositing Tools are organized into multiple categories, each representing a specific part of the simulation or the scene. Here's a quick breakdown of what each term refers to:

![image](https://github.com/user-attachments/assets/cc7195c0-af97-4f45-bb6d-3cd08ee1ee69)

**Fluid Surface**  
Refers to the final surface mesh of the fluid simulation — essentially, the visible water surface. This is the main simulation result.

**Objects**  
These are scene objects that you manually add to the object list `(i)`. Once added, they are treated as separate elements during compositing and can be individually faded or isolated in passes.

**Elements**  
A special type of object added to the same object list `(i)`, but with a dedicated role in the compositing process.  
Elements can be used to define **foreground**, **background**, **reflection**, or **ground** objects. Their exact function is explained in more detail later in this documentation.

**Fluid Particles**  
This includes fluid particles (unmeshed simulation) that can be rendered separately from the fluid surface.

**Foam and Spray**  
These are grouped together and rendered as one pass. They generally appear **on or above the fluid surface**, making them visually distinct from other particles.

**Bubbles and Dust**  
Combined into a single pass, these particles usually exist **below or inside the fluid**, giving them a different visual role than foam or spray.

> 💡 In order to render individual passes, make sure the **Activate Passes Rendering** checkbox is enabled.  
> Not all passes are available by default — their visibility depends on which features are currently active in the FLIP Fluids Addon.
> ![image](https://github.com/user-attachments/assets/3cc423a9-837d-49ca-96c3-0d1c4c1dce7f)

- **Fluid Surface** is always available, as it is a core part of every simulation.
- **Objects** becomes available once objects have been added to the object list (i).
- **Elements** appears when one or more element objects are added to the same list (i).
- **Fluid Particles** requires that fluid particles are enabled in the simulation settings.  
  → [More about Fluid Particles](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Particle-Settings)
- **Foam and Spray**, as well as **Bubbles and Dust**, are only available when **Whitewater simulation** is enabled.  
  → [More about Whitewater Settings](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Domain-Whitewater-Settings)

## The CameraScreen Section
### Functions

This section is primarily focused on the **CameraScreen object**, which acts as a projection surface for your background footage.  
Additionally, it also covers the use of Blender's native **background image settings**.

![image](https://github.com/user-attachments/assets/4f776727-b2a2-446c-85d4-257adbaf3e3a)

- **Show CameraScreen**  
  Toggles the visibility of the CameraScreen object in the 3D viewport.

- **Show Alignment Grid**  
  Toggles an alignment grid overlay in the 3D viewport. This grid can be helpful for fine-tuning the positioning of objects relative to the footage.  
  More details on how to use this (i)

- **Show Background Image**  
  This checkbox controls Blender's native background image system. The image is automatically configured when importing footage via the CameraScreen setup (including the frame range).  

- **Background Opacity** *(Slider)*  
  Adjusts the opacity of Blender's native background image. This is helpful for blending or previewing the footage behind your simulation.

- **CameraScreen Button**  
  This button is the same one used during the initial setup to create the CameraScreen object.  
  It remains visible for reference but cannot be used to add another CameraScreen — only one is allowed per scene, since only one footage source can be used at a time.  
  However, this button has a special function in **Still Image Mode** (i), which will be covered later in this documentation.

- **Camera Distance Slider**  
  This slider adjusts the **distance between the CameraScreen object and the camera**.  
  Although the object moves closer or farther away, it is **automatically scaled** to always fit perfectly within the camera’s view frame.  
  This feature allows you to influence how the background footage appears **through transparent or refractive surfaces**, without altering its visual size on screen.

  **Distance = 50:**  
  ![image](https://github.com/user-attachments/assets/d68d29c2-1ddb-497d-8530-978a3663dee9)

  **Distance = 25:**  
  ![image](https://github.com/user-attachments/assets/6fcfb507-48e4-4166-9edf-bbf299572677)

  **Distance = 10:**  
  ![image](https://github.com/user-attachments/assets/7ca12163-33d3-4ade-aa22-0ef27e08c4b9)

- **Still Image Mode**  
  Toggles the Still Image Mode for 2.5D-Animations.
  A quick first video introduction can be seen in our Development Update Video:
  - [Compositing tools video overview (beginning 38:21)](https://youtu.be/GOuV0loiH2M?si=_mvqB-NRA-rfiJaS&t=2300)

- **View Transform**  
  This is a duplicate control of Blender's native **View Transform** setting, which affects how color data is interpreted and displayed during rendering.  
  The Compositing Tools automatically set this to **Standard** by default.  

  ![image](https://github.com/user-attachments/assets/0487f342-923a-4841-85ab-01a2b9731aa7) <b>

  > ⚠️ It is important that the user manually chooses the appropriate view transform for their workflow.  
  > Incorrect settings may lead to mismatched colors between the 3D elements and the background footage, especially when rendering passes for compositing.


## The Objects List and Operators

### Adding/Removing Objects

### Adding/Removing Elements

#### FG Elements

#### BG Elements

#### REF Elements

#### Ground Objects

#### Import Images as Elements

## The FADER Section

### Enabling & Disabling Fading Methods

### Advanced Fader Settings

### Buttons and Sliders

## Comfort Section
