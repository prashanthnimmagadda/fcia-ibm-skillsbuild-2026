# FCIA Live Demo Instructions
## Fair Credit Intelligence Agent — Step-by-Step Portal Demo
**IBM watsonx.ai | Account: 3131403-watsonx | All steps run in the browser**

---

## Before You Start

- Browser: any modern browser
- URL: https://dataplatform.cloud.ibm.com
- Account: 3131403-watsonx (us-south / Dallas)
- No software to install. No credentials to paste. Everything runs in the portal.
- Estimated demo time: 8–12 minutes for the full 4-agent pipeline

---

## Step 1 — Sign In and Open Your Project

1. Go to **https://dataplatform.cloud.ibm.com**
2. Sign in with your IBM Cloud credentials (account 3131403-watsonx)
3. You should see: **IBM watsonx | 3131403-watsonx | Dallas**
4. Click **Projects** in the left navigation
5. Click **Prashanth's sandbox** to open the project

> **What to show:** The project dashboard with the IBM watsonx header confirming account and region. This proves the live IBM environment is active.

---

## Step 2 — Verify the RAG Vector Index

1. In the left navigation, click **Vector Indexes** (or search "vector" in the nav)
2. You should see **FCIA-PolicyCorpus-VectorIndex** listed with status **Ready**
3. Click into it to show: embedding model `ibm/granite-embedding-278m-multilingual`, chunk size 2000, Top K 3
4. The source document is **FCIA_Policy_Corpus.txt** — the 7-section ECOA policy corpus

> **What to say:** "This is the AI's policy brain. Every eligibility decision gets grounded against this corpus — ECOA rules, income stability criteria, HITL escalation thresholds."

---

## Step 3 — Document Ingestion Agent (Agent 1 of 4)

1. In the left navigation, click **Prompt Lab**
2. Open the session **FCIA-DocumentIngestionAgent-Session1** (URL in Quick Reference below)
3. Click **Edit** to enter input mode
4. Confirm the model shown is `granite-4-h-small`
5. In the chat input, paste the following Marcus Rivera profile **as a single block** — do NOT press Enter between lines or the chat will send prematurely:

```
Applicant: Marcus Rivera | Case ID: FCIA-2026-MR002 | Income sources: Uber (primary), Upwork (secondary) | Monthly income (last 6 months): $3,200 | $3,100 | $2,950 | $3,400 | $3,150 | $3,050 | Recurring payments: Rent $850/mo (24 months on-time), phone $65/mo, utilities $120/mo | Missed payments: 0 | Document quality: Bank statement OCR confidence 0.91, Uber export confidence 0.95 | Alternative data sources: 4 (bank statements, Uber earnings, utility bills, rent records)
```

> ⚠️ **Input tip:** Prompt Lab sends on Enter. Paste the single-line version above and click the blue **Send** button — do not press Enter to send.

6. Click the blue **Send** button and wait for the response
6. Confirm the output contains:
   - `income_stability: "stable"` (or similar)
   - `cv` (coefficient of variation) below 0.30
   - `document_quality_score` above 0.85
   - Structured JSON or structured text ready to hand to the next agent

> **What to say:** "Agent 1 has parsed Marcus's alternative data — 4 document sources, consistent income over 6 months, zero missed payments. This is the evidence that a FICO score never sees."

---

## Step 4 — Eligibility Reasoning Agent with RAG (Agent 2 of 4)

> ⚠️ **CRITICAL — Do this before you type anything:**
> The RAG vector index uses a time-limited auth token. If the session has been idle, the token will have expired. **Refresh the Eligibility Reasoning Agent page before sending any input** (F5 or Cmd+R). The RAG chip stays attached after refresh. If you skip this and send input first, you will get `{"error":{"message":"\"Unauthorized host\""}}` as the response instead of an eligibility decision. The fix is the same — refresh the page — but it's cleaner to do it proactively.

1. Open the session **FCIA-EligibilityReasoningAgent-Session1** (URL in Quick Reference below)
2. **Refresh the page** (F5 / Cmd+R) before interacting
3. Click **Edit** to enter input mode
4. Confirm the RAG grounding chip **FCIA-PolicyCorpus-Ve...** is visible at the bottom of the chat input (looks like a small tag/chip with the vector index name)
   - If the chip is not visible after refresh: click the stacked-papers icon at the bottom-left of the chat input → select **FCIA-PolicyCorpus-Ve...** from the dropdown → it attaches as a chip
5. Copy the Document Ingestion Agent's structured output from Step 3
6. Paste it into the chat and click **Send**
7. Confirm the response contains:
   - `recommendation: APPROVE` (or CONDITIONAL_APPROVE or DECLINE)
   - `confidence: 0.92` (or similar value ≥ 0.72 for this case)
   - `hitl_required: false`
   - `eligibility_score: 100/100`
   - `dti: 10.72%`
   - Policy citations referencing FCIA_Policy_Corpus.txt

