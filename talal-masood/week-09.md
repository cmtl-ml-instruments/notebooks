# Week 9 — Initial Scripting

**Name: Talal Masood**
**Credit hours: 2**
**Date: 11.06.26**

---

## Goals

- This week we set out to attach the IMUs to the chain, and also understand how to use both at once (considering the address of each chip and how to connect to two at once)
- We also still want to understand how exactly IRIS fits within the project, and why we want to use it, and what it is useful in accomplishing for us

## Methods

- We met on Monday (11.02) of this week to solder the back of our 2nd IMU.
- I met with Kyle during his office hours to better understand how IRIS can fit within our project

## Results

- We soldered our 2nd IMU such that it contains the address 0x6B instead of the default 0x6A (which will be held by the first IMU).
- During my chat with Kyle, I explained that we did not understand where to fit IRIS within the project because it seemed to be the case that the functionality was something that could be completely hard-coded. However, Kyle explained that that's exactly what IRIS is meant to do, abstract the hard-coded math so that we don't have to spend time calculating and writing it.
  - Further, he explained one way to use to use IRIS in a way that made sense:
    1. Determine numerical values for the parameters that produces each of the distinct states the instrument could be in such as {1, 0, 0, 0.3} for a sustained formant sound.
    2. Spin or hold the chain (depending on the target sound) in a way that should produce the sound we want
    3. Press the boot button to train IRIS to associate those parameter values with that specific motion of the instrument
    4. Continue to train. Then IRIS will be able to map motions that are in between those trained positions. Thus giving values for any motion, which then feeds into the MAX Patch.
  - Since IRIS is a moving instrument however, we will need to write some scripts/code to get the values of IMU at certain points in motion
---

## Reflection

**What worked:**
- We finally understand how IRIS should be utilized
**What didn't:**
- I personally did not accomplish much programming-wise
**What I'd do differently:**
- I think I should've asked Kyle for help at an earlier point, however, we're still relatively on track.

## Meeting notes
- We will need a script for reading values such as linear acceleration, angular acceleration, angular velocity, and linear velocity, while the IMU is in motion.
