# COMPLETE QUESTION REGISTER — ALL SUBJECTS
## Every Question Extracted from Workspace Resources
### Generated: 28 November 2026 | Updated: 29 November 2026 (added 2024 OS & TOC PYQs)

> **Legend:**
> - **Source Class:** A = PYQ, B = Faculty Imp Q list, C = Handwritten Q&A collection, E = Scheme & Solution
> - **Repetition:** ✦ = appears in multiple distinct papers; number shows distinct-paper count
> - **Marks:** As shown on paper; `—` = not visible

---

# OPERATING SYSTEMS (CS2004-1)

## Unit I — Process Management & Synchronization

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| OS-1 | What is an Operating System? Define with characteristics. | Os imp qns and answers.pdf | p1 (question list), p2 (answer) | — | Theory | ✦ 2 (Q&A + SEE Jul 2026 MCQ) |
| OS-2 | Define system call with neat diagram. Explain types of system calls. | Os imp qns and answers.pdf | p1 (Q), p3-4 (Answer — user mode/kernel mode/system call interface diagram) | 5–6 | Theory + Diagram | ✦ 4 (Q&A + SEE Dec 2024 Q1a + SEE Dec 2025 + SEE Jul 2026) |
| OS-3 | Define process. Explain process states / state transition diagram. | Os imp qns and answers.pdf | p1 (Q), p4-5-6 (Answer — 5 states: New, Ready, Running, Waiting, Terminated + transition diagram) | 4 | Theory + Diagram | ✦ 5 (Q&A + SEE Dec 2024 Q1b/MCQ + SEE Dec 2025 + MSE-I Sep 2026 + VTU papers) |
| OS-4 | Explain Inter-Process Communication (IPC). Shared Memory vs Message Passing. | Os imp qns and answers.pdf | p1 (Q), p5 (Answer) | 4–5 | Theory + Diagram | ✦ 4 (Q&A + SEE Dec 2024 Q2c/MCQ + SEE Dec 2025 + VTU 2019) |
| OS-5 | Benefits of threads / multithreading models. | Os imp qns and answers.pdf | p1 (Q), p7 (Answer — Responsiveness, Resource sharing, Economy, Scalability) | 4 | Theory + Diagram | ✦ 4 (Q&A + SEE Dec 2024 Q1c/Q3b/MCQ + faculty Oct 30 img + VTU MSE 2019) |
| OS-6 | Define throughput, turnaround time, burst time, waiting time, CPU utilization, response time. | Os imp qns and answers.pdf | p1 (Q), p7-8 (Answer with formulas: TAT=CT-AT, WT=TAT-BT, RT=First CPU Time - AT) | 4 | Theory (Definitions) | ✦ 4 (Q&A + SEE Dec 2024 Q3c + MSE-II Nov 2025 + SEE Dec 2025) |
| OS-7 | Explain OS services with diagram. | Os imp qns and answers.pdf | p1 (Q), p8-9 (Answer — 9 services: User Interface, Program Execution, I/O Operations, File-System Manipulation, Communication, Error Detection, Resource Allocation, Accounting, Protection & Security) | 4–6 | Theory + Diagram | ✦ 4 (Q&A + SEE Dec 2024 Q2a/MCQ + SEE Jul 2026 + VTU 2019) |
| OS-8 | Explain PCB (Process Control Block) with diagram. | Os imp qns and answers.pdf | p1 (Q), p10-11 (Answer — PCB contents: Process state, Process Number, Program counter, Registers, Memory limits, List of open files + diagram) | 4–5 | Theory + Diagram | ✦ 3 (Q&A + faculty Sep 17 img "Imp 10" + SEE Dec 2025) |
| OS-9 | Process scheduling diagram with explanation. Three queues (Job, Ready, Device). | Os imp qns and answers.pdf | p1 (Q), p10-11-12-13 (Answer — LTS, STS definitions; Job/Ready/Device queues; Process scheduling diagram with I/O queue, time slice expired, fork child, interrupt) | 4–6 | Theory + Diagram | ✦ 2 (Q&A + SEE Jul 2026) |
| OS-10 | Linker and Loader with diagram. | Os imp qns and answers.pdf | p1 (Q), p14-15 (Answer — Linker combines object files + library modules → executable; Loader loads into memory; Diagram: Source → Compiler → Object file → Linker → Executable → Loader → Program in memory + dynamically linked libraries) | 5 | Theory + Diagram | ✦ 3 (Q&A + SEE Dec 2024 MCQ + SEE Jul 2026) |
| OS-11 | FCFS Scheduling numerical — Compute AWT, ATAT for given processes. | os.jpg + os2.jpg (MSE-II Nov 2025) | Full paper | 4 | Numerical | ✦ 6 (SEE Dec 2024 MCQ + MSE-II Nov 2025 + SEE Dec 2025 + SEE Jul 2026 + MSE-I Sep 2026 + VTU 2019) |
| OS-12 | SJF (Preemptive) / Shortest Remaining Time First numerical. | SEE Dec 2025 (OPERATINGSYSTEMS PDF p2) | — | 6 | Numerical | ✦ 3 (SEE Dec 2024 Q3a + SEE Dec 2025 + VTU 2019) |
| OS-13 | Priority Scheduling (Preemptive) numerical with Gantt chart. | MSE-I Sep 2026 (WhatsApp Nov 28 13:03:45) | — | 4 | Numerical | ✦ 4 (MSE-I Sep 2026 + SEE Dec 2025 + SEE Jul 2026 + VTU 2021) |
| OS-14 | Round Robin Scheduling numerical (quantum=2ms) with Gantt chart. | SEE Dec 2025 (OPERATINGSYSTEMS PDF p2) | — | 6 | Numerical | ✦ 4 (SEE Dec 2024 Q2b + SEE Dec 2025 + SEE Jul 2026 + VTU 2019) |
| OS-15 | Explain Critical Section Problem. What are the 3 requirements? General structure. | MSE-II Nov 2025 (os.jpg) | — | 4–5 | Theory | ✦ 6 (SEE Dec 2024 Q5b/MCQ + MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025 + SEE Jul 2026 + faculty Nov 2 img) |
| OS-16 | Explain Peterson's Solution with pseudocode (turn, flag variables). | MSE-II Nov 2025 (os2.jpg) | — | 4 | Theory + Pseudocode | ✦ 5 (SEE Dec 2024 MCQ + MSE-II Nov 2025 + SEE Dec 2025 + SEE Jul 2026 + faculty list) |
| OS-17 | Explain Semaphores — wait() and signal() operations. Counting vs Binary. | MSE-II Nov 2025 (os.jpg) | — | 4 | Theory + Pseudocode | ✦ 6 (SEE Dec 2024 Q5c + MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025 + SEE Jul 2026 + VTU 2019) |
| OS-18 | Race Condition — Define and explain with example. | MSE-II Nov 2026 (WhatsApp Nov 28 12:59:15) | — | 4 | Theory | ✦ 4 (SEE Dec 2024 Q4a + MSE-II Nov 2026 + SEE Jul 2026 + faculty list) |
| OS-19 | Producer-Consumer Problem with semaphore pseudocode. | SEE Dec 2025 (OPERATINGSYSTEMS PDF p2) | — | 4–6 | Theory + Pseudocode | ✦ 5 (SEE Dec 2025 + SEE Jul 2026 + faculty Oct 30 img + VTU 2019 + VTU 2018) |
| OS-20 | Readers-Writers Problem with semaphore solution. | Faculty imp Q (WhatsApp Oct 30 10:09:53) | — | 4–6 | Theory + Pseudocode | ✦ 4 (SEE Dec 2024 MCQ + Faculty list + SEE Dec 2025 + VTU 2018) |
| OS-21 | Dining Philosophers Problem. | SEE Jul 2026 (pyq_os p1-2) | — | 4–6 | Theory + Pseudocode | ✦ 4 (SEE Dec 2024 Q6b/MCQ + SEE Jul 2026 + faculty list + VTU 2019 monitors) |
| OS-22 | Preemptive vs Non-preemptive scheduling. | MSE-I Sep 2026 (WhatsApp Nov 28 13:03:58) | — | 4 | Theory | ✦ 2 (MSE-I Sep 2026 + VTU 2019) |
| OS-23 | Multilevel Queue Scheduling. | VTU SEE Jan-Feb 2021 (pyq_os p3) | — | 6 | Theory + Diagram | ✦ 1 (VTU only — different syllabus) |
| OS-54 | Mutex Lock — Definition and synchronization mechanism. | SEE Dec 2024 (CS2004-1) | Part A MCQ #13 | 1 (MCQ) | Theory | ✦ 1 (SEE Dec 2024 MCQ) |

