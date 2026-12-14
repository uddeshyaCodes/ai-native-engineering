# Lecture Transcripts

Raw lecture transcripts for the AI Engineering course journal.

## Layout

```
transcripts/
  module-1/
    lecture-01-….txt … lecture-07-….txt
  module-2/
    lecture-01-….txt … lecture-05-….txt
```

Filenames match the folders under `course-notes/`.

---

## Module 1: AI-Native Development Fundamentals

| File | Lecture |
|------|---------|
| [lecture-01-foundation-models-token-economics.txt](./module-1/lecture-01-foundation-models-token-economics.txt) | Foundation models, token economics, AI pair programming |
| [lecture-02-js-ts-nextjs-app-router.txt](./module-1/lecture-02-js-ts-nextjs-app-router.txt) | Node.js, TypeScript, Next.js App Router |
| [lecture-03-accessible-components-with-ai.txt](./module-1/lecture-03-accessible-components-with-ai.txt) | Accessible components (Tailwind, shadcn, WCAG, axe) |
| [lecture-04-postgres-prisma-oauth.txt](./module-1/lecture-04-postgres-prisma-oauth.txt) | Prisma, OAuth, TanStack Query, AI schema design |
| [lecture-05-realtime-streaming-ai-ui.txt](./module-1/lecture-05-realtime-streaming-ai-ui.txt) | Order Mitra — SSE, AI SDK, agents |
| [lecture-06-testing-cicd-deployment.txt](./module-1/lecture-06-testing-cicd-deployment.txt) | Testing, CI/CD, Vercel deployment |
| [lecture-07-cineseat-trust-boundaries-final-audit.txt](./module-1/lecture-07-cineseat-trust-boundaries-final-audit.txt) | Module finale — CineSeat, trust boundaries, Lighthouse vs axe |

Study notes: [`course-notes/module-1-ai-native-fundamentals/`](../course-notes/module-1-ai-native-fundamentals/)

---

## Module 2: Designing Production-Grade LLM Infrastructure

| File | Lecture |
|------|---------|
| [lecture-01-fastapi-architecture-rest-api-design.txt](./module-2/lecture-01-fastapi-architecture-rest-api-design.txt) | FastAPI architecture, ASGI/WSGI, Pydantic, DI, routers, versioning, OpenAPI |
| [lecture-02-llm-sdk-streaming-structured-outputs.txt](./module-2/lecture-02-llm-sdk-streaming-structured-outputs.txt) | KaryaSetu — LLM SDKs, SSE streaming, structured outputs |
| [lecture-03-prompts-as-contracts-docker-dev-mode.txt](./module-2/lecture-03-prompts-as-contracts-docker-dev-mode.txt) | KaryaSetu Week 3 — prompts as contracts, Docker |
| [lecture-04-multimodal-documents-ocr-celery.txt](./module-2/lecture-04-multimodal-documents-ocr-celery.txt) | Multimodal documents, OCR, FastAPI + Celery |
| [lecture-05-webhooks-llm-cost-prompts-dpdp.txt](./module-2/lecture-05-webhooks-llm-cost-prompts-dpdp.txt) | Webhooks and callbacks, LLM cost tracking, prompt versioning and evals, DPDP Act, PII anonymisation |
| [revision-class-lectures-04-05.txt](./module-2/revision-class-lectures-04-05.txt) | Revision of lectures 04 and 05: Celery, RabbitMQ, webhooks, integrated project |

Study notes: [`course-notes/module-2-designing-production-grade-llm-infrastructure/`](../course-notes/module-2-designing-production-grade-llm-infrastructure/)

---

## Module 3: Retrieval, Context Engineering and Evaluation

| File | Lecture |
|------|---------|
| [lecture-01-search-foundations-embeddings-retrieval.txt](./module-3/lecture-01-search-foundations-embeddings-retrieval.txt) | Search foundations, BM25, embeddings, hybrid search with RRF, re-ranking, embedding model selection |
| [lecture-02-no-framework-rag-document-processing-chunking.txt](./module-3/lecture-02-no-framework-rag-document-processing-chunking.txt) | No-framework RAG: PDF and Word extraction, tables, metadata, chunking strategies, grounded answers |
| [lecture-03-framework-rag-abstraction-layer-vector-storage.txt](./module-3/lecture-03-framework-rag-abstraction-layer-vector-storage.txt) | Framework RAG with LlamaIndex, ports and adapters, contract tests, vector databases (Chroma, Pinecone) |
| [lecture-04-context-engineering-multi-tenant-retrieval-graphrag.txt](./module-3/lecture-04-context-engineering-multi-tenant-retrieval-graphrag.txt) | Multi-tenant retrieval and row-level security, pgvector, permission-aware filtering, context engineering, HyDE, iterative retrieval, compression, GraphRAG, RAG vs long context |
| [lecture-05-rag-evaluation-llm-judges-adversarial-testing.txt](./module-3/lecture-05-rag-evaluation-llm-judges-adversarial-testing.txt) | RAG evaluation: golden sets, context precision and recall, faithfulness, answer relevancy, LLM as judge, calibration, adversarial testing |

Study notes: [`course-notes/module-3-retrieval-context-engineering-evaluation/`](../course-notes/module-3-retrieval-context-engineering-evaluation/)
