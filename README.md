# Hi, I'm Melih 👋

**Senior Mobile Developer & AI Engineer** · Ankara, Türkiye · open to Ankara, İstanbul or remote

I've spent 7+ years taking products from requirements to production in fintech, telecom and GIS.
I built the Param digital wallet from scratch with React Native and led its mobile team.
Today I build LLM systems the way I build apps: measured, tested, and with a human in charge of the decisions that matter.

[LinkedIn](https://www.linkedin.com/in/melih-dikmen-79669a119) · [Website](https://melihdikmen.com)

---

## What I'm working on

### 🤖 AI engineering

| Project | What it is | Highlights |
|---|---|---|
| **[ForemanAI](https://github.com/melihdikmen/ForemanAI)** | Maintenance assistant for factory teams | Cited RAG over manuals, a tool-calling agent on a read-only DB role, work orders that need a foreman's approval, MCP server. Accuracy went from a 63% baseline to 93% with the agent; eval gate in CI; deployed on Cloud Run |
| **UnderCover** *(AI FDE course capstone, rebuilt end to end)* | AI claims agent for a travel insurer | Up to 25 claim agents in parallel, human sign-off with LangGraph `interrupt()` that survives restarts, an improver whose changes code keeps or rolls back on a held-out set, prompt-injection screening, Cedar policy at the gateway, AWS Lambda + AgentCore. 64% → 80% accuracy at about $0.001 a claim |
| **Agent Office** | A desktop app for teams of coding agents | Claude Code sessions as a small company in a 3D office: a lead splits the goal, and a task can only close with proof (checks run, files changed) |

### 📱 Products I ship

| Product | What it is |
|---|---|
| **[AcenteDefteri](https://apps.apple.com/tr/app/id6820444473)** | Policy-renewal and quote-comparison SaaS for small insurance agencies in Türkiye. Paying customers. It reads policy PDFs with an LLM (React, React Native, Supabase Edge Functions) |
| **Vouch: Turnover Proof** | Cleaning and turnover proof app for short-term rental hosts (Expo, Supabase, Firebase, RevenueCat) |

---

## Stack

**AI:** LLM APIs (Claude, OpenAI, Gemini), agents and tool calling, LangChain / LangGraph, RAG, MCP, evals (labeled sets, baselines, LLM-as-judge), Langfuse
**Mobile & web:** React Native, TypeScript, React, Expo, native modules (Swift / Kotlin), Flutter
**Backend & cloud:** Python, FastAPI, Node.js, .NET, PostgreSQL, Supabase, Firebase, AWS (Lambda, AgentCore), Google Cloud Run
**Delivery:** GitHub Actions, EAS, CodePush, Sentry, Jest, pytest

---

## How I work

- **Measure first:** every AI feature gets a baseline and a test set before it gets a fancier model.
- **Rules live in code, not in prompts:** limits, approvals and payments are enforced by the backend.
- **AI-native, human-reviewed:** I build daily with Claude Code, and I review and test everything it writes.

---

📫 melihdikmen06@gmail.com
