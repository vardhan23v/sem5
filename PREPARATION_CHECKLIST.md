# UNIT-WISE PREPARATION CHECKLIST
## Target: 80–85+ per Subject
### Generated: 28 November 2026 | Updated: 29 November 2026

> Use this as your master tracking sheet. Check off topics as you complete them.
> Priority: 🔴 = Must Prepare (A) | 🟡 = Important (B) | 🟢 = Lower Priority (C)

---

# OPERATING SYSTEMS (CS2004-1)

## Unit I — Process Management & Synchronization

### 🔴 Priority A — MUST PREPARE
- [ ] Process states (New, Ready, Running, Waiting, Terminated) + State Transition Diagram *(confirmed by SEE Dec 2024)*
- [ ] PCB (Process Control Block) — All 7 contents + diagram
- [ ] OS Services — At least 9 services with brief explanation *(confirmed by SEE Dec 2024)*
- [ ] System calls — Definition + types + User mode / Kernel mode / System call interface diagram *(confirmed by SEE Dec 2024)*
- [ ] Process scheduling — Definition + Ready queue / I/O queue diagram
- [ ] Scheduling criteria definitions — Throughput, TAT, WT, RT, BT, CPU Utilization (formulas!) *(confirmed by SEE Dec 2024)*
- [ ] **FCFS Scheduling numerical** — Practice 2 problems (Gantt chart + AWT + ATAT)
- [ ] **SJF Preemptive (SRTF) numerical** — Practice 2 problems *(confirmed by SEE Dec 2024)*
- [ ] **Priority Scheduling (Preemptive) numerical** — Practice 2 problems
- [ ] **Round Robin numerical (quantum=2ms)** — Practice 2 problems *(confirmed by SEE Dec 2024)*
- [ ] Critical Section Problem — General structure (Entry section / Critical section / Exit section / Remainder section) + 3 requirements (Mutual Exclusion, Progress, Bounded Waiting) *(confirmed by SEE Dec 2024)*
- [ ] Peterson's Solution — Pseudocode with `turn` and `flag[]` variables *(confirmed by SEE Dec 2024 MCQ)*
- [ ] Semaphores — `wait()` and `signal()` pseudocode + Counting vs Binary *(confirmed by SEE Dec 2024)*
- [ ] Race Condition — Definition + example with shared variable *(confirmed by SEE Dec 2024)*
- [ ] **Producer-Consumer Problem** — Full semaphore pseudocode (mutex, full, empty)
- [ ] **Readers-Writers Problem** — Full semaphore pseudocode
- [ ] **Dining Philosophers Problem** — Solution approach + pseudocode *(confirmed by SEE Dec 2024)*
- [ ] Multithreading Models — One-to-One, Many-to-One, Many-to-Many with diagrams *(confirmed by SEE Dec 2024)*

### 🟡 Priority B — IMPORTANT
- [ ] Preemptive vs Non-preemptive scheduling — comparison table
- [ ] Inter-Process Communication — Shared Memory vs Message Passing with diagrams *(confirmed by SEE Dec 2024)*
- [ ] Benefits of Threads — 4 benefits (Responsiveness, Resource sharing, Economy, Scalability) *(confirmed by SEE Dec 2024)*
- [ ] Threads vs Processes — comparison
- [ ] Mutex Lock — Software-based synchronization technique vs Semaphore *(confirmed by SEE Dec 2024 MCQ)*
- [ ] Linker and Loader — Definition + diagram (Source → Compiler → Object file → Linker → Executable → Loader → Program in memory)
- [ ] Three scheduling queues — Job Queue, Ready Queue, Device Queue
- [ ] Long-term Scheduler / Short-term Scheduler / Medium-term Scheduler
- [ ] Monitor concept — basic definition

### 🟢 Priority C — EXTRA
- [ ] Multilevel Queue Scheduling
- [ ] Context Switch — overhead explanation

---

## Unit II — Deadlocks & Memory Management

