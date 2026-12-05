# Lecture 03: Framework RAG, Abstraction Layer Design and Vector Storage

**Course:** AI-Enabled Software Engineering · **Module 3:** Retrieval, Context Engineering and Evaluation
**Instructor:** Not named in this transcript (addressed as "Professor"). **TA:** the lab walkthroughs and polls are run by a TA whose name the captions spell inconsistently (Ritro, Auditro, Aretha, Erythro). It is unclear whether these are one person or two.
**Running example:** The refund policy PDF from last week (customer support for a payments or lending app), queried with "How many days does a UPI refund take?". The three lab documents are GST billing, KYC guideline and refund policy.
**Labs:** Google Colab, three labs with TODO and solution notebooks: (1) LlamaIndex nodes, index, retriever and query engine, (2) the `KnowledgeBase` port with a LlamaIndex adapter and contract tests, (3) Chroma, its three traps, a Chroma adapter and the contract tests again.
**Previous lecture:** Lecture 02 built the no-framework pipeline (eight functions, 48 chunks, golden set). **This lecture:** the same pipeline with LlamaIndex, then your own abstraction layer, then vector databases (Chroma and Pinecone).

> **Transcript note:** The captions are auto-generated. Read "Llama Index / Lama index / LAMA index" as **LlamaIndex**, "notes" and "Nordics" as **nodes**, "Langton" as **LangChain**, "upset" as **upsert**, "Chroma / Koroma / Roma" as **Chroma**, "find Cone / pine con / minecon" as **Pinecone**, "PG vector" as **pgvector**, "Groc" as **Groq**, "GPTO S S 120 P" as **gpt-oss-120b**, "all mini LMLX V2" as **all-MiniLM-L6-v2**, "agents SW" as **HNSW**, "inject / ingest nodes" as **insert_nodes**, "delete talk / delete docs" as **delete_doc**, "Passage / passes" as **Passage**, "heated the rate" as **hit@k (hit rate)**, "MRR" as **MRR**, "Medimeter" as **Mentimeter**. Garbled items are flagged where they occur: the lab 1 hit@k numbers, the Chroma metadata-rules output and the swap-test results.

---

## Learning outcomes (exam-ready)

By the end of this session you should be able to:

- List the costs of the hand-built pipeline (in-memory vectors, brute-force search, single process, one loader per file type) and say what a framework does and does not fix.
- Name the five LlamaIndex parts (Documents, Nodes, Index, Retriever, Query Engine) and map each to last week's functions.
- Decide when to use a framework and when it is overkill.
- Explain the `Settings` trap (OpenAI defaults, chunk size 1024) and the `similarity_top_k` default of 2.
- Describe a `TextNode` (id, text, metadata, relationships) and the three stores inside a `VectorStoreIndex`.
- Explain why scores from different stores are not comparable, and convert Chroma distance back to similarity.
- Describe ports and adapters, the dependency direction, the four `KnowledgeBase` methods and the `Passage` data class.
- State the four port design rules and the contract tests, and explain the leak-detection check.
- Explain HNSW, Chroma's client, collection and record model, and the three Chroma traps.
- Compare Chroma, Pinecone and pgvector, and explain namespaces and eventual consistency.

---

## Session map

| Block | Topic | Lab or poll |
|-------|-------|-------------|
| **Recap** | Last week: eight functions, documents, chunking, grounded answers | None |
| **Part 1 - Why a framework** | Costs of the hand-built pipeline; LlamaIndex vs LangChain; when to use a framework | None |
| **Part 2 - LlamaIndex core** | Settings trap, default reader, five parts, nodes, index, retriever, filters, query engine | Poll round 1 (5 questions) |
| **Lab 1** | Two paths: LlamaIndex defaults vs our own chunks as nodes; query engine | Lab 1 |
| **Part 3 - Own abstraction layer** | API churn, ports and adapters, `KnowledgeBase`, `Passage`, design rules, contract tests, leak check | Poll round 2 (5 questions) |
| **Lab 2** | Port, business logic, `PlainKB`, `LlamaIndexKB`, 8 contract tests | Lab 2 |
| **Break** | 5 minutes; feedback poll launched | |
| **Part 4 - Vector databases** | Benefits, HNSW, Chroma model, distance spaces, metadata and filter traps, swap test | Poll round 3 (5 questions) |
| **Lab 3** | Chroma persistent store, three traps, `ChromaKB`, `LlamaChromaKB` | Lab 3 |
| **Part 5 - Pinecone and choosing a store** | Projects, indexes, namespaces, eventual consistency, comparison | None |
| **Wrap-up** | Six takeaways | None |

