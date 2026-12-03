# hitl-agentic-workflow-orchestrator
Reference architecture for a human-in-the-loop (HITL) agentic workflow with deterministic routing, OAuth2 tool calling, and strict schema validation.
# Human-in-the-Loop (HITL) Agentic Workflow Orchestrator

A sanitized reference architecture demonstrating how to automate multi-step B2B operations and CRM enrichment using hybrid deterministic orchestration, LLM tool calling, strict JSON schema validation, and human-in-the-loop (HITL) approval gates.

## Problem & Product Objectives
Operations teams managing high-volume B2B inquiries spend hours manually validating unstructured inputs, updating CRM records, and compiling status reports across disconnected SaaS tools.
* **Product Goal:** Automate repetitive triage and CRM updates without risking hallucinated data or unauthorized external actions.
* **Measured Impact:** Saved **3–4 hours of manual operations work per day** across 50+ internal users while maintaining near-zero downstream data errors.

## System Architecture

```mermaid
flowchart LR
    A[Webhook / CRM Trigger] --> B[n8n Orchestrator on AWS]
    B --> C[Context Retrieval: Scoped API Data]
    C --> D[LLM Reasoning Node: OpenAI]
    D --> E{JSON Schema Validation}
    E -- Invalid --> F[Retry / Fallback Handler]
    E -- Valid --> G{Confidence & Risk Gate}
    G -- High Confidence / Low Risk --> H[OAuth2 Tool Call: Update CRM]
    G -- Low Confidence / High Risk --> I[HITL Approval Queue]
    I -- Approved --> H
```

## Core Architectural Layers
1. **Orchestration & Runtime (n8n on AWS):** Uses deterministic routing to control state transitions and retries while delegating unstructured extraction and classification to LLM nodes.
2. **Tool Calling & Security (OAuth2 REST APIs):** Enforces least-privilege scopes so the agent can create drafts and enrich CRM records, while blocking irreversible financial or compliance mutations.
3. **Guardrails & Schema Validation:** Validates every LLM output against a strict JSON schema (`schemas/output_schema.json`) before touching downstream APIs.
4. **Human-in-the-Loop (HITL) Gates:** Routes low-confidence outputs or high-risk field updates to a human review queue for one-click approval.
### n8n Implementation Canvas
<img width="2494" height="1356" alt="image" src="https://github.com/user-attachments/assets/508655f6-9ce9-466f-a823-0fd2bb5a7988" />

