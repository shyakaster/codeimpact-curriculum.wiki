# Level 3 — Advanced Maker

**Ages 12+ · For learners with the Level 2 (Arduino Builder) certificate · 4 weeks · 12 sessions**
*Weeks 1–3: live online sessions · Week 4: in-person Build Week at the National ICT Innovation Hub, Nakawa*

Advanced Maker is the most advanced level of the Code Impact journey. Your child takes everything from Fundamentals (components) and Arduino Builder (programming) and channels it into **sophisticated, real-world systems** — the kind genuinely installed in homes, offices and schools.

The level has three big themes: **advanced displays** (7-segment counters, shift registers and RGB light matrices), **detection and alarms** (motion, distance and laser trip wires), and **access control** (keypad passwords and RFID card entry — the technology behind hotel key cards and office door systems). It ends with the ultimate challenge on offer: building an Arduino from its individual chips.

**By the end of Advanced Maker, your child will be able to:**

- Drive 7-segment displays to show numbers and countdown timers
- Use a shift register chip to control many outputs from just a few Arduino pins
- Create colour patterns and animations on an RGB LED matrix
- Detect human presence with a PIR motion sensor and trigger security responses
- Measure distance with an ultrasonic sensor and build proximity alarms and tracking systems
- Build a laser trip wire alarm
- Programme a 4×4 keypad for password-based access control
- Read RFID cards and key fobs and check them against an authorised list
- Combine keypad, RFID, a servo lock and a screen into one complete access control system
- Understand the chip at the heart of the Arduino — and assemble a bare-bones Arduino themselves

---

## Week 1 — Advanced Displays: 7-Segment, Shift Registers & RGB Matrices

**What your child will learn and build:** Displays get serious. Your child wires a 7-segment display (the number display on clocks and scoreboards) and writes the code that forms each digit themselves — no shortcuts. Then they meet the shift register, a clever chip that controls 8 outputs using only 3 Arduino pins, and finish the week lighting up an 8×8 RGB matrix: 64 coloured LEDs making patterns, scrolling messages and a rainbow chase.

**Learning objectives — your child will learn to:**
![A 7-segment display lit up on a breadboard](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/7-segment-display.jpg)

*Photo: RetroEditor, CC BY-SA 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:LED-7-Segment-Display.jpg)*

![A 74HC595 shift register chip — 8 outputs from 3 pins](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/shift-register.jpg)

*Photo: oomlout, CC BY-SA 2.0, via [Flickr](https://www.flickr.com/photos/33504192@N00/3632082991)*

![An 8x8 LED matrix module](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/rgb-led-matrix.jpg)

*Photo: oomlout, CC BY-SA 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:8x8_Bicolour_LED_Matrix.jpg)*

- Explain how a 7-segment display forms digits from seven individual segments
- Wire a display to the Arduino and write a lookup table that maps digits to segment patterns
- Build a countdown timer and an electronic die on the display
- Explain how a shift register expands the Arduino's outputs, and send data to one
- Control a bar graph and a 7-segment display through the shift register, freeing up pins
- Explain how an RGB LED matrix works and how rapid scanning makes all its LEDs appear lit at once
- Programme colour sequences, patterns and animations on the matrix
- Work fluently with binary numbers to encode patterns

**Sessions at a glance:**

- **Session 1 — 7-Segment Displays: Counting Without a Library:** wiring the display, the segment code table, countdown timer and electronic die.
- **Session 2 — The Shift Register: Expanding Arduino Output Pins:** 8 outputs from 3 pins, binary counting across LEDs, and a challenge to chain two chips for 16 outputs.
- **Session 3 — RGB LED Matrix: Colour Patterns & Light Shows:** solid colours, checkerboards, scrolling messages and the rainbow chase.


### Knowledge Check

**Q1. A shift register lets the Arduino control 8 outputs using only how many Arduino pins?**
- A) 1
- B) 2
- C) 3
- D) 8

<details><summary>Check your answer</summary>

**Correct answer: C** — Correct — just 3 pins (data, clock and latch) can run 8 outputs. That is why shift registers are known as pin-savers!

</details>

**Q2. How does a 7-segment display show all the different digits?**
- A) It has a tiny television screen inside
- B) It lights different combinations of its seven segments
- C) It spins a wheel of printed numbers
- D) It uses seven different colours of light

<details><summary>Check your answer</summary>

