# Week 12 — Final
**Name:** Samuel Kuran  
**Credit hours:** 2  
**Date:** 12/04/26  

---

## Goals  

Break Week
Caleb and Talal will be out for the break, so progress will be limited.
- - Priority is working code and sturdy model. Take notes on the absolute orientation compass. Smooth out data from the other values. Add more poses. - 11/27
- Stretch: Add gen~ delay and retrigger envelope to the sound patch - 11/27
Final Week
- Demo Video
- Make the instrument as sturdy as possible with Caleb.

## Methods  

- Experimented with smaller delays for the violin synth using gen~
- Met with Caleb and Talal Thursday 12/3 at the HIVE 5pm-5am
  - Worked on attaching the 7Semi BNO055 compass to the instrument to fix the position calculation.
  - The goal was to have a playable prototype.

## Results  

What came of it. Include the things that did not work; a negative result you
can describe is worth more than a success you cannot explain.  

- We were ultimately unsuccessful in having a finished prototype for several reasons:
1. The wires were in a poor state at the beginning due to the stresses of spinning. They further deteriorated as we worked on them.
   Not only did the wires break at the soldering points, but at random points, indicating the need for a new design.
   We did not have extra STEMMA QT connectors or wire, and with one day left, it was too late.
   This also caused numerous hard to debug errors. For example, a connection to the multiplexer was not working, and it took us 20 minutes of debugging tests, including a pin scanner, to find out that a wire had broken in a location hidden by shrink wrap.
 2. Lack of time. Everyone was pressed with other exams and work, so the earliest we could afford to meet was Thursday. In hindsight, it was too risky to attempt adding a new component in that time.
 3. Other hardware issues. The STEMMA QT port on the feather can be bent easily if excess force is applied.
  **  Learned:** You can tell the right way to insert the STEMMA QT since the connector is asymmetric. Always do this and do not try to force it.
4. Code issues: The 7Semi BNO085 has a different library associated with it. Much time was spent getting it to output at all. A call to 'Wire(SDA, SCL)` was essential because the autodetect pin function did not work. Furthermore, it was important to use the sensor-fused linear acceleration (without g-force) for the position instead of the raw acceleration.
  ** Learned: **Using Wire, and a pin scanner will be goto debugging methods in the future to ensure the I2C connection is working.

- We did make a lot of progress though
  - Successfully added BNO055 compass to the handle.
  - Updated position calculation. We have tested it, and it is far less prone to velocity drift.
    - There is a new error in the training loop though.
  - I added gen~ to `violinsynth.maxpat`, making it capable of producing higher pitches. I have not implemented this into the main granular patch.

---

## Reflection  

**What worked:**  
I learned a lot about debugging techniques that should streamline the process when development continues.

**What didn't:**  
The main issues were lack of resources and time.

**What I'd do differently:**  

- Preparedness/Foresight. I should have foreseen the need for more STEMMA QT connectors, and we could have bought them over the break.
- Try to isolate hardware issues and code issues. If both are possible, it makes the debugging doubly inefficient. Get the hardware working first, then debug the code.

## Next week  
 
N/A. We're done!
I am planning to return to give our instrument the revamp it needs and make it Guthman-fair ready.

## Meeting notes  

- Kyle removed the Demo video requirement since groups were not ready. Finishing the documentation in the GitHub is our final task. I appreciated that.
