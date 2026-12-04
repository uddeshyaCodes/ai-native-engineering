# Lecture 02: In-Lecture Quizzes

Live Mentimeter polls were run after the PDF section (Part 1, 3 questions) and after the Word lab and break (Part 2, 3 questions). The deck also has a Part 3 with 3 questions on metadata, chunking and versions; **the transcript has no readout of Part 3**, so it may not have been run live. Questions and options below are taken verbatim from the Mentimeter deck (9 questions, original order). **The deck has no answer-key slides**, so every answer is taken from the lecture. Each question is marked **Stated** (the lecturer gave the answer in the transcript) or **Deduced** (the lecture content clearly implies it). Live notes come from the transcript where recorded.

---

## Quiz 1 - Part 1: after PDF extraction

### Q1. Zero characters on every page

**Stem:** A 40-page PDF extracts to 0 characters on every page, yet it looks fine on screen. What is the most likely cause?

| Option | |
|---|---|
| **A ✓** | **The pages are scanned images with no text layer** |
| B | The file is too large for pdfplumber |
| C | The embedding model is the wrong one |
| D | The header and footer were removed |

**Live note:** The lecturer said almost all respondents were correct.
**Explanation (Stated):** Scanned pages are images, so a normal text extractor returns no characters and OCR is needed. An empty or under-50-character page is the lecturer's heuristic for a scan.

---

### Q2. Weak pipeline

**Stem:** If the overall performance of a RAG pipeline with four stages Extraction, Chunking, Retrieval and Generation is not up to the mark, what needs to be done?

| Option | |
|---|---|
| A | Fix the later strong stage |
| B | Fix the intermediate weak stage |
| **C ✓** | **Fix the earliest weak stage** |
| D | None of these |

**Explanation (Stated):** Errors propagate through the stages, so fixing the early stage stops the damage spreading. Worked example: 0.95 x 0.90 = 0.855 after two stages.

---

### Q3. PDF extraction pitfalls

**Stem:** Which of the following are Pdf extraction pitfalls?

| Option | |
|---|---|
| A | Header and Footer |
| B | Ligatures, odd spaces |
| C | Footnotes |
| **D ✓** | **All of these** |

**Explanation (Stated):** The lecturer said the answer is all of these: repeated headers and footers, look-alike characters and odd spaces, and footnotes.

---

## Quiz 2 - Part 2: after the Word lab and break

### Q4. What is a .docx?

**Stem:** A .docx is a _________ file of __________ parts and the structure is stored.

| Option | |
|---|---|
| A | Pdf, HTML |
| B | Text, XML |
| C | Excel, YAML |
| **D ✓** | **Zip, XML** |

**Live note:** The lecturer said many respondents picked a different answer (the caption is garbled, "things with external", so which option is unclear), and that the correct answer is Zip.
**Explanation (Stated):** A `.docx` is a zip of XML parts, not a single text file. The XML parts contain the text, but the file itself is a zip.

---

### Q5. Table spanning two pages

**Stem:** What happens when a table spans across two pages?

| Option | |
|---|---|
| A | Table data gets lost |
| **B ✓** | **Splits one table into two** |
| C | Splits one table into three |
| D | Column blurs into one stream |

**Explanation (Stated):** The lecturer said the table is typically split into two.

---

### Q6. Best practice for tables across pages

**Stem:** When extracting table across pages, what is considered a best practice?

| Option | |
|---|---|
| A | Include the header only in the first chunk |
| B | Exclude the header from all chunks |
| **C ✓** | **Repeat the header in every chunk** |
| D | Create a separate chunk for the header |

**Live note:** The lecturer said the answers were clearly distributed across options.
**Explanation (Stated):** Without the header, the later part of the table has cells with no meaning. Repeat the caption and header in every chunk (the lecture also repeats them in every group of 10 to 20 rows).

---

## Quiz 3 - Part 3: metadata, chunking and versions (not read out in the transcript)

### Q7. When to capture metadata

**Stem:** When should metadata be captured?

| Option | |
|---|---|
| A | After converting text to plain string |
| **B ✓** | **At extraction time** |
| C | During final indexing |
| D | Only when OCR fails |

**Explanation (Deduced):** The lecture adds source, page, section and version while processing the documents (Lab 4 builds blocks with page and section). Once text is a plain string, the page and heading are gone.

---

### Q8. First chunking strategy to try

**Stem:** A policy PDF has numbered headings and several tables. Which chunking strategy is the best first try?

| Option | |
|---|---|
| A | Fixed-size, 500 words, no overlap |
| B | Semantic chunking at the 50th percentile |
| **C ✓** | **Structure-aware, with tables turned into row chunks** |
| D | One chunk per PDF page |

**Explanation (Deduced):** The lecturer called structure-aware chunking one of the best because the author already marked the boundaries, and said semantic chunking adds little when headings exist. In Lab 5 structure-aware ended mid-sentence least (read out as 4, against 52% for recursive and 18 for semantic; units not captured for the last two).

---

### Q9. Wrong version quoted

**Stem:** The bot confidently quotes a 7-day refund rule, but policy v3.2 says 5 days. Both v3.1 and v3.2 are indexed. What is the best fix?

| Option | |
|---|---|
| A | Use a larger embedding model |
| **B ✓** | **Store version and status, and filter to current by default** |
| C | Make every chunk longer |
| D | Ask the model to be more careful |

**Explanation (Deduced):** The lecturer's own example is v3.1 saying 7 days and v3.2 saying 5. His fix is to keep version in metadata and filter out the old one, because "no matter how good your retriever is" the old chunk gives a wrong answer.

---

## Quick self-check

| Claim | True / False |
|-------|--------------|
| A PDF stores paragraphs, so extraction is just reading them out. | False (it is drawing instructions; extraction is reconstruction) |
| A page that extracts to under 50 characters can be treated as scanned. | True (a tunable heuristic, not a rule) |
| A line that appears on more than 60% of pages is treated as a header or footer in the lab. | True |
| A `.docx` is a plain text file. | False (zip of XML parts) |
| Word files store page numbers, so Word chunks can cite a page. | False |
| Stage accuracies 0.95 and 0.90 give 0.855 after two stages. | True |
| Row sentences give the fewest chunks of the three table forms. | False (they give the most) |
| A very large table needing totals can be put in SQLite and queried by the LLM. | True |
| Chunk coverage always rises as chunk size grows. | False (a sweet spot; 200 words was lower than 90) |
| LLM-written chunk context costs one LLM call per chunk. | True |
| Retrieved documents should be treated as instructions. | False (data, not instructions) |
| If the best similarity is below the threshold (0.3 in the lab), the pipeline refuses. | True |
