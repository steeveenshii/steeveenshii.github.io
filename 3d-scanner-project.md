# 3D Scanner Project

## Project overview

For this project, Matthew Ma, Blair Wen, and I built a scanner that can measure how far away an object is from different angles. We used a motor to rotate the scanner while the distance sensor checked the distance to objects. Moving the scanner lets it collect readings in more than one direction, which is an important part of making a 3D scan.

## How the motor helps the scanner

The stepper motor moves the scanner a small amount at a time. As it turns, the distance sensor can take a reading, then the motor can move again to scan the next direction. By repeating this process, the scanner can measure objects around it instead of only looking straight ahead.

## The Steps

At first, I considered using a servo motor. A normal servo is limited to moving from about -90° to +90°, so it cannot keep rotating all the way around the scanner. To make a full scan, we used a NEMA 17 stepper motor instead. The NEMA 17 can turn 360° in small, controlled steps, which lets the sensor measure distance from many directions.

I used AI to help me make and understand the first version of the motor code. Then I tested the code with the circuit and changed it until the motor moved correctly. The code sends a direction signal and repeated step signals so the NEMA 17 turns a small amount at a time.

For the breadboard wiring, we used the power and ground rails to organize the circuit. The Arduino and motor driver shared a common ground. The motor connected to a stepper-motor driver, rather than directly to the Arduino, and the driver connected to the NEMA 17. The Arduino's direction wire went to digital pin 2, and the step wire went to digital pin 3, matching the code. This wiring let the Arduino tell the motor driver when and which way to move the scanner.

## Teamwork

Matthew Ma, Blair Wen, and I worked together on the motor movement and the scanning system. We used the code below to control the motor so the scanner could move while measuring how far away an object was.

## Motor code

~~~arduino
const int DIR_PIN = 2;
const int STEP_PIN = 3;

void setup() {
  pinMode(DIR_PIN, OUTPUT);
  pinMode(STEP_PIN, OUTPUT);

  digitalWrite(DIR_PIN, HIGH);
}

void loop() {
  // Send steps to the motor
  digitalWrite(STEP_PIN, HIGH);
  delayMicroseconds(1500);

  digitalWrite(STEP_PIN, LOW);
  delayMicroseconds(1500);
}
~~~

## Demonstration

<video controls width="100%"><source src="https://steeveenshii.github.io/img-5423_xHzhEUZ8%20%281%29.mp4" type="video/mp4">Your browser does not support the video tag.</video>

## Scanner range test

This video shows the scanner measuring an object while it moves through different angles. The distance sensor sends out a signal, waits for it to return from the object, and uses that time to calculate how far away the object is. The NEMA 17 stepper motor turns the sensor a little at a time, so the system can collect distance readings from more than one direction instead of only scanning straight ahead.

I found that the best range for this scanner is about **10–15 cm**. At that distance, the sensor gave the clearest and most consistent readings while the motor rotated. Keeping the object in this range helps the scanner make a more reliable picture of its shape and position.

<video controls playsinline preload="metadata" width="100%"><source src="https://steeveenshii.github.io/3d-scanner-scan-demo.mp4" type="video/mp4">Your browser does not support the video tag.</video>


## What I learned from building the scanner

This project helped me understand how hardware and code have to work together. The Arduino sends signals, but the wiring and motor driver have to carry those signals to the motor correctly. I learned to think about the direction pin, step pin, power, and ground as separate parts of one system.

A stepper motor moves in small steps. In our motor code, pin 2 sets the direction and pin 3 sends repeated pulses. Each pulse tells the driver to move the motor another step. The 1,500 microsecond delays set the timing of those pulses. Changing the delay would change how quickly the pulses are sent, so I would test any change carefully.

## Testing and improving the design

Our first idea used a servo, but its limited range made it difficult to scan all the way around. Switching to a NEMA 17 stepper motor gave us a way to make a full rotation in controlled steps. We also learned that a distance reading depends on where the sensor is pointing and how far away the object is. For our setup, the best range was about 10–15 cm.

This project is a prototype. Taking distance readings at different angles is a step toward a 3D scan, but making a complete model would also require recording the readings with their positions and processing them. I would like to investigate how to save and display those readings and test how the result changes with different distances and step sizes.

## Reflection on teamwork and AI

Matthew Ma, Blair Wen, and I worked together on the motor and scanning system. I used AI to help me make and understand the motor code, then connected the explanation to the circuit and tested the movement. This taught me to break a bigger project into smaller parts: wire the components, make the motor move, take distance readings, and then think about how those readings could form a scan. Next time I want to document each test and its result so I can see which changes improve the scanner.
