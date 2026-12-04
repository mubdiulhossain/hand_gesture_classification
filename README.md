# Dynamic Hand Gesture Classification

A temporal deep learning pipeline, built end to end, for recognizing dynamic hand gestures (swipes, zoom, circle, and more) from camera-based hand tracking on desktop and mobile devices. The resulting model tells the company's hardware and application which gesture the user performed, which makes it possible to control the hardware with hand movements alone.

A core requirement was that the model understands the intention behind a gesture, not just the raw hand movement. Different users perform the same gesture differently: some move the whole hand, others mainly move their fingers. To generalize across these styles, a finger and motion aware temporal convolutional network (TCN) was designed.

> **Note:** This is a case study of a professional project. The source code, data, trained models, and detailed results are proprietary and are not included here. This repository describes the component and how it was built. Further details can be discussed on request.

<p align="center">
  <img src="assets/demo_preview.jpeg" alt="Gesture recognition preview" height="400">
</p>
<p align="center">
  <em>Example of hand tracking and gesture recognition in use.</em>
</p>

## Overview

Gesture-controlled applications often depend on single static poses or device-specific sensors. This project takes a different approach: track the hand as a sequence of landmarks over time and classify the *motion*, so a swipe, a zoom, or a circle is recognized as a complete command. These kind of custom data are not publicly available. That's why the data was engineered from scratch and collected for training.

The trained models were delivered to the company and integrated into its own application, where they form one part of the larger product.

---

## Pipeline architecture

```mermaid
flowchart LR
    A[Data collection] --> B[Curation and review]
    B --> C[Training]
    C --> D[Export]
    D --> E[Live testing]
    D --> F[Delivery to company app]
    E -.feedback.-> A
    E -.feedback.-> B
```

The pipeline has five stages. Problems found in later stages feed back into earlier ones, so the data improves along with the models.

---

## 1. Data collection

Hand movement data was collected with a guided collection tool: participants were prompted to perform each gesture, and several devices recorded the same attempt at the same time.

**Process**
1. A participant performs a prompted gesture in front of the cameras.
2. Each device tracks the hand and records timestamped 21-point hand landmarks, so every attempt is stored as a synchronized set of views, one per device.
3. Background activity with no gesture is recorded and archived separately, so the model also learns what *not* to react to.
4. Every attempt is then passed to human review (see stage 2).

**Dataset**
- **Devices:** 4 device types (desktop, two mobile phone platforms, and an embedded board)
- **Size:** about 17,900 reviewed device views
- **Classes:** 9 gesture commands plus a no-gesture class
- **Balance:** about 5,200 gesture views and about 12,700 negative views (no-gesture plus static hand poses, which are deliberately treated as negatives so the model focuses on motion)

## 2. Curation and review

- Recorded samples were reviewed by people, and corrections were applied before any sample was used for training.
- Integrity checks stop the pipeline if the data and its records disagree.
- Every dataset version stays tied to the records that produced it.

## 3. Training

- A **temporal neural network** (PyTorch) trained to classify hand motion over time.
- **Recognized gestures:** Dynamic: move up, move down, move left, move right, zoom in, zoom out, circle, follow lock, follow unlock. Static: Victory, Like, Ok, Fist, Call. Plus a no-gesture class. All classes are temporal 10 fps landmark data.
- Evaluated on participants the model never saw during training, so scores reflect real use rather than memorized individuals.
- Reproducible runs: each result can be traced back to its exact dataset and settings.

### Results

Performance on held-out participants:

- **Accuracy:** ~97%
- **Macro F1:** ~95%

## 4. Export

Models were exported to **ONNX** and **TFLite** (INT8) for mobile deployment, and checked to confirm the converted models behave like the original.

## 5. Live testing

Offline scores do not guarantee good real-world behavior, so testing tools were built to try the models under realistic conditions before delivery.

- Run on live device input and recorded sessions.
- Check for missed gestures, wrong commands, false triggers during background activity, and latency.

Findings from this stage feed back into data collection and curation.

---

## Challenges and solutions

- **Evaluation leakage.** Related recordings from the same performance can inflate scores if split apart, so splits keep them together.
- **Cross-device differences.** Different devices produce different tracking quality, so each device is checked separately.
- **Similar-looking gestures.** Some gestures were frequently confused, so training was adjusted to focus on those cases.
- **Offline versus live accuracy.** Good offline scores do not always hold up in continuous use, so live testing is kept as a separate stage.

---

## Tech stack

Python · PyTorch · ONNX Runtime · TFLite · MediaPipe · Flutter · Git
