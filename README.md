<div align="center">

# ✏️ 3-D Pencil

**An interactive 3D pencil drawing experience on the web.**

[![Live Demo](https://img.shields.io/badge/🔴_Live_Demo-sourabhdhara.github.io%2F3--D--Pencil-blue?style=for-the-badge&logo=github)](https://sourabhdhara.github.io/3-D-Pencil/)

</div>

---

## 📖 About

Draw on a virtual sketchpad with a realistic 3D pencil that follows your cursor. This project brings together WebGL and 2D canvas drawing to create a seamless, interactive experience complete with dynamic shadows and smooth animations.

## ✨ Features

*   **🖱️ Interactive 3D Pencil:** A fully rendered 3D pencil model that tracks mouse movements and simulates drawing.
*   **🌑 Dynamic Shadows:** Realistic shadows that adjust based on the pencil's proximity to the "paper" and angle, enhancing the 3D illusion.
*   **🌊 Smooth Animations:** Powered by GSAP for fluid cursor tracking, drawing transitions, and introductory animations.
*   **📐 Vector Drawing:** Utilizes Paper.js to create clean, scalable vector paths on the sketchpad.

## 🛠️ Technologies Used

| Technology | Description |
| :--- | :--- |
| <img src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/javascript/javascript.png" width="20" height="20" alt="JavaScript" /> **JavaScript** | Core logic and interactions. |
| <img src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/html/html.png" width="20" height="20" alt="HTML" /> **HTML5 Canvas** | Foundation for the 3D WebGL context & 2D drawing context. |
| <img src="https://raw.githubusercontent.com/github/explore/80688e429a7d4ef2fca1e82350fe8e3517d3494d/topics/css/css.png" width="20" height="20" alt="CSS" /> **CSS3** | Basic styling for the layout. |
| 🧊 **[Three.js](https://threejs.org/)** | Loads, renders, and manipulates the 3D pencil model (`.obj` / `.mtl`). |
| 📄 **[Paper.js](http://paperjs.org/)** | Handles the 2D vector drawing logic and renders the SVG shadow. |
| 🟢 **[GSAP](https://greensock.com/gsap/)** | Tweens positions, rotations, and scales for smooth animations. |

## 📂 Project Structure

```text
📁 3-D-Pencil/
├── 📄 index.html  # Main entry point (Canvas elements & scripts)
├── 🎨 style.css   # Styling for background & layout
└── 📜 script.js   # Core Three.js, Paper.js, and GSAP logic
```

## 💻 Local Development

To run this project locally, you must serve the files using a local web server (to avoid CORS issues with loading the 3D models and SVG).

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/sourabhdhara/3-D-Pencil.git
    cd 3-D-Pencil
    ```

2.  **Start a local server:**
    *   Using Python:
        ```bash
        python -m http.server
        ```
    *   Using Node.js (`serve`):
        ```bash
        npx serve
        ```

3.  **Open your browser:** Navigate to `http://localhost:8000` (or the port specified by your server).

## 🤝 Credits

*   3D Model and SVG shadow assets are loaded remotely via S3.
