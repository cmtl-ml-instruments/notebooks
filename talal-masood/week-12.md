# Week 12 — Final thoughts and product

*Copy this into a new file in your folder and fill it in. Plain sentences
under the headings are fine — you do not need to know any formatting.*

**Name: Talal Masood **  
**Credit hours: 2 **  
**Date: 12.04.26 **  

---

## Goals  

- Work with the group to get the compass on board the instrument
- Attempt to obtain proper positional values utilizing the compass
- Wrap up any loose ends on the project

## Methods  

- For the compass, we are are specifically using a BNO055 9-DOF Absolute Orientation Sensor produced by 7Semi.
  - This compass uses a variety of libraries, such as the Adafruit BNO055 Library and the library created by 7Semi
  - We choose to use the 7Semi library, but I was originally looking at the adafruit resources when I was starting to write.
  - This compass can calculate a variety of values, but the ones useful for us are linear acceleration, angular velocity, and orientation (roll, pitch yaw)
- When installing the relevant libraries, example code is provided via the IDE
  - Specifically, the important ones we looked at are basic.ino from the 7Semi library and position.ino from the adafruit library. Both of these will be pasted below
  - I used these primarily for finding the relevant methods needed, however, I was fitting these into the already existing format in our code (Sender.ino and Receiver.ino code)
- Overall I utilized Gemini for help with debugging and for general questions / help, especially with the math calculated in the receiver file. However, much of that was rewritten by Sam since I wrote the math in accordance with an older perspective
- In regards to the BNO055, some useful notes include:
  - The BNO055 utilizes address 0x28 or 0x29. We know ours uses 0x28 after running an I2C scanner script, which is included in the repository but I will also paste below
  - The BNO055 has the following vector types, which detail which different types of values we may collect, this is according to the adafruit library:
    ```
      @param   vector_type
            possible vector type values
            [VECTOR_ACCELEROMETER
             VECTOR_MAGNETOMETER
             VECTOR_GYROSCOPE
             VECTOR_EULER
             VECTOR_LINEARACCEL
             VECTOR_GRAVITY]
    ```
  - Make sure to hardcode the necessary pin requirements on the feather so Wire.begin(16, 15)


## Results  

