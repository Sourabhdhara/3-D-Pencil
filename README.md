# 3-D Pencil

An interactive 3D pencil drawing experience on the web. Draw on a virtual sketchpad with a realistic 3D pencil that follows your cursor, complete with dynamic shadows and smooth animations.

## 🚀 Live Demo

Experience the 3-D Pencil live here: **[https://sourabhdhara.github.io/3-D-Pencil/](https://sourabhdhara.github.io/3-D-Pencil/)**

## ✨ Features

- **Interactive 3D Pencil:** A fully rendered 3D pencil model that tracks mouse movements and simulates drawing.
- **Dynamic Shadows:** Realistic shadows that adjust based on the pencil's proximity to the "paper" and angle, enhancing the 3D illusion.
- **Smooth Animations:** Powered by GSAP for fluid cursor tracking, drawing transitions, and introductory animations.
- **Vector Drawing:** Utilizes Paper.js to create clean, scalable vector paths on the sketchpad.

## 🛠️ Technologies Used

- **[Three.js](https://threejs.org/):** For loading, rendering, and manipulating the 3D pencil model (`.obj` and `.mtl`).
- **[Paper.js](http://paperjs.org/):** For handling the 2D vector drawing logic (the sketch itself) and rendering the dynamic SVG shadow.
- **[GSAP (GreenSock Animation Platform)](https://greensock.com/gsap/):** For tweening positions, rotations, and scales to create smooth animations.
- **HTML5 Canvas:** The foundation for both the 3D WebGL context and the 2D drawing context.
- **Vanilla JavaScript, HTML, & CSS**

## 📂 Project Structure

- `index.html`: The main entry point containing the canvas elements and script imports.
- `style.css`: Basic styling for the background, sketchpad, and fullscreen layout.
- `script.js`: The core logic, handling Three.js setup, Paper.js drawing tools, shadow calculations, and GSAP animations.

## 💻 Local Development

To run this project locally, you simply need to serve the files using a local web server (to avoid CORS issues with loading the 3D models and SVG).

1. Clone the repository.
2. Open the directory in your terminal.
3. Start a local server. For example, using Python:
   ```bash
   python -m http.server
   ```
4. Open your browser and navigate to `http://localhost:8000`.

## 🤝 Credits

- 3D Model and SVG shadow assets are loaded remotely via S3.
