# 3D Scanner Project

## Project overview

For this project, Matthew Ma, Blair Wen, and I built a scanner that can measure how far away an object is from different angles. We used a motor to rotate the scanner while the distance sensor checked the distance to objects. Moving the scanner lets it collect readings in more than one direction, which is an important part of making a 3D scan. Our goal was to learn how the movement and the measurements could work together. We approached the project in stages, first exploring how to turn a sensor and then working on the motor circuit and distance sensor separately. This made the project easier to test because each part had its own job.

## How the motor helps the scanner

The stepper motor moves the scanner a small amount at a time. As it turns, the distance sensor can take a reading, then the motor can move again to scan the next direction. By repeating this process, the scanner can measure objects around it instead of only looking straight ahead. The direction of the sensor matters just as much as the distance: a reading needs an angle or position attached to it to describe where the object was detected. One sweep can describe a slice of the surroundings; collecting more information from other positions would be needed to build toward a three-dimensional model.

## The Steps

At first, I considered using a servo motor. A normal servo is limited to moving from about -90° to +90°, so it cannot keep rotating all the way around the scanner. To make a full scan, we used a NEMA 17 stepper motor instead. The NEMA 17 can turn 360° in small, controlled steps, which lets the sensor measure distance from many directions.

I used AI to help me make and understand the first version of the motor code. Then I tested the code with the circuit and changed it until the motor moved correctly. The code sends a direction signal and repeated step signals so the NEMA 17 turns a small amount at a time.

For the breadboard wiring, we used the power and ground rails to organize the circuit. The Arduino and motor driver shared a common ground. The motor connected to a stepper-motor driver, rather than directly to the Arduino, and the driver connected to the NEMA 17. The Arduino's direction wire went to digital pin 2, and the step wire went to digital pin 3, matching the code. This wiring let the Arduino tell the motor driver when and which way to move the scanner. I learned to follow each connection from its source to its destination instead of looking at all the wires as one complicated circuit. The motor driver handles the motor's power while the Arduino sends the control signals, so both correct wiring and matching pin numbers in the code matter.

## Teamwork

Matthew Ma, Blair Wen, and I worked together on the motor movement and the scanning system. We used the code below to test the motor movement needed for the scanner. Working together helped us divide a large project into smaller problems: understanding the circuit, getting the motor to respond, and investigating distance measurements. The code shown here is a motor test, so it does not by itself read the sensor or produce a finished scan.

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

This video shows the scanner measuring an object while it moves through different angles. Our group experimented with distance sensors to measure how far away an object is. Our later Sharp infrared sensor uses reflected infrared light to produce an analog signal; the earlier ultrasonic sensor used an echo to measure distance. The NEMA 17 stepper motor turns the sensor a little at a time, so the system can collect distance readings from more than one direction instead of only scanning straight ahead.

I found that the best range for this scanner is about **10–15 cm**. At that distance, the sensor gave the clearest and most consistent readings while the motor rotated. Keeping the object in this range helps the scanner collect more useful measurements of its surroundings. A future test would compare repeated readings against a ruler at several distances and record how different surfaces affect the result. That would help us tell whether changes in the output are caused by the object moving or by variation in the sensor readings.

<video controls playsinline preload="metadata" width="100%"><source src="https://steeveenshii.github.io/3d-scanner-scan-demo.mp4" type="video/mp4">Your browser does not support the video tag.</video>


## What I learned from building the scanner

This project helped me understand how hardware and code have to work together. The Arduino sends signals, but the wiring and motor driver have to carry those signals to the motor correctly. I learned to think about the direction pin, step pin, power, and ground as separate parts of one system.

A stepper motor moves in small steps. In our motor code, pin 2 sets the direction and pin 3 sends repeated pulses. Each pulse tells the driver to move the motor another step. The 1,500 microsecond delays set the timing of those pulses. Changing the delay would change how quickly the pulses are sent, so I would test any change carefully.

## Testing and improving the design