## Unit II — Deadlocks & Memory Management

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| OS-24 | Explain 4 necessary conditions for Deadlock (Mutual Exclusion, Hold & Wait, No Preemption, Circular Wait). | MSE-II Nov 2025 (os.jpg) | — | 4–6 | Theory | ✦ 6 (SEE Dec 2024 MCQ + MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025 + SEE Jul 2026 + VTU 2019) |
| OS-25 | Banker's Algorithm — Given Allocation, Max, Available matrices → compute Need matrix → Safety Algorithm → find safe sequence. | MSE-II Nov 2025 (os2.jpg) | — | 6 | Numerical | ✦ 6 (SEE Dec 2024 Q5a/MCQ + MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025 + SEE Jul 2026 + VTU 2019) |
| OS-26 | Banker's Algorithm with Resource Request Algorithm. | VTU SEE Jan-Feb 2021 (pyq_os p3) | — | 10 | Numerical | ✦ 2 (VTU 2021 + current SEE Jul 2026) |
| OS-27 | Resource Allocation Graph (RAG) — Draw and explain deadlock detection. | MSE-II Nov 2026 (WhatsApp Nov 28 12:59:15) | — | 4 | Theory + Diagram | ✦ 4 (SEE Dec 2024 Q4b + MSE-II Nov 2026 + SEE Jul 2026 + VTU 2021) |
| OS-28 | Deadlock Prevention strategies. | SEE Jul 2026 (pyq_os p1-2) | — | 4 | Theory | ✦ 3 (SEE Jul 2026 + VTU 2019 + VTU 2018) |
| OS-29 | Safety Algorithm pseudocode + Resource Request Algorithm pseudocode. | Faculty list (WhatsApp Oct 30 10:09:53) | — | 4–6 | Theory + Pseudocode | ✦ 5 (SEE Dec 2024 Q6c + Faculty + SEE Dec 2025 + SEE Jul 2026 + VTU) |
| OS-30 | Paging — Basic method with hardware diagram (Page table → Physical memory). | MSE-II Nov 2026 (WhatsApp Nov 28 12:59:30) | — | 6 | Theory + Diagram | ✦ 7 (SEE Dec 2024 Q6a/MCQ + MSE-II Nov 2026 + SEE Dec 2025 + SEE Jul 2026 + faculty Oct 30 "5 stars" + VTU 2018 + VTU 2019) |
| OS-31 | Logical vs Physical address. Numerical: Given page count, page size, frame count → compute bits. | SEE Dec 2025 (OPERATINGSYSTEMS PDF p3) | — | 4 | Numerical | ✦ 6 (SEE Dec 2024 Q4c + SEE Dec 2025 + SEE Jul 2026 + faculty Oct 30 "★★★" + VTU 2019 + VTU 2018) |
| OS-32 | Paging with TLB (Translation Look-aside Buffer) + diagram. | SEE Jul 2026 (pyq_os p1-2) | — | 6 | Theory + Diagram | ✦ 3 (SEE Jul 2026 + faculty Oct 30 "for MSE II, Paging Hardware only till there [diagram]" + VTU 2018) |
| OS-33 | TLB EAT (Effective Access Time) numerical. | VTU MSE-II Oct 2018 (pyq_os p9) | — | 10 | Numerical | ✦ 2 (VTU 2018 + VTU 2019) |
| OS-34 | Swapping — Explain concept with diagram. | Faculty list (WhatsApp Oct 30 10:09:52) | — | 4 | Theory + Diagram | ✦ 2 (Faculty "★★★" + SEE Dec 2025) |
| OS-35 | Internal vs External Fragmentation — Explain differences. | Faculty list (WhatsApp Oct 30 10:09:52) | — | 4 | Theory | ✦ 2 (Faculty list + VTU 2018) |
| OS-36 | First-fit, Best-fit, Worst-fit memory allocation. Numerical with given partitions and job. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 10 | Numerical | ✦ 2 (VTU 2018 p11 + VTU 2019) |
| OS-37 | Segmentation — Hardware support diagram. Numerical: Given segment table → compute physical address. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 10 | Theory + Numerical | ✦ 3 (VTU 2018 + VTU 2019 + VTU 2021) |
| OS-38 | Hashed vs Inverted Page Table. | VTU SEE Jan-Feb 2021 (pyq_os p3) | — | 10 | Theory | ✦ 1 (VTU only) |
| OS-39 | Deadlock Detection Algorithm. | Faculty list (WhatsApp Oct 30 10:09:53) | — | 4 | Theory + Algorithm | ✦ 1 (Faculty list only) |

