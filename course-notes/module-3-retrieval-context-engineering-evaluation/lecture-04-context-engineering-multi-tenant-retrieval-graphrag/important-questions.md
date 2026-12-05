# Lecture 04: Important Exam Q&A

Practice questions on multi-tenant retrieval, row-level security, pgvector, permission-aware filtering, context engineering, HyDE, iterative retrieval, compression, GraphRAG and RAG vs long context. Answers agree with `study-material.md`.

---

## Multi-tenant retrieval

### Q1. What is multi-tenancy?

**A.** One application is used by multiple independent users or organisations (tenants), each keeping a logical separation of its data. Example: several hospitals sharing one system for disease research without seeing each other's patient records.

### Q2. Give the benefits of a shared RAG system.

**A.** Resource sharing (same application and back end), cost efficiency (no separate RAG infrastructure per organisation), scalability (new tenants added easily) and central management of embedding generation and retrieval.

### Q3. Why is semantic relevance not enough in a shared RAG system?

**A.** Retrieval may return highly relevant documents from other tenants. Hospital A asking about diabetes treatment may get documents of hospitals B and C from the shared vector database, which it is not authorised to see. Relevance must be combined with authorisation.

### Q4. Describe the shared-everything architecture, with its advantage and limitations.

**A.** Application, single vector database and LLM are shared; a tenant ID is passed with each request and retrieval filters by it. Advantage: cost-effective, efficient resource use. Limitations: needs strict access control, risk of data leakage, and a tenant may add noise.

### Q5. Describe the shared-application, isolated-data-store architecture.

**A.** Application logic, orchestration and possibly the LLM are shared, but each tenant has a dedicated vector database index and schema. The tenant ID routes the query to the tenant's own database. Advantage: better data isolation. Limitation: higher storage cost and more management complexity.

### Q6. Describe the dedicated-infrastructure architecture.

**A.** Each tenant has its own RAG stack (retriever, generator, vector database). A central management plane handles deployment, monitoring and coordination. Advantages: strong data and performance isolation, tenant-specific configuration. Limitation: high infrastructure cost and maintenance overhead.

### Q7. How do you choose between the three architectures?

**A.** By the trade-off between resource sharing, data isolation, and the operational cost and complexity the organisation will accept.

## Row-level security

### Q8. What is row-level security?

**A.** A mechanism that controls which individual rows a user can read or modify. Predefined policies restrict rows using conditions based on tenant ID, user identity, organisation and access permissions, rather than granting access to the whole table.

### Q9. What does "the same query returns different rows for different users" mean?

**A.** Under RLS, the same `SELECT` run by users of different roles or tenants is filtered by their session context, so each sees only the rows they are allowed to see.

### Q10. Name the three entities of an RLS policy.

**A.** Applied models (where the policy is enforced; one policy can cover several), policy condition (evaluated against session properties to filter rows) and session properties (user ID, tenant ID, organisation, region, roles, sometimes time).

### Q11. Difference between table-level privilege and RLS in PostgreSQL?

**A.** Table-level privilege controls operations on a whole table (SELECT, INSERT, UPDATE, DELETE). RLS controls which records within the table a user can access or modify.

### Q12. List the steps to set up RLS in PostgreSQL.

**A.** Create a shared table; create roles (hospital roles and staff, doctor, admin); `GRANT` privileges to roles; enable RLS on the table with `ALTER TABLE`; create policies with `CREATE POLICY ... USING (...)`.

### Q13. What happens after RLS is enabled but no policy permits access?

**A.** Default deny: the user cannot perform the operation. The table owner normally bypasses RLS unless it is forced.

### Q14. In the lecturer's demo, why did each of these fail: staff UPDATE, doctor inserting a hospital B row, doctor DELETE?

**A.** Staff were granted only SELECT (permission denied). The doctor had INSERT, but the RLS check blocked a hospital A doctor from inserting a hospital B record. Only admin roles may delete, so the doctor's DELETE was denied.

