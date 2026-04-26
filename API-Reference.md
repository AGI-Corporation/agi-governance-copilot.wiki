# API Reference 📚
The AGI Governance Copilot is built on a modular Python stack. This page documents the primary classes and methods used in the core engine, including the new Bodhi Voice integration.

---

## 🏛️ `GovernanceCopilot` Class
*Defined in `src/agent.py*`
The main agentic wrapper that implements the OpenClaw `Agent` interface.

### `__init__(config_path: str)`
Initializes the agent with the specified YAML configuration.

### `evaluate_proposal(proposal: dict) -> ImpactSnapshot`
Analyzes a governance proposal against the fiduciary charter.

### `emit_digest(days: int = 7) -> str`
Generates a summary of all governance activities over the specified period.

---

## 🎙️ `BodhiVoiceInterface` Class
*Defined in `src/voice/bodhi_bridge.py*` (Conceptual/Deep Integration)
The bridge between the Python governance engine and the TypeScript Bodhi Realtime Agent.

### `start_session(mode: str = "listen")`
Initiates a WebSocket connection to the Bodhi server.
- **Parameters**: `mode` - Either "listen" or "interactive".

### `handle_voice_command(audio_stream: bytes)`
Processes incoming audio streams via Gemini Live and maps them to `GovernanceCopilot` methods.

---

## 🛡️ `FiduciaryShield` Module
*Defined in `src/safety.py*`
A hard-coded safety layer that intercepts all agent tool calls.

### `validate_action(action_name: str, params: dict) -> bool`
Checks if an action violates the fiduciary constraints (e.g., fund transfers).

---

## 📊 `ImpactSnapshot` Schema
*Defined in `src/models.py*`
A Pydantic model for structured governance output.

| Attribute | Type | Description |
|-----------|------|-------------|
| `verdict` | `str` | Recommendation (PASS/FAIL) |
| `score` | `float` | Fiduciary alignment score (0-5) |
| `risks` | `list[str]` | List of identified governance risks |
| `policy_refs`| `list[str]` | Clauses from the DAO Charter |

---

## 📜 `GovernanceLedger`
*Defined in `src/utils/ledger.py*`
A utility for tamper-evident logging.

### `log_entry(input_data: str, output_data: str)`
Appends an entry to the `governance.log.jsonl` file with a SHA-256 hash.

---

## 📧 Contact & Support
* **General:** [contact@agicorp.network](mailto:contact@agicorp.network)
* **Technical (M.I.K.E.):** [mike@agicorp.network](mailto:mike@agicorp.network)
* **Support:** [hello@maxhealth.tech](mailto:hello@maxhealth.tech)
* **Website:** [www.agicorp.network](https://www.agicorp.network)
* **Social:** [LinkedIn](https://www.linkedin.com/in/infogurus) | [X (Twitter)](https://x.com/idescidude)

---
*Back to [Wiki Home](Home)*