# CV HDR Fusion Studio

![OpenCV](https://img.shields.io/badge/OpenCV-4.8%2B-5C3EE8?logo=opencv&logoColor=white)
![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-00C853?logo=github)](https://tanayprobo.github.io/cv-hdr-fusion-studio/)

> **Exposure-bracketed Mertens HDR fusion simulator with local contrast tone mapping.**

Category: **Computational Photography & Geometry**

## Features

- Synthesizes under-, mid-, and over-exposed brackets from a single frame
- Fuses them cleanly using cv2.createMergeMertens()
- Split-screen comparison against raw input


## Live Web Deployment

Run directly in your browser (webcam, image upload, or built-in animated demo — zero install):

👉 **https://tanayprobo.github.io/cv-hdr-fusion-studio/**

## Installation

```bash
git clone https://github.com/tanayProbo/cv-hdr-fusion-studio.git
cd cv-hdr-fusion-studio
pip install -r requirements.txt
```

## Usage

Run with live webcam:

```bash
python main.py
```

Run with an image or video file:

```bash
python main.py --input path/to/video_or_image
```

Run in built-in synthetic demo mode (no webcam required):

```bash
python main.py --demo --save-frame output.png --max-frames 30
```

## Controls

- `m`: Toggle split-screen / full HDR
- `q` or `Esc`: Quit
- `s`: Save a snapshot PNG

## Tech Stack

- Python 3
- OpenCV (`cv2`)
- NumPy

## License

MIT © 2026 [tanayProbo](https://github.com/tanayProbo)
