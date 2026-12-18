# Sign Language to Speech

### AI-Based Real-Time Sign Language Recognition and Speech Generation System

A Python-based desktop application that recognizes hand gestures through a webcam and converts them into English text and speech using Machine Learning and Computer Vision.

**Academic Project:** BCG586 Mini Project  
**Semester:** 5th Semester  
**Department:** Computer Science & Design  
**University:** VTU – 2022 Scheme

---

## About the Project

Sign Language to Speech is an offline Windows desktop application designed to help bridge the communication gap between people who use sign language and those who do not understand it.

The application uses a webcam to capture hand gestures, processes them using computer vision techniques, recognizes supported signs using a trained machine learning model, and converts the recognized gestures into readable English text and spoken output.

The system supports 29 isolated signs, including everyday expressions, essential communication gestures and numbers.

## Objectives

- Develop a real-time sign language recognition system.
- Detect and track hand movements using a webcam.
- Convert recognized gestures into English text.
- Generate speech from recognized text.
- Provide an accessible and user-friendly desktop interface.
- Enable offline operation without requiring an internet connection during normal usage.

## Features

- Real-time hand gesture recognition.
- Webcam-based hand tracking.
- Recognition of 29 supported signs.
- Continuous and single-sign recognition modes.
- Automatic conversion of gestures into English text.
- Text-to-speech functionality.
- Editable recognized messages.
- Offline speech generation.
- Sign guide with demonstrations and illustrations.
- Customizable camera, voice and speech settings.
- Optional model training with additional gesture samples.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.13 | Main programming language |
| TensorFlow / Keras | Machine learning classification |
| OpenCV | Webcam access and image processing |
| MediaPipe | Hand detection and landmark extraction |
| NumPy | Numerical operations |
| CustomTkinter | Desktop graphical interface |
| Windows SAPI | Text-to-speech generation |

## How It Works

The application follows these steps:

1. **Image Capture:** The webcam captures the user's hand gestures.
2. **Hand Detection:** MediaPipe detects the hand and extracts 21 landmarks per hand.
3. **Feature Extraction:** Hand landmarks and movement information are processed into numerical features.
4. **Gesture Recognition:** A trained TensorFlow/Keras classifier predicts the corresponding sign.
5. **Text Conversion:** The recognized sign is converted into English text.
6. **Speech Generation:** Windows SAPI converts the generated text into speech.

## Supported Gestures

The application recognizes 29 isolated signs.

| Category | Supported Signs |
|---|---|
| Everyday | Hello, Thank You, Yes, No, Finished, I Love You, Again |
| Essentials | Please, Help Me, Sorry, Goodbye, Water, Food / Eat, Okay |
| Gestures | Hi, Thumbs Up, Thumbs Down, Come Here, Stop |
| Numbers | 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 |

## Installation and Execution

### Prerequisites

- Windows 10/11
- Python 3.13 (64-bit) with Tcl/Tk
- Webcam
- Speakers or headphones
- Internet connection for initial dependency installation

### Step 1: Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/Sign-Language-to-Speech.git
cd Sign-Language-to-Speech
```

### Step 2: Install Dependencies

```powershell
powershell -ExecutionPolicy Bypass -File .\setup.ps1
```

If Python is not detected automatically, specify its executable path using the `-Python` argument.

### Step 3: Run the Application

Double-click `Sign Language.exe` or execute:

```powershell
.\run.cmd
```

### Step 4: Start Recognition

1. Open the Sign & Speak section.
2. Select Continuous mode.
3. Click Start Camera.
4. Perform a supported hand gesture.
5. Click Capture Sign.
6. View the recognized English text.
7. Click Speak to generate speech.

## System Requirements

| Component | Requirement |
|---|---|
| Operating System | Windows 10/11 |
| Python | 3.13 (64-bit) |
| Camera | Webcam |
| RAM | 4 GB minimum recommended |
| Storage | Depends on application and dependencies |

## Limitations

- Recognizes only the 29 supported isolated signs.
- Does not provide complete sign language sentence translation.
- Recognition accuracy can vary depending on lighting, hand positioning and movement.
- A working webcam is required.
- The application is currently designed for Windows.

## Team Members

| Name | USN |
|---|---|
| Ankith Gowda M C | 1MP24CG003 |
| Sushanth B S | 1MP24CG049 |
| Varun S Sugandhi | 1MP24CG057 |
| Yathin S | 1MP24CG063 |

**Project Guide:** Dr. Madhu Patil  
Professor and HOD, Department of Computer Science & Design, BGSCET.

## Credits and References

This project is based on the original Sign Language to Speech repository.

**Original Repository:**  
https://github.com/VarunSugandhi/Sign_Language

The original developer and contributors are acknowledged for their work.

Dataset and reference sources are documented in the original project repository.

---

**Academic Mini Project – 5th Semester**  
Department of Computer Science & Design  
BGSCET
