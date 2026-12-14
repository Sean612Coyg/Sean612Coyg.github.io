# 3-D scanner with John Deng and Wachi 


## Materials

**Stepper Motor** StepperOnline | 1 | Provides precise angular rotation for the scanning platform. |

**Stepper Motor Driver**: HW134A Driver Board | 1 | Amplifies signals from Arduino pins to drive the high-current stepper coils. |

**Breadboard**: Normal | 1 | Allows rapid, non-permanent circuit wiring and power rail distribution. |

**External Battery / Power Supply**: DC12V 5A 60W | 1 | Dedicated power to the stepper motor to prevent microcontroller brownouts. |

**Jumper Wires**: Male-to-Male & Male-to-Female | Assorted | Connects microcontroller digital pins, driver board, and power rails. |

**3D printed parts** PLA | 3 | The parts for the platform, some of the lifting for the design and the adapter for the Stepper motor. |


## AI usage

AI again helped us immensely, we used AI to help us review what the stepper motor was again. We also asked it for some design strategies and what to prevent. The code that AI provided us was also really helpful. If we had things that we did not know how to do, such as wiring, we would ask AI to generate a wire diagram. I would ask AI what a certain code meant, and it would give me a thorough explanation which was extremely useful. Google also helped us understand how to build the circuit. For example, if we did not understand how the driver motor worked, we would search on google the circuit diagram.

Youtube was one of the most important element for us to finish this assignment. There was this one 30 minute video that went through how to use the stepper motor and driver, how to wire it correctly, and how to use the Multimeter. It took a long time for us to understand 
how to measure the AMP in the motor driver. Then after watching the Youtube video, we understood it and it was a huge milestone for us.


