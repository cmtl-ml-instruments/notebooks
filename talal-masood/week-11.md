
# Week 11 — Further development of the Chain instrumentation

**Name: Talal Masood**  
**Credit hours: 2**  
**Date: 11.16.26**  

---

## Goals  

- Further work on the scripting for the chain (for both IMUs)
- Have a working code such that the MAX patch can take in values and create distinct sounds based on the movements

## Methods  

- I used documentation and Gemini to write any additional code, namely coding functionality regarding the IMUs
- I also used Gemini for debugging faults in logic or compiler errors
- We met 4 days this week in the Hive to work on development and used many of the resources in the Hive such as batteries, soldering irons, etc.

## Results  

- Regarding the code:
  - At first, I tweaked the Sender/Receiver scripts for the ESP32s to read the acceleration data from the IMU placed on the handle and the gyroscope data from the IMU on the end of the chain. This worked until we realized we needed all data from both IMUs for attempting to calculate position of the chain relative to a calibrating starting point determined upon setup.
  - Calculating position proved difficult, and is still in the works. In the way we had it mapped, the values seemed to be infinitely increasing, and did not reflect actual linear movement as we wanted.
  - More specifically, we wanted the position of the handle relative to a determined starting point, in terms of moving up and down (higher for a higher pitch parameter, lower for a lower pitch parameter).
  - However, we decided to order a compass sensor to help simplify the calculations instead.
- In terms of the training process:
  - The logic of the code creates a process where we perform distinct gestures to map in TEACH MODE, then IRIS trains in TRAIN MODE (which is just IRIS performing its processing), then we enter PLAY MODE where we freely play and IRIS determines the appropriate mappings.
  - The user may also hold the boot button for 3 seconds to reset.
- We also found out that the soldered address on the back of our 2nd IMU was faulty, so it is actually still at address 0x6A instead of ox6B. This does not prove to be an issue since we are using a MUX, which has distinct ports for each attached sensor. The code already reads from port 0 (END IMU) and port 7 (handle IMU).
- We also determined some research questions for guidance. They are not fully fleshed out, but some ideas include:
  - Questions about comfortability (length of chain, perception of fragility)
  - Questions about how accurate does the user feel their input is being read and mapped to the output
- We also found out quickly that the wires on the chain are actually quite fragile and often break. We are looking into alternatives but the current setup is likely going to work for now.

---

## Reflection  

**What worked:**  
- We have the parameters technically mapped (except for position). The inputs are being read and there are no issues with connectivity, setup, or inputting.

**What didn't:**  
- The wires often break at soldered points due to the spinning motion likely applying too much stress.

**What I'd do differently:**  
- I had a lot of downtime during the meetings that I could have used to better understand the code or how to program better/more efficiently.



## Meeting notes  

This [documentation](https://cdn-learn.adafruit.com/downloads/pdf/lsm6dsox-and-ism330dhc-6-dof-imu.pdf) for the LSM6DSOX proved useful.
