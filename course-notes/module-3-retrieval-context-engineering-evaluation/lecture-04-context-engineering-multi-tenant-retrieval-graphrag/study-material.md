# Lecture 04: Context Engineering, Multi-Tenant Retrieval and GraphRAG

**Course:** AI-Enabled Software Engineering · **Module 3:** Retrieval, Context Engineering and Evaluation
**Instructor:** Not named in this transcript (addressed as "Professor"). A host (captions: Rozalini / Rosalini) manages questions and the break. No TA-led labs; this is a slide lecture with SQL and Python snippets shown on slides.
**Running examples:** Three hospitals (A, B, C) sharing one patients/documents table (multi-tenancy); a citizen pension grievance (CPGRAMS-style portal) for context engineering; "Who approved the budget of the project that caused INC 4471?" for iterative retrieval and GraphRAG.
**Labs or workshop path:** None run live. Code was shown on slides; the professor promised to share code and assignments by e-mail afterwards (PostgreSQL snippets and Python snippets).
**Previous lecture:** Lecture 03 covered framework RAG (LlamaIndex), ports and adapters and vector stores. **This lecture:** three separate topics: multi-tenant retrieval, context engineering, GraphRAG (plus RAG vs long context at the end).

> **Transcript note:** The captions are auto-generated. Read "Rollable / row level / Real S / RLS / Rs" as **RLS (row-level security)**, "Postgre SQL / Postgres SQL" as **PostgreSQL**, "PG vector" as **pgvector**, "drag / rack" as **RAG**, "height / hide" as **HyDE**, "IR short" as **IRCoT** (likely), "cipher" as **Cypher**, "Llama index" as **LlamaIndex**, "Inc 4471" as **INC 4471**, "CP gram" as **CPGRAMS** (a government grievance portal; the captions also say "Ministry of Public Affairs", which is probably a mis-hearing - unclear), "TACL 2024" as the **TACL** paper on long contexts. Garbled items are flagged where they occur: the extractive-compression example, the long-context cost numbers, and the approver name (captions give both "Armita" and "R Mehta").

---

## Learning outcomes (exam-ready)

By the end of this session you should be able to:

- Define multi-tenancy and list the benefits and risks of a shared RAG system.
- Compare the three multi-tenant architectures (shared everything, shared application with isolated data store, dedicated infrastructure) by isolation, cost and complexity.
- Explain row-level security (RLS), its three entities (applied models, policy condition, session properties) and how PostgreSQL enforces it (roles, GRANT, ENABLE ROW LEVEL SECURITY, CREATE POLICY, default deny).
- Explain what pgvector adds to PostgreSQL and read the three-value embedding example and the `ORDER BY distance LIMIT` query.
- Define permission-aware filtering, its five types and three layers, and why the layers are combined.
- Define context engineering, list its five steps, and contrast it with prompt engineering.
- Explain query transformation, HyDE, iterative retrieval, static vs dynamic decomposition and agentic RAG.
- Compare hard and soft compression, the four compression levels, and extractive vs abstractive vs token-level compression; compute a compression ratio.
- Explain GraphRAG: why vector RAG falls short, nodes/edges/properties, three approaches, indexing steps, local vs global search.
- Compare RAG and long context, including the cost formula.

---

## Session map

| Block | Topic | Demo or code |
|-------|-------|--------------|
| **Part 1 (about 55 min)** | Multi-tenant retrieval: architectures, RLS, PostgreSQL policies, pgvector, permission-aware filtering | SQL snippets; Q&A at about 1h32 |
| **Part 2** | Context engineering vs prompt engineering; CPGRAMS example | Pension grievance example |
| **Break** | 5 minutes | |
| **Part 3** | Query transformation, HyDE, iterative retrieval, decomposition, agentic RAG, compression (hard, soft, extractive, abstractive, token-level), pipeline summary | Python snippets (skipped partly for time) |
| **Part 4** | GraphRAG: knowledge graph, three approaches, indexing, local vs global search | INC 4471 graph |
| **Part 5** | RAG vs long context, cost formula | Slides |
| **Wrap-up** | Summary; promise of code, assignments and revised slides | |

---

## Part 1: Multi-tenant retrieval

### 1.1 What multi-tenancy is

