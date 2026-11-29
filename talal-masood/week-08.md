# Week 8 — Prototyping Sensors

*Copy this into a new file in your folder and fill it in. Plain sentences
under the headings are fine — you do not need to know any formatting.*

**Name: Talal Masood**
**Credit hours: 2**
**Date: 10.29.26**

---

## Goals

This week I mainly set out to build upon my experience with the accelerometer (and its data) interfacing with IRIS. 

## Methods

Sam and I met and we were able to get the IMU (accelerometer) more reliably connected; however, we were still experiencing high noise within the inputs, and slight issues with the wiring every now and then.

## Results

- I'm still kind of confused on the how IRIS exactly trains, but from my understanding, there's a teach phase, a train phase, and a playing phase. At least in terms of this specific instrument.
- IMU appears to be technically working, which is great.

---

## Reflection

**What worked:**
- The IMU connects to the ESP32, and all of it is able to be flashed to
**What didn't:**
- The setup of the wiring makes spinning difficult, but we should have it on the actual instrument soon.
**What I'd do differently:**
- Use an actual sturdy string or cable to reenact spinning motions on with the IMU taped on along with the breadboard (ESP32)


## Meeting notes


Here is some Gemini-Produced code to train with the accelerometer values. It interfaces with IRIS, and it also utilizes ESPNOW to connect from the ESP32 connected to a computer and the ESP32 connected to the IMU.
```
#include <WiFi.h>
#include <esp_now.h>
#include "iris.h"

// Structure must match the transmitter exactly
typedef struct struct_message {
  float x;
  float y;
  float z;
} struct_message;

struct_message incomingData;
float current_sensors[3] = {0.0, 0.0, 0.0};

// IRIS setup: 3 inputs, 8 hidden, 1 output, 12 takes
static uint8_t arena[IRIS_ARENA(3, 8, 1, 12)];
iris *instrument;

const int BOOT_BTN = 0;
int take_count = 0;

// Updated callback signature for ESP32 Core v3.x
void OnDataRecv(const esp_now_recv_info *info, const uint8_t *incomingDataBytes, int len) {
  memcpy(&incomingData, incomingDataBytes, sizeof(incomingData));
  current_sensors[0] = incomingData.x;
  current_sensors[1] = incomingData.y;
  current_sensors[2] = incomingData.z;
}

void setup() {
  Serial.begin(115200);
  pinMode(BOOT_BTN, INPUT_PULLUP);

  // Initialize IRIS
  instrument = iris_init(arena, sizeof(arena), 3, 8, 1, 12, 12345);

  // Initialize ESP-NOW Receiver
  WiFi.mode(WIFI_STA);
  if (esp_now_init() != ESP_OK) {
    Serial.println("Error initializing ESP-NOW");
    return;
  }
  esp_now_register_recv_cb(OnDataRecv);
}

void loop() {
  float output[1];
  
  // Feed the latest wireless data into the network
  iris_predict(instrument, current_sensors, output);

  // Press BOOT to train the physical gesture you are currently holding
  if (digitalRead(BOOT_BTN) == LOW) {
    float target[1] = { (float)take_count };
    
    iris_record(instrument, current_sensors, target);
    iris_train(instrument);
    
    take_count++;
    if(take_count > 3) take_count = 0; // Cycle through 4 targets
    
    delay(1000); // Debounce button
  }

  // Graph the wireless telemetry and the ML prediction
  Serial.print("X:"); Serial.print(current_sensors[0]); Serial.print(",");
  Serial.print("Y:"); Serial.print(current_sensors[1]); Serial.print(",");
  Serial.print("Z:"); Serial.print(current_sensors[2]); Serial.print(",");
  Serial.print("Pose:"); Serial.println(output[0] * 100);
  
  delay(25);
}
```
