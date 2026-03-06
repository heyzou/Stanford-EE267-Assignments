# EE267: Virtual Reality - Course Assignments

This repository contains my implementations for the **Stanford EE267: Virtual Reality** course assignments. The focus of this project is on the fundamental mathematics and graphics programming required to build a VR engine from scratch.

## 🚀 Key Features Implemented
* **Transformation Matrices**: Hand-coded 4x4 model, view, and projection matrices for 3D object manipulation.
* **Interactive Control**: Real-time model transformation (translation and rotation) using mouse events and modifier keys.
* **Stereo Rendering**: (今後実装する場合) Implementation of side-by-side stereo rendering for VR headsets.
* **Vertex Shaders**: Custom GLSL shaders for coordinate transformations.

## 🛠 Tech Stack
* **Language**: JavaScript (ES6+)
* **Library**: [Three.js](https://threejs.org/) (Used for rendering context and matrix math utilities)
* **Tools**: WebGL, HTML5, CSS3

## 📖 What I Learned
Through these assignments, I gained a deep understanding of:
1. **The Graphics Pipeline**: How vertices are transformed from object space to screen space.
2. **Matrix Mathematics**: The importance of multiplication order (e.g., $Translation \times Rotation$ vs $Rotation \times Translation$).
3. **User Interaction in 3D**: Mapping 2D mouse movements to 3D spatial transformations.

## 🎮 How to Run
1. Clone this repository.
2. Open `render.html` in a web browser (using a local server like VS Code Live Server is recommended).
3. **Controls**:
   - `Shift` + **Drag**: Translate in XY plane.
   - `Ctrl` (or `Cmd`) + **Drag**: Translate along Z-axis (In/Out).
   - **Drag (no keys)**: Rotate the model.

---
*Note: This project is part of my graduate studies in VR/AR/XR research.*
