# Week 12 — The Finale

*Copy this into a new file in your folder and fill it in. Plain sentences
under the headings are fine — you do not need to know any formatting.*

**Name:**  Caleb Onuoha
**Credit hours:**  1
**Date:**  12/4/2026

---

## Goals  

What you set out to do this week. 

This week the goal was the completion of the prototype, getting the sensor vaules to properly track and the math to appropriately calculate the position parameters. Those values were then to be sent to the MAX patch which would be used for the teaching and synthesis of the sound tha the instrument would play. It was also a need to increase the strength of the structure and wired connections to reduce the amount of breakage and circuitry issues. The priority however was making the code work.

## Methods  

What you actually did. Link everything you used — papers, videos, repositories,
documentation, parts. If you used an AI assistant at any point, say so and say
what you asked it. That is information, not a confession.  

We met together in the hive from about 5:00pm to 5:00am (besides Talal who left at 2:00am because he had work the next morning). During this time I worked on strengthening and troubleshooting any problems that had to do with the analog circuitry and design of the prototype. Samuel and Talal were primarily focused on the coding functions and making sure all components were talking with each other.
There was also purchase of a 7SEMI BNO055 9 Degrees of Freedom sensor that was used to simplify the calculations of the position parameters which made it easier to write the code as a large portion of the mathematic values that we tried to compute/code earlier was now automatically built in to the sensor.

## Results  

What came of it. Include the things that did not work; a negative result you
can describe is worth more than a success you cannot explain.  

All physical analog circuitry design was complete. The main thing that we did not completely finish was getting the code and the parameter results to properly transfer over to the MAX patch, we could not train the model because of what was most likely an issue within the code that we did not find and fix within our available time. The new BNO055 sensor that we purchased simplified the calculations and allowed us to complete the code, however the issues lied on the fact that there were bugs or missing code that wasn't allowing for proper communication beteen the ESP32 and the MAX patch.

## Reflection  

**What worked:**  Meeting together to get things done as a group continues to be the best way for us to make progress, we met on thursday and after many hours together, were able to complete the code and the analog hardware updates.


**What didn't:**  The JST 4-pin I2C connectors are very weak and are prone to breaking or splitting. The cords did not break at the soldering points, they instead kept breaking at the edge of where the insulative material was making them harder and harder to strip in order to solder the JST to the remaining line of wire. 

**What I'd do differently:**  If given the opportunity I would take the time to replace almost all the wires that are connected to the JST connectors with wire that have more maleability or slack. It was quite irritating when a wire rould randomly split because of supposedly no input, and make me take more time to fix it. If I did so then things might've turned out a bit differently since there would've been more time to focus on the coding and synthesis parts of the prototype, possibly allowing us to complete it in time.


## Next week  

Two or three specific things, each with a date.  

- [ N/A ]
- [ N/A ]

## Meeting notes  

Anything from class worth keeping.  
