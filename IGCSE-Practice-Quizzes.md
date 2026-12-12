# IGCSE Practice Quizzes

**Five multiple-choice questions on each of the ten Cambridge topics — IGCSE (0478) and O Level (2210)**

Try each question before you open the answer. These quizzes cover the whole syllabus, so they are also a quick diagnostic: the topics where you drop marks are the topics to revise first. They go with our [IGCSE & O Level Computer Science coaching](IGCSE-Computer-Science) page.

---

## Topic 1 — Data Representation

**Q1. What is the denary number 45 in binary?**
- A) 0010 1100
- B) 0010 1101
- C) 0011 0101
- D) 0010 1110

<details><summary>Check your answer</summary>

**Correct answer: B** — 45 = 32 + 8 + 4 + 1, so the 32, 8, 4 and 1 columns hold a 1: 0010 1101.

</details>

**Q2. What is the hexadecimal value of the binary number 1111 1010?**
- A) AF
- B) F9
- C) FA
- D) EA

<details><summary>Check your answer</summary>

**Correct answer: C** — Split the binary into two groups of four: 1111 = F and 1010 = A, giving FA.

</details>

**Q3. A black-and-white image uses 1 bit per pixel. How many bytes are needed to store a 16 × 16 pixel image?**
- A) 256 bytes
- B) 128 bytes
- C) 16 bytes
- D) 32 bytes

<details><summary>Check your answer</summary>

**Correct answer: D** — 16 × 16 = 256 pixels = 256 bits. Divide by 8 bits per byte: 32 bytes.

</details>

**Q4. A mono sound clip is sampled at 44,100 samples per second with a sample resolution of 16 bits. What is the file size of a 2-second clip?**
- A) 705,600 bits
- B) 1,411,200 bits
- C) 88,200 bits
- D) 2,822,400 bits

<details><summary>Check your answer</summary>

**Correct answer: B** — File size = sample rate × sample resolution × duration = 44,100 × 16 × 2 = 1,411,200 bits.

</details>

**Q5. Which character set can represent text from many different world languages, using a variable number of bytes per character?**
- A) ASCII
- B) BCD
- C) Unicode
- D) Hexadecimal

<details><summary>Check your answer</summary>

**Correct answer: C** — Unicode was designed to cover the characters of the world's languages; ASCII only covers a small, mainly English, character set.

</details>

---

## Topic 2 — Data Transmission

**Q1. In serial transmission, how are the bits of data sent?**
- A) All at the same time along several wires
- B) One after another along a single wire
- C) In both directions at once
- D) Only when the receiver asks

<details><summary>Check your answer</summary>

**Correct answer: B** — Serial sends bits one at a time down a single channel; parallel sends several bits simultaneously along multiple wires.

</details>

**Q2. Which transmission method allows data to travel in both directions at the same time?**
- A) Simplex
- B) Half-duplex
- C) Serial
- D) Full-duplex

<details><summary>Check your answer</summary>

**Correct answer: D** — Full-duplex allows simultaneous two-way communication, like a phone call. Half-duplex allows both directions but only one at a time; simplex is one direction only.

</details>

**Q3. A parity check may fail to detect an error when…**
- A) exactly one bit has changed
- B) two bits have changed
- C) no bits have changed
- D) the parity bit itself is checked

<details><summary>Check your answer</summary>

**Correct answer: B** — If two bits flip, the number of 1 bits keeps the same parity, so the check passes even though the data is wrong. This is parity's known weakness.

</details>

**Q4. In ARQ (Automatic Repeat Request), what happens if the receiver detects an error, or the data does not arrive before the timeout?**
- A) The receiver corrects the data itself
- B) The connection is closed permanently
- C) The receiver asks for the data to be retransmitted
- D) The checksum is ignored

<details><summary>Check your answer</summary>

**Correct answer: C** — ARQ relies on acknowledgements: if the receiver finds an error it does not acknowledge the data, and the sender transmits it again.

</details>

