# Provenance Guard

A backend attribution system that classifies submitted text as human or AI-generated, scores confidence in that classification, surfaces a transparency label to readers, and handles creator appeals.

CodePath AI201 — Project 4.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Detection Signals](#detection-signals)
- [Confidence Scoring](#confidence-scoring)
- [Transparency Labels](#transparency-labels)
- [Rate Limiting](#rate-limiting)
- [Audit Log](#audit-log)
- [Appeals Workflow](#appeals-workflow)
- [Running the Project](#running-the-project)
- [Known Limitations](#known-limitations)
- [Spec Reflection](#spec-reflection)
- [AI Usage](#ai-usage)

---

## Architecture Overview

A piece of text submitted through `POST /submit` is immediately assigned a `content_id`, then analyzed in parallel by two detection signals: a Groq/LLM semantic detector and a stylometric structural analyzer. Their scores are combined into a single confidence score using a weighted average, which is then mapped to a transparency label. The scores, label, status, timestamp, and `content_id` are stored in a structured audit log, and the API returns the attribution result to the caller.

If the creator disagrees with the classification, they submit a `POST /appeal` with the `content_id` and their reasoning. The system updates the content status to `under_review`, logs the appeal alongside the original decision, and returns a confirmation.

**Submission flow:**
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
                    ↓ (content_id, scores, confidence,
                       label, timestamp, status)
                 [Audit Log]
                    ↓
Response (content_id, attribution, confidence, label)
```

**Appeal flow:**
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

## Detection Signals

### Signal 1 — Groq/LLM (Semantic)

**What it measures:** Overall meaning, coherence, tone, and holistic writing patterns. The model assesses whether the text reads as AI or human-generated based on semantic properties.

**Why it differs between human and AI writing:** AI-generated text tends to be uniformly polished, consistent, and predictable. Human writing includes emotional irregularities, creative risk-taking, and occasional inconsistencies that are difficult for a language model to replicate naturally.

**What it misses:** Heavily edited human writing, AI text that has been significantly rewritten by a human, and non-native English speakers whose formal writing style can closely resemble AI output — the most likely source of false positives on a creative platform.

### Signal 2 — Stylometrics (Structural)

**What it measures:** Three structural properties of the text:
- **Sentence-length variance** — low variance (uniform sentences) is an AI signal
- **Average sentence length** — AI text trends toward longer, more complex sentences
- **Punctuation density** — ratio of punctuation characters to total characters

**Why it differs between human and AI writing:** Human writing shows natural variation and irregularities across these metrics. AI writing trends toward uniformity — similar sentence lengths, consistent structure, and predictable punctuation patterns.

**What it misses:** Short texts (under ~30 words, where variance metrics are unreliable), deliberately simplified or formulaic human writing, and poetry or highly stylized forms where uniform structure is intentional rather than a signal of machine authorship.

---

## Confidence Scoring

Both signals return a 0–1 AI-likelihood score. They are combined using a weighted average giving more weight to the semantic signal:

```
confidence = 0.6 × llm_score + 0.4 × stylometric_score
```

Signal 1 carries more weight because semantic coherence is a richer and more holistic signal than structural statistics alone. Stylometrics provides an independent structural check but is less reliable on short or stylized texts.

**Thresholds:**

| Score range | Attribution |
|---|---|
| `0.75 – 1.00` | likely_ai |
| `0.40 – 0.74` | uncertain |
| `0.00 – 0.39` | likely_human |

**Validation — four test inputs:**

| Input | LLM | Stylo | Combined | Attribution |
|---|---|---|---|---|
| Clearly AI-generated | 0.73 | 0.3438 | 0.5755 | uncertain |
| Clearly human-written | 0.21 | 0.1657 | 0.1923 | likely_human |
| Formal human writing | 0.42 | 0.4556 | 0.4342 | uncertain |
| Borderline (lightly edited) | 0.23 | 0.3981 | 0.2972 | likely_human |

The 0.38 gap between clearly AI (0.58) and clearly human (0.19) demonstrates meaningful score separation. Formal human writing correctly lands in uncertain rather than being flagged as AI — the conservative 0.75 threshold protects human writers whose polished style might otherwise be misclassified.

---

## Transparency Labels

All three label variants the system can return:

| Confidence range | Attribution | Label text |
|---|---|---|
| `0.75 – 1.00` | Likely AI-generated | "Our analysis suggests this content may be AI-generated. If you believe this is incorrect, you can appeal this assessment." |
| `0.40 – 0.74` | Uncertain | "We were unable to determine with confidence whether this content is human or AI-written. If you are the creator, you can appeal this assessment." |
| `0.00 – 0.39` | Likely human-written | "Our analysis found no strong indicators of AI generation in this content." |

Design notes:
- The AI label uses "may be" rather than "is" — probabilistic language, not a verdict
- The AI and uncertain labels both surface the appeal path directly in the label text
- The human label does not mention appeals — no action is needed

---

## Rate Limiting

**Limits:** 10 requests per minute, 100 requests per day per IP address.

**Reasoning:** A legitimate creator submitting their own work would rarely need more than a few submissions per minute — most writing sessions involve one submission, maybe a revision or two. The 10/minute limit comfortably covers normal use while blocking automated flooding. The 100/day limit prevents abuse from scripts cycling through IP addresses slowly. These numbers reflect the usage pattern of an individual writer, not a batch processing system.

**Evidence — 12-request rate limit test:**

```
(.venv) (base) josez@Joses-MacBook-Pro-2 ai201-project4 % for i in $(seq 1 12); do
  curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:5000/submit \
    -H "Content-Type: application/json" \
    -d '{"text": "This is a test submission for rate limit testing purposes only.", "creator_id": "ratelimit-test"}'
done
200
200
200
200
200
200
200
200
200
200
429
429
```

Requests 1–10 return `200`. Requests 11–12 return `429 Too Many Requests`.

---

## Audit Log

Every attribution decision is recorded in `audit_log.json`. Each entry captures: timestamp, content ID, creator ID, attribution result, combined confidence score, both individual signal scores, status, and appeal fields.

Sample output from `GET /log` (4 submissions + 1 appeal):

```json
{
    "entries": [
        {
            "appeal_reasoning": "I wrote this myself from personal experience. I am a non-native English speaker and my writing style may appear more formal than typical.",
            "appeal_timestamp": "2026-07-07T20:36:33.420371+00:00",
            "attribution": "uncertain",
            "confidence": 0.5755,
            "content_id": "20707294-15b9-4b4e-8173-74f8b59300bd",
            "creator_id": "test-user-1",
            "llm_score": 0.73,
            "status": "under_review",
            "stylometric_score": 0.3438,
            "timestamp": "2026-07-07T20:28:37.766269+00:00"
        },
        {
            "appeal_reasoning": null,
            "appeal_timestamp": null,
            "attribution": "likely_human",
            "confidence": 0.1923,
            "content_id": "19cf2440-b90d-4013-9692-d5280a9c27a4",
            "creator_id": "test-user-2",
            "llm_score": 0.21,
            "status": "classified",
            "stylometric_score": 0.1657,
            "timestamp": "2026-07-07T20:29:07.686338+00:00"
        },
        {
            "appeal_reasoning": null,
            "appeal_timestamp": null,
            "attribution": "uncertain",
            "confidence": 0.4342,
            "content_id": "5dd4fde8-d300-4ec4-8c5b-f3a27ee50133",
            "creator_id": "test-user-3",
            "llm_score": 0.42,
            "status": "classified",
            "stylometric_score": 0.4556,
            "timestamp": "2026-07-07T20:29:29.820834+00:00"
        },
        {
            "appeal_reasoning": null,
            "appeal_timestamp": null,
            "attribution": "likely_human",
            "confidence": 0.2972,
            "content_id": "cb9387ab-269e-48da-bfb5-95fc5a00d38b",
            "creator_id": "test-user-4",
            "llm_score": 0.23,
            "status": "classified",
            "stylometric_score": 0.3981,
            "timestamp": "2026-07-07T20:30:10.747128+00:00"
        }
    ]
}
```

---

## Appeals Workflow

Any creator who received a `content_id` from a prior submission can contest the classification.

**Submit an appeal:**

```bash
curl -s -X POST http://127.0.0.1:5000/appeal \
  -H "Content-Type: application/json" \
  -d '{"content_id": "PASTE-CONTENT-ID-HERE", "creator_reasoning": "Your explanation here."}' \
  | python -m json.tool
```

**What happens on receipt:**
1. System verifies the `content_id` exists in the audit log
2. Status updates from `classified` to `under_review`
3. `appeal_reasoning` and `appeal_timestamp` are added to the original log entry
4. Confirmation response is returned to the creator

**What a reviewer sees in the appeal queue** (via `GET /log`): original attribution result, confidence score, both signal scores, the creator's reasoning, and the appeal timestamp — enough context to make an informed re-evaluation.

Automated re-classification is not implemented. Appeals mark content for human review only.

---

## Running the Project

**Install dependencies:**
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

**Environment setup:**
```bash
cp .env.example .env
# Add your GROQ_API_KEY to .env
```

**Start the server:**
```bash
python app.py
```

**Test submission:**
```bash
curl -s -X POST http://127.0.0.1:5000/submit \
  -H "Content-Type: application/json" \
  -d '{"text": "YOUR TEXT HERE", "creator_id": "test-user-1"}' \
  | python -m json.tool
```

**View audit log:**
```bash
curl -s http://127.0.0.1:5000/log | python -m json.tool
```

---

## Known Limitations

**1. Short AI-generated text (under ~100 words):**
The stylometric signal is weak on short texts because sentence-length variance and average sentence length require sufficient sample size to discriminate reliably. Short AI text may score lower than expected on Signal 2, pulling the combined confidence score down into the uncertain zone rather than `likely_ai`. This was observed during testing: the clearly AI-generated test input (43 words) scored `0.58` combined rather than crossing the `0.75` threshold.

**2. Poetry and highly stylized writing:**
Uniform line lengths, sparse punctuation, and deliberate repetition are formal choices in poetry — not AI signals. Both detectors may misread these properties as machine-generated patterns. A poet submitting work in strict form (a villanelle, a haiku sequence, or minimalist prose poetry) is at elevated risk of a false positive from the stylometric signal in particular.

---

## Spec Reflection

**Where the spec helped:** Designing the three transparency label variants in planning.md before writing any code was directly useful. Having the exact label text written down meant the `generate_label()` function had a clear contract to implement against — there was no ambiguity about what text to return at each threshold.

**Where implementation diverged:** The original Signal 2 design used type-token ratio (TTR) as one of the three stylometric metrics. During Milestone 4 testing, TTR proved unreliable on short texts (under ~150 words) because almost every word is unique regardless of whether the text is human or AI-generated at that length. TTR was replaced with average sentence length, which showed better discriminating power on the test inputs. This deviation is worth noting because the planning.md spec describes TTR explicitly.

---

## AI Usage

**Instance 1 — Flask app skeleton and Signal 1:**
Provided the detection signals section and architecture diagram from planning.md and asked for the Flask app skeleton with `POST /submit` stub and the Signal 1 Groq function. The generated function returned the score correctly but used `temperature=1` by default. Revised to `temperature=0` for deterministic output — consistency matters more than variety in a classification pipeline.

**Instance 2 — Signal 2 stylometric function:**
Provided the detection signals and uncertainty representation sections and asked for the stylometric signal function with sentence-length variance, TTR, and punctuation density. The generated normalization ranges were too wide (std_dev ceiling of 15, TTR range of 0–1) producing scores clustered near 0.5 for all inputs. Revised the normalization ranges based on actual metric values observed during debugging, and replaced TTR with average sentence length after confirming TTR was unreliable on short texts.
