# Lecture 03: Important Exam Q&A

Practice questions on LlamaIndex, ports and adapters, contract tests, vector databases, Chroma and Pinecone. Answers agree with `study-material.md`.

---

## Costs of the hand-built pipeline

### Q1. List the costs of last week's hand-built pipeline.

**A.** Vectors live in a Python dict (lost on restart, so recompute and pay again); embedding costs money or electricity; brute-force search compares the query with every chunk; retries, updates and deletes are hand-maintained; it is a single process, so two services cannot share the index; custom filters; one loader per file type.

### Q2. Why is brute-force search fine for 48 chunks but not in production?

**A.** 48 chunks is instant, but production has millions of chunks, and comparing the query with each one does not scale. Optimised search (for example HNSW) is needed.

## When to use a framework

### Q3. Give scenarios where a framework helps.

**A.** Quick prototype on a folder of mixed Word and PDF files; many file types; likely changes of vector store or model; a team that already knows it.

### Q4. Give scenarios where a framework is overkill.

**A.** One document type and one store (for example 2,000 PDFs need one loader); you use only 3 of the 8 functions; tight memory or latency; you must explain every step to an auditor, which is harder when you did not write each part.

### Q5. Does using a framework change accuracy?

**A.** No. Accuracy comes from the embedding model. With the same model, framework and no framework are equivalent, apart from human coding errors.

### Q6. How do LlamaIndex and LangChain differ?

**A.** LlamaIndex is built around data indexing and retrieval (the RAG pipeline). LangChain is a broader toolkit for chaining LLM calls, tools and agents.

## LlamaIndex fundamentals

### Q7. Name the five parts of LlamaIndex.

**A.** Documents (files plus metadata), Nodes (chunks plus extra information), Index (vectors in a store), Retriever (top-K scored nodes), Query engine (answer plus sources).

### Q8. Map LlamaIndex parts to last week's functions.

**A.** Chunk → node; search → retriever; ask → query engine; embedding function → `Settings.embed_model`; prompt function → prompt template and query engine; PDF and Word loaders → `SimpleDirectoryReader`. Cleaning has no counterpart.

### Q9. What is the `Settings` trap?

**A.** Defaults point to OpenAI models (and chunk size 1024). If unset, it either breaks later when it needs an OpenAI key, or silently works if a key exists and produces a big bill. Set the embedding model, LLM and other defaults explicitly.

### Q10. If you do not set the embedding model, will you get an error immediately?

**A.** No. LlamaIndex defaults to OpenAI, so the problem appears later (a missing key or an unexpected bill).

### Q11. What does the default reader not do?

**A.** It does not remove headers and footers, fix hyphenated line breaks, OCR scanned pages or handle tables as we did. Cleaning is organisation-specific, so write your own pipeline.

### Q12. Can a framework filter confidential data such as passport or KYC numbers?

**A.** Not by default. Write your own clean-up strategy.

### Q13. What does a `TextNode` hold?

**A.** `id_`, `text`, `metadata` (a dictionary), `embedding` (empty until indexing) and `relationships` (source, previous, next; hierarchy also exists).

### Q14. Why store previous and next relationships?

**A.** So you can later fetch the paragraph before or after a hit.

### Q15. What are the "embedder view" and "LLM view" of a node?

**A.** One node serves two purposes. The embedder sees breadcrumbs plus text (turned into the vector). After retrieval the LLM also receives extra information (title, version, section, page) as context.

### Q16. What three stores does `VectorStoreIndex` create?

**A.** Vector store (embeddings), document store (text and metadata of each node) and index store (bookkeeping for reloading).

### Q17. When are node embeddings populated?

**A.** When the index is built, not when nodes are created. In the lab the nodes showed no embedding until `VectorStoreIndex` was built.

### Q18. What is the default `similarity_top_k` and why does it matter?

**A.** 2. If you forget to set it you fetch only two nodes and may not notice that a relevant one (for example the third in the UPI refund example) is missing.

### Q19. Why can scores from different stores not be compared directly?

**A.** Each store defines scores differently, like 99% in an exam vs the 99th percentile. Know what the score means (similarity or distance, which metric) for each store.

### Q20. What does a metadata filter do and what is its caveat?

