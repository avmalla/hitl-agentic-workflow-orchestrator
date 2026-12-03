# PRD: Human-in-the-Loop (HITL) Agentic Operations Workflow

## 1. Problem Statement
Internal operations and sales teams manually process incoming B2B inquiries, cross-check fields across disconnected tools, and update CRM records. This manual workflow consumes 3–4 hours daily and introduces copy-paste errors.

## 2. Success Metrics
* **Efficiency:** Reduce manual triage and data-entry time by >70% (target: 3–4 hours saved/day).
* **Reliability:** 100% schema compliance on payloads sent to downstream CRM APIs.
* **Safety:** Zero unauthorized external mutations via OAuth2 scoping and HITL approval gates.

## 3. Functional Requirements & Guardrails
* **Context Scoping:** Fetch only minimum required fields per record to reduce token cost and data exposure.
* **Strict Output Validation:** Reject or retry any LLM response failing `output_schema.json`.
* **HITL Escalation Rule:** Any record with extraction confidence `< 0.85` or modifying high-risk commercial terms must pause for human approval before API execution.
