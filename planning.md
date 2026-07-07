# Provenance Guard — Planning Document

> Written before implementation. Updated before any stretch features are started.

---

## Milestone 1: Architecture

### Architecture Narrative

A poem submitted through `POST /submit` is immediately assigned a `content_id`, then analyzed by both a Groq/LLM semantic detector and a stylometric analyzer. Their scores are combined into a single confidence score, which is translated into a transparency label for readers. The scores, label, status, timestamp, and `content_id` are stored in the audit log, and the API returns the attribution result to the caller. If the creator submits a `POST /appeal` with the `content_id` and their reasoning, the status is updated to `under_review` and logged alongside the original decision.

---

### Architecture Diagram

**Flow 1 — Submission**

```
POST /submit
    ↓ (text, creator_id)
[Generate content_id]
    ↓ (content_id, text)
 ┌─────────────────────────┬─────────────────────────┐
 ↓ (text)                  ↓ (text)
[Signal 1: Groq/LLM]      [Signal 2: Stylometrics]
    ↓ (score_1)               ↓ (score_2)
     └──────────────┬──────────────┘
                    ↓ (score_1, score_2)
            [Confidence Scorer]
                    ↓ (combined_score)
             [Label Generator]
                    ↓ (label_text)
                    ↓ (content_id, scores, confidence,
                       label, timestamp, status)
                 [Audit Log]
                    ↓
Response (content_id, attribution, confidence, label)
```

**Flow 2 — Appeal**

```
POST /appeal
    ↓ (content_id, creator_reasoning)
        [Lookup content_id]
                    ↓
     [Update status → under_review]
                    ↓ (content_id, creator_reasoning,
                       original decision, new status,
                       timestamp)
                [Audit Log]
                    ↓
Response (content_id, status, confirmation)
```

---

### Detection Signals

**Signal 1 — Groq/LLM (Semantic)**

- **What it measures:** Overall meaning, coherence, tone, and holistic writing patterns.
- **Why it differs between human and AI writing:** AI-generated text tends to be uniformly polished, consistent, and predictable. Human writing includes emotional irregularities, creative risk-taking, and occasional inconsistencies that are difficult for a language model to replicate naturally.
- **Blind spots:** Heavily edited human writing, AI text that has been significantly rewritten by a human, and non-native English speakers whose formal writing style can closely resemble AI output — the most likely source of false positives on a creative platform.

**Signal 2 — Stylometrics (Structural)**

- **What it measures:** Structural properties of the text — sentence-length variance, type-token ratio (vocabulary diversity), and punctuation density.
- **Why it differs between human and AI writing:** Human writing shows natural variation and irregularities across these metrics. AI writing trends toward uniformity: similar sentence lengths, consistent vocabulary reuse, and predictable punctuation patterns.
- **Blind spots:** Short texts (under ~150 words, where variance metrics are unreliable), deliberately simplified or formulaic human writing, and poetry or highly stylized forms where uniform structure is intentional — not a signal of machine authorship.

---

### False Positive Scenario

The most likely false positive occurs when a human writes in a very polished, structured, or formulaic style that resembles AI-generated text. In this case, both signals may produce moderately high AI scores, resulting in a confidence score around 0.70–0.80. The transparency label would state that the content is "Likely AI-generated" rather than making a definitive claim. If the creator disagrees, they can submit a `POST /appeal` with the `content_id` and an explanation of their writing process. The system then changes the content status to `under_review`, records the appeal in the audit log, and surfaces the reasoning for manual review.

> **Design implication:** The threshold for "Likely AI-generated" sits above 0.70, not at 0.50. A distinct "Uncertain" zone exists below that threshold to avoid false definitive verdicts.

---

### API Surface

| Method | Path | Accepts | Returns |
|--------|------|---------|---------|
| `POST` | `/submit` | `text`, `creator_id` | `content_id`, attribution, confidence, label |
| `POST` | `/appeal` | `content_id`, `creator_reasoning` | `content_id`, updated status, confirmation |
| `GET`  | `/log` | — | Most recent audit log entries as JSON |

---

## Milestone 2: Specification

### Detection Signals & Combination Method

**Signal 1 — Groq/LLM (Semantic)**
- Output: a score from 0–1 representing AI-likelihood based on semantic coherence, tone, and writing patterns. Returned as a float, e.g. `0.82`.

**Signal 2 — Stylometrics (Structural)**
- Output: a score from 0–1 representing AI-likelihood based on sentence-length variance, type-token ratio, and punctuation density. Returned as a float, e.g. `0.61`.

**Combination method — weighted average:**

```
combined_score = 0.6 × score_1 + 0.4 × score_2
```

Signal 1 (LLM) receives slightly more weight because semantic coherence is a richer and more holistic signal than structural statistics alone. Stylometrics provides an independent structural check but is less reliable on short or stylized texts.

---

### Uncertainty Representation

| Score range | Interpretation |
|-------------|----------------|
| `0.00–0.39` | Likely human-written |
| `0.40–0.74` | Uncertain — insufficient evidence for a strong determination |
| `0.75–1.00` | Likely AI-generated |

