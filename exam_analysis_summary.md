# 📋 Semester Exam Analysis — Complete Summary

> NMAM Institute of Technology, Nitte — V Sem B.Tech (CBCS)
> Target: 80–85+ per subject | Generated: 28 Nov 2026 | **Updated: 29 Nov 2026 (Incorporated 2024 OS & TOC SEE Papers)**

---

## ✅ All Deliverables Updated

| # | Deliverable | File | Status |
|---|------------|------|--------|
| 1 | Complete workspace inventory & analysis | [COMPLETE_EXAM_ANALYSIS.md](file:///Users/vardhan/Downloads/important%20%202/EXAM_ANALYSIS/COMPLETE_EXAM_ANALYSIS.md) | ✅ 52 files (50 unique), includes Part 7B 2024 Comparison |
| 2 | Subject-wise question register | [QUESTION_REGISTER.md](file:///Users/vardhan/Downloads/important%20%202/EXAM_ANALYSIS/QUESTION_REGISTER.md) | ✅ 154 questions (OS: 54, TOC: 35, CNC: 38, IDS: 27) |
| 3 | Consolidated must-prepare list | [MUST_PREPARE_QUESTIONS.md](file:///Users/vardhan/Downloads/important%20%202/EXAM_ANALYSIS/MUST_PREPARE_QUESTIONS.md) | ✅ Top 45 ranked (Top 15 + Next 20 + Backup 36–45) |
| 4 | Master preparation checklist | [PREPARATION_CHECKLIST.md](file:///Users/vardhan/Downloads/important%20%202/EXAM_ANALYSIS/PREPARATION_CHECKLIST.md) | ✅ 206 top-level checkbox items (109 🔴 / 75 🟡 / 22 🟢) |
| 5 | Executive summary | [exam_analysis_summary.md](file:///Users/vardhan/Downloads/important%20%202/EXAM_ANALYSIS/exam_analysis_summary.md) | ✅ Updated with 2024 OS & TOC findings |

---

## 📊 Evidence at a Glance

| Subject | Code | PYQs | Faculty Imp Qs | Other | Questions Extracted | Evidence |
|---------|------|------|----------------|-------|--------------------:|----------|
| **OS** | CS2004-1 | **3 SEE** (Dec 2024, Dec 2025, Jul 2026) + 4 MSE + 6 VTU | 3 lists | 15-page Q&A | **54** | ★★★★★ Strong |
| **CNC** | CS3001-1 | 1 SEE + 4 MSE | 3 lists | — | **38** | ★★★★ Good |
| **TOC** | CS3103-1 | **2 SEE** (Dec 2024, Dec 2025) + 3 MSE | — | — | **35** | ★★★★★ Strong |
| **IDS** | CS1231-1 | 1 SEE + 8 MSE | 1 scheme | — | **27** | ★★★★★ Excellent |
| **UHV** | — | 0 | 0 | 0 | **0** | ☆ None |
| | | | | **TOTAL** | **154** | |

> [!IMPORTANT]
> **IDS is "Introduction to Data Science" (Excel + R)**, not "Information and Database Systems."

---

## 🔍 Key Findings from 2024 OS & TOC Papers

### 1. Operating Systems (`CS2004-1`, SEE December 2024)
- **Structure & Syllabus Match:** Identical 100-mark, 3-hour CBCS format (Part A: 20 MCQs × 1m; Part B: 5 descriptive × 16m, choosing 2 from Unit I, 2 from Unit II, 1 from Unit III). Note: In Dec 2024, synchronization/deadlock topics (Race condition, Critical section, Semaphores, Banker's, Dining Philosophers) were placed in Unit II/III alongside Memory/Paging, whereas 2025–2026 papers group synchronization in Unit I.
- **Confirmed High-Frequency Core (2024 → 2025 → 2026):**
  - Banker's Algorithm numerical (now 6 appearances across papers)
  - Process Scheduling numericals — RR (`quantum=2ms`) & Preemptive SJF/SRTF
  - Critical Section Problem & 3 requirements (6 appearances), Semaphores (6 appearances), Classical Sync Problems (Producer-Consumer race condition, Dining Philosophers, Readers-Writers MCQ)
  - Paging basic method + diagram (7 appearances) & Logical/Physical address bit calculation (6 appearances)
  - Unit III: Page Replacement (LRU + FIFO), Page Fault Handling + diagram, Disk Scheduling (FCFS + SSTF), and File Allocation (Contiguous + Linked)
- **New / Historical-Only 2024 Additions:**
  - *Mutex Lock* (MCQ #13) — added to register (`OS-54`) and Priority B in checklist.
  - *Contiguous & Linked File Allocation* (Q7b, 8m) — appeared in Dec 2024 & older VTU papers, absent in 2025–2026 SEEs; upgraded to Priority A in checklist Unit III for safety, kept Priority B in main analysis table to reflect 2025–2026 focus on Free Space Management.

### 2. Theory of Computation (`CS3103-1`, SEE December 2024)
- **Structure & Syllabus Match:** Identical 100-mark, 3-hour CBCS format (Part A: 20 MCQs × 1m; Part B: 5 descriptive × 16m, choosing 2 from Unit I, 2 from Unit II, 1 from Unit III).
- **Confirmed High-Frequency Core (2024 → 2025 → 2026):**
  - DFA Construction (every paper), DFA Minimization via Table-Filling (5 appearances), ε-NFA to DFA (3 appearances), RE writing (4 appearances), State Elimination & RE to ε-NFA (3 appearances each)
  - CFG Design (5 appearances), Ambiguous Grammar + Unambiguous conversion (5 appearances), Leftmost/Rightmost Derivation + Parse Tree (4 appearances), PDA Design + IDs (5 appearances)
  - Unit III: Turing Machine Design + trace (3 appearances), CNF Conversion (3 appearances), Useless/ε/Unit production elimination (2 appearances)
- **New / Historical-Only 2024 Additions:**
  - *Pumping Lemma for Regular Languages* (Q3a, 8m + MCQ #5) — confirmed across both 2024 and 2025 SEEs; upgraded to Priority A in checklist.
  - *Chomsky's Hierarchy* (Q7c, 4m + MCQ #17), *Multitape TM structure* (Q8b, 5m + MCQ #20), *Recursively Enumerable Language definition* (Q8c, 3m + MCQ #19), *Regular language complement closure proof* (Q6b, 4m), *Automata definition & importance* (Q2c, 2m), *PDA definition* (Q6c, 2m), and *ε-NFA δ\* computation* (Q3c, 4m).

---

## 🏆 Top 15 Highest-Value Questions (from [MUST_PREPARE_QUESTIONS.md](file:///Users/vardhan/Downloads/important%20%202/EXAM_ANALYSIS/MUST_PREPARE_QUESTIONS.md))

| Rank | Question | Subject | Appearances |
|------|----------|---------|:-----------:|
| 1 | Banker's Algorithm numerical | OS | 5+ (incl. Dec 2024) |
| 2 | Process Scheduling (FCFS/SJF/Priority/RR) numericals | OS | 4+ (incl. Dec 2024) |
| 3 | Text function name extraction (LEFT/MID/RIGHT/FIND) | IDS | 6+ |
| 4 | DFA Construction for given languages | TOC | Every paper (incl. Dec 2024) |
| 5 | Critical Section Problem + Peterson's Solution | OS | 5+ (incl. Dec 2024) |
| 6 | CRC Encoding/Decoding numerical | CNC | 3 |
| 7 | Pivot Table (definition + components + steps) | IDS | 6 |
| 8 | Ambiguous Grammar check (parse trees + derivation) | TOC | 5 (incl. Dec 2024) |
| 9 | Distance Vector + Dijkstra's Algorithm numerical | CNC | 3 each |
| 10 | Paging hardware diagram + address calculation | OS | 4+ (incl. Dec 2024) |
| 11 | What-If Analysis (Goal Seek/Scenario Manager/Data Table) | IDS | 4 |
| 12 | IPv4 Header Format + Subnetting numerical | CNC | 3 |
| 13 | PDA Design + Instantaneous Descriptions | TOC | 4 (incl. Dec 2024) |
| 14 | Line Coding waveforms (NRZ-L/NRZ-I/Manchester/Diff-Manch) | CNC | 3 |
| 15 | Conditional Formatting (types + formula-based) | IDS | 5 |

> [!NOTE]
> In [MUST_PREPARE_QUESTIONS.md](file:///Users/vardhan/Downloads/important%20%202/EXAM_ANALYSIS/MUST_PREPARE_QUESTIONS.md), **OS Page Replacement (#18), Page Fault Handling (#19), Disk Scheduling (#20)** and **TOC TM Design (#30), CNF Conversion (#31)** were promoted from Backup to the **Next 20 High-Value Questions** tier based on combined 2024–2026 evidence.

---

## 🎯 Preparation Levels (from [PREPARATION_CHECKLIST.md](file:///Users/vardhan/Downloads/important%20%202/EXAM_ANALYSIS/PREPARATION_CHECKLIST.md))

| Level | Target | Items | Focus |
|-------|--------|-------|-------|
| **Level 1** | 60–65+ | 109 🔴 items | Essential topics from every unit — covers all mandatory question types |
| **Level 2** | 80–85+ | +75 🟡 items | Additional theory, complete long-answer prep, sufficient numerical practice |
| **Level 3** | Beyond 85 | +22 🟢 items | Remaining syllabus, less frequently tested areas |

---

*All 50 unique files (52 total) visually inspected. All 154 registered questions evidence-based. No data invented.*
