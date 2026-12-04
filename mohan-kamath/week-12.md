# Week 12 — USB Audio Output and Testing

**Name:**  Mohan Kamath
**Credit hours:**  2
**Date:**  12/4/26

---

## Goals  

I planned on sending audio to a computer through USB while keeping the onboard speaker working. I also intended to increase the output codec volume from 75 to 90.

## Methods  

I added USB audio output to the ESP32-S3 display firmware. The computer receives this as a stereo recording input called “TinyUSB UAC1.”

After hearing distortion, I added continuous conversion from the synth’s 44.1 kHz output to 48 kHz USB audio and changed how audio is buffered. I then rebuilt and uploaded the firmware with codec volume set to 90.

## Results  

Windows recognizes the instrument as a USB audio input. Recordings have crackling and don't sound that great.

I was able to set the codec volume to 90 and confirmed that the speaker's volume does increase.

---

## Reflection  

**What worked:**  Recordings showed successful audio transfer.


**What didn't:**  audio was distorted and didn't sound correct


**What I'd do differently:**  I'd test a simple and steady tone and inspect that recording before testing more complex sounds.


## Next week  

Two or three specific things, each with a date.  

- [ ]
- [ ]

## Meeting notes  

Anything from class worth keeping.  
