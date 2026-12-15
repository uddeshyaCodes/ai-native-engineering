# Practice Paper: Proctored Exam 1

Exam date: 19 Dec. 25 multiple-choice questions, 2 marks each, 50 marks total. No negative marking.

Source: `files/Practice Paper - Proctored Exam 1.xlsx`

---

## Q1
Output tokens usually cost about how much compared with input tokens?

- A. The same as input.
- B. 2x input.
- C. 5x input.
- D. 10x input.

**Answer: C**. Mentioned in slides.

## Q2
Why is `pipeline()` preferred over `pipe()` in Node.js streams?

- A. It uses less CPU.
- B. It uses less RAM.
- C. It loads the whole file into memory first.
- D. It forwards errors and destroys all streams on error.

**Answer: D**. `pipeline()` exits gracefully on error.

## Q3
In TypeScript, which type is used for exhaustiveness checking, so that a forgotten union case causes a compile error?

- A. never
- B. any
- C. unknown
- D. void

**Answer: A**. `never` is a type that is not possible, so the compiler catches the unhandled case.

## Q4
For normal-size text, what is the minimum colour contrast ratio that WCAG 2.1 AA requires?

- A. 2:1
- B. 3:1
- C. 4.5:1
- D. 10:1

**Answer: C**. WCAG criterion 1.4.3 asks for 4.5:1 for normal text. The 3:1 ratio applies only to large text, so it is the tempting wrong answer.

## Q5
In a database, what does an index do for a query such as "show all foster stays for Puppy #42"?

- A. It lets the database jump straight to the matching rows instead of checking every row
- B. It stops the same value from being stored twice
- C. It encrypts the column
- D. It deletes old rows automatically

**Answer: A**. An index works like the index at the back of a textbook. Stopping duplicates is what `@unique` does, not an index.

## Q6
Which Content-Type header tells the browser to treat a response as a Server-Sent Events (SSE) stream?

- A. application/json
- B. text/event-stream
- C. text/html
- D. multipart/form-data

**Answer: B**. `text/event-stream` tells the browser to treat the response as SSE, so `EventSource` can read it chunk by chunk.

## Q7
What does a "confirmation gate" do in a human-in-the-loop (HITL) chat UI?

- A. It shows the model's proposed action and waits; nothing runs until a person clicks Confirm
- B. It makes the model's replies stream faster
- C. It automatically retries any failed tool call
- D. It hides tool calls from the user

**Answer: A**. It turns HITL into actual UI: the person, not the model, has the final say before a destructive action such as cancelling an order runs.

## Q8
In Arrange-Act-Assert, what happens in the "Act" step of a React Testing Library test?

- A. You render the component
- B. You simulate the user action, such as clicking a button
- C. You check the result on screen
- D. You deploy the app

**Answer: B**. Arrange sets things up (render), Act does what the user does (for example clicking Stop), Assert checks the outcome.

## Q9
What is a "trust boundary" in an AI-native app?

- A. The line where you stop assuming data or intent is safe, so everything outside it must be checked before it is acted on
- B. The firewall around the database server
- C. The maximum number of tokens a model may return
- D. The line between frontend and backend files

**Answer: A**. Anything outside the line, such as user input or a model's tool-call arguments, must be validated (for example with Zod) before it is acted on.

## Q10
Why is ASGI (like FastAPI) a better fit than WSGI for an AI backend that waits on LLM APIs and streams text?

- A. WSGI caps JSON responses at 1 MB, while ASGI shrinks them.
- B. WSGI compiles Python types at startup, which breaks token streaming.
- C. ASGI supports async/await concurrency and long-lived streams, while WSGI handles one sync response per request.
- D. ASGI removes network lag by running the LLM inside the web server.

**Answer: C**. WSGI handles one synchronous request-response at a time and cannot keep streams open. ASGI supports async/await, so one process can juggle many slow API waits concurrently, along with streaming and WebSockets.

## Q11
You use JSON mode (`json_object`) to fill a UI progress bar. Why can it still break, and what does strict schema mode still miss?