**Correct answer: B** — Exactly! Each digit is a pattern — light the right combination of segments and you can form any number from 0 to 9. You even wrote the lookup table yourself this week.

</details>

**Q3. If you chain two shift registers together, how many outputs can you control?**
- A) 8
- B) 10
- C) 16
- D) 24

<details><summary>Check your answer</summary>

**Correct answer: C** — Well done — every extra shift register adds 8 more outputs, so two chips give you 16, all from the same 3 Arduino pins.

</details>

**Q4. An LED matrix lights its LEDs in very fast turns, yet the whole picture looks steady and complete. Why?**
- A) The LEDs never actually turn off
- B) Our eyes blend the rapid scanning into a steady image
- C) The matrix remembers the picture by itself
- D) It uses special slow LEDs

<details><summary>Check your answer</summary>

**Correct answer: B** — That's it! The scanning happens so quickly that your eyes cannot catch the flicker — all 64 LEDs appear to be lit at once.

</details>

## Week 2 — Motion, Proximity & Alarm Systems

**What your child will learn and build:** The core of any security system: detecting people and responding. Your child tunes a PIR motion sensor, measures distance with sound using an ultrasonic sensor, and builds a laser trip wire — break the beam and the alarm fires. They also learn a professional coding technique, organising their alarm into clear states (armed, triggered, cooling down) so it behaves reliably, and finish by combining all three sensors into one integrated alarm panel with an arm/disarm button.

**Learning objectives — your child will learn to:**
![An HC-SR04 ultrasonic sensor — it measures distance with sound](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/ultrasonic-sensor.jpg)

*Photo: SparkFun, CC BY 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:SparkFun_HC-SR04_Ultrasonic-Sensor_13959-01a.jpg)*

![A mini laser diode module, used for the trip wire alarm](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/laser-module.jpg)

*Photo: Robert Howie, CC BY-SA 2.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Laser_Diode_Module.jpg)*

![An LDR light sensor — it detects the laser beam breaking](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/ldr-light-sensor.jpg)

*Photo: Suyash Dwivedi, CC BY-SA 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:25mm_light-dependent_resistor_(LDR)_(1).jpg)*

- Explain how a PIR sensor detects a moving person's heat signature
- Tune a PIR sensor's sensitivity and timing
- Build a motion-activated alarm with armed, triggered and cooldown states — without the programme freezing
- Calculate distance from an ultrasonic sensor's echo timing
- Build a proximity alarm that triggers at a set distance
- Build a laser trip wire alarm using a laser and a light sensor
- Combine several sensors into one system with logical rules for when the alarm sounds
- Organise growing code into named functions, and add a master arm/disarm button with sound feedback

**Sessions at a glance:**

- **Session 4 — PIR Motion Sensor: Detecting Human Presence:** how PIR works, tuning it, and a state-based motion alarm with a status display.
- **Session 5 — Ultrasonic Sensor & Laser Trip Wire:** a live distance meter, a proximity alarm, a servo sentry that turns towards movement, and the laser trip wire.
- **Session 6 — Alarm System Integration & Code Architecture:** all sensors in one panel, beep codes for arm and disarm, and an entry-delay countdown.


### Knowledge Check

**Q1. How does an ultrasonic sensor measure the distance to an object?**
- A) It stretches out a tiny tape measure
- B) It times how long its sound pulse takes to bounce back
- C) It measures how loud the echo sounds
- D) It shines a laser at the object

<details><summary>Check your answer</summary>

**Correct answer: B** — Correct! The sensor works out distance from the echo's travel time. It is the same trick bats use to “see” in the dark.

</details>

**Q2. In a laser trip wire alarm, what detects that the beam has been broken?**
- A) A light sensor that watches the beam
- B) A sound sensor listening for the laser
- C) The laser module itself
- D) A camera above the door

<details><summary>Check your answer</summary>

**Correct answer: A** — Exactly — the light sensor stares at the laser spot all the time. When someone crosses the beam, the light level suddenly drops and the alarm knows.

</details>

**Q3. Why do we organise an alarm programme into states such as ARMED, TRIGGERED and COOLDOWN?**
- A) To make the code as long as possible
- B) So the alarm always knows what it should be doing and behaves reliably, without freezing
- C) To use up more of the Arduino's memory
- D) States are only there to look neat

<details><summary>Check your answer</summary>

**Correct answer: B** — Well done! States keep your system organised — the programme always knows its current job, so it never freezes and never misses an intruder.

</details>

