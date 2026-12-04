# Lecture 02: Important Exam Q&A

Practice questions on no-framework RAG: document processing, tables, metadata, chunking and grounded answers. Answers are concise and agree with `study-material.md`.

---

## Why real documents break RAG

### Q1. Why is simply merging all extracted text a bad idea?

**A.** Real documents contain noise and structure that merging destroys: repeated headers and footers end up in every chunk, tables are flattened, scanned pages give empty text, and fake headings look like normal text. The app does not crash, but answers get worse.

### Q2. What is a fake heading and why does it matter?

**A.** Text made to look like a heading by enlarging (for example 40 or 50 pt) and bolding it, instead of applying a heading style. A human sees a heading, but the extracted text or style name shows no difference, so heading-based structure is lost.

### Q3. Using the lecturer's bounce-charge example, why do versions and circulars cause trouble?

**A.** Version 3.1 says ₹400 and the version effective 1 April 2026 says ₹450. Both PDFs stay indexed, so the LLM may pick the wrong one. A one-line circular (₹500 from 1 June) can override both tables. Version and effective date must be stored and used to filter.

### Q4. Give the healthcare example of why flattened tables are dangerous.

**A.** A blood report table has test, result, unit and normal range. If flattened, the model may not know the unit for fasting glucose and infer g/dL when it is actually mg/dL, giving a wrong and dangerous answer.

### Q5. Name two risks of splitting code naively in a coding assistant.

**A.** A function (for example `def foo`) can be split in the middle so the body is separated from its signature, which degrades the LLM's understanding. You must also decide what information to store about code.

---

## RAG and no-framework

### Q6. Define ingestion, parsing, chunking, metadata, grounding and citation.

**A.** **Ingestion:** offline pipeline turning files into searchable chunks. **Parsing:** extracting text, headings and tables from a file format. **Chunking:** breaking text into pieces for embedding, retrieval and citation. **Metadata:** information about a chunk (source, page, section, version). **Grounding:** making the LLM answer from retrieved text. **Citation:** showing which chunk and page the answer came from so the user can verify it.

### Q7. What happens in the offline and online phases of RAG?

**A.** **Offline (once per document):** load, parse into blocks, chunk with metadata, embed, store. **Online (per query):** retrieve, build a prompt with numbered sources, LLM answers, verify citations.

### Q8. What does "no framework" mean and why teach it first?

**A.** Plain Python functions and dataclasses with NumPy, rank_bm25 and sentence-transformers, and no LlamaIndex-style framework. Knowing the internals lets you debug each step and judge a framework's hidden decisions later.

### Q9. List the pipeline functions and the data types.

**A.** Ingest: `load`, `clean`, `chunk`, `embed`, `store`. Query: `retrieve`, `prompt`, `generate`, `verify`. Data types: Doc, Block, Chunk, Hit (chunk with score), Answer. (The lecturer says "8" functions but names nine.)

### Q10. Stage accuracies are extraction 95%, chunking 90%, retrieval 90%, generation 95%. What is the end-to-end accuracy and what is the lesson?

**A.** Multiply: 0.95 x 0.90 = 0.855, x 0.90 = 0.7695, x 0.95 = about **0.731** (73%). The lecturer quoted 85% after the first two stages. Each stage looks fine alone, but errors propagate, so fix early stages first.

---

## PDF extraction

### Q11. What is a PDF internally?

**A.** A list of drawing instructions (put this glyph at this x, y with this size and font). It has no paragraphs or words.

### Q12. Why is extraction hard for an extractor but not for a PDF viewer?

**A.** A viewer just draws glyphs at positions. An extractor must find word and paragraph boundaries by guessing from gaps, positions, sizes and fonts. So extraction is reconstruction, and different libraries give different text.

### Q13. Distinguish digital, scanned and hybrid PDFs and the handling of each.

**A.** **Digital:** has text, use a normal extractor. **Scanned:** image only, needs OCR. **Hybrid:** scan with an OCR text layer, text exists but quality may be poor, so spot-check.

### Q14. What is the lecturer's heuristic to spot a scanned page?

**A.** A page that extracts to empty or fewer than 50 characters. The value 50 is tunable, not a rule.

### Q15. A 40-page PDF extracts 0 characters on every page. Most likely cause?

**A.** The pages are scanned images with no text layer, so a text extractor returns nothing and OCR is required.

### Q16. Which tools were named for which case?

**A.** Simple digital PDFs: PyPDF or pdfplumber. Scans: Tesseract (local) or cloud OCR (Azure, Google Document AI). Many tables, columns or odd layouts: Docling or a cloud parser. Vision LLMs read page images but are the slowest and costliest.

### Q17. When should you avoid cloud parsers?

**A.** When internal data must not leave your premises. Self-host pdfplumber, PyPDF, Docling or Tesseract instead. Also check licence terms and cost.

### Q18. List the six PDF extraction pitfalls.

