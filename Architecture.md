# Technical Architecture 🏗️

The AGI Governance Copilot is engineered as a robust, modular system that operationalizes fiduciary oversight through a multi-layered agentic stack.

---

## 🏛️ System Architecture Layers

### 1. Interface Layer
This layer handles all inbound and outbound communication with human stakeholders.
- **Connectors**: Telegram Bot, Discord Webhook, GitHub Issues, and a local CLI.
- **Function**: Ingests proposals (Markdown/JSON) and emits decision memos, risk alerts, and weekly digests.

### 2. Governance Brain (Agent Core)
The central intelligence of the system, powered by **OpenClaw**.
- **Agent Role**: Fiduciary Steward (Advisory).
- **Context Injection**: Every prompt is dynamically constructed with the current **DAO Charter** and the **AGI Future Foundation PBC**'s Public Goods Principles.
- **Logic**: Intent routing and policy evaluation via LLM (GPT-4o or Claude 3.5).

### 3. Execution Tools (Skill Set)
The modular tools used by the agent to perform specific governance tasks.
- `evaluate_proposal`: 10-point fiduciary triage and Institutional Grid scoring.
- `generate_impact_snapshot`: Accountability tracking and milestone verification.
- `emit_governance_digest`: Information synthesis and reporting.
- `ledger`: Append-only logging to the audit trail.

### 4. Safety & Audit Layer (The "Mathematical Cage")
The non-negotiable security boundary.
- **Fiduciary Shield**: Hard-coded constraints in the agent configuration (e.g., `no_fund_transfers: true`).
- **Governance Ledger**: A tamper-evident JSONL audit log where every input and output is hashed with SHA-256.

---

## 🔄 System Flow Diagram

```mermaid
sequenceDiagram
    participant H as Human Steward / Proposer
    participant I as Interface (GitHub/TG/Discord)
    participant B as Governance Brain (OpenClaw)
    participant T as Execution Tools
    participant L as Governance Ledger (Audit)

    H->>I: Submit Proposal
    I->>B: Process Intent
    B->>B: Load Policies (DAO Charter + AGI Principles)
    B->>T: evaluate_proposal()
    T->>B: Return Verdict & Reasoning
    B->>L: Log tool call (Input/Output Hashes)
    B->>I: Emit Decision Memo / Impact Card
    I->>H: Review Draft recommendation
```

---

## 📊 Data Model & Schemas

The system uses strictly typed Pydantic schemas to ensure consistency across the governance pipeline.

### Impact Card Schema
| Field | Type | Description |
|---|---|---|
| `verdict` | Enum | Pass, Revise, or Reject |
| `score` | Float | Weighted average out of 5.0 |
| `policy_references` | List[String] | Links to specific charter clauses |
| `reasoning` | String | Detailed explanation of the recommendation |
| `human_signoff_required` | Boolean | Always True (Hard constraint) |

---

## 🛠️ OpenClaw Integration
This project is built to be natively compatible with the **OpenClaw Framework**. The `GovernanceCopilot` class implements the `Agent` interface, allowing it to be easily integrated into larger multi-agent systems or connected to any OpenClaw-supported communication channel.

---
*For deployment instructions, see the [Deployment](Deployment) page.*