**Q4. How does a PIR sensor notice a person entering a room?**
- A) It hears their footsteps
- B) It feels the floor vibrate
- C) It detects the person's infrared heat signature moving
- D) It watches for shadows

<details><summary>Check your answer</summary>

**Correct answer: C** — Right again! Your body gives off infrared heat, and the PIR watches for that heat pattern changing as you move — the same sensor you first met in Level 2, now tuned like a professional.

</details>

## Week 3 — Access Control: Keypad, RFID & Smart Lock Systems

**What your child will learn and build:** The final piece of a real security system: proving who you are. Your child programmes a keypad lock with a secret password, attempt counting and a lockout after three wrong tries — then adds RFID, tapping cards and key fobs to grant or deny entry. The week's challenge combines both: a **dual-factor lock** that opens only when a valid card is scanned *and* the correct code is entered — the physical version of the two-factor security used by banks. Teams then choose their Build Week project and complete their circuit plan and code outline.

**Learning objectives — your child will learn to:**
![A 4x4 membrane keypad for password entry](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/4x4-keypad.jpg)

*Photo: Goga504, CC BY-SA 4.0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Keypad_arduino.jpg)*

![An RFID-RC522 reader module — tap a card to check who it is](https://raw.githubusercontent.com/shyakaster/codeimpact-curriculum/main/images/rfid-reader.jpg)

*Photo: JrawX, CC0, via [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:RFID-RC522.jpg)*

- Explain how a keypad's rows and columns detect which key was pressed
- Use the Keypad library to build a password entry system with masked entry on a screen
- Add a change-password function and a lockout after repeated wrong attempts
- Explain how RFID works — cards powered by the reader's radio field, no battery needed
- Wire an RFID reader and read a card's unique ID
- Build card-based access that checks IDs against an authorised list, with clear granted/denied feedback
- Build a dual-factor system combining card and code
- Produce a complete circuit plan and code outline for their Build Week project, with a first simulated prototype

**Sessions at a glance:**

- **Session 7 — The 4×4 Keypad: Password Entry & Access Logic:** the keypad lock, masked password entry, and the three-strikes lockout.
- **Session 8 — RFID: Contactless Smart Card Access:** scanning card IDs, single and multi-card access lists, and the dual-factor challenge.
- **Session 9 — Project Briefing, Circuit Planning & Group Formation:** the mega-review quiz, project showcase, team formation, circuit diagrams and code planning.


### Knowledge Check

**Q1. How does a 4×4 keypad know exactly which key you pressed?**
- A) Every key has its own separate wire to the Arduino
- B) Each key connects one row to one column, and the Arduino scans the rows and columns to find the crossing
- C) It has a tiny camera watching your finger
- D) The keys all weigh different amounts

<details><summary>Check your answer</summary>

**Correct answer: B** — Correct! Sixteen keys need only eight pins, because every key lives at the crossing of one row and one column — clever scanning does the rest.

</details>

**Q2. Where does an RFID card get the power it needs to answer the reader?**
- A) From a small battery hidden inside the card
- B) From the reader's radio field
- C) From the Arduino's USB cable
- D) It does not need any power at all

<details><summary>Check your answer</summary>

**Correct answer: B** — Amazing but true — the reader's radio waves give the card just enough energy to wake up and reply with its unique ID. No battery needed!

</details>

**Q3. Your keypad lock locks out after three wrong password attempts. Why is that a good security feature?**
- A) It makes the lock work faster
- B) It stops an attacker guessing the code by trying over and over again
- C) It saves the battery
- D) It makes the warning beep louder

<details><summary>Check your answer</summary>

**Correct answer: B** — Exactly — a lockout means a guesser gets only three tries before the system shuts them out. Real phones and banking apps protect you in the same way.

</details>

**Q4. What makes the dual-factor lock stronger than a lock that uses only an RFID card?**
- A) It checks the card twice
- B) It needs two different proofs of identity: a valid card AND the correct code
- C) It has a much louder alarm
- D) It uses a bigger servo motor

<details><summary>Check your answer</summary>

**Correct answer: B** — Spot on! Something you have (the card) plus something you know (the code) — that is the same two-factor idea banks use to keep accounts safe.

</details>

## Week 4 — Advanced Build Week at the National ICT Innovation Hub

