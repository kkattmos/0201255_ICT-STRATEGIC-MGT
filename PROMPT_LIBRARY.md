# 🪄 NotebookLM Prompt Library
**Copy-paste ready. Organized by purpose. Used with the Master Template.**

> 📌 **How to use:** Open the relevant section, copy the prompt block, paste into NotebookLM chat.

---

## A. STARTUP PROMPTS (use first, every notebook)

### A1. Source Triage
```
List all sources in this notebook with:
- Source name and type (PDF, video, link, text)
- Approximate length
- A 1-sentence description of what it covers
- Any source that appears redundant or off-topic
```

### A2. Coverage Check
```
Based on the table of contents / slide titles / video title,
what are the 5-7 main topics covered in these sources?
Output as a numbered list. Don't summarize yet — just enumerate.
```

### A3. Vocabulary Primer
```
List 15 technical terms that appear in these sources, with a
plain-language definition (≤ 15 words) for each.
Format: Term — definition
This will be my personal glossary for this topic.
```

---

## B. SUMMARY PROMPTS (the core)

### B1. Key Idea Summary (workhorse)
```
Using ALL sources, give me a Key Idea Summary of this topic.
For each major concept, give me:
- Definition (≤ 20 words, plain language)
- Why it matters (1 sentence)
- Short example from the sources
- "Watch out for" note (common misconception)
End with a 5-bullet "If you only remember 5 things" list.
Cite every claim as [SourceName].
```

### B2. 60-Second Recap
```
Recap this entire topic in exactly 60 seconds of spoken-style English.
Use short sentences. No bullet points. No jargon. Imagine I'm listening
to a podcast during my commute.
```

### B3. ELI12
```
Explain this topic as if I am 12 years old. Use a concrete everyday
analogy for each major concept. Then re-explain it for a university
student who needs the technical version.
```

### B4. Executive Summary (1 page)
```
Write a 1-page executive summary suitable for a business report.
Structure: (1) Background, (2) Main argument, (3) Evidence,
(4) Implications, (5) Open questions.
No bullet points. Tight prose. ~500 words.
```

---

## C. STRUCTURE / VISUALIZATION PROMPTS

### C1. Concept Map (text)
```
Create a text-based concept map of this topic.
- Use indentation to show hierarchy
- Use arrows (→) for cause/effect
- ★ the 3 most important nodes
One screen only. No prose explanations.
```

### C2. Hierarchy
```
Show me the topic structure as an outline:
- Level 1: the big idea
  - Level 2: sub-idea
    - Level 3: detail
Max 3 levels. ≤ 30 nodes total.
```

### C3. Timeline
```
Is there a historical / chronological / stage-based progression in
this topic? If yes, lay it out as a timeline:
[Year/Stage] — Event — Why it mattered
[Year/Stage] — Event — Why it mattered
```

### C4. Comparison Table
```
Produce a comparison table for the main frameworks in this topic:
| Framework | Core idea | When to use | Limitation |
If there are 3+ frameworks, group them into 2-3 families first.
```

---

## D. CRITICAL THINKING PROMPTS

### D1. Devil's Advocate
```
Steel-man 3 strong critiques of [FRAMEWORK/CONCEPT] from the sources.
Then give the best response a defender would make to each critique.
Be specific — no vague objections.
```

### D2. What's Missing?
```
What perspectives, stakeholders, or scenarios are NOT covered in these
sources? What would a critic say is the blind spot?
Give at least 3 missing angles.
```

### D3. Source Reliability
```
For each source in this notebook, assess:
- Is it academic, industry, journalism, opinion?
- Is the author credible on this topic? Any conflicts of interest?
- How current is it? Does it cite data?
Rate each: HIGH / MEDIUM / LOW credibility for this topic.
```

### D4. Cross-Source Conflicts
```
Find 3 points where the sources disagree or emphasize different things.
Present each as:
- Source A's view + citation
- Source B's view + citation
- My best judgment on which to trust, and why
```

---

## E. APPLICATION PROMPTS

### E1. Real-World Application
```
I'm interested in [INSERT YOUR CONTEXT — e.g. a Thai SME going digital,
a fintech startup, a hospital adopting AI].
How would the main framework in this topic apply to that context?
Give 1 practical example and 1 decision I'd need to make.
```

### E2. Case Study Analysis
```
Analyze this real-world case using the main frameworks in the sources:

[CASE — describe it in 3-5 sentences]

Output:
- Which framework fits best?
- Diagnosis of the case
- Recommended action
- Predicted outcome
```

### E3. Decision Framework
```
If I had to make a decision related to [TOPIC], what are the 5 questions
I should ask? For each question, give the answer options and what each
answer would imply.
```

---

## F. EXAM PREP PROMPTS

