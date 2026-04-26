# Deployment & Configuration Guide 🚀
The AGI Governance Copilot is designed to be easily deployable on any Unix-based environment (Linux/macOS) and integrated with common DAO communication channels.

---

## 💻 Installation

### 1. Clone the Repository
```bash
git clone https://github.com/AGI-Corporation/agi-governance-copilot.git
cd agi-governance-copilot
```

### 2. Set Up Virtual Environment
```bash
python -m venv venv
source venv/bin/activate # macOS/Linux
# .\\venv\\Scripts\\activate # Windows
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

---

## ⚙️ Configuration

### 1. Environment Variables
Create a `.env` file in the root directory and add your API keys:
```bash
OPENAI_API_KEY=sk-proj-...
ANTHROPIC_API_KEY=sk-ant-...
GITHUB_TOKEN=ghp_...
TELEGRAM_BOT_TOKEN=...
```

### 2. Agent Configuration (`config/agent-config.yaml`)
Copy the example configuration and adjust for your DAO:
```bash
cp config/agent-config.example.yaml config/agent-config.yaml
```

**Key Fields:**
- `policies.dao_rules`: Path to your DAO's Markdown charter.
- `fiduciary_constraints`: Toggle safety flags like `no_fund_transfers`.
- `github.repo`: Your DAO's GitHub repository (e.g., `gcc-foundation/grants`).

---

## 🛠️ CLI Reference
The `src/main.py` entrypoint provides the primary interface for manual governance tasks.

### Evaluate a Proposal
```bash
python src/main.py evaluate --proposal path/to/proposal.json --rules config/my-dao-rules.md
```

### Generate Impact Snapshot
```bash
python src/main.py impact --project path/to/project-update.json
```

### Emit Weekly Digest
```bash
python src/main.py digest --since 7d --post-github
```

---

## 🤖 Integration (OpenClaw)
To run the copilot as a background service integrated with Telegram or Discord, you can use the OpenClaw service runner:

```python
from agent import GovernanceCopilot
from openclaw import ServiceRunner

agent = GovernanceCopilot()
runner = ServiceRunner(agent)
runner.run_telegram(token=os.getenv("TELEGRAM_BOT_TOKEN"))
```

---

## 🎙️ Bodhi Voice Interface Integration
The AGI Governance Copilot now supports real-time voice interaction via the **Bodhi Realtime Agent** framework. This allows governance stakeholders to interact with the copilot via voice for hands-free proposal review and real-time advisory.

### 1. Install Bodhi Agent
Follow the setup in the [Bodhi Realtime Agent](https://github.com/AGI-Corporation/bodhi_realtime_agent) repository.

### 2. Connect to Copilot
Enable the voice bridge in your `.env`:
```bash
BODHI_VOICE_BRIDGE=enabled
BODHI_SERVER_URL=ws://localhost:8080
```

### 3. Start Voice Session
```bash
python src/main.py voice --listen
```

---

## 📧 Contact & Support
* **General:** [contact@agicorp.network](mailto:contact@agicorp.network)
* **Technical (M.I.K.E.):** [mike@agicorp.network](mailto:mike@agicorp.network)
* **Support:** [hello@maxhealth.tech](mailto:hello@maxhealth.tech)
* **Website:** [www.agicorp.network](https://www.agicorp.network)
* **Social:** [LinkedIn](https://www.linkedin.com/in/infogurus) | [X (Twitter)](https://x.com/idescidude)

---

*Back to [Wiki Home](Home)*