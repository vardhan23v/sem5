# EXAM MASTER GUIDE
**V Sem B.Tech (CBCS) · NMAM Institute of Technology, Nitte**
OS (CS2004-1) · CNC (CS3001-1) · TOC (CS3103-1) · IDS (CS1231-1) · UHV
Target: 80–85+ per subject · Built 29 Nov 2026 from the five analysis files · IDS = *Introduction to Data Science* (Excel + R)

---

## 0. READ THIS FIRST (2 minutes)

### 0.1 What you can and cannot trust in this guide
- **Source limit.** Only the five Markdown analysis files were available when this was built. The original PYQ images/PDFs/DOCs, faculty lists and handwritten notes were **not** in the workspace, so nothing could be re-read against an original. Question wording, marks, years and counts are therefore **as recorded in the analysis files**, with the register ID (e.g. `OS-25`) traceable in `QUESTION_REGISTER.md`.
- **⚠ = the source files disagree or the item cannot be verified** → check the original paper before relying on it. **❓ = not recorded anywhere.**
- Anything without ⚠ is consistent across the source files (still not re-checked against originals).
- **Nothing here is a prediction.** "Why" lines state evidence only. No question is guaranteed.
- **UHV has no source material at all** — see Chapter 5. Nothing was invented for it.

### 0.2 Evidence codes (kept strictly separate)
| Code | Meaning |
|---|---|
| **SEE** | Current CBCS Semester-End Exam (100 marks) |
| **MSE** | Current CBCS mid-semester exam (20 marks: 4 MCQ + 2 × 8m) |
| **VTU** | Older VTU papers 2018–2021 (OS only; 5-unit syllabus, 10-mark questions). **Corroboration only — never added to CBCS counts.** |
| **FAC** | Faculty-important-question list (★ = star marking on the list) |
| **QA** | Handwritten Q&A collection / handwritten notes |
| **MCQ** | One-mark Part A appearance (flagged separately; not counted as a descriptive appearance) |
| `[PYQ]` | Actual question seen in ≥2 CBCS papers · `[PYQ-1]` seen once · `[FAC]` faculty-emphasised · `[INF]` inferred variation, **not seen in any paper** |

Paper codes used in every chapter: `D24` SEE Dec 2024 · `D25` SEE Dec 2025 · `J26` SEE Jul 2026 · `I-S25 / I-S26 / I-J25 / I-S24` MSE-I (Sep 2025 / Sep 2026 / Jun 2025 / Sep 2024) · `II-N25 / II-N26 / II-O26 / II-O24` MSE-II (Nov 2025 / Nov 2026 / Oct 2026 / Oct 2024) · `III-N24` MSE-III Nov 2024.
`†` = the A-status of that item leans on a `D25` attribution that cannot be separated into MCQ vs descriptive (see 0.5).

### 0.3 Priority rule used everywhere
- **A — Essential**: asked descriptively/numerically in ≥40 % of the subject's identified CBCS papers (OS ≥3 of 6, CNC ≥2 of 5, TOC ≥2 of 5, IDS ≥3 of 8) **or** in ≥2 SEEs (OS, TOC) **or** 1 CBCS paper + explicit faculty emphasis (★★+, "Imp", "V Imp") **or** principal content of a Unit III choice slot.
- **B — Important**: one CBCS descriptive appearance without faculty emphasis · faculty emphasis without a CBCS appearance · MCQ-only but tied to an A topic · VTU-only with ≥2 VTU appearances.
- **C — Backup**: VTU-only once · MCQ-only · unstarred faculty/handwritten only · syllabus coverage without paper evidence.
- Ranking inside A is by: SEE repetition → MSE repetition → marks → faculty emphasis → unit-slot coverage. **Most-repeated ≠ most valuable**: 8-mark Unit III questions and construction problems are ranked above equally-repeated 4-mark definitions.

### 0.4 Exam structure and what "80–85+" really needs
- **SEE:** Part A = 20 MCQ × 1 = 20. Part B = 5 questions × 16 = 80, chosen as **2 from Unit I, 2 from Unit II, 1 from Unit III**. Every 16-mark question is built from 2–3 *different* sub-topics (e.g. `6+6+4`, `8+8`, `10+6`), so one unprepared sub-part costs 4–10 marks.
- **Choice is limited.** OS Dec 2024: Unit I = 3 questions (do 2), Unit II = 2 questions (do both — no choice), Unit III = 3 questions (do 1). TOC Dec 2024: Unit I 3 (do 2), Unit II 3 (do 2), Unit III 2 (do 1). You cannot drop a sub-topic family and stay safe.
- **Realistic reading:** scoring 80–85+ means ≈ 65–68/80 in Part B and ≈ 17/20 in Part A. Preparing "the top 10–15 questions" is **not** enough. Plan = **all A + most B + an MCQ sweep** (MCQs repeat the same concepts as the descriptive questions — the per-subject MCQ lists are in Section F).
- **MSE:** 4 MCQ + 2 × 8m (usually a) 4 + b) 4).

### 0.5 Known weak spots in the evidence (so you can calibrate)
- Several counts in the source files **exceed what a paper can hold** (e.g. TOC "DFA construction: 6 appearances" with only 5 TOC papers; TOC `I-S26` credited with 10+ topics although an MSE is 4 MCQ + 2 × 8m). I report papers *as listed* and mark doubtful ones; treat per-paper attributions as "present in that paper, possibly as an MCQ or an internal option".
- For **CNC and IDS** the single SEE (`D25`) is credited with almost every topic. Format (MCQ vs descriptive) is not recorded → `†`.
- OS "appearance" figures in the old files mixed SEE + MSE + VTU + MCQ + faculty. Here they are split.

### 0.6 How to use
Per subject: **A** (ranked questions) → **B** (unit-wise topics) → **C** (numerical / construction) → **D** (theory & diagram answer anatomy) → **E** (backup) → **F** (last-minute list). Resolved conflicts between the old files are in the **Appendix** at the end.

---

**Contents:** Ch.1 OS · Ch.2 CNC · Ch.3 TOC · Ch.4 IDS · Ch.5 UHV · Appendix (conflicts resolved & unverifiable items)

---

# CHAPTER 1 — OPERATING SYSTEMS (CS2004-1)

**Identified CBCS papers (6):** SEE `D24`, `D25`, `J26` · MSE-I `I-S26` · MSE-II `II-N25`, `II-N26`. ⚠ Summary file says "4 MSE"; only 3 are identifiable from the file inventory (one "via handwritten" is unnamed).
**Other evidence:** VTU 2018–2021 (6 papers) · FAC (4 lists) · QA (15-page handwritten Q&A, **Unit I only**).

**Source map**
| Paper | File |
|---|---|
| D24 | `OS 2024 SEE (CS2004-1)` (extension not recorded) |
| D25 | `OPERATINGSYSTEMS-2025_copy.pdf` (p2 scheduling; p3 address numerical, per register) |
| J26 | `pyq_os (1).pdf` pp1–2 |
| II-N25 | `os.jpg`, `os2.jpg` |
| II-N26 | `WhatsApp Image 2026-11-28 at 12.59.15.jpeg`, `…12.59.30.jpeg` |
| I-S26 | `WhatsApp Image 2026-11-28 at 13.03.45.jpeg`, `…13.03.58.jpeg` |
| VTU | `pyq_os (1).pdf` pp3–11: SEE Jan–Feb 2021 (18IS505, pp3–4) · MSE-I Sep 2019 (pp5–6) · MSE-II Oct 2019 (pp7–8) · MSE-II Oct 2018 (p9) · SEE Nov–Dec 2019 (p10) · SEE Nov–Dec 2018 (p11) |
| FAC | Sep 17 (`…2026-09-17 at 20.10.37`, MSE-I list, PCB "Imp 10") · Oct 30 (`…10.09.52`, Memory ch.3: logical vs physical ★★★, swapping ★★★, fragmentation, paging ★★★★★) · Oct 30 (`…10.09.53`, sync/deadlock list) · Nov 2 (`…2026-11-02 at 15.48.56`, SEE list; critical section annotated "100% previous exp") · `unit2_cnc(imp).pdf` **p2 is OS Memory ch.3 (mixed file)** |
| QA | `Os imp qns and answers.pdf` (pp1–15) |

### Dec 2024 SEE paper map (as recorded; marks pattern `6+6+4` unless stated)
| Q | Unit slot | a | b | c |
|---|---|---|---|---|
| 1 | I | System calls + types (6) | Process states + diagram (6) | Multithreading ⚠ (4) |
| 2 | I | OS services "specific to the user" (6) | Round Robin, q = 2 ms, AT = 0, 4 processes (6) | IPC (4) |
| 3 | I | Preemptive SJF / SRTF, 4 processes, AT 0–3 (6) | Multithreading ⚠ (6) | Scheduling criteria — CPU utilisation, throughput, TAT, WT (4) |
| 4 | II | Race condition in Producer–Consumer, with example (6) | Resource Allocation Graph (6) | Logical/physical address bits (4) |
| 5 | II | Banker's algorithm (6) | Critical section + 3 requirements (6) | Semaphores (4) |
| 6 | III (as printed) | Paging + diagram (6) | Dining Philosophers (6) | Safety algorithm (4) |
| 7 | III | Page replacement — LRU & FIFO (8) | File allocation — contiguous & linked, pictorial (8) | — |
| 8 | III | Disk scheduling — FCFS & SSTF (8) | Page-fault handling + diagram (8) | — |

⚠ Which of Q1c/Q3b is "benefits" (4m) vs "models" (6m) is inferred from the marks pattern. ⚠ Unit placement differs by paper: in D24, synchronisation (Q4a, Q5b, Q5c) sits with **Unit II** and Paging/Dining Philosophers/Safety algorithm with **Unit III**; the old analysis says D25/J26 moved synchronisation into **Unit I** and kept Unit III strictly virtual memory/files/disk (⚠ not verifiable here; II-N25 and II-N26 also test synchronisation alongside deadlock/paging). **Study the topics, not the unit label.** Banker's Algorithm is a **Unit II (Deadlocks)** topic in every source except one erroneous table row (see Appendix).
⚠ D25 and J26 sub-question labels/marks are **not recorded** in the five files.

---

## 1A. HIGHEST-PRIORITY QUESTIONS (ranked)

> Format: Unit · marks · type. **SEE / MSE / VTU / FAC** evidence. *Wording* = as recorded/reconstructed. *Why* = evidence only.

**A1. Banker's Algorithm — numerical** · Unit II · 6m (D24 Q5a; MSE 4–6; VTU 10) · `[PYQ]` new data each time
- SEE: D24 Q5a (+MCQ) · D25 · J26 | MSE: II-N25 (os2.jpg) · II-N26 | VTU: 2019 · 2021 | FAC: —
- *Wording:* "Given Allocation, Max and Available matrices, compute the Need matrix, check whether the system is in a safe state and find the safe sequence." D24 Q5a = 5 processes × 3 resources (A, B, C). Resource-Request variant: VTU 2021 (10m) ⚠ register also lists J26 as "related".
- *Why:* 5 of 6 CBCS papers (every paper except MSE-I); 6-mark numerical; Unit II question with no internal choice in D24. Reg `OS-25/26`.