### 🔴 Priority A — MUST PREPARE
- [ ] 4 Necessary Conditions for Deadlock — Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait *(confirmed by SEE Dec 2024 MCQ)*
- [ ] Resource Allocation Graph (RAG) — How to draw + deadlock detection from graph *(confirmed by SEE Dec 2024)*
- [ ] Deadlock Prevention — Negate each of the 4 conditions
- [ ] **Banker's Algorithm numerical** — Practice 3 problems with different datasets *(confirmed by SEE Dec 2024)*
  - [ ] Problem 1: 3 resources, 5 processes
  - [ ] Problem 2: 4 resources, 5 processes
  - [ ] Problem 3: With Resource Request Algorithm
- [ ] Safety Algorithm pseudocode — Step by step *(confirmed by SEE Dec 2024)*
- [ ] Resource Request Algorithm pseudocode — Step by step
- [ ] **Paging — Basic method** — Hardware diagram (Logical address → Page table → Physical address → Physical memory) *(confirmed by SEE Dec 2024)*
- [ ] **Paging with TLB** — Extended hardware diagram with TLB lookup
- [ ] **Logical vs Physical address numerical** — Given page count + page size + frame count → compute page number bits, offset bits, logical address bits, physical address bits *(confirmed by SEE Dec 2024)*
  - [ ] Practice 2 numerical problems
- [ ] Swapping — Concept + diagram (process swapped to backing store)

### 🟡 Priority B — IMPORTANT
- [ ] Deadlock Detection using RAG (Wait-For Graph)
- [ ] Deadlock Recovery — Process termination vs Resource preemption
- [ ] Internal vs External Fragmentation — definitions + differences
- [ ] First-fit, Best-fit, Worst-fit memory allocation — definitions + numerical
- [ ] Segmentation — Hardware support diagram + physical address computation
- [ ] TLB EAT (Effective Access Time) numerical — formula: EAT = hit_ratio × (TLB_time + memory_time) + (1 - hit_ratio) × (TLB_time + 2 × memory_time)
- [ ] Page Table Structures — Hierarchical, Hashed, Inverted (brief comparison)

### 🟢 Priority C — EXTRA
- [ ] Deadlock Ignorance (Ostrich Algorithm)

---

## Unit III — Virtual Memory, File Systems, Disk Management

### 🔴 Priority A — MUST PREPARE
- [ ] **Page Fault Handling** — Steps with diagram (Trap → Check page table → Find free frame → Disk read → Update page table → Restart instruction) *(confirmed by SEE Dec 2024 — 8 marks)*
- [ ] **Page Replacement Algorithms numerical** — For a reference string with 3 frames, count page faults: *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] FIFO — Practice 2 strings
  - [ ] LRU — Practice 2 strings
  - [ ] Optimal — Practice 2 strings
- [ ] **Disk Scheduling numerical** — For 5000 cylinders with pending requests, calculate total seek: *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] FCFS — Practice 1
  - [ ] SSTF — Practice 1
  - [ ] SCAN — Practice 1
  - [ ] C-SCAN — Practice 1
- [ ] Free Space Management — Bitmap method + Linked list method
- [ ] Demand Paging — Definition + concept
- [ ] Virtual Memory — Definition + advantages
- [ ] File Allocation Methods — Contiguous & Linked Allocation with pictorial representation *(confirmed by SEE Dec 2024 — 8 marks; also review Indexed)*

### 🟡 Priority B — IMPORTANT
- [ ] Belady's Anomaly — Definition + which algorithm shows it (FIFO)
- [ ] File Access Methods — Sequential, Direct, Indexed
- [ ] Directory Structures — Single-level, Two-level, Tree, Acyclic graph
- [ ] File operations — At least 5 (Create, Read, Write, Append, Delete)
- [ ] In-memory file system structure diagram
- [ ] Thrashing — Definition + causes

### 🟢 Priority C — EXTRA
- [ ] C-LOOK disk scheduling
- [ ] Copy-on-write

---

# COMPUTER NETWORK AND COMMUNICATIONS (CS3001-1)

## Unit I — Data Communication Basics, Physical Layer, Data Link Layer