One application serves multiple independent users or organisations (tenants), each keeping a **logical separation** of its data. The lecturer's example: several hospitals collaborating on research on a disease; they share one application but must not see each other's patient records.

Real-world cases named: SaaS platforms serving many companies; healthcare systems managing records for many hospitals; enterprise RAG serving different departments.

### 1.2 RAG recap (as given)

External knowledge base -> embedding model -> numerical vectors in a vector database. A user query is embedded, similarity search (for example cosine) is run against stored vectors, the retrieved chunks go to the LLM with a prompt, and the LLM generates the answer.

### 1.3 Benefits and risk of a shared RAG system

| Benefit | Meaning |
|---------|---------|
| Resource sharing | Tenants use the same application and back-end infrastructure |
| Cost efficiency | No separate RAG infrastructure per organisation |
| Scalability | New tenants added without building a new system |
| Central management | Embedding generation and retrieval managed on one platform |

**Risk:** information leakage. Example: Hospital A asks "What treatment was prescribed to a patient with diabetes?". All three hospitals' documents sit in one vector database, so retrieval may return highly relevant documents that Hospital A is **not authorised** to see. **Semantic relevance does not mean authorisation.**

### 1.4 Three architectural models

| | Shared everything | Shared application, isolated data store | Dedicated infrastructure |
|---|---|---|---|
| What is shared | Application, single vector database, LLM | Application logic, orchestration, possibly the generator LLM | Nothing per tenant; a central **management plane** coordinates |
| Data layout | One vector database; tenant ID tagged on every request | Dedicated vector database index and schema per tenant | Each tenant has its own retriever, generator and vector database (own RAG stack) |
| Data flow | Retrieval filters documents by tenant ID | Tenant ID routes the query to that tenant's vector database | Query goes through the tenant's own stack |
| Advantages | Cost-effective, efficient resource use | Better data isolation, shared application | Strong data and performance isolation; tenant-specific configuration (for example priority data, time windows) |
| Limitations | Security violations possible; needs strict access control; leakage risk; a tenant may add noise (intentionally or not) | Higher storage cost; more management complexity (multiple databases and indexes) | High infrastructure cost and maintenance overhead |

The choice is a **trade-off** between resource sharing, data isolation and the investment in operational cost and complexity the organisation will accept.

---

## Part 2: Row-level security (RLS)

### 2.1 Idea

RLS controls which **individual rows** a user can read or modify, instead of granting access to a whole table. Predefined policies restrict rows based on conditions drawn from the user's credentials or session variables: **tenant ID, user identity, organisation, access permissions**.

**Key property:** the same query returns different rows for different users. A user from another role sees no rows (the lecturer said "null values") for data they may not see.

### 2.2 Three entities of an RLS policy

| Entity | Meaning | Example |
|--------|---------|---------|
| **Applied models** | The tables or models the policy is enforced on; one policy can cover several | One policy over a patients table holding records of hospitals A, B and C |
| **Policy condition** | Condition evaluated against session properties to filter rows | If the user's hospital ID is A, allow only hospital A's patient records |
| **Session properties** | The user's context values: user ID, tenant ID, organisation, region, roles, sometimes time | A hospital A staff member who logs in has hospital ID = A in the session; logging in from outside may leave it unset |

The policy condition is a function of these context values.

### 2.3 RLS in PostgreSQL

Two types of access control exist: **table-level privilege** (SELECT, INSERT, UPDATE, DELETE on a table) and **row-level security** (which records within the table).

**Steps shown:**

| Step | What | Detail from the lecture |
|------|------|-------------------------|
| 1 | Create a shared table | Columns: hospital ID, patient name, disease. Three hospitals use the same software; all records in one table |
| 2 | Create roles | Hospital A/B/C roles, plus for example hospital A staff, doctor, admin. Members inherit permissions from the role |
| 3 | `GRANT` privileges | Staff: SELECT on patients (read only). Doctors: SELECT, INSERT, UPDATE. Admin: also DELETE |
| 4 | Enable RLS | `ALTER TABLE ... ENABLE ROW LEVEL SECURITY` |
| 5 | Create policies | `CREATE POLICY ... FOR SELECT USING (...)` |

**Behaviour once RLS is enabled:**

