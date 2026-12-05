---
name: lecture-study-notes
description: Generate study-material.md, important-questions.md and quiz.md for a lecture from its transcript, in this repo's course-notes format. Use when the user adds a transcript under transcripts/ and asks for study material, a quiz, important questions or revision notes.
disable-model-invocation: true
---

# Lecture study notes

Turns one lecture transcript into three files in `course-notes/`, matching the existing modules.

## Before you start

1. **Locate the transcript** under `transcripts/module-N/`. If its name does not match `lecture-NN-<topic>.txt` (or `revision-class-...txt`), propose a rename and ask. Do not rename silently.
2. **Read the whole transcript.** Large files need the `allow_large` option on Read. Do not summarise from the first part.
3. **Read two reference lectures** for format and quality: the previous lecture in the same module, and `course-notes/module-2-designing-production-grade-llm-infrastructure/lecture-05-webhooks-llm-cost-prompts-dpdp/` (all three files). Copy their structure, table styles and tone.
4. **Ask for Menti links** (see Quiz below) before writing `quiz.md`. Ask once, up front, so the user can answer while you work on the other two files.

## Output location

```
course-notes/module-N-<module-slug>/lecture-NN-<topic-slug>/
  study-material.md
  important-questions.md
  quiz.md
```

- The folder name matches the transcript file name without `.txt`.
- If the module has no folder yet, create `module-N-<slug>/` with a `README.md` like Module 2's (lecture table, file purposes, suggested study order).
- If it exists, add a row to its README lecture table.
- Add or update the module's section in `transcripts/README.md`.

## Style rules

- **British English.** Use a normal hyphen (`-`), not long dashes.
- Open with the lecture title, course and module, instructor and TAs (from the transcript), running example, labs or workshop path, and a **Transcript note** listing mis-hearings and what they stand for.
- Be concise. Tables for comparisons, short code blocks for formulae and snippets.

## study-material.md

Sections, in this order:

1. Title block and Transcript note
2. **Learning outcomes (exam-ready)**: "By the end you should be able to..." bullets
3. **Session map**: table of blocks, topics, demos or labs
4. **Numbered parts** following the lecture order: definitions, comparison tables, formulae, worked examples with the lecturer's numbers, lab results, failure cases
5. **Key takeaways**: numbered, one line each

Rules:

- **Ground every claim in the transcript.** Use the lecturer's numbers and examples, and mark anything you add as standard background, not as what was said.
- **Recompute arithmetic yourself** (metrics, storage, formula examples) and confirm it matches the stated result.
- **Quote lab outputs exactly** (scores, rankings). Do not describe a result as "good" or "high" when the transcript gives a number.
- **Do not invent examples.** If the lecturer did not use it, leave it out.
- **Flag garbled content.** When the captions mangle a name, number or price, say so and give the consistent reading, or say it is unclear. Correct lecturer slips (for example a wrong term) in a short note instead of repeating them.
- Do not pad with material from outside the lecture.

## important-questions.md

- Title: `# Lecture NN: Important Exam Q&A`, one intro line.
- Group questions under `##` topic headings that follow the study material.
- Each item: `### Qn. <question>` then `**A.** <concise answer>`.
- Cover definitions, "why", comparisons, trade-offs, and **worked calculations** with the working shown. Aim for roughly one question per major idea, 35 to 50 for a full lecture.
- Answers must agree with the study material.

## quiz.md

### Step 1: ask for Menti links

Ask the user: "Do you have the Menti links for this lecture's polls?" Wait for a yes or no only if the user is reachable; otherwise write the file from the transcript, mark every stem as reconstructed, and say links would improve it.

### Step 2a: links available

Invoke the **`menti-quiz-extractor`** skill with the links. Use the real stems and options it returns, in the original order. Fill in answers using the evidence and confidence it reports.

### Step 2b: no links

Use polls the instructor read out in the transcript. For each, say whether it was a live poll or a spoken recap. Where the stem or options were not captured, mark the item **(Reconstructed)** and say what it is inferred from. Never present a reconstructed stem as the real one.

### File format

```
# Lecture NN: In-Lecture Quizzes
<intro: how polls were run; note that stems come from the readout or Menti and which are reconstructed>

## Quiz 1 - <when in the lecture>

### Q1. <stem>

| | |
|---|---|
| **Correct ✓** | **<answer>** |

**Live note:** <audience result, if stated>
**Explanation:** <why, tied to the lecture>

## Quick self-check
| Claim | True / False |
```

End with a **Quick self-check** True/False table of 8 to 12 claims drawn from the lecture. Only state a live result if the transcript gives it.

## Quality check before finishing

1. Re-read each file against the transcript. Check lab numbers, worked examples and quiz answers.
2. Confirm the three files agree on terms, numbers and answers.
3. Check links in the module README and `transcripts/README.md` resolve.
4. Report anything you could not verify or that the captions made unclear.

## Git

- Do not commit unless the user asks.
- When committing: **no `Co-Authored-By` or other Claude attribution** in the message, and switch `gh` to `uddeshyaCodes` before pushing, then back to `Uddeshya-M_fortive` afterwards (see the user's memory notes).
- Stage only the files for this lecture.