### Q15. What is a tenant-specific SELECT policy and why is it needed?

**A.** A policy such as `CREATE POLICY ... FOR SELECT USING (hospital_id = 'A' AND pg_has_role(...))` that ties rows to the tenant the current user belongs to. Without it, a hospital A doctor with SELECT could see records of hospitals A, B and C.

### Q16. Why does RLS benefit the application developer?

**A.** The application need not add `WHERE tenant_id = ...` to each query; PostgreSQL applies the policy automatically. Tenant filtering moves from individual queries into database-enforced policy, so a missing `WHERE` does not leak data.

### Q17. Worked example: session tenant is ABC. What do `SELECT * FROM orders` and `SELECT * FROM orders WHERE id = 999` return if row 999 belongs to tenant XYZ?

**A.** The first returns only the one row belonging to tenant ABC, despite the missing `WHERE`. The second returns **0 rows**, because the policy rejects access to a row of tenant XYZ.

### Q18. Must you create a database user for each of 5,000 application users?

**A.** No. Create user groups or roles (doctor, staff, admin, or by department) and assign access rights to them. Mapping users to groups is database administration, not part of RLS.

## pgvector

### Q19. What is pgvector?

**A.** An open-source PostgreSQL extension that stores, queries and indexes high-dimensional embeddings inside the relational database.

### Q20. Why add pgvector to a database that already has RLS?

**A.** RLS filters by explicit conditions (IDs, names, categories). A query like "documents related to diabetes treatment and blood sugar management" needs semantic matching, which embeddings and similarity search provide.

### Q21. Explain how pgvector answers a query.

**A.** Text is embedded by an ML model and stored in a `vector` column. The query is embedded and compared with the stored embeddings; the most similar (lowest distance) vectors are returned.

### Q22. In the lecturer's 3-value example, which stored document is closest to the query vector (0.10, 0.20, 0.30)?

**A.** "Diabetes treatment" (0.12, 0.25, 0.38) and "blood sugar management" (0.14, 0.27, 0.35) are close; "weather forecasting" (0.82, 0.15, 0.67) is far. Working (Euclidean distance, standard background; the lecturer did not compute it): diabetes treatment = sqrt(0.02^2 + 0.05^2 + 0.08^2) = sqrt(0.0004 + 0.0025 + 0.0064) = sqrt(0.0093) = 0.096; blood sugar = sqrt(0.04^2 + 0.07^2 + 0.05^2) = sqrt(0.0016 + 0.0049 + 0.0025) = sqrt(0.009) = 0.095; weather = sqrt(0.72^2 + 0.05^2 + 0.37^2) = about 0.81. So the two health documents are almost tied and the weather document is far; with cosine distance the order of the two close ones may differ.

### Q23. What does `ORDER BY distance LIMIT 2` do?

**A.** Sorts rows by distance to the query vector (lowest first) and returns at most 2 rows.

### Q24. How can you test that a close match from another tenant is hidden?

**A.** With a controlled nearest-neighbour retrieval experiment. RLS guarantees unauthorised rows are not returned, but pgvector may apply RLS filtering after scanning the approximate index.

## Permission-aware filtering

### Q25. What two questions does permission-aware filtering ask?

**A.** Is the document relevant to the query, and does the user have permission to access it? The result is the intersection of relevant and authorised documents.

### Q26. What metadata did the lecturer store for access control?

**A.** Document ID, tenant ID, owner user ID, allowed users, department and access label (for example restricted).

### Q27. Name and explain the five types of permission-aware filtering.