- PostgreSQL checks applicable policies for normal row access; the user must satisfy a policy.
- If no applicable policy permits access, **default deny** applies.
- The table owner normally bypasses RLS unless RLS is forced.

**Demo results (lecturer's examples):**

| Action | Result | Why |
|--------|--------|-----|
| Hospital A staff runs `SELECT * FROM patients` | Only hospital A rows (table holds A, B and C) | Policy filters rows |
| Staff runs `UPDATE patients SET disease='asthma' WHERE id=1` | **Permission denied** | Staff have read-only privilege |
| Hospital A doctor inserts a row for hospital B (`7, B, Anita, diabetes`) | **Error** | Doctor has INSERT, but the RLS check blocks a hospital B record from a hospital A doctor |
| Doctor runs `DELETE FROM patients WHERE id=1` | **Permission denied** | Only admin roles may delete |

### 2.4 Tenant-specific SELECT policy

Table-level privileges alone can leave a hospital A doctor with SELECT able to see records of hospitals A, B and C. A tenant-specific policy fixes this:

```sql
CREATE POLICY tenant_select_policy ON patients FOR SELECT
USING (
  (hospital_id = 'A' AND pg_has_role(current_user, 'hospital_a', 'member'))
  OR (hospital_id = 'B' AND ...)  -- and C, same pattern
);
```

(The lecturer described three arguments to `pg_has_role`: the check that the **current logged-in user is a member of the tenant's role**. The exact slide syntax is garbled in the captions; the form above is a reconstruction of what was described.)

Result: a hospital A staff member running `SELECT * FROM patients ORDER BY id` sees only hospital A rows. RLS can be disabled again, and `pg_tables` can be queried to check whether row security is on.

### 2.5 Why RLS matters for applications

- The application **does not need to add** `WHERE tenant_id = 'hospital_A'` to every query; PostgreSQL applies the policy automatically.
- RLS moves tenant-level row filtering **from individual application queries into database-enforced security policies**.
- **Worked example (orders):** the application's session tenant is ABC. `SELECT * FROM orders` returns only the one row belonging to tenant ABC even though the `WHERE` clause is missing. `SELECT * FROM orders WHERE id = 999` returns **0 rows** because row 999 belongs to tenant XYZ.

---

## Part 3: pgvector

**pgvector** is an open-source PostgreSQL extension to store, query and index high-dimensional vector embeddings inside the relational database.

**Why it is needed:** RLS filters by explicit conditions (IDs, names, categories). A query such as "find documents related to diabetes treatment and blood sugar management" needs semantic matching. Example documents: "Diabetes treatment guidelines", "Managing glucose level in patients", "Blood sugar monitoring procedures". Embeddings plus similarity search find the right rows.

**How it works:** text -> embedding model (a machine-learning model) -> numerical vector stored with a `vector` data type -> the query is embedded -> compared with stored embeddings -> the most similar vectors are returned.

**Lecturer's example (3-dimensional for illustration):**

| content | embedding |
|---------|-----------|
| diabetes treatment | (0.12, 0.25, 0.38) |
| blood sugar management | (0.14, 0.27, 0.35) |
| weather forecasting | (0.82, 0.15, 0.67) |

Table columns: `id` (serial primary key), `content` (text), `embedding` (vector of size 3). Tenant ID can be filled automatically from session variables unless inserted explicitly.

**Query shape:** select content and embedding, compute a distance to the query vector, `ORDER BY distance`, `LIMIT 2`. Lower distance is returned first; at most 2 rows are shown. (The captions garble the operator as "quotient unitary search"; in pgvector the cosine distance operator is `<=>`. This is standard background, not what was said.)

**Future trends named:** integration of semantic and vector approaches; multimodal search (text, image, audio); privacy concerns (a query embedding can reveal information); scalability; continuous learning.

### 3.1 Questions answered during the session

| Question | Answer given |
|----------|--------------|
| How is similarity computed? | Cosine similarity has a mathematical formula (outside the scope); it measures how close stored vectors are to the query vector; results are sorted by the distance value |
| Do we need one database user per application user (for example 2K + 3K users)? | No. Create **user groups/roles** (doctor, staff, admin, or by department) and assign rights to the groups. Mapping users to groups is database administration, not RLS |
| How is RLS enabled when using LlamaIndex with tenant ID in metadata? | Not covered in the lecture. General answer: RLS applies to any data imported into PostgreSQL; the specific commands were not given |
| If the closest pgvector match belongs to another tenant, how do we test it is hidden? | Use a **controlled nearest-neighbour retrieval experiment**. RLS guarantees unauthorised rows are not returned; the answer also noted pgvector may apply RLS filtering **after** scanning approximate indexes |

---

## Part 4: Permission-aware filtering

Two questions decide a result: **is the document relevant to the query?** and **does the user have permission?** Results are the **intersection** of relevant and authorised documents.

**Metadata for access control** (lecturer's six fields): document ID, tenant ID (hospital A), owner user ID (doctor 1), allowed users (doctor 2, ...), department (cardiology, ...), access label (restricted).

### 4.1 Five types

| Type | Example |
|------|---------|
| Tenant-based | Hospital A accesses hospital A documents |
| User-based | Doctor 1 accesses documents owned by doctor 1 |
| Role-based | Hospital admin accesses all hospital documents |
| Department-based | A cardiology doctor accesses cardiology documents, even if owned by another doctor |
| Attribute-based | Depends on tenant, role, department and **document sensitivity** (secret, top secret, critical, unclassified), compared with the user's clearance level |

### 4.2 Three layers

| Layer | How | Lecturer's example |
|-------|-----|--------------------|
| Application-level | Back end adds the access condition to the SQL query | `WHERE tenant_id = 'hospital_A'`, `ORDER BY` cosine distance, `LIMIT 3`. Output: diabetes treatment (exact match, smallest distance), heart disease treatment (larger distance, still related) |
| Metadata-level | Filter by document attributes (tenant, department, access label) | Filter tenant = hospital A and department = cardiology; doctor 1 searching diabetes treatment gets document 101 (diabetes record) and 104 (heart disease report) |
| Database-level | PostgreSQL RLS policy | `CREATE POLICY ... FOR SELECT USING (tenant_id = current_user)`; a hospital A user sees only hospital A rows (cardiology and neurology documents in the example) |

**Recommended in practice:** combine all, with distinct jobs.

| Component | Job |
|-----------|-----|
| Application identity management | Authenticates the user and establishes trusted context |
| Metadata filtering | Narrows the vector search by tenant, department and other attributes |
| RLS | Enforces access permission on rows |
| pgvector | Semantic similarity search (cosine distance) |

---

## Part 5: Context engineering

### 5.1 Definition and purpose

Context engineering is providing an AI system with **all the necessary information and tools in advance** of the task. Objective: the LLM receives **the right information, in the right structure, at the right time**.

Typical inputs: prompt instructions, data, documents, tables, code, chat history, previously retrieved documents.

### 5.2 Five steps

| Step | What it does |
|------|--------------|
| 1. Selection | Identify the information relevant to the task |
| 2. Construction | Combine instructions, retrieved information, memory and other inputs into a context |
| 3. Prioritisation | Sort by relevance and importance |
| 4. Optimisation | Manage the token budget; remove redundancy; compress |
| 5. Delivery | Give the assembled context to the LLM for inference |

### 5.3 Context vs prompt engineering

| | Prompt engineering | Context engineering |
|---|---|---|
| Focus | How you **communicate** with the model | What **information and data the model has access to** while responding |
| Scope | A single instruction | The whole "mental world" needed to handle longer, more complex tasks |
| Context window | System prompt, user message | System prompt, memory files, tools, documents, domain knowledge, user message, message history; loops with tool calls and results |
| Analogy (lecturer) | Teacher asks "What is 2 + 2?" | Teacher gives a maths book, teaches addition, provides a quiet room and a calculator, then asks |
| Poem example | "Generate a poem" | "You are a poet with a casual style. Write a poem about the beauty of nature." |

### 5.4 Worked example: pension grievance

A citizen complains that a pension application has been pending for three months with no payment.

| | Prompt engineering | Context engineering |
|---|---|---|
| Input | "Identify the grievance and suggest possible reasons for the pension delay." | Role ("experienced Grievance Resolution Officer with pension expertise") plus retrieved portal records: similar pension grievances were resolved after **beneficiary verification** |
| Output | Generic: incomplete documentation, pending verification, administrative processing; contact the department | Specific: pending three months; similar grievances resolved through beneficiary verification; contact the pension disbursing authority and request verification of beneficiary details |

Context components listed: instructions, examples and few-shot demos, RAG-retrieved results, conversation history, metadata and tool sets, agent memory and planning state.

---

## Part 6: Query transformation, HyDE and iterative retrieval

### 6.1 Query transformation

A pre-processing step that rewrites the raw query before searching. Example: "What happened to the artist who painted the Mona Lisa?" -> an LLM rewrites it to "Leonardo da Vinci, Mona Lisa artist", a more fruitful search than one on keywords such as "artist" and "Mona Lisa".

### 6.2 HyDE (Hypothetical Document Embeddings)

An LLM generates a **hypothetical answer**, and similarity search is done with that answer instead of the raw query.

| Step | Example (lecturer's) |
|------|----------------------|
| 1. User query | "Can I take my final exam late if I am sick?" |
| 2. LLM drafts a hypothetical document | "Draft a formal university policy passage answering this query" |
| 3. Embed it; retrieve the closest real document | Vector search with K = 1 returns one document: section 4.2, the deferred examination policy |
| 4. Answer strictly from the retrieved document | "Yes. To apply for a deferred exam due to illness, submit a physician's note within three business days." |

K = 1 means at most one top document; K = 2 would return two. All other documents are discarded; the LLM answers using only the top document and the query.

### 6.3 Iterative retrieval

| | Single-shot RAG | Iterative RAG |
|---|---|---|
| Flow | One top-K retrieval, then answer | Retrieve, read, reason, generate a new query, retrieve again, until enough evidence |
| Trade-off | Fewer calls, lower latency | Better coverage and potentially better answers, but **more LLM calls, more retrievals, higher latency** |

**Building blocks (five; the captions say "35"):** query generator, retriever, reader (LLM extracts relevant facts), memory (evidence across rounds), controller (decides whether evidence is enough).

**Question types that need it:**

| Type | Example | Steps |
|------|---------|-------|
| Multi-hop / bridge | "Who approved the budget of the project that caused INC 4471?" | 1) identify the project, 2) find the budget approval |
| Comparison | "Which office has more annual leave, Bangalore or Berlin?" | 1) Bangalore policy, 2) Berlin policy, 3) compare |