---

## Part 1: Why move beyond the hand-built pipeline

### 1.1 Recap of last week

Eight functions in total: load documents, clean, chunk, embed, store, retrieve, build the prompt, generate a grounded answer with citations. Lecture 02 also covered PDF and Word extraction, tables, four chunking methods (fixed, recursive, semantic, structure-aware) judged on a golden set of question-answer pairs, and grounded answers with sources.

### 1.2 What the hand-built pipeline costs

| Cost | Why it hurts |
|------|--------------|
| Vectors live in a Python dictionary | Restart the notebook or app and every embedding is gone; recompute and pay again |
| Embedding has a cost | Cloud provider fees, or electricity if self-hosted |
| Brute-force search | Every question is compared with every chunk. Instant for **48 chunks**, unworkable for millions |
| Retries, updates, deletes | All maintained by hand |
| Single process | Two services cannot share the same index |
| Custom filters | Written by hand |
| One loader per file type | One for PDF, one for Word; a new file type needs a new loader |

**Question posed:** can a framework solve some of this? Answer: partly (Part 2), with costs of its own.

### 1.3 LlamaIndex vs LangChain

| | LlamaIndex | LangChain |
|---|---|---|
| Focus | Data indexing and retrieval, the RAG pipeline | A broader toolkit: chaining LLM calls, tools, agents |
| Why used here | "Tailor-made for RAG pipelines" | Some similarity, but wider scope |

### 1.4 When to use a framework

| Use one when | Skip it (or keep it small) when |
|--------------|-------------------------------|
| Quick prototype on a folder of mixed Word and PDF files | One document type and one store is enough (example: 2,000 PDFs need only one loader) |
| Many file types | You would use only 3 of the 8 functions: write those three yourself |
| You may swap vector store or model later (a few steps in a framework) | Memory or latency is tight: a framework adds extra cost |
| The team already knows it | You must explain every step to an auditor (for example "why did the LLM give this hateful answer?"): harder when you did not write each part |

Either way, **keep your business logic independent of the framework** (Part 3).

**Q&A from the chat:**

- **Does a framework change accuracy?** No. Accuracy comes from the embedding model. With the same embedding model, framework and no framework are the same, apart from human coding errors.
- **PGVector, Pinecone or Chroma?** Depends. pgvector is a Postgres add-on, so easy if the team already uses Postgres. Pinecone is hosted: use it if you lack compute and the data may leave your premises. Chroma is local and can be saved to disk. (Full table in Part 5.)
- **Does LlamaIndex have its own vector store?** Yes, built in, and others can be plugged in.

---

## Part 2: LlamaIndex core concepts

### 2.1 Mapping last week's functions

| Last week (custom) | LlamaIndex |
|---|---|
| Embedding function with MiniLM | One line: `Settings.embed_model` |
| Prompt function | Prompt template and query engine |
| Chunk | **Node** |
| Document loaders (PDF, Word) | `SimpleDirectoryReader` |
| `search` | Retriever |
| `ask` | Query engine |
| **Cleaning pages** | **Still needed**: LlamaIndex has no code to clean pages |

### 2.2 The five parts

| Part | Meaning |
|------|---------|
| **Documents** | Files plus metadata |
| **Nodes** | Chunks plus extra information |
| **Index** | Vectors in some store |
| **Retriever** | Returns top-K scored nodes |
| **Query engine** | Answer plus sources |

