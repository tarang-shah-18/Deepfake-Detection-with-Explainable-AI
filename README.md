# Authentix: Multi-Modal Deepfake Detector

Multi-modal deepfake detection web platform built during a 36-hour national-level hackathon to analyze **Images**, **Videos**, and **Audio** clips through a unified Flask interface (`GET /`, `POST /detect`).

## Features

- **Image Deepfake Detection (`predict_deepfake`):** Preprocesses uploaded images (`.png`, `.jpg`, `.jpeg`, `.webp`) with OpenCV Haar cascade face detection and classifies via a TensorFlow/Keras CNN (`model/deepfake_model.h5`).
- **Video Deepfake Detection (`predict_video_deepfake`):** Extracts and evaluates frame sequences from `.mp4`, `.avi`, `.mov`, and `.mkv` uploads (`model/deepfake_video_model.h5` with image-model fallback).
- **Audio Deepfake Detection (`predict_audio_deepfake`):** Extracts MFCC acoustic features using `librosa` and scores `.wav`, `.mp3`, `.ogg`, and `.flac` files with a custom CNN (`model/deepfake_audio_model.h5`; see [AUDIO_INTEGRATION_WALKTHROUGH.md](AUDIO_INTEGRATION_WALKTHROUGH.md)).

## Technology Stack

- **Backend:** Flask, Werkzeug (`100 MB` upload limit, filename sanitization, automatic temp cleanup)
- **Deep Learning & Audio/Vision:** TensorFlow / Keras, OpenCV (`cv2`), Librosa, SoundFile, NumPy
- **Frontend:** HTML5, CSS3, JavaScript (`templates/index.html`, `templates/result.html`)

## Repository Structure

```text
Deepfake-Detection-with-Explainable-AI/
├── app.py                           # Flask entry point (/ and /detect routes)
├── predict.py                       # Image, video, and audio model inference
├── preprocess.py                    # Face extraction, video framing, MFCC audio features
├── train_audio_model.py             # MFCC + CNN audio deepfake training script
├── verify_audio.py                  # Automated audio inference verification script
├── AUDIO_INTEGRATION_WALKTHROUGH.md # Audio integration walkthrough notes
├── model/                           # Saved .h5 model weights
├── dataset/ & dataset_video/        # Sample assets
├── templates/                       # Upload and result views
└── requirements.txt
```

## Getting Started

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Run the application:**
   ```bash
   python app.py
   ```
3. **Open the web UI:** Visit `http://127.0.0.1:5000` in your browser and upload an image, video, or audio file.