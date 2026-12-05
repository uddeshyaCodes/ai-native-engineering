# Lecture 03: In-Lecture Quizzes

Live Mentimeter polls were run in three rounds of 5 questions (Part 1 after LlamaIndex theory, Part 2 after ports and adapters, Part 3 before the Chroma lab). Questions and options are taken verbatim from the Mentimeter deck (15 questions, original order). **The deck has no answer-key slides**, so every answer is taken from the lecture. Each question is marked **Stated** (the lecturer or TA gave the answer in the transcript) or **Deduced** (the lecture content clearly implies it). Live notes come from the transcript where recorded. Audience counts were not captured except where noted.

---

## Quiz 1 - Part 1: LlamaIndex

### Q1. TextNode contents

**Stem:** Which of the following is NOT a characteristic or component held by a TextNode?

| Option | |
|---|---|
| A | id_ and text |
| B | metadata, stored as a dictionary |
| C | relationships to other nodes |
| **D ✓** | **A dynamic database connection pool for real-time query execution** |

**Live note:** The TA said the majority chose D.
**Explanation (Stated):** A node is a chunk plus extra information: ID, text, metadata and relationships. There is no database connection.

---

### Q2. VectorStoreIndex

**Stem:** What does the VectorStoreIndex() consists of ?

| Option | |
|---|---|
| A | Vector store |
| B | Document store |
| C | Index store |
| **D ✓** | **All of these** |

**Explanation (Stated):** The lecturer and TA said it creates three stores: vector store (embeddings), document store (text and metadata) and index store (bookkeeping for reloading).

---

### Q3. Default similarity_top_k

**Stem:** If you forget to set the similarity_top_k in index.as_retriever(), what is the default number of chunks it fetches ?

| Option | |
|---|---|
| A | 1 |
| **B ✓** | **2** |
| C | 3 |
| D | 4 |

**Explanation (Stated):** "By default it is 2, but you should set it to three." Without it you may miss a relevant node and not notice.

---

### Q4. Order of post-retrieval steps

**Stem:** The order : Retrieve top-k -> Similarity cut-off -> Rerank -> Number sources . Do you think the order matters ?

| Option | |
|---|---|
| **A ✓** | **True** |
| B | False |

**Explanation (Stated):** The TA said the order matters because a problem in one step carries over to the next.

---

### Q5. Metadata filter caveat

**Stem:** According to the presentation on Metadata Filters, what is a key caveat when using LlamaIndex's filter operators across different vector stores?

| Option | |
|---|---|
| A | Metadata filters can only be applied after top-k similarity ranking is completed. |
| B | LlamaIndex only supports EQ and NE operators natively, requiring custom postprocessors for range queries. |
| **C ✓** | **Not every vector store supports every operator; a store may reject a translated filter or support only part of it.** |
| D | Logical conditions like AND, OR, and NOT cannot be used to combine multiple MetadataFilter objects. |

**Explanation (Stated):** The TA said every vector store does not support all metadata filter operators. The lecture also said AND and OR operators exist.

---

## Quiz 2 - Part 2: Ports and adapters

### Q1. Dependency direction

**Stem:** In the Ports and Adapters architecture shown, which way do dependencies point?

| Option | |
|---|---|
| A | Outwards: the port imports and manages specific vector store libraries. |
| **B ✓** | **Inwards: libraries know the port, while the port never knows about the libraries.** |
| C | Bidirectionally: business logic and adapters directly call each other's internal types. |
| D | Downwards: external libraries define the interface that business logic must inherit from |

**Explanation (Stated):** Both the lecturer and TA said dependencies travel inward; bidirectional would mean both know each other.

---

### Q2. Return type of search

**Stem:** According to the KnowledgeBase port definition, what is the return type of the search method?

| Option | |
|---|---|
| A | list[TextNode] |
| **B ✓** | **list[Passage]** |
| C | list[NodeWithScore] |
| D | dict[str, float] |

**Live note:** The TA said most respondents were wrong.
**Explanation (Stated):** `TextNode` and `NodeWithScore` are LlamaIndex types. The port must stay general, so every adapter returns a `Passage`.

---

### Q3. Ingest twice

**Stem:** According to the four design rules for the KnowledgeBase port, what must happen when ingest() is called twice with the same chunks?

| Option | |
|---|---|
| A | It must raise a duplicate key error to prevent overwriting existing records. |
| B | It must append a version suffix to the chunk ID and store both copies. |
| **C ✓** | **It must upsert by chunk ID so that running it twice creates no duplicates.** |
| D | It must automatically delete the entire index before inserting the new batch. |

**Explanation (Stated):** Upsert means update if it exists, otherwise insert. A retry after a network glitch must not duplicate chunks. The TA noted that a duplicate-key error is possible but updating is the usual approach.

---

### Q4. Purpose of contract tests

**Stem:** What is the purpose of writing the eight adapter contract tests once and running them against every adapter?