[View the video](https://www.youtube.com/watch?v=wcLeXXATCR4&t=687s)


[View the video](https://www.youtube.com/watch?v=7spK_BkMJys&t=136s)

These two videos both helped us setup the stepper motor and allowed us to further enhance our knowledge on the Arduino piece that was unfamiliar to us. 




## Process

### First days

We visualized a build that we would later based our project on. 

<img width="1166" height="1243" alt="image" src="https://github.com/user-attachments/assets/02745412-a3bd-47e1-b677-ef94eacf1234" />

The first days were just remembering what stepper motor were. We would look at our past documentaries on GitHub and review the basic fundamentals of how to wire the stepper motor and the driver. 


### The first week

The first week went by slow, we started our build but never actually did major innovations on. We were stuck on the multimeter for a long time and wasn't able to get it to work. Wachi also took a long time to figure out the code for the spinning of the stepper motor. 


### Second week

During the second week, we really started to progress. We had a concrete blueprint to base our design on. Moreover, thanks to Dr. Dzula we were able to use the robotics lab and the tools in there. It was really helpful and it allowed us to add the layering design for the 3-d scanner.

<video src="stepM.mp4" type="video/mp4" controls width="600">
  Your browser does not support the video tag.
</video>
/*

## Trouble Shoot

1. The first problem that we encountered was that there were no accurately sized parts that allows us to put the 3-D scanned object on, so me and John CADDED a circular object with an adapter that allowed the stepper motor to hold an object that is 3-D scannable.


<img width="960" height="1280" alt="f3f7a5b9600f923d25476748e596963a" src="https://github.com/user-attachments/assets/4e2f8dfe-f486-42d7-b2ec-78b4de94f77f" />


But then quickly we realized that the apadter is still too weak to carry the weight of the object above it, so me and John increased the dimensions of it. We added 0.5 mm to the CAD and then it worked flawlessly. 

2. Another problem that we encountered was how the machine that was connected to the belt that lifted the sensor was really unstable. But then I realized that John screwed in a M3 instead of M4 screw, so I fixed it and it became much more stable.

<img width="810" height="1440" alt="bee2789ee28071ecdf1bb0cc534dbef8" src="https://github.com/user-attachments/assets/baf7503f-4885-461e-aa1f-11559cb50ed3" />

3. Another problem was how we needed a flat surface to make the 3-D scanner flat so it could stand up. John Cadded 4 corner piece that made the surface flat.

<img width="810" height="1440" alt="a1e762bb8b7f64162f2bbee8043d27bc" src="https://github.com/user-attachments/assets/d6ebe244-3444-459f-bff2-a801b9c8734d" />



### Arduino Programming and Motor Testing

Another major part of our project involved connecting the stepper motors to the Arduino and writing code to control them. We used an Arduino Uno R3 and experimented with different motor setups. Our goal was to independently control the motor responsible for the rotating platform and the motor responsible for the vertical movement mechanism. However, at this stage, our Arduino program is still a very early prototype.

### Code
const int stepX = 2;
const int dirX = 5;

const int stepY = 3;
const int dirY = 6;

const int enablePin = 8;

// Smaller interval = faster rotation
const unsigned long fastSpeed = 5000;
const unsigned long slowSpeed = 20000;

unsigned long lastStepX = 0;
unsigned long lastStepY = 0;

void setup() {
  pinMode(stepX, OUTPUT);
  pinMode(dirX, OUTPUT);

  pinMode(stepY, OUTPUT);
  pinMode(dirY, OUTPUT);

  pinMode(enablePin, OUTPUT);

  digitalWrite(dirX, HIGH);
  digitalWrite(dirY, HIGH);

  digitalWrite(enablePin, LOW);
}

void loop() {
  unsigned long currentTime = micros();

  // Motor 1: Fast rotation
  if (currentTime - lastStepX >= fastSpeed) {
    lastStepX = currentTime;

    digitalWrite(stepX, HIGH);
    delayMicroseconds(5);
    digitalWrite(stepX, LOW);
  }

  // Motor 2: Slow rotation
  if (currentTime - lastStepY >= slowSpeed) {
    lastStepY = currentTime;

    digitalWrite(stepY, HIGH);
    delayMicroseconds(5);
    digitalWrite(stepY, LOW);
  }
}






## Code

/*
  Arduino Uno + standard CNC Shield V3 + Sharp GP2Y0A21YK0F.
  Sensor VO -> shield SDA (A4); VCC -> 5V; GND -> GND.
  Disconnect USB AND motor power before wiring. Never feed sensor 12V.
  No extra libraries. This sketch replaces any previously uploaded firmware.

  Serial Monitor: 115200 baud. Send one command at a time:
    t = toggle live sensor readings (on at startup)
    r = rotate Y once, without scanning
    u = lift X and Z together by LIFT_STEPS_PER_LAYER
    s = repeat (one full scan rotation, then lift) 10 times; return down
    q = stop motion/readings; drivers remain enabled to support the lift

  Default: 10 scanned rings (layers 0 through 9), each followed by a small lift.
  After the tenth lift, automatically drive X/Z down by the total lifted pulses.
  Y stays still during the descent. Wait for another s to scan again.
  This is a powered descent, not a free fall. No measurements during descent.
  q interrupts either scanning or descent and holds the current position.
  After interruption, check/reposition the carriage before starting again;
  the next s treats its current height and platform angle as a new origin.
  Return uses step counts, not a home sensor: slipping/missed steps cause drift.
  First check r gives exactly one platform revolution and u lifts both sides.
  No homing or limit-switch handling is included.
  Keep the lift away from its ends. Drivers stay enabled after motion;
  support the carriage before disconnecting power or resetting the Uno.

  Assumptions to check before scanning:
    Y_STEPS_PER_REV = motor full steps/rev * microsteps * gear ratio.
    Default 200 means a 1.8-degree motor, full steps, direct drive.
    A4988 with all 3 microstep jumpers fitted typically needs 3200.
    DRV8825 with all 3 fitted typically needs 6400.
    X and Z must have matching steps/mm and the correct individual directions.
    10 lift pulses is NOT a calibrated distance in millimeters.

  CSV: layer,angle_deg,lift_steps,raw_adc,volts,distance_cm_est
  lift_steps is relative to where the carriage was when this scan started.
  Distance is a rough empirical estimate, NOT a calibrated measurement.
  Compare to a ruler at several known distances before reconstructing a model.
  Only use targets 10-80 cm away. A target closer than 10 cm can produce
  plausible but incorrect readings, which this sketch cannot detect reliably.
  -1 means the estimate is outside 10-80 cm or the voltage is too low.
  Scan coordinates assume no missed motor steps. This collects data, not an image.
*/

#include <Arduino.h>
#include <math.h>

const byte SENSOR_PIN = A4;  // SDA header on the shield
const byte STEP_X = 2, DIR_X = 5;
const byte STEP_Y = 3, DIR_Y = 6;
const byte STEP_Z = 4, DIR_Z = 7;
const byte ENABLE_PIN = 8;

// EDIT THESE TO MATCH YOUR MACHINE:
const long Y_STEPS_PER_REV = 600;
const int POINTS_PER_REV = 100;
const long LIFT_STEPS_PER_LAYER = 10;
const int NUM_LAYERS = 10; // Exactly ten (scan rotation + small lift) cycles
const byte X_UP = HIGH, Z_UP = HIGH, Y_FORWARD = HIGH;
const unsigned int STEP_INTERVAL_US = 10000; // Larger = slower
const float ADC_REFERENCE_VOLTS = 5.0;

bool liveReadings = true;
bool stopped = false;

bool stopRequested() {
  while (Serial.available()) {
    char c = Serial.read();
    if (c == 'q' || c == 'Q') stopped = true;
    // Other commands received during motion are discarded.
  }
  return stopped;
}

bool waitWithStop(unsigned long durationMs) {
  unsigned long start = millis();
  while (millis() - start < durationMs) {
    if (stopRequested()) return false;
    delay(1);
  }
  return true;
}

void setLiftDirection(bool upward) {
  // Reverse each motor relative to its own calibrated upward direction.
  digitalWrite(DIR_X, upward ? X_UP : (X_UP == HIGH ? LOW : HIGH));
  digitalWrite(DIR_Z, upward ? Z_UP : (Z_UP == HIGH ? LOW : HIGH));
  delayMicroseconds(10); // Allow direction signals to settle before stepping
}

bool moveSteps(bool lift, long count) {
  for (long i = 0; i < count; i++) {
    if (stopRequested()) return false;
    if (lift) {
      digitalWrite(STEP_X, HIGH);
      digitalWrite(STEP_Z, HIGH);
    } else digitalWrite(STEP_Y, HIGH);
    delayMicroseconds(5);
    digitalWrite(STEP_X, LOW);
    digitalWrite(STEP_Y, LOW);
    digitalWrite(STEP_Z, LOW);
    delayMicroseconds(STEP_INTERVAL_US - 5);
  }
  return true;
}

bool printReading(int layer, float angle, long liftSteps) {
  // Let mechanics settle and allow a fresh sensor measurement after moving.
  if (!waitWithStop(100)) return false;
  unsigned long total = 0;
  for (byte i = 0; i < 5; i++) {
    if (!waitWithStop(50)) return false;
    total += analogRead(SENSOR_PIN);
  }
  float raw = total / 5.0;
  float volts = raw * ADC_REFERENCE_VOLTS / 1023.0;
  float cm = volts > 0.1 ? 27.86 * pow(volts, -1.15) : -1;
  if (cm < 10 || cm > 80) cm = -1;
  Serial.print(layer); Serial.print(',');
  Serial.print(angle, 2); Serial.print(',');
  Serial.print(liftSteps); Serial.print(',');
  Serial.print(raw, 1); Serial.print(',');
  Serial.print(volts, 3); Serial.print(',');
  Serial.println(cm, 2);
  return true;
}

void printHeader() {
  Serial.println(F("layer,angle_deg,lift_steps,raw_adc,volts,distance_cm_est"));
}

bool scan() {
  setLiftDirection(true);
  printHeader();
  long liftSteps = 0;
  for (int layer = 0; layer < NUM_LAYERS; layer++) {
    long yPosition = 0;
    for (int point = 0; point < POINTS_PER_REV; point++) {
      // Integer target positions keep the total exactly one revolution.
      long target = (long)point * Y_STEPS_PER_REV / POINTS_PER_REV;
      if (!moveSteps(false, target - yPosition)) return false;
      yPosition = target;
      if (!printReading(layer, 360.0 * yPosition / Y_STEPS_PER_REV,
                        liftSteps)) return false;
    }
    if (!moveSteps(false, Y_STEPS_PER_REV - yPosition)) return false;
    // Every cycle is one complete scan rotation followed by one small lift.
    if (!moveSteps(true, LIFT_STEPS_PER_LAYER)) return false;
    liftSteps += LIFT_STEPS_PER_LAYER;
  }
  if (stopRequested()) return false;
  Serial.println(F("# Scan complete. Returning the lift to its starting height."));
  setLiftDirection(false);
  bool returned = moveSteps(true, liftSteps);
  setLiftDirection(true); // Restore upward jog direction, even after q
  if (returned) {
    Serial.println(F("# Return steps complete. Send s to scan again."));
  }
  return returned;
}

void setup() {
  digitalWrite(ENABLE_PIN, LOW); // Keep lift supported with motor holding torque
  pinMode(ENABLE_PIN, OUTPUT);
  const byte motorPins[] = {STEP_X, STEP_Y, STEP_Z, DIR_X, DIR_Y, DIR_Z};
  for (byte i = 0; i < 6; i++) pinMode(motorPins[i], OUTPUT);
  setLiftDirection(true);
  digitalWrite(DIR_Y, Y_FORWARD);
  pinMode(SENSOR_PIN, INPUT);  // No pull-up and no Wire/I2C library
  analogReference(DEFAULT);
  Serial.begin(115200);
  delay(1000);
  Serial.println(F("# t=live on/off, r=Y revolution, u=lift, s=scan+return, q=stop"));
  Serial.println(F("# Live readings use layer=-1, angle=-1, lift_steps=-1."));
  printHeader();
}

void loop() {
  if (Serial.available()) {
    char command = Serial.read();
    if (command >= 'A' && command <= 'Z') command += 'a' - 'A';
    if (command == '\r' || command == '\n') return;
    if (command == 'q') {
      liveReadings = false;
      stopped = true;
      Serial.println(F("# Stopped; motors holding."));
    } else if (command == 't') {
      stopped = false;
      liveReadings = !liveReadings;
    } else if (command == 'r' || command == 'u' || command == 's') {
      liveReadings = false;
      stopped = false;
      bool ok;
      if (command == 's') ok = scan();
      else ok = moveSteps(command == 'u', command == 'u' ?
                          LIFT_STEPS_PER_LAYER : Y_STEPS_PER_REV);
      Serial.println(ok ? F("# Done; motors holding.") :
                          F("# Stopped; check position before restarting. No automatic return."));
    }
  }
  if (liveReadings && !Serial.available()) {
    // During live readings, retain incoming commands for loop() to process.
    // printReading polls serial for stop, so use a separate single-sample path.
    int raw = analogRead(SENSOR_PIN);
    float volts = raw * ADC_REFERENCE_VOLTS / 1023.0;
    float cm = volts > 0.1 ? 27.86 * pow(volts, -1.15) : -1;
    if (cm < 10 || cm > 80) cm = -1;
    Serial.print(F("-1,-1,-1,")); Serial.print(raw); Serial.print(',');
    Serial.print(volts, 3); Serial.print(','); Serial.println(cm, 2);
    delay(200);
  }
}




### Progress
Our current program is designed mainly to test whether the motors can rotate continuously. We have experimented with running two stepper motors at different speeds. One motor is intended for the rotating object platform, while the other is intended for the vertical belt mechanism. At the moment, our code simply keeps the motors spinning - one slow, the other fast. It does not yet perform an automated 3D scanning sequence.



### Physical Design

<img width="70%" alt="18849c3f712d696c26f47cd1121db29f" src="https://github.com/user-attachments/assets/6ca6ce01-8d4d-4c94-a1d7-8bf4373ddf0b" />









### Week Back

After taking a break and returning, we decided to get straight into the input of the x and y axis for our project. It took a while for AI to help us generate the html that helped us visualize the 3-D scanned object but it turned out excellent. We were able to do it and here is the pictures with what we were able to get.


<img width="70%" alt="32b5d159e0ae216bec95d525031559cb" src="https://github.com/user-attachments/assets/6d607f16-1fc7-4339-a840-47a833dd5d63" />

In here, even though we still have aspects to improve such as mapping out the object, it was a great leap forward into creating an actual 3-D scanner. We could lift the sharp sensor whilst spinning the object to get a 360 scan. This would dramatically increase the scanning result.



### Physical design updated


<p align="center">
  <img width="45%" alt="c9ce527a42d5bf41563c6c8d3e4dfc02" src="https://github.com/user-attachments/assets/ba8c164a-70a5-46fd-a797-f32b004710d7" />
</p>



### Future of the project

We still had not finished the project yet, lacking the ability to actually scan the object and export it onto a website or program. However, we are really close to that as we have a functioning pulley system that allows the sharp sensor to scan the object at anywhere and having no major scanning flaws. 

To improve, we have to either borrow Kaiden's scanning program or develop one ourselves and export the 3-D scan.




## UPDATE

Right now we are in a pretty good shape. Right now we have to improve the actual scanning for our 3-D scanner by lifting the sensor, slowing down the turning speed of the object spinner and stabilizing the sensor. 