Ingest once, then ask many times. Every part is replaceable. Code shape: documents → nodes → index → query engine → response.

### 2.3 Trap 1: `Settings`

`Settings` is a global object holding defaults (embedding model, LLM, chunk size). Lab setting: embedding model `all-MiniLM-L6-v2`, plus our own LLM.

**Defaults:** OpenAI models for embedding and LLM, and chunk size **1024**. If you do not set them:

- It breaks later when it tries to call OpenAI without a key, **or**
- If an OpenAI key exists in your environment, it works silently and you see "a big bill" after a month.

Rule: know the framework's defaults and set them explicitly.

### 2.4 The default reader does not clean

`SimpleDirectoryReader` reads files but does not remove headers and footers, fix hyphenated line breaks, run OCR on scans or handle tables as we did. Cleaning is very specific to each organisation, so write your own cleaning pipeline. Flattening to plain text may do for a quick prototype only.

**Confidential data (for example passport, KYC numbers):** no framework filters it by default. Write your own clean-up strategy.

### 2.5 Nodes

A node is a chunk that also knows its relatives. A `TextNode` holds:

| Field | Content |
|-------|---------|
| `id_` | Node ID |
| `text` | Chunk text |
| `metadata` | Dictionary (for example page, section) |
| `embedding` | Empty until indexing |
| `relationships` | `SOURCE` (the document), `PREVIOUS` and `NEXT` neighbours; hierarchy also exists but is not covered |

Previous and next let you later ask for the paragraph before or after a hit. Lecturer's example: node `refund policy ... 6` has `NEXT` pointing to the following node's ID.

**Two views of one node:** one for the embedder and one for the LLM.

- **Embedder view:** breadcrumbs plus text, turned into a vector.
- **LLM view:** after retrieval, extra information (title, version, section, page) is added to the prompt as context.

Example text: "Refunds are issued to the original payment method. API refund takes 3 working days." For "When can I get my refund?", the LLM receives the title, version, section and page along with the text.

### 2.6 `VectorStoreIndex` creates three stores

| Store | Holds |
|-------|-------|
| **Vector store** | The embeddings, searched by similarity (Chroma or Pinecone can be plugged in here) |
| **Document store** | The actual text and metadata of each node |
| **Index store** | Bookkeeping of how the index is organised, so it can be reloaded |

The embedding model set in `Settings` creates the embeddings. Embeddings are **empty on nodes** and are filled **when the index is built**.

### 2.7 Retriever

```
retriever = index.as_retriever(similarity_top_k=3)
```

Each result is a `NodeWithScore` (node plus score). Print the score, the metadata and the first 60 characters of text.

**Trap 2: default `similarity_top_k` is 2.** Example: "How many days does a UPI refund take?" with `k=3` shows three nodes (section "refund timelines" among them); without it only two appear and you may not notice a relevant one is missing. Set K yourself.

**Scores are not comparable across stores.** Lecturer's analogy: 99% in an exam and the 99th percentile mean different things. With the same embedding model, LlamaIndex gives the same score as last week's `search`; only the return type is nicer.

### 2.8 Metadata filters

`MetadataFilter(key="doc_type", value="FAQ", operator=EQ)` restricts retrieval to matching nodes. More operators exist, including AND and OR combinations. Example: filter `section == "refund timelines"`. Without the filter the results include refund timelines, refund eligibility and charges and deductions; with it you get three nodes all from the refund timelines section, so the search space shrinks and relevance rises.

**Caveat (from the poll):** not every vector store supports every operator. You can also write your own filtering instead.

### 2.9 After retrieval, and the query engine

| Step | Role |
|------|------|
| Retrieve top-K | Nodes with scores |
| Similarity cut-off | Last week's **0.3**; if nothing survives, the system admits nothing was found |
| Optional re-ranker | A second, slower, more careful pass over the few nodes |
| Number sources | Own small class that numbers sources and adds a citation header so the model can write `[1]`, `[2]` |

