ASCII Art | The ASCII Eyes

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/OpenCV-Video%20Processing-green?logo=opencv&logoColor=white" alt="OpenCV"/>
  <img src="https://img.shields.io/badge/Pygame-Rendering-yellow" alt="Pygame"/>
</p><p align="center">
  <b>Turning pixels into characters, and frames into art.</b>
</p>---

Overview

ASCII Art is a Python-based visual experiment that transforms video frames into animated ASCII representations in real time.

Instead of displaying conventional pixels, the project reconstructs every frame using text characters based on pixel brightness. It also includes a colour-rendering version that preserves the original colours of the video.

The result is a moving visual composition created entirely from ASCII characters.

Features

- Real-time ASCII Rendering: Converts video frames into character-based visuals.
- Colour Rendering: Preserves the original colour information of each frame.
- Monochrome Rendering: Creates a classic white-on-black ASCII experience.
- Brightness Mapping: Uses pixel brightness to determine character density.
- Dynamic Frame Processing: Processes consecutive video frames to maintain animation.
- Aspect Ratio Adjustment: Calculates the output dimensions based on the source video's aspect ratio.

Preview

Explore the original video used in this project:

"View the ASCII Art Demo" (eye.mp4)

Project Structure

Ascii-Art/
│
├── eye.py          # Monochrome ASCII video renderer
├── colour_eye.py   # Colour ASCII video renderer
├── eye.mp4         # Source video
└── README.md       # Project documentation

Technologies Used

Technology| Purpose
Python| Core programming language
OpenCV| Video capture and image processing
Pygame| Window management and visual rendering
NumPy| Numerical computing dependency

Getting Started

1. Clone the Repository

git clone https://github.com/ganeshkaity/Ascii-Art.git

2. Navigate to the Project Directory

cd Ascii-Art

3. Install Dependencies

pip install opencv-python pygame numpy

4. Run the Project

Monochrome Version

python eye.py

Colour Version

python colour_eye.py

Make sure "eye.mp4" is located in the project directory before running either script.

How It Works

The rendering process follows a sequence of image-processing operations:

1. Video Capture: OpenCV reads the source video frame by frame.
2. Frame Resizing: Each frame is resized to the configured ASCII grid dimensions.
3. Grayscale Conversion: Pixel brightness is calculated for character selection.
4. Character Mapping: Brightness values are mapped to a predefined ASCII character set.
5. Colour Processing: In the colour version, the original RGB values are retained for rendering.
6. Rendering: Pygame displays the generated characters in their corresponding positions.
7. Animation: The process repeats for subsequent frames, creating an animated ASCII visual.

Character Mapping

The project uses the following character sequence:

ASCII_CHARS = " .:-=+*#%@"

Characters are selected according to pixel brightness, allowing different character densities to represent different visual intensities.

Controls

Key / Action| Function
"ESC"| Exit the application
Window Close| Close the rendering window

Configuration

You can experiment with the visual output by modifying the configuration values inside the Python scripts.

For example:

VIDEO_PATH = "eye.mp4"
COLS = 140
ASCII_CHARS = " .:-=+*#%@"

- "VIDEO_PATH": Specifies the source video.
- "COLS": Controls the horizontal ASCII resolution.
- "ASCII_CHARS": Defines the character set used for rendering.

Purpose

This project explores the intersection of programming and visual creativity.

It demonstrates how conventional video frames can be reconstructed through image processing, brightness mapping, character rendering, and real-time animation.

Sometimes, a picture doesn't need pixels. It just needs characters.

Author

Ganesh Kaity

- GitHub: "@ganeshkaity" (https://github.com/ganeshkaity)
- Project Repository: "Ascii-Art" (https://github.com/ganeshkaity/Ascii-Art)

---

<p align="center">
  <i>Every pixel has a character. Every frame has a story.</i>
</p>