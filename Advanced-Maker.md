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

## Week 2 — Motion, Proximity & Alarm Systems

**What your child will learn and build:** The core of any security system: detecting people and responding. Your child tunes a PIR motion sensor, measures distance with sound using an ultrasonic sensor, and builds a laser trip wire — break the beam and the alarm fires. They also learn a professional coding technique, organising their alarm into clear states (armed, triggered, cooling down) so it behaves reliably, and finish by combining all three sensors into one integrated alarm panel with an arm/disarm button.

**Learning objectives — your child will learn to:**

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

## Week 3 — Access Control: Keypad, RFID & Smart Lock Systems

**What your child will learn and build:** The final piece of a real security system: proving who you are. Your child programmes a keypad lock with a secret password, attempt counting and a lockout after three wrong tries — then adds RFID, tapping cards and key fobs to grant or deny entry. The week's challenge combines both: a **dual-factor lock** that opens only when a valid card is scanned *and* the correct code is entered — the physical version of the two-factor security used by banks. Teams then choose their Build Week project and complete their circuit plan and code outline.

**Learning objectives — your child will learn to:**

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

## How projects are judged

Advanced Maker presentations are assessed on six criteria — including how reliable the system is across repeated tests, and whether your child can spot a weakness in their own security system and propose a fix. See the [Project Rubrics](Rubrics) page for the full scoring guide.