**The order matters:** if an earlier step fails, later steps suffer.

Query engine assembly: LLM, top-K, grounded prompt, and post-processors (similarity cut-off 0.3 and numbering).

---

## Part 3: Lab 1 - LlamaIndex pipeline

**Setup:** save a copy in Drive, store a `GROQ_API_KEY` secret, run cells top to bottom. The hidden toolkit cell reruns last week's code (documents, 48 chunks, golden set), uses **gpt-oss-120b via Groq** as LLM and a sentence-transformer model for embeddings. The LLM uses an OpenAI-compatible interface, but LlamaIndex's OpenAI class does not recognise the model, so an "OpenAI-like" class is used.

**Poll in the lab:** "If you do not set the embedding model, will there be errors?" Many guessed errors. **Answer: no error**, because it silently defaults to OpenAI (Part 2.3).

**Two paths:**

| | Path A | Path B |
|---|---|---|
| Reading | `SimpleDirectoryReader` on the `docs` folder | Last week's cleaned extraction |
| Chunking | `SentenceSplitter`, **chunk size 256, overlap 30**, `get_nodes_from_documents` | Our own chunks converted with `chunk_to_node` |
| Nodes | Defaults | `TextNode` with our ID, text, metadata, and relationships |

**Steps for Path A:** set `Settings.embed_model` and `Settings.llm`; read documents; count headers; split; `VectorStoreIndex(nodes_a)`; `index_a.as_retriever(similarity_top_k=10)`. Print the node count and a sample node (the 4th). Embeddings are not on the nodes until the index is built.

**Evaluation:** an `evaluate` function (defined earlier) runs the golden-set questions through the retriever and computes **hit@k and MRR**. The retriever receives questions from this harness, so no question is passed explicitly. The captions give "hit@1 ... 0.5, hit@... 0.7" and an MRR whose value was not captured; **the exact numbers are garbled** and the evaluate output is not given reliably.

**Path B node building:** metadata taken from the chunk (including "breadcrumb"), `TextNode(id_=chunk.id, text=chunk.text, metadata=..., relationships=...)`, then:

- `exclude_embed_metadata_keys`: everything except the breadcrumb is excluded from what is embedded.
- `exclude_llm_metadata_keys`: the breadcrumb, a chunking-strategy key, `doc_id`, source, effective date and `doc_type` are excluded from what the LLM sees. (The captions list these approximately.)

The lecturer polled the class on "LlamaIndex creates nodes, so why do we build them again?" Answer: LlamaIndex has its own default nodes; we add our own customisation (structure-aware chunking and metadata), reusing LlamaIndex for the rest.

**Result (the "moment of truth"):** last week's chunks (Path B) **performed better than LlamaIndex defaults on all three metrics**; exact numbers are not captured. Reason: our preprocessing of tables, headers and footers. Lesson: whatever method you use, respect the document structure so noise does not reach the retriever.

**Query engine:** built on `index_b` with `similarity_top_k=4`, the grounded text-QA template from the toolkit, and post-processors (similarity cut-off **0.3** and `number_sources`). Test questions printed the nodes with scores. Observed behaviour: for a missing policy it answers that it could not find it in the document, and for **"What is the salary of the CEO?"** it returns **"Empty Response"**. Empty Response is LlamaIndex's default when everything falls below the cut-off. Five test cases for the settings, nodes and metadata exist in the toolkit.

**Recap of lab flow:** load with `SimpleDirectoryReader`, clean and chunk, set the embedding model in `Settings`, build the index, add a retriever, use the prompt template, generate with the LLM.

---

## Part 4: Build your own abstraction layer

### 4.1 Why frameworks are risky to depend on

Frameworks evolve quickly and APIs get deprecated. Lecturer's examples: old LlamaIndex import paths changed in new versions, and the old `service_context` was replaced by the global `Settings` object. Hence: do not write business logic that depends on a framework. Use a framework if you must, but **separate it from business logic**.

