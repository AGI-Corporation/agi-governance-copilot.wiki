# Voice Interface 🎙️
The Voice Interface provides a low-latency, real-time auditory bridge between Human Stewards and the AGI Governance Copilot. It utilizes the **Bodhi Realtime Agent** framework to ensure natural, fluid conversations with parallel task execution.

### Connection Architecture
`Human Steward <--(Audio)--> Bodhi Agent (TypeScript) <--(WebSocket)--> OpenClaw Gateway (Python) <--(Rules)--> Institutional Grid`

## 🚀 Bodhi Deep Integration
The Bodhi Agent is not just a voice bridge; it serves as a **Real-time Orchestrator** for parallel async background sub-agents. While the conversation continues naturally, sub-agents can:
*   Fetch real-time DAO proposal data.
*   Simulate governance impact in the background.
*   Cross-reference current discussion with the [MIKE-OGI-Framework](MIKE-OGI-Framework).

### Getting Started
1. Ensure the OpenClaw gateway is running.
2. Set your `BODHI_API_KEY` and `GOOGLE_API_KEY` (for Gemini Live).
3. Run the voice bridge:
   ```bash
   pnpm tsx src/voice_interface.ts
   ```

---

## 🛠 Builders & Investors
We are actively seeking contributors and strategic partners to expand the Institutional Grid.
* **Builders**: Check out the [MIKE-OGI-Framework](MIKE-OGI-Framework) to start building sub-agents and join the [Discord](https://discord.gg/mqxKaN3UKC).
* **Investors**: For partnership inquiries, please reach out via the contacts below.

## 🔗 Related Pages
* [M.I.K.E. Persona Orchestration](MIKE-OGI-Framework)
* [The Institutional Grid](Institutional-Grid)
* [Safety and Audit](Safety-and-Audit)

---

## 📧 Contact & Support
* **General:** [contact@agicorp.network](mailto:contact@agicorp.network)
* **Technical (M.I.K.E.):** [mike@agicorp.network](mailto:mike@agicorp.network)
* **Support:** [hello@maxhealth.tech](mailto:hello@maxhealth.tech)
* **Website:** [www.agicorp.network](https://www.agicorp.network)
* **Social:** [LinkedIn](https://www.linkedin.com/in/infogurus) | [X (Twitter)](https://x.com/idescidude)

---
*Back to [Wiki Home](Home)*