**A2. CPU-scheduling numericals (FCFS, SJF-preemptive/SRTF, Priority-preemptive, Round Robin)** · Unit I · 6m in SEE, 4m in MSE · `[PYQ]`
- SEE: D24 Q2b (RR q = 2 ms) & Q3a (SRTF) · D25 · J26 | MSE: II-N25 (FCFS 4m) · I-S26 (FCFS, Priority 4m) | VTU: 2019 · 2021
- *Wording:* "Draw the Gantt chart; calculate average waiting time and average turnaround time." Which algorithm sits in which paper is **⚠ inconsistent between files** → grid in C-1.
- *Why:* a scheduling numerical is in every SEE and in 2 of 3 MSEs; mechanical marks once the method is drilled. Reg `OS-11…14`.

**A3. Critical-Section Problem — structure + 3 requirements** · Unit I/II ⚠ · 6m (D24 Q5b), 4–5m (MSE) · `[PYQ]`
- SEE: D24 Q5b (+MCQ) · D25 · J26 | MSE: II-N25 · II-N26 | FAC: Nov 2 list ("100% previous exp" annotation ⚠ as quoted)
- *Wording:* "Explain the critical-section problem. What are the three requirements a solution must satisfy? Give the general structure of a process." Reg `OS-15`.
- *Why:* 5 of 6 papers.

**A4. Paging — basic method with hardware diagram** · Unit II · 6m (D24 Q6a) · `[PYQ]` + FAC ★★★★★
- SEE: D24 Q6a (+MCQ) · D25 · J26 | MSE: II-N26 | VTU: 2018 · 2019 | FAC: Oct 30 Memory ch.3 ★★★★★; note on list: "For MSE II Paging Hardware only till there [diagram]"
- *Why:* every SEE + highest faculty marking. Reg `OS-30`.

**A5. Semaphores — wait()/signal(), counting vs binary** · 4m · `[PYQ]`
- SEE: D24 Q5c · D25 · J26 | MSE: II-N25 · II-N26 | VTU: 2019 — 5 of 6 CBCS papers. Reg `OS-17`.

**A6. Classical synchronisation problems** · 4–6m · `[PYQ]`
- **Producer–Consumer** (bounded buffer, semaphores): SEE D24 Q4a (as "race condition in Producer–Consumer with example", 6m) · D25 · J26 | FAC Oct 30 | VTU 2018 · 2019.
- **Dining Philosophers**: SEE D24 Q6b (6m, +MCQ) · J26 | FAC | VTU 2019 (monitor solution).
- **Readers–Writers**: SEE D25 · D24 MCQ Q10 | FAC | VTU 2018. (Only one descriptive SEE appearance → treat as B-high but prepare with the other two.)
- *Why:* ≥2 SEEs for the first two; 6-mark slot. Reg `OS-19/20/21`.

**A7. Page-replacement numerical (FIFO, LRU; Optimal)** · Unit III · 8m · `[PYQ-1 in SEE]`
- SEE: D24 Q7a (LRU & FIFO, 8m) · J26 listed only as "related" ⚠ | VTU: 2018 · 2019 · 2021 (10m; reference string + 3 frames; Optimal included) — **Optimal is VTU-only**.
- *Wording (VTU 2018 p11 Q7a):* "Reference string 7,2,3,1,2,5,3,4,6,7,7,1,0,5,4,6,2,3,0,1 with 3 frames — page faults for LRU, FIFO, Optimal."
- *Why:* Unit III is one 16-mark question out of 3; numerical with no theory risk. Reg `OS-41`.

**A8. Page-fault handling — steps with diagram** · Unit III · 8m · `[PYQ]`
- SEE: D24 Q8b · J26 (8m) | VTU: 2018 · 2019 · 2021. Reg `OS-40`.

**A9. Disk-scheduling numerical (FCFS, SSTF, SCAN)** · Unit III · 8m · `[PYQ]`
- SEE: D24 Q8a (FCFS & SSTF, 8m) · J26 listed ⚠ (details not recorded) | VTU: 2018 p11 Q9a · 2019. SCAN/C-SCAN appear in checklists (C-SCAN `[INF]`). Reg `OS-42`.

**A10. Logical vs physical address — bit-calculation numerical** · Unit II · 4m · `[PYQ]`
- SEE: D24 Q4c · D25 (p3) · J26 | FAC Oct 30 ★★★ | VTU: 2018 · 2019. Reg `OS-31`.
- *Wording:* "Given number of pages, page size and number of frames, compute page-number bits, offset bits, logical and physical address bits."

**A11. Deadlock — 4 necessary conditions and prevention** · Unit II · 4–6m · `[PYQ]`
- SEE: D25 · J26 (prevention, 4m) · D24 MCQ Q14 (circular wait) | MSE: II-N25 · II-N26 | VTU 2018 · 2019. FAC ★★★. Reg `OS-24/28`.

**A12. Resource Allocation Graph (draw + detect deadlock)** · Unit II · 4–6m · `[PYQ]`
- SEE: D24 Q4b (6m) · J26 | MSE: II-N26 | VTU 2021. Reg `OS-27`.

**A13. System calls — definition, user/kernel mode, diagram, types** · Unit I · 5–6m · `[PYQ]`
- SEE: D24 Q1a · D25 · J26 (**all 3 SEEs**) | QA pp3–4. Reg `OS-2`. ⚠ Old analysis table ranked this B; checklist A — resolved to A.

**A14. Process states + transition diagram** · Unit I · 4–6m · `[PYQ]`
- SEE: D24 Q1b (+MCQ) · D25 | MSE: I-S26 | QA pp5–6 | VTU. Reg `OS-3`.

**A15. Peterson's solution (turn, flag[])** · 4m · `[PYQ]`
- SEE: D25 · J26 · D24 MCQ Q11 | MSE: II-N25 | FAC. Reg `OS-16`.

**A16. Race condition — define + example** · 4m · `[PYQ]`
- SEE: D24 Q4a · J26 | MSE: II-N26 | FAC. Reg `OS-18`.

**A17. Safety algorithm + Resource-Request algorithm (pseudocode)** · Unit II · 4m · `[PYQ]`
- SEE: D24 Q6c (4m) · D25 · J26 | FAC Oct 30 | VTU. Reg `OS-29`.

**A18. OS services (with diagram)** · Unit I · 4–6m · `[PYQ]`
- SEE: D24 Q2a (6m, "specific to the user") · J26 (+ D24 MCQ) | QA pp8–9 | VTU 2019. Reg `OS-7`. ⚠ Old analysis B vs checklist A → A (2 of 3 SEEs).

**A19. Scheduling criteria / definitions with formulas** · Unit I · 4m · `[PYQ]`
- SEE: D24 Q3c · D25 | MSE: II-N25 | QA pp7–8. Reg `OS-6`. (⚠ old analysis B; checklist A → A, 3 CBCS papers.)

**A20. Process Control Block** · Unit I · 4–5m · `[PYQ-1] + FAC "Imp 10"`
- SEE: D25 | FAC Sep 17 "Imp 10" | QA pp10–11. Reg `OS-8`. (Not asked in D24.)

**A21. Paging with TLB + diagram** · Unit II · 6m · `[PYQ-1] + FAC`
- SEE: J26 | FAC ★★ | VTU 2018. Reg `OS-32`.

**A22. Swapping — concept + diagram** · Unit II · 4m · `[PYQ-1] + FAC ★★★`
- SEE: D25 | FAC Oct 30 ★★★. Reg `OS-34`. ⚠ analysis table B vs checklist A → A (1 SEE + ★★★).

**A23. Inter-Process Communication — shared memory vs message passing (diagrams)** · Unit I · 4m · `[PYQ]`
- SEE: D24 Q2c (+MCQ) · D25 (sub-question label ❓) | QA p5 | VTU 2019. Reg `OS-4`. (⚠ analysis/checklist B → A: 2 of 3 SEEs.)

> **High-B, don't skip:** Multithreading models + benefits (D24 Q1c *and* Q3b — it sits in 2 of the 3 Unit I questions; `OS-5`) · File allocation (D24 Q7b, 8m) · Free-space management (J26, 8m) · Linker & Loader (J26, 5m).

---

## 1B. UNIT-WISE IMPORTANT TOPICS

### Unit I — Process management, scheduling, synchronisation
| Topic | Pri | Must cover |
|---|---|---|
| Process states + diagram | A | 5 states (New, Ready, Running, Waiting, Terminated); transitions: admitted, scheduler dispatch, interrupt, I/O-or-event wait, I/O-or-event completion, exit |
| PCB | A | Contents + diagram (see ⚠ count in D-3) |
| System calls | A | definition, user/kernel mode, system-call interface diagram (QA pp3–4), types |
| OS services | A | 9 services (QA pp8–9): user interface, program execution, I/O ops, file-system manipulation, communication, error detection, resource allocation, accounting, protection & security |
| Scheduling criteria | A | CPU utilisation, throughput, TAT = CT − AT, WT = TAT − BT, RT = first CPU − AT |
| Scheduling numericals | A | FCFS, SRTF, Priority (preemptive), RR (q = 2 ms) — Gantt, AWT, ATAT |
| Critical section, Peterson, semaphores, race condition | A | structure, 3 requirements (mutual exclusion, progress, bounded waiting), pseudocode |
| Producer–Consumer, Dining Philosophers, Readers–Writers | A | semaphore pseudocode + deadlock discussion |
| IPC | A | shared memory vs message passing, diagrams |
| Multithreading models + benefits | B | many-to-one, one-to-one, many-to-many; benefits: responsiveness, resource sharing, economy, scalability |
| Preemptive vs non-preemptive | B | comparison table (I-S26 + VTU 2019) |
| Linker & Loader | B | Source → compiler → object file → linker (+other objects) → executable → loader (+DLLs) → program in memory |
| Job / Ready / Device queues; LTS/STS/MTS | B | queueing diagram (QA pp10–13; J26) |
| Threads vs processes | B | comparison (QA only ⚠ no CBCS paper) |
| Monitor | C | definition + diagram (faculty ★ only; useful for Dining-Philosophers monitor solution) |
| Mutex lock | C | D24 MCQ Q13 only; software lock vs semaphore |
| Multilevel queue scheduling | C | VTU 2021 only |
| Context switch | C | overhead |

### Unit II — Deadlocks and memory management
| Topic | Pri | Must cover |
|---|---|---|
| Banker's algorithm | A | Need = Max − Allocation; safety algorithm; Resource-Request variant |
| 4 conditions, prevention, RAG | A | prevention = negate each condition; RAG symbols (request/assignment edges); cycle ⇒ deadlock only for single-instance resources |
| Safety + Resource-Request pseudocode | A | step-by-step |
| Paging, address bits, TLB diagram, swapping | A | page table, p/d split, frame number, TLB hit/miss |
| Deadlock detection (wait-for graph) | B | faculty ★ only |
| Deadlock recovery | B | process termination vs resource pre-emption |
| Fragmentation internal vs external | B | FAC ★★ + VTU 2018; no CBCS paper |
| TLB EAT numerical | B | VTU 2018, 2019 only; see C-4 |
| Segmentation (diagram + physical-address numerical) | B | VTU 2018/2019/2021 only |
| First / Best / Worst fit | B | VTU 2018/2019 only; dataset in C-7 |
| Page-table structures (hierarchical, hashed, inverted) | C | VTU 2021 + FAC ★ handwritten |
| Ostrich algorithm | C | one line |

