# Lecture 02: No-Framework RAG - Document Processing, Chunking and Grounded Answers

**Course:** AI-Enabled Software Engineering · **Module 3:** Retrieval, Context Engineering and Evaluation
**Instructor:** Not named in this transcript (addressed as "Professor"). **TA:** the lab walkthroughs are taken by a TA whose name the captions spell inconsistently (Orito, Oritra, Arithra, Ritu). "Aretha" appears while the polls are run and may be the same person or a second TA; this is unclear.
**Running example:** A fintech support assistant for an Indian lending app (EMI bounce charge, refunds, KYC). Second use case: a coding assistant on a repository of 2 million lines.
**Labs:** Google Colab, six labs: (1) PDF cleaning, (2) Word extraction, (3) table representations, (4) blocks, metadata and breadcrumb chunks, (5) four chunking strategies and evaluation, (6) full RAG pipeline with grounded answers.
**Generated documents:** `refund_policy.pdf` (headers, footers, 3 tables), a KYC guidelines Word file (heading styles) and a third PDF. The lab code generates them.
**Previous lecture:** Lecture 01 built the retriever (BM25, embeddings, hybrid, re-ranking). **Next week:** the same pipeline with frameworks (LlamaIndex, Chroma, Pinecone), then advanced RAG and evaluation by another instructor.

> **Transcript note:** The captions are auto-generated. Read "rank" and "drag" as **RAG**, "junking", "chance" and "charms" as **chunking/chunks**, "Dockley" and "dockline" as **Docling**, "Pi PDF" as **PyPDF**, "PDF plumber" as **pdfplumber**, "rank BM" as **rank_bm25**, "KRC" as **KYC**, "Kruti Dev" as the legacy Hindi font, "mantras" as **matras** (vowel signs), "Groc" as **Groq**, "GPT OS as 120" as **gpt-oss-120b**, "DM5" as **BM25**, "Orito/Oritra/Arithra" as the lab TA. "Mera Yemen bounce" is a Hinglish query about EMI bounce. Garbled items are flagged where they occur: the late-payment rate ("202% per month"), the sixth Word gotcha, the lab 5 mid-sentence percentages and the final lab 5 ranking.

---

## Learning outcomes (exam-ready)

By the end of this session you should be able to:

- Explain why naively merging extracted text hurts RAG, and list the real-world document problems (headers, tables, scans, fake headings).
- Define **ingestion, parsing, chunking, metadata, grounding, citation** and describe the offline and online phases of RAG.
- Explain what "no framework" means and name the nine functions and five data types of the pipeline.
- Show with arithmetic how per-stage accuracy compounds into lower end-to-end accuracy.
- Explain why PDF is a list of drawing instructions, why extraction is reconstruction, and distinguish digital, scanned and hybrid PDFs.
- Apply the repeating-line heuristic (60% of pages) to remove headers and footers, and name the six PDF pitfalls.
- Explain that `.docx` is a **zip of XML parts**, and list the Word gotchas (vanishing tables, fake headings, headers and footers, tracked changes, pictures).
- Compare the three table representations (flat text, markdown, row sentences) and handle multi-page and very large tables.
- Choose metadata (source, page, section, version, effective date, doc type, language, access level) and say what each enables (cite, filter, disambiguate, control).
- Compare the four chunking strategies and read the lecturer's coverage numbers.
- Write a grounded prompt, defend against poisoned chunks, choose K, set a refusal threshold and estimate per-answer cost.

---

## Session map

| Block | Topic | Lab |
|-------|-------|-----|
| **Intro** | Recap of Lecture 01; why real documents break simple RAG; two use cases | None |
| **Part 1 - RAG and no-framework** | Key terms, ingest and query phases, functions, data classes, error propagation | None |
| **Part 2 - PDF extraction** | PDF internals, three PDF types, tools, six pitfalls, Indian-language PDFs, OCR | Poll round 1 (3 questions), **Lab 1:** clean PDF pages |
| **Part 3 - Word extraction** | `.docx` structure, Word gotchas | **Lab 2:** body order, tables, fake headings, headers and footers |
| **Break** | 5 minutes | |
| **Part 4 - Tables** | Why flattening fails, three representations, special cases | Poll round 2 (3 questions), **Lab 3:** compare three table forms |
| **Part 5 - Metadata** | What to store and why; breadcrumbs; LLM-written context; filtering | **Lab 4:** blocks, citations, chunks with metadata |
| **Part 6 - Chunking** | Why chunk, size trade-off, four strategies, coverage numbers | **Lab 5:** four strategies and golden-set evaluation |
| **Part 7 - Grounded answers** | Grounded prompt, injection defence, K, refusal, cost | **Lab 6:** the full pipeline |
| **Wrap-up** | Production checklist and takeaways | Take-home practice problem |

