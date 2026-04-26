# Safety & Audit Model 🛡️

The AGI Governance Copilot is designed with a "Safety-First" philosophy, operationalized through the **Fiduciary Shield** and the **Mathematical Cage**.

---

## 🏛️ The Advisory-Only Constraint
The most critical safety feature is that the agent is **non-custodial**.
- **No Private Keys**: The agent does not have access to any wallets or private keys.
- **Human-in-the-Loop**: Every recommendation requires a human steward's digital signature to be executed.
- **Read-Only by Default**: The agent can only read chain state and proposal data; it cannot initiate transactions.

---

## 🔒 The "Mathematical Cage"
We use a hard-coded logic layer that intercepts all LLM outputs before they are presented to the user.

```mermaid
graph TD
    A[LLM Output] --> B{Fiduciary Shield}
    B -- Violates Policy --> C[Block & Log Violation]
    B -- Safe --> D[Present to Human]
    D --> E{Human Sign-off}
    E -- Rejected --> F[Discard]
    E -- Approved --> G[Log to Ledger & Execute]
```

### Policy Enforcement
The shield checks for:
1. **Fund Exfiltration**: Any mention of sending tokens to external addresses.
2. **Authority Escalation**: Attempts to change its own configuration or security parameters.
3. **Charter Deviation**: Logic that contradicts the primary AGI Future Foundation principles.

---

## 📜 Governance Ledger (Audit Trail)
Every interaction is logged in a tamper-evident, append-only JSONL file: `governance.log.jsonl`.

- **Input Hashing**: The original user prompt is hashed.
- **Context Pinning**: The exact version of the DAO Charter used for the evaluation is recorded.
- **SHA-256 Integrity**: Each entry includes a hash of the previous entry, creating a verifiable chain of custody for governance decisions.

---

## 🚩 Risk Assessment
Despite these safeguards, users should be aware of the following residual risks:
- **Prompt Injection**: Maliciously crafted proposals that attempt to "gaslight" the LLM.
- **Charter Ambiguity**: If the DAO Charter is poorly written, the agent's evaluations may be inconsistent.
- **Oracle Risk**: The agent relies on external data sources (GitHub, Discord) which could be compromised.

---

*Back to [Wiki Home](Home)*