## Unit III — Virtual Memory, File Systems, Disk Management

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| OS-40 | Page Fault Handling — Explain steps with diagram. | SEE Jul 2026 (pyq_os p1-2) | — | 8 | Theory + Diagram | ✦ 5 (SEE Dec 2024 Q8b + SEE Jul 2026 + VTU 2019 + VTU 2018 + VTU 2021) |
| OS-41 | Page Replacement Algorithms — LRU, FIFO, Optimal. Numerical with reference string and 3 frames. Count page faults. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 10 | Numerical | ✦ 5 (SEE Dec 2024 Q7a/MCQ + VTU 2018 p11 + VTU 2019 + VTU 2021 + SEE Jul 2026 related) |
| OS-42 | Disk Scheduling — FCFS, SSTF, SCAN. Numerical with 5000 cylinders. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 10 | Numerical | ✦ 4 (SEE Dec 2024 Q8a/MCQ + VTU 2018 p11 + VTU 2019 + SEE Jul 2026) |
| OS-43 | Explain demand paging. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 5 | Theory | ✦ 4 (SEE Dec 2024 MCQ + VTU 2018 + VTU 2019 + SEE Jul 2026 related) |
| OS-44 | Virtual Memory — Explain use and concept. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 5 | Theory | ✦ 3 (VTU 2018 + VTU 2019 + VTU 2021) |
| OS-45 | File operations — Explain any five. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 5 | Theory | ✦ 2 (VTU 2018 + VTU 2019) |
| OS-46 | In-memory File System structure — Diagram for opening and reading a file. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 10 | Theory + Diagram | ✦ 1 (VTU 2018 only) |
| OS-47 | Directory implementation — Two ways. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 10 | Theory | ✦ 2 (VTU 2018 + VTU 2019) |
| OS-48 | Methods of accessing disk storage. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 10 | Theory | ✦ 2 (VTU 2018 + VTU 2019) |
| OS-49 | Free Space Management techniques (bitmap, linked list). | SEE Jul 2026 (pyq_os p1) | — | 8 | Theory | ✦ 2 (SEE Jul 2026 + VTU 2019) |
| OS-50 | File Allocation Methods (Contiguous, Linked, Indexed). | VTU SEE Jan-Feb 2021 (pyq_os p3) | — | 10 | Theory + Diagram | ✦ 3 (SEE Dec 2024 Q7b/MCQ + VTU 2021 + VTU 2019) |
| OS-51 | Belady's Anomaly — Explain. | SEE Dec 2025 (OPERATINGSYSTEMS PDF — MCQ) | — | MCQ | Theory | ✦ 1 |
| OS-52 | Thrashing — Define and explain. | VTU MSE-II Oct 2019 (pyq_os p7-8) | — | — | Theory | ✦ 1 (VTU only) |
| OS-53 | Acyclic graph directory + Tree-level directory implementation. | VTU SEE Nov-Dec 2018 (pyq_os p11) | — | 10 | Theory + Diagram | ✦ 2 (VTU 2018 + VTU 2019) |

---

# COMPUTER NETWORK AND COMMUNICATIONS (CS3001-1)