**What a score of 0.60 means:** both signals show some AI-like patterns, but not strongly enough to make a confident determination. The system acknowledges the ambiguity rather than forcing a verdict.

**Why 0.75, not 0.60, as the AI threshold:** false positives (labeling a human's work as AI) are worse than false negatives on a creative platform. A higher threshold gives more protection to human writers whose polished or formal style might otherwise be misclassified. Any score below 0.75 lands in the uncertain zone and surfaces the appeal path.

---

### Transparency Label Variants

**High-confidence AI (`score ≥ 0.75`):**
> "Our analysis suggests this content may be AI-generated. If you believe this is incorrect, you can appeal this assessment."

**Uncertain (`score 0.40–0.74`):**
> "We were unable to determine with confidence whether this content is human or AI-written. If you are the creator, you can appeal this assessment."

**High-confidence human (`score < 0.40`):**
> "Our analysis found no strong indicators of AI generation in this content."

*Design notes:*
- The AI label uses "may be" rather than "is" — probabilistic language, not a verdict.
- The AI and uncertain labels both surface the appeal path in the label text itself.
- The human label does not mention appeals — no action is needed and surfacing it would create unnecessary anxiety.

---

### Appeals Workflow

- **Who can appeal:** any creator who submitted content and received a `content_id`.
- **What they provide:** `content_id` and `creator_reasoning` (free-text explanation of their writing process or why the classification is incorrect).
- **What the system does on receipt:**
  1. Verifies the `content_id` exists in the audit log.
  2. Updates the content status from `classified` to `under_review`.
  3. Logs the appeal alongside the original decision — same audit entry, with `appeal_reasoning` and `appeal_timestamp` fields added.
  4. Returns a confirmation response to the creator.
- **What a human reviewer sees in the appeal queue:** `content_id`, original attribution result, original confidence score, both individual signal scores, the creator's reasoning, and the timestamp of the appeal. Enough context to make an informed re-evaluation without re-running the pipeline.
- **Automated re-classification:** not implemented. The appeal marks the content for human review only.

---

### Anticipated Edge Cases

1. **Very short text (under ~150 words):** stylometric variance metrics are statistically unreliable at this length — sentence-length variance and type-token ratio both require sufficient sample size to be meaningful. The system should return an uncertain label regardless of the LLM score, and note the limitation.

2. **Poetry or highly stylized writing:** uniform line lengths, sparse punctuation, and deliberate repetition are formal choices — not AI signals. Both detectors may misread these properties as machine-generated patterns. A poet submitting work in strict form (e.g. a villanelle or a haiku sequence) is at high risk of a false positive from the stylometric signal in particular.

---

## Milestone 2: AI Tool Plan

### M3 — Submission Endpoint + Signal 1
- **Spec sections to provide:** Detection Signals & Combination Method + Architecture Diagram (Flow 1).
- **What to ask for:** Flask app skeleton with `POST /submit` route stub; Signal 1 function that calls Groq and returns a 0–1 semantic AI-likelihood score; basic audit log setup writing a structured JSON entry per submission; `GET /log` endpoint returning recent entries.
- **How to verify:** Call the function directly with the four Milestone 4 test inputs (clearly AI, clearly human, two borderline) and inspect the raw scores before wiring into the endpoint. Confirm the route returns `content_id`, attribution, confidence placeholder, and label placeholder. Confirm a structured entry appears in the log after each call.

### M4 — Signal 2 + Confidence Scoring
- **Spec sections to provide:** Detection Signals & Combination Method + Uncertainty Representation + Architecture Diagram (Flow 1).
- **What to ask for:** Stylometric signal function computing sentence-length variance, type-token ratio, and punctuation density, returning a 0–1 score; confidence scoring logic implementing `combined_score = 0.6 × score_1 + 0.4 × score_2`; updated audit log capturing both individual signal scores alongside the combined score.
- **How to verify:** Test with all four inputs — clearly AI-generated text should score noticeably higher than clearly human-written text. Print both signal scores separately to identify which one misbehaves if combined scores don't match intuition. Confirm audit log entries now include `llm_score`, `stylometric_score`, and `confidence`.

### M5 — Production Layer
- **Spec sections to provide:** Transparency Label Variants + Appeals Workflow + Architecture Diagram (Flow 2).
- **What to ask for:** Label generation function mapping confidence score to the correct label text using the three thresholds (< 0.40, 0.40–0.74, ≥ 0.75); `POST /appeal` endpoint implementing the four-step appeals workflow; Flask-Limiter setup on the submit endpoint.
- **How to verify:** Submit inputs at each confidence zone and confirm all three label variants are reachable. Test the appeal endpoint with a `content_id` from a prior submission and confirm `GET /log` shows `status: under_review` and `appeal_reasoning` populated. Run the 12-request rate limit test and confirm 429s after request 10.

---

## Stretch Features

> *Update this section in planning.md before starting any stretch feature.*

<!-- Document any stretch features attempted here, including updated architecture if needed. -->
