# Level 2 — Arduino Builder

**Ages 10+ · For learners with the Level 1 (Fundamentals) certificate · 4 weeks · 12 sessions**
*Weeks 1–3: live online sessions · Week 4: in-person Build Week at the National ICT Innovation Hub, Nakawa*

In Fundamentals, your child built circuits by hand — wires and components doing fixed jobs. In Arduino Builder, they add the most powerful ingredient yet: **a programmable brain**. Your child will meet the **Arduino Uno**, a small computer called a microcontroller, and learn to tell their circuits what to do using block-based programming in TinkerCAD — the same drag-and-drop style they first met in Scratch, now controlling real electronics.

By Build Week, your child downloads their programme onto a real Arduino, wires up the hardware, and presents a working, programmed project.

**By the end of Arduino Builder, your child will be able to:**

- Recall all the Level 1 components and circuits, and use TinkerCAD confidently
- Understand binary and hexadecimal — how computers count — and why it matters
- Explain what a microcontroller is and identify the Arduino Uno's key pins
- Write block programmes using on/off (HIGH/LOW), loops, waits, if/then/else decisions and variables
- Programme a buzzer to play tones, melodies, alarms and sirens
- Move a servo motor to precise angles
- Use a motion sensor (PIR) to trigger automatic responses
- Read a temperature sensor (TMP36) and build alerts that react to hot and cold
- Build a PIN code entry system, automatic traffic lights, an intruder alarm and a weather station
- Upload their programme to a physical Arduino and present their finished project

---

## Week 1 — Recap, Binary & Hex, and Meeting the Arduino

**What your child will learn and build:** A confidence-boosting recap of Level 1, then two big new ideas. First, how computers count in binary (only 0s and 1s) and hexadecimal — your child will show numbers 0–15 on four LEDs. Then the star of the level: the Arduino itself. Your child tours its pins, and writes and simulates their very first Arduino programme — blinking a light.

**Learning objectives — your child will learn to:**
![The Arduino Uno R3 — the programmable brain of Level 2](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/arduino-uno.jpg)

*Photo: SparkFun Electronics, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Arduino_Uno_-_R3.jpg)*

![Diagram of the Arduino Uno: USB port, reset button, microcontroller chip, digital pins, analog inputs and power pins](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/arduino-pins.svg)

![Infographic: four LEDs showing 13 in binary — 1101](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/binary-leds.svg)

- Name all the Level 1 components and recall how each is used
- Rebuild familiar Level 1 circuits in TinkerCAD
- Explain that computers count in binary, and convert small numbers between decimal, binary and hexadecimal
- See how binary connects directly to electronics: on = 1, off = 0
- Explain what a microcontroller is and how it differs from a plain circuit component
- Identify the Arduino Uno's power, digital, analogue and PWM pins
- Write and simulate a first block programme: blinking an LED

**Sessions at a glance:**

- **Session 1 — Level 1 Recap:** component quiz, TinkerCAD rebuild challenges, and a preview of amazing Arduino projects.
- **Session 2 — Binary & Hexadecimal: How Computers Count:** counting with only two "fingers", and an LED binary counter.
- **Session 3 — Introduction to the Arduino:** the Scratch bridge activity, the anatomy of the Uno, and the first blink programme.


### Knowledge Check

*Source: Level 2 question banks, Days 1–3, plus Q4 written from this week's learning objectives.*

**Q1. What is a microcontroller?**
- A) A type of battery
- B) A small programmable computer on a chip
- C) A wire connector for circuits
- D) A type of resistor

<details><summary>Check your answer</summary>

**Correct answer: B** — Correct! A microcontroller is a tiny computer on a single chip — it is the Arduino's brain, reading inputs, making decisions and controlling outputs.

</details>

**Q2. Which function runs FOREVER after the Arduino starts?**
- A) setup()
- B) loop()
- C) main()
- D) repeat()

<details><summary>Check your answer</summary>

**Correct answer: B** — That's right — setup() runs once when the Arduino wakes up, then loop() repeats forever, which is how your board keeps checking its inputs and responding.

</details>

