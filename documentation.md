# Academic Transfer Planner — Documentation

## Overview

This is a single-file web application (HTML + CSS + JavaScript) built as a midterm exam project for the Introduction to Artificial Intelligence course at Ilia State University.

The tool helps a **Computer Science** student plan a potential transfer to one of three other engineering programs by showing which of their completed courses have equivalents in the target program's curriculum.

---

## Features

| Feature | Description |
|---|---|
| Course Table | Displays all courses with pass/fail status on page load |
| Program Badge | Current program (Computer Science) shown in the header |
| Dropdown | Select from 3 target programs |
| Transfer Button | Generates a two-column equivalency table |
| Animations | Smooth fade-in on equivalency result |

---

## Course List

The application displays 30 courses total: 25 from the student's Argus transcript and 5 additional Computer Science courses added manually (always considered passed).

**Pass/Fail logic:**
- A course is marked **Yes** (passed) if it received more than 0 awarded credits and a score ≥ 51.
- A course is marked **No** if it has 0 awarded credits (failed, in progress, or not yet taken).
- The 5 manually added courses are always **Yes**.

---

## Equivalency Algorithm

### How It Works

The equivalency system uses a **pre-defined mapping table** — a JavaScript object where each key is an exact course name from the student's transcript and each value is the equivalent course name in the target program.

```javascript
const equivalencies = {
  CE: {
    "კალკულუსი I (ENG)": "Calculus I",
    "კომპიუტერის ორგანიზაცია (ENG)": "Computer Organization and Architecture",
    // ...
  },
  CivE: { /* ... */ },
  EEE:  { /* ... */ }
};
```

### Decision Rules

Equivalency decisions were made using the following reasoning:

1. **Universal core courses** — Mathematics (Calculus I–III, Linear Algebra), Physics I–II, and English language courses appear in all four programs at Ilia State University. These are always mapped to their counterparts.

2. **Shared computing fundamentals** — Courses like *Introduction to Programming*, *Computer Organization*, *Numerical Methods*, and *Computer Networks* are present in Computer Engineering and Electrical Engineering programs as well, so they receive equivalents in those programs.

3. **CS-specific courses** — Courses like *Web Programming*, *Introduction to Cybersecurity*, *Compiler Design*, and *Human-Computer Interaction* are specific to Computer Science and have no direct equivalents in Civil or Electrical Engineering. These are marked **N/A**.

4. **Civil Engineering gap** — Civil Engineering shares only the mathematical and physical sciences foundation. Most computing and programming courses have no equivalent there.

5. **Circuit Analysis I** — Although this is an Electrical Engineering core course, it also appears in the CS transcript. It maps to the EEE equivalent directly.

### Algorithm Steps at Runtime

```
1. User selects a target program from the dropdown
2. User clicks "Transfer"
3. Filter courses → keep only passed == true entries
4. For each passed course:
   a. Look up course name in equivalencies[targetProgram]
   b. If found and value != "N/A" → display the equivalent course name (green)
   c. If not found or value == "N/A" → display "N/A" badge
5. Render the two-column table and scroll into view
```

No passed courses are excluded from the table — every passed course appears in the equivalency table, even if the result is N/A.

---

## Technical Notes

- **Single file**: All HTML, CSS, and JavaScript are embedded in one `.html` file. No external files, no frameworks, no CDN dependencies (fonts are loaded from Google Fonts via `@import` as a progressive enhancement only).
- **No build tools**: Pure vanilla JavaScript, no bundlers or transpilers required.
- **Data source**: Course names are taken verbatim from the Argus academic system export.

---

## Improvement Plan

### Automatic Syllabus Comparison Using AI

This chapter describes a proposed future enhancement: replacing the manually-written equivalency map with an **AI-powered automatic syllabus comparison system**.

---

### The Problem with the Current Approach

The current system is hardcoded. A human (the student or a developer) must manually decide which courses match. This is:
- **Time-consuming** — especially for large programs with 50+ courses
- **Subjective** — different people may draw different equivalency lines
- **Not scalable** — a new target program requires rewriting the entire mapping table

---

### Proposed Algorithm: AI-Powered Syllabus Matcher

#### Step 1 — Syllabus Collection

```
For each program P in [source, target]:
  For each course C in P:
    Fetch syllabus PDF from university course catalog URL
    Extract raw text using PDF parser (e.g. pdf.js or pdfminer)
    Store as: syllabi[P][C] = extracted_text
```

Each syllabus typically contains: course objectives, weekly topics, learning outcomes, prerequisites, and assessment methods.

#### Step 2 — Semantic Embedding

Each syllabus is converted into a numerical vector using a language model:

```
For each (program, course, syllabus_text):
  embedding = EmbeddingModel.encode(syllabus_text)
  // e.g. using OpenAI text-embedding-3-small or a local model
  store embedding in vector database
```

Embeddings capture the *meaning* of a syllabus, not just keywords. Two courses taught with different names but covering the same topics will produce similar vectors.

#### Step 3 — Similarity Scoring

For every passed course in the source program, compute cosine similarity against every course in the target program:

```
For each source_course S (passed):
  For each target_course T:
    score = cosine_similarity(embedding[S], embedding[T])
  
  best_match = argmax(score)
  
  if score[best_match] >= THRESHOLD:
    equivalency[S] = best_match
  else:
    equivalency[S] = "N/A"
```

A threshold (e.g. 0.80) ensures only genuinely similar courses are matched.

#### Step 4 — AI Reasoning Layer (Optional Enhancement)

For borderline cases (similarity between 0.65–0.80), an LLM is called to make the final decision:

```
prompt = """
  You are an academic advisor. Compare these two course syllabi and decide
  if they are equivalent for transfer credit purposes.
  
  Course A: {source_course_name}
  Syllabus A: {source_syllabus}
  
  Course B: {target_course_name}  
  Syllabus B: {target_syllabus}
  
  Answer YES or NO and provide a one-sentence justification.
"""

response = LLM.complete(prompt)
```

This hybrid approach — vector similarity for clear cases, LLM reasoning for ambiguous ones — gives both speed and accuracy.

#### Step 5 — Output

The result is an equivalency table identical in format to the one in this application, but generated automatically without any manual mapping.

---

### Why AI Is Essential for This Task

| Task | Without AI | With AI |
|---|---|---|
| Compare 2 programs | Hours of manual review | Seconds |
| Handle renamed courses | Fails (name mismatch) | Works (semantic match) |
| Handle language differences | Fails | Works (multilingual embeddings) |
| Adapt to curriculum updates | Requires manual update | Automatic on next run |
| Consistency | Varies by reviewer | Deterministic |

The key insight is that course equivalency is fundamentally a **semantic similarity problem** — and that is precisely what modern AI embedding models are designed to solve. A course called "Fundamentals of Computing Mathematics" and one called "Discrete Structures" may have near-identical content; only an AI reading both syllabi can reliably detect this.

---

*Documentation written for the Introduction to Artificial Intelligence midterm exam.*  
*Author: Computer Science student, Ilia State University.*