### 4.2 Ports and adapters (hexagonal architecture)

- **Business logic:** answer a question, build the prompt, verify citations.
- **Port:** an interface you define yourself (here `KnowledgeBase`).
- **Adapters:** one per library (LlamaIndex, Chroma, Pinecone), each translating between the library and the port.

**Dependencies point inwards:** adapters know the port; the port never knows the libraries. If a library breaks or you upgrade, only its adapter changes. Adding a database means writing one new adapter. Analogy: a travel plug adapter, not a new laptop.

### 4.3 The `KnowledgeBase` port

| Method | Purpose |
|--------|---------|
| `ingest` | Store chunks |
| `search` | Return the top K `Passage` objects (with optional filter) |
| `delete_doc` | Remove a document |
| `count` | Number of stored items |

```
@dataclass(frozen=True)
class Passage:   # id, text, score, metadata
```

`Passage` is the common format, so business logic sees only passages, never `NodeWithScore` or Chroma results. Business-logic call: `kb.search("How many days does the UPI refund take?", k=3)`, then print `passages[0].score` and `passages[0].meta`.

**Score translation example:** LlamaIndex returns **0.74** (similarity); Chroma returns **0.26** (distance). Same computation, so `similarity = 1 - distance`. The adapter normalises, so the port always returns cosine similarity.

### 4.4 Design rules for the port

| Rule | Reason |
|------|--------|
| Only four methods | Keep the port small |
| Return `Passage`, never library types | No leaking of library types |
| Always return cosine similarity | Frameworks return different metrics; normalise |
| Very small filter language | Translate per library |
| **`ingest` is an upsert by chunk ID** | A network glitch retry must not duplicate chunks; like a payment system's transaction ID |

**Why upsert, not remove and reinsert (Q&A):** a user query arriving mid-way would hit a gap and get a wrong refusal.

### 4.5 Two adapters

| `PlainKB` | `LlamaIndexKB` |
|---|---|
| Hand-written ingest, search and filter with numpy and plain Python | `index.insert_nodes([chunk_to_node(c) for c in chunks])` |
| | Search: build `MetadataFilters`, `as_retriever(similarity_top_k, filters)`, retrieve, return `Passage` objects |

Chroma or Pinecone can be added the same way, and each adapter can be compared on cost and behaviour.

### 4.6 Contract tests (8 tests, written once, run on every adapter)

A port without tests is "hopeless": anyone can write a class with four methods that works on their machine. Tests mentioned:

1. Empty index returns an empty list.
2. `count` matches what was ingested.
3. Scores are cosine similarity.
4. Search returns K results.
5. Metadata survives the round trip (ingest and retrieve).
6. Ingesting twice creates no duplicates.
7. `delete_doc` removes exactly that document.
8. The eighth is not named in the captions.

Benefit: a new adapter (for example Postgres) can be checked quickly, and after a library upgrade the same promises are re-verified.

### 4.7 Leak-detection check and the "break it on purpose" test

- **Leak check:** use `inspect.getsource()` on the three business functions and search for forbidden names such as `llama_index`, `chromadb`, `pinecone`. It catches a developer accidentally putting library code in the business logic.
- **Break test:** a class pretends a new release renamed `as_retriever`, so `.search` raises an error; before running, predict which contract tests still pass. The result is not captured in the transcript.

---

## Part 5: Lab 2 - port and adapters