### 🔴 Priority A — MUST PREPARE
- [ ] Data Communication — 5 Characteristics (Delivery, Accuracy, Timeliness, Jitter, —) + 3 Components (Sender, Receiver, Medium) with diagram
- [ ] Data flow modes — Simplex, Half-duplex, Full-duplex with diagrams
- [ ] Network Topologies — Mesh (n(n-1)/2 links), Star, Bus, Ring — with diagrams + advantages + disadvantages
- [ ] **OSI Model** — All 7 layers with 2–3 functions each + mnemonic
- [ ] **TCP/IP Model** — 4 layers + comparison table with OSI
- [ ] Signal Impairment — Attenuation (signal weakens), Distortion (shape changes), Noise (random signals)
- [ ] Bandwidth, Throughput, Latency, Jitter — definitions
- [ ] **Data Rate Limits:**
  - [ ] Nyquist formula: Bit Rate = 2 × Bandwidth × log₂(L)
  - [ ] **Shannon's Capacity: C = B × log₂(1 + SNR)** — Practice 2 numericals
- [ ] **Line Coding Waveforms** — Draw for a bit stream:
  - [ ] NRZ-L (0=high, 1=low)
  - [ ] NRZ-I (transition for 1, no change for 0)
  - [ ] Manchester (low→high for 1, high→low for 0, or inverted)
  - [ ] Differential Manchester (transition at start for 0, no transition for 1)
  - [ ] Practice drawing for at least 2 bit streams
- [ ] Ethernet Frame Format — Preamble, SFD, Destination, Source, Type, Data, CRC — with diagram
- [ ] **Bit Stuffing** — Rule (insert 0 after five consecutive 1s) + example
- [ ] **Byte Stuffing** — Rule (use ESC before flag/ESC in data) + example
- [ ] **CRC Numerical:**
  - [ ] Encoding: Dataword + divisor → Binary division → Remainder → Codeword
  - [ ] Decoding: Received codeword ÷ divisor → remainder 0 = no error
  - [ ] Practice 2 problems
- [ ] **CSMA/CD** — Carrier Sense Multiple Access with Collision Detection + flow diagram + 1-persistence, p-persistence, non-persistence

### 🟡 Priority B — IMPORTANT
- [ ] Network types — LAN, WAN, MAN — definitions
- [ ] Transmission Media — Guided (Twisted pair, Coaxial, Fiber optic) + Unguided (Radio, Microwave, Infrared)
- [ ] Parity Check Code — Even/Odd parity + 2D parity
- [ ] Optical Fiber Cable — Structure + advantages
- [ ] Connection-oriented vs Connectionless — comparison
- [ ] Packet Switching — Store-and-forward + Cut-through
- [ ] Checksum — Error detection method

### 🟢 Priority C — EXTRA
- [ ] PCM (Pulse Code Modulation)
- [ ] Hamming distance

---

## Unit II — Network Layer

### 🔴 Priority A — MUST PREPARE
- [ ] **IPv4 Datagram Header Format** — All fields (Version, IHL, Type of Service, Total Length, Identification, Flags, Fragment Offset, TTL, Protocol, Header Checksum, Source IP, Destination IP) with diagram
- [ ] **Classful Addressing** — Class A (1-126), B (128-191), C (192-223), D (224-239), E — ranges, default masks
- [ ] **Classless Addressing + Subnetting numerical:**
  - [ ] Given IP/prefix → find subnet mask, number of hosts, address range
  - [ ] Practice 3 subnetting problems
- [ ] **Distance Vector Routing numerical:**
  - [ ] Construct initial distance tables for each router
  - [ ] Show table updates after exchange with neighbors
  - [ ] Practice 2 problems on different topologies
- [ ] **Dijkstra's Algorithm (Link State) numerical:**
  - [ ] Given weighted graph → find shortest path from source to all nodes
  - [ ] Table format: Visited set, Distance array
  - [ ] Practice 2 problems
- [ ] IPv6 Header format — Simplified (8 fields) + comparison with IPv4 + reasons for transition
- [ ] Leaky Bucket vs Token Bucket — Mechanism + comparison table
- [ ] Virtual Circuit Network — 3 phases (Setup, Data transfer, Teardown) + diagram
- [ ] Datagram vs Virtual Circuit — comparison table

### 🟡 Priority B — IMPORTANT
- [ ] ARP (Address Resolution Protocol) — Format + working
- [ ] Congestion Control — Approaches (Traffic throttling, Admission control, Load shedding)
- [ ] Transparent vs Non-transparent fragmentation
- [ ] Network Performance Criteria — Delay, Throughput, Packet Loss
- [ ] QoS Techniques — Policing, Shaping (brief)

