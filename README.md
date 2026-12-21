# CS-330: Computational Graphics and Visualization

**Matthew Dickinson | Southern New Hampshire University**

## Project Overview

For my final project, I used C++ and OpenGL to recreate a desk scene from a reference photograph. The scene includes a desk lamp, an open notebook, a closed notebook, and a pencil cup.

## Portfolio Artifacts

- **7-1_Final_Project.zip:** Completed 3D scene and project source code.
- **Design Decisions Document:** Explanation of my modeling, lighting, texturing, camera navigation, and development decisions.

## Technical Skills

- C++ and OpenGL
- 3D modeling using geometric primitives
- Scaling, rotation, and translation
- Texture mapping and material properties
- Phong lighting
- Interactive camera navigation
- Perspective and orthographic projection
- Geometry optimization
- Reusable functions

## Camera Controls

| Control | Action |
|---|---|
| W / S | Move forward and backward |
| A / D | Move left and right |
| Q / E | Move up and down |
| Mouse | Change viewing direction |
| Scroll wheel | Adjust movement speed |
| P | Perspective projection |
| O | Orthographic projection |

## Course Reflection

### How do I approach designing software?

I started by studying the reference photograph and breaking each object down into shapes I could recreate with the available meshes. The desk lamp required the most planning because it consisted of several connected parts with different materials and dimensions.

One design skill I developed was balancing visual detail with performance. I originally used spherical joints for the lamp but replaced them with boxes to reduce the triangle count. I also removed several hidden cylinder caps that did not contribute to the visible scene.

I would apply this same approach to future software projects by breaking larger problems into smaller components and avoiding unnecessary complexity when a simpler solution produces the desired result.

### How do I approach developing programs?

I developed the scene in stages, starting with geometry and gradually adding textures, lighting, and camera controls. Rendering the scene regularly helped me identify problems that were not obvious from reading the code alone. For example, I noticed that the closed notebook was clipping into the lamp base and adjusted its position.

As I progressed through the milestones, I became more comfortable reusing meshes and transformation functions instead of creating separate geometry for every object. I also separated material definitions and lighting setup from the rendering code. This made it easier to make adjustments without affecting unrelated parts of the program.

The project reinforced the importance of testing throughout development and making smaller changes that are easier to troubleshoot.

### How can computer science help me in reaching my goals?

This course gave me experience with mathematical concepts I hadn't previously applied to software development. Working with coordinate systems, vectors, transformations, and projection helped me understand how mathematical calculations affect what users see on screen.

I can build on these skills in future computer science courses, particularly when working with more complex algorithms and interactive applications.

Professionally, I can apply the problem-solving, optimization, and debugging skills I developed to other areas of software development. Even when a project doesn't involve 3D graphics, understanding performance trade-offs, organizing reusable code, and testing changes throughout development remain valuable skills.
