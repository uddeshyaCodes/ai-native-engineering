# Module 3: Retrieval, Context Engineering and Evaluation

Study notes derived from lecture transcripts.

**Style:** British English; use a normal hyphen (`-`) instead of long dashes.

**Source transcripts:** [`transcripts/module-3/`](../../transcripts/module-3/)

---

## Lectures

| # | Folder | Topic | Instructor (from transcript) |
|---|--------|--------|------------------------------|
| 01 | [lecture-01-search-foundations-embeddings-retrieval](./lecture-01-search-foundations-embeddings-retrieval/) | Retrieval foundations and metrics (recall@K, MRR), BM25, semantic search and embeddings, chunking, HNSW and pgvector, hybrid search with RRF, cross-encoder re-ranking, embedding model and dimension selection | Prof. Sandeep Chakraborty (IIT Kharagpur); TAs: Srijit, Rudro |
| 02 | [lecture-02-no-framework-rag-document-processing-chunking](./lecture-02-no-framework-rag-document-processing-chunking/) | No-framework RAG: PDF and Word extraction, tables, metadata, four chunking strategies, grounded answers, citations, refusal and cost | Instructor not named in transcript; TA runs the labs |
| 03 | [lecture-03-framework-rag-abstraction-layer-vector-storage](./lecture-03-framework-rag-abstraction-layer-vector-storage/) | Framework RAG with LlamaIndex (nodes, index, retriever, query engine), ports and adapters with contract tests, vector databases (HNSW, Chroma, Pinecone), choosing a store | Instructor not named in transcript; TA runs the labs |
| 04 | [lecture-04-context-engineering-multi-tenant-retrieval-graphrag](./lecture-04-context-engineering-multi-tenant-retrieval-graphrag/) | Multi-tenant retrieval (architectures, PostgreSQL row-level security, pgvector, permission-aware filtering), context engineering vs prompt engineering, HyDE, iterative retrieval, context compression, GraphRAG, RAG vs long context | Instructor not named in transcript; no labs or Menti polls |
| 05 | [lecture-05-rag-evaluation-llm-judges-adversarial-testing](./lecture-05-rag-evaluation-llm-judges-adversarial-testing/) | RAG evaluation: demo trap, RAG triad, precision/recall and context precision/recall, faithfulness, answer relevancy, LLM as judge and calibration (Cohen's kappa), adversarial retrieval testing, CI/CD scorecard | Instructor not named in transcript; Menti quiz (3 questions) |

Each lecture folder has:

| File | Purpose |
|------|---------|
| `study-material.md` | Structured exam-ready notes |
| `important-questions.md` | Practice Q&As |
| `quiz.md` | Quizzes/polls asked in the lecture |

---

## Suggested study order

1. `quiz.md` (in-lecture Mentimeter)
2. `important-questions.md`
3. `study-material.md` for gaps