Our first idea used a servo, but its limited range made it difficult to scan all the way around. Switching to a NEMA 17 stepper motor gave us a way to make a full rotation in controlled steps. We also learned that a distance reading depends on where the sensor is pointing and how far away the object is. For our setup, the best range was about 10–15 cm.

This project is a prototype. Taking distance readings at different angles is a step toward a 3D scan, but making a complete model would also require recording the readings with their positions and processing them. I would like to investigate how to save and display those readings and test how the result changes with different distances and step sizes.

## Reflection on teamwork and AI

Matthew Ma, Blair Wen, and I worked together on the motor and scanning system. I used AI to help me make and understand the motor code, then connected the explanation to the circuit and tested the movement. This taught me to break a bigger project into smaller parts: wire the components, make the motor move, take distance readings, and then think about how those readings could form a scan. Next time I want to document each test and its result so I can see which changes improve the scanner.


## Developing the scanner: motors, wiring, and testing

Our project began with a small scanning idea: turn a distance sensor and collect readings from different directions. A servo can sweep the sensor across a limited angle, which is useful for testing one scanning plane. We then explored a NEMA 17 stepper motor because it can rotate continuously in controlled steps. The goal was to understand motor movement and distance sensing separately before combining them into a more complete scanner.

### Troubleshooting the stepper motor

Matthew's notes document that our group spent about two classes troubleshooting the motor. During an early test, a driver produced smoke and some wire insulation melted, so the circuit was unplugged. We suspected a current-limit or wiring problem, but the damage alone did not establish the exact cause. This showed us why it is important to disconnect power before changing wiring, replace damaged parts, and check the driver's current limit and connections before another test.

The Arduino provides control signals, while the motor driver switches power to the motor coils. The motor supply and the Arduino's logic supply have different jobs. Their grounds need a shared reference, while their positive supplies stay separate. Our group also investigated the driver's SLEEP and RESET connections and replaced a faulty driver. After troubleshooting, we got one stepper motor running with a test program.

### Testing the distance sensor

The group also worked on a Sharp infrared distance sensor separately. Unlike the ultrasonic sensor we first explored, it uses reflected infrared light and produces an analog voltage. The Arduino can read that voltage, but turning it into a reliable distance requires calibration against known measurements. In our testing, about **10–15 cm** was the best range. The sensor's published range and the range that works best in our particular setup are different things.

A useful next test would be to place an object at measured distances, compare repeated readings with a ruler, and record how the readings change for different surfaces. We can then connect readings to the motor's position. A single sweep gives measurements in one plane; a complete 3D model needs additional position information and processing.

### My contribution and use of AI

I worked with Matthew Ma and Blair Wen on the scanner and motor system. I used AI to help make and understand the motor code, including which pins set the direction and send step signals. The code on this page is our motor test: it controls movement but does not itself read the distance sensor. Matthew's journal helped me revisit our group's troubleshooting and organize the process into stages. My next goal is to understand how to record each distance together with the sensor's angle and test whether repeated scans agree.


## What I would improve: cable management

If I did this project again, I would improve the cable management from the beginning. In the photo below, the motor, driver board, Arduino, and power connections have several long wires crossing the table. That made the circuit harder to follow when we were checking connections and troubleshooting.

![Our scanner motor and driver setup, with wires connecting the Arduino and stepper motors](scanner-motor-setup.jpg)

I would plan where each component goes before wiring it, use appropriately sized wires, label the connections, and group wires neatly so that power, ground, and control signals are easier to trace. I would also secure the cables away from moving motor parts and make sure they have enough slack to move without pulling on a connection. Better cable management would make the prototype easier to test, maintain, and explain to someone else. For example, labels at both ends of a wire would help me trace a connection without guessing, and grouping wires by their purpose would make it easier to find the control wires during a test. I would leave room to reach the driver and connectors, because a neat layout should still allow the circuit to be inspected and changed with the power disconnected.

The photo documents our motor and driver setup. It reminds me that the physical layout is part of the design too: even when the code is correct, loose or confusing connections can make troubleshooting take longer.
