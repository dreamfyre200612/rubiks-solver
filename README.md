# Rubik's Cube Solver 🧊

A beautiful, interactive, 3D Rubik's Cube Solver built entirely with HTML, CSS, and vanilla JavaScript. 

![Preview](https://gitarnavgoel.github.io/rubiks-solver/preview-image-if-you-add-one.png) *(You can add a preview image here later!)*

You can access the live version of this solver here: **[Live Demo](https://gitarnavgoel.github.io/rubiks-solver/)**

## ✨ Features

- **📷 Smart Webcam Scanner:** Aim your physical Rubik's Cube at your webcam and it will automatically extract the colors using computer vision.
- **🪞 Auto-Mirror Correction:** The webcam feed is mirrored for comfortable aiming, and the math automatically corrects the colors behind the scenes so your scan is always flawless.
- **🎨 Interactive 2D Editor:** A fallback "Verify" screen lets you manually tweak any misread colors or enter your cube entirely by hand by painting a 2D net.
- **⚙️ Advanced Validation:** The engine detects physically impossible edges or corners and tells you exactly which colors are conflicting before you even try to solve.
- **🧠 Kociemba Algorithm:** Uses a lightning-fast Web Worker implementation of Kociemba's Two-Phase Algorithm to find the optimal solution (20 moves or less!).
- **🎮 3D Playback:** A premium Three.js 3D visualizer animates the exact moves you need to make on your real cube, complete with step-by-step playback controls and adjustable animation speed.

## 🚀 How to Run Locally

Because this project is built with vanilla web technologies, you don't need any complex build steps or Node modules!

1. Clone the repository:
   ```bash
   git clone https://github.com/gitarnavgoel/rubiks-solver.git
   ```
2. Navigate into the folder:
   ```bash
   cd rubiks-solver
   ```
3. Start a local HTTP server. For example, using Python:
   ```bash
   python -m http.server 8000
   ```
4. Open your browser and go to `http://localhost:8000`. 
   *(Note: The webcam scanner requires the site to be hosted on `localhost` or over `https://` due to browser security restrictions).*

## 🛠️ Technology Stack

- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **3D Graphics:** [Three.js](https://threejs.org/) (via CDN)
- **Solving Engine:** [cubejs](https://github.com/ldez/cubejs) (Kociemba Algorithm, via CDN)
- **Icons:** Boxicons

## 📄 License

This project is open-source and available for anyone to use, modify, and learn from!