- **Inputs:** pure Python only (`dataclass`, `Protocol`). `Passage` is frozen so it cannot be modified; fields **id** (chunk ID), **text**, **score** (cosine similarity) and **metadata** (which file and which part).
- **Business logic:** a refusal text ("I could not find this in the policy documents.") when the best similarity is below **0.3**; a system prompt ("customer support agent", cite sources); `build_prompt(question, passages)` (builds the sources block with title, version and location, and returns system and user messages); `verify_citations(answer, sources)` (a regex finds the cited numbers and flags numbers outside 1 to N, or an answer with no citation unless it is a refusal); `answer_question(kb, generate, question, k, min_similarity, where=None)` (search, refuse if no passages or the best score is below the minimum, otherwise build the prompt and generate; returns text, refused flag, passages and citations).
- **No reference** to LlamaIndex or Chroma appears in the business logic; it only assumes some `kb`.
- **`LlamaIndexKB` to code:** `__init__` makes an empty `VectorStoreIndex` or uses one provided; `ingest` calls `insert_nodes`; `search` turns the `where` dict into `MetadataFilter`s, retrieves via `as_retriever` and returns `Passage`s (node ID, text, score, metadata); `delete_doc` and `count` follow.
- **Outcome:** the contract tests passed for `PlainKB` and `LlamaIndexKB` (the transcript says "all of these tests passed"; no counts are given). The leak check was run, but the transcript does not state its result. A bracket error and a spelling mistake during the live demo were fixed on the fly.

---

## Part 6: Vector databases

### 6.1 What a vector database adds

| Capability | Meaning |
|------------|---------|
| **Persistence** | Embeddings survive restarts |
| **Fast approximate search** | Replaces sequential scanning |
| **Shared index** | Several services can use the same index |
| **Updates and deletes by ID** | Supported |
| **Operations** | Backup, monitoring, scaling |

### 6.2 HNSW

Layered graph search:

| Layer | Content |
|-------|---------|
| Top | Few points, long links |
| Middle | More points |
| Bottom | Every vector, short links |

At each layer, hop to the neighbour closest to the query, then drop down. Analogy: zoom in from a world map to a country, a city, then the exact address. With **48 chunks**, sequential search and HNSW perform about the same; the benefit shows with millions of chunks.

### 6.3 Chroma model

Like SQL: **client** (connection; here a persistent client pointing to a folder) → **collection** (like a table) → **record** (like a row: ID, embedding, text, metadata).

A collection fixes, at creation: a **name of at least three characters**, **one distance space** and **one vector size**. Inserting a vector of a different size **raises an error**; create a new collection for a different embedding model.

Flow: persistent client (path `chroma_demo`), `get_or_create_collection` with the HNSW space set, `upsert` (IDs, embeddings, documents, metadata), then `query`.

### 6.4 Distance spaces

| Space | Distance |
|-------|----------|
| cosine | 1 - cosine similarity |
| L2 | Squared Euclidean distance |
| IP | 1 - dot product |

**A smaller distance is better; a smaller similarity is worse.** With unit-length embeddings, cosine and dot product agree.

