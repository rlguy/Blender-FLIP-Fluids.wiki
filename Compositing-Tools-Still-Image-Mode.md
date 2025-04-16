# Still Image Mode
![image](https://github.com/user-attachments/assets/2549c795-0929-45a5-a186-27cb33ca1069) <br>


The **Still Image Mode** is a side feature that evolved naturally from the compositing tools. While originally built for fluid integration, we realized the same system could be used to quickly set up 2.5D animations using pre-made graphics.

In this mode, users can import their own images into the scene with just a few clicks. The imported elements are automatically projected through a dedicated projection camera (camera projection ready).

Despite the name, Still Image Mode doesn’t limit you to static images — it's named this way simply because it works from a fixed camera perspective, like working with a still frame. The setup is perfect for creating dimensional parallax effects or animated depth using layered 2D artwork.

A quick  introduction can be seen here: https://youtu.be/GOuV0loiH2M?si=hBJyqpY-JYRfzSDb&t=2299


## Table of Contents

- [Requirements](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Compositing-Tools#requirements)
- [Preparation](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Compositing-Tools#preparation)
- [The User Interface](https://github.com/rlguy/Blender-FLIP-Fluids/wiki/Compositing-Tools-Overview#the-user-interface)
- [Still Image Mode](#still-image-mode)
  - [Prepare Material](#prepare-material)
  - [Prepare The Scene](#prepare-the-scene)
  - [Import Images as Elements](#import-images-as-elements)

# Prepare Material
Before using Still Image Mode, it's important to properly prepare your image material. This typically involves:

- **Choosing a base image** — for example, a cinematic frame from a purchased collection (as seen in our Development Update video using assets from Big Films):
![image](https://github.com/user-attachments/assets/b5829833-fd88-47c4-b1d9-515a31fdb851) <br>

- **Creating a clean plate** by removing all foreground objects using photo editing software. This gives you a clear background layer:
![image](https://github.com/user-attachments/assets/8b500e8e-3f77-40aa-9c4e-3b44ad551bd9) <br>

- **Exporting** the removed **objects** as separate image files (PNG or similar) to be re-added later as compositing elements:
![image](https://github.com/user-attachments/assets/58ec4e85-69c6-4959-ab66-a54a655266aa) <br>

- **organize** everything in a folder: <br>
![image](https://github.com/user-attachments/assets/19dbfc1c-6b44-4e71-b815-34d90508e110) <br>

These layers can then be effortlessly imported and reassembled in Blender using Still Image Mode, allowing you to recreate the scene with depth and subtle 2.5D parallax animation.
<br>

# Prepare The Scene
Once your image files are prepared, the setup process is nearly identical to the standard compositing workflow:

- **Create a domain box** and run the initialization process.
- **Create a CameraScreen** object using the provided button.
- **Assign your original background-image** (not the clean plate).

![image](https://github.com/user-attachments/assets/ae25a5d0-a3d2-4f18-ae3e-2d6b7b369bd2) <br>

Before importing any elements, make sure to align the camera so the 3D floor matches the perspective of your image:

![image](https://github.com/user-attachments/assets/d0193424-b1d3-4cbe-ad5c-9fef8ba5ffa7) <br>

Once the alignment looks correct, simply enable the Still Image Mode by clicking the corresponding button. This will automatically duplicate the active camera and create a projector with the exact same position and rotation:

![image](https://github.com/user-attachments/assets/3faf344f-783c-4630-964a-3db1d82dd54d) <br>
![image](https://github.com/user-attachments/assets/fc0ef7c4-d526-4b43-92b9-8c78c11d522b) <br>

The projector handles all image projection, while the original camera can later be animated independently — ensuring stable and accurate camera projection across your 2.5D setup.
<br>

# Import Images as Elements
Once Still Image Mode is activated, the Import Images as Elements button becomes available. Click it to open a file dialog and select all previously prepared image files — including the clean plate and any cut-out elements, but not the original image, which is already used as the background.

After selecting your images, click Import Media. All selected files will be automatically added as individual elements to the object list, ready for layout and animation.
![image](https://github.com/user-attachments/assets/fe98fa4b-b27a-4b68-9c67-331058d4585b)<br>
![image](https://github.com/user-attachments/assets/685fc14f-c7f5-4a57-9e7c-44dca82eb8d0)<br>

A key feature of the import process is that each image becomes an object named after its original file name, making it easy to identify in the object list.

- You can click on any object in the list to select it in the 3D Viewport.
- Each object comes with a Fader, which is disabled by default — fading is usually not needed for still images, but can be enabled if desired.
- By default, all elements are imported as Foreground objects, meaning they do not receive shadows or emit light — they simply display their image.

If needed, you can change the element type (Foreground, Background, or Reflection) by clicking the type button next to each object in the list. The shading is automatically adjusted based on the selected type.

> 💡Ground elements are technically available, but rarely useful in this context. <br>


