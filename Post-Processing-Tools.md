# Bind Fluid Particle UVW Attributes

## Table of Contents

- [Overview](#overview)
- [Before You Start](#before-you-start)
- [The Attribute List](#the-attribute-list)
- [List Controls](#list-controls)
- [Workflow](#workflow)
- [Status Reference](#status-reference)
- [Tips and Limitations](#tips-and-limitations)

## Overview

The **Bind Fluid Particle UVW Attributes** feature binds UVW texture coordinates to fluid particles at a specific frame. At that target frame (the **Bind Frame**), the coordinates are forced to align perfectly, which reconstructs a continuous, undistorted 3D texture across the particles.

Each entry in the list generates a UVW attribute on the fluid particles. You can read that attribute by name in a shader, in Geometry Nodes, or in the Spreadsheet Editor. Adding several entries with different Bind Frames lets you blend, transition, or reassemble textures at set frames in the simulation.

**Video Guide:** [FLIP Fluids Complete Guide | Mastering Attributes (timestamp 26:45)](https://youtu.be/p7QVGpBRLjY?&t=1605)

<img width="543" height="355" alt="image" src="https://github.com/user-attachments/assets/8897e7a1-416b-477a-8e21-c7ba52d23ce7" />

## Before You Start

This feature has three particle requirements, plus a baked simulation. The **Feature Requirements** checklist at the top of the panel shows a checkmark for each one that is satisfied.

<img width="1034" height="113" alt="image" src="https://github.com/user-attachments/assets/4de3b6f6-991f-4ad3-a5cc-14b4f946ed5a" />

| Requirement / Enable Operator | Operator Effect |
|---|---|
| Enable Fluid Particles | Enables the **Domain > Particles > Enable Fluid Particle Export** option to cache the fluid particles during simulation. |
| Enable Fluid Particle UVW Attribute | Enables the **Domain > Particles > Attributes > UVW** option to cache the fluid particle UVW attribute during simulation. |
| Enable Fluid Particle UID Attribute | Enables the **Domain > Particles > Attributes > UID** option and disables **Reuse UIDs** to cache the fluid particle UID attribute during simulation. |
| Bake Simulation Data | Bake the simulation after enabling the options above. |

## The Attribute List

The attribute list shows one row for each generated UVW attribute.

<img width="483" height="181" alt="image" src="https://github.com/user-attachments/assets/2f32fa99-3aec-48bc-8464-843611b9ce30" />

| Column | Description |
|---|---|
| **UVW Attribute Name** | The name of the generated fluid particle UVW attribute. Use this name to access the attribute in a shader, Geometry Nodes, or the Spreadsheet Editor. Double-click the name to rename it. |
| **Bind Frame** | The target frame on the timeline where the UVW coordinates are aligned. |
| **Status** | The current state of the generated attribute. Click **Reload Frame** or load a frame in the timeline to refresh the status. |

## List Controls

The buttons to the right of the list manage its entries.

<img width="495" height="149" alt="image" src="https://github.com/user-attachments/assets/9c992a61-f750-4c3f-bdb8-9018f943b201" />

| Button | Name | What it does |
|---|---|---|
| **+ / -** | Add or Delete Generated UVW Attribute | Adds or deletes a generate UVW attribute. |
| **▲ / ▼** | Move Item | Moves the selected item up or down in the list. |
| **▶ (on each row)** | Jump to Bind Frame | Jumps the timeline to the Bind Frame of that attribute. |

Below the list, the **Reload Frame** button reloads the current frame and updates every entry's status.

## Workflow

1. Enable the three particle options listed under [Before You Start](#before-you-start), then bake the simulation.
2. Open the **FLIP Fluids Sidebar > Post-Processing Tools** and expand **Bind Fluid Particle UVW Attributes**. Confirm that every item under **Feature Requirements** is checked.
3. Click **+** to add a new attribute.
4. Rename the attribute if desired and set its **Bind Frame**.
5. Click **Reload Frame**. The status should change from **Ready** to **Loaded**.
6. Use the attribute name in a shader, in Geometry Nodes, or in the Spreadsheet Editor to access the bound UVW coordinates.
7. Repeat steps 3 to 6 with different Bind Frames to blend or transition between textures.

## Status Reference

The colored dot beside each status indicates its severity: green for success, blue for pending, yellow for a warning, and a white X for an error.

<img width="469" height="259" alt="image" src="https://github.com/user-attachments/assets/7ad72778-0e3b-4df4-bee4-26896002c14d" />

| Status | Type | Meaning | What to do |
|---|---|---|---|
| **Ready** | Info | The Bind Frame is ready and will be loaded on the next frame load. | Click **Reload Frame** or change frames. |
| **Loaded** | Success | The Bind Frame loaded successfully. The UVW attribute can be accessed under its attribute name. | Nothing. Use the attribute. |
| **Not Cached** | Warning | The Bind Frame could not be loaded because the frame has not been cached within the simulation. It will load when the frame becomes available in the cache. | Bake or cache the simulation up to the Bind Frame. |
| **Zero Particles** | Warning | The Bind Frame contains no fluid particles, so no valid UVW data is available. | Choose a Bind Frame that contains particles. |
| **Missing UID** | Error | The UID attribute is missing for the frame. | Enable **Domain > Particles > UID** and rebake the simulation. |
| **Corrupt Cache** | Error | The Bind Frame could not be loaded because the cached frame contains corrupt data. | Rebake the simulation. |
| **Unknown Error** | Error | An unknown error was encountered. | Report the issue to the developers. |

## Tips and Limitations

- Status is not updated live. Click **Reload Frame** after changing settings or baking to see the current status.
- Use **Jump to Bind Frame** to quickly check how the particles look at the target frame of an attribute.
- The **Bind Frame** can be keyframed to match the timeline frame to hold/pause the UVW coordinates in place.
- Currently the generated attributes live on the fluid particles. A future version of the FF_GeometryNodes modifier is planned to include features to transfer particle attributes to the surface.
- Particles added after the bind frame (such as via an inflow) or removed before it (such as via an outflow) do not have a valid UVW attribute. Instead, they receive a default UVW value of **(0, 0, 0)**.