- We swapped the handle IMU for the compass, and we able to ingest the proper values needed. However, the math still needs some tweaking and tinkering, and there's still some discrepancies regarding the math, since the position values aren't accurately reflected (we get negative and positive values, which is good, but they're not exactly correct)
- We noticed that there may be something wrong with the training process, or in the way its written, that interferes with the serial printing to MAX, which directly affects the sound.
- The wiring on the instrument broke a couple times, but Caleb was able to fix it each time. However, if it breaks again, it's unlikely for it to be fixed since we're running out of usable wire to work with on the instrument. Thus, the wiring on half the instrument will likely be need to be replaced, and we will definitely need more stemma connectors.
- All in all, the instrument is in a good place that's conducive to future development. There's still a lot to be done but no dead-ends.

---

## Reflection  

**What worked:**  
- The compass worked a lot better than using the IMU, but the computation and code still need to be tweaked and developed further.
- Using libraries and example code to write the main code. Usually I struggle in finding the right resources to help me, and have to rely on AI to find the necessary functions. However, the documentation for the compass was relatively good, and I didn't have to rely on AI that much when adjusting the code, which I was really happy with. I still had to use it at the end of the day to fix the mistakes I made and to debug though.

**What didn't:**  
- There were moments were we were stuck for a while, and I felt like those could have been avoided. 

**What I'd do differently:**  
- When something would go wrong, we kinda assumed it was with the code, but there were a couple times, or at least one major time, where it was actually a wiring issue. So I feel like checking the wiring earlier on rather than later would be helpful.

**Useful Code:**
I2C Scanner:
```
/*********
  Rui Santos
  Complete project details at https://randomnerdtutorials.com  
*********/

#include <Wire.h>
 
void setup() {
  Wire.begin(3, 4);
  Serial.begin(115200);
  Serial.println("\nI2C Scanner");
}
 
void loop() {
  byte error, address;
  int nDevices;
  Serial.println("Scanning...");
  nDevices = 0;
  for(address = 1; address < 127; address++ ) {
    Wire.beginTransmission(address);
    error = Wire.endTransmission();
    if (error == 0) {
      Serial.print("I2C device found at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
      nDevices++;
    }
    else if (error==4) {
      Serial.print("Unknow error at address 0x");
      if (address<16) {
        Serial.print("0");
      }
      Serial.println(address,HEX);
    }    
  }
  if (nDevices == 0) {
    Serial.println("No I2C devices found\n");
  }
  else {
    Serial.println("done\n");
  }
  delay(5000);          
}
```


- Position.ino from the Adafruit BNO055 Library
```
#include <Wire.h>
#include <Adafruit_Sensor.h>
#include <Adafruit_BNO055.h>

double xPos = 0, yPos = 0, headingVel = 0;
uint16_t BNO055_SAMPLERATE_DELAY_MS = 10; //how often to read data from the board
uint16_t PRINT_DELAY_MS = 500; // how often to print the data
uint16_t printCount = 0; //counter to avoid printing every 10MS sample

//velocity = accel*dt (dt in seconds)
//position = 0.5*accel*dt^2
double ACCEL_VEL_TRANSITION =  (double)(BNO055_SAMPLERATE_DELAY_MS) / 1000.0;
double ACCEL_POS_TRANSITION = 0.5 * ACCEL_VEL_TRANSITION * ACCEL_VEL_TRANSITION;
double DEG_2_RAD = 0.01745329251; //trig functions require radians, BNO055 outputs degrees

// Check I2C device address and correct line below (by default address is 0x29 or 0x28)
//                                   id, address
Adafruit_BNO055 bno = Adafruit_BNO055(55, 0x28);

void setup(void)
{
  Serial.begin(115200);

  while (!Serial) delay(10);  // wait for serial port to open!
  
  if (!bno.begin())
  {
    Serial.print("No BNO055 detected");
    while (1);
  }


  delay(1000);
}

void loop(void)
{
  //
  unsigned long tStart = micros();
  sensors_event_t orientationData , linearAccelData;
  bno.getEvent(&orientationData, Adafruit_BNO055::VECTOR_EULER);
  //  bno.getEvent(&angVelData, Adafruit_BNO055::VECTOR_GYROSCOPE);
  bno.getEvent(&linearAccelData, Adafruit_BNO055::VECTOR_LINEARACCEL);

  xPos = xPos + ACCEL_POS_TRANSITION * linearAccelData.acceleration.x;
  yPos = yPos + ACCEL_POS_TRANSITION * linearAccelData.acceleration.y;

  // velocity of sensor in the direction it's facing
  headingVel = ACCEL_VEL_TRANSITION * linearAccelData.acceleration.x / cos(DEG_2_RAD * orientationData.orientation.x);

  if (printCount * BNO055_SAMPLERATE_DELAY_MS >= PRINT_DELAY_MS) {
    //enough iterations have passed that we can print the latest data
    Serial.print("Heading: ");
    Serial.println(orientationData.orientation.x);
    Serial.print("Position: ");
    Serial.print(xPos);
    Serial.print(" , ");
    Serial.println(yPos);
    Serial.print("Speed: ");
    Serial.println(headingVel);
    Serial.println("-------");

    printCount = 0;
  }
  else {
    printCount = printCount + 1;
  }



  while ((micros() - tStart) < (BNO055_SAMPLERATE_DELAY_MS * 1000))
  {
    //poll until the next sample is ready
  }
}

void printEvent(sensors_event_t* event) {
  Serial.println();
  Serial.print(event->type);
  double x = -1000000, y = -1000000 , z = -1000000; //dumb values, easy to spot problem
  if (event->type == SENSOR_TYPE_ACCELEROMETER) {
    x = event->acceleration.x;
    y = event->acceleration.y;
    z = event->acceleration.z;
  }
  else if (event->type == SENSOR_TYPE_ORIENTATION) {
    x = event->orientation.x;
    y = event->orientation.y;
    z = event->orientation.z;
  }
  else if (event->type == SENSOR_TYPE_MAGNETIC_FIELD) {
    x = event->magnetic.x;
    y = event->magnetic.y;
    z = event->magnetic.z;
  }
  else if ((event->type == SENSOR_TYPE_GYROSCOPE) || (event->type == SENSOR_TYPE_ROTATION_VECTOR)) {
    x = event->gyro.x;
    y = event->gyro.y;
    z = event->gyro.z;
  }

  Serial.print(": x= ");
  Serial.print(x);
  Serial.print(" | y= ");
  Serial.print(y);
  Serial.print(" | z= ");
  Serial.println(z);
}
```


- Basic.ino from the 7Semi BNO055 library
```
/***************************************************************
 * @file    Basic.ino
 * @brief   Comprehensive example for the 7Semi BNO055 IMU sensor
 *          demonstrating orientation, raw data, calibration, and
 *          quaternion features via I2C.
 *
 * Features demonstrated:
 * - Initialization and NDOF mode selection
 * - Reading Euler angles (heading, roll, pitch)
 * - Reading raw accelerometer, gyroscope, magnetometer data
 * - Reading linear acceleration and gravity vector
 * - Reading quaternion data
 * - Reading temperature and calibration status
 *
 * Sensor Configuration:
 * - Operation Mode : NDOF (Fusion mode)
 * - I2C Address     : Auto-detect (0x28 or 0x29)
 * - External Crystal: Enabled
 *
 * Connections:
 * - VIN  -> 3.3V / 5V
 * - GND  -> GND
 * - SDA  -> A4 (Uno) or custom SDA pin
 * - SCL  -> A5 (Uno) or custom SCL pin
 * - ADR  -> GND (for 0x28) or VCC (for 0x29)
 *
 * Library     : 7Semi_BNO055
 * Author      : 7Semi
 * Version     : 1.0
 * Date        : 19 September 2025
 * License     : MIT
 ***************************************************************/

#include <Wire.h>
#include <7Semi_BNO055.h>

BNO055_7Semi imu;  

void printCalib() {
  uint8_t sys, gyr, acc, mag;
  imu.calibBreakdown(sys, gyr, acc, mag);
  Serial.print(F("Calib SYS:"));
  Serial.print(sys);
  Serial.print(F(" G:"));
  Serial.print(gyr);
  Serial.print(F(" A:"));
  Serial.print(acc);
  Serial.print(F(" M:"));
  Serial.println(mag);
}

void setup() {
  Serial.begin(115200);
  delay(500);
  Serial.println(F("\nBNO055 demo"));

  // Initialize (Wire, address, use external crystal)
  if (!imu.begin()) {
    Serial.println(F("ERROR: BNO055 not found"));
    while (1) { delay(1000); }
  }

  imu.setMode(Mode::NDOF);

  // Optional: wait for calibration
  Serial.print(F("Calibrating"));
  if (!imu.waitCalibrated(10000, 200)) {
    Serial.println(F(" - timeout"));
  } else {
    Serial.println(F(" - done"));
  }
  printCalib();

  Serial.println(F("Ready!\n"));
}

void loop() {
  // // Orientation (degrees or radians depending on UNIT_SEL; defaults to degrees)
  float heading, roll, pitch;
  if (imu.readEuler(heading, roll, pitch)) {
    Serial.print(F("Euler H/R/P: "));
    Serial.print(heading, 1);
    Serial.print('\t');
    Serial.print(roll, 1);
    Serial.print('\t');
    Serial.println(pitch, 1);
  }

  // Raw sensor data
  int16_t ax, ay, az, gx, gy, gz, mx, my, mz;
  if (imu.readAccel(ax, ay, az)) {
    Serial.print(F("Accel raw: "));
    Serial.print(ax);
    Serial.print(", ");
    Serial.print(ay);
    Serial.print(", ");
    Serial.println(az);
  }
  if (imu.readGyro(gx, gy, gz)) {
    Serial.print(F("Gyro raw : "));
    Serial.print(gx);
    Serial.print(", ");
    Serial.print(gy);
    Serial.print(", ");
    Serial.println(gz);
  }
  if (imu.readMag(mx, my, mz)) {
    Serial.print(F("Mag  raw : "));
    Serial.print(mx);
    Serial.print(", ");
    Serial.print(my);
    Serial.print(", ");
    Serial.println(mz);
  }

  // Optional: linear acceleration / gravity
  int16_t lx, ly, lz, gxv, gyv, gzv;
  if (imu.readLinear(lx, ly, lz)) {
    Serial.print(F("LinAcc raw: "));
    Serial.print(lx);
    Serial.print(", ");
    Serial.print(ly);
    Serial.print(", ");
    Serial.println(lz);
  }
  if (imu.readGravity(gxv, gyv, gzv)) {
    Serial.print(F("Grav  raw: "));
    Serial.print(gxv);
    Serial.print(", ");
    Serial.print(gyv);
    Serial.print(", ");
    Serial.println(gzv);
  }

  // Optional: quaternion
  float qw, qx, qy, qz;
  if (imu.readQuat(qw, qx, qy, qz)) {
    Serial.print(F("Quat WXYZ: "));
    Serial.print(qw, 4);
    Serial.print(", ");
    Serial.print(qx, 4);
    Serial.print(", ");
    Serial.print(qy, 4);
    Serial.print(", ");
    Serial.println(qz, 4);
  }
  int temp = imu.temperatureC();
  Serial.print("Temperature: ");
  Serial.print(temp);
  Serial.println(" °C");
  // Show calibration every ~2s
  static uint32_t tCal = 0;
  if (millis() - tCal > 2000) {
    tCal = millis();
    printCalib();
  }

  Serial.println();
  delay(500);
}
```