**Q3. What does digitalWrite(13, HIGH) do?**
- A) Sets pin 13 to 0V
- B) Sets pin 13 to 5V (on)
- C) Reads pin 13
- D) Resets the Arduino

<details><summary>Check your answer</summary>

**Correct answer: B** — Well done! HIGH means the pin is switched on at 5 volts — that is what makes the LED on pin 13 light up.

</details>

**Q4. What is the binary number 1010 as an ordinary (decimal) number?**
- A) 8
- B) 10
- C) 12
- D) 1010

<details><summary>Check your answer</summary>

**Correct answer: B** — Great counting! Binary 1010 = 8 + 2 = 10. Each binary digit is worth double the one before it — 1, 2, 4, 8 — so just add up the columns that hold a 1.

</details>

## Week 2 — Block Programming Fundamentals

**What your child will learn and build:** This is the core programming week. Your child learns to switch pins on and off with code, loop actions forever, and time everything precisely — building an automatic traffic light that runs itself. Then buttons become *inputs*: the Arduino starts making decisions with if/then/else logic and remembering values in variables, ending with a working **PIN code entry system** that grants or denies access, just like an ATM.

**Learning objectives — your child will learn to:**

- Use "set pin to HIGH/LOW" blocks to control LEDs
- Understand "on start" (runs once) versus "forever" (loops continuously), and use wait blocks for timing
- Control several LEDs at once, in sequence and in patterns
- Wire multiple LEDs on a breadboard with shared power rails
- Build an automated traffic light sequence with precise timing — and a pedestrian crossing button
- Read a push button as an input and respond with if/then/else logic
- Use variables to count and store values
- Build a PIN code system and use the Serial Monitor to display messages from their programme

**Sessions at a glance:**

- **Session 4 — HIGH/LOW, Loops & Multiple LED Control:** blinking patterns, alternating lights and a four-LED chase.
- **Session 5 — Automated Traffic Lights & Breadboard Mastery:** the self-running traffic light, plus a pedestrian button that forces red.
- **Session 6 — Inputs, Variables & the PIN Code System:** buttons as inputs, counting presses, and access granted or denied.


### Knowledge Check

*Source: Level 2 question banks, Days 1–4.*

**Q1. What does digitalRead() return when a button connected with a pull-down resistor is NOT pressed?**
- A) HIGH
- B) LOW
- C) 512
- D) ERROR

<details><summary>Check your answer</summary>

**Correct answer: B** — Correct — with a pull-down resistor fitted, an unpressed button reads LOW (0 volts). Pressing the button connects the pin to 5V and it reads HIGH.

</details>

**Q2. Why is a pull-down resistor used with a pushbutton?**
- A) To make the LED brighter
- B) To prevent the input pin from floating at a random voltage
- C) To slow down the button
- D) To increase current

<details><summary>Check your answer</summary>

**Correct answer: B** — Exactly! Without a pull-down resistor the input pin “floats” and picks up random electrical noise. The resistor holds it firmly at 0V until the button is pressed.

</details>

**Q3. A for loop: for(int i=0; i<6; i++). How many times does it run?**
- A) 5
- B) 6
- C) 7
- D) 4

<details><summary>Check your answer</summary>

**Correct answer: B** — Well done — the loop starts at i = 0 and keeps going while i is less than 6, so it runs for i = 0, 1, 2, 3, 4, 5: six times in total.

</details>

**Q4. What does delay(1000) do in an Arduino sketch?**
- A) Runs the programme 1000 times
- B) Pauses the programme for 1 second
- C) Speeds up the loop by 1000
- D) Delays the upload

<details><summary>Check your answer</summary>

**Correct answer: B** — That's right — delay() counts in milliseconds, and 1000 milliseconds is exactly 1 second.

</details>

## Week 3 — Sensors & Actuators: Sound, Motion & Temperature

**What your child will learn and build:** Circuits that sense the world and act on it. Your child programmes the buzzer to play real musical notes, sirens and a three-key piano; moves a servo motor to exact angles; and meets two sensors — the PIR, which detects a person moving, and the TMP36, which measures temperature. By the end of the week they can build systems that react automatically: an intruder alarm, motion-activated lights, a thermometer and a temperature alarm. Then each team chooses its Build Week project and writes its plan.