**Q5. Why is serial transmission usually preferred to parallel transmission over long distances?**
- A) Serial cables are always cheaper to repair
- B) Parallel data suffers from skew — bits sent together arrive at different times
- C) Serial transmission cannot lose data
- D) Parallel transmission only works inside a computer case

<details><summary>Check your answer</summary>

**Correct answer: B** — Over long distances the bits travelling along parallel wires drift out of step (skew), so they can no longer be read as one value. Serial avoids the problem.

</details>

---

## Topic 3 — Hardware

**Q1. Which part of the computer carries out the fetch–execute cycle?**
- A) RAM
- B) The CPU (Central Processing Unit)
- C) The hard disk drive
- D) The power supply

<details><summary>Check your answer</summary>

**Correct answer: B** — The CPU repeatedly fetches an instruction from memory, decodes it and executes it — millions to billions of times per second.

</details>

**Q2. Which CPU register holds the address of the next instruction to be fetched?**
- A) The Accumulator
- B) The Memory Data Register
- C) The Current Instruction Register
- D) The Program Counter

<details><summary>Check your answer</summary>

**Correct answer: D** — The Program Counter always points at the next instruction; its value is copied to the Memory Address Register at the start of each cycle.

</details>

**Q3. Which of these is an input device?**
- A) Microphone
- B) Monitor
- C) Speaker
- D) Printer

<details><summary>Check your answer</summary>

**Correct answer: A** — A microphone sends data into the computer. Monitors, speakers and printers are all output devices — they present data to the user.

</details>

**Q4. Which storage device is non-volatile and has no moving parts?**
- A) RAM
- B) Hard disk drive (HDD)
- C) Solid state drive (SSD)
- D) Cache memory

<details><summary>Check your answer</summary>

**Correct answer: C** — An SSD stores data in flash memory chips: it keeps data without power (non-volatile) and has nothing that spins or moves, unlike an HDD.

</details>

**Q5. A temperature sensor in a greenhouse produces an analogue signal. Which device converts it so the microprocessor can use it?**
- A) An actuator
- B) A DAC (digital-to-analogue converter)
- C) A hard disk
- D) An ADC (analogue-to-digital converter)

<details><summary>Check your answer</summary>

**Correct answer: D** — Computers work with digital values, so an ADC converts the sensor's continuously varying analogue signal into digital data. A DAC does the reverse job.

</details>

---

## Topic 4 — Software

**Q1. What is the main job of an operating system?**
- A) To translate programs into machine code
- B) To manage the computer's hardware and provide a platform for other software
- C) To check documents for spelling errors
- D) To connect the computer to the internet

<details><summary>Check your answer</summary>

**Correct answer: B** — The operating system manages memory, files, devices and users, provides the user interface, and lets application software run.

</details>

**Q2. A compiler…**
- A) translates and executes a program one line at a time
- B) converts analogue signals to digital
- C) translates the whole source code into machine code before the program is run
- D) only works with assembly language

<details><summary>Check your answer</summary>

**Correct answer: C** — A compiler translates the entire program first, producing an executable file. An interpreter translates and executes line by line instead.

</details>

**Q3. Which of these is utility software?**
- A) Antivirus software
- B) A word processor
- C) A web browser
- D) A spreadsheet

<details><summary>Check your answer</summary>

**Correct answer: A** — Utilities are small programs that maintain and protect the computer — antivirus, defragmentation, compression and backup tools. The others are application software.

</details>

**Q4. Before the CPU can execute a program written in a high-level language, the program must be translated into…**
- A) pseudocode
- B) machine code
- C) a flowchart
- D) hexadecimal

<details><summary>Check your answer</summary>

**Correct answer: B** — The CPU can only execute machine code (binary instructions). Translators — compilers, interpreters and assemblers — exist to produce it.

</details>

**Q5. Software written for one customer's exact requirements, and no one else's, is called…**
- A) off-the-shelf software
- B) open source software
- C) generic software
- D) bespoke software

<details><summary>Check your answer</summary>

**Correct answer: D** — Bespoke software is tailor-made for a single user or organisation: a perfect fit, but expensive and slow to develop compared with off-the-shelf packages.

</details>

---

## Topic 5 — The Internet and Its Uses