- A. JSON mode checks syntax only, not your keys; strict schema mode guarantees shape, not truth.
- B. JSON mode returns Markdown text; strict schema mode guarantees both correct keys and true values.
- C. JSON mode allows only one string field; strict schema mode makes streaming partial JSON safe.
- D. JSON mode removes `max_tokens` limits; strict schema mode cuts input token bills automatically.

**Answer: A**. `json_object` only guarantees valid JSON syntax, not your specific field names or types. Strict `json_schema` mode enforces the schema structure during sampling, though neither guarantees factual accuracy, so still validate outputs with Pydantic.

## Q12
A company's support portal has a knowledge base of Hindi and English articles. Customers often search with exact product codes such as "GST-R3B" or "SKU-40921". They also ask questions in everyday language, such as "how do I fix a late return filing". Which retrieval setup is the best fit?

- A. BM25 keyword search only, because it matches product codes exactly
- B. Dense semantic search only, with an English-only embedding model
- C. Hybrid search: BM25 plus a multilingual embedding model, with the results fused and then reranked
- D. Dense semantic search only, with the largest embedding dimension available, so that it captures both codes and meaning

**Answer: C**. BM25 is strong at exact matches for rare tokens like product codes but misses paraphrased questions. Semantic search handles paraphrases but often misses exact codes, because rare tokens like "SKU-40921" do not embed well. Hybrid search gets both, and a reranker improves the order of the final list. The model must be multilingual (for example Cohere Multilingual) because the articles are in Hindi and English. B fails on Hindi. D is wrong because a bigger embedding dimension does not fix weak exact matching and raises storage and latency cost.

## Q13
A hiring bot told to "be encouraging" gives unqualified candidates a `strong_match` and score of 85. What caused this, and how do you fix it?

- A. Low temperature caused repetition; raise temperature and delete score rules from the prompt.
- B. JSON schema rounded scores upward; move output rules out of Pydantic into text.
- C. Missing examples broke math; paste real applicant resumes into the prompt and test once.
- D. Vague rules triggered sycophancy; write strict rules, add a `@model_validator` check, and run repeat evals.

**Answer: D**. Instructions like "be encouraging" trigger sycophancy (pleasing the user instead of being accurate). Replace vague prompts with testable rules and an "unsure" escape hatch, enforce score-verdict consistency with `@model_validator`, and rerun trap evals because outputs vary.

## Q14
In a callback / webhook workflow, what role does the `callback_url` play?

- A. It acts as the entry point where the client submits initial job parameters
- B. It serves as the destination endpoint where the server delivers the outcome once the background task completes
- C. It replaces the need for any task identifier or status tracking
- D. It forces the user's browser to refresh automatically without any interaction

**Answer: B**. The client submits a job along with a `callback_url` so the server can push the result back once background processing finishes, removing the need to poll for status.

## Q15
What is the conceptual purpose of testing a prompt version in Langfuse's Playground before promoting it to production?

- A. It lets you interactively supply variable values, try models, and inspect outputs in a sandbox so you can spot issues, like overly verbose or poorly structured answers, before affecting live users
- B. It permanently locks a prompt version so it can never be edited again
- C. It automatically replaces the test dataset with synthetic edge cases
- D. It bypasses the need for any model or input variables when running a prompt

**Answer: A**. The Playground lets you test a prompt version with specific inputs and see how a model responds before deciding whether to iterate or promote it.

## Q16
The portal team indexed 50,000 chunks with `text-embedding-3-small`, using `dimensions=1024`, in a pgvector column of type `vector(1024)`. They later switch to Cohere `embed-multilingual-v3.0`, which also gives 1024 dimensions. To save cost, they embed only new documents with Cohere and add them to the same column and HNSW index. There are no errors, but search quality drops sharply. Why?

- A. Each model has its own vector space, so distances between OpenAI vectors and Cohere vectors are meaningless, even though the dimensions match
- B. A pgvector HNSW index must be rebuilt by hand after every insert, or new rows are never returned
- C. Cohere's multilingual model cannot embed English text, so the new English documents get empty vectors
- D. A `vector(1024)` column can hold vectors from only one model, so pgvector silently truncates the Cohere vectors

**Answer: A**. Each embedding model learns its own coordinate system for meaning. Same-length vectors from different models are not comparable, so a cosine score between an OpenAI query vector and a Cohere document vector has no meaning. The column accepts both because the dimensions match, so nothing fails loudly, but rankings become close to random. This is the "never mix" rule from the migration slide.