**A.** It restricts retrieval to nodes with matching metadata (for example `doc_type == FAQ`, or `section == refund timelines`), shrinking the search space and raising relevance. Caveat: not every vector store supports every operator.

### Q21. List the steps after retrieving top-K and say why the order matters.

**A.** Similarity cut-off (0.3 in the lab, refusing if nothing survives), optional re-ranker, then numbering sources for citations. A failure in an earlier step affects the later ones.

### Q22. What is a re-ranker?

**A.** A second, slower and more careful pass over the few retrieved nodes to put them in a better order.

## Lab 1 results

### Q23. What did Lab 1 compare, and what was the result?

**A.** LlamaIndex defaults (`SimpleDirectoryReader` plus `SentenceSplitter` with chunk size 256 and overlap 30) vs our own cleaned chunks converted to `TextNode`s. Our own chunks performed better on all three metrics (hit@k values and MRR; exact numbers not reliably captured), because of the preprocessing of tables, headers and footers.

### Q24. Why do we build nodes ourselves when LlamaIndex creates nodes?

**A.** LlamaIndex has default nodes, but we add our own customisation (structure-aware chunking and metadata) and reuse LlamaIndex for the rest.

### Q25. What do `exclude_embed_metadata_keys` and `exclude_llm_metadata_keys` do?

**A.** They control which metadata the embedder and the LLM see. The embedder keeps only the breadcrumb; the LLM sees the rest minus the keys excluded for it.

### Q26. In the lab, why did the query "What is the salary of the CEO?" return "Empty Response"?

**A.** Retrieved nodes fell below the 0.3 similarity cut-off, and "Empty Response" is LlamaIndex's default in that case.

## Ports and adapters

### Q27. Why should business logic not depend on a framework?

**A.** Frameworks evolve fast and deprecate APIs (for example the `service_context` object was replaced by global `Settings`, and import paths changed). Code that depends directly on them breaks on upgrade.

### Q28. What is ports and adapters (hexagonal architecture)?

**A.** You define an interface (port) for your business logic, and each library gets an adapter that translates between the library and the port.

### Q29. Which way do dependencies point, and what is the advantage?

**A.** Inwards: adapters know the port and the port knows no library. A library break or upgrade is localised to its adapter, and a new database needs only a new adapter.

### Q30. Name the four `KnowledgeBase` methods and the `Passage` fields.

**A.** `ingest`, `search`, `delete_doc`, `count`. `Passage` (frozen data class): id, text, score, metadata.

### Q31. Why does `search` return `Passage` rather than `NodeWithScore`?

**A.** `NodeWithScore` is LlamaIndex-specific. Returning a general `Passage` keeps the port free of library types.

### Q32. Calculation: LlamaIndex returns 0.74 and Chroma returns 0.26 for the same pair. Explain.

**A.** LlamaIndex returns similarity, Chroma returns cosine distance. Similarity = 1 - distance = 1 - 0.26 = 0.74, so they agree. The adapter normalises so the port always returns cosine similarity.

### Q33. List the port design rules.

**A.** Keep it to four methods; return `Passage`, never library types; always return cosine similarity; keep the filter language very small; make `ingest` an upsert by chunk ID.

### Q34. Why should `ingest` be an upsert?

