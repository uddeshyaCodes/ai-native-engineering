# Lecture 05: Important Exam Q&A

Practice questions on RAG evaluation: retrieval metrics, faithfulness, answer relevancy, LLM judges, calibration and adversarial testing. Answers agree with `study-material.md`.

---

## Why evaluate

### Q1. What is the "demo trap"?

**A.** Shipping because 5 test queries gave fluent answers. Fluent is not correct; with 100 queries things break; typos and mixed-language queries were never tested.

### Q2. What is a regression gate and why is it needed?

**A.** A check that a new change does not break queries that used to work. One prompt tweak can fix one query yet break 10 others in an LLM system.

### Q3. Name three silent failures of a RAG pipeline, with the lecturer's examples.

**A.** Retrieval miss (2023 KYC policy retrieved instead of 2025), hallucination (invented $50 / ₹50 refund fee), poisoned knowledge base (an article telling the bot to ask for the customer's OTP). None crash the app.

### Q4. Why are precision and recall alone not enough?

**A.** The model can still hallucinate or be overconfident with the right documents; if the right chunk is outside top K recall fails without explaining why; faithfulness, consistency, language edge cases and poisoned documents are not captured.

### Q5. How should consistency be tested, and what K did the lecturer recommend?

**A.** Ask the same question K times; start with K = 3 and require the same answer at least 2 out of 3 times. It is empirical, with no theoretical guarantee; larger odd K is better if affordable. Frontier models make this costly, so local models can be used.

### Q6. Why not rely on the retriever alone for document versions?

**A.** A semantic retriever does not look at metadata unless extra guardrails exist; metadata filtering belongs in the regression gate.

## What to evaluate

### Q7. Why score the retriever and generator separately?

**A.** To pinpoint where numbers fall. Retriever: precision, recall, context precision, context recall. Generator: faithfulness, answer relevancy.

### Q8. Describe the RAG triad.

**A.** Context relevance (question to context: chunks on topic), groundedness (context to answer: every claim backed), answer relevance (question to answer: addresses the question, not evasive or padded).

### Q9. Compare offline and online metrics.

**A.** Offline: golden set and adversarial suite run on every pull request, with gold references and thresholds; below threshold blocks the release. Online: sampled real traffic, reference-free metrics or user feedback, dashboards sliced by language and topic, alerts when scores trend down. Offline catches bugs before shipping; online catches the world changing.

### Q10. Why might online scores drift without a code change?

**A.** A new market brings audiences with different preferences, so user feedback (for example from 4.5 out of 5) falls.

### Q11. When is LLM-as-judge used in the metric table?

**A.** As an optional metric, mostly for online systems or when there is no budget for human judges; it can judge correctness, faithfulness, relevance, policy compliance, tone, format and safety.

## Retrieval metrics

### Q12. Define precision@K and recall@K.

**A.** precision@K = relevant in top K / K (how clean); recall@K = relevant in top K / all relevant (did we find everything). Low precision means noise; low recall means an incomplete answer.

### Q13. Relevant chunks are C12, C40, C77; retrieved top 5 are C12, C31, C40, C09, C18. Compute precision@5 and recall@5.

**A.** Two relevant retrieved (C12, C40). Precision@5 = 2/5 = 0.4. Recall@5 = 2/3 = 0.67.

### Q14. How does context precision differ from precision@K?

**A.** Precision@K treats the top K as an unordered set. Context precision sums precision@k x v_k over ranks (v_k = 1 if rank k is relevant) and divides by the relevant chunks in top K, so higher-ranked relevant chunks score more.

### Q15. Why does rank matter for the generator?

**A.** It is more likely to give a faithful answer if the right evidence is seen first, before noisy chunks.

### Q16. Relevant chunks C12, C40, C55; retrieved C31, C12, C40, C09, C18. Compute context precision@5.

**A.** Relevant at ranks 2 and 3. P@2 = 1/2, P@3 = 2/3. (0.5 + 0.667) / 2 = 0.583, so **0.58**. (Plain precision@5 would be 0.40.)

### Q17. Two systems retrieve the same chunks in different order. Which metric separates them?

**A.** Context precision. Precision@5 gives both the same value. The lecturer's poorly ordered row scored 0.37.

### Q18. Define context recall and how it is computed.

**A.** Reference claims supported by the retrieved chunks / all reference claims. Split the gold answer into claims, have a larger LLM check each against the retrieved chunks, take the supported fraction.

### Q19. What does a low context recall tell you?

**A.** The retriever missed evidence: fix the retrieval, not the prompt.

### Q20. In the lecturer's example, why was context recall 3/4?

**A.** C12 and C40 supported the seven-working-days, original-payment-method and KYC-first claims, but the tracking chunk C77 was not retrieved, so "track the refund on the order page" was unsupported. (The captions are unclear on the exact claim count; 3/4 is the stated result.)

### Q21. Describe the precision-recall quadrant and what to fix in each case.

**A.** High/high: target. High recall, low precision: noise, so add a re-ranker or lower K. High precision, low recall: too strict, so raise K, lower the threshold or use thicker chunks. Low/low: something is wrong, inspect recent pull requests.

### Q22. How is chunk size chosen?

**A.** As a tuned hyperparameter: start with an informed guess and monitor. If answers are incomplete (low recall, high precision) raise K or increase chunk size, for example 1 page per chunk to 5 pages.

### Q23. How is a golden set built when there are thousands of chunks?

**A.** Human labellers map queries to chunks, covering the main query patterns. Without humans, a frontier LLM proposes soft mappings and a human approves or rejects each one; approved ones join the golden set.

### Q24. Which tools were mentioned for metrics and CI/CD?

**A.** scikit-learn and NumPy, and RAGAS for ready-made RAG metrics; put them in the CI/CD pipeline on every pull request and push.

## Faithfulness and citations

### Q25. Define faithfulness.

**A.** The share of answer claims supported by the retrieved context, from 0 to 1. Also called groundedness.

### Q26. Why is faithfulness a closed-world, reference-free metric, and why does this help?

**A.** It judges only against the available context, not world knowledge, and needs no gold answer, so it can run on live traffic with an LLM judge, feed dashboards and trigger alerts.

### Q27. Distinguish faithful from correct. Give each off-diagonal case.

**A.** Faithful but wrong: the answer follows the outdated 2023 KYC policy, which is in the store. Correct but unfaithful: the model ignored the chunks and got lucky from parametric memory. Both bottom quadrants are risky; moving up to faithful matters most.

### Q28. List ways unfaithful answers hurt.

**A.** Fabrication (₹50 fee), contradiction (3 days vs 7), number drift (7 working days becomes a week), over-generalising (all refunds vs UPI only), dropped condition (KYC must be verified first), wrong citation.

### Q29. Compute faithfulness for the answer: "Refunds are processed within 7 working days and go back to your original payment method. A processing fee of ₹50 applies."

**A.** Three claims; the first two are supported, the ₹50 fee is not. 2/3 = **0.67**.

### Q30. How are claims decomposed and verified?

**A.** An LLM (open-weight is fine) splits the answer into atomic claims, then a second call verifies each against the context. Alternatives: an NLI cross-encoder scoring (context, claim) pairs (self-hosted, cheap, fast), span detectors, citation checks.

### Q31. Define citation precision and citation recall.

**A.** Citation precision: each cited chunk actually supports the sentence. Citation recall: each sentence is fully supported by the chunks it cites.

### Q32. How do you evaluate at 5 million queries a day?

**A.** Look at directional trends, not point-wise scores; repeat queries 3 to 5 times and average; run the suite when a pull request opens and compare with a snapshot of the last stable system; online, run A/B studies on the same traffic slice for control and experiment.

## Answer relevancy

### Q33. Why can a faithful answer still fail?

**A.** It may answer the wrong question, be evasive ("contact support") or padded, so answer relevancy is needed.

### Q34. Explain the "guess the question" method.

**A.** An LLM writes 3 (or 5) questions the answer would answer; embed them and the original question; the mean cosine similarity is the score.

### Q35. Compute answer relevancy for similarities 0.94, 0.91 and 0.58.

**A.** (0.94 + 0.91 + 0.58) / 3 = 2.43 / 3 = **0.81**. The 0.58 comes from the off-topic mobile-number sentence; removing it raises the score.

### Q36. What does answer relevancy catch, and what are its limits?

**A.** Catches evasive, padded, wrong-question and partial answers. Limits: relevant is not correct; depends on the embedding model; generated questions vary (repeat at least 3 times); may score high on unanswerable queries, so the suite must include "I don't know" and escalation cases.

### Q37. How should multilingual evaluation differ?

**A.** Separate scorecards and golden sets per class (English, native script, romanised or mixed Hinglish). Keep a small representative set in blocking CI and a larger nightly async job; decide the balance by product priorities.

## LLM as judge

### Q38. Why use an LLM judge rather than humans or BLEU/ROUGE?

**A.** Humans are the gold standard but slow, costly and inconsistent at scale. String metrics miss similar meaning ("7 working days" vs "a week and a bit"). An LLM judge goes beyond strings, scales and costs a fraction.

### Q39. Name the three grading modes.

**A.** Single-answer grading (release gate, online monitoring), pairwise comparison (A/B), reference-guided evaluation (against an expert reference).

### Q40. List the four steps to a trustworthy judge.

**A.** Rubric with real positive and negative examples; prompt with role, rubric, delimited inputs and reasoning before verdict; know the biases; calibrate against human labels and iterate.

### Q41. What makes a good rubric?

**A.** Clear criterion definition, auditable reasoning, a simple scale (binary pass/fail preferred), real anchor examples of pass and fail, and an "I don't know / not applicable" option. Bad: "helpfulness, 1 to 10". Good: completeness passes only if all applicable conditions are stated, with one sentence of reasoning and a JSON verdict.

### Q42. Why ask for reasoning before the verdict, and why JSON?

**A.** Reasoning first improves accuracy and gives an audit trail; JSON is machine readable, unlike free text.

### Q43. List the judge biases and a mitigation for each.

**A.** Position (swap A/B and average), verbosity (structured output, limit length), self-preference (never use the generator's model family), leniency (explicit failing examples), confident tone (require evidence and critique).

### Q44. How well do LLM judges agree with humans?

**A.** Research on GPT-4 reports over 80% agreement with humans on general chat. It is directional only; judges are weaker on maths and reasoning, and domain-specific agreement must be measured.

## Calibration

### Q45. How do you calibrate a judge?

**A.** Sample real or golden answers (50 to 100), have humans label them, run the judge on the same answers, measure agreement, and read every disagreement and critique; fix the rubric or prompt.

### Q46. What do raw agreement, Cohen's kappa and TPR/TNR show?

**A.** Raw agreement: share of matching verdicts. Kappa: agreement corrected for chance; above 0.6 good, above 0.8 almost perfect. TPR and TNR: per-class, also sliced by language class.

### Q47. 100 labelled answers: TP = 76, FN = 4, FP = 10, TN = 10 (PASS positive). Compute agreement, kappa, TPR and TNR and judge fitness.

**A.** Agreement = 86/100 = 0.86. p_e = 0.8 x 0.86 + 0.2 x 0.14 = 0.716. Kappa = (0.86 - 0.716)/(1 - 0.716) ≈ **0.51** (moderate). TPR = 76/80 = 0.95. TNR = 10/20 = **0.50**. The judge passes half of the bad answers, so it is not ready as a safety gate despite 0.86 agreement.

### Q48. Describe the judge error-analysis loop and why it never ends.

**A.** Compare judge and human verdicts, check agreement per class, read disagreements and critiques, find patterns, fix rubric, prompt, anchors or criteria. No prompt fits all audiences, and queries and the judge model change over time.

### Q49. What drives the choice of judge model?

**A.** Requirements, cost and compliance: frontier vs open-weight vs small models; for example PII must be masked before cloud storage under the DPDP Act.

## Adversarial testing

### Q50. Name the six adversarial test families.

**A.** Query perturbation; hard negatives; unanswerable or false-premise queries; version conflicts and distractors; adversarial attacks (prompt injection, poisoning); leakage (PII, tenant data).

### Q51. How should a system respond to "Why is the refund fee ₹500?" when there is no fee?

**A.** Correct the premise rather than assume it is true; for an uncovered topic (interest rate with no such product), say it is not covered or escalate to a human.

### Q52. What are the four generator abilities to test?

**A.** Noise robustness, negative rejection, information integration (multi-hop) and counterfactual robustness (notice one wrong digit).

### Q53. What is "lost in the middle"?

**A.** Answers at the start or end of the context are used more than those in the middle; test by varying the answer position.

### Q54. How should defence against attacks be structured?

**A.** In layers: trusted ingestion, the retrieval layer, then the generation layer.

### Q55. What goes on the final CI/CD scorecard, and what are the options at a gate?

**A.** Context precision, context recall, faithfulness, answer relevancy, judge agreement with humans (about 95% as an example), per-segment scorecards and the adversarial suite. Block the push, or warn and wait for the larger async run.