### 🟢 Priority C — EXTRA
- [ ] RARP, DHCP
- [ ] IGMP

---

## Unit III — Transport & Application Layer

### 🔴 Priority A — MUST PREPARE
- [ ] **TCP Header Format** — All fields (Source Port, Destination Port, Sequence Number, Acknowledgment Number, Data Offset, Flags, Window Size, Checksum, Urgent Pointer) with diagram
- [ ] TCP features — Connection-oriented, Reliable, Flow control, Congestion control
- [ ] **HTTP** — How it works (Request/Response model), HTTP methods (GET, POST, PUT, DELETE), Persistent vs Non-persistent

### 🟡 Priority B — IMPORTANT
- [ ] Transport Layer Services — Multiplexing/Demultiplexing, Connection-oriented vs Connectionless
- [ ] UDP — Features + comparison with TCP
- [ ] Electronic Mail — SMTP, POP3, IMAP + Mail Transfer Phases
- [ ] DNS — Hierarchy, Resolution process (recursive vs iterative)

### 🟢 Priority C — EXTRA
- [ ] FTP — Active vs Passive mode
- [ ] Telnet — basic concept

---

# THEORY OF COMPUTATION (CS3103-1)

## Unit I — Finite Automata & Regular Languages

### 🔴 Priority A — MUST PREPARE
- [ ] DFA Definition — 5-tuple (Q, Σ, δ, q₀, F) *(confirmed by SEE Dec 2024)*
- [ ] **DFA Construction practice:** *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] Language with "even a's and even b's"
  - [ ] Language "contains substring awa"
  - [ ] Binary strings divisible by 3
  - [ ] "Doesn't contain substring abc"
  - [ ] String ending with specific pattern
  - [ ] At least 5 different constructions
- [ ] NFA Definition + comparison with DFA *(confirmed by SEE Dec 2024)*
- [ ] **NFA to DFA conversion (Subset Construction):**
  - [ ] Practice 2 problems with transition table
- [ ] **ε-NFA to DFA conversion:** *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] Compute ε-closure for each state
  - [ ] Practice 2 problems
- [ ] **DFA Minimization (Table Filling Algorithm):** *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] Mark distinguishable pairs iteratively
  - [ ] Merge indistinguishable states
  - [ ] Practice 2 problems
- [ ] **Regular Expression — Write RE for given languages:** *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] Practice 4-5 different language descriptions
- [ ] **State Elimination Method** — Convert DFA to RE *(confirmed by SEE Dec 2024)*
  - [ ] Practice 1 problem
- [ ] RE to NFA — Construction with ε-transitions using Thompson's construction *(confirmed by SEE Dec 2024)*
  - [ ] Practice 1 problem
- [ ] **Pumping Lemma for Regular Languages** — Statement + proof + non-regularity proof (e.g., aⁿbⁿ, ww') *(confirmed by SEE Dec 2024 — 8 marks)*

### 🟡 Priority B — IMPORTANT
- [ ] NFA to DFA — Lazy evaluation method
- [ ] DFA vs NFA vs ε-NFA — comparison table (3–4 differences)
- [ ] Define: Alphabet (Σ), String, Language, String length, Σ* (Kleene closure)
- [ ] Closure properties of regular languages — Union, Concatenation, Kleene star, Complement, Intersection *(confirmed by SEE Dec 2024 MCQ)*
- [ ] Regular language complement closure proof — If L is regular, L' is also regular, with example *(confirmed by SEE Dec 2024 — 4 marks)*
- [ ] Extended transition function δ̂ / δ* — definition and trace on ε-NFA *(confirmed by SEE Dec 2024)*

### 🟢 Priority C — EXTRA
- [ ] Myhill-Nerode theorem (if in syllabus)

---

## Unit II — Context-Free Grammars & Pushdown Automata

### 🔴 Priority A — MUST PREPARE
- [ ] CFG Definition — 4-tuple (V, T, P, S) *(confirmed by SEE Dec 2024)*
- [ ] **CFG Design practice:** *(confirmed by SEE Dec 2024 — 10 marks)*
  - [ ] L = {aⁿbⁿ | n ≥ 1}
  - [ ] Balanced parentheses
  - [ ] Palindromes (wcwᴿ)
  - [ ] Strings with equal a's and b's
  - [ ] Practice 4 designs
- [ ] **Ambiguity checking:** *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] Given grammar → find string with 2 different parse trees
  - [ ] Show 2 leftmost derivations OR 2 parse trees
  - [ ] Practice 2 problems