Correct plan:
1. Tag every row with the model name, version and dimensions.
2. Re-embed the whole corpus with the new model into a new column, in the background, while the old column keeps serving.
3. Run the golden set on both columns.
4. Switch with a feature flag.

Why the others are wrong: B, HNSW indexes in pgvector update on insert. C, the multilingual model handles English well. D, pgvector stores any vector of the declared length and does not track which model produced it, which is why the team must tag every row themselves.

## Q17
A search bot uses hybrid search and reranking on PDFs, yet it never finds a scanned page. Why can't reranking fix this?

- A. Rerankers ignore scanned page layouts when scoring text
- B. Later steps cannot recover text that extraction missed.
- C. Hybrid search only reads the first page of each PDF.
- D. Grounded prompts block answers from PDF appendices.

**Answer: B**. Errors multiply across a pipeline. A scanned PDF is an image with zero extracted text, so later search and reranking stages have nothing to read. Check character counts per page first and send empty pages to OCR.

## Q18
A finance bot flattens a 300-row table into plain text and asks an LLM to add values. Why does this fail?

- A. Column headers get lost and LLMs add large tables poorly.
- B. Embedding models delete numbers when rows have spaces.
- C. Flat text causes the API to drop currency symbols.
- D. Vector stores refuse to index more than 100 rows.

**Answer: A**. Flattening breaks the link between numbers and column headers, and LLMs often miscalculate across hundreds of rows. Keep headers with small row groups for lookups, and query a database tool for exact sums.

## Q19
Why should internal fields like file paths be hidden from the embedder, while version and page stay visible to the LLM?

- A. Embedders reject text containing slashes or numbers in metadata.
- B. File paths are too long to fit inside a vector database.
- C. Hidden fields prevent the framework from calling paid models by mistake.
- D. Internal IDs add noise to search vectors, while version and page help the LLM cite sources.

**Answer: D**. Search vectors need clean meaning plus a section breadcrumb, without noisy paths or IDs. The LLM prompt needs version, section and page so it can print verifiable citations.

## Q20
A vector store returns squared L2 distance `d`, but your code treats it as cosine distance and computes `1 - d`. What goes wrong?

- A. Good matches look weak and borderline matches turn negative, breaking refusal cutoffs.
- B. Exact vector matches crash the program with a division-by-zero error.
- C. Metadata filters stop running before the similarity search happens.
- D. Identical documents get stored twice on every upload.

**Answer: A**. For unit vectors under squared L2 distance, true cosine similarity is `1 - d/2`, not `1 - d`. Using `1 - d` understates strong matches and pushes borderline matches negative, causing false refusals.

## Q21
A RAG system retrieves 5 chunks, ranked 1 (most relevant) to 5 (least relevant), and places them in the prompt. Based on the "lost in the middle" finding, which order is best?

- A. 1, 2, 3, 4, 5
- B. 5, 4, 3, 2, 1
- C. 3, 1, 5, 2, 4
- D. 1, 3, 5, 4, 2

**Answer: D**. The two most relevant chunks (1 and 2) sit at the edges, where accuracy is highest, and the least relevant chunk (5) sits in the middle, where information is most likely to be missed.

## Q22
The owner creates the following table:

```sql
CREATE EXTENSION vector;
CREATE TABLE documents (
  id int,
  tenant_id text,
  embedding vector(3)
);
INSERT INTO documents VALUES
  (1, 'User_1', '[0,0,1]'),
  (2, 'User_2', '[1,1,1]'),
  (3, 'User_1', '[1,1,0]'),
  (4, 'User_3', '[1,1,0.9]'),
  (5, 'User_1', '[5,5,5]');
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;
CREATE POLICY tenant_isolation ON documents
  USING (tenant_id = current_setting('app.tenant_id'));
GRANT SELECT ON documents TO app_user;

BEGIN;
SET LOCAL app.tenant_id = 'User_1';
SELECT id, tenant_id
FROM documents
ORDER BY embedding <-> '[1,1,1]'
LIMIT 2;
COMMIT;
```