**What your child will learn and build:** Three intensive days turning plans into a polished, working system. Your child wires their circuit module by module (testing each part before combining them — the professional way), merges their code into one programme, debugs the inevitable integration gremlins with mentor support, builds the enclosure, and rehearses. On the final day they present a genuinely impressive system to family and the wider Code Impact community, field technical questions from the instructors, and graduate with the Level 3 Completion Certificate.

**Sessions at a glance:**

- **Day 10 — Systems Integration & Library Setup:** installing and testing all software libraries, staged wiring, and testing each module on its own.
- **Day 11 — Code Integration, Debugging & Final Assembly:** one unified programme, integration debugging, enclosure building and a full end-to-end system test.
- **Day 12 — Project Presentations & Graduation:** live demonstrations, code walkthroughs, technical Q&A, and the Level 3 certificate ceremony.

## The Build Week projects

Each team selects one of these eight projects (all adapted from the *Arduino Project Handbook*):

1. **Electronic Combination Lock** — the correct keypad sequence turns a servo to unlock; three wrong tries trigger a lockout.
2. **RFID Smart Door Entry** — tap a card and the door knows who you are; unknown cards are turned away.
3. **Dual-Factor Security Lock** — card *and* code, because one layer is never enough. The most secure project in the level.
4. **PIR + Ultrasonic Intruder Alarm** — two sensors, one alarm panel, with keypad arm/disarm.
5. **Laser Security Perimeter Alarm** — three laser beams guard a corridor; break one and the system names the zone.
6. **Servo Sentry Tracking System** — it detects movement, then turns to follow it.
7. **Rainbow LED Art Display** — a programmable wall of light, including a Ugandan flag design.
8. **Build Your Own Arduino (capstone)** — your child doesn't use the board; they *build* the board, assembling an Arduino from its bare microcontroller chip and supporting components.


### Knowledge Check

**Q1. During Build Week, why do we wire and test one module at a time before combining everything?**
- A) It uses less wire
- B) A fault is much easier to find in one small part than in the whole finished system
- C) It makes the enclosure lighter
- D) The Arduino refuses to work any other way

<details><summary>Check your answer</summary>

**Correct answer: B** — That's the professional way! Test each part while the system is small, and integration becomes a matter of small fixes instead of one big mystery fault.

</details>

**Q2. What is the best plan for the final day of Build Week?**
- A) Present first, then finish building afterwards
- B) Finish and test the whole system, rehearse the presentation, then present
- C) Write the code while the audience watches
- D) Skip testing to save time for decorating

<details><summary>Check your answer</summary>

**Correct answer: B** — Correct — a fully tested system and a rehearsed team make presentation day feel easy. Never let the audience be your first test!

</details>

**Q3. In the Advanced Maker showcase, which of these is one of the six things your project is judged on?**
- A) How expensive your components were
- B) Security analysis — spotting a weakness in your own system and proposing a fix
- C) How fast you can type code
- D) The colour of your enclosure

<details><summary>Check your answer</summary>

**Correct answer: B** — Exactly! Thinking like a security expert about your own system is one of the six Advanced Maker criteria — you can see all six on the Project Rubrics page.

</details>

**Q4. What do you receive when you complete Advanced Maker?**
- A) The Level 3 Completion Certificate
- B) A free Arduino to take home
- C) A gold medal
- D) Nothing — the level just ends

<details><summary>Check your answer</summary>

**Correct answer: A** — That's right — the Level 3 Completion Certificate, awarded at the graduation ceremony after your final presentation. It marks the end of the full Code Impact journey — congratulations, Advanced Maker!

</details>

## How projects are judged

Advanced Maker presentations are assessed on six criteria — including how reliable the system is across repeated tests, and whether your child can spot a weakness in their own security system and propose a fix. See the [Project Rubrics](Rubrics) page for the full scoring guide.

---

## Try it — The Home Security Audit

Advanced Maker is about real systems, so try designing one on paper. Walk around your home (with a parent's permission) and list its entry points — doors, windows, the gate. For each one, decide which sensor from this level fits best, and why:

- **PIR motion sensor** — spots a person moving in a room or corridor
- **Ultrasonic sensor** — watches a gap or driveway and measures how close something gets
- **Laser trip wire** — guards one straight line, like a doorway or a path

Then finish with the dual-factor challenge: design, on paper, a locker that opens only with **a card AND a code**. Draw the parts (reader, keypad, servo lock), and write down what the system should do on a wrong card, a wrong code, and three wrong codes in a row. That is a genuine Level 3 design task — bring your plan to your next session.