- [ ] **Leftmost and Rightmost derivation:** *(confirmed by SEE Dec 2024)*
  - [ ] Given grammar and string → derive step by step
  - [ ] Draw parse tree
  - [ ] Practice 2 problems
- [ ] PDA Definition — 7-tuple + transition function δ *(confirmed by SEE Dec 2024)*
- [ ] **PDA Design practice:** *(confirmed by SEE Dec 2024 — 10 marks)*
  - [ ] PDA for aⁿbⁿ
  - [ ] PDA for balanced parentheses
  - [ ] PDA for wcwᴿ
  - [ ] Practice 3 designs
- [ ] **PDA trace with Instantaneous Descriptions (IDs):** *(confirmed by SEE Dec 2024)*
  - [ ] (q, remaining_input, stack_contents) format
  - [ ] Practice 2 traces
- [ ] Unambiguous Grammar Construction — from ambiguous if-then-else or expression grammar *(confirmed by SEE Dec 2024)*

### 🟡 Priority B — IMPORTANT
- [ ] PDA acceptance — by final state vs by empty stack (comparison)
- [ ] Chomsky Normal Form (CNF) — All productions of form A → BC or A → a *(see also Unit III CNF Conversion)*
- [ ] Dangling else problem in if-then-else grammar
- [ ] Closure properties of CFLs — Union (yes), Concatenation (yes), Intersection (NO), Complement (NO)

### 🟢 Priority C — EXTRA
- [ ] Greibach Normal Form (GNF)

---

## Unit III — Turing Machines & Advanced Topics

### 🔴 Priority A — MUST PREPARE
- [ ] TM Definition — 7-tuple (Q, Σ, Γ, δ, q₀, qₐ, qᵣ) *(confirmed by SEE Dec 2024)*
- [ ] **TM Design + trace:** *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] Design TM for 0ⁿ1ⁿ or aⁿbⁿ
  - [ ] Show moves on a sample input string
  - [ ] Practice 1 design with full trace
- [ ] **CNF Conversion — Step by step:** *(confirmed by SEE Dec 2024)*
  - [ ] Define CNF + Step 1: Eliminate ε-productions
  - [ ] Step 2: Eliminate unit productions
  - [ ] Step 3: Eliminate useless symbols
  - [ ] Step 4: Convert remaining to A → BC or A → a form
  - [ ] Practice 1 full conversion
- [ ] **Eliminate useless productions:** *(confirmed by SEE Dec 2024 — 8 marks)*
  - [ ] Remove ε-productions (nullable variables)
  - [ ] Remove unit productions
  - [ ] Remove unreachable symbols
  - [ ] Practice 1 problem

### 🟡 Priority B — IMPORTANT
- [ ] TM working principle — Read/Write head, tape, states, moves (L/R)
- [ ] Chomsky Hierarchy — Type 0, 1, 2, 3 with language classes, automata, and neat diagram *(confirmed by SEE Dec 2024 — 4 marks)*
- [ ] Multitape Turing Machine — General structure with diagram *(confirmed by SEE Dec 2024 — 5 marks)*
- [ ] Recursively Enumerable Language — Definition + recursive vs RE distinction *(confirmed by SEE Dec 2024 — 3 marks)*
- [ ] Halting Problem — brief understanding

### 🟢 Priority C — EXTRA
- [ ] Church-Turing thesis
- [ ] Decidability vs Undecidability

---

# INTRODUCTION TO DATA SCIENCE (CS1231-1)

## Unit I — Excel Basics, Text Functions, Data Analysis

### 🔴 Priority A — MUST PREPARE
- [ ] Spreadsheet terms — Cell, Worksheet, Workbook, Ribbon components (Tabs, Groups, Commands)
- [ ] **Text Functions — Memorize syntax:**
  - [ ] `LEFT(text, num_chars)`
  - [ ] `RIGHT(text, num_chars)`
  - [ ] `MID(text, start_num, num_chars)`
  - [ ] `FIND(find_text, within_text, [start_num])`
  - [ ] `LEN(text)`
  - [ ] `SUBSTITUTE(text, old_text, new_text)`
