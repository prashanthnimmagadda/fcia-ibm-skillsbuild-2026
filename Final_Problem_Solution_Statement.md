# Fair Credit Intelligence Agent (FCIA)
## Problem and Solution Statement
**IBM SkillsBuild AI Experiential Learning Lab 2026 — Revolutionizing Banking & Financial Services**
**Team Lead:** Prashanth | Account: 3131403-watsonx

---

## The Problem

Approximately 45 million Americans are effectively locked out of credit. They are not poor credit risks — they are invisible ones. These are gig workers, recent immigrants, young adults, and cash-economy participants who lack the thin-file or no-file credit history that traditional scoring models require. Banks cannot see them, so banks say no.

The current credit assessment process fails these applicants in three ways. First, FICO-based models were built for salary earners with decades of tradelines — they have no mechanism to evaluate a DoorDash driver's 48 consecutive weeks of consistent earnings or a renter's perfect 24-month payment record. Second, underwriters who receive declined applications have no analytical support — they wade through unstructured PDFs, build their own spreadsheets, and apply inconsistent judgment under time pressure. Third, applicants who are denied receive no actionable explanation, and over 95% never reapply, even though many would qualify under a fairer assessment framework.

This is not a niche problem. Gig platform earnings exceeded $1.5 trillion globally in 2023. The populations locked out by traditional scoring are disproportionately Black, Latino, and immigrant communities — making this both a financial inclusion failure and a systemic ECOA compliance risk for banks that rely on demographic proxies instead of actual creditworthiness data.

## The Solution

The Fair Credit Intelligence Agent (FCIA) is a multi-agent AI system built on IBM watsonx that replaces the static credit score gatekeeping model with an intelligent, evidence-based alternative data assessment pipeline.

When Marcus Rivera, an Uber driver in Queens, submits a loan application, FCIA's Document Ingestion Agent parses his bank statements, Uber earnings history, utility bills, and rent payment records — extracting signals that a FICO score ignores entirely: income stability coefficient of variation, consecutive on-time payment streaks, and recurring financial commitments. This intelligence passes to the Eligibility Reasoning Agent, which applies underwriting logic grounded in IBM Granite 4.0's contextual reasoning to produce a confidence-scored decision with specific flags for any concerns.

The Orchestrator then routes the case. If confidence exceeds 0.72 with no flags, the system approves autonomously. If flags like income_irregular or thin_file are present, it routes to the Underwriter Support Agent — which generates a plain-English decision brief for Sandra, the bank's human underwriter. Sandra gets a structured case summary, a focused review checklist, and the AI's rationale. Every decision, agent output, and routing step is logged to a full audit trail satisfying ECOA explainability requirements.

The result: credit-invisible applicants get a fair hearing based on what they actually do with money. Underwriters get analytical support instead of raw documents. Banks reduce decisioning time from days to minutes, catch policy-ambiguous cases early, and build a defensible compliance record. FCIA does not replace human judgment — it makes human judgment smarter by ensuring the right cases reach human hands with the right evidence already assembled.

---

*Built on IBM watsonx.ai | Granite 4.0-H-Small | watsonx Orchestrate | watsonx.governance | IBM Cloudant | Watson NLU | Cloud Object Storage*
