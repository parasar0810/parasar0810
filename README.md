## Priyanshu Parasar

**Software Engineer · Backend Systems & Applied AI**
B.Tech Computer Science, BML Munjal University (2027) · Gurugram, Haryana, India
Open to software engineering internships and 2027 graduate roles.

I build backend services and the infrastructure around AI models: evaluation harnesses, policy gates, observability, and idempotent data paths. I care about measuring what I build — including when the result is "no improvement".

**Portfolio:** [priyanshu-portfolio-beryl-theta.vercel.app](https://priyanshu-portfolio-beryl-theta.vercel.app) · **LinkedIn:** [parasar-priyanshu](https://www.linkedin.com/in/parasar-priyanshu) · **Email:** pparasar2004@gmail.com

---

### Featured work

| Project | What it is | Stack |
|---|---|---|
| **[AegisOps](https://github.com/parasar0810/Aegisops)** | Multi-agent incident investigation: Prometheus alert → evidence-backed diagnosis → human-approved, allowlisted remediation → re-measured recovery, recorded in a hash-chained replay log. Eight fault scenarios run live on AWS; 117 + 12 automated tests. Its benchmark found **no** accuracy gain from multi-agent over a single LLM call, and I published that. | Python · FastAPI · Google ADK · CrewAI · MCP · A2A · Gemini · Prometheus · Docker · AWS |
| **[OWN-AI](https://github.com/parasar0810/OWN-AI)** · [live demo](https://own-ai-jka3.onrender.com) | Brute-force, KD-tree and HNSW nearest-neighbour search written from scratch, with a reproducible benchmark, an index explorer and a citation-checked RAG pipeline on local Ollama models. | Python · NumPy · FastAPI · Ollama · React |
| **[UPI Offline Mesh](https://github.com/parasar0810/UpiWithoutInternet)** · [live demo](https://upi-offline-mesh-0r6x.onrender.com) | Offline payment network **simulation**: gossip routing through untrusted phones, AES-256-GCM + RSA-OAEP encryption, Ed25519-signed payments, at-most-once settlement per packet in PostgreSQL. Started in Java, reimplemented in Node.js. | Node.js · Express · PostgreSQL · node:crypto · React |
| **[Live Meeting Copilot](https://github.com/parasar0810/Live-meeting-transcript)** | Four concurrent LangGraph agents over a streaming transcript, with drop-oldest backpressure and per-client fan-out over WebSockets. | Python · FastAPI · asyncio · LangGraph · ChromaDB |
| **[SAR Imagery Colorization](https://github.com/parasar0810/SAR-Imagery-Colorization)** | Inference service, web workbench and tests around an open-source Attention-U-Net GAN for SAR → optical translation (model by Fahad Ur Rehman, MIT — credited in the repo). | PyTorch · FastAPI · React · Docker |
| **[Portfolio](https://github.com/parasar0810/priyanshu-portfolio)** | Case studies for the projects above. | Next.js · TypeScript · Tailwind |

Smaller backend systems: [FlowGuard](https://github.com/parasar0810/Flowguard) (Redis Lua token-bucket and sliding-window rate limiting) · [Meterly](https://github.com/parasar0810/meterly) (multi-tenant billing with a double-entry ledger, .NET) · [AegisPay](https://github.com/parasar0810/-AegisPay-) (idempotent payment processing with reconciliation).

### Experience
- **iSON Technologies** — AI & Automation Engineer Intern (May 2025 – present). Validated an ML ticket-routing model on a 2,273-ticket holdout; cut dangerous misrouting from 1.10% to 0.35% with per-class thresholds; refactored inference from ~45–90 s to ~4.5 ms per ticket.
- **Tata Technologies** — AI & ML Intern (Jun – Aug 2025). CNN traffic-sign detection (95%+ accuracy, 43+ classes) served through a Flask API.
- **Tata Motors** — Full Stack Developer Intern (Dec 2024 – Jan 2025). Ticket-management system with Node.js, React, MySQL, JWT and RBAC.

### Tools I’ve used in real projects
**Languages:** Python, TypeScript, JavaScript, Java, SQL, C++, Bash
**Backend:** FastAPI, Node.js, Express, Flask, Spring Boot, PostgreSQL, MySQL, Redis
**AI / ML:** PyTorch, TensorFlow, scikit-learn, Google ADK, CrewAI, LangGraph, MCP, Ollama, Gemini, RAG, vector search
**Infrastructure:** Docker, AWS (EC2, SSM), nginx, Prometheus, Grafana, GitHub Actions, Linux
