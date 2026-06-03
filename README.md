# Fair Credit Intelligence Agent (FCIA)

**IBM SkillsBuild AI Experiential Learning Lab 2026 — Revolutionizing Banking & Financial Services**

A 4-agent AI system that gives credit-invisible Americans a fair hearing based on what they actually do with money, not a FICO score.

> **Competition Result: 18.2 / 20 — Strong Finalist**
> Perfect scores (5/5) on Completeness & Feasibility and Effectiveness & Efficiency.
> Jury feedback: *"a highly feasible, innovative, and well-designed multi-agent credit assessment solution."*

---

## The Problem

45 million Americans have no credit score. Gig workers, freelancers, and recent immigrants earn real income and pay bills on time, but traditional credit scoring ignores all of it. When they apply for credit, they get declined automatically — not because they're risky, but because the data doesn't exist in the right format.

FCIA uses alternative financial data (gig platform earnings, rent history, utility payments) and IBM Granite 4.0 to produce ECOA-compliant credit eligibility decisions in under 30 seconds.

---

## What Was Built

Four AI agents running on IBM watsonx.ai Prompt Lab, connected by a RAG vector index grounded on an ECOA policy corpus.

**IBM watsonx.ai account:** 3131403-watsonx  
**Project:** Prashanth's sandbox (`f4f86cdc-64d1-4373-ac72-d7233f0721e3`)  
**Region:** us-south (Dallas)  
**Model:** IBM Granite 4.0-H-Small (`granite-4-h-small`) — used by all 4 agents  
**RAG index:** FCIA-PolicyCorpus-VectorIndex (`019dd3cc`) — `ibm/granite-embedding-278m-multilingual`, Top K 3

---

## The 4-Agent Pipeline

```
Applicant Data
      │
      ▼
┌─────────────────────────────┐
│  Agent 1: Document Ingestion │  Parses alternative-data docs.
│  Computes income CV, DTI,   │  Outputs structured JSON.
│  doc quality, stability     │
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  Agent 2: Eligibility       │  Applies ECOA policy rules via RAG.
│  Reasoning (+ RAG)          │  Outputs: recommendation, confidence,
│                             │  eligibility score, policy citations.
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│  Agent 3: Orchestrator      │  confidence ≥ 0.72 → auto-approve
│                             │  confidence < 0.72 → HITL escalation
│                             │  Writes full audit trail.
└─────────────┬───────────────┘
              │
    ┌─────────┴──────────┐
    ▼                    ▼
APPROVED           HITL Escalation
                         │
                         ▼
              ┌──────────────────────┐
              │  Agent 4: Underwriter │  Generates structured brief
              │  Support              │  for human reviewer Sandra.
              └──────────────────────┘
```

**HITL threshold:** confidence < 0.72 triggers escalation to Sandra (human underwriter)

---

## Agent Sessions

| Agent | Session Name | Session URL |
|---|---|---|
| Document Ingestion | FCIA-DocumentIngestionAgent-Session1 | [Open](https://dataplatform.cloud.ibm.com/wx/prompts/sessions/019dd076-1776-71b5-8745-f35e33f86628?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx) |
| Eligibility Reasoning (RAG) | FCIA-EligibilityReasoningAgent-Session1 | [Open](https://dataplatform.cloud.ibm.com/wx/prompts/sessions/7d62a635-a3df-4e0b-99ac-17b98c454e8e?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx) |
| Orchestrator | FCIA-OrchestratorAgent-Session1 | [Open](https://dataplatform.cloud.ibm.com/wx/prompts/sessions/019dd077-e019-728b-b6b7-b6a071c65c30?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx) |
| Underwriter Support | FCIA-UnderwriterSupportAgent-Session1 | [Open](https://dataplatform.cloud.ibm.com/wx/prompts/sessions/f6b0711f-c5a4-4615-aabe-c3802490bd13?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx) |

> Sessions require login to the 3131403-watsonx IBM Cloud account. See the video demo for a full live run.

---

## Verified Live Demo Results

**Case FCIA-2026-MR002 — Marcus Rivera (auto-approve path)**

| Field | Value |
|---|---|
| Agent 1 output | income_cv: 0.05, doc_quality_score: 0.93, income_stability: stable |
| Agent 2 output | APPROVE, confidence: 0.92, eligibility: 100, DTI: 10.72% |
| Agent 3 output | routing_decision: AUTONOMOUS_APPROVAL, hitl_flags: [], final_status: Approved, audit trail generated |
| Policy source | FCIA_Policy_Corpus.txt (via RAG retrieval) |

**Case FCIA-2026-SR003 — Sofia Rodriguez (HITL path)**

| Field | Value |
|---|---|
| Flags | income_irregular (CV 0.43), thin_file (2 sources) |
| Agent 3 output | HITL_ESCALATION, assigned_reviewer: Sandra |
| Agent 4 output | Full decision brief with 6-item review checklist for Sandra |

---

## ECOA Policy Rules

Seven rules encoded in `FCIA_Policy_Corpus.txt` and enforced at the system-prompt level:

| Rule | Description |
|---|---|
| ECOA-001 | Gig and freelance income treated equal to salaried income |
| ALT-DATA-001 | Minimum 6 months alternative data required for standalone assessment |
| ALT-DATA-003 | Exactly 3 sources triggers HITL review |
| INCOME-VAR-01 | Use 12-month median (not mean) when income CV > 0.30 |
| INCOME-VAR-02 | CV > 0.40 flags `income_irregular`, requires HITL |
| RENT-PAY-01 | 24+ months on-time rent treated as instalment tradeline |
| DOC-QUAL-01 | OCR confidence < 0.85 requires `doc_quality_low` flag |

No agent infers race, gender, national origin, religion, marital status, age, or public assistance status.

---

## Repository Contents

```
fcia-ibm-skillsbuild-2026/
├── README.md                          This file
├── FCIA_Policy_Corpus.txt             ECOA policy corpus — 7 sections, the RAG knowledge base
└── agent_prompts/
    ├── 01_document_ingestion.md       System prompt + verified output for Agent 1
    ├── 02_eligibility_reasoning.md    System prompt + verified output for Agent 2
    ├── 03_orchestrator.md             System prompt + verified outputs (approve + HITL)
    └── 04_underwriter_support.md      System prompt + verified output for Agent 4
```

---

## IBM Technology Stack

| Component | What was used |
|---|---|
| Foundation model | IBM Granite 4.0-H-Small (`granite-4-h-small`) |
| Platform | IBM watsonx.ai Prompt Lab |
| RAG | watsonx.ai Vector Index — `ibm/granite-embedding-278m-multilingual` |
| Knowledge base | FCIA_Policy_Corpus.txt (7 ECOA policy sections, ~6KB) |
| Region | us-south (Dallas) |

---

*IBM SkillsBuild AI Experiential Learning Lab 2026 · Revolutionizing Banking & Financial Services · No API keys stored in this repository*
