# FCIA Video Script — 3-Minute Submission Demo
## Fair Credit Intelligence Agent | IBM SkillsBuild AI Experiential Learning Lab 2026
**Format:** Screen recording with voiceover | Target: 2:45–3:00 minutes
**Narrative arc:** Decision Gatekeeper — Problem → User → Solution → Proof → Future

---

## RECORDING CHECKLIST (before you hit record)

- [ ] Browser at dataplatform.cloud.ibm.com, logged in as 3131403-watsonx
- [ ] Prashanth's sandbox project open
- [ ] FCIA-EligibilityReasoningAgent-Session1 open in another tab
- [ ] FCIA-OrchestratorAgent-Session1 open in another tab
- [ ] FCIA-UnderwriterSupportAgent-Session1 open in another tab
- [ ] Marcus Rivera input text copied to clipboard (see Step 3 in Demo Instructions)
- [ ] Sofia Rodriguez HITL input text copied to a notes doc for quick access
- [ ] Zoom/font size bumped up so text is readable in recording

---

## SCRIPT

### INTRO — The Problem (0:00–0:30)

*[Screen: Show a blank slide or just your desktop with the IBM watsonx portal visible in background]*

**SAY:**
"There are 45 million Americans who can't get credit — not because they're bad with money, but because the financial system can't see them.

Gig workers. Freelancers. Recent immigrants. People who pay their rent on time every month for two years and never miss a bill — but have no FICO score because they never had a credit card.

Traditional bank underwriting runs on FICO. If you don't have a score, you don't get a loan. And when you're denied, you get a letter that says 'insufficient credit history.' No explanation you can act on. 95% of those people never reapply.

That's the problem we built FCIA to solve."

---

### THE USER — Marcus Rivera (0:30–0:50)

*[Screen: Keep portal visible, optionally show a simple text card with Marcus's profile]*

**SAY:**
"Meet Marcus Rivera. He's an Uber driver in Queens, New York. He's earned consistent income for 48 consecutive weeks. He's paid his rent on time for two years straight. His debt-to-income ratio, if you actually calculated it, is 10%.

A traditional lender would decline Marcus before a human ever looked at his file. FCIA gives him a fair hearing — in minutes, not days."

---

### THE SOLUTION — System Overview (0:50–1:10)

*[Screen: Navigate to the Prompt Lab sessions list — show all 4 FCIA sessions]*

**SAY:**
"FCIA is a four-agent system built entirely on IBM watsonx.ai. Each agent is a live Prompt Lab session running Granite 4.0-H-Small — IBM's enterprise reasoning model.

Agent 1 ingests alternative data. Agent 2 reasons about eligibility — grounded in an ECOA-compliant policy corpus via a RAG vector index. Agent 3 routes the decision. Agent 4 supports the human underwriter when a case needs review.

Let me show you it working live."

---

### LIVE DEMO — Document Ingestion (1:10–1:30)

*[Screen: Open FCIA-DocumentIngestionAgent-Session1, paste Marcus's profile, send]*

**SAY:**
"I'm pasting Marcus Rivera's application data into the Document Ingestion Agent — bank statements, Uber earnings history, utility bills, rent records.

The agent extracts structured signals: income coefficient of variation 0.12 — that's stable. Four alternative data sources. Document quality score 0.91. Zero missed payments."

*[Wait for response, point at the output]*

"This structured intelligence is what the FICO score never sees."

---

### LIVE DEMO — Eligibility Reasoning with RAG (1:30–2:05)

*[Screen: Switch to FCIA-EligibilityReasoningAgent-Session1. Point at the RAG grounding chip at the bottom of the chat input.]*

**SAY:**
"Now the Eligibility Reasoning Agent. Notice this chip — that's our ECOA policy corpus attached as a live vector index. Every decision gets grounded against 7 policy rules: ECOA-001, income variance thresholds, document quality standards."

*[Paste the Document Ingestion output, click Send, wait for response]*

"And here's the result for Marcus."

*[Point at the key fields in the response]*

"APPROVE. Confidence 0.85 — above our 0.72 HITL threshold. Eligibility score 100 out of 100. DTI 10.39%. No HITL flags. The system cites FCIA_Policy_Corpus.txt as the source — this isn't the AI guessing. It retrieved and applied actual policy rules."

---

### LIVE DEMO — Orchestrator + HITL (2:05–2:35)

*[Screen: Switch to FCIA-OrchestratorAgent-Session1, paste eligibility output]*

**SAY:**
"The Orchestrator routes Marcus's case: confidence above threshold, no flags — autonomous approval. Full audit trail generated for ECOA compliance."

*[Quickly switch to FCIA-UnderwriterSupportAgent-Session1, paste the Sofia Rodriguez HITL case]*

"But here's Sofia Rodriguez — freelancer, income variance 43%, only two data sources. Confidence 0.61 — below our threshold. The system escalates to Sandra, our human underwriter."

*[Point at the Decision Brief output]*

"Sandra doesn't get a pile of PDFs. She gets this — a structured brief with the exact flags that triggered review, a checklist of what to verify, and a clear rationale. Human judgment, but with the right evidence already assembled."

---

### IMPACT + CLOSE (2:35–3:00)

*[Screen: Return to the Prompt Lab sessions list or watsonx.ai dashboard]*

**SAY:**
"FCIA demonstrates three things:

First — that alternative data can produce fairer, more accurate credit assessments than FICO for gig economy workers.

Second — that AI and human judgment work better together. The system doesn't replace Sandra. It makes Sandra's review 10 times faster and defensible under ECOA.

Third — that IBM watsonx.ai has everything needed to build this today. Four agents, a RAG vector index, Granite 4.0 reasoning, governance monitoring — all live on the platform, all verified.

Marcus Rivera got his APPROVE. 45 million people like him deserve the same."

*[End recording]*

---

## TIMING BREAKDOWN

| Section | Time | Duration |
|---|---|---|
| Problem | 0:00 | 30 sec |
| User (Marcus) | 0:30 | 20 sec |
| Solution overview | 0:50 | 20 sec |
| Document Ingestion demo | 1:10 | 20 sec |
| Eligibility Reasoning + RAG | 1:30 | 35 sec |
| Orchestrator + HITL | 2:05 | 30 sec |
| Impact + close | 2:35 | 25 sec |
| **Total** | | **~3:00** |

---

## NOTES FOR RECORDING

- **Speak slowly.** 3 minutes of script feels longer than it is. You have time.
- **Pause after pasting** each input to let the model respond before narrating the output.
- **Point at specific fields** in the model output when you name them (confidence score, flags, policy citation).
- If a model response is slow, say: "While the model reasons through this..." and use the pause productively.
- For the HITL Sofia Rodriguez section, if time is tight, you can describe what the brief contains rather than waiting for the full response to generate.
- **One retake tip:** If you stumble on the Marcus stats, just say "his numbers tell the story" and point at the output. The demo sells itself.

---

*IBM watsonx.ai | Granite 4.0-H-Small | FCIA-PolicyCorpus-VectorIndex | Account 3131403-watsonx*
