# 🧠 Claude Code Study Notebook — Quick Start

**Treat this folder as a NotebookLM notebook.** `CLAUDE.md` is your "Customize" block, the files in `01_sources/` are your uploaded sources, `02_summaries/` is where AI outputs go, and `03_notes/` is where *your* words go.

> **First time?** Open `CLAUDE.md` once, fill in `ICT AND STRATEGIC MANAGEMENT`, then start dropping files into `01_sources/` and talking to Claude. That's it.

---

## ⚡ The 7-Step Workflow (per topic)

```
┌──────────────────────────────────────────────────┐
│  1. New topic folder or use this one              │
│                                                  │
│  2. Fill in _meta/ once per course               │
│     (00_Syllabus, 00_Assignments, 00_Rubric,     │
│      00_FinalExamGuide)                          │
│                                                  │
│  3. Drop raw materials into 01_sources/          │
│     → slides/  → videos/  → readings/  → links/  │
│                                                  │
│  4. Ask Claude: "run prompt B1"                  │
│     → Key Idea Summary                           │
│                                                  │
│  5. Save Claude's output to                      │
│     02_summaries/LecXX_summary.md                │
│                                                  │
│  6. Write YOUR own words in                      │
│     03_notes/Topic_TopicName.md                  │
│     (use UNIVERSAL_NOTE_TEMPLATE.md)             │
│                                                  │
│  7. Weekly / pre-exam: run exam-prep prompts     │
│     → save flashcards + practice Q in 04_exam_prep│
│                                                  │
│  8. (Optional) git commit at end of session      │
└──────────────────────────────────────────────────┘
```

**Time for first topic:** ~30 min. **By the 5th topic:** ~10 min. (Most of the time is reading the source, not prompting.)

---

## 🪄 Magic Phrases

Type these directly to Claude. The behaviors are defined in `CLAUDE.md`.

| You type... | Claude does... | Best for... |
|-------------|----------------|-------------|
| `summary` | 4-part Key Idea Summary, cited | The workhorse — start here |
| `deep dive` | Long-form analytical response | When summary is too thin |
| `recap` | 60-second spoken-style review | Commute / before bed |
| `ELI12` | Analogy + simple words + technical version | New / confusing concepts |
| `concept map` | Text-art, indented, ≤ 1 screen | Seeing the structure |
| `compare` | Comparison table of frameworks | Two+ similar theories |
| `devil's advocate` | Steel-man 3 critiques + rebuttals | Critical thinking |
| `quiz me` | Socratic 3 rounds, waits for your answer | Self-testing |
| `cheat sheet` | 1-card front+back condensation | Last-minute review |
| `5-min lifesaver` | Absolute minimum to not fail | Emergency |
| `what's due?` | Cross-references syllabus + assignments | Weekly planning |
| `grade my draft` | Rubric-scored feedback on your writing | Assignment prep |
| `exam readiness` | Mastery ranking across all topics | Pre-exam audit |

> **Tip:** Combine phrases. e.g. *"summary, but tight — 200 words, bullets only"*.

---

## 📁 Folder Map

```
.
├── CLAUDE.md                  ← Claude's instructions ("Customize" block)
├── README.md                  ← This file (the Quick Start Card)
├── _meta/                     ← Course context (read by Claude first)
│   ├── 00_Syllabus.md
│   ├── 00_Assignments.md
│   ├── 00_Rubric.md
│   └── 00_FinalExamGuide.md
│
├── 01_sources/                ← Raw materials — DROP FILES HERE
│   ├── slides/                ←   Lecture PDFs (rename: LecXX_Topic.pdf)
│   ├── videos/                ←   YouTube transcripts (LecXX_transcript.txt)
│   ├── readings/              ←   External papers / articles
│   └── links/                 ←   URLs saved as .md (paywalled / dynamic)
│
├── 02_summaries/              ← Claude's outputs (its words)
│   └── LecXX_summary.md       ←   One per lecture: B1, C1, C4, F1, etc.
│
├── 03_notes/                  ← YOUR outputs (your words)
│   └── Topic_TopicName.md     ←   One per topic, fills UNIVERSAL_NOTE_TEMPLATE
│
├── 04_exam_prep/              ← Exam / review material
│   ├── flashcards/            ←   Q/A cards for spaced repetition
│   ├── practice_questions/    ←   Mock exams
│   └── formulas/              ←   (quantitative subjects) formula sheets
│
├── 05_archive/                ← Old / done / superseded material
│
├── PROMPT_LIBRARY.md          ← The full A–J prompt catalog
└── UNIVERSAL_NOTE_TEMPLATE.md ← 11-section note skeleton
```

**Source vs Notes rule of thumb:** if it's the *lecturer's* words, it goes in `01_sources/`. If it's *Claude's* words, it goes in `02_summaries/`. If it's *your* words, it goes in `03_notes/`. Keep them separate — that's what forces you to actually learn the material.

---

