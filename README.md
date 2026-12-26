<div align="center">
  <img src="assets/logo-banner4.png" alt="Deluxe Media Converter" width="100%">
</div>

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Web Audio API](https://img.shields.io/badge/Web_Audio_API-22c55e?style=for-the-badge&logo=webaudioapi&logoColor=white)
![Status](https://img.shields.io/badge/Version-1.0.0-success?style=for-the-badge)

*A browser-based media conversion utility designed to handle audio, video and image files through a simple interface.*

***Deluxe Media Converter*** *provides file previews, format selection, conversion progress tracking and downloadable output, using built-in browser APIs without requiring a backend server.*

## Overview

*Deluxe Media Converter is a frontend media utility that simplifies basic media processing directly in the browser.*

*The application provides different processing modes for audio conversion, video-related operations and audio stream extraction. It also supports image format conversion through the HTML Canvas API.*

*The interface focuses on a minimal dark design with green accents and a straightforward file-processing workflow.*

## Features

- **Audio Processing:** Load and process supported audio files.
- **Video Processing Mode:** Provides format options for video-related operations, including GIF and audio stream formats.
- **Audio Extraction Mode:** Provides an interface for extracting audio streams from video files.
- **Image Conversion:** Convert supported images into different image formats.
- **Drag and Drop:** Upload media files by dragging them into the application.
- **File Preview:** Preview uploaded audio and video files.
- **File Information:** Displays the selected filename and file size.
- **Conversion Progress:** Shows processing progress and status.
- **Automatic Downloads:** Downloads the processed output with an automatically generated filename.
- **Multiple Format Options:** Provides different target format selections depending on the processing category.

## Supported Formats

| Category | Formats |
|:---|:---|
| Audio Input | MP3, WAV, OGG, AAC, FLAC |
| Audio Output Options | MP3, WAV, OGG, AAC, FLAC, WebM |
| Video Input | Browser-supported video formats |
| Video Output Options | MP4, WebM, GIF |
| Image Input | Browser-supported image formats |
| Image Output Options | PNG, JPEG, WebP, SVG |

**Note:** *Format availability in the interface does not guarantee that every conversion is implemented. See the limitations section for details.*

## Processing Modes

### 1. Audio Converter

*Allows users to select an audio file and choose a target audio format.*
*The application uses the Web Audio API to decode audio data and generate WAV output.*

### 2. Video / Clip Converter

*Provides a selection interface for video and image files, with target options including MP4, WebM, GIF and audio formats.*

### 3. Extract Audio Stream

*Provides an interface for selecting video files and choosing an audio output format.*

## Tech Stack

**Frontend**
- HTML5
- CSS3
- JavaScript

**Styling**
- Tailwind CSS
- Custom CSS
- Google Fonts

**Browser APIs**
- Web Audio API
- Canvas API
- File API
- Blob API
- URL API
- HTML Media Elements

## Project Structure

```text
Deluxe-Media-Converter/
│
├── index.html
│
└── static/
    ├── css/
    │   └── style.css
    │
    └── js/
        ├── main.js
        └── media-ops.js
```

## Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/your-username/deluxe-media-converter.git
```

### 2. Navigate to the Project Directory

```bash
cd deluxe-media-converter
```

### 3. Run the Application

Open `index.html` directly in your browser.

*Alternatively, use the VS Code Live Server extension.*

*No backend server or database is required.*

## How to Use

1. Open Deluxe Media Converter in your browser.
2. Select a processing mode.
3. Upload a media file or drag and drop it into the upload area.
4. Preview the selected file when supported.
5. Select the desired target format.
6. Click **Start Conversion**.
7. Monitor the processing status and progress bar.
8. Download the generated output.

## Implementation Highlights

| Function | Purpose |
|:---|:---|
| `bufferToWave()` | Converts decoded audio buffers into WAV format. |
| `convertImageFile()` | Converts images using the Canvas API. |
| `executeMediaConversion()` | Handles the main conversion workflow. |
| `populateTargetOptions()` | Dynamically populates target formats. |
| `switchMode()` | Changes the active processing mode. |
| `downloadBlob()` | Downloads generated media files. |

## License

This project is open source and available under the `MIT License`
