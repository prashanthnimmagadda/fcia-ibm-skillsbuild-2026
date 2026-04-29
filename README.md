# Fair Credit Intelligence Agent (FCIA)
### IBM SkillsBuild AI Experiential Learning Lab 2026 — Revolutionizing Banking & Financial Services

> **Decision Gatekeeper** archetype · Built on IBM watsonx.ai · Account 3131403-watsonx

---

## What is FCIA?

The Fair Credit Intelligence Agent is a 4-agent AI system that gives credit-invisible Americans — gig workers, freelancers, immigrants — a fair hearing based on what they actually do with money, not just their FICO score.

45 million Americans have no credit score. FCIA uses alternative data (gig income, rent history, utility payments) and IBM Granite 4.0's reasoning to produce ECOA-compliant credit eligibility assessments in seconds.

---

## Live Demo

All agents are deployed on IBM watsonx.ai Prompt Lab, account 3131403-watsonx, Prashanth's sandbox project.

**Eligibility Reasoning Agent (with RAG):**
`https://dataplatform.cloud.ibm.com/wx/prompts/sessions/7d62a635-a3df-4e0b-99ac-17b98c454e8e?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx`

**Live Test Result — Case FCIA-2026-MR002 (Marcus Rivera):**
- Decision: **APPROVE**
- Confidence: **0.85** (above 0.72 HITL threshold)
- Eligibility Score: **100/100**
- DTI: **10.39%**
- HITL Required: **No**
- Policy Source: FCIA_Policy_Corpus.txt (retrieved via FCIA-PolicyCorpus-VectorIndex)

---

## The 4-Agent Pipeline

| Agent | Session | Role |
|---|---|---|
| Document Ingestion Agent | FCIA-DocumentIngestionAgent-Session1 | Extracts structured signals from alternative-data docs |
| Eligibility Reasoning Agent | FCIA-EligibilityReasoningAgent-Session1 | ECOA-compliant credit assessment with RAG grounding |
| Orchestrator Agent | FCIA-OrchestratorAgent-Session1 | Routes decisions: auto-approve or HITL escalation |
| Underwriter Support Agent | FCIA-UnderwriterSupportAgent-Session1 | Generates Sandra's plain-English decision brief |

**HITL Gate:** confidence < 0.72 → auto-escalate to human underwriter Sandra  
**RAG:** FCIA-PolicyCorpus-VectorIndex (ID: 019dd3cc) · ibm/granite-embedding-278m-multilingual · Top K 3

---

## IBM Technology Stack

| Component | Detail |
|---|---|
| **Foundation Model** | IBM Granite 4.0-H-Small (`granite-4-h-small`) |
| **Platform** | IBM watsonx.ai — Prompt Lab (us-south / Dallas) |
| **RAG Vector Index** | FCIA-PolicyCorpus-VectorIndex · 7 ECOA policy sections |
| **Governance** | watsonx.governance — bias monitoring, audit trail |
| **Orchestration** | watsonx Orchestrate (au-syd) — production integration path |
| **Storage** | IBM Cloudant + Cloud Object Storage |
| **NLU** | Watson NLU — entity extraction from documents |

---

## Repository Contents

| File | Description |
|---|---|
| `FCIA_Pitch_Deck.pptx` | 10-slide pitch deck — Decision Gatekeeper framework |
| `Final_Problem_Solution_Statement.md` | ≤500-word problem & solution statement for submission |
| `Final_Technology_Statement.md` | ≤500-word technology statement for submission |
| `Week6_Build_Progress.docx` | Week 6 build progress report — portal-only implementation |
| `FCIA_Policy_Corpus.txt` | 6KB ECOA-compliant policy corpus (7 sections, 7 rules) |
| `FCIA_Demo_Instructions.md` | Step-by-step live demo instructions (portal-based) |
| `FCIA_Video_Script.md` | Full 3-minute video script with timestamps |

---

## ECOA Compliance

FCIA enforces ECOA compliance at the system-prompt level:

- **ECOA-001** — Gig and freelance income treated equal to salaried income
- **ALT-DATA-001** — Minimum 6 months alternative data required for standalone assessment
- **ALT-DATA-003** — Exactly 3 sources triggers HITL review
- **INCOME-VAR-01** — Use 12-month median (not mean) when income CV > 0.30
- **INCOME-VAR-02** — CV > 0.40 flags `income_irregular`, requires HITL
- **RENT-PAY-01** — 24+ months on-time rent treated as instalment tradeline
- **DOC-QUAL-01** — OCR confidence < 0.85 requires `doc_quality_low` flag

No agent infers or extracts race, gender, national origin, religion, marital status, age, or public assistance status.

---

## Project Details

- **Program:** IBM SkillsBuild AI Experiential Learning Lab 2026
- **Theme:** Revolutionizing Banking & Financial Services
- **Participant:** Prashanth Nimmagadda (prashi91@gmail.com)
- **IBM Account:** 3131403-watsonx
- **Region:** us-south (Dallas) + au-syd (Sydney)
- **Build Verified:** April 27, 2026

---

*Built on IBM watsonx.ai · Granite 4.0-H-Small · No API keys stored in this repository*
