# Fair Credit Intelligence Agent (FCIA)
## Technology Statement
**IBM SkillsBuild AI Experiential Learning Lab 2026 — Revolutionizing Banking & Financial Services**
**Account:** 3131403-watsonx | **Region:** Dallas (us-south) + Sydney (au-syd)

---

## IBM Technology Stack

### Core AI Platform: IBM watsonx.ai
All four FCIA agents are built and deployed on IBM watsonx.ai (dataplatform.cloud.ibm.com), account 3131403-watsonx, Dallas region (us-south). The Prompt Lab hosts all agent sessions, and model inference runs through the Watson Machine Learning API at `https://us-south.ml.cloud.ibm.com`.

**Foundation Model: IBM Granite 4.0-H-Small (granite-4-h-small)**
The primary reasoning model across all four agents. Granite 4.0-H-Small supports RAG, function calling, and multi-turn dialogue — capabilities exercised by the Document Ingestion Agent (JSON extraction), Eligibility Reasoning Agent (confidence scoring with RAG grounding), Underwriter Support Agent (decision brief generation), and Orchestrator (routing with audit trail).

### Multi-Agent Architecture: Four Deployed Agents

**1. FCIA-DocumentIngestionAgent-Session1**
Extracts structured alternative-data signals from bank statements, gig platform earnings, utility bills, and rental records. Outputs ECOA-compliant JSON: income sources, 6-month monthly income array, coefficient of variation (CV), income stability label, recurring payments, and document quality score.

**2. FCIA-EligibilityReasoningAgent-Session1**
Applies underwriting logic to the Document Ingestion Agent's JSON output. Produces: eligibility decision (APPROVE / CONDITIONAL_APPROVE / DECLINE), confidence score (0.0–1.0), HITL flags, and plain-English rationale. HITL threshold: confidence < 0.72 or any flag from [thin_file, income_irregular, doc_quality_low, policy_ambiguous]. Grounded by FCIA-PolicyCorpus-VectorIndex at inference time.

**3. FCIA-OrchestratorAgent-Session1**
Coordinates the end-to-end workflow: autonomous approval if confidence >= 0.72 with no flags; HITL escalation if flags are present; resubmission request if doc quality < 0.50. Generates audit trail entries with case_id, timestamp, routing_decision, and final_status.

**4. FCIA-UnderwriterSupportAgent-Session1**
Generates Sandra's Underwriter Decision Brief: applicant summary, key data points for/against approval, HITL checklist tied to specific flags, plain-English rationale, and recommended next steps supporting ECOA-defensible human review.

### RAG: FCIA-PolicyCorpus-VectorIndex
Embedding model: ibm/granite-embedding-278m-multilingual. Chunk size 2000 / overlap 200 / Top K 3. Source: FCIA_Policy_Corpus.txt (7 sections covering ECOA rules, income stability, document quality, HITL escalation, audit trail, eligibility scoring, privacy). Attached directly to the Eligibility Reasoning Agent in Prompt Lab.

### Supporting IBM Services

| Service | Instance | Region | Role |
|---|---|---|---|
| watsonx Orchestrate | watsonx-Hackathon Orchestrate | au-syd | Multi-agent workflow coordination |
| watsonx.governance | watsonx-Hackathon GOV | us-south | Fairness monitoring, bias detection |
| Watson NLU | watsonx-Hackathon NLU | us-south | Entity extraction from documents |
| IBM Cloudant | watsonx-Hackathon Cloudant | us-south | Case record persistence |
| Cloud Object Storage | watsonx-Hackathon COS | global | Raw document staging |

### Governance and Compliance
ECOA compliance is enforced at the agent system-prompt level — no agent extracts or inferences race, gender, national origin, religion, marital status, age, or public assistance status. watsonx.governance Evaluation Studio monitors outputs for fairness and explainability. Every decision includes an audit trail meeting regulatory explainability standards.

### Why IBM Granite
Granite was chosen because: (1) it is purpose-built for enterprise financial reasoning; (2) it supports structured JSON output natively, critical for agent-to-agent handoffs; (3) it runs natively on watsonx.ai; and (4) IBM's responsible AI commitments align with the ECOA fairness requirements at the core of this use case.

---

*All services verified live on IBM Cloud account 3131403-watsonx, April 27, 2026. All four agent sessions active in Prashanth's sandbox project on watsonx.ai.*