## 🏷️ Source Naming Convention

So citations read cleanly, rename files before uploading:

```
Lec01_StrategyIntro.pdf
Lec01_transcript.txt
Lec03_DigitalTransformation.pdf
McKinsey2023_DigitalTransformationSurvey.pdf
```

In citations, Claude should write `[Lec01-Slides]`, `[Lec01-Transcript]`, `[FinalExamGuide]`, etc.

---

## 📥 First-Time Setup (15 minutes)

1. **Read this file** (you're doing it).
2. **Open `CLAUDE.md`** → fill in `ICT AND STRATEGIC MANAGEMENT` and `2025-Summer`.
3. **Fill in `_meta/`** — at minimum `00_Syllabus.md`. The other three can wait a week.
4. **Drop your first lecture PDF** into `01_sources/slides/`.
5. **Ask Claude:** *"summary"* — it will read `01_sources/`, `_meta/`, and produce a Key Idea Summary.
6. **Save the output** to `02_summaries/Lec01_summary.md` (ask Claude to do it).
7. **Open `UNIVERSAL_NOTE_TEMPLATE.md`** → duplicate → rename → start filling in *your* words.
8. **(Optional) `git init` + first commit.**

By the 3rd lecture, this is muscle memory.

---

## 🔁 Weekly Workflow

```
Mon  Drop new week's slides/transcripts into 01_sources/
     → ask Claude "summary" for each
     → save to 02_summaries/

Wed  Read 02_summaries/, fill in 03_notes/Topic_*.md in your own words
     → ask Claude "deep dive" on the 1 thing that confused you

Fri  Ask Claude "what's due?" to plan the next 7 days
     → ask Claude "quiz me" on this week's topic
     → save the flashcard batch to 04_exam_prep/flashcards/

Sun  (Optional) git commit. Done.
```

---

## 🛠️ Troubleshooting

| Problem | Fix |
|---------|-----|
| Claude doesn't follow magic phrases | Re-read `CLAUDE.md` — make sure trigger words are still defined |
| Summary is too vague | Add: *"be specific. Use names, numbers, dates from sources."* |
| Summary is too long | Add: *"limit to 300 words. Bullets only. No prose."* |
| Claude cites the wrong file | Ask: *"show me the exact quote in [filename] that supports this"* |
| Sources contradict | That's a feature — ask: *"find 3 points where sources disagree"* |
| 50+ files in `01_sources/` gets slow | Split: one notebook-folder per topic (3–7 files each) |
| I just want to read, not prompt | Open `02_summaries/` directly — it's a flat reading view |
| Lost a good summary | Check `05_archive/` or `git log` |

---

## 🖥️ Why This Works (the NotebookLM analogy)

| NotebookLM (web) | Claude Code (this folder) |
|---|---|
| Notebook (one per topic) | Folder on disk |
| "Customize" block | `CLAUDE.md` |
| Uploaded sources | Files in `01_sources/` |
| Syllabus/assignments add-on | Files in `_meta/` |
| Chat response | Claude's reply in terminal |
| Exported `.md` of response | File in `02_summaries/` |
| "Magic phrases" (`summary`, `recap`) | Same phrases, parsed from `CLAUDE.md` |
| Share with a friend | `git push` or share the folder |
| **Source-grounded citations** | **Same — but citations are clickable file paths** |
| **Ephemeral chat** | **Persistent: every summary, every note is saved** |

Two things this gets for free that NotebookLM doesn't:
1. **Citations are clickable file paths** — Claude can `Read` the source for you to verify.
2. **Two-track notes** — `02_summaries/` (AI's words) vs `03_notes/` (your words) forces processing, not hoarding.

---

## 📋 Cheat Sheet (print this)

```
╔═══════════════════════════════════════════════════════════╗
║  CLAUDE CODE STUDY NOTEBOOK — 5-MINUTE WORKFLOW          ║
╠═══════════════════════════════════════════════════════════╣
║  1. Drop lecture into 01_sources/slides/                  ║
║  2. Type "summary" → Claude reads + summarizes            ║
║  3. Save → 02_summaries/LecXX_summary.md                  ║
║  4. "concept map" → save map                              ║
║  5. "what's due?" → plan the week                         ║
║  6. Write your own words in 03_notes/TopicXX.md           ║
║  7. "quiz me" → save to 04_exam_prep/                     ║
║  8. git commit                                            ║
║                                                           ║
║  KEY PHRASES:                                             ║
║   summary  → 4-part key idea, cited                       ║
║   deep dive → long, analytical                            ║
║   recap    → 60-sec spoken style                          ║
║   ELI12    → analogy first                                ║
║   quiz me  → Socratic, waits for you                      ║
╚═══════════════════════════════════════════════════════════╝
```

---

**Last updated:** 2026-06-02
**Maintainer:** You 🙋
**Inspired by:** [NotebookLM](https://notebooklm.google.com) — but local, file-grounded, and git-tracked.