Benchmarks and methods named (captions garbled): HotpotQA-style multi-hop benchmarks (unclear), IRCoT (retrieves again at every reasoning step, using the newly generated reasoning sentence as the next query), FLARE, Self-RAG, agentic RAG.

### 6.4 Query decomposition

| | Static | Dynamic |
|---|---|---|
| When sub-queries are made | All beforehand, then retrieval for each and combine | After each retrieval, using what was found |
| Feedback | None | Each step decides what is needed next |
| Best for | Independent sub-questions | Bridge questions |

### 6.5 Agentic RAG

The LLM is given a **search tool** and decides what to search, when, and when to stop. Loop: model may call the search tool -> result returns to the model -> if no more tool calls, that is the final answer; otherwise repeat. A **step limit** applies (example: "step limit reached after six rounds"). Example answer: INC 4471 was caused by the Atlas upgrade (doc 1) and approved by Armita (doc 2) (see GraphRAG note on the name).

**Iterative loop in code:** inputs are the question, **max hops**, search rounds and **K passages per round**; it stops when there is no new evidence or the action is "answer".

**Guidelines:** stopping rules, resource limits; pitfalls: **query drift, retrieval loops, error propagation**; log each query and retrieved document ID for debugging, traceability and auditing.

---

## Part 7: Context compression