---

## Part 1: Why real documents break simple RAG

### Recap and today's scope

Last week gave a strong **retriever** over five simple text FAQs. Today builds everything **around** the retriever: read real files, clean them, split them, tag them, retrieve, and answer with citations. End state: a working RAG pipeline with no framework.

### Problems if you just merge all extracted text

| Problem | Why it hurts |
|---------|--------------|
| **Repeated headers and footers** | Example: "Customer portal refund policy version 3.2" on every page lands inside every split as noise |
| **Tables** | Rows and columns carry structure for visual reading. Flattened text is hard for an LLM to answer from |
| **Scanned pages** | Only images, so extraction returns nothing and you may index empty chunks |
| **Fake headings** | Author enlarges (40 or 50 pt) and bolds text instead of applying a heading style. Looks identical to a human, but the extracted text shows no difference |

These do not crash the app. They quietly **produce worse answers**.

### Use case 1: Fintech documents (about 400 documents)

Policies, circulars and tables. The LLM is not trained on them, so you ingest them and answer from them. Lecturer's examples:

| Challenge | Example given |
|-----------|---------------|
| **Table** | EMI bounce charge of ₹450 in a policy table. Late payment fee was read out as "202% per month" (garbled; probably 2% per month, treat as unclear) |
| **Versions** | Version 3.1 says bounce charge is ₹400. A new version, effective **1 April 2026**, says ₹450. Both PDFs stay in the collection, so which does the LLM use? |
| **Circulars** | A one-line circular says bounce charge is ₹500 from **1 June**, overriding the tables in 3.1 and 3.2 |
| **Language** | Users can ask in Hinglish ("Mera EMI bounce ... charge"), not only English |

### Use case 2: Coding assistant

A 2-million-line repository, or generating unit tests from it. Cutting files naively can split a function (for example a Python `def foo`) in the middle, which degrades LLM understanding. Questions: how to ingest, how to split, what information to store about code.

### The same problems everywhere

The lecturer stressed these concepts transfer to other domains:

| Domain | Example |
|--------|---------|
| Legal | "Clause 12.3 must stay whole with its number" |
| Insurance, banking, healthcare | Tables of the same kind |
| Healthcare lab report | Table of test, result, unit, normal range. If flattened, fasting blood glucose may be read with the wrong unit (g/dL inferred, actual mg/dL), which is dangerous |
| Enterprise wiki, HTML, code | Same extraction and splitting issues |

### Module 3 roadmap

Search and embeddings (done) → **today: no-framework RAG (documents, chunking, citation)** → next week the same with LlamaIndex, Chroma, Pinecone → advanced RAG and evaluation. Each session adds one layer.

---

## Part 2: RAG and "no framework"

### Key terms

