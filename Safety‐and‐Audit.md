# Safety & Audit Model 🛡️🔍

The AGI Governance Copilot is designed under the **"Mathematical Cage"** philosophy: AI agents should be bound by verifiable, hard-coded constraints that prevent drift from their intended mission.

---

## 🏗️ The Advisory Model
The most fundamental safety feature is the **Advisory-Only Constraint**.

- **No Execution Authority**: The agent does not have access to private keys, wallet APIs, or on-chain transaction tools.
- **Human-in-the-Loop (HITL)**: All agent outputs are structured as "Draft Decision Memos." No action (e.g., releasing a funding tranche) occurs without a human steward's explicit approval.
- **Explicit Citations**: The agent is restricted from making claims based on internal LLM training data. Every evaluative statement must cite a clause from the organization's specific policy files.

---

## 📑 Governance Ledger (Audit Trail)
The **Governance Ledger** is the tamper-evident record of all agent activity. It is stored as an append-only `governance-ledger.jsonl` file.

### Ledger Entry Schema
Every entry captures the complete state of a tool call:
- **Timestamp**: ISO 8601 UTC.
- **Action**: The specific tool called (e.g., `evaluate_proposal`).
- **Input Hash**: SHA-256 hash of the full prompt and input data.
- **Output Hash**: SHA-256 hash of the resulting agent response.
- **Policy Refs**: List of clauses the agent claimed to follow.

### Verification Workflow
Stewards can verify the ledger's integrity by:
1. Re-hashing the inputs and comparing them against the ledger's `input_hash`.
2. Auditing the sequence of recommendations to ensure policy consistency over time.

---

## 🧪 Red Teaming & Risk Mitigation

| Risk | Mitigation |
|---|---|
| **Hallucination** | System prompt forces "Failure to ground = Error" behavior. |
| **Prompt Injection** | Policy context is injected into a protected system block that the user cannot override. |
| **Credential Leak** | All API keys are loaded via environment variables; never stored in code or the ledger. |
| **Policy Drift** | Weekly digests surface anomalies in evaluation scores for human review. |

---
*Next: [Deployment Guide](Deployment)*