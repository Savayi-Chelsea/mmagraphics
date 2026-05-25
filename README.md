# mmagraphics

**Live Demo:** https://savayi-chelsea.github.io/mmagraphics/

## Overview
This project is a vanilla web application demonstrating the core stages of the graphics pipeline using only HTML5 Canvas, CSS, and JavaScript. It simulates a 3D first-person flight through a neon hexagonal tunnel surrounded by a data particle field. 

The application utilizes perspective projection math to convert 3D world coordinates (X, Y, Z depth) into 2D screen coordinates, entirely bypassing external libraries like Three.js or WebGL.

## Objects Included
The scene exceeds the minimum requirement of 2 objects by rendering:
1. **Hexagonal Tunnel Rings:** Scaled dynamically based on simulated Z-depth to create walls.
2. **Data Particles:** Abstract coordinate points that move along the Z-axis toward the camera.

## The Graphics Pipeline Implementation

I've heavily commented the code to separate the logical operations into the traditional graphics pipeline:

### 1. Application Stage
This stage handles the state logic, physics, and world variables independent of rendering. 
* **Location in code:** The primary updates inside the `drawScene()` loop.
* **Function:** Decreases the Z-depth (`ring.z` and `p.z`) of all objects over time to simulate forward movement. Once an object passes the camera (`Z < 0`), its data is recycled and sent to the back of the tunnel.

### 2. Geometry Stage
This stage calculates transformations and perspective projections.
* **Location in code:** The scale and coordinate calculation sections before the context paths are drawn.
* **Function:** Converts abstract 3D world points into 2D screen coordinates using perspective math (`Scale = 1 / Depth`). This stage dictates that objects become larger and spread further apart as they approach the center of the camera.

### 3. Rasterization Stage
This stage converts the calculated vector shapes into visible pixels on the screen.
* **Location in code:** The Canvas API calls (`ctx.stroke()`, `ctx.fill()`).
* **Function:** Applies opacities based on depth (closer = brighter), adds neon glowing effects (`shadowBlur`), and draws the calculated lines and circles directly to the HTML5 Canvas buffer.

## Technologies Used
* **HTML5:** Layout and Canvas element.
* **CSS3:** Viewport scaling, strict margin resets to prevent scrolling, and custom UI overlays.
* **Vanilla JavaScript:** Pipeline logic, requestAnimationFrame loop, and Canvas 2D API.

## Setup & Execution
No build tools or installations are required. 
1. Clone this repository.
2. Open `index.html` directly in any modern web browser.
