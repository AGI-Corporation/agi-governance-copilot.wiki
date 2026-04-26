# Voice Interface

The Voice Interface provides a low-latency, real-time auditory bridge between Human Stewards and the AGI Governance Copilot. It utilizes Gemini Live via Google's API to ensure natural, fluid conversations.

### Connection Architecture
`Human Steward <--(Audio)--> Bodhi Agent (TypeScript) <--(WebSocket)--> OpenClaw Gateway (Python) <--(Rules)--> Institutional Grid`

## 🚀 Getting Started with Voice
1. Ensure the OpenClaw gateway is running.
2. Set your `GOOGLE_API_KEY` for Gemini Live.
3. Run the voice bridge:
   ```bash
   pnpm tsx src/voice_interface.ts
   ```

---

## 🛠 Builders & Investors
We are actively seeking contributors and strategic partners to expand the Institutional Grid.
* **Builders**: Check out the [MIKE-OGI-Framework](MIKE-OGI-Framework) to start building sub-agents.
* **Investors**: For partnership inquiries, please reach out via the emails below.

## 🔗 Related Pages
* [M.I.K.E. Persona Orchestration](MIKE-OGI-Framework)
* [The Institutional Grid](Institutional-Grid)
* [Safety and Audit](Safety-and-Audit)

## 📧 Contact & Support
* **General**: [x@agicorp.network](mailto:x@agicorp.network)
* **Technical (M.I.K.E.)**: [mike@agicorp.network](mailto:mike@agicorp.network)
* **Website**: [www.agicorp.network](https://www.agicorp.network)