Note: `<->` is the L2 (Euclidean) distance operator, and `app_user` (not the owner or a superuser) runs the query, which has no `WHERE tenant_id = ...` clause. What does the query return?

- A. (2, User_2) and (4, User_3)
- B. (3, User_1) and (1, User_1), in this order
- C. (1, User_1) and (3, User_1), in this order
- D. 0 rows, as there is no WHERE clause and the access policy cannot apply

**Answer: B**. RLS applies because `app_user` is neither the table owner nor a superuser, so the policy silently restricts the query to `tenant_id = 'User_1'` and only rows 1, 3 and 5 are visible. L2 distances from [1,1,1]: row 3 = 1.00, row 1 ≈ 1.41, row 5 ≈ 6.93. The two nearest are (3, User_1) then (1, User_1). A ignores RLS, C has the order reversed, and D is wrong because RLS filters rows without any WHERE clause.

## Q23
After a release, Tamil users complain that answers arrive in English. What should you do first?

- A. Switch to a bigger LLM
- B. Filter traces by ta-IN and release, check `language_match` and which prompt version ran
- C. Turn off translation for all users
- D. Add more Tamil documents to the index

**Answer: B**. Diagnose before changing anything. The traces show which of three things went wrong: the new prompt version lost its language instruction, language ID mislabelled the queries, or the model ignored the instruction. Once you know which, fix it, run the experiment, and move the production label.

## Q24
Langfuse has no built-in prices for Sarvam models. On Monday your team adds a model price for `sarvam-105b` in Langfuse, using the regex `(?i)^sarvam-105b$`. On Tuesday the cost dashboard shows a correct cost for every generation since Monday, but last week's `sarvam-105b` generations still show a cost of zero. What explains this?

- A. Langfuse calculates cost when a trace is ingested, so the new price applies only to traces that arrive after it was added
- B. Langfuse stores model prices in rupees and needs an exchange rate before it can price older traces
- C. The regex doesn't match the model name, so `sarvam-105b` generations can't be priced
- D. Reasoning tokens weren't sent explicitly, so Langfuse counted only the visible output and priced it at zero

**Answer: A**. Cost is worked out at ingestion, so a price added on Monday applies only to traces arriving from then on. Last week's traces keep the zero cost they were recorded with.

Why the others are wrong: B, prices are stored in US dollars and you convert to rupees yourself afterwards. C, a non-matching regex would leave the new generations at zero too, but they are priced correctly. D, missing reasoning tokens would make cost too low, not zero, and would affect new generations too.

## Q25
In Lab 1, a BM25 index is built over 8 support FAQs. A user asks "how do I get my money back". The system takes the argmax of the BM25 scores and returns "Reset your password from the login page" as the answer. Every BM25 score for this query is 0.00. What safeguard do the slides recommend so that this does not happen in production?

- A. Raise `k1` so that each matching word adds more to the score
- B. Lower `b` so that short FAQs are not penalised for their length
- C. Lowercase the query before tokenising, to match the lowercased FAQs
- D. Set a minimum score threshold, and return "no relevant result" when every score is below it

**Answer: D**. None of the query words appear in any FAQ, so all eight scores are 0. argmax still has to return an index, so it returns the first document (index 0), the password FAQ, giving a confident but wrong answer. The slides say to always set a minimum score threshold (the "Threshold: drop weak results" step in the recap pipeline). A is wrong because `k1` controls saturation and cannot lift zero scores. B is wrong because `b` adjusts for document length and cannot create a match. C is wrong because the Lab 1 tokeniser already lowercases both FAQs and query. A threshold stops the wrong answer but does not find the right one. The real fix for "money back" versus "refund" is semantic or hybrid search, as Lab 2 shows.

---

## Answer key

| Q | Ans | Q | Ans | Q | Ans | Q | Ans | Q | Ans |
|---|-----|---|-----|---|-----|---|-----|---|-----|
| 1 | C | 6 | B | 11 | A | 16 | A | 21 | D |
| 2 | D | 7 | A | 12 | C | 17 | B | 22 | B |
| 3 | A | 8 | B | 13 | D | 18 | A | 23 | B |
| 4 | C | 9 | A | 14 | B | 19 | D | 24 | A |
| 5 | A | 10 | C | 15 | A | 20 | A | 25 | D |
