# Week 10 — Scripting and Circuitry



**Name: Talal Masood**
**Credit hours: 2**
**Date: 11.13.26**

---

## Goals

- Programming a proper script for each of the ESP32s such that they may communicate with each other, send sensor values, train the ML model, and output to the MAX patch via Serial protocols.

## Methods

- I used a mixture of documentation (for the LSM6DSOX IMU) and Gemini to write a script for each of the two ESP32-S3s that we are utilizing
  - I heavily used Gemini to debug compiler errors and add helpful Serial print statements so we knew where we hit a dead-end in the code
  - We have two scripts: Sender and Receiver. Sender lives on the chain ESP32 and Receiver lives on the ESP32 connected to the computer.
  - Both are connected via the ESPNOW Wi-Fi protocol
  - Sender takes in the values from the two IMUs and sends to the Receiver. The receiver takes in the data, trains, and outputs scaled values to the MAX patch via Serial
  - The Sender ESP32 is centered in the middle of the chain while the first IMU is taped to the handle, and the second will be taped to the end. The IMUs are connected using a MUX which feeds into the ESP32.

## Results

- We have working values from the sensors; however, we still need to tweak how we read the values in a way such that it's not too noisy and interferes with the training process
- The chain circuitry is coming along but still need to tweak and add parts
- We tested the chain itself and found that it was somewhat uncomfortable to hold and spin at high speeds, but it mostly worked for our intended tests
- Seems like the glove is now a later priority. Getting the actual training and chain to work, while also feeding correct values to the MAX patch, is the current most important priority

---

## Reflection

**What worked:**
- The code written technically worked and flashed correctly, not many issues with logic.
**What didn't:**
- Writing the code without AI proved to be difficult as there's not much documentation that proved useful or easy to find.
**What I'd do differently:**
- Sit down and spend some time to understand how the code interfacing with the LSM6DSOX should be written, and if there are better and more efficient ways to write our code.

## Notes
- [LSM6DSOX Datasheet|https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://www.st.com/resource/en/datasheet/lsm6dsox.pdf]
- Data provided by IMU (Datasheet page 10):
  - Linear Acceleration (x, y, z): 
  - Angular Rate (pitch, roll, yaw):
	  - can calculate angular velocity as (rate2 - rate1) / (t2 - t1)
  	- can calculate angular acceleration as (v2 - v1) / (t2 - t1)
  - Temperature (not useful for us)

- MAC Address for Sam's ESP32S3 2.8 in Display board: 14:C1:9F:D0:32:70
- MAC Address for my ESP32S3 2.8 in Display board: 44:1B:F6:CF:6F:68
