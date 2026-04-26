# API Reference 📚

The AGI Governance Copilot is built on a modular Python stack. This page documents the primary classes and methods used in the core engine.

---

## 🏛️ `GovernanceCopilot` Class
*Defined in `src/agent.py`*

The main agentic wrapper that implements the OpenClaw `Agent` interface.

### `__init__(config_path: str)`
Initializes the agent with the specified YAML configuration.
- **Parameters**: `config_path` - Path to the agent configuration file.

### `evaluate_proposal(proposal: dict) -> ImpactSnapshot`
Analyzes a governance proposal against the fiduciary charter.
- **Parameters**: `proposal` - A dictionary containing the proposal text, author, and metadata.
- **Returns**: An `ImpactSnapshot` object with scores and recommendations.

### `emit_digest(days: int = 7) -> str`
Generates a summary of all governance activities over the specified period.
- **Parameters**: `days` - Number of past days to include.
- **Returns**: A Markdown-formatted string digest.

---

## 🛡️ `FiduciaryShield` Module
*Defined in `src/safety.py`*

A hard-coded safety layer that intercepts all agent tool calls.

### `validate_action(action_name: str, params: dict) -> bool`
Checks if an action violates the fiduciary constraints (e.g., fund transfers).
- **Parameters**: `action_name` - The name of the tool being called.
- **Returns**: `True` if safe, raises `SecurityViolation` otherwise.

---

## 📊 `ImpactSnapshot` Schema
*Defined in `src/models.py`*

A Pydantic model for structured governance output.

| Attribute | Type | Description |
|-----------|------|-------------|
| `verdict` | `str` | Recommendation (PASS/FAIL) |
| `score` | `float` | Fiduciary alignment score (0-5) |
| `risks` | `list[str]` | List of identified governance risks |
| `policy_refs`| `list[str]` | Clauses from the DAO Charter |

---

## 📜 `GovernanceLedger`
*Defined in `src/utils/ledger.py`*

A utility for tamper-evident logging.

### `log_entry(input_data: str, output_data: str)`
Appends an entry to the `governance.log.jsonl` file with a SHA-256 hash.

---

*Back to [Wiki Home](Home)*