### Unit III — Virtual memory, file systems, disk
| Topic | Pri | Must cover |
|---|---|---|
| Page-fault handling | A | 6 steps + diagram |
| Page replacement FIFO/LRU (+Optimal) | A | numerical; Belady's anomaly (FIFO) |
| Disk scheduling FCFS/SSTF/SCAN | A | total head movement; C-SCAN `[INF]` |
| Demand paging, virtual memory | B | concept + advantages (D24 MCQ Q17 + VTU ×3); cover inside the page-fault answer |
| File allocation — contiguous, linked, indexed | B | pictorial representation (D24 Q7b 8m; VTU 2019/2021) |
| Free-space management — bitmap, linked list | B | J26 8m + VTU 2019 (⚠ priority differed across files; resolved B) |
| Belady's anomaly | B | D25 MCQ |
| File operations (any 5), directory structures, access methods | B | VTU only (2 each) |
| Thrashing; in-memory FS structure | C | VTU only (1 each) |
| C-LOOK, copy-on-write | C | no evidence |

---

## 1C. NUMERICAL / PROBLEM-SOLVING

**C-1 CPU scheduling — what was asked where** (⚠ files conflict at algorithm level; D24 is the only paper recorded in detail)
| Algorithm | CBCS evidence | VTU | Marks |
|---|---|---|---|
| FCFS | II-N25 (4m) · I-S26 (4m) · D25 · J26 · D24 MCQ ⚠ | 2019 | 4 |
| SJF preemptive (SRTF) | D24 Q3a (6m, 4 proc, AT 0–3) · D25 ⚠ (register lists it; MUST_PREPARE doesn't) | 2019 | 6 |
| Priority (preemptive) | I-S26 (4m) · D25 · J26 | 2021 | 4–6 |
| Round Robin, q = 2 ms | D24 Q2b (AT = 0, 4 proc) · D25 · J26 | 2019 | 6 |
Method: Gantt chart → CT; TAT = CT − AT; WT = TAT − BT; RT = first CPU − AT; averages. Practise each of the four with 2 data sets, **including arrival times > 0 and preemption points** (SRTF/Priority/RR ready-queue ordering when an arrival coincides with a quantum expiry).

**C-2 Banker's algorithm** — variations to practise: (a) 5 processes × 3 resource types (A,B,C) — the D24 pattern; (b) 4 resource types; (c) "can this request be granted?" via Resource-Request algorithm (VTU 2021). Steps: Need = Max − Alloc → Work = Available, Finish = false → pick i with Need_i ≤ Work → Work += Alloc_i → repeat → safe sequence or unsafe.

**C-3 Address calculation (paging)** — pages × page size = logical address space; logical bits = log₂(pages) + log₂(page size) = p + d; physical bits = log₂(frames) + d. Also practise translating a given logical address through a given page table.

**C-4 TLB effective access time (VTU only)** — as recorded in sources: EAT = h·(t_TLB + t_mem) + (1 − h)·(t_TLB + 2·t_mem) (single-level page table).

**C-5 Page replacement** — VTU 2018 dataset (3 frames): 7,2,3,1,2,5,3,4,6,7,7,1,0,5,4,6,2,3,0,1.
*Self-check (computed while building this guide, not from any source):* **FIFO 17 · LRU 18 · Optimal 13** faults. D24 Q7a data are ❓ not recorded.

**C-6 Disk scheduling** — VTU 2018 p11 Q9a: 5000 cylinders (0–4999), head 2150, previous 1805; queue 2069, 1212, 2296, 2800, 544, 1618, 356, 1523, 4965, 3681.
*Self-check (computed, head moving toward higher cylinders, SCAN goes to 4999):* **FCFS 13011 · SSTF 7586 · SCAN 7492**. State your C-SCAN/LOOK convention explicitly if you attempt them (whether the return sweep is counted varies).

**C-7 First/Best/Worst fit (VTU 2018 p11 Q6, 10m)** — memory in order: Process 1 | Empty 60 | Process 2 | Process 3 | Empty 52 | Empty 100 blocks; new job needs 52 blocks; show memory after each strategy for fixed and dynamic partitions. *Self-check:* first-fit → the 60 hole (8 left) · best-fit → the 52 hole (exact) · worst-fit → the 100 hole (48 left).

**C-8 Segmentation** — given segment table (base, limit), translate (s, d); trap if d ≥ limit (VTU; no dataset recorded).

---

## 1D. THEORY & DIAGRAM — what a full answer contains

| Question | Expected answer components |
|---|---|
| **D-1 Critical section** | structure: entry / critical / exit / remainder section loop; 3 requirements with one-line meaning each; why a solution is needed (race on shared data) |
| **D-2 Peterson's** | shared `turn`, `flag[2]`; code: set `flag[i]=true; turn=j; while(flag[j] && turn==j);` → CS → `flag[i]=false`; argument for mutual exclusion, progress, bounded waiting; limitation on modern reordering (one line) |
| **D-3 PCB** | definition ("data structure holding information about a process"); contents as listed in QA p10 = **8** (state, number, program counter, CPU registers, CPU-scheduling info, memory-management info, accounting info, I/O status info); QA diagram p11 shows 6 (state, number, PC, registers, memory limits, open-files list). ⚠ checklist says "7" — not supported by either QA list. Write the 8, draw the table |
| **D-4 Semaphore** | `wait(S): while(S<=0); S--;` `signal(S): S++;` atomicity; counting (unrestricted) vs binary (0/1 = mutex); busy waiting → block/wakeup implementation; usage example |
| **D-5 Producer–Consumer** | semaphores `mutex=1, empty=n, full=0`; producer: wait(empty) wait(mutex) add signal(mutex) signal(full); consumer symmetric; explain race without them (D24 framing) |
| **D-6 Readers–Writers** | `mutex=1, wrt=1, readcount=0`; first reader locks writers, last reader releases; writer starvation remark |
| **D-7 Dining Philosophers** | 5 philosophers/5 chopstick semaphores; naïve solution deadlocks; fixes (≤4 seated, pick both or none, asymmetric); monitor version (VTU 2019) |
| **D-8 Deadlock** | 4 conditions with one-line meaning; RAG notation; cycle rule; prevention = break each condition; detection (wait-for graph); recovery (terminate / pre-empt) |
| **D-9 Safety / Resource-Request** | Work/Finish steps; request ≤ Need, ≤ Available, pretend-allocate, run safety, roll back if unsafe |
| **D-10 Paging** | logical address (p, d) → page table (PTBR) → frame f → physical (f, d) → memory; TLB path: hit/miss; no external fragmentation, internal fragmentation in last page |
| **D-11 Process states** | 5 states + labelled transitions |
| **D-12 System calls** | definition; user→kernel trap; interface diagram (app → syscall interface → implementation → return); 6 usual types: process control, file management, device management, information maintenance, communication, protection (standard list — not in QA text) |
| **D-13 OS services** | the 9 services above with one line each + diagram |
| **D-14 Threads** | multithreading models with diagrams; 4 benefits |
| **D-15 IPC** | shared memory vs message passing, with diagrams |
| **D-16 Page-fault handling** | (1) reference → trap on invalid bit (2) check internal table: illegal vs not in memory (3) find free frame (4) schedule disk read (5) update page table/internal table (6) restart instruction; diagram |
| **D-17 Linker & loader** | QA p14–15 diagram and definitions |
| **D-18 File allocation / free space** | contiguous (start+length), linked (pointer per block), indexed (index block) — pictures, pros/cons; bitmap vs linked list |

---

## 1E. BACKUP QUESTIONS (not safe to ignore — coverage of thin units)
- Unit I: threads vs processes; preemptive vs non-preemptive; Linker & Loader; Job/Ready/Device queues + LTS/STS; monitor; multilevel queue (VTU 6m); mutex lock; OS definition + characteristics (QA p2, J26 MCQ).
- Unit II: fragmentation (internal vs external); segmentation numerical; first/best/worst fit; TLB EAT; deadlock detection and recovery; hashed vs inverted page table (VTU 10m).
- Unit III: file allocation (contiguous & linked, 8m in D24); free-space management (8m in J26); demand paging; virtual-memory concept; Belady's anomaly; file operations; directory structures (acyclic-graph and tree-level — VTU 2018); in-memory FS structure; access methods; thrashing.

---

## 1F. LAST-MINUTE REFERENCE — OS
**Prepare first (A):** Banker's · 4 scheduling numericals · Critical section · Peterson · Semaphores · Race condition · Producer–Consumer / Dining Philosophers / Readers–Writers · Paging diagram · Logical/physical bits · TLB diagram · Swapping · Deadlock conditions + prevention · RAG · Safety/Request algorithms · Page fault · Page replacement (FIFO/LRU/Optimal) · Disk scheduling (FCFS/SSTF/SCAN) · System calls · Process states · PCB · OS services · Scheduling criteria · IPC.
**Then (B):** Multithreading · File allocation · Free-space management · Linker/Loader · Demand paging · Fragmentation · Segmentation · Fit strategies · TLB EAT · Deadlock detection/recovery · Queues/schedulers · Preemptive vs non-preemptive.
**Backup (C):** monitor · mutex · multilevel queue · thrashing · directory structures · file operations/access methods · hashed/inverted tables · in-memory FS · C-LOOK · copy-on-write.
**MCQ sweep (recorded D24/D25 MCQs):** OS user interface (Q2) · linker (Q3) · Readers–Writers (Q10) · Peterson's `turn`/`flag` (Q11) · mutex lock (Q13) · circular wait (Q14) · demand paging (Q17) · linked allocation (Q19) · Belady's anomaly (D25). Other MCQs ❓ not recorded.

---

# CHAPTER 2 — COMPUTER NETWORK AND COMMUNICATIONS (CS3001-1)

**Identified CBCS papers (5):** SEE `D25` · MSE-I `I-S25`, `I-S26` · MSE-II `II-N25`, `II-O26`. **Only one SEE exists**, so SEE-level repetition cannot be measured; recurrence below is MSE-heavy. `†` = leans on an unverified `D25` attribution (0.5).
**Other evidence:** FAC/handwritten lists (3 sources).

**Source map**
| Paper | File |
|---|---|
| D25 | `COMPUTERNETWORKCOMMUNICATION-2025_copy.pdf` (pp1–2 Units I–II; p3 Unit III) |
| I-S25 | `WhatsApp Image 2026-09-12 at 18.43.38.jpeg` |
| I-S26 | `WhatsApp Image 2026-11-28 at 13.02.29.jpeg`, `…13.02.48.jpeg` |
| II-N25 | `cnc.jpg`, `cnc2.jpg` |
| II-O26 | `WhatsApp Image 2026-11-28 at 12.58.14.jpeg`, `…12.58.27.jpeg` |
| FAC / handwritten | `unit2_cnc(imp) .pdf` p1 (Unit 2: "Classful/Classless", Distance-Vector "Imp", IPv6 "Imp") · `…2026-09-12 at 18.43.34 (1).jpeg` & `…18.43.35.jpeg` (MSE/SEE list: Shannon "V Imp Prob", Ethernet "V Imp", CSMA/CD) · `…2026-10-29 at 14.10.02.jpeg` (MSE-II topics, ARP) |

**D25 Unit III (recorded):** four 8-mark topics — TCP header · HTTP · Transport-layer services (connection-oriented vs connectionless) · E-mail / mail-transfer phases (+ DNS as MCQ). ⚠ Which two form one 16-mark question is ❓ not recorded → prepare **both pairs**.
⚠ CSMA/CD (Unit I topic) is credited to `II-N25` in the register — unit placement of that MSE-II paper not verifiable.

---

## 2A. HIGHEST-PRIORITY QUESTIONS (ranked)

**A1. OSI model (7 layers, functions) + TCP/IP model and comparison** · Unit I · 8m (I-S26), 4–10 · `[PYQ]`
- SEE: D25† | MSE: I-S25 · I-S26 (OSI); TCP/IP: I-S26 + D25†. Reg `CNC-3/4`.
- *Wording:* "Explain the OSI reference model with functions of each layer; compare with TCP/IP."
- *Why:* only 8-mark Unit I item on record, 3 papers.

**A2. IPv4 datagram header format — all fields with diagram** · Unit II · 5–8m · `[PYQ]`
- MSE: II-N25 · II-O26 | SEE: D25† | FAC ★★★. Reg `CNC-20`. (3 papers.)

**A3. Distance-Vector routing — numerical** · Unit II · 4–8m · `[PYQ]`
- MSE: II-N25 (cnc2.jpg) · II-O26 | SEE: D25† | FAC "Imp". Reg `CNC-22`.
- *Wording:* "Construct distance-vector tables for the given network; show the updated tables after one exchange."

**A4. Dijkstra / link-state — numerical** · Unit II · 4–8m · `[PYQ]`
- MSE: II-N25 · II-O26 | SEE: D25†. Reg `CNC-23`. Pair with A3 (both on the same page of II-N25).

**A5. Classful vs classless addressing + subnetting** · Unit II · 3–8m · `[PYQ]`
- MSE: II-N25 | SEE: D25† | FAC `unit2_cnc` p1. Reg `CNC-21/31`. (Subnetting numerical: II-N25 + D25†; **not** in II-O26.)
- *Wording:* "Given an IP address/prefix, find subnet mask, number of subnets/hosts, address range."

**A6. CRC — encoding and decoding numerical** · Unit I · 4–6m · `[PYQ]`
- MSE: I-S25 · I-S26 | SEE: D25†. Reg `CNC-11`.
- *Wording:* "Given dataword and divisor: do the binary division, find the remainder, form the codeword."

**A7. Line coding — draw waveforms for a bit stream** · Unit I · 3–5m · `[PYQ]`
- MSE: I-S25 · I-S26 | SEE: D25†. Reg `CNC-8`. NRZ-L, NRZ-I, Manchester, Differential Manchester.

**A8. Network topologies — mesh, star, bus, ring (+ advantages/disadvantages)** · Unit I · 5–8m · `[PYQ]`
- MSE: I-S25 · I-S26 | SEE: D25†. Reg `CNC-2`.

**A9. TCP header format — all fields with diagram** · Unit III · 8m · `[PYQ-1]` (slot coverage)
- SEE: D25 (p3). Reg `CNC-34`. Unit III is one 16-mark question.

**A10. HTTP — how it works** · Unit III · 8m · `[PYQ-1]` (slot coverage)
- SEE: D25 (p3). Reg `CNC-35`. Request/response, methods, persistent vs non-persistent.

**A11. CSMA/CD — with flow diagram** · Unit I · 5–6m · `[PYQ]`
- MSE: II-N25 | SEE: D25† | handwritten list. Reg `CNC-12`.

**A12. Data communication — characteristics and components with diagram** · Unit I · 4–5m · `[PYQ]`
- MSE: I-S25 · I-S26 | SEE: D25†. Reg `CNC-1`.
- ⚠ **Count conflict:** register says "5 characteristics + 3 components"; checklist names only 4 characteristics (delivery, accuracy, timeliness, jitter; fifth left blank) and 3 components (sender, receiver, medium). The usual textbook lists are 4 characteristics and 5 components (message, sender, receiver, medium, protocol). **Verify against `…18.43.38.jpeg` (I-S25) and the I-S26 pages before writing.**

**A13. Shannon capacity + Nyquist — numerical** · Unit I · 3–4m · `[PYQ]` + FAC "V Imp Prob"
- MSE: I-S26 | SEE: D25† | handwritten list. Reg `CNC-7`.

**A14. Ethernet frame format with diagram** · Unit I · 4–5m · `[PYQ-1]` + FAC "V Imp"
- SEE: D25† | handwritten list. Reg `CNC-9`.

**A15. Bit stuffing and byte stuffing (with examples)** · Unit I · 5m · `[PYQ]`
- MSE: I-S25 | SEE: D25†. Reg `CNC-10`.

**A16. IPv6 header + comparison with IPv4** · Unit II · 4m · `[PYQ-1]` + FAC "Imp"
- SEE: D25† | FAC `unit2_cnc` p1. Reg `CNC-24`.

**A17. Leaky bucket vs token bucket** · Unit II · 4–6m · `[PYQ]`
- MSE: II-O26 | SEE: D25†. Reg `CNC-25`.

**A18. Virtual-circuit network — 3 phases + diagram** · Unit II · 4–8m · `[PYQ]`
- MSE: II-N25 | SEE: D25†. Reg `CNC-26`.

**A19. Datagram vs virtual-circuit approach** · Unit II · 4m · `[PYQ]`
- MSE: II-O26 · II-N25. Reg `CNC-27`.

**A20. Signal impairment — attenuation, distortion, noise** · Unit I · 4m · `[PYQ]`
- MSE: I-S26 | SEE: D25†. Reg `CNC-6`.

**A21. Bandwidth, throughput, latency, jitter — definitions** · Unit I · 3–4m · `[PYQ]`
- MSE: I-S26 | SEE: D25†. Reg `CNC-15`. (⚠ analysis B, checklist A → A.)

**A22. Transmission media — guided and unguided** · Unit I · 3–5m · `[PYQ]`
- MSE: I-S26 | SEE: D25†. Reg `CNC-14`.

**A23. Connection-oriented vs connectionless services** · Unit I · 4m · `[PYQ]`
- MSE: II-N25 | SEE: D25†. Reg `CNC-17`.

**A24. Congestion control — traffic throttling, admission control** · Unit II · 3–4m · `[PYQ]`
- MSE: II-O26 | SEE: D25†. Reg `CNC-29`.

> **High-B, prepare after the list above:** Transport-layer services and E-mail phases (the other Unit III pair — 8m each, D25; needed if that question is the one you choose) · ARP (handwritten list only) · Parity check · Packet switching · Fragmentation · Network performance criteria · DNS.

---

## 2B. UNIT-WISE IMPORTANT TOPICS

### Unit I — Data communication, physical layer, data link layer
| Topic | Pri | Must cover |
|---|---|---|
| Data communication characteristics + components | A | diagram; ⚠ see A12 count issue |
| Data-flow modes | B | simplex / half-duplex / full-duplex with diagrams (I-S25 only) |
| Topologies | A | mesh (n(n−1)/2 links, n−1 ports/device), star, bus, ring — diagram, advantages, disadvantages |
| OSI + TCP/IP | A | 7 layers with 2–3 functions each; 4-layer TCP/IP; mapping table |
| Signal impairment | A | attenuation, distortion, noise |
| Bandwidth, throughput, latency, jitter | A | definitions |
| Shannon + Nyquist | A | formulas in C-3 |
| Line coding | A | rules in C-2 |
| Ethernet frame | A | preamble, SFD, destination, source, type/length, data, CRC |
| Bit stuffing / byte stuffing | A | rules in C-4 |
| CRC | A | C-1 |
| CSMA/CD | A | flow diagram; persistence (1-, p-, non-persistent); collision detection/backoff |
| Transmission media | A | guided (twisted pair, coaxial, fibre) / unguided (radio, microwave, infrared) |
| Parity check, checksum | B | even/odd, 2-D parity; checksum (handwritten list) |
| Network types LAN/MAN/WAN | B | I-S25 |
| Connection-oriented vs connectionless | A | II-N25 + D25† |
| Optical fibre cable | B | D25 (3m), single appearance |
| Packet switching (store-and-forward) | B | handwritten list |

### Unit II — Network layer
| Topic | Pri | Must cover |
|---|---|---|
| IPv4 header | A | Version, IHL, Type of Service, Total Length, Identification, Flags, Fragment Offset, TTL, Protocol, Header Checksum, Source IP, Destination IP (+ Options/Padding) with bit sizes |
| Classful / classless + subnetting | A | class ranges & default masks; CIDR; C-5 |
| Distance Vector, Dijkstra | A | C-6, C-7 |
| IPv6 | A | 8 base-header fields; reasons for transition; comparison table |
| Leaky vs token bucket | A | mechanism + comparison |
| VCN (3 phases), datagram vs VC | A | setup / data transfer / teardown; comparison table |
| ARP | B | format + working (handwritten only) |
| Congestion control | A | traffic throttling, admission control, load shedding |
| QoS (policing, shaping) | B | II-O26 MCQ ⚠ (analysis also lists one descriptive; register lists MCQ only) |
| Fragmentation (transparent vs non-transparent) | B | II-O26 (4m) |
| Network performance criteria | B | II-N25 (4m) |
| Link-state routing (explanation) | B | 4m, one paper; largely covered inside the Dijkstra answer |
| RARP, DHCP, IGMP | C | no evidence |

### Unit III — Transport and application layer
| Topic | Pri | Must cover |
|---|---|---|
| TCP header | A | source/destination port, sequence no., ack no., data offset, flags (URG, ACK, PSH, RST, SYN, FIN), window, checksum, urgent pointer, options |
| HTTP | A | request/response, methods (GET, POST, PUT, DELETE), persistent vs non-persistent |
| Transport-layer services | B+ | other pair — connection-oriented vs connectionless, multiplexing/demultiplexing |
| E-mail + mail-transfer phases | B+ | SMTP, POP3, IMAP; phases |
| DNS | B | MCQ in D25; hierarchy, resolution |
| UDP vs TCP | B | comparison (not in any paper — checklist) |
| FTP, Telnet | C | MCQ only |

---

## 2C. NUMERICAL / CONSTRUCTION

**C-1 CRC** — *Encode:* append (divisor length − 1) zeros to dataword → modulo-2 (XOR) division → remainder = CRC → codeword = dataword + CRC. *Decode:* divide received codeword by divisor; remainder 0 ⇒ accept. If a polynomial is given (e.g. x³ + x + 1 → 1011), convert first. Practise 2 problems each (encode and decode incl. one with an error).

**C-2 Line coding** (state your convention; sources note either polarity for Manchester): NRZ-L — level = bit value; NRZ-I — transition on 1, none on 0; Manchester — mid-bit transition for every bit (direction encodes the bit: low→high = 1, high→low = 0, "or inverted"); Differential Manchester — mid-bit transition always; transition at bit start for 0, none for 1. Practise 2 different bit streams.

**C-3 Data-rate limits** — Nyquist (noiseless): bit rate = 2 × B × log₂ L. Shannon: C = B × log₂(1 + SNR); convert dB with SNR = 10^(dB/10). Practise 2 numericals.

**C-4 Stuffing** — *Bit:* insert a 0 after five consecutive 1s (flag = 01111110). *Byte:* insert an ESC byte before any flag/ESC byte in the data. Give a worked example for each on a given data string.

**C-5 Subnetting** — given IP/prefix: subnet mask; borrowed bits → 2^n subnets; hosts/subnet = 2^h − 2; network address, first/last host, broadcast, range. Classful: A 1–126, B 128–191, C 192–223, D 224–239, E reserved. Practise 3 (checklist plan).

**C-6 Distance vector** — initial table per router (cost to directly connected, ∞ otherwise) → neighbour exchange → D_x(y) = min over neighbours v of [c(x,v) + D_v(y)] → table after one round. Practise 2 topologies.

**C-7 Dijkstra** — table: visited set + distance/predecessor array; choose minimum unvisited, relax neighbours; final shortest-path tree. Practise 2 graphs.

**C-8 `[INF]`** Parity/2-D parity on a given data word; topology link counts for n devices.

---

## 2D. THEORY & DIAGRAM — what a full answer contains
| Question | Expected components |
|---|---|
| **OSI / TCP-IP** | 7 layers top→bottom with unit of data and 2–3 functions each; TCP/IP 4 layers; mapping/comparison table (reference model vs protocol suite; layers count; strict vs loose layering) |
| **Topologies** | diagram + formula for links + ≥2 advantages and ≥2 disadvantages for each of the four |
| **IPv4 header** | diagram with all fields and bit widths (4+4+8+16 / 16+3+13 / 8+8+16 / 32 / 32 / options) |
| **IPv6** | 8 base-header fields; no fragmentation by routers, no header checksum, 128-bit addresses; comparison table |
| **CSMA/CD** | carrier sense → transmit → detect collision → jam → backoff → retry flow; persistence methods; minimum frame size link to collision detection |
| **Ethernet frame** | preamble (7B), SFD (1B), destination (6B), source (6B), type/length (2B), data (46–1500B), CRC (4B) (standard values — sizes not in the source files) |
| **TCP header** | diagram of all fields; features (connection-oriented, reliable, flow & congestion control) |
| **HTTP** | client–server request/response; request line, headers, body; methods; status codes; persistent vs non-persistent |
| **VCN** | 3 phases; diagram of virtual-circuit identifiers; compare with datagram |
| **Leaky vs token bucket** | mechanism of each; burst handling; comparison table |
| **Transport services / e-mail** | multiplexing/demultiplexing, connection-oriented vs connectionless; user agent / MTA / MAA, SMTP-POP3-IMAP, phases |

---

## 2E. BACKUP QUESTIONS
Optical fibre cable · parity/checksum · packet switching · network types · data-flow modes · transmission media · fragmentation (transparent vs non-transparent) · network performance criteria · QoS techniques · link-state explanation · ARP format and working · DNS hierarchy · FTP/Telnet · UDP vs TCP · congestion-control approaches.

---

## 2F. LAST-MINUTE REFERENCE — CNC
**Prepare first (A):** OSI + TCP/IP · IPv4 header · Distance Vector · Dijkstra · Subnetting/classful · CRC · Line coding · Topologies · TCP header · HTTP · CSMA/CD · Data-communication characteristics/components (verify count) · Shannon/Nyquist · Ethernet frame · Bit/byte stuffing · IPv6 · Leaky vs token bucket · VCN · Datagram vs VC · Signal impairment · BW/throughput/latency/jitter · Transmission media · Connection-oriented vs connectionless · Congestion control.
**Then (B):** Transport-layer services · E-mail phases · DNS · ARP · Parity/checksum · Packet switching · Data-flow modes · Network types · Fragmentation · Network performance · QoS · Optical fibre · link-state explanation.
**Backup (C):** FTP/Telnet · RARP/DHCP/IGMP · UDP vs TCP (no paper evidence).
**MCQ sweep (recorded):** DNS (D25) · QoS policing/shaping (II-O26) · Telnet/FTP (D25). Others ❓ not recorded.

---

# CHAPTER 3 — THEORY OF COMPUTATION (CS3103-1)

**Identified CBCS papers (5):** SEE `D24`, `D25` · MSE-I `I-S26` · MSE-II `II-N25`, `II-N26`. Recurrence below is "n of 5 papers".
⚠ Old files claim e.g. "DFA construction 6 appearances" (> 5 papers: MCQs/sub-parts counted) and credit `I-S26` with ≥10 topics (an MSE holds 4 MCQ + 2 × 8m). Per-paper attributions below are as registered; read "present in that paper" loosely.

**Source map**
| Paper | File |
|---|---|
| D24 | `TOC 2024 SEE (CS3103-1)` |
| D25 | `toc .pdf` (p2 Unit I constructions; p3 closure/unambiguous/PDA acceptance; pp3–4 TM/CNF; p4 simplification) |
| II-N25 | `toc.jpg`, `toc2.jpg` (+ photocopies `…2026-09-12 at 18.43.36 (1).jpeg`, `…18.43.37 (1).jpeg`) |
| I-S26 | `WhatsApp Image 2026-11-28 at 13.00.10.jpeg`, `…13.00.38.jpeg` |
| II-N26 | `WhatsApp Image 2026-11-28 at 13.01.54.jpeg`, `…13.02.07.jpeg` |
(⚠ `…18.43.38 (1).jpeg` is listed under TOC in the inventory but is an OS J26 page — ignore for TOC.) No TOC faculty lists exist.

### Dec 2024 SEE paper map (as recorded in `COMPLETE_EXAM_ANALYSIS` Part 7B)
| Q | Unit | Split | a | b | c |
|---|---|---|---|---|---|
| 1 | I | 8+8 ⚠ | DFA for **4 languages** (8) | ε-NFA → DFA (8) | — |
| 2 | I | 8+6+2 | Regular expressions, **4 languages** (8) | DFA → RE, state elimination (6) | "What is automata? Why study it?" (2) |
| 3 | I | 8+4+4 | Pumping lemma (8) | δ\*(p, aab) on an ε-NFA (4) | RE → ε-NFA (4) |
| 4 | II | 8+8 | DFA minimisation, table filling (8) | Ambiguity + unambiguous grammar, operators right-associative (8) | — |
| 5 | II | 10+6 | CFG for **4 languages** (10) | Leftmost/rightmost derivation + parse tree (6) | — |
| 6 | II | 10+4+2 | PDA — **2 PDAs + ID trace** (10) | If L regular then L′ regular, with example (4) | Define PDA (2) |
| 7 | III | 8+4+4 | Eliminate ε / unit / useless productions (8) | CNF (4) | Chomsky hierarchy with diagram (4) |
| 8 | III | 8+5+3 | Turing machine for aⁿbⁿ + moves (8) | Multitape TM — structure + diagram (5) | Define recursively enumerable language (3) |
Unit choice: Unit I 2 of 3 · Unit II 2 of 3 · Unit III 1 of 2.
⚠ **Marks:** the paper's Q1 header prints "18 marks" but the sub-parts sum to 16 (kept as recorded). ⚠ **Label conflict:** the register labels the δ\* question "Q3c"; Part 7B (and the RE→ε-NFA = Q3c entries in both files) imply **Q3b**. ⚠ DFA minimisation (Q4a) and closure (Q6b) sit in **Unit II** in the paper, although the old topic tables list them under Unit I; `I-S26` also contains minimisation. ⚠ Register notes that Q1a/Q1b also carried "define DFA" / "NFA vs DFA" parts — not confirmed by Part 7B. **Notation (δ\*(p, aab), L′, wcwᴿ) is kept exactly as recorded; do not "correct" it.** The specific languages inside the 4-language bundles (Q1a, Q2a, Q5a) are ❓ not recorded.
**Pattern:** ≈ 83 % of Part B marks (106/128) were constructions, conversions, derivations, proofs or traces; ≈ 17 % definitions/diagrams. Bundled prompts carry ≈ 2 marks per language.

---

## 3A. HIGHEST-PRIORITY QUESTIONS (ranked)

**A1. DFA minimisation — table-filling algorithm** · Unit II (⚠ also in I-S26) · 8m · `[PYQ]`
- SEE: D24 Q4a · D25 | MSE: II-N25 · II-N26 · I-S26 — **5 of 5 papers**. Reg `TOC-7`.
- *Why:* only item in every paper; 8m fixed algorithm.

**A2. CFG design for given languages** · Unit II · 4–10m · `[PYQ]`
- SEE: D24 Q5a (10m, 4 languages) · D25 | MSE: II-N25 · II-N26 · I-S26 — **5 of 5**. Reg `TOC-16`.
- *Languages recorded:* aⁿbⁿ, balanced parentheses, string-length constraints; checklist adds palindromes (wcwᴿ) and equal a's/b's `[INF]`.

**A3. Ambiguity check + unambiguous grammar** · Unit II · 4–8m · `[PYQ]`
- SEE: D24 Q4b (8m, right-associative operators) · D25 (8m unambiguous construction) | MSE: II-N25 · II-N26 · I-S26 — **5 of 5**. Reg `TOC-17/21`. Method: find a string with two parse trees (or two leftmost derivations).

**A4. PDA design + instantaneous descriptions (IDs)** · Unit II · 4–10m · `[PYQ]`
- SEE: D24 Q6a (10m: 2 PDAs + ID trace) · D25 | MSE: II-N25 · II-N26 · I-S26 — **5 of 5** (IDs: D24, D25, II-N26). Reg `TOC-18/20`.
- *Languages recorded:* balanced parentheses, aⁿbⁿ, wcwᴿ.

**A5. DFA construction for given languages** · Unit I · 4–8m · `[PYQ]`
- SEE: D24 Q1a (4 languages, 8m) · D25 | MSE: II-N25 · I-S26 — 4 of 5 (⚠ not credited to II-N26). Reg `TOC-1…4`.
- *Languages recorded:* contains substring **awa** over {a,w} (II-N25, 4m) · even a's and even b's / even a's **or** odd b's (D24, I-S26, D25) · binary string divisible by 3 (I-S26, 4m) · does **not** contain substring abc "or similar" (D24 incl. MCQ, D25).

**A6. NFA → DFA (subset construction) and ε-NFA → DFA (ε-closure)** · Unit I · 4–8m · `[PYQ]`
- ε-NFA→DFA: D24 Q1b (8m) · D25 · II-N26 | NFA→DFA: II-N25 · II-N26 · D25 (D24 used ε-NFA instead) — 4 of 5. Reg `TOC-5/6`; lazy-evaluation variant II-N25 (4m, `TOC-11`).

**A7. Regular-expression writing** · Unit I · 4–8m · `[PYQ]`
- SEE: D24 Q2a (4 languages, 8m) · D25 | MSE: II-N25 · I-S26 — 4 of 5. Reg `TOC-8`.

**A8. Leftmost & rightmost derivation + parse tree** · Unit II · 4–8m · `[PYQ]`
- SEE: D24 Q5b (6m) · D25 | MSE: I-S26 · II-N25 — 4 of 5. Reg `TOC-19`.

**A9. Turing-machine design + moves on an input** · Unit III · 8m · `[PYQ]`
- SEE: D24 Q8a (aⁿbⁿ) · D25 ("0ⁿ1ⁿ or similar") | MSE: II-N26 — 3 of 5. Reg `TOC-25`. (0ⁿ1ⁿ2ⁿ appears only in MUST_PREPARE/checklist → `[INF]`.)

**A10. Eliminate ε-, unit and useless productions** · Unit III · 8m · `[PYQ]`
- SEE: D24 Q7a · D25 (p4) — **both SEEs**; D24 MCQs Q9, Q13 (unit productions / non-generating symbols). Reg `TOC-27`. ⚠ Old priority inconsistent (analysis A / MUST_PREPARE backup / checklist A) → **A**.

**A11. CNF conversion** · Unit III · 4–8m · `[PYQ]`
- SEE: D24 Q7b (4m) · D25 (8m) | MSE: II-N25 — 3 of 5. Reg `TOC-23/26`. Pair with A10 (same D24 question).

**A12. Pumping lemma — prove a language is not regular** · Unit I · 8m (D24), 4m (D25) · `[PYQ]`
- SEE: D24 Q3a (8m, + MCQ Q5) · D25 (4m) — **both SEEs**; not in any MSE. Reg `TOC-12`. ⚠ Missing from the old Top-45; analysis B vs checklist/summary A → **A**.

**A13. DFA → RE by state elimination** · Unit I · 4–6m · `[PYQ]`
- SEE: D24 Q2b (6m) · D25 | MSE: I-S26 — 3 of 5. Reg `TOC-9`.

**A14. RE → ε-NFA (Thompson-style construction)** · Unit I · 4m · `[PYQ]`
- SEE: D24 Q3c · D25 | MSE: II-N25 — 3 of 5. Reg `TOC-10`.

**A15. Closure of regular languages (complement proof with example)** · Unit II · 4m · `[PYQ]`
- SEE: D24 Q6b (+MCQ Q14) · D25 (4m). Reg `TOC-15/31`. ⚠ old files B → A (2 SEEs).

> **High-B (cheap, seen once):** Chomsky hierarchy with diagram (D24 Q7c 4m + MCQ) · Multitape TM (D24 Q8b 5m + MCQ) · δ\* trace on ε-NFA (D24 Q3b 4m) · PDA acceptance by final state vs empty stack (D25 4m) · Dangling-else ambiguity (II-N26 4m) · NFA vs DFA vs ε-NFA (I-S26 4m) · "Define DFA, NFA, regular language, string length, alphabet power" (I-S26 8m) · Define RE language (D24 Q8c 3m).

---

## 3B. UNIT-WISE IMPORTANT TOPICS
### Unit I — Finite automata and regular languages
| Topic | Pri | Must cover |
|---|---|---|
| DFA construction | A | 5-tuple; ≥5 language types (C-1) |
| NFA→DFA, ε-NFA→DFA | A | subset construction table; ε-closure |
| RE writing, state elimination, RE→ε-NFA | A | C-3…C-5 |
| Pumping lemma | A | statement + adversary-game proof template |
| NFA vs DFA vs ε-NFA | B | 3–4 differences |
| δ̂ / δ\* | B | definition + trace (D24 Q3b) |
| Basic definitions | B | alphabet, string, length, language, Σ\*, power of alphabet (I-S26 8m) |
| Lazy NFA→DFA | B | II-N25 |
| Automata — what and why | C | D24 Q2c 2m |
| Myhill–Nerode | C | no evidence |

### Unit II — CFG and PDA (+ minimisation, closure as placed in D24)
| Topic | Pri | Must cover |
|---|---|---|
| DFA minimisation | A | mark distinguishable pairs iteratively; merge unmarked |
| Closure properties (regular) | A | union, concatenation, star, complement, intersection; complement proof (needs complete DFA) |
| CFG design | A | C-6 |
| Ambiguity, unambiguous grammar | A | two parse trees; rewrite with precedence/associativity |
| LMD/RMD + parse tree | A | step-by-step |
| PDA design + IDs | A | (q, remaining input, stack) trace |
| PDA acceptance (final state vs empty stack) | B | D25 |
| Dangling else | B | II-N26 |
| CFL closure | B | union/concat yes; intersection/complement no; CFL ∩ regular = CFL (D24 MCQ Q15) |
| Define PDA, CFG | B | 7-tuple / 4-tuple (D24 Q6c 2m) |
| GNF | C | no evidence |

### Unit III — Simplification, CNF, TM, hierarchy
| Topic | Pri | Must cover |
|---|---|---|
| Useless / ε / unit elimination | A | nullable variables; unit-pair removal; non-generating then non-reachable |
| CNF | A | steps: remove ε → unit → useless → convert to A→BC / A→a |
| TM design + trace | A | state diagram + moves for a sample string |
| Chomsky hierarchy | B | Type 0–3, language class, automaton, neat nested diagram |
| Multitape TM | B | structure + diagram |
| RE language definition | B | + recursive vs RE distinction |
| TM tuple definition | B | ⚠ checklist writes (Q, Σ, Γ, δ, q₀, qₐ, qᵣ); other texts use (Q, Σ, Γ, δ, q₀, B, F) — **use your class-notes convention**; MCQ in D24 & D25 |
| Halting problem, Church–Turing, decidability | C | no paper evidence |

**Unit III slot logic:** you answer **one** of two 16-mark questions. D24 Q7 = simplification + CNF + hierarchy; Q8 = TM + multitape + RE language. Prepare **both packages** (A10 + A11 + hierarchy; A9 + multitape + RE-lang).

---

## 3C. CONSTRUCTION / PROBLEM-SOLVING
- **C-1 DFA** — practise: contains a given substring (awa) · does not contain a substring (abc) · even a's and even b's / even a's or odd b's · binary divisible by 3 · ends with a pattern · plus 4-language bundles (2 marks each).
- **C-2 Conversions** — NFA→DFA table; ε-closure of every state first for ε-NFA; 2 problems each.
- **C-3 DFA minimisation** — 2 problems: table of pairs → mark (accepting, non-accepting) → iterate → merge.
- **C-4 RE** — 4–5 language descriptions per sitting (bundle of 4 = 8m).
- **C-5 State elimination / RE→ε-NFA** — 1–2 problems each.
- **C-6 CFG** — aⁿbⁿ (n ≥ 1) · balanced parentheses · palindromes wcwᴿ · equal numbers of a and b · length constraints (4 designs).
- **C-7 Ambiguity** — given grammar → string with two derivations/parse trees; unambiguous version (right-associative operators — D24; if-then-else — II-N26).
- **C-8 Derivations** — LMD and RMD + parse tree for a given string (2 problems).
- **C-9 PDA** — aⁿbⁿ · balanced parentheses · wcwᴿ; trace IDs for a string (3 designs + 2 traces).
- **C-10 Simplification + CNF** — one complete grammar through ε → unit → useless → CNF.
- **C-11 Turing machine** — aⁿbⁿ / 0ⁿ1ⁿ with full move sequence for a short string; optionally 0ⁿ1ⁿ2ⁿ `[INF]`.
- **C-12 Pumping lemma** — aⁿbⁿ and ww′ (as written in checklist) — full contradiction proof.

---

## 3D. THEORY — what a full answer contains
| Question | Expected components |
|---|---|
| Pumping lemma (8m) | statement (∃p, any s ∈ L with |s| ≥ p, s = xyz, |xy| ≤ p, |y| ≥ 1, xyⁱz ∈ L ∀ i ≥ 0); assume regular → choose s → show some i leaves L → contradiction |
| Complement closure (4m) | build complete DFA, swap accepting/non-accepting states; worked example |
| Ambiguity | definition + two parse trees for one string + disambiguated grammar |
| PDA | 7-tuple, transition δ, ID notation `(q, w, γ)` ⊢ `(q′, w′, γ′)`, final-state vs empty-stack acceptance |
| Chomsky hierarchy (4m) | table: Type 0 recursively enumerable / TM · Type 1 context-sensitive / LBA · Type 2 context-free / PDA · Type 3 regular / FA; nested-sets diagram |
| Multitape TM (5m) | k tapes with independent heads, finite control, δ over k-tuples, equivalence to single-tape TM; diagram |
| RE language (3m) | a language accepted by some TM (may loop on non-members); vs recursive |
| CNF | every production A → BC or A → a; ordered conversion steps with a worked example |
| NFA vs DFA vs ε-NFA | transition type, determinism, ε-moves, power (equal), conversion cost |
| Table-filling | base case (accepting vs non-accepting), induction on distinguishability, merge unmarked pairs |

---

## 3E. BACKUP QUESTIONS
Automata — what/why (2m) · Define PDA/CFG/TM (2–3m) · Chomsky hierarchy · Multitape TM · Recursively enumerable definition · δ\* on ε-NFA · NFA vs DFA vs ε-NFA · definitions bundle · lazy NFA→DFA · dangling else · PDA final-state vs empty-stack · CFL closure and CFL ∩ regular · Halting problem / decidability · GNF.

---

## 3F. LAST-MINUTE REFERENCE — TOC
**Prepare first (A):** DFA minimisation · CFG design · Ambiguity + unambiguous grammar · PDA + IDs · DFA construction · NFA/ε-NFA→DFA · RE writing · LMD/RMD + parse trees · TM design + trace · ε/unit/useless elimination · CNF · Pumping lemma · State elimination · RE→ε-NFA · Closure/complement proof.
**Then (B):** Chomsky hierarchy · Multitape TM · δ\* trace · PDA acceptance modes · Dangling else · NFA vs DFA vs ε-NFA · basic definitions · RE-language definition · lazy subset construction · CFL closure.
**Backup (C):** automata importance · Halting problem/Church–Turing · GNF · Myhill–Nerode.
**MCQ sweep (recorded D24/D25):** δ̂ (D24 Q1; D25) · pumping lemma (Q5) · unit productions / non-generating symbols (Q9, Q13) · PDA definition (Q10) · regular closure (Q14) · CFL ∩ regular (Q15) · Chomsky hierarchy (Q17; Type 0 in D25) · recursively enumerable (Q19) · multitape TM (Q20) · TM 7-tuple (D25).

---

# CHAPTER 4 — INTRODUCTION TO DATA SCIENCE (CS1231-1) — Excel + R

**Identified CBCS papers (8):** SEE `D25` · MSE-I `I-S24`, `I-J25`, `I-S26` · MSE-II `II-O24`, `II-N25`, `II-O26` · MSE-III `III-N24`. Richest subject for MSE evidence, **thinnest for SEE** (one SEE). `†` = leans on `D25`, whose per-topic format (MCQ vs descriptive) is not recorded (0.5).
⚠ Counts conflict across files: summary says "8 MSE"; analysis says "10 distinct papers" (its own breakdown sums to 9); the file inventory supports **7 MSE + 1 SEE + 1 MSE-I scheme**. The 2024 papers are labelled "Elective" (`III-N24`, `II-O24`) — cohort/syllabus equivalence ⚠ not verified.

**Source map**
| Paper | File |
|---|---|
| D25 | `INTRODUCTIONTODATASCIENCE-2025_copy.pdf` (p2 KPIs; p3 R topics) — duplicate copy `1773118684545_CS1231-1-…_copy (1).pdf` is the same paper |
| I-S24 | `7aa896ec-….doc` |
| I-J25 | `1bffd465-….doc` (MSE-I Jun 2025) |
| I-S26 | `WhatsApp Image 2026-11-28 at 12.57.25.jpeg`, `…12.57.45.jpeg` |
| II-O24 | `CS1231-1 IDS Elective MSE 2.pdf` |
| II-N25 | `CS1231-1 IDS V sem MSE 2.pdf` |
| II-O26 | `WhatsApp Image 2026-11-28 at 12.58.52.jpeg` |
| III-N24 | `CS1231-1 IDS Elective MSE 3 QP.pdf` |
| Scheme | `IDS-MSE-1 _Scheme & Solution.pdf` (MSE-I scheme; which MSE-I ❓ not recorded — use it for the expected marking style) |

**D25 Unit III (R, recorded):** four 8-mark topics — control structures · vectors and factors · R charts · argument matching. ⚠ Which two form one 16-mark question is ❓ → prepare all four.

---

## 4A. HIGHEST-PRIORITY QUESTIONS (ranked)

**A1. Extract first / middle / last name using text functions (LEFT, RIGHT, MID, FIND, LEN)** · Unit I · 3–5m · `[PYQ]`
- MSE: I-S24 · I-J25 · II-O24 · II-N25 · I-S26 | SEE: D25† — **6 of 8**. Reg `IDS-1`.
- *Why:* most repeated formula question; fully mechanical.

**A2. Pivot table — definition, components (Rows / Columns / Values / Filters), creation steps** · Unit II · 3–6m · `[PYQ]`
- MSE: II-O24 · II-N25 · III-N24 · I-S26 · II-O26 | SEE: D25† — **6 of 8**. Reg `IDS-14`.

**A3. Lookup functions — VLOOKUP, HLOOKUP, XLOOKUP, INDEX-MATCH** · Unit II · 4–6m · `[PYQ]`
- MSE: II-O24 · II-N25 · III-N24 · II-O26 | SEE: D25† — 5 of 8. Reg `IDS-13`.

**A4. Conditional formatting — types + formula-based rule** · Unit I · 3–8m · `[PYQ]`
- MSE: I-J25 · I-S24 · II-N25 · I-S26 | SEE: D25† — 5 of 8. Reg `IDS-5`. (Highest mark ceiling among the Unit I items.)

**A5. What-If analysis — Goal Seek, Scenario Manager, Data Table (with examples)** · Unit II · 4–6m · `[PYQ]`
- MSE: II-O24 · II-N25 · I-S26 | SEE: D25† — 4 of 8. Reg `IDS-15`.

**A6. FIND to locate "+" in a string (incl. second occurrence)** · Unit I · 3–4m · `[PYQ]`
- MSE: I-J25 · I-S24 · I-S26 · II-O24 — 4 of 8 (not credited to SEE). Reg `IDS-2`. Exact asked task ❓ not recorded (see C-2 variations).

**A7. Date/time functions — DATEDIF, NOW, TODAY, EOMONTH, TEXT; gap in years/months/days** · Unit I · 3–5m · `[PYQ]`
- MSE: I-J25 · I-S24 · II-O24 | SEE: D25† — 4 of 8. Reg `IDS-7`.

**A8. Relative vs absolute vs mixed cell referencing (copy behaviour)** · Unit I · 3–5m · `[PYQ]`
- MSE: I-S24 · I-J25 · I-S26 | SEE: D25† — 4 of 8. Reg `IDS-4`.

**A9. Data validation — types and purpose** · Unit II · 3–5m · `[PYQ]`
- MSE: II-O24 · II-N25 · III-N24 | SEE: D25† — 4 of 8. Reg `IDS-16`.

**A10. Slicers and timelines in a PivotTable** · Unit II · 3–4m · `[PYQ]`
- MSE: II-N25 · III-N24 · II-O26 | SEE: D25† — 4 of 8. Reg `IDS-17`.

**A11. Spreadsheet terms — cell, worksheet, workbook, ribbon and its components** · Unit I · 4–5m · `[PYQ]`
- MSE: I-S24 · I-J25 · I-S26 | SEE: D25† — 4 of 8. Reg `IDS-3`.

**A12. Data analysis vs data analytics; types of analysis** · Unit I · 3–6m · `[PYQ]`
- MSE: I-S24 · I-J25 | SEE: D25† — 3 of 8 (only 2 are MSE). Reg `IDS-6`. ⚠ type lists differ: register "predictive / descriptive / statistical"; checklist "descriptive / diagnostic / predictive / prescriptive" — cover both lists.

**A13. Financial functions — PMT, FV, PV, NPV, IRR (syntax + example)** · Unit II · 3–5m · `[PYQ]`
- MSE: II-O24 · III-N24 | SEE: D25† — 3 of 8 (only 2 are MSE). Reg `IDS-18`. ⚠ analysis/checklist B → A (3 papers, same as A12).

**A14. R control structures — if/else, for, while, repeat (with examples)** · Unit III · 8m · `[PYQ-1]` (slot coverage)
- SEE: D25 (p3). Reg `IDS-24`.

**A15. Vectors and factors in R — creation, operations, levels** · Unit III · 8m · `[PYQ-1]` (slot coverage)
- SEE: D25 (p3). Reg `IDS-25`.

> **High-B:** R charts — barplot, hist, boxplot, scatter (D25 8m, `IDS-26`) · Argument matching in R (D25 8m, `IDS-27`) · Data consolidation (III-N24 + D25†, 4–6m) · Data model & relationships (II-N25 + D25†, 4m) · Power View / Power Pivot (III-N24 + D25†, 4m) · COUNTIF/SUMIF family (I-S24, I-S26) · CLEAN/TRIM (I-J25, I-S26) · Subtotal & outline (I-S24 + D25†) · Sort & filter (II-O24 + D25†) · Charts (I-S26 + D25†) · Import CSV/SQL (II-O26, 6m) · KPIs (D25, 4m).

---

## 4B. UNIT-WISE IMPORTANT TOPICS
### Unit I — Excel basics, text functions, data analysis fundamentals
| Topic | Pri | Must cover |
|---|---|---|
| Name extraction (text functions) | A | formulas in C-1 |
| FIND for "+" | A | C-2 |
| Conditional formatting | A | 5 built-in types + formula rule (C-4) |
| Referencing | A | relative / absolute / mixed + what changes on copy right/down |
| Date/time functions | A | C-3 |
| Spreadsheet terms, ribbon | A | cell, worksheet, workbook; ribbon → tabs → groups → commands |
| Data analysis vs analytics + types | A | definitions + difference |
| COUNTIF, SUMIF, COUNTIFS, SUMIFS | B | syntax + example |
| CLEAN, TRIM, SUBSTITUTE | B | CLEAN removes non-printable, TRIM removes extra spaces |
| Subtotal + outline | B | purpose, steps |
| Sorting, filtering | B | single/multi-column, custom; AutoFilter, custom, advanced |
| Charts | B | when to use bar / line / pie / scatter / histogram |
| Arithmetic functions | C | SUM, AVERAGE, MIN, MAX, COUNT |
| CONCAT/TEXTJOIN, Flash Fill | C | no evidence |

### Unit II — Advanced Excel
| Topic | Pri | Must cover |
|---|---|---|
| Lookup functions | A | syntax in C-5 + differences |
| Pivot table, slicers, timelines | A | C-6 |
| What-If analysis | A | C-7 |
| Data validation | A | types + input message + error alert |
| Financial functions | A | C-8 |
| Data consolidation | B | by position, by category, formulas/3-D references |
| Data model + relationships | B | tables, relationship keys |
| Power View / Power Pivot | B | overview |
| KPIs | B | definition + examples |
| Import CSV / SQL data | B | steps (6m in II-O26) |
| Pivot chart | C | create from PivotTable |
| Power Query, DAX | C | no evidence |

### Unit III — R programming
| Topic | Pri | Must cover |
|---|---|---|
| Control structures | A | if/else, for, while, repeat+break (+ next), each with a runnable example |
| Vectors, factors | A | creation, arithmetic/logical ops, indexing, functions; `factor()`, `levels()` |
| R charts | B | `barplot`, `hist`, `boxplot`, `plot` — with titles/labels/colour arguments |
| Argument matching | B | exact, partial, positional |
| Visualisation packages | B | ggplot2 (grammar of graphics), plotly (interactive) — D25 MCQ |
| Lists, `seq()`, data frames, apply family | C | `seq()`/List/Factor appeared only as MCQs |

---

## 4C. FORMULA / PROBLEM-SOLVING (preserve exactly)
**C-1 Names in A1** (full name "First Middle Last"):
- First: `=LEFT(A1, FIND(" ",A1)-1)`
- Middle: `=MID(A1, FIND(" ",A1)+1, FIND(" ",A1,FIND(" ",A1)+1)-FIND(" ",A1)-1)`
- Last: `=RIGHT(A1, LEN(A1)-FIND(" ",A1,FIND(" ",A1)+1))`
- Two-part name `[INF]`: last = `=RIGHT(A1, LEN(A1)-FIND(" ",A1))`.
Syntax: `LEFT(text,n)` · `RIGHT(text,n)` · `MID(text,start,n)` · `FIND(find_text,within_text,[start])` · `LEN(text)` · `SUBSTITUTE(text,old,new)`.

**C-2 "+" variations** (the checklist gives only these; the exact PYQ task is ❓): position `=FIND("+",A1)`; second occurrence `=FIND("+",A1,FIND("+",A1)+1)`. `[INF]` text before/after: `=LEFT(A1,FIND("+",A1)-1)` · `=MID(A1,FIND("+",A1)+1,LEN(A1))`.

**C-3 Dates:** `DATEDIF(start,end,"Y"/"M"/"D")` (also "YM", "MD", "YD") · `NOW()` date+time · `TODAY()` date · `EOMONTH(start,months)` · `TEXT(value,format)`. Combined gap `[INF]`: `=DATEDIF(A1,B1,"Y")&" years, "&DATEDIF(A1,B1,"YM")&" months, "&DATEDIF(A1,B1,"MD")&" days"`.

**C-4 Conditional formatting:** built-in types — Highlight Cells Rules, Top/Bottom Rules, Data Bars, Color Scales, Icon Sets. Formula-based (Home → Conditional Formatting → New Rule → *Use a formula…*) with IF/AND/OR/MAX/MIN. `[INF]` patterns: highlight maximum `=A2=MAX($A$2:$A$20)`; minimum with `MIN`; whole row `=$C2>=40`; both conditions `=AND($B2>50,$C2<30)`. Note the `$` — mixed referencing is what makes row-wide rules work.

**C-5 Lookups:** `VLOOKUP(lookup_value, table_array, col_index_num, [range_lookup])` (TRUE approximate, FALSE exact; looks right only) · `HLOOKUP(lookup_value, table_array, row_index_num, [range_lookup])` · `XLOOKUP(lookup_value, lookup_array, return_array, [if_not_found], [match_mode])` (bidirectional, no column index) · `INDEX(return_range, MATCH(lookup_value, lookup_range, 0))` (can look left).

**C-6 Pivot table:** definition (interactive summary table); four areas Rows / Columns / Values / Filters; steps — select data → Insert → PivotTable → choose range & location → drag fields; **slicer** = visual button filter; **timeline** = date-field filter; pivot chart from the PivotTable.

**C-7 What-If:** *Goal Seek* — set cell / to value / by changing cell (one input, finds it); *Scenario Manager* — named sets of changing cells (best/worst/most-likely) + summary; *Data Table* — one-variable and two-variable (row/column input cells). Include "when to use which".

**C-8 Financial:** `PMT(rate,nper,pv,[fv],[type])` · `FV(rate,nper,pmt,[pv],[type])` · `PV(rate,nper,pmt,[fv],[type])` · `NPV(rate,value1,…)` · `IRR(values,[guess])`. Keep the rate per period consistent with nper (monthly rate for monthly periods).

**C-9 Data validation:** types — whole number, decimal, list (drop-down), date, time, text length, custom; input message; error alert (stop/warning/information).

**C-10 R:** `if (cond) {…} else {…}` · `for (i in 1:10) {…}` · `while (cond) {…}` · `repeat { …; if (cond) break }` · vectors `c(1,2,3)`, `1:10`, `seq(1,10,2)`, `length() sum() mean() sort()` · factors `factor(x)`, `levels(f)` · charts `barplot(v)`, `hist(v)`, `boxplot(v)`, `plot(x,y)`.

---

## 4D. THEORY — what a full answer contains
| Question | Expected components |
|---|---|
| Spreadsheet terms / ribbon | definition of cell, worksheet, workbook; ribbon = tabs → groups → commands (Home, Insert, Formulas, Data, Review, View) |
| Data analysis vs analytics | definitions; difference (examining past data vs using it to predict/prescribe); the type lists (see A12 ⚠) |
| Conditional formatting | 5 built-in types with one-line use each + formula-based rule with example |
| Referencing | A1 / $A$1 / $A1 / A$1; what each does when copied down and right; example |
| Pivot table | definition, 4 areas, creation steps, slicer, timeline, pivot chart |
| What-If | the 3 tools, an example for each, when to use which |
| Data validation | types, purpose (restrict entry), input/error messages |
| Data consolidation | by position / by category / by formula (3-D references); source ranges → destination |
| Data model & relationships | tables joined on a key without VLOOKUP; used by PivotTables |
| Power View / Power Pivot | interactive reports/visuals vs in-memory data modelling (brief) |
| KPI | definition + examples (revenue growth, retention, profit margin) |
| Subtotal & outline | grouping rows, subtotal function per group, outline levels |
| Sorting / filtering | single/multi/custom sort; AutoFilter, custom, advanced filter (steps) |
| Charts | when each chart type is appropriate |
| Import CSV/SQL | Data → Get Data / From Text-CSV / database; load or transform |

---

## 4E. BACKUP QUESTIONS
Data cleaning (CLEAN/TRIM/SUBSTITUTE) · COUNTIF-SUMIF family · subtotal & outline · sorting/filtering · charts · arithmetic functions · pivot chart · Power View/Pivot · KPIs · data model · consolidation · import CSV/SQL · R charts · argument matching · R packages (ggplot2/plotly) · lists / data frames / apply family (no paper evidence).

---

## 4F. LAST-MINUTE REFERENCE — IDS
**Prepare first (A):** Name extraction · Pivot table · Lookups · Conditional formatting · What-If · FIND "+" · Date functions · Referencing · Data validation · Slicers/timelines · Spreadsheet terms/ribbon · Data analysis types · Financial functions · R control structures · R vectors & factors.
**Then (B):** R charts · Argument matching · Consolidation · Data model · Power View/Pivot · COUNTIF family · CLEAN/TRIM · Subtotal/outline · Sort/filter · Charts · Import CSV/SQL · KPIs.
**Backup (C):** pivot chart · arithmetic functions · CONCAT/TEXTJOIN/Flash Fill · Power Query/DAX · lists/data frames/apply.
**MCQ sweep (recorded D25):** R visualisation packages (ggplot, plotly) · `seq()` · List · Factor. Others ❓ not recorded.

---

# CHAPTER 5 — UNIVERSAL HUMAN VALUES (UHV)

**No source material exists for UHV.** The workspace analysis found zero UHV PYQs, zero faculty lists, zero notes — so:
- No ranked questions, no unit-wise priorities, no marks pattern and no repetition evidence can be established.
- The old checklist's UHV section ("self-exploration, harmony, natural acceptance …") was an **estimate from typical UHV syllabi, not evidence**; it is deliberately **not** reproduced here as a priority list.
- To make UHV usable, supply the syllabus, class notes/textbook chapters, and any internal-assessment or model paper; sections A–F can then be built the same way as the other subjects.

---

# APPENDIX — CONFLICTS BETWEEN THE OLD FILES AND HOW THEY WERE RESOLVED

Decisions use only evidence that exists in the five source files. Where an original paper would be needed to settle it, the item stays **⚠ unverified** — check that original before the exam.

### X-1 Priority / placement conflicts
| Item | Old files said | Resolved to | Basis |
|---|---|---|---|
| **Banker's Algorithm — unit** | `COMPLETE_EXAM_ANALYSIS` §2.1.4 lists it in **Unit I**; register, checklist, MUST_PREPARE and the D24 paper map put it in **Unit II** | **Unit II (Deadlocks)** | D24 Q5a sits with Unit II questions; also tested in both MSE-IIs. The Unit I row is an error (its own Unit II row lists the safety/request algorithms) |
| Synchronisation unit | Unit I (2025–26 structure per analysis) vs Unit II (D24, MSE-II papers) | ⚠ unresolved — study as one block | not verifiable without D25/J26 |
| **Pumping Lemma (TOC)** | B (analysis) · A (checklist, summary) · **absent from Top 45** | **A** | descriptive in both SEEs (D24 Q3a 8m + MCQ Q5; D25 4m) |
| **Useless / ε / unit elimination (TOC)** | A (analysis, checklist) · Backup #41 (MUST_PREPARE) | **A** | both SEEs (D24 Q7a 8m, D25); pairs with CNF in Unit III |
| **TLB EAT numerical (OS)** | A (§2.1.4) · B (Part 7, checklist) | **B** | VTU 2018/2019 only; the *TLB paging diagram* is A (J26 + FAC ★★) |
| **File allocation (OS)** | B (analysis) · A "for safety" (checklist/summary) | **B** | D24 Q7b + MCQ, VTU 2019/2021; absent from D25/J26 |
| **Free-space management (OS)** | B (analysis) · A (checklist) · Backup (MUST_PREPARE) | **B** | J26 (8m) + VTU 2019 |
| **System calls (OS)** | B (analysis) · A (checklist) | **A** | all 3 SEEs (D24 Q1a, D25, J26) |
| **OS services (OS)** | B · A | **A** | D24 Q2a (6m), J26 |
| **Multithreading (OS)** | B (analysis) · A for models (checklist) | **B (high)** | only D24 (Q1c, Q3b); no D25/J26 |
| Scheduling criteria, IPC, Swapping (OS) | B / B / B (analysis) | **A** | 3 CBCS papers / 2 SEEs / 1 SEE + FAC ★★★ |
| Financial functions (IDS) | B | **A** | 3 papers (same as A-listed data-analysis types) |
| Complement-closure proof (TOC) | B | **A** | D24 Q6b + D25 (2 SEEs) |
| BW / throughput / latency / jitter, Transmission media, Conn-oriented vs connectionless, Congestion control (CNC) | B or A (mixed) | **A†** | ≥2 of 5 CBCS papers, but each leans on an unverified D25 attribution |
| Demand paging / virtual memory (OS) | A | **B** | D24 MCQ + VTU only; learn inside the page-fault answer |
| Preemptive vs non-preemptive · Dangling else · RE-language definition | C (analysis) vs B (checklist) | **B** | one CBCS appearance each |
| Mutex lock · Monitor (OS) | C vs B | **C** | MCQ-only / faculty ★ only |

### X-2 Counts, totals, numbering
| Item | Conflict | Resolution |
|---|---|---|
| Question register size | "146" (analysis footer) vs "154" (summary, register) | **154** — recounted: OS 54 · CNC 38 · TOC 35 · IDS 27 |
| Checklist size | "228 items" (analysis) vs "206" (summary, checklist table) | **206**, which includes 12 *estimated* UHV items → effectively 194 evidence-based items ⚠ per-section tallies not re-counted |
| Inventory | "52 files (50 unique)" | only **47 filenames** are listed (OS 14, CNC 12, TOC 11, IDS 10) + 2 duplicate partners named but not listed = 49; **3 files ❓ unaccounted**. Filenames for the D24 OS/TOC papers lack extensions |
| OS MSE count | "4 MSE" (summary) vs 3 identifiable | **3** (MSE-I Sep 2026; MSE-II Nov 2025, Nov 2026); fourth is an unnamed "handwritten" entry |
| IDS paper count | 8 MSE (summary) · 10 papers (analysis; breakdown sums to 9) | **7 MSE + 1 SEE** (+ 1 MSE-I scheme) |
| Appearance figures | e.g. Paging "7 appearances", Banker's "6" | these mixed SEE + MSE + VTU + MCQ + FAC. Paging = 3 SEE + 1 MSE + FAC ★★★★★ + 2 VTU; Banker's = 3 SEE + 2 MSE + 1–2 VTU. All chapters here report them separately |
| "Only 1 SEE tested OS Unit III" (analysis Part 6) | stale | D24 (Q6–Q8) and J26 both did; D25 Unit III content ❓ not recorded |
| TOC "DFA construction: 6 appearances" | > 5 papers | 4 of 5 papers (D24, D25, II-N25, I-S26) + MCQs |

### X-3 Content conflicts
| Item | Conflict | Resolution |
|---|---|---|
| **PCB contents count** | checklist "all 7"; QA p10 text list has **8**; QA p11 diagram shows **6** | write the 8; draw the table; "7" is unsupported ⚠ |
| **CNC data-communication count** | register "5 characteristics + 3 components"; checklist 4 named characteristics (5th blank) + 3 components | ⚠ unresolved — verify against I-S25 / I-S26 pages |
| **TOC δ\* sub-question label** | register "Q3c"; Part 7B and RE→ε-NFA (Q3c) imply **Q3b** | Q3b adopted ⚠ |
| **TOC Q1 marks** | header prints 18; sub-parts 8+8 = 16 | kept as recorded; ⚠ verify |
| TOC Q1a/Q1b extra parts | register credits "define DFA"/"NFA vs DFA" to Q1a/Q1b | ⚠ not supported by Part 7B |
| DFA-minimisation / closure unit | Unit I (topic tables) vs Unit II (D24 Q4a, Q6b) | shown as Unit II ⚠; study regardless |
| TM tuple | 7-tuple with (qₐ, qᵣ) (checklist) vs (B, F) convention | not changed — follow class notes |
| Disk scheduling algorithms | register FCFS/SSTF/SCAN; MUST_PREPARE adds C-SCAN | C-SCAN marked `[INF]` |
| Page replacement | D24 asks LRU & FIFO; Optimal only in VTU; J26 "related" unspecified | as shown in A7 |
| Scheduling grid | MUST_PREPARE vs register disagree on which algorithm is in D25/J26/II-N25 | grid in C-1 marked ⚠ |
| Q1c / Q3b in OS D24 | which is "benefits" vs "models" | inferred from marks pattern ⚠ |
| Mixed-content file | `unit2_cnc(imp).pdf` p2 is **OS Memory ch.3** faculty list | treated as OS FAC |
| Mis-filed inventory row | `…18.43.38 (1).jpeg` listed under TOC but is OS J26 | ignored for TOC |
| IDS type-of-analysis list | register vs checklist differ | cover both (A12) |
| UHV | checklist lists 12 "estimated" items | not evidence — excluded |

### X-4 What could NOT be verified (need the original papers)
Exact wording of every question beyond the register's paraphrase · D25/J26 OS sub-question labels and marks · which algorithms were in which OS scheduling question · the four 4-language bundles in TOC D24 (Q1a, Q2a, Q5a) and the Q6a PDA languages · D24 Banker's / page-replacement / disk-scheduling data sets · D25 CNC and IDS format (MCQ vs descriptive) per topic · whether OS MSE-II covers synchronisation under Unit II · the CNC data-communication count · D25 Unit III question pairing (CNC, IDS).