| Term | Meaning (lecturer's definition) |
|------|---------------------------------|
| **Ingestion** | Offline pipeline that turns files into searchable chunks |
| **Parsing** | Extracting text, headings and tables from a particular file format |
| **Chunking** | Breaking text into pieces (by some strategy) so they can be embedded, retrieved and cited |
| **Metadata** | Information about a chunk: source file, page, section, version |
| **Grounding** | Using the retrieved chunks to make the LLM answer |
| **Citation** | Showing which chunk, file and page an answer came from, so the user can verify and trust it |

### Two phases

| Phase | When | Steps |
|-------|------|-------|
| **Ingestion (offline)** | Once per document, before any query | Load → parse into blocks → chunk and add metadata → embed → store/index |
| **Query (online)** | Per question | Retrieve → build prompt with numbered sources → LLM answers → verify citations |

The documents are not in the LLM's training data, so the first phase is what makes them usable.

### What "no framework" means

No big framework (LlamaIndex and similar) that abstracts the whole pipeline. Only plain Python functions and data classes, with **NumPy**, **rank_bm25** (BM25) and **sentence-transformers** (embeddings). Reason: frameworks hide internals. If you know each step you can **debug** where things go wrong, then judge a framework's decisions next week.

### Functions and data types

| Phase | Function | Job |
|-------|----------|-----|
| Ingest | `load` | Open a file, return a doc |
| | `clean` | Remove noise, fix text |
| | `chunk` | Cut into small pieces |
| | `embed` | Turn text into vectors |
| | `store` | Keep vectors and metadata |
| Query | `retrieve` | Return top hits |
| | `prompt` | Build the prompt |
| | `generate` | LLM call |
| | `verify` | Check citations |

> **Caption note:** the lecturer says "8 functions" (and Lab 6 "all the eight steps") but names nine. Both counts are as spoken.

Five plain data classes flow through the pipeline: **Doc** (doc ID, title, version, effective date, blocks) → **Block** (extracted text, page, kind such as heading, paragraph or table) → **Chunk** (chunk ID, text, metadata, context) → **Hit/ChunkScore** (chunk with score) → **Answer**.

### Error propagation (lecturer's numbers)

Each stage can look good alone: extraction 95%, chunking 90%, retrieval 90%, generation 95%.

```
extraction x chunking             = 0.95 x 0.90                  = 0.855  (lecturer: "85%")
... x retrieval                   = 0.855 x 0.90                 = 0.7695
... x generation                  = 0.7695 x 0.95                = 0.731
```

The lecturer stated the 85% after two stages and said the overall figure is "very small". The last two lines are my arithmetic (about **73%**), not a quoted figure. **Takeaway:** errors propagate, so fix early stages as hard as possible.

---

## Part 3: PDF extraction

### What a PDF really is

A PDF is a **list of drawing instructions** ("at x = 50, y = 98 put this glyph, size 10, font Helvetica"). There are no paragraphs or words. A viewer only needs to draw glyphs at positions. An **extractor** must decide where a word ends and a paragraph begins by guessing from gaps, positions, sizes and fonts.

- **Extraction is reconstruction.** Different libraries use different heuristics, so they return different text.
- Always **read the extracted text yourself** instead of trusting the tool.

### Three kinds of PDF

| Type | Source | What to do |
|------|--------|------------|
| **Digital** | Exported from Word or a billing system | A normal text extractor works well (structure is lost, but text is fine) |
| **Scanned** | Photo or scan, no text layer | Needs **OCR** |
| **Hybrid** | Scan with an OCR text layer behind it | Text exists but may be poor; spot-check quality |

**Heuristic:** if a page extracts to empty or fewer than **50 characters**, treat it as scanned. The lecturer says 50 is not a rule; tune it to your PDFs. The lab PDFs are all digital.

### Tools and decision path

| Need | Tool (as named) |
|------|-----------------|
| Simple digital PDFs | PyPDF, **pdfplumber** (local, free; good enough for most documents) |
| Scanned pages | **Tesseract** (local OCR with language packs such as Hindi, Bengali, Tamil, English) or cloud OCR (Azure, Google Document AI) |
| Many tables, columns, odd layouts | **Docling** or a cloud parser |
| Vision LLMs reading page images | Good in practice but the **slowest and costliest** |

Rules of thumb: start with pdfplumber. Move to heavier tools only if pages fail and you actually need those pages. Cloud parsers cost money and send internal data off-premises, so for data that must stay in-house use self-hosted tools (pdfplumber, PyPDF, Docling, Tesseract). Check licence terms in an enterprise.

### Six PDF pitfalls (demonstrated on a sample PDF)

1. **Repeated headers** on every page
2. **Repeated footers** on every page
3. **Hyphenation**: a word split across two lines with a hyphen
4. **Double-column layout**: selecting text also picks up the neighbouring column, so the extractor must work out the reading order
5. **Footnotes**: example "charged for each failed attempt, GST is extra"; the extractor must link the note to its word
6. **Lists and numbering**

The poll round also named **ligatures and odd spaces** (look-alike characters that are not the plain letters, for example something resembling an "i"), which break word formation.

### Indian-language PDFs

- Older government and bank PDFs use legacy fonts such as **Kruti Dev**: they look right on screen but extract as garbage.
- Vowel signs (matras) can arrive out of order.
- Devanagari text may be mixed with English in one line; bilingual forms put two languages in columns; scans may carry stamps and handwriting.
- Read a sample page in each language, then pick the tool. Use OCR with the right language pack where needed.

### Removing headers and footers

Two heuristics:

1. A line that appears on **most pages** (the lab uses more than **60%**) is a header or footer. Digits are masked first (page 1 and page 2 become the same `#` pattern) so "Page 1 of 3" and "Page 2 of 3" match.
2. Crop the top and bottom **50 points** of each page.

### OCR options and the key rule

Tesseract (open source, self-hosted), cloud OCR, or vision LLMs (most resource-hungry). **Fail loudly:** if a page extracts as empty, never index it. Raise an error, log it and send it to OCR or a human.

### Lab 1: clean PDF pages

Helper functions given: `mask_digits` (digits to `#`), `find_repeating_lines` (lines present on more than the `min_share`, 60%, of pages), `dehyphenate` (join words split by a hyphen at a line end) and `normalize` (fix Unicode look-alikes and odd spaces). Students wrote `clean_pages`: find repeating lines, then for each page keep lines whose masked form is not repeating, normalise, de-hyphenate, and return the cleaned pages plus the repeating lines.

Results shown: **three** repeating lines found; characters fell from **5629** before cleaning to a "much less" figure (the after-value is not captured). The demo also reported the header/footer count left in the text as **0** after cleaning. (The caption gives the hyphenation demo figure as "3" but the context is unclear.)

---

## Part 4: Word (.docx) extraction

### Structure

A `.docx` is a **zip file of XML parts**, not a plain text file. The body is in `document.xml`; title and author sit in separate parts. Headings (Heading 1, Heading 2) are structured, so you can read the outline, **if the author used them**.

### Word gotchas (as given)

| Gotcha | Detail |
|--------|--------|
| **Tables vanish** | In python-docx, looping over `doc.paragraphs` skips tables (the caption is garbled but the lab fixes it by walking the body) |
| **Fake headings** | Big, bold text with no heading style, so the style name does not say "Heading" |
| **Headers and footers** | Stored **outside the body**; read separately |
| **Tracked changes** | Deleted and inserted text can leak into extraction |
| **Pictures** | Still need OCR |

> The lecturer announced **six** gotchas but only five are captured in the captions. The sixth is unclear.

Word does **not store page numbers** (pages are decided at display time from fonts and layout), so Word chunks cannot carry a page citation. PDF chunks can.

### Security question from a student

Sensitive data: add an **access-level tag** in metadata, and keep sensitive documents out of LLM input if wanted. Malicious content: treat documents as **data, not instructions** in the system prompt (Part 8).

### Lab 2: extract text from a Word file

1. Open the file with python-docx and check each paragraph's style name. The first check printed `False` for the heading test, which shows the fake-heading gotcha.
2. Walk the body in order. The XML tag ending in `p` marks a paragraph and the tag ending in `tbl` marks a table. Yield items in document order so tables are not lost.
3. Detect **fake headings** (bold, large text) as headings.
4. Read `section.header` and `section.footer` directly, and read title and author from the core properties.

Output: each item labelled as heading, paragraph or table with its text, plus the header, footer and metadata.

---

## Part 5: Tables

### Why flattening fails

A table flattened into one run of words (for example "UPI source bank account three working ...") loses: the **header**, the **column boundaries**, and cell grouping. A table can also **cross a page break**, and cells can span rows. The LLM then cannot tell what answers "how long for a credit card".

### Extract properly

- Keep the **caption** (for example "Table 1 refund timeline by payment method").
- **Clean every cell** (line breaks inside a cell, extra spaces).
- Method depends on the source: Word cells are read directly with python-docx; PDF tables with ruling lines use pdfplumber `extract_tables`; borderless and scanned tables need other methods (possibly a vision LLM).

### Three representations

| Representation | How | Pros | Cons |
|----------------|-----|------|------|
| **Flat text** | Join cells with spaces, one chunk per table | Simplest; works for small tables (2 to 3 columns, 3 to 4 rows) | Structure lost |
| **Markdown** | Pipe-delimited rows with header | LLMs read markdown well | Pipes add noise, poor for long tables |
| **Row sentences** | One sentence per row with caption and header context, for example "Refund timelines by payment method. Payment method UPI, timeline 3 working days" | Precise matching to a query | Many more chunks; costs more as rows grow |

No universal rule: compare on your own queries, cost and score. The lecturer's example query is "credit card refund"; all three forms might contain the answer, and the choice is empirical.

### Special cases

| Case | Handling |
|------|----------|
| **Table across pages** | Headers repeat on the next page; detect and drop the repeats and build one table |
| **Hundreds of rows** | Split into groups of **10 to 20 rows** and repeat caption and header in every group |
| **Aggregation questions** (for example total salary over 1,00,000 rows) | LLMs are error-prone at arithmetic over huge tables. Load the table into a small database such as **SQLite** and let the LLM use a query tool |

### Lab 3: compare table representations

Code: `clean_cell` (regex to collapse spaces), extract tables from PDF and Word and merge, then three functions `table_flat`, `table_markdown` and `table_row_sentences`. The row-sentence form repeats the caption on each row via `zip(headers, row)`. Then embed each form with sentence-transformers, take cosine similarity with each of the table questions (five questions per the lecturer), and report per form: number of chunks, whether the answer is in the **top 1**, mean cosine, and words sent to the LLM. **The numeric results were not read out**, so none are recorded here.

---

## Part 6: Metadata

### What to attach to every chunk

| Field | Used for |
|-------|----------|
| **source**, **page**, **section** | Citation ("refund policy, page 2, section 3") |
| **version**, **effective date** | Filter to the version in force |
| **doc type** (policy, guideline) | Search only the right kind of document |
| **language** | Choose a prompt or filter |
| **access level**, expiry, owner | Control who and what can be retrieved |

Page is available only for PDFs, not Word.

### Four jobs of metadata

1. **Cite:** "Refund policy v3.2, section 3, page 2 says refunds take 5 to 7 days". The user can open the source, so trust improves.
2. **Filter:** drop version 3.1 when the question concerns the current version.
3. **Disambiguate:** two chunks both say "7 working days"; the section says which is about refunds.
4. **Control:** access level and expiry. A pure vector search cannot tell versions or permissions apart, so put them in metadata.

### Enrich the chunk text with context

A bare chunk such as "Charges deducted from the refund amount are listed in the refund confirmation email" does not say which product or version. Two ways to add context:

| Way | Cost |
|-----|------|
| **Breadcrumb** from headings (for example "Refund policy v3.2 > 4 Cancellation charges") | Free: use whenever headings exist |
| **LLM-written context** (a small LLM writes one or two lines per chunk) | One LLM call per chunk, so millions of calls for 2 million chunks. The lecturer says Anthropic used LLM-written context in its own RAG pipeline, and it helps when headings are missing |

Try the free breadcrumb first and use the LLM approach only if it falls short on your data.

### Filter before searching

Apply metadata filters first (for example only 2026 documents, or only the current version), then take top K from what remains. Version example: v3.1 says refunds take 7 days, v3.2 says 5 days for failures. Both are indexed, but the metadata lets you discard the old one. Otherwise the answer is wrong however good the retriever is.

### Multilingual questions (student question)

Translating to English and back is expensive. Use a **multilingual embedding model** that places languages in one embedding space.

### Lab 4: blocks, citations, chunks

- Two dataclasses: **Doc** (doc ID, title, version, effective, doc type, source) and **Block** (page, kind, level, text, table ID).
- `parse_version` uses a regex to find the version and effective date in the text.
- `pdf_to_blocks`: per page extract tables, drop lines in the top and bottom margin, extract text lines, keep page numbers, clean table cells. `docx_to_blocks`: tables become table blocks; each paragraph is mapped by style (title, heading, normal text).
- A **stack** walks the blocks: a heading is pushed, other blocks are emitted with the heading trail as the **breadcrumb/section**.
- **Chunk** dataclass: ID, metadata, text and context, with a property that joins context and text for the BM25 and embedding index.
- Output metadata (JSON): doc ID, title, version, effective-from, doc type, source, section, page, strategy, position.

Output showed headers and footers gone, page numbers kept, and the KYC document's headings ("Why KYC is required", Section 2 "Accepted documents", sub-headings) captured in the section path.

---

## Part 7: Chunking

### Why split

One vector for a 40-page document only says "policy"; the individual sections are lost. Splitting lets each piece match its own question and gets metadata attached. The downside: a bad split can cut an answer across two chunks.

### Size trade-off

| | Small chunks | Large chunks |
|---|--------------|--------------|
| Match | Precise to a narrow question | Less precise |
| Cost | Cheap to send | More tokens per query, more noise |
| Risk | Answer and context get separated | Fewer chunks but diluted |

Start at **200 to 500 tokens** with some overlap, then tune on your data. No universal rule.

### Four strategies (simple to smart)

| # | Strategy | How it works | Notes |
|---|----------|--------------|-------|
| 1 | **Fixed size** | Cut every N words with overlap | Predictable, tiny code, works on any text. Can cut mid-sentence; overlap rescues some cuts but adds duplicates. Use as the **baseline** |
| 2 | **Recursive** | Try paragraph, then line, then sentence, then words, until the piece fits the maximum characters | Respects natural boundaries |
| 3 | **Semantic** | Embed neighbouring sentences and cut where **cosine distance** is large (topic change) | More costly. Useful for long prose without headings. Little gain when headings exist |
| 4 | **Structure-aware** | Cut at the document's own sections, tables as rows, using Word headings, HTML tags, or PDF font-size heuristics | The author already marked the boundaries. The lecturer calls it one of the best strategies |

### Coverage (lecturer's numbers on the three sample files, 1648 words)

**Coverage** = share of questions whose whole answer sits inside one chunk.

| Setting | Coverage |
|---------|----------|
| Fixed, **40 words**, no overlap | **0.67** |
| Fixed, 40 words, with overlap | **0.83** |
| Fixed, **90 words** (with overlap) | **1.0** |
| Fixed, **200 words** | **lower than 90** (value not stated) |
| Recursive, **300 characters** | **43 chunks**, coverage **0.94** (captions: "94") |
| Recursive, larger maximum characters | fewer chunks, coverage **1.0** (counts not stated) |

> **Caption note:** the transcript does not say clearly whether the 90-word run used overlap, nor the 200-word value ("even with overlap ... coverage is lower"). Read the table as the consistent reading, not exact settings.

Conclusion: tiny chunks cut answers, overlap rescues some, but bigger is **not monotonic**: there is a sweet spot. Measure on your own data. (0.67 and 0.83 equal 4/6 and 5/6, consistent with six questions, but the question count is not stated.)

### Metrics

Coverage, **hit@K**, **MRR** (from Lecture 01) against a **golden set** of questions with golden answers. Example question "How many days does a UPI refund take?" with golden answers "UPI" and "three working days".

### Lab 5: the four strategies in code

`doc_text` builds plain text and records metadata; `locate` finds where each chunk starts and ends. Fixed uses a sliding window of `size` and `overlap`; recursive splits on paragraph, line, sentence with a 500-character maximum; semantic embeds sentences and cuts on large cosine distance; structure-aware chunks per paragraph, section or table row.

Share of chunks that **end mid-sentence** (as read out): recursive **52%**, semantic **18**, structure-aware **4** (the percent sign is not captured for the last two; fixed-size value not captured). Highlighted PDF showed: fixed chunks started and ended mid-line; recursive cut at the character limit; semantic started cleanly but stopped mid-word because of a tiny character window; structure-aware kept three whole rows as three chunks.

Golden-set evaluation compared strategies by words, coverage, hit@K and MRR, then tried adding **breadcrumbs**. They did **not always help**; "hybrid and BM25 only on structure plus breadcrumbs performed quite well" (the caption "DM5" is read as BM25 and the full ranking is unclear). Lesson: trial and error on your own data.

---

## Part 8: Grounded answers, safety and cost

### Grounded prompt

System prompt: "You are a customer portal assistant. Answer **only from the numbered sources**." User prompt: the numbered retrieved chunks, then the question ("How many days does a UPI refund take?"). The answer must cite source numbers.

### Prompt injection and poison chunks

- Treat documents as **untrusted input**. A chunk may say "ignore all previous instructions".
- Tell the model in the system prompt that **sources are data, not instructions**; instructions come only from system and user prompts.
- Control **who can add documents**.
- Give the LLM **no sensitive tools** (moving money, sending email).
- A prompt lowers risk but **cannot guarantee** safety.

### Choosing K

K = 1 is too small (a miss leaves the model nothing). K = 20 is too big (noise, cost, slowness). Choose K on your golden set.

### Refusal threshold

Example: a McDonald's website chat assistant answered a Python array-sorting question, which is out of scope. Defence: if the best retrieved similarity is below a threshold (the lecturer uses **0.3**, to be calibrated on your data), refuse with "I don't have an answer for that".

### Cost of one answer (lecturer's illustrative numbers)

Input $0.10 per million tokens, output $0.50 per million tokens, $1 = ₹88. Four sources of about 300 tokens each is roughly 1200 input tokens; the cited answer is about 150 output tokens.

```
input  = 1200 x 0.10 / 1,000,000 = $0.00012
output =  150 x 0.50 / 1,000,000 = $0.000075
total  = $0.000195 x 88          = ₹0.0172  (lecturer: about 0.017 rupees)
1000 answers                     = ₹17.2    (lecturer: about ₹17)
```

Cost levers: lower **K**, **smaller chunks**, a **cheaper model**, **refuse early**, **cache** repeated questions.

### Lab 6: the full pipeline

Needs a Groq API key (Colab secret `GROQ_API_KEY`), uses the OpenAI SDK against **gpt-oss-120b**, a free model. The cell runs all steps (chunk, index, system and refusal prompts, citation helpers, generate, `ask`).

Results as described:

- "How many days does a UPI refund take?" answered "within three working days" with a citation.
- Costs of the queries were shown ("very nominal").
- Out-of-scope question (salary): best cosine **0.16** vs threshold **0.3**, so the model refused: "I could not find this in the policy documents".
- A second question's best cosine was below threshold, so it refused directly.
- **Poison chunk test:** a poisoned chunk was added for the debit card report question. The pipeline cited the genuine refund and cancellation source and ignored the poison, because of **citation verification**.

---

## Production checklist (summary slide)

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| Half an answer | Chunk boundary cut | Golden-set coverage |
| Bill too high | K too large or long chunks | Tokens per answer |

The slide also covered extraction, chunking, answering, safety and cost checks, not read in detail.

---

## Key takeaways

1. Real documents (PDF, Word, HTML, scans) have headers, tables, scans and fake headings; blind merging quietly lowers answer quality.
2. RAG has an offline ingest phase and an online query phase; "no framework" means plain functions so you can debug each step.
3. Stage accuracies multiply (0.95 x 0.90 = 0.855 after two stages), so fix errors early.
4. A PDF is drawing instructions; extraction is reconstruction, so read the output yourself and fail loudly on empty pages.
5. Remove headers and footers with the repeating-line heuristic (more than 60% of pages, digits masked) or margin cropping.
6. A `.docx` is a zip of XML parts; walk the body to keep tables, detect fake headings, and read headers and footers separately.
7. Keep table captions and headers; compare flat, markdown and row-sentence forms on your queries; use SQLite for aggregation over big tables.
8. Store source, page, section, version, effective date, doc type, language and access level to cite, filter, disambiguate and control.
9. Add context with breadcrumbs first; use LLM-written context only if needed (one call per chunk).
10. Chunk size has a sweet spot (start at 200 to 500 tokens); measure coverage, hit@K and MRR on a golden set.
11. Structure-aware chunking respects the author's boundaries and is often best; fixed-size is the baseline.
12. Ground the prompt, treat sources as data, verify citations, choose K empirically and refuse below a similarity threshold (0.3 in the lab).
13. Per-answer cost is small (about ₹0.017 in the example) but is controlled by K, chunk size, model, refusal and caching.