**Learning objectives — your child will learn to:**
![A Tower Pro SG90 servo motor, which moves to precise angles](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/servo-motor.jpg)

*Photo: Suyash Dwivedi, CC BY-SA 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Tower_Pro_SG90_micro_servo_motor.jpg)*

![A PIR motion sensor module — it detects a person moving](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/pir-sensor.jpg)

*Photo: Sjilla, CC BY-SA 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:PIR_motion_sensor_for_Arduino_oblique_view.jpg)*

![A TMP36 temperature sensor](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/tmp36-temperature-sensor.jpg)

*Photo: oomlout, CC BY-SA 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Temperature_Sensor_(TMP36).jpg)*

- Generate sounds at chosen frequencies and durations, and link pitch to frequency
- Create a police siren, sound effects and a tone piano, combining sound with lights
- Explain how a servo motor moves to precise angles, and wire one correctly
- Explain how a PIR sensor detects movement using infrared
- Build circuits where motion triggers a buzzer, a light or a servo
- Connect a temperature sensor, read its value and convert it to degrees Celsius
- Build threshold alerts — different responses for too hot, too cold and just right
- Choose a Build Week project and produce a written circuit and programme plan

**Sessions at a glance:**

- **Session 7 — The Piezo Buzzer: Tones, Melodies & Sound Effects:** cricket sounds, a police siren with flashing lights, and a button piano.
- **Session 8 — Servo Motors & PIR Motion Detection:** sweeping servos, button-controlled angles, and motion-triggered responses.
- **Session 9 — Temperature Sensor, Project Briefing & Group Formation:** a live thermometer, temperature alarms, the mega-quiz, and project planning.


### Knowledge Check

*Source: Level 2 question banks, Days 5–6, plus Q4 written from this week's learning objectives.*

**Q1. Higher frequency values produce:**
- A) Lower pitch sounds
- B) Higher pitch sounds
- C) Louder sounds
- D) Quieter sounds

<details><summary>Check your answer</summary>

**Correct answer: B** — Correct! Frequency is how fast the buzzer vibrates each second — more vibrations per second means a higher-pitched sound.

</details>

**Q2. What is the key difference between a servo motor and a regular DC motor?**
- A) Servo motors spin faster
- B) Servo motors move to a precise angle and hold it; DC motors spin freely
- C) Servo motors use less power
- D) Servo motors are louder

<details><summary>Check your answer</summary>

**Correct answer: B** — Spot on. A DC motor simply spins freely, but a servo is told an exact angle and holds its position there — perfect for doors, locks and robot arms.

</details>

**Q3. What does myServo.write(90) do?**
- A) Rotates servo at 90 RPM
- B) Moves servo to 90° (centre position)
- C) Sets speed to 90%
- D) Vibrates servo 90 times

<details><summary>Check your answer</summary>

**Correct answer: B** — Yes! write(90) parks the servo in the middle of its 0–180° range — the perfect starting position before you aim it anywhere else.

</details>

**Q4. How does a PIR sensor detect a person moving?**
- A) It listens for footsteps
- B) It senses changes in infrared heat from the person's body
- C) It takes a photograph of the room
- D) It measures how loud the room is

<details><summary>Check your answer</summary>

**Correct answer: B** — Exactly right! PIR stands for Passive Infrared — the sensor watches the invisible heat pattern in front of it, and when that pattern changes because someone moved, it triggers. That is how automatic lights and intruder alarms “see” you.

</details>

## Week 4 — Build Week at the National ICT Innovation Hub

**What your child will learn and build:** Everything moves from screen to reality. Your child sets up the Arduino IDE on a laptop, transfers their TinkerCAD programme to a real Arduino Uno, builds and debugs the physical circuit, constructs an enclosure — and presents the finished project to you on the final day.

**Sessions at a glance:**