- [ ] **Name extraction formulas (MUST MEMORIZE — asked every paper!):**
  - [ ] First name: `=LEFT(A1, FIND(" ",A1)-1)`
  - [ ] Last name: `=RIGHT(A1, LEN(A1)-FIND(" ",A1,FIND(" ",A1)+1))`
  - [ ] Middle name: `=MID(A1, FIND(" ",A1)+1, FIND(" ",A1,FIND(" ",A1)+1)-FIND(" ",A1)-1)`
- [ ] **FIND for "+" symbol:** `=FIND("+", A1)` and nested for 2nd occurrence
- [ ] **Relative vs Absolute vs Mixed referencing:**
  - [ ] Relative: A1 → changes when copied
  - [ ] Absolute: $A$1 → stays fixed
  - [ ] Mixed: $A1 or A$1 → one dimension fixed
  - [ ] Know behavior when copying down and right
- [ ] **Conditional Formatting:**
  - [ ] 5 Types: Highlight Cells Rules, Top/Bottom Rules, Data Bars, Color Scales, Icon Sets
  - [ ] Formula-based: Using IF, AND, OR, MAX, MIN to highlight rows/cells
- [ ] Data analysis vs Data analytics — definitions + difference
- [ ] Types of analysis — Descriptive, Diagnostic, Predictive, Prescriptive
- [ ] **Date/Time Functions:**
  - [ ] `DATEDIF(start_date, end_date, "Y"/"M"/"D")` — gap in years/months/days
  - [ ] `NOW()` — current date and time
  - [ ] `TODAY()` — current date
  - [ ] `EOMONTH(start_date, months)` — end of month
  - [ ] `TEXT(date, format)` — format date as text

### 🟡 Priority B — IMPORTANT
- [ ] COUNTIF, SUMIF, COUNTIFS, SUMIFS — syntax + example
- [ ] Data cleaning — CLEAN (removes non-printable), TRIM (removes extra spaces)
- [ ] Subtotal feature — purpose + how to use with Outline
- [ ] Sorting — Single column, Multi-column, Custom sort
- [ ] Filtering — AutoFilter, Custom filter, Advanced filter
- [ ] Charts — When to use Bar, Line, Pie, Scatter, Histogram
- [ ] Arithmetic functions — SUM, AVERAGE, MIN, MAX, COUNT

### 🟢 Priority C — EXTRA
- [ ] CONCAT, TEXTJOIN functions
- [ ] Flash Fill

---

## Unit II — Advanced Excel (Lookup, Pivot, What-If, Data Model)

### 🔴 Priority A — MUST PREPARE
- [ ] **VLOOKUP:** `=VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])`
  - [ ] TRUE (approximate match) vs FALSE (exact match)
- [ ] **HLOOKUP:** `=HLOOKUP(lookup_value, table_array, row_index_num, [range_lookup])`
- [ ] **XLOOKUP:** `=XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found], [match_mode])`
  - [ ] Improvements over VLOOKUP (bidirectional, no col index needed)
- [ ] **INDEX-MATCH:** `=INDEX(return_range, MATCH(lookup_value, lookup_range, 0))`
- [ ] **Pivot Table:**
  - [ ] Definition — Interactive table that summarizes data
  - [ ] 4 Areas: Rows, Columns, Values, Filters
  - [ ] Creation steps (Select data → Insert → PivotTable → Drag fields)
  - [ ] Slicers — Visual filters for PivotTable
  - [ ] Timelines — Date-specific filter for PivotTable
- [ ] **What-If Analysis — 3 tools:**
  - [ ] Goal Seek — Find input value to achieve desired output
  - [ ] Scenario Manager — Compare multiple scenarios (best/worst/most likely)
  - [ ] Data Table — One-variable and Two-variable tables
  - [ ] Know when to use each
- [ ] **Data Validation:**
  - [ ] Types: Whole number, Decimal, List (dropdown), Date, Time, Text length, Custom
  - [ ] Purpose: Restrict data entry, provide error messages

