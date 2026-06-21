# 🌌 NEON_PULSE // Pro Visualizer

![License](https://img.shields.io/badge/license-MIT-blue)
![Version](https://img.shields.io/badge/version-1.0.0-green)
![Engine](https://img.shields.io/badge/engine-WebAudio_3D-orange)

**NEON_PULSE** is a high-performance, web-based audio visualization engine. It captures real-time system audio and transforms it into immersive 2D and 3D visual experiences using the Web Audio API, Three.js, and HTML5 Canvas.

Whether you're looking to create reactive backgrounds for music production, live stream aesthetics, or just want to "see" your sound, NEON_PULSE provides a sleek, professional interface to do exactly that.

![Alt Text](screenshot.jpg)

---

## ✨ Features

### 🎨 Dynamic Visual Modes
Switch between four distinct rendering engines on the fly:
*   **Classic Frequency Bars:** A clean, high-fidelity bar graph showing frequency distribution.
*   **Circular Waveform:** A fluid, geometric ring that reacts to audio amplitudes.
*   **Particle System (3D):** A massive 3D cloud of particles reacting to volume pulses using Three.js.
*   **Hyper Tunnel (3D):** An immersive, wireframe torus knot tunnel that expands and rotates with the beat.

### 🎛️ Real-Time Controls
*   **Sensitivity:** Fine-tune how reactive the visuals are to your audio input.
*   **Smoothing:** Adjust the "inertia" of the animations for fluid vs. snappy movements.
*   **Themes :** Switch between four distinct color palettes:
    *   `Cyber Cyan` (Default)
    *   `Neon Pink`
    *   `Matrix Green`
    *   `Sunset Orange`

### 📊 Live Analytics
Monitor your audio data in real-time via the integrated dashboard:
*   **Frequency Tracking:** See the dominant frequency in Hz.
*   **Volume Meter:** Real-time percentage tracking of total amplitude.

---

## 🚀 Tech Stack

*   **Frontend:** HTML5, Tailwind CSS (Styling)
*   **Graphics:** Three.js (3D Rendering), Canvas API (2D Rendering)
*   **Audio:** Web Audio API (`AnalyserNode`)
*   **Deployment:** Single-file standalone application.

---

## 🛠️ Installation & Usage

Since this is a client-side web application, no complex build process is required.

1.  **Clone or Download** the repository.
2.  Open `AudioVisualiser.html` in any modern web browser (Chrome, Edge, Firefox).
3.  **Interaction:** Click anywhere on the screen to initialize the Audio Context.
4.  **Source Input:** 
    *   Click **"VISUALISE SYSTEM AUDIO"**.
    *   Select a tab or window from the browser prompt.
    *   **Important:** Ensure you check the **"Share audio"** checkbox in the browser popup to allow the visualizer to "hear" your system sounds.

---

## 🖥️ Configuration Guide

| Control | Range | Description |
| :--- | :--- | :--- |
| **Sensitivity** | 0.1 - 5.0 | Increase for louder, more dramatic movements. |
| **Smoothing** | 0.0 - 0.99 | Higher values create a "liquid" feel; lower values are instant. |
| **Visual Mode** | Select Dropdown | Toggles between 2D Canvas and Three.js WebGL contexts. |

---

## 🧠 Development Note

This project was developed using **vibe coding**—an iterative, high-level conceptual development approach where the developer guides the "vibe" and intent while the AI handles the heavy lifting of implementation.

> **Built with the help of:** Gemma 4 12B QAT model.

---

## 📄 License

Distributed under the MIT License. Read [LICENSE](LICENSE) here 
