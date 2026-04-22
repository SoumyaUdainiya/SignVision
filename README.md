# Sign Vision 

**A Deep Learning-Based Real-Time Sign Language Recognition System**

---

##  Overview

Sign Vision is a real-time sign language recognition system that translates American Sign Language (ASL) gestures into text and speech using computer vision and deep learning.

The system combines **MediaPipe hand landmark extraction**, a **CNN-based classifier**, and **LSTM-style temporal smoothing** to achieve stable predictions in live webcam environments.

It also includes an **Air Pen module**, allowing users to write characters in the air using their finger, enabling a hybrid interaction system.

##  Dataset

Dataset is not included due to size.

Download here:
👉 https://drive.google.com/drive/folders/1GsRAkLixMaE8nJEBAAbDjG0R2PIQZ2_z?usp=sharing


##  Core Idea

The system is built as a multi-stage pipeline:

* **CNN (Convolutional Neural Network)** → Extracts spatial features
* **Temporal Buffer (LSTM-style)** → Stabilizes predictions across frames
* **Rule-based correction layer** → Fixes similar gesture confusion
* **Sentence builder + TTS** → Converts gestures into usable communication
* **Air Pen + OCR** → Enables finger-based handwriting input

---

## ⚙️ System Architecture

```
Webcam → MediaPipe → Landmark Extraction → Skeleton Image  
→ CNN Model → Temporal Buffer → Prediction  
→ Sentence Builder → Text-to-Speech  
→ (Optional) Air Pen → OCR → Text
```

---

##  Features

* Real-time ASL alphabet recognition (A–Z)
* Works using standard webcam (no extra hardware)
* CNN + LSTM-style temporal smoothing
* Majority voting + cooldown logic
* Air Pen: Finger-in-air handwriting recognition with OCR
* Rule-based correction (A/S/T, O/C, etc.)
* Sentence builder with auto-spacing
* Text-to-speech output
* Runs smoothly on consumer hardware

---

## Model Details

### CNN (Frame-Level Classifier)

* Input: 400×400 skeleton images
* Layers:

  * Conv2D → ReLU → MaxPool
  * Conv2D → ReLU → MaxPool
  * Dense → Dropout → Softmax
* Accuracy: ~85–90%

### Temporal Modeling (LSTM-Style)

Instead of a heavy LSTM, the system uses a lightweight sequence buffer:

* Stores last N predictions
* Applies majority voting
* Uses cooldown logic to prevent repetition

This mimics LSTM behavior while keeping real-time performance fast.

---

## ✍️Air Pen: Finger-in-Air Writing System

The Air Pen module allows users to draw characters in the air using their index finger.

### How it Works

* MediaPipe tracks finger movement
* Motion is converted into strokes on a virtual canvas
* A **fist gesture captures the drawing**
* OCR (Tesseract / EasyOCR) converts it into text

###  Capabilities

* Write alphabets and numbers in air
* Works alongside gesture recognition
* Helps correct misclassified signs
* Enables hybrid input system

---

##  Performance

* Accuracy: ~94-97%%
* FPS: 22–30
* Latency: ~70–100 ms
* Prediction stability improved by ~60–70%

---


### Setup

```
Sign-Vision/
│── dataset/
│── models/
│── utils/
│── main/
```

---

## 🛠️ Tech Stack

* Python
* OpenCV
* MediaPipe
* TensorFlow / Keras
* NumPy, Pandas
* pyttsx3 (Text-to-Speech)
* Tesseract / EasyOCR (OCR)

---

##  Installation

```bash
git clone https://github.com/your-username/Sign-Vision.git
cd Sign-Vision
pip install -r requirements.txt
```

---

##  Run the Project

```bash
python main/test.py
```

---

##  Challenges

* Similar gestures (A/S/T, O/C)
* Lighting and background sensitivity
* Landmark detection errors
* No dynamic gesture dataset (J, Z limited)

---

##  Future Work

* Dynamic gesture recognition using true LSTM/Transformers
* Mobile deployment (TensorFlow Lite)
* Multi-hand gesture support
* Full sentence-level ASL translation
* Improved grammar correction

---

## 📜 License

For academic and research purposes.