**Q1. The Domain Name Service (DNS) is used to…**
- A) encrypt web pages
- B) convert a domain name (such as a website's address) into its IP address
- C) store a user's browsing history
- D) speed up a computer's processor

<details><summary>Check your answer</summary>

**Correct answer: B** — When you type a web address, a DNS server looks up the matching IP address so your browser knows which server to contact.

</details>

**Q2. Which protocol transfers web pages securely, encrypting the data between browser and server?**
- A) FTP
- B) SMTP
- C) HTTPS
- D) POP3

<details><summary>Check your answer</summary>

**Correct answer: C** — HTTPS is HTTP with encryption (SSL/TLS) added. FTP moves files, and SMTP and POP3 are email protocols.

</details>

**Q3. A cookie is…**
- A) a small text file a website stores on the user's computer
- B) a type of computer virus
- C) a part of the computer's firewall
- D) a backup copy of a web page

<details><summary>Check your answer</summary>

**Correct answer: A** — Cookies remember things like login sessions and preferences. They are data files, not programs — but they can be used to track browsing habits.

</details>

**Q4. A digital certificate is used to…**
- A) prove the identity of a website and enable a secure connection
- B) guarantee a website loads quickly
- C) store the user's passwords
- D) show that a website has no advertisements

<details><summary>Check your answer</summary>

**Correct answer: A** — Certificates are issued by trusted certificate authorities and confirm that a website is genuinely who it claims to be, so the browser can set up an encrypted connection.

</details>

**Q5. In a blockchain, transaction data is stored…**
- A) on one central server owned by a bank
- B) only on the computer of the person who made the payment
- C) in blocks linked together and copied across many computers in the network
- D) in a single spreadsheet

<details><summary>Check your answer</summary>

**Correct answer: C** — A blockchain is a distributed ledger: every block links to the one before it, and copies are held across the network, which makes past records very hard to alter.

</details>

---

## Topic 6 — Automated and Emerging Technologies

**Q1. Every automated system follows the same three stages, in order. They are…**
- A) sensor, printer, screen
- B) input, process, output
- C) keyboard, CPU, monitor
- D) save, load, print

<details><summary>Check your answer</summary>

**Correct answer: B** — Sensors provide the input, a microprocessor processes it (usually by comparing it with pre-set values), and actuators or other devices produce the output.

</details>

**Q2. Which is an advantage of using robots on a factory production line?**
- A) They can work consistently on repetitive tasks without tiring
- B) They make creative decisions like experienced workers
- C) They never need maintenance
- D) They are always cheap to buy

<details><summary>Check your answer</summary>

**Correct answer: A** — Robots don't get tired, bored or injured by repetitive work, and they repeat tasks with consistent accuracy. They do, however, need maintenance and can be expensive to install.

</details>

**Q3. In an automated greenhouse system, the microprocessor compares the sensor readings with…**
- A) yesterday's weather forecast
- B) readings from other greenhouses
- C) pre-set values stored in the system
- D) the time of day only

<details><summary>Check your answer</summary>

**Correct answer: C** — The system acts when a reading falls outside its pre-set range — for example, switching on heaters if the temperature drops below the stored minimum.

</details>

**Q4. Which statement best describes Artificial Intelligence (AI)?**
- A) Any program that uses a sensor
- B) Software that simulates human intelligence, for example learning from data or recognising speech
- C) A robot with arms and legs
- D) A faster type of microprocessor

<details><summary>Check your answer</summary>

**Correct answer: B** — AI is about machines performing tasks that normally need human intelligence — learning, reasoning, recognising patterns, images and speech. AI does not have to involve a robot at all.

</details>

**Q5. Which is a disadvantage of introducing an automated system?**
- A) It reduces human error
- B) It can work 24 hours a day
- C) It is more accurate than manual methods
- D) It can be expensive to set up, and staff may lose jobs or need retraining

<details><summary>Check your answer</summary>

**Correct answer: D** — Automation usually costs a lot to install and maintain, and it changes people's jobs — both points examiners expect you to be able to discuss, not just the benefits.

</details>

---