**A.** A retry after a network glitch must not create duplicates (like a payment system's transaction ID). Remove and reinsert would leave a gap in which a user query could get a wrong refusal.

### Q35. Why write contract tests for a port?

**A.** Without tests anyone can write a class with four methods that works on their machine. The tests check that every adapter keeps the same promises, initially and after a library upgrade, and give a quick check for a new adapter (for example Postgres).

### Q36. Name some contract tests.

**A.** Empty index returns an empty list; count matches ingested; cosine scores; K results returned; metadata survives the round trip; ingesting twice creates no duplicates; deleting a document removes exactly that document. (Eight tests in total; the eighth is not named in the transcript.)

### Q37. How does the leak-detection check work?

**A.** It runs `inspect.getsource()` on the business functions and looks for forbidden words such as `llama_index`, `chromadb` and `pinecone`.

### Q38. What does `LlamaIndexKB.search` do in Lab 2?

**A.** Turns the `where` dict into `MetadataFilter`s, builds a retriever with `similarity_top_k` and the filters, retrieves, and returns `Passage`s (node ID, text, score, metadata).

### Q39. In `answer_question`, when does the system refuse?

**A.** When there are no passages, or the best score is below the minimum similarity (0.3 in the lab). It then returns the refusal text.

## Vector databases

### Q40. What do vector databases add over an in-memory dict?

**A.** Persistence, fast approximate search, a shared index for several services, updates and deletes by ID, and backup, monitoring and scaling.

### Q41. Explain HNSW.

**A.** A layered graph: the top layer has few points and long links, the middle has more, the bottom has every vector with short links. At each layer you hop to the neighbour closest to the query and then drop down. Like zooming from a world map to a country, a city and an address. With 48 chunks it makes no real difference; with millions it does.

### Q42. Describe Chroma's model.

**A.** Client (connection; here a persistent client pointing to a folder) → collection (like a table) → record (like a row: ID, embedding, text, metadata).

### Q43. What does a Chroma collection fix at creation?

**A.** A name (at least three characters), one distance space and one vector size.

### Q44. What happens if you insert a vector of a different size?

**A.** It raises an error; create a new collection for a different embedding model.

### Q45. List Chroma's distance spaces.

**A.** cosine (1 - cosine similarity), L2 (squared Euclidean) and IP (1 - dot product).

### Q46. Why is "smaller distance is better, smaller similarity is worse" important?

**A.** Mixing them up reverses ranking logic. Distance measures how far apart; similarity how aligned.

### Q47. Calculation: true cosine similarity is 0.8 and L2 gives 0.4. What is the correct conversion?

**A.** For L2, similarity = 1 - d/2 = 1 - 0.4/2 = 0.8. Using 1 - d would give 0.6, which makes a good match look mediocre.

### Q48. List the three Chroma traps.

**A.** (1) Default distance is L2 unless cosine is set. (2) Metadata rules differ by store (Pinecone rejects null; a list of numbers is accepted by Chroma but not Pinecone, per the lecturer). (3) A `where` filter with two keys raises a ValueError; wrap them in `$and`.

### Q49. In Lab 3, a collection without the cosine setting gave a distance of 0.793. What is wrong with `1 - 0.793`?

**A.** The value is an L2 distance, not a cosine distance, so `1 - d = 0.207` is wrong (the correct conversion is `1 - d/2`).

### Q50. What is the swap test?

**A.** Run the same checks on every adapter: how many contract tests pass, speed, and top-3 overlap with `PlainKB`. With the same chunks and embeddings, quality should match, so a big difference points to an adapter bug. With 48 chunks, speed is insignificant.

### Q51. How is `LlamaChromaKB` built?

**A.** It inherits `LlamaIndexKB` and overrides only the score conversion, `count` and `delete_doc`. Everything else is reused.

## Pinecone and choosing a store

### Q52. Compare Chroma and Pinecone.

**A.** Chroma: you run folder, server, sizing, backup and monitoring; data stays with you. Pinecone: a hosted service with HTTP API; you save operations time but data leaves your network and you pay extra cost and network latency.

### Q53. Describe Pinecone's structure.

**A.** Project → index (fixed dimension and metric; MiniLM is 384) → namespace → record (ID, vector values, metadata). There is no separate text store; the text sits in metadata.

### Q54. Namespace vs metadata filter in Pinecone?

**A.** A namespace is a hard wall: a query can touch only one namespace. A metadata filter is soft: all records are together and you must craft the right query.

### Q55. What is eventual consistency in Pinecone?

**A.** Writes are not instant; an upsert returns but queries may not see the record for a short time (like one WhatsApp tick). The lab waits 45 seconds before querying.

### Q56. When would you choose Chroma, Pinecone or pgvector?

**A.** Chroma: prototypes and single-node apps. Pinecone: no compute available and data may leave your premises. pgvector: the team already uses Postgres.

### Q57. State the six takeaways.

**A.** Frameworks give a quick prototype but do not clean documents; own your interface with small ports; prove it with tests; scores differ per store; stores differ in operators, namespaces, cost, persistence, filters and consistency; choose on data, risk and cost, then measure.
