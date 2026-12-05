# Lecture 04: In-Lecture Quizzes

**No polls were run in this lecture.** The session was a slide lecture. The transcript contains no Mentimeter poll, no spoken quiz and no answer readout; the only audience interaction was a Q&A round at about 1h32 (covered in `study-material.md`, section 3.1) and an end-of-session question round. No Menti links were available, so there are no real stems to reproduce.

The items below are **(Reconstructed)** self-test questions written from the lecture content. They are not the instructor's questions, and no live audience results exist for them. If polls were shown in the slides but not read out, they are not captured in the transcript.

---

## Practice Quiz (Reconstructed)

### Q1. (Reconstructed) Shared-application architecture

**Stem:** In which multi-tenant architecture does each tenant get its own vector database index while sharing the application logic?

| | |
|---|---|
| **Correct ✓** | **Shared application with isolated data store** |

**Explanation:** The tenant ID routes queries to the tenant's dedicated vector database; higher storage cost and management complexity are the trade-off.

### Q2. (Reconstructed) Default behaviour once RLS is enabled

**Stem:** After `ENABLE ROW LEVEL SECURITY`, what happens when no policy permits a user's access?

| | |
|---|---|
| **Correct ✓** | **Default deny** |

**Explanation:** The user must satisfy an applicable policy; the table owner normally bypasses RLS unless it is forced.

### Q3. (Reconstructed) Orders example

**Stem:** The session tenant is ABC and row 999 belongs to XYZ. How many rows does `SELECT * FROM orders WHERE id = 999` return?

| | |
|---|---|
| **Correct ✓** | **0** |

**Explanation:** The policy rejects access to another tenant's row.

### Q4. (Reconstructed) HyDE

**Stem:** In HyDE, what is embedded to search the vector database?

| | |
|---|---|
| **Correct ✓** | **An LLM-generated hypothetical document that answers the query** |

**Explanation:** The hypothetical passage is embedded; the closest real document is retrieved and the final answer is grounded in it.

### Q5. (Reconstructed) Compression types

**Stem:** Which compression type copies original sentences and does not hallucinate?

| | |
|---|---|
| **Correct ✓** | **Extractive compression** |

**Explanation:** Abstractive compression rewrites and can hallucinate; token-level drops tokens.

### Q6. (Reconstructed) GraphRAG global search

**Stem:** Which GraphRAG search groups entities into communities and uses LLM summaries?

| | |
|---|---|
| **Correct ✓** | **Global search** |

**Explanation:** It answers corpus-level questions such as risk themes across 5,000 incident reports.

---

## Quick self-check

| Claim | True / False |
|-------|--------------|
| Semantic relevance implies the user is authorised to see the document. | False |
| In shared everything, the application, vector database and LLM are all shared. | True |
| With RLS, the application must still add `WHERE tenant_id = ...` to every query. | False |
| One database user must be created for every application user. | False (use roles and groups) |
| Permission-aware filtering returns the intersection of relevant and authorised documents. | True |
| Prompt engineering focuses on what information the model has access to. | False (that is context engineering) |
| Iterative retrieval costs more LLM calls and latency than single-shot RAG. | True |
| Dynamic decomposition generates all sub-queries before any retrieval. | False (that is static) |
| LLMs use information in the middle of a long context more reliably than at the ends. | False |
| Compression ratio = original tokens / compressed tokens. | True |
| Abstractive compression can hallucinate; extractive cannot. | True |
| GraphRAG nodes are entities and edges are relationships. | True |
| Long context sends about 2,000 times more input tokens than RAG in the lecturer's 100-question example. | True |