**Worked example (lecturer's numbers):** true cosine similarity 0.8. L2 gives distance **0.4**. Treating it as `1 - d` gives 0.6 (wrong, a good match looks mediocre). The correct conversion for L2 is `1 - d/2 = 1 - 0.4/2 = 0.8` ✓. (The captions describe the L2 line garbled; the lab confirms the `1 - d/2` form.)

### 6.5 Three traps

| Trap | Detail |
|------|--------|
| **1. Default distance is L2** | If you do not set cosine at creation, scores are L2 distances |
| **2. Metadata rules differ by store** | Chroma and Pinecone accept strings, numbers and booleans. Lists of numbers: accepted by Chroma, not by Pinecone (lecturer). **Pinecone rejects null**, so the lab's `clean_meta` drops null values |
| **3. Filter on two keys** | `where={"doc_type": "policy", "doc_id": "refund_policy"}` raises a **ValueError** (expected exactly one operator). Wrap in **`$and`** |

### 6.6 The swap test

With a new adapter, run the same checks on each store: how many of the 8 contract tests pass; speed; and how much the top-3 overlaps with `PlainKB`. If all adapters use **the same chunks and embeddings**, quality should match exactly, so a big difference suggests an adapter bug (deduced from the lecturer's statement that quality "should match exactly"). With only 48 chunks **speed is insignificant**; use larger data to measure real speed. The swap-test output numbers are not captured.

---

## Part 7: Lab 3 - Chroma

1. Imports; `clean_meta` drops null metadata (Pinecone rejects it).
2. `PersistentClient` at `chroma_demo`; `get_or_create_collection` with HNSW space cosine.
3. `upsert` the 48 chunks (IDs, `embed(...)` vectors, texts, cleaned metadata); query. Result: **48 records**, cosine distances and metadata printed; the client was dropped and reconnected to show persistence in the `chroma_demo` folder.
4. **Trap 1 demo:** a collection created without the space setting returned a distance of **0.793**; `1 - 0.793 = 0.207` is wrong because it is an L2 distance.
5. **Trap 2 demo:** null accepted, nested dict rejected, list of numbers accepted by Chroma (the captions describe this output roughly).
6. **Trap 3 demo:** two-key filter gives a ValueError ("expected where to have exactly 1 operator").
7. **`ChromaKB`:** a `where` translator that wraps in `$and`; `upsert` for ingest; `search` first counts records and returns an empty list when the count is 0, otherwise queries by embedding; `delete_doc` and `count`. A stray parenthesis and a comma error were fixed live. The pipeline refused unknown questions correctly with citations checked.
8. **`LlamaChromaKB`:** inherits `LlamaIndexKB` and overrides only the **score conversion, `count` and `delete_doc`**, since Chroma returns different scores and deletion works on Chroma.
9. All eight contract tests were run again for `LlamaChromaKB` and **everything passed**.

---

## Part 8: Pinecone and choosing a store

### 8.1 Chroma vs Pinecone operating model

| | Chroma | Pinecone |
|---|---|---|
| Run by | You: folder, server, sizing, backup, monitoring | A hosted service with HTTP API and Python client |
| Data | Stays with you | Leaves your network, in a region (pick the closest to your app) |
| Trade-off | Control | Time saved, but extra cost and network latency |

### 8.2 Pinecone structure

**Project → index → namespace → record.** An index fixes the dimension (MiniLM gives **384**; the lecturer's slide example says "385", which looks like a slip) and the metric (cosine). A record holds an ID, the vector values and metadata. **Pinecone has no text store**, so the text lives inside the metadata (Chroma has a separate document field).

### 8.3 Namespace vs metadata filter

| | Namespace | Metadata filter |
|---|---|---|
| Isolation | A "hard wall": a query touches one namespace only | "Soft": all records together; you must craft the right query |

Example: a client namespace `acme` and another client's namespace: a query on `acme` can never see the other's records. Metadata filters can still be used inside it.

### 8.4 Eventual consistency

Writes are not instant. After an upsert there is a short gap before queries see the record (analogy: WhatsApp one tick, sent but not delivered). If you ingest and ask immediately the system may say it does not know. The lab uses a **45-second timeout** before querying.

### 8.5 Choosing a store (from the lecturer's summary)

| Store | Use when |
|-------|----------|
| **Chroma** | Prototypes and single-node apps; filtering by metadata (`where`) |
| **Pinecone** | You lack compute, or accept data leaving your premises; filtering by metadata and namespace; you pay for remote storage |
| **pgvector** | The team already uses Postgres; it is a Postgres extension |

---

## Key takeaways

1. A framework gets you to a working prototype quickly, but it does not clean your documents.
2. Set framework defaults explicitly: the embedding model, LLM, chunk size and `similarity_top_k` (default 2).
3. A node is a chunk plus metadata and relationships; a `VectorStoreIndex` is three stores (vector, document, index).
4. Our own preprocessed chunks beat LlamaIndex's default chunking on all three metrics in Lab 1.
5. Own your interface: write a small port, keep frameworks inside adapters, and keep dependencies pointing inwards.
6. Prove the port with contract tests, and check for leaks with `inspect.getsource`.
7. Scores differ per store (similarity vs distance, cosine vs L2), so normalise inside the adapter.
8. Stores differ in operators, namespaces, cost, data location, persistence, filters and consistency; choose on your data, risk and cost, then measure.