**A.** Repeated headers, repeated footers, hyphenation, double-column layout, footnotes, lists and numbering. (The poll also named ligatures and odd spaces.)

### Q19. Why do multi-column layouts break extraction?

**A.** Selecting text in one column also picks up the neighbouring column, so the extractor must work out the reading order or sentences get interleaved.

### Q20. What extra problems do Indian-language PDFs have?

**A.** Legacy fonts such as Kruti Dev look right but extract as garbage, vowel signs (matras) arrive out of order, Devanagari mixes with English in one line, forms can be bilingual in columns, and scans may have stamps or handwriting. Read a sample page per language, then choose a tool and OCR language pack.

### Q21. State the two heuristics for removing headers and footers.

**A.** (1) A line that appears on most pages (lab: more than 60%) is a header or footer, with digits masked so "Page 1" and "Page 2" match. (2) Crop the top and bottom 50 points of each page.

### Q22. Why mask digits before finding repeating lines?

**A.** Page numbers differ per page. Replacing digits with `#` turns "Page 1 of 3" and "Page 2 of 3" into the same pattern so they count as repeating.

### Q23. What does "fail loudly" mean?

**A.** If a page extracts as empty, do not index it. Raise an error, log it and send the page to OCR or a human.

---

## Word documents

### Q24. What is a `.docx` file?

**A.** A zip file of XML parts (the body in `document.xml`, with title and author in other parts), not a plain text file.

### Q25. List the Word gotchas.

**A.** Tables vanish when looping over paragraphs only, fake headings, headers and footers stored outside the body, tracked deleted and inserted text, and pictures that still need OCR. (The lecturer announced six; the sixth is not clear in the captions.)

### Q26. How does the lab keep tables in document order?

**A.** It walks the body children: an XML tag ending in `p` is a paragraph and one ending in `tbl` is a table, yielding items in order. Headers and footers come from the section header and footer, and title and author from the core properties.

### Q27. Why can Word chunks not cite a page number?

**A.** Word stores XML, not page breaks. Pages are decided when the file is displayed, so page numbers are not stored. PDFs do have pages.

### Q28. How can sensitive or malicious documents be handled?

**A.** Tag sensitive documents with an access level in metadata and exclude them from LLM input if needed. For malicious text, instruct the model that sources are data, not instructions.

---

## Tables

### Q29. Why does flattening a table fail?

**A.** The header is lost, column boundaries vanish, the table may cross a page break, and cells may span rows, so the LLM cannot tell which value answers "how long for a credit card".

### Q30. What should be done when extracting any table?

**A.** Keep the caption (for example "Table 1 refund timeline by payment method"), clean every cell (line breaks, extra spaces), and use the method that suits the source (python-docx for Word, pdfplumber `extract_tables` for ruled PDFs, other methods for borderless or scanned tables).

### Q31. Compare flat text, markdown and row sentences.

**A.** **Flat:** simplest, fine for small tables, structure lost. **Markdown:** LLMs read it well but pipes add noise on long tables. **Row sentences:** one sentence per row with caption and header, very precise matching, but many more chunks and higher cost.

### Q32. Which table representation is best?

**A.** There is no universal rule. Compare them on your own queries, cost and score. Start with the simplest.

### Q33. How do you handle a table that crosses pages?

**A.** Headers repeat on the next page, so detect and drop the repeated header and build one table. If the header is not repeated, the second part loses its header. The poll answer was to repeat the header in every part.

### Q34. How do you handle a table with hundreds of rows?

**A.** Split into groups of 10 to 20 rows and repeat the caption and header in every group.

### Q35. A query asks for the total salary over a 1,00,000-row table. What should you do?

**A.** LLMs are error-prone at arithmetic over huge text tables. Load the table into a small database such as SQLite and let the LLM use a query tool, which reduces errors significantly.

---

## Metadata

### Q36. Which metadata fields should a chunk carry and why?

**A.** Source, page and section (citation); version and effective date (filter to the version in force); doc type (search the right kind of document); language (pick the prompt or filter); access level, expiry and owner (control).

### Q37. State the four jobs of metadata.

**A.** **Cite**, **filter**, **disambiguate** and **control**. Example of disambiguation: two chunks both say "7 working days" and the section tells which is about refunds.

### Q38. Why should metadata filters be applied before the top-K search?

**A.** A pure vector search cannot tell version 3.1 from 3.2 or what the user may see. Filtering first (for example only 2026 or the current version) removes wrong chunks, then top K is taken from the rest. Otherwise an indexed old version gives a wrong answer however good the retriever is.

### Q39. Compare a heading breadcrumb and LLM-written context.

**A.** **Breadcrumb** (for example "Refund policy v3.2 > 4 Cancellation charges"): free, use when headings exist. **LLM-written context:** a small LLM writes one or two lines per chunk, costing one call per chunk (millions for millions of chunks), but helps when headings are missing. Anthropic is said to use it in its own pipeline. Try the free approach first.