- **Days 10–11 — Arduino IDE Setup, Circuit Building & Code Upload:** installing the software, uploading code to real hardware, assembling and troubleshooting the circuit, and building the enclosure.
- **Day 12 — Project Presentations & Graduation:** the family showcase, a plain-English walkthrough of each project's code, audience questions, and the Level 2 Completion Certificate ceremony — plus a preview of Level 3.

## The Build Week projects

Each team selects one of these ten projects. Every project needs a working circuit **and** a working programme running on the Arduino:

1. **Automated Changing Traffic Lights** — it knows when to change, no human required.
2. **Access PIN Code Entry System** — only the right sequence opens the gate.
3. **Tone Melody Piano** — an instrument where your child programmed every note.
4. **Police Siren with Light Effects** — alternating tones with red and blue lights in sync.
5. **PIR Intruder Alert System** — detects movement and raises the alarm automatically.
6. **Motion Activated Lights** — walk in, lights on; leave, and they turn themselves off.
7. **Motion Activated Automatic Door** — wave a hand and the door opens by itself.
8. **Simple Thermometer** — real temperature, displayed live.
9. **Temperature Alarm Circuit** — too hot or too cold, the circuit says so immediately.
10. **Simple Weather Station** — hot, moderate or cold, shown at a glance.


### Knowledge Check

*Source: Level 2 question banks, Days 10–12.*

**Q1. What is pseudocode?**
- A) Broken code that doesn't compile
- B) A secret coding language
- C) Plain English descriptions of programme logic written before actual code
- D) Code that runs on Python

<details><summary>Check your answer</summary>

**Correct answer: C** — Correct — pseudocode is your plan written in plain English before you touch real code. Planning first means fewer bugs and much less head-scratching during Build Week.

</details>

**Q2. What is the first thing to check when a circuit is not working?**
- A) Rewrite all the code
- B) Check all physical wire connections against the schematic
- C) Buy new components
- D) Change the power supply

<details><summary>Check your answer</summary>

**Correct answer: B** — That's the golden rule of debugging: check the physical connections first. Most “mystery faults” turn out to be a single loose wire.

</details>

**Q3. What are the five presentation evaluation criteria for the Build Week showcase?**
- A) Speed, accuracy, creativity, cost, size
- B) Circuit understanding, code explanation, live demo, real-world application, future vision
- C) Neatness, complexity, originality, team size, time taken
- D) Soldering, schematic, upload speed, sensor count, LED count

<details><summary>Check your answer</summary>

**Correct answer: B** — Well done — those five criteria are your presentation checklist. Cover all five at the showcase and you will shine.

</details>

**Q4. What should a good presentation dry run test?**
- A) Only the live demo
- B) Circuit explanation, code walkthrough, live demo, real-world application, and future vision — all five elements
- C) Only the slides
- D) Only the team introduction

<details><summary>Check your answer</summary>

**Correct answer: B** — Exactly — a good dry run rehearses everything: the circuit explanation, the code walkthrough, the live demo and your questions practice. It is how good presenters make the real day feel easy.

</details>


---

## How projects are judged

Showcase assessment covers five criteria, including explaining the code in plain English and demonstrating the project live — see the [Project Rubrics](Rubrics) page.

**Next step:** [Level 3 — Advanced Maker](Advanced-Maker), where your child builds genuine security and smart systems.

---

## Try it — Count to 31 on One Hand

Here is a party trick that is really a Level 2 lesson. Hold up one hand, fingers stretched out. Each finger is one binary digit: finger down = 0, finger up = 1. Your thumb is worth 1, then 2, 4, 8 and 16. By choosing which fingers are up, one hand can show **every number from 0 to 31** — try 13 (16's neighbour: 8 + 4 + 1) and then 27.

Then take it one step further, the way a programmer would. On paper, plan an **automatic night light** in plain-English pseudocode:

- What is the input? (a light sensor reading)
- What is the decision? (IF the reading is below your chosen level…)
- What is the output? (…THEN switch the LED on, ELSE switch it off)

That input → decision → output pattern is exactly how the PIR alarms and temperature alerts in this level work — and if you have a free TinkerCAD account, you can build and simulate the real thing.