## Topic 7 — Algorithm Design and Problem-Solving

**Q1. In a flowchart, which symbol is used for a decision?**
- A) A rectangle
- B) A parallelogram
- C) A diamond
- D) A terminator (rounded rectangle)

<details><summary>Check your answer</summary>

**Correct answer: C** — The diamond holds a question with two exits (Yes/No). Rectangles are processes, parallelograms are input/output, and terminators mark the start and end.

</details>

**Q2. Test data that sits right at the edge of the acceptable range is called…**
- A) normal data
- B) abnormal data
- C) extreme (boundary) data
- D) live data

<details><summary>Check your answer</summary>

**Correct answer: C** — Extreme/boundary data tests the exact limits — for example, testing a mark of 0 and a mark of 100 in a system that accepts marks from 0 to 100.

</details>

**Q3. A trace table is used to…**
- A) record how the values of variables change as an algorithm is followed step by step
- B) draw the screens of a program
- C) store data permanently for a database
- D) convert a flowchart into code automatically

<details><summary>Check your answer</summary>

**Correct answer: A** — Each row of a trace table is one step through the algorithm, and each column is a variable (plus any output). Trace tables find logic errors and show an algorithm's purpose.

</details>

**Q4. A linear search finds an item by…**
- A) repeatedly halving the list
- B) checking items one by one from the start until the item is found or the list ends
- C) sorting the list first
- D) jumping straight to the middle item

<details><summary>Check your answer</summary>

**Correct answer: B** — Linear search is simple and works on any list, sorted or not. Halving the list describes binary search, which needs sorted data.

</details>

**Q5. A program only accepts a month number from 1 to 12. Checking an input against this rule is a…**
- A) length check
- B) type check
- C) presence check
- D) range check

<details><summary>Check your answer</summary>

**Correct answer: D** — A range check makes sure a value lies between a minimum and a maximum. (A check that a value comes from a fixed list of allowed values is called a lookup check.)

</details>

---

## Topic 8 — Programming

**Q1. Which loop is the best choice when the number of repetitions is known in advance?**
- A) WHILE … DO … ENDWHILE
- B) REPEAT … UNTIL
- C) FOR … TO … NEXT
- D) IF … THEN … ELSE

<details><summary>Check your answer</summary>

**Correct answer: C** — A FOR loop counts through a fixed number of repetitions. WHILE and REPEAT loops are condition-controlled — you use them when you don't know in advance how many times the loop will run.

</details>

**Q2. What does the pseudocode statement `Score ← Score + 1` do?**
- A) Tests whether Score is greater than 1
- B) Declares a constant called Score
- C) Increases the value stored in Score by 1
- D) Outputs the value of Score

<details><summary>Check your answer</summary>

**Correct answer: C** — The new value of Score is worked out from its old value, then stored back. This pattern is called **counting** — examiners look for it constantly.

</details>

**Q3. An array is declared as `DECLARE Names : ARRAY[1:10] OF STRING`. The numbers 1 and 10 are…**
- A) the first and last names stored
- B) the lower and upper bounds — the range of the array's indexes
- C) two variables
- D) the number of dimensions

<details><summary>Check your answer</summary>

**Correct answer: B** — The array has ten elements, reached through the indexes 1 to 10. Each element holds one STRING.

</details>

**Q4. Which data type is most suitable for storing whether a door is open or closed, as TRUE or FALSE?**
- A) INTEGER
- B) REAL
- C) STRING
- D) BOOLEAN

<details><summary>Check your answer</summary>

**Correct answer: D** — BOOLEAN stores exactly two possible values, TRUE or FALSE — perfect for anything that can only be in one of two states.

</details>

**Q5. A function differs from a procedure because a function…**
- A) cannot take parameters
- B) always returns a value to the main program
- C) can only be run once
- D) is written in machine code

<details><summary>Check your answer</summary>

**Correct answer: B** — Both can take parameters, but a function returns a value (declared with RETURNS), while a procedure carries out a task without returning one.

</details>

---

## Topic 9 — Databases

**Q1. In a database table, each row represents one…**
- A) field
- B) file
- C) record
- D) primary key

