# Capstone Project: Orbiting Space
## Capstone Project Proposal: 
> I am planning to create an orbit simulation with animated transforms. I hope to have at least five 3D shapes and an orbiting point light. With the possibility, of adding multiple textures and turning the cubes into spheres if I have enough time.

## Description:
> This project creates a space scene. At the center is the sun at the origin that is illuminated and acts as the single point of light for the scene. All eight planets (Mercury through Neptune), are orbiting the sun. Each planet is textured with an image of the planet's surface and lit by the sun, the side that faces the sun is illuminated while the side facing away is dark. All of the sphere share a UV sphere mesh, but each sphere is positioned and scale by different matrices. The planets have per-planet spin and tilt values to be more accurate to details of the planets.
>
> The viewer can orbit the camera around the scene, zoom, pause, and change the speed. 

## Course Techniques Used:
| Technique | Code that uses it |
| :--- | :--- |
| 3D Geometry & Depth | A generate UV sphere (32 stacks by 64 slices) with position, normal and UV per vertex, drawn with `gl.DEPTH_TEST` enabled. |
| Transformations & Camera | Column-major matrix helpers (`translation`, `scaling`, `rotationX`, `rotationY`, `perspective`, `multiply`, `chain`) from lab source code. Each body's model matrix is build as orbit position, then axial tilt, then spin, then scale. The camera is a perspective view that orbits the origin. |
| Lighting | Blinn-Phong in the fragment shader: ambient, diffuse, and specular terms, with distance attenuation from a point light located at the sun. The sun skips lighting through an `u_emissive` uniform. Using base code from Week 11: Lighting.  |
| Texturing | Per-body textures loaded from images, with sphere UVs, mipmaps (`LINEAR_MIPMAP_LINEAR`) and a white placeholder shown until each image loads. |
| Interaction | Mouse drag, mouse wheel, and keyboard controls (see Controls section) |
| Animation | A simulation clock using delta time (clamped to avoid jumps after a tab switch), so motion is frame-rate independent and supports pausing and speed changes. |

## Controls:
| Input | Action |
| :--- | :--- |
| Click & Drag | Orbit the camera around the sun |
| Mouse wheel | Zoom in and out |
| Space | Pause and resume |
| + / - | Speed time up and down |
| R | Reset the camera, speed and pause state |


## Improvements:
If I had more time I would... 
- Add Saturn's rings as a separate mesh
- Add a moon orbiting Earth through a nested transform
- Add in a starfield so the planets are not floating on a flat color
- Draw orbit paths so you can visibly track the planets