| Option | |
|---|---|
| **A ✓** | **To verify that all adapters pass the exact same behavioral promises both initially and after any library upgrade** |
| B | To automatically migrate vector embeddings from one database format to another. |
| C | To benchmark which LLM generates the fastest responses across different hardware runtimes. |
| D | To ensure that every vector store uses the exact same internal indexing algorithm. |

**Live note:** The TA said almost all respondents were correct.
**Explanation (Stated):** The tests check that adapters are consistent; they have nothing to do with the stores' internals.

---

### Q5. Leak detection

**Stem:** How does the leak-detection check verify that core business logic functions remain independent of external frameworks and vector databases?

| Option | |
|---|---|
| **A ✓** | **It runs inspect.getsource() on the functions and checks for forbidden library names like "llama_index", "chromadb", and "pinecone".** |
| B | It executes the functions in a virtual environment with all third-party packages uninstalled |
| C | It parses the project's requirements.txt file to ensure no framework dependencies are listed. |
| D | It measures the execution latency of answer_question to confirm no external network calls occur. |

**Explanation (Stated):** The lecturer described reading the source of the business functions with Python's `inspect` and searching for library names.

---

## Quiz 3 - Part 3: Vector databases and Chroma

### Q1. Different vector size

**Stem:** What happens if you insert a vector of a different size into an existing Chroma collection?

| Option | |
|---|---|
| A | It resizes the vector automatically |
| **B ✓** | **It raises an error (you need a new collection)** |
| C | It creates a hidden sub-collection |
| D | It switches the distance metric |

**Live note:** The lecturer said most respondents were wrong.
**Explanation (Stated):** A collection is tied to one embedding model and one vector size, so a different size raises an error.

---

### Q2. Distance vs similarity

**Stem:** Why does a smaller distance mean a better match, while a smaller similarity means a worse match?

| Option | |
|---|---|
| **A ✓** | **Distance measures how far apart vectors are, while similarity measures how aligned they are** |
| B | Distance is always negative, while similarity is always positive |
| C | Vector stores automatically invert similarity scores |
| D | Distance is only used for keyword search |

**Live note:** Almost all respondents were correct.
**Explanation (Stated):** Distance is how far apart; similarity is how aligned.

---

### Q3. Two filter keys in Chroma

**Stem:** What happens if you pass two filter keys directly to Chroma's where filter without combining them?

| Option | |
|---|---|
| A | It combines them with OR automatically |
| **B ✓** | **It raises a ValueError (you must wrap them in "$and")** |
| C | It ignores the second key |
| D | It returns an empty list |

**Live note:** Most respondents were correct.
**Explanation (Stated):** Lab 3 shows "expected where to have exactly 1 operator"; combine with `$and`.

---

### Q4. Swap Test differences

**Stem:** In the Swap Test, if all adapters use the exact same chunks and embeddings, what does a big difference in their retrieved results indicate?

| Option | |
|---|---|
| **A ✓** | **A bug in the adapter** |
| B | That one vector store is much smarter than the others |
| C | That the embedding model needs to be retrained |
| D | That the chunks were not cleaned properly |

**Explanation (Deduced):** The lecturer said that if everything else stays the same, quality "should match exactly". The poll was not read out in the transcript, so no live note.

---

### Q5. Ignoring speed numbers

**Stem:** Why should you ignore the read speed numbers when running the Swap Test on a tiny dataset of just 48 chunks?

| Option | |
|---|---|
| **A ✓** | **Because every vector store is fast with only 48 chunks, so you need realistic data to measure real speed** |
| B | Because 48 chunks is too large for an in-memory store to load properly |
| C | Because the Swap Test skips the speed measurement step entirely |
| D | Because PlainKB intentionally delays queries on small datasets |

**Explanation (Deduced):** The lecturer said that with 48 chunks the speed is insignificant and you need a much larger store for it to matter. This question was not read out in the transcript.

---

## Quick self-check

| Claim | True / False |
|-------|--------------|
| If you do not set `Settings.embed_model`, LlamaIndex raises an error straight away. | False (it silently defaults to OpenAI) |
| The default `similarity_top_k` is 2. | True |
| LlamaIndex cleans headers, footers and scans for you. | False |
| A `VectorStoreIndex` creates three stores: vector, document and index. | True |
| Node embeddings exist as soon as nodes are created. | False (filled when the index is built) |
| In Lab 1 our own preprocessed chunks beat LlamaIndex's default chunks on all three metrics. | True |
| In ports and adapters the port imports the libraries. | False (dependencies point inwards) |
| `ingest` should be an upsert by chunk ID. | True |
| Chroma returns similarity and LlamaIndex returns distance. | False (the reverse: 0.74 similarity vs 0.26 distance in the lecturer's example) |
| Chroma's default distance space is L2 unless you set cosine. | True |
| Pinecone namespaces are a "hard wall"; metadata filters are "soft". | True |
| Pinecone is eventually consistent, so a just-ingested record may not be queryable immediately. | True |