### 🟡 Priority B — IMPORTANT
- [ ] Financial Functions:
  - [ ] `PMT(rate, nper, pv)` — periodic payment
  - [ ] `FV(rate, nper, pmt, [pv])` — future value
  - [ ] `PV(rate, nper, pmt, [fv])` — present value
  - [ ] `NPV(rate, values)` — net present value
  - [ ] `IRR(values, [guess])` — internal rate of return
- [ ] Data Consolidation — By Position, By Category, Using 3D formulas
- [ ] Data Model — Creating relationships between tables
- [ ] Power View / Power Pivot — Brief overview
- [ ] KPIs — Definition + examples (Revenue growth, Customer retention, Profit margin)
- [ ] Importing data from CSV/SQL — Steps
- [ ] Pivot Chart — Creating from PivotTable

### 🟢 Priority C — EXTRA
- [ ] Power Query / Get & Transform
- [ ] DAX formulas (if in syllabus)

---

## Unit III — R Programming

### 🔴 Priority A — MUST PREPARE
- [ ] **Control Structures in R:**
  - [ ] `if (condition) { } else { }` — with example
  - [ ] `for (var in sequence) { }` — with example (e.g., print 1 to 10)
  - [ ] `while (condition) { }` — with example
  - [ ] `repeat { if (condition) break }` — with example
- [ ] **Vectors in R:**
  - [ ] Creation: `c(1,2,3)`, `1:10`, `seq(1,10,2)`
  - [ ] Operations: Arithmetic, Logical, Indexing
  - [ ] Functions: `length()`, `sum()`, `mean()`, `sort()`
- [ ] **Factors in R:**
  - [ ] `factor(x)` — create factor from vector
  - [ ] `levels()` — get levels
  - [ ] Purpose — Categorical data representation

### 🟡 Priority B — IMPORTANT
- [ ] R Charts:
  - [ ] `barplot(values)` — bar chart
  - [ ] `hist(values)` — histogram
  - [ ] `boxplot(values)` — box plot
  - [ ] `plot(x, y)` — scatter plot
- [ ] Argument matching in R — Exact, Partial, Positional
- [ ] R packages — ggplot2 (grammar of graphics), plotly (interactive)

### 🟢 Priority C — EXTRA
- [ ] Lists in R — `list()`, named elements, nested lists
- [ ] Data frames — `data.frame()`, `read.csv()`
- [ ] apply family — `sapply()`, `lapply()`

---

# UNIVERSAL HUMAN VALUES (UHV)

> ⚠ **NO resources available in workspace.** This checklist is a reasonable estimate based on typical UHV syllabi. Verify against your actual syllabus and class notes.

### 🔴 Must Cover
- [ ] Self-exploration — Definition + process
- [ ] Happiness — Definition + right understanding vs sensory pleasure
- [ ] Harmony at different levels — Self, Family, Society, Nature
- [ ] Human values — Trust, Respect, Affection, Care, Guidance, Reverence, Glory, Gratitude, Love
- [ ] Ethical conduct in professional life
- [ ] Justice — Definition + natural acceptance
- [ ] Natural acceptance — What is it + how to identify

### 🟡 Likely Important
- [ ] Holistic development — Physical, Mental, Emotional, Spiritual
- [ ] Sustainable development + relationship with nature
- [ ] Professional Ethics — Key principles
- [ ] Right understanding — What it means in UHV context
- [ ] Prosperity — Difference between prosperity and wealth

---

## CHECKLIST SUMMARY

| Subject | 🔴 Priority A Items | 🟡 Priority B Items | 🟢 Priority C Items | Total |
|---------|-------|-------|-------|-------|
| OS | 35 | 22 | 5 | 62 |
| CNC | 26 | 16 | 6 | 48 |
| TOC | 22 | 15 | 4 | 41 |
| IDS | 19 | 17 | 7 | 43 |
| UHV | 7 (estimated) | 5 (estimated) | 0 | 12 |
| **TOTAL** | **109** | **75** | **22** | **206** |

> **Tip:** Complete all 🔴 items first across every subject = Level 1 coverage (target: 65+). Then complete 🟡 items = Level 2 coverage (target: 80–85+). Finally, 🟢 items = Level 3 (beyond 85).

---

*Checklist derived from actual workspace evidence. UHV items are estimates only.*