### 7.1 Why compress

- The TACL 2024 result cited: LLMs use information at the **beginning and end** of a long context more reliably than information in the **middle**.
- Distracting information (similar-looking but irrelevant passages) can confuse the model and give wrong answers.

### 7.2 Hard vs soft

| | Hard compression | Soft compression |
|---|---|---|
| What | Selects, removes and rewrites parts of the retrieved **text** | Encodes retrieved content into a smaller set of **learned vectors** (the lecturer said "GI, St. token"; unclear) instead of readable text |

**Compression ratio** = original number of tokens / compressed number of tokens.

### 7.3 Four levels

| Level | Method | Risk |
|-------|--------|------|
| Chunk | Re-rank with a cross-encoder, keep the top few chunks; exact wording preserved | May lose important chunks |
| Sentence | Extractive: keep query-relevant sentences | Limited compression |
| Summary | Abstractive: LLM rewrites | Hallucination |
| Token | Drop low-information tokens using a smaller LM | May leave odd or irrelevant text |

### 7.4 Re-ranking tools

- **Bi-encoder:** encodes query and passage **separately** and scores by vector similarity.
- **Cross-encoder:** processes query and passage **together** to produce a relevance score.
- **Two-stage retrieval:** retrieve the top **50**, re-rank, keep the top **5**. (The lecturer said the top 50 are retrieved "using cross encoder"; the cross-encoder is the re-ranking stage, and first-stage retrieval is by hybrid or bi-encoder search. Standard background.)