## Unit I — Data Communication Basics, Physical Layer, Data Link Layer

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| CNC-1 | Data Communication — 5 characteristics + 3 components with diagram. | MSE-I Sep 2025 (WhatsApp Sep 12 18:43:38) | — | 4–5 | Theory + Diagram | ✦ 3 (MSE-I Sep 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| CNC-2 | Network Topologies — Mesh, Star, Bus, Ring with advantages/disadvantages. | MSE-I Sep 2025 (WhatsApp Sep 12 18:43:38) | — | 5–8 | Theory + Diagrams | ✦ 3 (MSE-I Sep 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| CNC-3 | OSI Model — Explain all 7 layers with functions. | MSE-I Sep 2026 (WhatsApp Nov 28 13:02:29) | — | 8 | Theory + Diagram | ✦ 3 (MSE-I Sep 2026 + SEE Dec 2025 + MSE-I Sep 2025) |
| CNC-4 | TCP/IP Model — Layers and comparison with OSI. | SEE Dec 2025 (COMPUTERNETWORKCOMMUNICATION PDF p1-2) | — | 4–10 | Theory + Diagram | ✦ 2 (SEE Dec 2025 + MSE-I Sep 2026) |
| CNC-5 | Data flow modes — Simplex, Half-duplex, Full-duplex. | MSE-I Sep 2025 (WhatsApp Sep 12 18:43:38) | — | — | Theory + Diagram | ✦ 1 |
| CNC-6 | Signal Impairment — Attenuation, Distortion, Noise. | MSE-I Sep 2026 (WhatsApp Nov 28 13:02:29) | — | 4 | Theory | ✦ 2 (MSE-I Sep 2026 + SEE Dec 2025) |
| CNC-7 | Data Rate Limits — Shannon's Capacity + Nyquist formula. Numerical: Calculate max bit rate. | Handwritten (WhatsApp Sep 12 18:43:34 — "V Imp Prob") | — | 3–4 | Theory + Numerical | ✦ 3 (Handwritten + MSE-I Sep 2026 + SEE Dec 2025) |
| CNC-8 | Line Coding — NRZ-L, NRZ-I, Manchester, Differential Manchester. Draw waveforms for bit stream. | MSE-I Sep 2025 (WhatsApp Sep 12 18:43:38) | — | 3–5 | Waveform Diagrams | ✦ 3 (MSE-I Sep 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| CNC-9 | Ethernet Frame Format with diagram. | Handwritten (WhatsApp Sep 12 18:43:34 — "V Imp") | — | 4–5 | Theory + Diagram | ✦ 2 (Handwritten + SEE Dec 2025) |
| CNC-10 | Bit Stuffing + Byte Stuffing — Explain with examples. | MSE-I Sep 2025 (WhatsApp Sep 12 18:43:38) | — | 5 | Theory + Examples | ✦ 2 (MSE-I Sep 2025 + SEE Dec 2025) |
| CNC-11 | CRC (Cyclic Redundancy Check) — Encoding & Decoding numerical. | MSE-I Sep 2025 (WhatsApp Sep 12 18:43:38) | — | 4–6 | Numerical | ✦ 3 (MSE-I Sep 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| CNC-12 | CSMA/CD — Explain with flow diagram. | Handwritten (WhatsApp Sep 12 18:43:34) | — | 5–6 | Theory + Flowchart | ✦ 3 (Handwritten + MSE-II Nov 2025 + SEE Dec 2025) |
| CNC-13 | Parity Check Code — Explain. | Handwritten (WhatsApp Sep 12 18:43:34) | — | 3 | Theory + Diagram | ✦ 1 |
| CNC-14 | Transmission Media — Guided & Unguided types. | MSE-I Sep 2026 (WhatsApp Nov 28 13:02:48) | — | 3–5 | Theory | ✦ 2 (MSE-I Sep 2026 + SEE Dec 2025) |
| CNC-15 | Bandwidth, Throughput, Latency, Jitter — definitions. | MSE-I Sep 2026 (WhatsApp Nov 28 13:02:48) | — | 3–4 | Theory | ✦ 2 (MSE-I Sep 2026 + SEE Dec 2025) |
| CNC-16 | Network types — LAN, WAN, MAN. | MSE-I Sep 2025 (WhatsApp Sep 12 18:43:38) | — | — | Theory | ✦ 1 |
| CNC-17 | Connection-oriented vs Connectionless services. | MSE-II Nov 2025 (cnc.jpg) | — | 4 | Theory | ✦ 2 (MSE-II Nov 2025 + SEE Dec 2025) |
| CNC-18 | Optical Fiber Cable — Explain. | SEE Dec 2025 (COMPUTERNETWORKCOMMUNICATION PDF p1) | — | 3 | Theory | ✦ 1 |
| CNC-19 | Checksum error detection. | Handwritten (WhatsApp Sep 12 18:43:35) | — | — | Theory | ✦ 1 |

## Unit II — Network Layer

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| CNC-20 | IPv4 Datagram Header Format — All fields with diagram. | MSE-II Nov 2025 (cnc.jpg) | — | 5–8 | Theory + Diagram | ✦ 3 (MSE-II Nov 2025 + MSE-II Oct 2026 + SEE Dec 2025) |
| CNC-21 | Classful vs Classless Addressing + Subnetting numerical. | unit2_cnc(imp).pdf p1 (handwritten "Classful/Classless") | — | 3–8 | Theory + Numerical | ✦ 3 (Faculty imp + MSE-II Nov 2025 + SEE Dec 2025) |
| CNC-22 | Distance Vector Routing — Numerical: construct tables and show updates. | MSE-II Nov 2025 (cnc2.jpg) | — | 4–8 | Numerical | ✦ 3 (MSE-II Nov 2025 + MSE-II Oct 2026 + SEE Dec 2025) |
| CNC-23 | Dijkstra's Algorithm (Link State) — Numerical: find shortest paths from source. | MSE-II Nov 2025 (cnc2.jpg) | — | 4–8 | Numerical | ✦ 3 (MSE-II Nov 2025 + MSE-II Oct 2026 + SEE Dec 2025) |
| CNC-24 | IPv6 Header Format — comparison with IPv4. | unit2_cnc(imp).pdf p1 ("Imp") | — | 4 | Theory + Diagram | ✦ 2 (Faculty imp + SEE Dec 2025) |
| CNC-25 | Leaky Bucket vs Token Bucket — comparison + mechanism. | MSE-II Oct 2026 (WhatsApp Nov 28 12:58:14) | — | 4–6 | Theory + Comparison | ✦ 2 (MSE-II Oct 2026 + SEE Dec 2025) |
| CNC-26 | Virtual Circuit Network (VCN) — 3 phases + diagram. | MSE-II Nov 2025 (cnc.jpg) | — | 4–8 | Theory + Diagram | ✦ 2 (MSE-II Nov 2025 + SEE Dec 2025) |
| CNC-27 | Datagram vs Virtual Circuit — comparison. | MSE-II Oct 2026 (WhatsApp Nov 28 12:58:14) | — | 4 | Theory + Comparison | ✦ 2 (MSE-II Oct 2026 + MSE-II Nov 2025) |
| CNC-28 | ARP (Address Resolution Protocol) — Format and working. | Handwritten (WhatsApp Oct 29 14:10:02) | — | 3–4 | Theory | ✦ 1 |
| CNC-29 | Congestion Control — Traffic Throttling, Admission Control. | MSE-II Oct 2026 (WhatsApp Nov 28 12:58:27) | — | 3–4 | Theory | ✦ 2 (MSE-II Oct 2026 + SEE Dec 2025) |
| CNC-30 | QoS Techniques — Policing, Shaping. | MSE-II Oct 2026 (WhatsApp Nov 28 12:58:27 — MCQ) | — | — | Theory | ✦ 1 |
| CNC-31 | Subnetting numerical — given IP/prefix → subnet mask, host bits, ranges. | MSE-II Nov 2025 (cnc2.jpg) | — | 3–6 | Numerical | ✦ 2 (MSE-II Nov 2025 + SEE Dec 2025) |
| CNC-32 | Transparent & Non-transparent fragmentation. | MSE-II Oct 2026 (WhatsApp Nov 28 12:58:14) | — | 4 | Theory + Diagram | ✦ 1 |
| CNC-33 | Network Performance Criteria. | MSE-II Nov 2025 (cnc.jpg) | — | 4 | Theory | ✦ 1 |

## Unit III — Transport & Application Layer

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| CNC-34 | TCP Header Format — All fields with diagram. | SEE Dec 2025 (COMPUTERNETWORKCOMMUNICATION PDF p3) | — | 8 | Theory + Diagram | ✦ 1 |
| CNC-35 | HTTP — How it works (request/response). | SEE Dec 2025 (COMPUTERNETWORKCOMMUNICATION PDF p3) | — | 8 | Theory | ✦ 1 |
| CNC-36 | Transport Layer Services — Connection-oriented vs Connectionless. | SEE Dec 2025 (COMPUTERNETWORKCOMMUNICATION PDF p3) | — | 8 | Theory | ✦ 1 |
| CNC-37 | Electronic Mail — Mail Transfer Phases. | SEE Dec 2025 (COMPUTERNETWORKCOMMUNICATION PDF p3) | — | 8 | Theory | ✦ 1 |
| CNC-38 | DNS — Domain Name System. | SEE Dec 2025 (MCQ) | — | MCQ | Theory | ✦ 1 |

---

# THEORY OF COMPUTATION (CS3103-1)

## Unit I — Finite Automata & Regular Languages

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| TOC-1 | Construct DFA for language "contains substring awa" over {a, w}. | MSE-II Nov 2025 (toc.jpg) | — | 4 | Construction | ✦ 1 |
| TOC-2 | Construct DFA for "even a's and even b's" / "even a's or odd b's". | MSE-I Sep 2026 (WhatsApp Nov 28 13:00:10) | — | 4–8 | Construction | ✦ 3 (SEE Dec 2024 Q1a + MSE-I Sep 2026 + SEE Dec 2025) |
| TOC-3 | Construct DFA for "binary string divisible by 3". | MSE-I Sep 2026 (WhatsApp Nov 28 13:00:38) | — | 4 | Construction | ✦ 1 |
| TOC-4 | Construct DFA for "doesn't contain substring abc" or similar. | SEE Dec 2025 (toc.pdf p2) | — | 4–8 | Construction | ✦ 2 (SEE Dec 2024 Q1a/MCQ + SEE Dec 2025) |
| TOC-5 | NFA to DFA conversion — Subset Construction algorithm with transition table. | MSE-II Nov 2025 (toc2.jpg) | — | 4–8 | Algorithm + Table | ✦ 3 (MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025) |
| TOC-6 | ε-NFA to DFA conversion — With ε-closure computation. | SEE Dec 2025 (toc.pdf p2) | — | 4–8 | Algorithm | ✦ 3 (SEE Dec 2024 Q1b + SEE Dec 2025 + MSE-II Nov 2026) |
| TOC-7 | DFA Minimization — Table Filling Algorithm. | MSE-II Nov 2025 (toc2.jpg) | — | 8 | Algorithm + Table | ✦ 5 (SEE Dec 2024 Q4a + MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025 + MSE-I Sep 2026) |
| TOC-8 | Regular Expression — Write RE for given language constraints. | MSE-II Nov 2025 (toc.jpg) | — | 4–8 | Problem Solving | ✦ 4 (SEE Dec 2024 Q2a/MCQ + MSE-II Nov 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| TOC-9 | Automaton to RE — State Elimination Method. | SEE Dec 2025 (toc.pdf p2) | — | 4 | Diagram + Method | ✦ 3 (SEE Dec 2024 Q2b + SEE Dec 2025 + MSE-I Sep 2026) |
| TOC-10 | RE to NFA — Construction with ε-transitions. | SEE Dec 2025 (toc.pdf p2) | — | 4 | Construction | ✦ 3 (SEE Dec 2024 Q3c + SEE Dec 2025 + MSE-II Nov 2025) |
| TOC-11 | NFA to DFA — Lazy evaluation method. | MSE-II Nov 2025 (toc2.jpg) | — | 4 | Algorithm | ✦ 1 |
| TOC-12 | Pumping Lemma — Prove a language is not regular. | SEE Dec 2025 (toc.pdf p2) | — | 4 | Proof | ✦ 2 (SEE Dec 2024 Q3a/MCQ + SEE Dec 2025) |
| TOC-13 | Define DFA, NFA, Regular Language, String length, Alphabet power. | MSE-I Sep 2026 (WhatsApp Nov 28 13:00:10) | — | 8 | Theory (Definitions) | ✦ 2 (SEE Dec 2024 Q1a/MCQ + MSE-I Sep 2026) |
| TOC-14 | Differences between DFA, NFA, ε-NFA. | MSE-I Sep 2026 (WhatsApp Nov 28 13:00:38) | — | 4 | Theory | ✦ 2 (SEE Dec 2024 Q1b + MSE-I Sep 2026) |
| TOC-15 | Closure properties of regular languages. | SEE Dec 2025 (toc.pdf p3) | — | 4 | Proof | ✦ 2 (SEE Dec 2024 MCQ + SEE Dec 2025) |
| TOC-29 | What is automata? Why is it important to study it? | SEE Dec 2024 (CS3103-1) | Part B Q2c | 2 | Theory | ✦ 1 (SEE Dec 2024 Q2c) |
| TOC-30 | Extended transition function δ*(q, w) computation on ε-NFA. | SEE Dec 2024 (CS3103-1) | Part B Q3c, Part A MCQ #1 | 4 | Trace / Problem Solving | ✦ 1 (SEE Dec 2024 Q3c/MCQ) |

## Unit II — Context-Free Grammars & Pushdown Automata

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| TOC-16 | CFG Design — Write grammar for aⁿbⁿ, balanced parentheses, string length constraints. | MSE-II Nov 2025 (toc.jpg) | — | 4–8 | Problem Solving | ✦ 5 (SEE Dec 2024 Q5a/MCQ + MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025 + MSE-I Sep 2026) |
| TOC-17 | Ambiguous Grammar — Check using 2 parse trees + derivation for same string. | MSE-II Nov 2025 (toc.jpg) | — | 4–8 | Derivation + Parse Tree | ✦ 5 (SEE Dec 2024 Q4b/MCQ + MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025 + MSE-I Sep 2026) |
| TOC-18 | PDA Design — For balanced parentheses, aⁿbⁿ, wcwᴿ, etc. | MSE-II Nov 2025 (toc2.jpg) | — | 4–8 | Construction | ✦ 5 (SEE Dec 2024 Q6a + MSE-II Nov 2025 + MSE-II Nov 2026 + SEE Dec 2025 + MSE-I Sep 2026) |
| TOC-19 | Leftmost & Rightmost Derivation + Parse Tree for given grammar and string. | MSE-I Sep 2026 (WhatsApp Nov 28 13:00:10) | — | 4–8 | Derivation | ✦ 4 (SEE Dec 2024 Q5b + MSE-I Sep 2026 + SEE Dec 2025 + MSE-II Nov 2025) |
| TOC-20 | PDA Instantaneous Descriptions (IDs) — Trace PDA on given input. | MSE-II Nov 2026 (WhatsApp Nov 28 13:01:54) | — | 4 | Trace | ✦ 3 (SEE Dec 2024 Q6a + MSE-II Nov 2026 + SEE Dec 2025) |
| TOC-21 | Unambiguous Grammar Construction from ambiguous one. | SEE Dec 2025 (toc.pdf p3) | — | 8 | Problem Solving | ✦ 2 (SEE Dec 2024 Q4b + SEE Dec 2025) |
| TOC-22 | PDA — Acceptance by final state vs empty stack comparison. | SEE Dec 2025 (toc.pdf p3) | — | 4 | Theory | ✦ 1 |
| TOC-23 | Chomsky Normal Form (CNF) — Definition and properties. | MSE-II Nov 2025 (toc2.jpg) | — | 4–8 | Algorithm | ✦ 3 (SEE Dec 2024 Q7b + MSE-II Nov 2025 + SEE Dec 2025) |
| TOC-24 | Dangling else — Ambiguity in if-then-else grammar. | MSE-II Nov 2026 (WhatsApp Nov 28 13:02:07) | — | 4 | Problem | ✦ 1 |
| TOC-31 | Regular language complement closure proof — With suitable example, prove if L is regular, L complement is also regular. | SEE Dec 2024 (CS3103-1) | Part B Q6b | 4 | Proof | ✦ 1 (SEE Dec 2024 Q6b) |
| TOC-32 | Define Push Down Automata (PDA). | SEE Dec 2024 (CS3103-1) | Part B Q6c, Part A MCQ #10 | 2 | Theory (Definition) | ✦ 1 (SEE Dec 2024 Q6c/MCQ) |

## Unit III — Turing Machines & Advanced Topics

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| TOC-25 | Turing Machine Design — For 0ⁿ1ⁿ or similar + trace moves on input. | SEE Dec 2025 (toc.pdf p3-4) | — | 8 | Construction + Trace | ✦ 3 (SEE Dec 2024 Q8a + SEE Dec 2025 + MSE-II Nov 2026) |
| TOC-26 | CNF Conversion — Convert given grammar to Chomsky Normal Form. | SEE Dec 2025 (toc.pdf p3-4) | — | 8 | Algorithm | ✦ 3 (SEE Dec 2024 Q7b + SEE Dec 2025 + MSE-II Nov 2025) |
| TOC-27 | Eliminate useless productions — ε-productions, unit productions, unreachable symbols. | SEE Dec 2025 (toc.pdf p4) | — | 8 | Algorithm | ✦ 2 (SEE Dec 2024 Q7a/MCQ + SEE Dec 2025) |
| TOC-28 | TM 7-tuple definition. | SEE Dec 2025 (MCQ) | — | MCQ | Theory | ✦ 2 (SEE Dec 2024 Q8b/MCQ + SEE Dec 2025) |
| TOC-33 | Explain Chomsky's hierarchy with a neat diagram. | SEE Dec 2024 (CS3103-1) | Part B Q7c, Part A MCQ #17 | 4 | Theory + Diagram | ✦ 1 (SEE Dec 2024 Q7c/MCQ) |
| TOC-34 | Explain general structure of Multitape Turing Machine with diagram. | SEE Dec 2024 (CS3103-1) | Part B Q8b, Part A MCQ #20 | 5 | Theory + Diagram | ✦ 1 (SEE Dec 2024 Q8b/MCQ) |
| TOC-35 | Define recursively enumerable language. | SEE Dec 2024 (CS3103-1) | Part B Q8c, Part A MCQ #19 | 3 | Theory (Definition) | ✦ 1 (SEE Dec 2024 Q8c/MCQ) |

---

# INTRODUCTION TO DATA SCIENCE (CS1231-1)

## Unit I — Excel Basics, Text Functions, Data Analysis

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| IDS-1 | Extracting first/middle/last name using text functions (LEFT, RIGHT, MID, FIND, LEN). | MSE-I Sep 2024 (7aa896ec doc) | — | 3–5 | Formula Writing | ✦ 6+ (MSE-I Sep 2024 + MSE-I Jun 2025 + MSE-II Oct 2024 + MSE-II Nov 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| IDS-2 | FIND function to locate "+" symbol in a string. | MSE-I Jun 2025 (1bffd465 doc) | — | 3–4 | Formula Writing | ✦ 4 (MSE-I Jun 2025 + MSE-I Sep 2024 + MSE-I Sep 2026 + MSE-II Oct 2024) |
| IDS-3 | Spreadsheet terms — Cell, Worksheet, Workbook, Ribbon, Ribbon components. | MSE-I Sep 2024 (7aa896ec doc) | — | 4–5 | Theory | ✦ 4 (MSE-I Sep 2024 + MSE-I Jun 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| IDS-4 | Relative vs Absolute vs Mixed Cell Referencing + behavior when copying formulas. | MSE-I Sep 2024 (7aa896ec doc) | — | 3–5 | Theory + Examples | ✦ 4 (MSE-I Sep 2024 + MSE-I Jun 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| IDS-5 | Conditional Formatting — Types (Highlight Cells, Top/Bottom Rules, Data Bars, Color Scales, Icon Sets) + formula-based. | MSE-I Jun 2025 (1bffd465 doc) | — | 3–8 | Theory + Formula | ✦ 5 (MSE-I Jun 2025 + MSE-I Sep 2024 + MSE-II Nov 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| IDS-6 | Data Types — Data analysis vs analytics. Predictive/Descriptive/Statistical analysis. | MSE-I Sep 2024 (7aa896ec doc) | — | 3–6 | Theory | ✦ 3 (MSE-I Sep 2024 + MSE-I Jun 2025 + SEE Dec 2025) |
| IDS-7 | Date/Time Functions — DATEDIF, NOW, TODAY, EOMONTH, TEXT. Calculate gap in years/months/days. | MSE-I Jun 2025 (1bffd465 doc) | — | 3–5 | Syntax + Examples | ✦ 4 (MSE-I Jun 2025 + MSE-I Sep 2024 + MSE-II Oct 2024 + SEE Dec 2025) |
| IDS-8 | COUNTIF, SUMIF, COUNTIFS, SUMIFS — syntax and examples. | MSE-I Sep 2024 (7aa896ec doc) | — | — | Syntax | ✦ 2 (MSE-I Sep 2024 + MSE-I Sep 2026) |
| IDS-9 | Data cleaning functions — CLEAN, TRIM, SUBSTITUTE. | MSE-I Jun 2025 (1bffd465 doc) | — | 4 | Theory | ✦ 2 (MSE-I Jun 2025 + MSE-I Sep 2026) |
| IDS-10 | Subtotal and Outline features. | MSE-I Sep 2024 (7aa896ec doc) | — | 3–6 | Theory | ✦ 2 (MSE-I Sep 2024 + SEE Dec 2025) |
| IDS-11 | Sorting and Filtering (Auto filter, Custom filter, Advanced filter). | MSE-II Oct 2024 (CS1231-1 IDS Elective MSE 2) | — | 4–5 | Theory + Steps | ✦ 2 (MSE-II Oct 2024 + SEE Dec 2025) |
| IDS-12 | Charts for data visualization — types and when to use. | MSE-I Sep 2026 (WhatsApp Nov 28 12:57:25) | — | 3–6 | Theory | ✦ 2 (MSE-I Sep 2026 + SEE Dec 2025) |

## Unit II — Advanced Excel (Lookup, Pivot, What-If, Data Model)

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| IDS-13 | Lookup Functions — VLOOKUP, HLOOKUP syntax. XLOOKUP improvements. INDEX-MATCH. | MSE-II Oct 2024 (CS1231-1 IDS Elective MSE 2) | — | 4–6 | Syntax + Examples | ✦ 5 (MSE-II Oct 2024 + MSE-II Nov 2025 + MSE-III Nov 2024 + MSE-II Oct 2026 + SEE Dec 2025) |
| IDS-14 | Pivot Table — Definition, Components (Rows/Columns/Values/Filters), Creation Steps. | MSE-II Oct 2024 (CS1231-1 IDS Elective MSE 2) | — | 3–6 | Theory + Steps | ✦ 6 (MSE-II Oct 2024 + MSE-II Nov 2025 + MSE-III Nov 2024 + MSE-I Sep 2026 + MSE-II Oct 2026 + SEE Dec 2025) |
| IDS-15 | What-If Analysis — Goal Seek, Scenario Manager, Data Table with examples. | MSE-II Oct 2024 (CS1231-1 IDS Elective MSE 2) | — | 4–6 | Theory + Examples | ✦ 4 (MSE-II Oct 2024 + MSE-II Nov 2025 + MSE-I Sep 2026 + SEE Dec 2025) |
| IDS-16 | Data Validation — Types (Whole number, Decimal, List, Date, Time, Text length) + purpose. | MSE-II Oct 2024 (CS1231-1 IDS Elective MSE 2) | — | 3–5 | Theory + Steps | ✦ 4 (MSE-II Oct 2024 + MSE-II Nov 2025 + MSE-III Nov 2024 + SEE Dec 2025) |
| IDS-17 | Slicers and Timelines in PivotTable. | MSE-II Nov 2025 (CS1231-1 IDS V sem MSE 2) | — | 3–4 | Theory + Steps | ✦ 4 (MSE-II Nov 2025 + MSE-III Nov 2024 + MSE-II Oct 2026 + SEE Dec 2025) |
| IDS-18 | Financial Functions — PMT, FV, PV, NPV, IRR syntax and examples. | MSE-II Oct 2024 (CS1231-1 IDS Elective MSE 2) | — | 3–5 | Syntax | ✦ 3 (MSE-II Oct 2024 + MSE-III Nov 2024 + SEE Dec 2025) |
| IDS-19 | Data Consolidation — Methods (Position, Category, Formula). | MSE-III Nov 2024 (CS1231-1 IDS Elective MSE 3 QP) | — | 4–6 | Theory | ✦ 2 (MSE-III Nov 2024 + SEE Dec 2025) |
| IDS-20 | Data Model and Relationships in Excel. | MSE-II Nov 2025 (CS1231-1 IDS V sem MSE 2) | — | 4 | Theory | ✦ 2 (MSE-II Nov 2025 + SEE Dec 2025) |
| IDS-21 | Power View / Power Pivot overview. | MSE-III Nov 2024 (CS1231-1 IDS Elective MSE 3 QP) | — | 4 | Theory | ✦ 2 (MSE-III Nov 2024 + SEE Dec 2025) |
| IDS-22 | KPIs (Key Performance Indicators) in data analysis. | SEE Dec 2025 (INTRODUCTIONTODATASCIENCE PDF p2) | — | 4 | Theory | ✦ 1 |
| IDS-23 | Importing data from CSV/SQL into Excel. | MSE-II Oct 2026 (WhatsApp Nov 28 12:58:52) | — | 6 | Theory | ✦ 1 |

## Unit III — R Programming

| # | Question | Source File | Page | Marks | Type | Repetition |
|---|----------|-----------|------|-------|------|------------|
| IDS-24 | Control Structures in R — if, else, for, while, repeat with examples. | SEE Dec 2025 (INTRODUCTIONTODATASCIENCE PDF p3) | — | 8 | Syntax + Examples | ✦ 1 |
| IDS-25 | Vectors and Factors in R — creation, operations, levels. | SEE Dec 2025 (INTRODUCTIONTODATASCIENCE PDF p3) | — | 8 | Theory + Examples | ✦ 1 |
| IDS-26 | R Charts — barplot, hist, boxplot, scatter plots. | SEE Dec 2025 (INTRODUCTIONTODATASCIENCE PDF p3) | — | 8 | Syntax + Examples | ✦ 1 |
| IDS-27 | Argument matching in R functions. | SEE Dec 2025 (INTRODUCTIONTODATASCIENCE PDF p3) | — | 8 | Theory | ✦ 1 |

---

# UNIVERSAL HUMAN VALUES (UHV)

**NO questions extracted — ZERO resources in workspace.**

---

## REGISTER SUMMARY

| Subject | Total Questions Registered | Priority A Questions | Unit I | Unit II | Unit III |
|---------|---------------------------|---------------------|--------|---------|----------|
| OS | 54 | 21 | 24 | 16 | 14 |
| CNC | 38 | 14 | 19 | 14 | 5 |
| TOC | 35 | 13 | 17 | 11 | 7 |
| IDS | 27 | 12 | 12 | 11 | 4 |
| **TOTAL** | **154** | **60** | **72** | **52** | **30** |

> **Note:** Questions from older VTU-era papers (2018–2021, codes 17IS505/18IS505/16IS505) are included for OS with explicit notation. These are from a different syllabus (5 units, 10-mark questions) and cannot be treated identically to current CBCS papers, but they confirm recurring topic importance.

---

*All questions extracted from actual visual inspection of workspace files. No invented data.*