**A.** Tenant-based (hospital A sees its own documents); user-based (owner access); role-based (hospital admin sees all hospital documents); department-based (a cardiology doctor sees cardiology documents of other doctors); attribute-based (tenant, role, department and sensitivity such as secret, top secret, critical or unclassified, against the user's clearance).

### Q28. Name the three layers where it can be implemented and give one example each.

**A.** Application-level (back end adds `WHERE tenant_id = 'hospital_A'` to the SQL); metadata-level (filter tenant = hospital A and department = cardiology); database-level (RLS policy `USING (tenant_id = current_user)`).

### Q29. Why combine all three layers rather than choosing one?

**A.** Each has a job: application identity management authenticates the user and sets trusted context; metadata filtering narrows the vector search; RLS enforces row access in the database; pgvector does semantic similarity. Together they give fine-grained control.

## Context engineering

### Q30. Define context engineering.

**A.** Providing an AI system with all the necessary information and tools in advance of the task, so the LLM receives the right information, in the right structure, at the right time.

### Q31. List its five steps.

**A.** Selection, construction, prioritisation, optimisation (token budget, removing redundancy, compression) and delivery.

### Q32. Distinguish prompt engineering from context engineering.

**A.** Prompt engineering focuses on how you communicate with the model (a single instruction). Context engineering focuses on what information and data the model has access to during its response (documents, tools, memory, history, domain knowledge), designing the whole environment for longer, more complex tasks.

### Q33. Explain the lecturer's teacher analogy.

**A.** Prompt engineering is asking "What is 2 + 2?". Context engineering is giving the student a maths book, teaching addition, providing a quiet room and a calculator, then asking.

### Q34. In the pension grievance example, how do the outputs differ?

**A.** The prompt-only answer is generic (incomplete documentation, pending verification, administrative processing). The context-engineered answer uses retrieved records that similar grievances were resolved after beneficiary verification, and advises contacting the pension disbursing authority to request verification of beneficiary details.

## Query transformation and iterative retrieval

### Q35. What is query transformation? Give an example.

**A.** Rewriting the raw query before search. "What happened to the artist who painted the Mona Lisa?" becomes "Leonardo da Vinci, Mona Lisa artist".

### Q36. Explain HyDE with the lecturer's example.

**A.** An LLM drafts a hypothetical answer (a formal university policy passage for "Can I take my final exam late if I am sick?"); that passage is embedded and used to retrieve the closest real document (K = 1, section 4.2 on deferred examinations); the final answer is generated strictly from that document: submit a physician's note within three business days.

### Q37. Compare single-shot and iterative RAG.

**A.** Single-shot does one top-K retrieval then answers. Iterative retrieves, reads, reasons, writes a new query and retrieves again until evidence is enough. Iterative improves coverage and accuracy but costs more LLM calls, more retrievals and more latency.

### Q38. Name the building blocks of an iterative retriever.

**A.** Query generator, retriever, reader, memory and controller (five, although the captions say 35).

### Q39. Which questions need iterative retrieval? Give two types.

**A.** Multi-hop or bridge questions ("Who approved the budget of the project that caused INC 4471?": find the project, then the approval) and comparison questions (leave in Bangalore vs Berlin: retrieve each policy, then compare).

### Q40. Static vs dynamic query decomposition?

**A.** Static generates all sub-queries up front, retrieves for each and combines. Dynamic generates the next sub-question after analysing what the previous step retrieved, so each step decides what is needed next; it suits bridge questions.

### Q41. What is agentic RAG and what limits it?

**A.** The LLM gets a search tool and decides what to search, when, and when to stop. A step limit applies (example: six rounds). Pitfalls are query drift, retrieval loops and error propagation; log queries and retrieved document IDs for audit.

## Context compression

### Q42. Why compress context?

**A.** LLMs use information at the beginning and end of a long context more reliably than in the middle (TACL 2024), and similar but irrelevant passages can confuse the model.

### Q43. Hard vs soft compression?

**A.** Hard compression selects, removes or rewrites readable text. Soft compression encodes the content into a smaller set of learned vectors.

### Q44. Define compression ratio and compute one.

**A.** Original tokens / compressed tokens. Working (illustrative, applying the formula to the lecturer's "75% fewer tokens"): 1,000 tokens reduced by 75% leaves 250, so the ratio is 1,000 / 250 = 4. A 50% reduction gives a ratio of 2.

### Q45. Name the four compression levels.

**A.** Chunk level (cross-encoder re-ranking, keep top chunks), sentence level (extractive), summary level (abstractive) and token level.

### Q46. Bi-encoder vs cross-encoder?

**A.** A bi-encoder encodes query and passage separately and scores by vector similarity. A cross-encoder processes them together to produce a relevance score. In two-stage retrieval the top 50 are retrieved and re-ranked, keeping the top 5.

### Q47. Compare extractive and abstractive compression.

**A.** Extractive copies original sentences (no hallucination, fast, noise filtering, but limited compression, no synthesis, broken context, costly data preparation). Abstractive has an LLM rewrite a short note (50 to 75% compression, coherent, saves cost, but may hallucinate or distort facts and is noise-sensitive).

### Q48. What is token-level compression? Give the lecturer's example.

**A.** Dropping low-information tokens. "The annual leave policy states that employees are allowed to carry over a maximum of 10 days" becomes "annual leave policy: employees carry over maximum 10 days". Tool named: LLMLingua.

### Q49. Describe the lecturer's context engineering pipeline.

**A.** Question -> route (HyDE or keyword) -> hybrid retrieval, top 20 -> re-rank, keep 5 -> LLM checks sufficiency (if not, retrieve the next 20) -> compress to under 1,500 tokens -> answering LLM.

## GraphRAG

### Q50. Why is vector RAG not enough for some questions?

**A.** Limited relationship understanding, weak multi-hop reasoning (the second document may share almost no keywords with the query), fragmented facts across chunks, missed indirect connections, and no way to answer global questions such as the main risk themes across 5,000 incident reports from a few top-K chunks.

### Q51. What are the parts of a knowledge graph? Trace the INC 4471 example.

**A.** Nodes (entities), edges (relationships) and properties (names, dates, descriptions). INC 4471 --caused by--> Project Atlas --approved by--> R Mehta (member of the Finance Committee); Atlas is owned by the payments team.

### Q52. Describe the three GraphRAG approaches.

**A.** Query-based (LLM writes a Cypher or Gremlin query and runs it on the graph); content-based (extract nodes, triples, paths or sub-graphs as structured context); agentic (plan, act, evaluate, re-plan with the graph as a tool).

### Q53. List the GraphRAG indexing steps.

**A.** Document preparation and chunking; entity extraction; relationship extraction (subject-relationship-object); entity resolution and canonicalisation ("John Smith" and "J Smith" merged); look-up indexes (property, full-text, vector).

### Q54. What is canonicalisation and why?

**A.** Converting different names for the same real-world entity into one standard form so duplicate nodes are avoided, like normalisation in databases.

### Q55. Local vs global search in GraphRAG?

**A.** Local search focuses on a small part of the graph. Global search groups related entities into communities, creates LLM summaries of them and uses those summaries to answer corpus-level questions.

## RAG vs long context

### Q56. What is a context window and the long-context approach?

**A.** The context window is the maximum number of tokens a model can process in one request. The long-context approach puts the whole collection into the prompt instead of retrieving.

### Q57. Explain prefill and attention.

**A.** The model reads the whole prompt in one pass (prefill); a longer prompt means more work before the first answer word. Attention weighs how relevant each token is to every other token, which is how it finds a fact in the prompt. A cache keeps what was already read.

### Q58. Write the cost formula and the lecturer's conclusion.

**A.** Cost per question = input tokens x input price + output tokens x output price. Long context sent about 2,000 times more input tokens than RAG for the same 100 questions, and the cost repeats on every question.

### Q59. When does RAG win and when does long context win?

**A.** RAG wins on scale beyond the window, lower cost, speed, freshness, citations and access control. Long context wins on simplicity, fast prototyping and visible cross-references. RAG can miss the right passage; long context costs more, is slower and has uneven recall.
