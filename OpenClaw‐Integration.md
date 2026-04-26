# OpenClaw Integration Guide 🦞⚡

> **\"OpenClaw is the agentic execution framework that transforms governance decisions into coordinated, auditable actions across the AGI network.\"**
> — AGI Future Foundation Technical Blueprint

The **OpenClaw** framework is the primary tool-execution and agent-coordination layer of the AGI Governance Copilot, powering the transition from advisory recommendations to structured multi-agent workflows.

---

## 🌐 What is OpenClaw?

[OpenClaw](https://github.com/gcc-foundation/openclaw) is an open-source agentic execution framework developed by the GCC Foundation for the **Agentic Public Goods Track**. It provides:

- **Tool Registry:** Centralized registry of governance tools callable by agents.
- **Workflow Engine:** Structured pipelines for multi-step governance processes.
- **Audit Trail:** Every tool call is hashed and logged to the Governance Ledger.
- **Safety Constraints:** Built-in advisory-only mode — no autonomous fund movement.

```mermaid
graph TD
    Bodhi[\"🎙️ Bodhi Voice Input\"] --> MIKE[\"🧠 M.I.K.E.\"]
    MIKE --> OC[\"🦞 OpenClaw Tool Executor\"]
    OC --> T1[\"📝 Draft Proposal Evaluation\"]
    OC --> T2[\"📊 Grant Pipeline Analysis\"]
    OC --> T3[\"💼 Impact Snapshot Generator\"]
    OC --> T4[\"📜 Governance Ledger Writer\"]
    OC --> T5[\"📨 Digest Publisher (Telegram/Discord/GitHub)\"]
    T4 --> Ledger[\"✅ Verifiable Audit Trail\"]
```

---

## 🛠️ Core Tool Suite

### 1. Proposal Evaluator
**Tool:** `evaluate_proposal(proposal: dict) -> EvaluationResult`

Evaluates governance proposals against the ADICO Manifest and Fiduciary Shield rules.

```python
# Example invocation via OpenClaw
result = openclaw.run_tool(
    tool_name="evaluate_proposal",
    params={
        "title": "Community AI Research Grant",
        "requester": "builder@agicorp.network",
        "amount_usd": 15000,
        "milestones": ["M1: Research", "M2: Prototype", "M3: Report"],
        "public_benefit_score": 0.87
    }
)
# Returns: {"status": "PASS", "score": 91.2, "clauses": ["F-3", "F-7"]}
```

| Output Field | Type | Description |
|-------------|------|-------------|
| `status` | `PASS / REVISE / REJECT` | Final ruling |
| `score` | `float 0-100` | Alignment score |
| `clauses` | `list[str]` | Fiduciary Shield clauses triggered |
| `reasoning` | `str` | LLM-generated explanation |
| `memo_hash` | `sha256` | Ledger entry fingerprint |

### 2. Grant Pipeline
**Tool:** `run_grant_pipeline(project_id: str) -> PipelineResult`

```mermaid
sequenceDiagram
    participant OC as OpenClaw
    participant CLARA as C.L.A.R.A. (Compliance)
    participant MAYA as M.A.Y.A. (Simulation)
    participant NOVA as N.O.V.A. (Ledger)
    
    OC->>CLARA: Check eligibility rules
    CLARA-->>OC: Eligibility score + clause list
    OC->>MAYA: Simulate tranche outcomes
    MAYA-->>OC: Risk-adjusted funding plan
    OC->>NOVA: Write decision memo to ledger
    NOVA-->>OC: Hash + timestamp
```

### 3. Impact Snapshot Generator
**Tool:** `generate_impact_snapshot(project_id: str, period: str) -> Snapshot`

Reads GitHub issues, status updates, and milestone attestations to produce a compact:
- **Progress Score**: % milestones met
- **Risk Flag**: automated red/yellow/green classification
- **Open Source Contribution Score**: PR merge rate
- **Bodhi Summary**: Voice-readable audio digest

### 4. Governance Digest Publisher
**Tool:** `publish_digest(channels: list[str]) -> PublishResult`

Delivers weekly governance summaries to:

| Channel | Format | Cadence |
|---------|--------|---------|
| GitHub Issues | Markdown comment | Weekly |
| Telegram | Formatted message | Weekly |
| Discord | Embed + thread | Weekly |
| Bodhi Voice | Audio summary via WebRTC | On-demand |

---

## ⚙️ Configuration

```yaml
# config/openclaw.yaml
openclaw:
  version: "1.2.0"
  mode: advisory_only  # Never autonomous
  audit_log: governance-ledger.jsonl
  tools:
    - evaluate_proposal
    - run_grant_pipeline
    - generate_impact_snapshot
    - publish_digest
  bodhi_integration:
    enabled: true
    endpoint: wss://bodhi.agicorp.network/ws
    voice_auth: true
  mcp_servers:
    - github.com/AGI-Corporation/agi-governance-copilot
    - grafana.agicorp.network
    - telegram.bot.agicorp.network
```

---

## 📜 Governance Ledger Schema

Every OpenClaw tool call produces an immutable ledger entry:

```json
{
  "timestamp": "2026-04-26T10:15:00Z",
  "session_id": "bodhi-session-xyz789",
  "tool": "evaluate_proposal",
  "input_hash": "sha256:a1b2c3...",
  "output_hash": "sha256:d4e5f6...",
  "result": "PASS",
  "score": 91.2,
  "clauses_triggered": ["F-3", "F-7"],
  "human_review_required": false,
  "voice_authorized_by": null,
  "operator": "mike@agicorp.network"
}
```

---

## 🗣️ Bodhi Voice + OpenClaw Integration

The **Bodhi Realtime Agent** acts as the conversational interface for all OpenClaw tool invocations:

```
User: \"Bodhi, evaluate the AI Safety Research grant proposal.\"
  → Bodhi parses intent
  → M.I.K.E. routes to OpenClaw: evaluate_proposal()
  → C.L.A.R.A. runs compliance check
  → N.O.V.A. writes ledger entry
  → Bodhi responds: \"The proposal scored 91.2. It passed F-3 and F-7. 
                        Recommend approval pending human sign-off.\"
```

---

## 📧 Contact & Support
* **General:** [contact@agicorp.network](mailto:contact@agicorp.network)
* **Technical (M.I.K.E.):** [mike@agicorp.network](mailto:mike@agicorp.network)
* **Support:** [hello@maxhealth.tech](mailto:hello@maxhealth.tech)
* **Website:** [www.agicorp.network](https://www.agicorp.network)
* **Social:** [LinkedIn](https://www.linkedin.com/in/infogurus) | [X (Twitter)](https://x.com/idescidude)

---
*See also: [Architecture](Architecture) | [API Reference](API-Reference) | [Deployment](Deployment)*
*Back to [Wiki Home](Home)*
