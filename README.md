# COS452: Computer Graphics with WebGL2
*This repository includes files for all labs, following the course [textbook](https://cs.usm.maine.edu/~james.quinlan/cos452/book/)
 for COS452 - Computer Graphics with WebGL2. The textbook is written by James Quinlan at the University of Southern Maine. All of the below labs use starter code with specific instructions on what to alter or examine.*

 ---

### Week 1: Canvas & Clear Color
> [Week 1 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week1)
> 
> *This lab explores the WebGL2 drawing buffer, gl.clearColor, gl.clear, canvas resizing, and devicePixelRatio. In this lab, I made the canvas cycle through three different background colors automatically when the page loads, with one every second. Additionally, they are randomly chosen colors that are logged with the current RGB values to the console every time it changes.*

---

### Week 2: Draw a Point
> [Week 2 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week2)
>
> *This lab explores the two shaders (vertex and fragment), GLSL ES 3.00, clip space, gl_Position, gl_PointSize, compiling and linking a program, and gl.drawArrays. In this lab, I changed the fragment shader to a color of my choosing. Additionally, I changed the gl_PointSize to make the point larger and moved the point off-center using gl_Position.*
> >**Stretch Goal:** I drew a second point at a different location. I changed the last value in gl.drawArrays from 1 to 2, so it emits two vertices, and make sure the shader can tell apart the points.

---

### Week 3: Hello Triangle
> [Week 3 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week3)
>
> *This lab explores why hardcoding does not scale, vertex buffers (VBOs), gl.bufferData, attributes and in variables, gl.vertexAttriPointer, and drawing with gl.TRIANGLES. In this lab, I get the triangle rendering then make sure the triangle points down instead of up. Additionally, I recolored it and moved a single vertex outside of [-1,1] to observe what clipping does to the triangle.*

---

### Week 4: Attributes & Uniforms
> [Week 4 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week4)
>
> *This lab explores a second attribute (per-vertex color), out/in varyings and interpolation, a second vertex buffer, uniforms, getUniformLocation, and gl.uniform1f. In this lab, I make sure the rainbow triangle is rendering, then I altered the three corners each to a different color. Additionally, I move one of the vertices to see how the color blend moves when a point moves.*

---

### Week 5: Multiple Triangles & VBOs
>[Week 5 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week5)
>
> *This lab explores interleaving attributes in one buffer, stride and offset, drawing multiple triangles, and a first look at indexed drawing. In this lab, I use two triangles to form a square with a gradient, that shows where the rendered shapes line up due to the seams. Additionally, I add an additional triangle on top of the square.*

---

### Week 6: Transformation Matrices
> [Week 6 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week6)
>
> *This lab explores why a mat4, column-major storage, building translate/rotate/scale matrices, composing them (order matters), uniformMatrix4fv, and a first spin animation. In this lab, I translate, rotate, and scale it; examining how order of these processes change the actions.*

---

### Week 7: Camera Basics (MVP)
> [Week 7 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week7)
>
> *This lab explores coordinate systems, the model-view-projection (MVP) pipeline, a 2D camera (view matrix), orthographic projection, and fixing aspect-ration stretch. In this lab, I make the camera pan, zoom, and explore the negative values that the view matrix uses. Additionally, I added a second square into the view with its own model matrix but that shares the same projection and view.*

---

### Week 8: First 3D Object (Cube) & Depth Testing
> [Week 8 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week8)
>
> *This lab explores 3D positions, building a cube mesh, perspective projection, the depth buffer, gl.enable(gl.DEPTH_TEST), and clearing DEPTH_BUFFER_BIT. In this lab, I get the cube rendering and rotating, enable depth testing, and change the field of view for the perspective. Additonally, I recolored all six of the cubes' faces.*

---

### Week 9: Textures
> [Week 9 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week9)
>
> *This lab explores texture coordinates (UVs), loading an image, creating and configuring a texture, sampler2D and texture(), and wrap and filter modes. In this lab, I delve into using images using UNPACK_FLIP_Y_WEBGL. Additionally, I look at the difference with CLAMP_TO_EDGE vs. REPEAT and LINEAR vs. NEAREST.*

---

### Week 10: Lighting Basics
> [Week 10 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week10)
>
> *This lab explores surface normals, a directional light, Lambert (diffuse) shading, the dot product, transforming normals, and an ambient term. In this lab, I fill in the normals for the cubes' faces, change the direction of the light, alter the ambient floor so away faces are dim but not pure black, and make sure as the cube is rotating there are bright faces close by.*

---

### Week 11: Advanced Lighting
> [Week 11 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week11)
>
> *This lab explores specular highlights (Blinn-Phong), the half-vector and shininess, point lights with distance attenuation, spot lights, and combining multiple lights. In this lab, I change the light from directional light to point light and alter the shininess exponent.*

---

### Week 12: Animation & Interaction
> [Week 12 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week12)
>
> *This lab explores the animation loop, frame-rate-independent motion with delta time, keyboard input, mouse/pointer drag, and letting user input drive the scene. In this lab, I make sure the animation uses delta time and can be interacted with by the user on their keyboard.*

---

### Week 13: Blending & Transparency
> [Week 13 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week13)
>
> *This lab explores the alpha channel, gl.enable(gl.BLEND), the SRC_ALPHA / ONE_MINUS_SRC_ALPHA blend function, why draw order matters, and transparency with the depth buffer. In this lab, I observe how blending and overlapping translucent quads combine when the order it changed. Additionally, I turn the spinning 3D object partially transparent, by drawing opaque geometry first and then the transparent cube with gl.depthMask(false).*

---

### Week 14: Framebuffers & Render-to-Texture
> [Week 14 Lab](https://willag-e.github.io/cos452-wgalipeau-eldridge/week14)
>
> *This lab explores default framebuffer vs. a custom framebuffer, rendering into a texture, color depth attachments, two-pass rendering, and full-screen post-processing. In this lab, I make sure the spinning cube is rendered into a framebuffer texture instead of the canvas and the ability to toggle the appearance of the cube (grayscale or invert).*

---

### Capstone Project:
> [Capstone Project](https://willag-e.github.io/cos452-wgalipeau-eldridge/capstone)
>
> *This is an interactive 3D scene designed by me, using the skills introduced throughout the semester. Using techniques specifically related to: geometry and depth, transformation and a camera, lighting and texturing, and interaction/animation. This project pieces together solutions from earlier weeks starter code, with documentation in the code.*

