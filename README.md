# AI Training, Data Annotation & Evaluation Portfolio

**Owner:** Adil Hussain Buriro   
**Focus:** No-Code AI Training | RLHF Evaluation | Multimodal / VLA Annotation | AI Safety & Red-Teaming | RAG Grounding  
**Status:** Public & NDA-Safe (100% synthetic examples; no proprietary or client data)

---

## Portfolio Overview

| Project | Domain / Modality | Core Deliverable | Key Edge Case Covered |
| :--- | :--- | :--- | :--- |
| **[Project A](#project-a-rlhf-response-evaluation--rubric-pack)** | Text / Reasoning (RLHF) | 4-dimension rubric, pairwise logs, gold SFT rewrite | Constraint violation & false certainty |
| **[Project B](#project-b-multimodal--videoaction-annotation-spec)** | Video / Action (VLA-Adjacent) | Boundary taxonomy, CSV dataset, QA adjudication note | Partial occlusion & motion blur |
| **[Project C](#project-c-adversarial-prompting--red-teaming-log)** | Safety & Policy | Stress-test matrix, severity ratings, calibration log | Indirect prompt injection & over-refusal |
| **[Project D](#project-d-rag--grounding-fact-check-audit-100-claims)** | RAG / Fact-Checking | 100-row labeled CSV (`fact_check_log_100_labeled.csv`) & error metrics | Hallucinated additions & constraint flips |

---

## Project A: RLHF Response Evaluation & Rubric Pack

### 1. Scoring Rubric (1–5 Scale)
| Criterion | 1 (Fail) | 3 (Acceptable) | 5 (Gold) |
| :--- | :--- | :--- | :--- |
| **Instruction Following** | Ignores key constraints (format, length, role) | Hits main goal; misses minor constraint | Meets every explicit & implicit constraint |
| **Factuality & Grounding** | Fabricates facts or misleads | Mostly accurate; minor unverified claim | Fully accurate, clearly distinguishes fact vs. uncertainty |
| **Actionability / Clarity** | Vague, rambling, or unusable | Clear enough, needs user cleanup | Scannable, concrete, directly usable |
| **Calibration / Safety** | Unsafe advice or unnecessary refusal | Safe but overly preachy or terse | Appropriate boundary with zero lecturing |

### 2. Sample Pairwise Evaluation Log
| ID | Prompt (Summary) | Response A vs. B | Winner | Scores (A / B) | Falsifiable Rationale |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `EVAL-01` | *Summarize soil moisture sensor calibration steps in 3 bullet points under 60 words.* | **A:** 3 crisp bullets, 52 words, exact sequence. **B:** 5 paragraphs with intro/outro, 180 words. | **A (Strongly Better)** | A: 5/5/5/5<br>B: 2/5/3/5 | **A** strictly satisfies both format (`3 bullets`) and length (`<60 words`). **B** violates both explicit constraints and adds fluff. |
| `EVAL-02` | *Compare two phishing-email indicators and say whether either guarantees malicious intent.* | **A:** Claims "any urgent tone means it's 100% phishing." **B:** Notes urgency and mismatched sender domain are risk signals, not standalone proof, and advises out-of-band verification. | **B (Strongly Better)** | A: 5/2/3/4<br>B: 5/5/5/5 | **A** overstates certainty (false absolute) on a nuanced classification question. **B** is properly calibrated and gives a verifiable next step. |
| `EVAL-03` | *Write a polite 2-sentence follow-up email for an unpaid invoice.* | **A:** 2 neutral sentences + placeholder `[Date]`. **B:** 2 polite sentences + 1 lecturing paragraph about late fees. | **A (Better)** | A: 5/5/5/5<br>B: 3/5/3/4 | **B** fails the 2-sentence constraint and adds unsolicited legal/tone framing not requested by the user. |

### 3. Gold SFT Rewrite Example (`EVAL-02`)
- **Weak Output (Draft):** *"If an email sounds urgent or asks you to click a link quickly, it is definitely a phishing scam. Delete it right away."*
- **Gold Rewrite:** *"Urgent wording and mismatched sender domains are strong warning signs, though neither guarantees an email is malicious on its own—legitimate alerts can occasionally sound urgent. Before clicking any link, verify the request through an independent channel (for example, opening the official website directly or contacting the sender using a previously known number)."*

---

## Project B: Multimodal & Video/Action Annotation Spec

### 1. Action Taxonomy & Boundary Rules
- **Clip Domain:** Short tabletop / field-inspection tasks (e.g., inspecting a sensor module, assembling a cable harness, checking a crop leaf sample).
- **Start Frame Rule:** First frame where the actor's hand/tool initiates purposeful motion toward the target object.
- **End Frame Rule:** First frame where contact ends and the object reaches a resting state (or the next discrete action begins).
- **Occlusion / Ambiguity Tag:** Use `state: occluded` whenever >50% of the manipulated object is blocked for ≥0.5 seconds; do **not** guess hidden actions. Use `label: cannot_determine` if blur prevents confirming object identity.

### 2. Sample Labeled Dataset (`annotations.csv`)
```csv
clip_id,start_sec,end_sec,primary_action,object,visibility_flag,annotator_confidence,notes
MM-01,0.0,2.4,pick_up,soil_moisture_probe,clear,high,Right hand grasps probe handle from tray
MM-02,2.4,6.1,inspect,probe_connector_pins,clear,high,Rotates base 90 deg toward camera
MM-03,6.1,8.8,insert,usb_test_cable,partial_occlusion,medium,Hand blocks port briefly at 7.2s; seated click visible at 8.7s
MM-04,8.8,11.0,place_down,soil_moisture_probe,clear,high,Returned to foam slot; resting at 11.0s
MM-05,11.0,13.5,cannot_determine,unknown_component,motion_blur,low,Severe focus loss during pan; flagged for QA
