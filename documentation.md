# Academic Transfer Planner — Documentation

**Student:** Nikoloz Todua  
**Program:** Computer Engineering (International)  
**Course:** Introduction to Artificial Intelligence — Midterm Exam  
**Institution:** Ilia State University

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [File Structure](#2-file-structure)
3. [Features](#3-features)
4. [Equivalency Algorithm](#4-equivalency-algorithm)
5. [Course Data](#5-course-data)
6. [Future Improvements — Automatic Syllabus Comparison](#6-future-improvements--automatic-syllabus-comparison)

---

## 1. Project Overview

A single-page web application that helps a student plan an academic transfer from **Computer Engineering (International)** to one of three other programs:

- Computer Science
- Civil Engineering
- Electrical and Electronics Engineering

The app shows all courses with their completion status. When the user selects a target program and confirms the transfer, it generates a course equivalency table and updates the displayed program name in the header to reflect the new program.

---

## 2. File Structure

```
transfer_planner.html   — Full application: HTML + CSS + JS in one file
documentation.md        — This file
```

No external libraries, no frameworks, no CDN imports. Runs entirely in the browser using plain HTML, CSS, and JavaScript. No network connection required.

---

## 3. Features

| Feature | Description |
|---|---|
| Course table | All 24 courses listed with Yes / No passed status |
| Current program display | Program name shown in the header; updates on confirmed transfer |
| Confirmation dialog | `confirm()` popup asks before running the transfer |
| Dropdown | 3 target programs to choose from |
| Transfer button | Triggers equivalency calculation and renders the results table |
| Summary line | Shows how many courses transferred and how many are N/A |
| Reset button | Clears equivalency table, resets dropdown, restores original program name |
| No external dependencies | Works offline, no font or script imports |

---

## 4. Equivalency Algorithm

### How it works

Equivalency is implemented as a **static lookup table** — a JavaScript object where each key is a course name from the Computer Engineering programme and the value is the matching course in the target programme (or `"N/A"` if no match exists).

There is one lookup table per target programme. When the user clicks Transfer and confirms, the app filters all courses to passed-only, then walks through each one and retrieves its equivalent from the relevant table.

### Rules applied

1. **Only passed courses are included.** Courses with status `"No"` are skipped entirely — they do not appear in the equivalency table.
2. **Topic-domain matching.** Courses are matched based on subject area:
   - Mathematics → equivalent math course in the target programme
   - Physics → equivalent physics requirement
   - Core programming/CS courses → matched only where the target programme has a comparable course
   - Language and soft-skills courses (English C1-1, C1-2, Academic Work Techniques, Modern Thinking) → `N/A` in most engineering programmes, since these are institution-specific
3. **Real course codes used for Computer Science.** The CS equivalency map uses actual course codes from the Ilia State University CS catalogue: `MATH150`, `CS50`, `DE112`, `DE111`, `PHYS195`, `CHEM100`, `P432`, `Q185`, `Q955`, `P737`, `DE101`.
4. **Strict filtering for Civil Engineering.** CS-specific courses (Operating Systems, AWS, Algorithms, Digital Logic, etc.) have no civil engineering equivalent and are marked `N/A`.
5. **Partial overlap for EEE.** Electrical Engineering shares foundations with CE — Physics I/II, Calculus I, Digital Logic, Signals and Systems, and Programming Fundamentals all have matches.

### Example mappings

```
CE Course                                → CS Equivalent
───────────────────────────────────────────────────────────────
Mathematical Foundations of Computing   → DE112 Mathematical Foundation of Computing
Computer Organization                   → DE111 Computer Organization
Introduction to Operating Systems       → DE101 Introduction to Operating Systems
Introduction to Programming             → CS50 Introduction to Programming
Calculus I                              → MATH150 Calculus I

CE Course                                → EEE Equivalent
───────────────────────────────────────────────────────────────
Digital Logic Design                    → Digital Electronics
Signals and Systems                     → Signals and Systems
Microprocessors and Embedded Systems    → Microcontrollers and Embedded Systems
Fundamentals of Physics I (with Lab)    → Physics I (with Lab)
```

### Limitations

The current approach is fully static and hand-coded. It does not read actual syllabi, does not compare learning outcomes, and cannot handle new courses without a manual code change. Accuracy depends entirely on how well the mappings were defined at development time.

---

## 5. Course Data

All 24 courses used in the application:

| # | Course | Passed |
|---|---|---|
| 1 | English Practical Course C1-1 (ENG) | Yes |
| 2 | Calculus I (ENG) | Yes |
| 3 | Fundamentals of Physics I (with Lab) (ENG) | Yes |
| 4 | Introduction to Programming (ENG) | Yes |
| 5 | Introduction to Modern Thinking I (ENG) | Yes |
| 6 | Mathematical Foundations of Computing (ENG) | Yes |
| 7 | English Practical Course C1-2 (ENG) | Yes |
| 8 | Calculus II (ENG) | No |
| 9 | Computer Organization (ENG) | Yes |
| 10 | Fundamentals of Physics II (ENG) | Yes |
| 11 | AWS Cloud Infrastructure User (ENG) | Yes |
| 12 | Academic Work Techniques (ENG) | Yes |
| 13 | Procedural Programming in C (ENG) | Yes |
| 14 | Introduction to General Chemistry (with Lab) (ENG) | Yes |
| 15 | Introduction to Operating Systems (ENG) | Yes |
| 16 | Algorithms and Data Structures (ENG) | No |
| 17 | Web Programming (ENG) | No |
| 18 | Computer and Data Networks (ENG) | No |
| 19 | Introduction to Artificial Intelligence (ENG) | No |
| 20 | Digital Logic Design (ENG) | Yes |
| 21 | Microprocessors and Embedded Systems (ENG) | Yes |
| 22 | Signals and Systems (ENG) | Yes |
| 23 | Computer Architecture (ENG) | Yes |
| 24 | Software Engineering (ENG) | Yes |

---

## 6. Future Improvements — Automatic Syllabus Comparison

### Overview

The current system decides equivalency through manual lookup tables — a human wrote every match by hand. A better system would read the actual syllabi of both programmes and use AI to determine equivalency automatically, removing human bias and scaling to any programme size.

### Proposed Algorithm

The algorithm has four stages:

#### Stage 1 — Syllabus Ingestion

Academic programmes publish course syllabi as PDF or HTML documents. The system would:

1. Accept a URL or file upload for each programme's course catalogue
2. Parse documents using an extraction library (`pdfplumber`, Tika, or a cloud OCR API)
3. Extract the following per course:
   - Course name and code
   - Weekly topic list
   - Learning outcomes
   - Prerequisites
   - Credit hours (ECTS)

#### Stage 2 — Text Embedding

Each course is converted into a numerical vector using an embedding model (e.g. `text-embedding-3-small` from OpenAI, or `sentence-transformers` locally):

```python
embedding = embed(course_name + " " + learning_outcomes + " " + topic_list)
```

This transforms every course from both programmes into a point in a high-dimensional vector space where similar courses are geometrically close.

#### Stage 3 — Similarity Matching

For each course in Programme A, compute **cosine similarity** against every course in Programme B:

```python
similarity(A_i, B_j) = dot(embed(A_i), embed(B_j)) / (|embed(A_i)| * |embed(B_j)|)
```

A threshold (e.g. `0.80`) is applied:
- Similarity ≥ threshold → courses are considered equivalent
- Similarity < threshold → mark as `N/A`

Additional checks to reduce false positives:
- ECTS credit comparison — courses with large credit differences are penalised
- Prerequisite chain matching — if Course A requires X and Course B requires Y, verify X ≅ Y

#### Stage 4 — Draft Output and Human Review

The algorithm produces a draft equivalency table. Because embedding-based matching is probabilistic, the output goes through a lightweight human review step before being finalised. An academic advisor can approve, reject, or override each suggestion.

### Why AI Helps Here

| Without AI | With AI |
|---|---|
| Manual matching by a human | Automated at scale |
| Inconsistent decisions | Reproducible, data-driven decisions |
| Days or weeks for large programmes | Minutes per programme pair |
| No reasoning trace | Similarity scores explain each match |
| Cannot handle newly added courses | Generalises to any course in the catalogue |

### Proposed Technology Stack

```
Document parsing     →  pdfplumber / Apache Tika
Text embeddings      →  OpenAI text-embedding-3-small  or  sentence-transformers
Similarity search    →  cosine similarity via numpy, or faiss for large catalogues
Translation (opt.)   →  DeepL API — for multilingual syllabi
Review interface     →  HTML/JS application (same pattern as this project)
```

### Known Challenges

- **Syllabus quality varies.** Vague or outdated syllabi reduce embedding quality and produce unreliable matches.
- **Language barriers.** Syllabi written in different languages need translation before embedding.
- **Credit system differences.** A 6 ECTS course at one institution may not match a 3-credit course elsewhere even if the content is identical. Credit normalisation is needed.
- **Threshold sensitivity.** The similarity threshold must be calibrated separately per discipline. A threshold that works for CS courses may cause false positives in Civil Engineering.

Despite these challenges, an AI-assisted workflow dramatically improves accuracy, speed, and consistency compared to hand-coded lookup tables — transforming a slow, error-prone process into a fast and auditable one.
