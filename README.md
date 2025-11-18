# Haptic Hearing System
An IoT-Based Wearable That Converts Sound Into Touch for the Hearing Impaired

## 📘 Overview

The Haptic Hearing System is an IoT-based assistive wearable device designed for individuals with partial or profound hearing loss.
It captures environmental sounds in real time and converts them into unique vibration patterns, helping users feel important sounds such as horns, alarms, and human voices.

This system combines sound sensing, signal processing, IoT connectivity, and haptic feedback to create a safe and intuitive sensory substitution tool.

## 🌍 Why It Is an IoT Project

This device clearly follows the IoT architecture:

### 🔹 1. Input Layer - Sensors
- Stereo microphones detect environmental sounds with direction sensitivity.

### 🔹 2. Processing Layer – Microcontroller + DSP
- GR-PEACH board processes sound (FFT, filtering, classification).
- Arduino Uno controls motors and communicates with sensors.

### 🔹 3. Actuation Layer – Haptic Output
- ERM/LRA vibration motors on a wristband deliver tactile patterns.

### 🔹 4. Connectivity Layer – IoT Communication
- Bluetooth / Wi-Fi for:
  - App connection
  - Real-time alerts
  - Firmware updates
  - Pattern customization

### 🔹 5. User Interface Layer – Mobile App
- Adjust vibration intensity, sensitivity, and sound profiles.

## 🎯 Problem Statement

Over 430 million people globally suffer from disabling hearing loss (WHO, 2024).
Traditional hearing aids only amplify sound—they do not provide real-time environmental awareness to the profoundly deaf.

This results in:
- Higher safety risks
- Reduced independence
- Social isolation
- Difficulty navigating daily environments

A non-auditory communication method is needed to help the hearing impaired sense their surroundings.

## 💡 Proposed Solution

Design an IoT-based wearable haptic device that:
- Detects environmental sounds
- Identifies critical cues (horns, alarms, speech)
- Determines sound direction
- Converts sound into vibration patterns
- Alerts the user instantly

This allows individuals to feel the world they cannot hear.

## 🧠 How the System Works

1. **Sound Capture**
   - Microphones collect real-time environmental audio.

2. **Signal Processing**
   - Using FFT and feature extraction:
     - Noise is filtered
     - Important sound frequencies are extracted
     - Patterns are analyzed

3. **Sound Classification**
   - The system differentiates:
     - Car horns
     - Alarms
     - Sirens
     - Human speech
     - Background noise
   - (ML models can be added for accuracy.)

4. **Localization**
   - Detects the direction of the sound:
     - Left
     - Right
     - Front
     - Back

5. **Vibration Mapping**
   - Each sound maps to:
     - Intensity → loudness
     - Pattern → sound type
     - Location of vibration → direction

6. **Output to User**
   - Wristband vibration motors provide tactile feedback in real time.

## 🛠️ Technical Architecture

### Hardware Components
| Component | Purpose |
|-----------|---------|
| GR-PEACH Board | Audio processing (FFT, filtering) |
| Arduino Uno | Motor control and sensor communication |
| Stereo Microphones | Capture environmental audio |
| ERM / LRA Vibration Motors | Deliver tactile feedback |
| Bluetooth/Wi-Fi | IoT connectivity |
| Battery / USB | Power the system |

### Software Components
| Software / Tool | Use |
|-----------------|-----|
| Python / C++ | Implement audio processing algorithms |
| Arduino IDE | Microcontroller programming |
| TensorFlow / Scikit-Learn | Optional ML for sound classification |
| Mobile App (Android/iOS) | Device customization & monitoring |

## 🌍 Impact and Benefits

### ✔️ Social Impact
- Improves safety and situational awareness
- Enhances independence
- Supports communication and mobility

### ✔️ Economic Impact
- Affordable alternative to costly assistive devices
- Potential for healthcare startups & wearable tech innovation

### ✔️ Environmental Impact
- Low-power electronics
- Reusable wearable design
- Energy-efficient components

## 🎯 Target Users
- Individuals with hearing impairment
- Elderly experiencing hearing loss
- Workers in noisy or hazardous environments
- Caregivers and families

## 🧪 Prototype Summary

A wristband-based wearable with:
- Microphones
- Processing units
- Vibration motors
- IoT connectivity

Together, these components form a complete sensory substitution system.

## 📚 Research References
- Sensory Substitution Systems – Bach-y-Rita
- Haptic Communication Models – David Eagleman
- WHO Hearing Loss Reports (2024)
- US Patent 9,935,894 B2 – Sound-to-Vibration Devices

## 📎 Conclusion

The Haptic Hearing System offers an innovative IoT-based solution for hearing-impaired individuals by transforming sound into tactile feedback.
It bridges the gap between silence and awareness—improving safety, confidence, and independence.