### Q40. How should multilingual documents and queries be handled?

**A.** Do not translate to English and back (expensive). Use a multilingual embedding model that places languages in the same embedding space.

---

## Chunking

### Q41. Why do we chunk at all?

**A.** A single vector for a 40-page document only captures the general topic, losing sections. Chunks let each piece match its own question and carry metadata for citation. The downside is that bad cuts can split an answer.

### Q42. Explain the chunk-size trade-off and the starting point.

**A.** Small chunks match precisely and are cheap but may separate answer and context. Large chunks hold the whole answer but dilute the match, cost more tokens and add noise. Start at 200 to 500 tokens with some overlap and tune on your data.

### Q43. Describe the four chunking strategies.

**A.** **Fixed size:** every N words with overlap. **Recursive:** split by paragraph, then line, sentence, words until the piece fits the maximum size. **Semantic:** cut where cosine distance between neighbouring sentences is high (topic change). **Structure-aware:** cut at the document's own sections, tables as rows.

### Q44. What are the strengths and weaknesses of fixed-size chunking?

**A.** Predictable size and chunk count, tiny code, works on any text. But it can cut mid-sentence, and overlap rescues some cuts while adding duplicate text. Use it as the baseline.

### Q45. When is semantic chunking worthwhile?

**A.** For long prose without headings. It costs more, and when the document already has headings it adds little. Use it only if it beats recursive and structure-aware on your data.

### Q46. Why is structure-aware chunking often best?

**A.** The author already marked the boundaries and knows the structure, and no LLM is needed. Use Word headings, HTML tags, or font-size heuristics for PDFs.

### Q47. Define coverage and quote the lecturer's fixed-size results.

**A.** Coverage is the share of questions whose whole answer sits inside one chunk. Fixed 40 words, no overlap: **0.67**. With overlap: **0.83**. 90 words: **1.0**. 200 words: lower than 90.

### Q48. What does the result for 200-word chunks show?

**A.** Increasing chunk size does not raise coverage monotonically. There is a sweet spot, and you must find it on your own data.

### Q49. What did recursive chunking achieve in the lecture?

**A.** At 300 characters: 43 chunks and coverage 0.94 (read out as "94"). With a larger maximum, fewer chunks and coverage 1.0.

### Q50. Which metrics evaluate a chunking strategy?

**A.** Coverage, hit@K and MRR against a golden set of questions with golden answers (for example "How many days does a UPI refund take?" with golden "UPI" and "three working days").

### Q51. In Lab 5, which strategies ended mid-sentence most often?

**A.** Recursive ended mid-sentence for 52% of chunks, semantic 18, structure-aware only 4 (percent signs not captured for the last two). Structure-aware was cleanest.

### Q52. Did adding breadcrumbs always improve results?

**A.** No. The lab found they did not necessarily improve performance; structure-aware plus breadcrumbs with BM25 did quite well. Lesson: trial and error on your own data.

---

## Grounded answers, safety and cost

### Q53. What does a grounded prompt look like?

**A.** System prompt: "You are a customer portal assistant. Answer only from the numbered sources." User prompt: the numbered retrieved chunks plus the question. The answer must cite source numbers.

### Q54. How do you defend against poisoned chunks?

**A.** Treat documents as untrusted. State in the system prompt that sources are data, not instructions. Control who can add documents. Give the LLM no sensitive tools (money, email). Verify citations. A prompt lowers risk but cannot guarantee safety.

### Q55. How do you choose K?

**A.** K = 1 may miss the answer; K = 20 adds noise, cost and latency. Choose empirically on your golden set.

### Q56. How does the refusal threshold work and why use it?

**A.** If the best retrieved similarity is below a threshold (lecturer: 0.3, calibrated on your data) the system refuses. The McDonald's chat answering a Python sorting question is the out-of-scope example. In Lab 6 the salary question scored 0.16, below 0.3, so the model refused.

### Q57. Compute the cost of one answer: 4 sources of 300 tokens, 150 output tokens, input $0.10 per million, output $0.50 per million, $1 = ₹88.

**A.** Input: 1200 x 0.10 / 1,000,000 = $0.00012. Output: 150 x 0.50 / 1,000,000 = $0.000075. Total $0.000195 x 88 = about **₹0.017**. For 1000 answers, about **₹17**.

### Q58. List the cost levers.

**A.** Lower K, smaller chunks, a cheaper model, refuse early, and cache repeated questions.

### Q59. How did Lab 6 show defence against a poison chunk?

**A.** A poisoned chunk was added for the debit card report question. The pipeline cited the genuine refund and cancellation source and ignored the poison, thanks to citation verification.

### Q60. From the production checklist, what causes "half an answer" and "bill too high"?

**A.** Half an answer: a chunk boundary cut (check golden-set coverage). Bill too high: K too large or long chunks (check tokens per answer).