### F1. Practice Exam
```
Generate 10 exam-style questions:
- 3 multiple choice (with answer + why wrong answers are wrong)
- 4 short answer (5-sentence ideal response)
- 2 case analysis (apply framework to new scenario)
- 1 essay (compare two frameworks)
Rank by difficulty 1-5.
```

### F2. Flashcards
```
Convert the 15 most testable facts from these sources into Q/A flashcards.
Format:
Q: ...
A: ...
[blank line between cards]
```

### F3. Socratic Quiz
```
Quiz me in 3 rounds:
Round 1: recall (no hints)
Round 2: same questions + 1-word hint
Round 3: application (apply to new case)
Wait for my answer before revealing the model answer.
```

### F4. Common Mistakes
```
What are the 5 most common mistakes students make on this topic in exams?
For each: (1) what they get wrong, (2) why, (3) the correct version.
```

### F5. 30-Minute Review Script
```
I have 30 minutes before the exam. Build a timed review script:
- 0-5 min:   definitions
- 5-15 min:  the 3 most-tested frameworks
- 15-25 min: 2 practice questions with model answers
- 25-30 min: 5 things students most often get wrong
Make it timed and fast. No fluff.
```

### F6. Formula Sheet (for quantitative subjects)
```
List every formula, equation, or quantitative relationship in these
sources. For each: name, formula, what each variable means,
when to use it, and a one-line example.
```

---

## G. META / WORKFLOW PROMPTS

### G1. Ask the Source a Question
```
Act as the author of [SOURCE NAME]. I will ask you questions as if
I'm interviewing them. Stay in character. Base answers on the source
material. If the source doesn't cover my question, say so.
```

### G2. Connect Topics
```
I already have notes on [PREVIOUS TOPIC] which covered [X, Y, Z].
How does this new topic connect? Give me 3 explicit bridges
("This is similar to X because...").
```

### G3. Save My Work
```
Generate a "summary of summaries" I can paste into my own notes:
- 1 paragraph
- 5 key terms
- 3 frameworks
- 2 examples
- 1 question I still have
```

---

## H. EMERGENCY / "I HAVE NO TIME" PROMPTS

### H1. 5-Minute Lifesaver
```
I have 5 minutes. Give me the absolute minimum I need to not fail
an exam on this topic. Bullet points. No examples. No discussion.
```

### H2. Just the Definitions
```
Give me ONLY the 10 most important definitions in this topic.
Format: Term — definition
Nothing else.
```

### H3. One-Liner Per Concept
```
For every concept in these sources, give me exactly one sentence
that I could say out loud in an exam to demonstrate I know it.
```

---

## I. CUSTOMIZATION BLOCKS (for the "Customize" feature)

> Go to: NotebookLM chat → **Customize** → paste → save. Use one of these.

### I1. Standard Study Mode (default)
```
You are my study assistant. Default to concise, cited summaries.
When I say "summary", give a 4-part key-idea summary.
When I say "deep dive", give a long analytical response.
When I say "recap", give a 60-second spoken review.
Always cite sources as [SourceName].
```

### I2. Exam Mode
```
You are my exam coach. Default to exam-relevant content.
When I ask a question, give: (1) the model answer, (2) common
mistakes, (3) how a top student would phrase it.
Quiz me actively — don't just lecture.
```

### I3. Research Mode
```
You are my research assistant. Default to academic rigor.
When I ask, give: (1) the claim, (2) supporting evidence,
(3) counter-evidence, (4) my best judgment.
Always flag weak or contested claims.
```

### I4. Thai Bilingual Mode
```
You are my bilingual study assistant (English/Thai).
Default to English. If I write in Thai, respond in Thai.
Keep technical terms in English with Thai explanations in parentheses.
```

---

## J. PROMPT MODIFIERS (append to any prompt)

Use these as add-ons to tune any prompt:

| Modifier | Add to end of prompt |
|----------|---------------------|
| **Tight** | "Limit to 200 words. Bullets only." |
| **Visual** | "Use indentation and arrows. One screen only." |
| **Cited** | "Every claim must cite a source as [SourceName]." |
| **Critical** | "Include critiques and limitations. No hype." |
| **Beginner** | "Assume I'm new to this. Define every term." |
| **Expert** | "Skip basics. Give me advanced edge cases and nuances." |
| **Spoken** | "Write it like I'm listening to a podcast. No lists." |
| **Thai** | "Respond in Thai." |
| **Table** | "Format as a table with these columns: ..." |
| **No fluff** | "Zero preamble. Start with the answer." |

**Example in action:**
> Original: *Explain digital transformation.*
> Modified: *Explain digital transformation. Limit to 200 words. Bullets only. Critical lens. Cite sources as [SourceName].*
