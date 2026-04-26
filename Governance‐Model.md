# Governance & Fiduciary Model 🏛️🛡️
This project is the primary reference implementation for the **AGI Future Foundation PBC**'s governance frameworks. It operationalizes high-level fiduciary theory into concrete agentic logic.

---

## 🛡️ The Fiduciary Shield
The **Fiduciary Shield** is a set of hard-coded technical and policy constraints that prevent the AI agent from acting outside its mandate.

### Core Constraints
1. **No Fund Transfers**: The agent lacks credentials or tools to interact with wallets or smart contracts.
2. **Mandatory Human Sign-off**: Every JSON output includes a `human_signoff_required: true` flag. No automated downstream action is permitted without a human steward's digital signature.
3. **Policy Grounding**: The system uses a "closed-loop" prompt architecture. If a recommendation cannot be cited back to a specific clause in the `dao_rules` or `public_goods_principles`, the agent is instructed to flag the output as "Speculative/Uncertain."

---

## 🏁 The Institutional Grid
The **Institutional Grid** is our quantitative framework for scoring public-goods alignment. Every proposal is evaluated against six weighted dimensions:

| Dimension | Weight | Target |
|---|---|---|
| **Public Benefit Breadth** | 25% | Maximum direct beneficiaries. |
| **Open-Source Contribution** | 20% | Quality/license of code artifacts. |
| **Mission Alignment** | 20% | Fit with DAO core values. |
| **Team Credibility** | 15% | Historical performance/transparency. |
| **Technical Feasibility** | 10% | Realistic roadmap/milestones. |
| **Risk Profile** | 10% | Identification of harms/externalities. |

---

## ⚙️ The Governance Engine
The **Governance Engine** defines the end-to-end lifecycle of a grant within the system.

### The Lifecycle (Integrated with Bodhi)
1. **Intake**: Proposal submitted via GitHub Issue, Telegram, or **Voice Interface (Bodhi Agent)**.
2. **Evaluation**: Fiduciary Triage + Institutional Grid scoring.
3. **Decision**: Human steward reviews the agent's draft decision memo or provides **Voice Authorization**.
4. **Accountability**: Agent periodically generates **Impact Snapshots** based on repo activity.
5. **Synthesis**: Weekly **Governance Digests** summarize the health of the entire portfolio.

---

## 📧 Contact & Support
* **General:** [contact@agicorp.network](mailto:contact@agicorp.network)
* **Technical (M.I.K.E.):** [mike@agicorp.network](mailto:mike@agicorp.network)
* **Support:** [hello@maxhealth.tech](mailto:hello@maxhealth.tech)
* **Website:** [www.agicorp.network](https://www.agicorp.network)
* **Social:** [LinkedIn](https://www.linkedin.com/in/infogurus) | [X (Twitter)](https://x.com/idescidude)

---
*Next: [Technical Architecture](Architecture)* | *Back to [Wiki Home](Home)*