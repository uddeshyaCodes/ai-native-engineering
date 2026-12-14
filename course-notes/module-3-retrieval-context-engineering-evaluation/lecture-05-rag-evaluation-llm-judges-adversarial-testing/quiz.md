# Lecture 05: In-Lecture Quizzes

The lecturer showed one Menti question live (at about 1h20, after the precision/recall quadrant) and said the explanation of "0.58" would be given at the end. Stems and options below come from the **Menti deck** (key `alok7juuchh5`, "Quick Check: RAG Evaluation"), in the original order. The deck has three quiz slides; **only Quiz 1 is mentioned in the transcript**, and the transcript gives no audience result. Quizzes 2 and 3 were not discussed in the recording. Menti has no answer field, so the answers are deduced as stated per question.

---

## Quiz 1 - Context precision (shown live at about 1h20)

### Q1. For the query "mera refund kab aayega", the relevant chunks are C12, C40 and C55. The retriever returns this top 5, in order: C31, C12, C40, C09, C18. What is the context precision@5?

1. 0.67
2. 0.83
3. 0.58
4. 0.40

| | |
|---|---|
| **Correct ✓** | **0.58** |

**Confidence:** Stated (the lecturer said "0.58 is the correct answer") and recomputed.
**Live note:** No audience result is given in the transcript.
**Explanation:** Relevant chunks sit at ranks 2 (C12) and 3 (C40). precision@2 = 1/2 = 0.5; precision@3 = 2/3 = 0.667. Context precision@5 = (0.5 + 0.667) / 2 (relevant chunks in the top 5) = **0.583**. The distractors: 0.40 is plain precision@5 (2/5); 0.67 is recall@5 (2/3, since C55 is missing). C55 is never retrieved, so it does not enter the sum.

---

## Quiz 2 - Claim-level faithfulness (not discussed in the transcript)

### Q2. The retrieved context says "Refunds are processed within 7 working days." The answer claims "Refunds take 3 days." How should a claim-level faithfulness check treat this claim?

1. Skipped, because faithfulness only checks claims that have a citation
2. Supported (entailment), because both sentences give a refund timeline
3. Not found (neutral), an extrinsic hallucination that adds unverifiable information
4. Contradicted (contradiction), an intrinsic hallucination that should be logged apart from not-found claims as the worst failure

| | |
|---|---|
| **Correct ✓** | **4. Contradicted (contradiction)** |

**Confidence:** Deduced. The lecturer listed "contradiction" with exactly this example (policy says 7 days, answer says 3) and separately a fabricated ₹50 fee that has "no support found" in the context.
**Explanation:** The answer conflicts with the context, so it is not merely unsupported. Option 1 is wrong because every claim is checked, with or without a citation. Option 2 confuses topic overlap with entailment. Option 3 describes the **₹50 fee** case (nothing in the context to support it), not this one. The terms "intrinsic" and "extrinsic" hallucination and the advice to log contradictions separately are in the Menti option, not in the lecture.

---

## Quiz 3 - Judge calibration (not discussed in the transcript)

### Q3. A policy judge is tested against 100 human-labelled answers (80 human PASS, 20 human FAIL). Results: TP = 76, FN = 4, FP = 10, TN = 10, with PASS as the positive class. Raw agreement is 0.86. Which statement is correct?

1. Agreement is 0.86, so the judge is ready to use as a release gate
2. κ ≈ 0.51 and TNR = 0.95, so the judge catches almost every bad answer
3. κ ≈ 0.86 and TNR = 0.50, so the judge's agreement with humans is almost perfect
4. κ ≈ 0.51 (moderate) and TNR = 0.50. The judge misses half of the bad answers, so it is not yet fit for a safety gate

| | |
|---|---|
| **Correct ✓** | **4** |

**Confidence:** Deduced and recomputed from the lecture's formulae (raw agreement, Cohen's kappa, TPR and TNR).
**Explanation:**

```
raw agreement p_o = (76 + 10) / 100 = 0.86
judge says PASS: 76 + 10 = 86 of 100; humans say PASS: 80 of 100
p_e = (0.80 x 0.86) + (0.20 x 0.14) = 0.688 + 0.028 = 0.716
kappa = (0.86 - 0.716) / (1 - 0.716) = 0.144 / 0.284 = 0.507
TPR = 76 / 80 = 0.95
TNR = 10 / 20 = 0.50   (10 of the 20 bad answers were passed by the judge)
```

The lecturer's guide is kappa above 0.6 = good, above 0.8 = almost perfect, so 0.51 is only moderate. Option 1 trusts raw agreement, which is inflated by the 80/20 class imbalance. Option 2 has the wrong TNR (0.95 is the TPR). Option 3 has the wrong kappa. The "moderate" label and "safety gate" wording come from the Menti option, not from the lecture.

---

## Quick self-check

| Claim | True / False |
|-------|--------------|
| Precision@5 and context precision@5 always give the same value for a given top 5. | False (context precision uses rank) |
| Low context recall means the retriever missed evidence, so fix retrieval rather than the prompt. | True |
| Faithfulness needs a human-written reference answer. | False (it is reference-free) |
| An answer that follows an outdated 2023 policy can still be faithful. | True |
| Faithfulness = supported claims / all claims; 2 of 3 claims supported gives 0.67. | True |
| An answer that is correct by luck but ignores the retrieved chunks is faithful. | False |
| Answer relevancy is computed by asking an LLM to generate questions the answer would answer and comparing them to the original by cosine similarity. | True |
| Binary pass/fail rubrics are preferred over 1 to 10 scales. | True |
| Using the generator's own model family as the judge is recommended. | False (self-preference bias) |
| Cohen's kappa above 0.6 is considered good agreement. | True |
| The lecturer's regression guard: same answer at least 2 out of 3 runs (K = 3). | True |
| A golden set of typical queries is enough before shipping. | False (adversarial suite needed) |