### 7.5 Comparison of compression types

| | Extractive | Abstractive | Token-level |
|---|---|---|---|
| Output | Original sentences copied word for word; nothing new written | LLM-written short summary note focused on the question; merges facts | Original text with low-information tokens dropped |
| Pipeline | Split into sentences -> score query/sentence similarity -> select top sentences -> reassemble | Summariser LLM rewrites and merges -> short note + question to answering LLM | Tokenise -> drop some tokens, keep others -> give to answering LLM |
| Reported saving | "Up to 75% fewer tokens" (compression ratio 4 by the formula: 100 / 25) | 50 to 75% (ratio 2 to 4 by the formula) | Not given |
| Strengths | Does not hallucinate; fast inference; noise filtering | High compression ratio, coherence, downstream cost savings | Retains key information (not elaborated) |
| Weaknesses | Limited compression, no synthesis, broken context, costly data preparation (needs every candidate sentence run through the target LM for training labels) | Possible **hallucination** or distorted facts; noise sensitivity | Possibly odd text |

**Token example:** "The annual leave policy states that employees are allowed to carry over a maximum of 10 days" -> "annual leave policy: employees carry over maximum 10 days". Tool named: **LLMLingua** (captions: "LLM lingua").

**Extractive code settings shown:** small embedding model, keep = 5 sentences, minimum score 0.3. The slide example question (boxer's title) and answer are garbled in the captions and are not reproduced.

**Two-stage pipeline:** chunk-level re-ranking with a cross-encoder, then sentence-level extraction, giving compressed high-signal context.

### 7.6 Pipeline summary (lecturer's)

Input question -> route (HyDE or keyword) -> retrieve (hybrid, top 20) -> re-rank, keep 5 -> LLM checks "enough?" -> if not, retrieve the next 20 -> compress to **under 1,500 tokens** -> answering LLM writes the answer.

---

## Part 8: GraphRAG

### 8.1 Why vector RAG is not enough

| Limitation | Meaning |
|------------|---------|
| Limited relationship understanding | How entities relate is not captured |
| Multi-hop reasoning | Needs facts from connected documents; the second document may share almost **no keywords** with the query |
| Fragmented information | Relevant facts spread across chunks may not be retrieved together |
| Missing indirect connections | Entities linked through intermediates are overlooked |
| Global sense-making | "What are the main risk themes across all **5,000** incident reports?" No single chunk holds the answer, and top-K returns only a few reports |

### 8.2 Knowledge graph

Three components: **nodes** (entities such as people, projects, incidents), **edges** (relationships) and **properties** (names, dates, descriptions).

**Worked graph (lecturer's):** INC 4471 --caused by--> Project Atlas --approved by--> R Mehta (a member of the Finance Committee); Project Atlas is owned by the payments team. (Captions elsewhere say "Armita" for the approver; the name is unclear. The same person is meant.)

### 8.3 Three approaches

| Approach | How it works |
|----------|--------------|
| **Query-based** | LLM finds entities and intent, writes a structured graph query in **Cypher or Gremlin**, runs it on the graph, and the retrieved entities, relationships and paths go to the LLM for the answer |
| **Content-based** | Identifies the relevant part of the graph and extracts it at the right level (**node, triple, path, sub-graph**), converts it to structured context for the LLM |
| **Agentic** | Treats the graph as a tool; **plan -> act (run graph queries) -> evaluate** sufficiency; if not enough, re-plan and run more queries |

### 8.4 Vector RAG vs GraphRAG vs agentic RAG

| | Vector RAG | GraphRAG | Agentic RAG |
|---|---|---|---|
| Strength | Semantic search, scalability, multimodal embeddings, efficient on large data | Node connectivity and relationships; hierarchical knowledge; adds relational understanding | Decision making, optimisation, iterative refinement, dynamic task orchestration |
| Cost | Not stated | Not stated | Higher resources and latency than the other two (stated) |

### 8.5 GraphRAG indexing

Indexing prepares the graph for question answering; like a database index, it keeps **anchor** entries that **point** to parts of the graph. In vector RAG, indexing means chunking and embedding; in GraphRAG it means entities and relationships.

| Step | What |
|------|------|
| 1. Document preparation and chunking | Choose a chunk size (a trade-off with LLM calls) |
| 2. Entity extraction | Identify people, organisations and so on (for example named-entity recognition) and store details |
| 3. Relationship extraction | Subject-relationship-object triples, for example "INC 101 caused by authentication service", "John Smith resolved INC 101" |
| 4. Entity resolution and canonicalisation | Merge entities that refer to the same real-world thing ("John Smith" and "J Smith" become one canonical node) to avoid duplicates |
| 5. Look-up indexes | Structure with an anchor field and a pointer field to nodes or sub-graphs |

**Index types:** property index, full-text index (may need more space), vector index (embeddings for similarity of meaning). Property and vector indexes were described as most useful.

### 8.6 Local vs global search

- **Local search:** focuses on a small part of the graph (specific entities and neighbours).
- **Global search:** groups related entities into **communities**, generates **LLM-based community summaries**, and uses them to answer corpus-level questions (patterns across the collection).

---

## Part 9: RAG vs long context

**Context window:** the maximum number of tokens a model can process in a single request. **Long-context approach:** put the entire document collection in the prompt (for example a whole contract or code base) instead of retrieving. Windows have grown from thousands of tokens to over **1,000,000** in some frontier models.

**How long context works:** tokenisation -> **prefill** (reads the whole prompt in one pass; attention relates every token to every other; longer prompt = more work before the first word) -> generate one token at a time while looking back at the prompt. A **cache** keeps what has already been read.

**Cost formula:** cost per question = input tokens x input price + output tokens x output price.

**Lecturer's comparison:** long context sends about **2,000 times more input tokens** for the same 100 questions. (The per-question figures are garbled in the captions: about a million tokens for long context against a small number in the hundreds or low thousands for RAG. Only the 2,000x ratio is stated clearly.)

| | Long context | RAG |
|---|---|---|
| Wins | Simple to build, no retrieval step, no missed passages, cross-references stay visible, fast prototype | Scales beyond any window, lower cost per question, faster responses, easy to keep fresh, citations built in, access control (permission-aware filtering), focused context |
| Struggles | Cost **repeats on every question**, slower response, uneven recall | Can miss the right passage (then the model never sees it), more to build and maintain, weak on relationships across documents (GraphRAG helps) |

Choice depends on corpus size, cost, freshness, permissions and application requirements.

---

## Key takeaways

1. Semantic relevance does not mean authorisation; shared RAG needs access control.
2. Three multi-tenant architectures trade isolation against cost and complexity: shared everything, shared application with isolated store, dedicated stack.
3. RLS makes the same query return different rows per user, with default deny once enabled.
4. RLS moves tenant filtering from application queries into the database, so a missing `WHERE` does not leak data.
5. pgvector adds semantic search to PostgreSQL, and RLS still applies to those rows.
6. Combine application identity, metadata filtering, RLS and pgvector for fine-grained, permission-aware retrieval.
7. Context engineering delivers the right information, structure and timing; prompt engineering only shapes the instruction.
8. HyDE searches with a hypothetical answer; iterative retrieval trades latency and cost for coverage on multi-hop questions.
9. Compress context (extractive, abstractive, token-level) because middle-of-context information is used less reliably.
10. GraphRAG answers relationship and corpus-level questions that top-K chunk retrieval misses.
11. RAG beats long context on cost, scale, freshness and permissions; long context is simpler for small corpora.