> **What to say:** "Agent 2 applied ECOA policy rules from our vector index to Marcus's profile. Confidence 0.92 — well above the 0.72 HITL threshold — so this case qualifies for autonomous approval. DTI is 10.72%, well within limits."

> **Key demo moment:** Point to the policy source citation. "The AI didn't make this up — it retrieved these rules from our ECOA policy corpus and applied them explicitly."

---

## Step 5 — Orchestrator Agent (Agent 3 of 4)

1. Open the session **FCIA-OrchestratorAgent-Session1**
2. Paste the Eligibility Reasoning Agent's output from Step 4 into the chat
3. Add context: "Case FCIA-2026-MR002. Eligibility assessment complete. Route this case."
4. Click **Send**
5. Confirm the routing output:
   - Routing decision: **AUTONOMOUS_APPROVAL** (confidence ≥ 0.72, no HITL flags)
   - Audit trail entry with `case_id`, `timestamp`, `routing_decision: AUTONOMOUS_APPROVAL`, `final_status: APPROVED`

> **What to say:** "The Orchestrator sees confidence 0.85 with no flags — no thin_file, no income_irregular, clean documents. Marcus's case routes to autonomous approval. Every step is logged in the audit trail for ECOA compliance."

---

## Step 6 — Underwriter Support Agent: HITL Demo (Agent 4 of 4)

*This step demonstrates what happens when a case does NOT auto-approve. Use a different applicant profile.*

1. Open the session **FCIA-UnderwriterSupportAgent-Session1**
2. Paste this HITL-flagged case into the chat:

```
Case ID: FCIA-2026-SR003 | Applicant: Sofia Rodriguez
Assessment result: CONDITIONAL_APPROVE | Confidence: 0.61 (below 0.72 threshold)
HITL flags: income_irregular (CV = 0.43), thin_file (only 2 alternative data sources)
Income: Freelance design work, monthly range $1,200–$4,800 over 8 months
Recurring payments: Rent $650/mo (18 months on-time), no other tradelines
DTI: 28.4%
Route: HITL escalation to Sandra (human underwriter)
```

3. Click **Send**
4. Confirm Sandra's Decision Brief contains:
   - Applicant summary with income volatility data
   - Specific flags that triggered escalation (income_irregular, thin_file)
   - HITL review checklist
   - Plain-English rationale
   - Recommended next steps for Sandra

> **What to say:** "Sofia's income CV is 0.43 — above the 0.40 threshold for income_irregular — and she only has 2 data sources. The Orchestrator routes this to Sandra. Sandra gets a structured brief, not a raw pile of PDFs. She knows exactly what to review and what questions to answer."

---

## Step 7 — Show Compliance (Optional but Powerful)

1. Go back to the Eligibility Reasoning Agent response from Step 4
2. Point to the ECOA policy citations in the output
3. Say: "Every decision includes these fields: which policy rule governed it, what data drove it, and what a human reviewer would need to override it. That's ECOA Section 701(b) explainability built into the system — not bolted on after the fact."

---

## Demo Wrap-Up

After completing all steps, summarize:

- **4 agents** deployed on IBM watsonx.ai Prompt Lab
- **1 RAG vector index** grounding every eligibility decision on ECOA-compliant policy
- **Live test result:** Marcus Rivera → APPROVE, confidence 0.92, DTI 10.72%, 0 missed payments, no HITL required
- **HITL demo:** Sofia Rodriguez → confidence 0.61 → escalated to Sandra with structured brief
- **Audit trail** generated for every routing decision
- **No Python. No local setup. 100% IBM Cloud portal.**

---

## Quick Reference: Session URLs

| Agent | Session | URL |
|---|---|---|
| Agent 1 | Document Ingestion | https://dataplatform.cloud.ibm.com/wx/prompts/sessions/019dd076-1776-71b5-8745-f35e33f86628?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx |
| Agent 2 | Eligibility Reasoning (RAG) | https://dataplatform.cloud.ibm.com/wx/prompts/sessions/7d62a635-a3df-4e0b-99ac-17b98c454e8e?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx |
| Agent 3 | Orchestrator | https://dataplatform.cloud.ibm.com/wx/prompts/sessions/019dd077-e019-728b-b6b7-b6a071c65c30?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx |
| Agent 4 | Underwriter Support | https://dataplatform.cloud.ibm.com/wx/prompts/sessions/f6b0711f-c5a4-4615-aabe-c3802490bd13?project_id=f4f86cdc-64d1-4373-ac72-d7233f0721e3&context=wx |
| — | Project (Prashanth's sandbox) | https://dataplatform.cloud.ibm.com/projects/f4f86cdc-64d1-4373-ac72-d7233f0721e3 |

---

*IBM watsonx.ai | Account 3131403-watsonx | Project: Prashanth's sandbox | Live demo verified April 29, 2026*