<details><summary>Check your answer</summary>

**Correct answer: C** — A record is one complete set of data about a single person or thing. The columns are the fields, and the whole collection of records forms the file (table).

</details>

**Q2. A primary key must be…**
- A) a number
- B) unique for every record in the table
- C) the first field in the table
- D) the longest field

<details><summary>Check your answer</summary>

**Correct answer: B** — The primary key identifies each record, so no two records may share the same value — that's why things like student IDs and product codes are used.

</details>

**Q3. Which SQL query lists the names of all students older than 15, in alphabetical order?**
- A) `SELECT Age FROM Students WHERE Name > 15`
- B) `GET Name FROM Students IF Age > 15`
- C) `SELECT Name FROM Students WHERE Age > 15 ORDER BY Name`
- D) `DELETE Name FROM Students WHERE Age > 15`

<details><summary>Check your answer</summary>

**Correct answer: C** — SELECT chooses the field, FROM the table, WHERE the condition, and ORDER BY the sorting. (Note the examiner's trap: in a database, the data type for names is "text", not "string".)

</details>

**Q4. Which field data type is most suitable for storing a telephone number such as 0712 345 678?**
- A) Integer
- B) Real
- C) Boolean
- D) Text

<details><summary>Check your answer</summary>

**Correct answer: D** — Phone numbers start with a 0 (which an integer would drop) and are never used in calculations, so they are stored as text — a classic exam trap.

</details>

**Q5. Which SQL query counts how many records are in the Students table?**
- A) `SELECT SUM(*) FROM Students`
- B) `SELECT COUNT(*) FROM Students`
- C) `SELECT TOTAL FROM Students`
- D) `COUNT Students`

<details><summary>Check your answer</summary>

**Correct answer: B** — COUNT counts records; SUM adds up the values in a numeric field. Both can be combined with a WHERE condition.

</details>

---

## Topic 10 — Boolean Logic

**Q1. The output of an AND gate is 1 only when…**
- A) at least one input is 1
- B) the inputs are different
- C) both inputs are 1
- D) both inputs are 0

<details><summary>Check your answer</summary>

**Correct answer: C** — AND needs both inputs to be 1. If either input is 0, the output is 0.

</details>

**Q2. Which gate produces an output of 1 when its two inputs are different?**
- A) XOR
- B) AND
- C) NAND
- D) NOR

<details><summary>Check your answer</summary>

**Correct answer: A** — XOR (exclusive OR) gives 1 for inputs 0,1 and 1,0 — but unlike OR, it gives 0 when both inputs are 1.

</details>

**Q3. What is the output of the expression NOT (A OR B) when A = 1 and B = 0?**
- A) 1
- B) 0
- C) It depends on the circuit
- D) The expression is invalid

<details><summary>Check your answer</summary>

**Correct answer: B** — Work from the brackets outwards: A OR B = 1 OR 0 = 1, then NOT 1 = 0. (NOT (A OR B) is the NOR operation.)

</details>

**Q4. A NAND gate is equivalent to…**
- A) an OR gate followed by a NOT gate
- B) an AND gate followed by a NOT gate
- C) a NOT gate followed by an XOR gate
- D) two AND gates in parallel

<details><summary>Check your answer</summary>

**Correct answer: B** — NAND means "NOT AND": it gives the opposite output to AND in every row of the truth table. NOR is OR followed by NOT.

</details>

**Q5. For the expression X = A AND (NOT B), what is X when A = 1 and B = 1?**
- A) 1
- B) 0
- C) X cannot be calculated
- D) X = B

<details><summary>Check your answer</summary>

**Correct answer: B** — NOT B = 0, so X = 1 AND 0 = 0. In exam questions, always add a working column for NOT B before combining — it is where the marks are.

</details>

---

## How did you do?

Count your score out of 50, then look at it **topic by topic** — the topics where you dropped marks are where revision time pays off fastest. In our [coaching](IGCSE-Computer-Science), we do exactly this with a full past paper: grade every topic red, amber or green, then work weakest-first with real exam questions and mark schemes.
