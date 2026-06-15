# Seeing Sound: Real-Time Localization of Vehicle Horns in Mixed Reality

This repository contains the edge computing and Mixed Reality (MR) visualization components of the Seeing Sound system. The system captures real-time environmental audio via a 4-channel microphone array, uses a deep learning model to detect car horns and sirens, and applies the GCC-PHAT algorithm to calculate the direction and distance of the sound source. The final output is visualized in 3D through a PC-based spectrogram and a Meta Quest 3 headset.

## File Structure & Description
### 1. Backend & Edge Inference
* **`radar_mr_backend.py`**
  The core Python backend script. It handles real-time audio streams, calls the ONNX model for audio classification, uses the GCC-PHAT algorithm for distance and direction estimation, and broadcasts alert data to front-end devices in real-time via WebSockets (default port 8765).
* **`ressiren_final.onnx`**
  The exported pre-trained ResSiren deep learning model. It is optimized for real-time edge inference to efficiently identify sirens and car horns.

### 2. Frontend Visualization
* **`interface.html`**
  The real-time spectrogram interface. Developed with Three.js, it is used to monitor and visualize the frequency and intensity changes of captured audio on a PC.
* **`3D Visualization.html`**
  The MR HUD (Mixed Reality Heads-Up Display) interface designed for the Meta Quest 3. It receives alert data from the backend via WebSockets and dynamically renders 3D warning indicators within the user's field of view.

### 3. 3D Assets
* **`car.glb`** & **`police_car.glb`**
  The 3D model assets used for the MR visualization interface. When a horn or siren is detected, the corresponding 3D vehicle model is rendered at the calculated direction and distance, providing an intuitive visual warning.
