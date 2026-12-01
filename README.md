# Sergei Zhuravlev

**AI agents that survive an audit. Backends that run the business.**

Senior AI Engineer and hands-on tech lead. I build governed agentic AI platforms for banks, trading firms and regulated enterprises, on top of 20 years of production C#/.NET, Python and Java.

📍 Almaty Kazahstan (UTC+5) and Abu Dhabi UAE (UTC+4) · Remote across EU, UK, UAE and Australia · Open to on-site and relocation · **Available now, full-time or contract**

[![Email](https://img.shields.io/badge/Email-hi%40sergego.com-D14836?logo=maildotru&logoColor=white)](mailto:hi@sergego.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-sergeizhuravlev-0A66C2)](https://linkedin.com/in/sergeizhuravlev)
[![Portfolio](https://img.shields.io/badge/Portfolio-sergego.com-111827)](https://www.sergego.com)

---

## What I can do for your team

| You are hiring a… | What I bring |
|---|---|
| **Senior AI / Agentic AI Engineer** | Multi-agent systems with MCP and RAG in production: LangGraph, Claude Agent SDK, Microsoft Agent Framework, AWS Bedrock AgentCore. Budgets, audit log, safety judge and human approval are part of the design. |
| **Forward Deployed Engineer** | Embedded with a client's business and IT team, I delivered AI agents into their ERP, CRM and Microsoft 365. |
| **Senior Backend Engineer, .NET / Python** | Event-driven services, APIs and integration on Azure; risk and trading analytics, banking microservices. |
| **Senior Full-Stack Engineer / Tech Lead** | .NET, Java and Python behind Angular and React. Architecture, code review and mentoring. |

## Featured work

### 🤖 [DevAgentForce](https://github.com/sergiovision/DevAgentForce): task in, verified pull request out

Self-hosted, multi-vendor AI coding pipeline. Each agent works in its own git worktree, and the work ships only if your build, tests and lint pass. Vendor failover, encrypted secrets vault and prompt-injection scan included. Proprietary product, public docs.

→ [Website](https://capitaltools.app/devagentforce) · [How it's engineered](https://github.com/sergiovision/DevAgentForce/blob/HEAD/docs/engineering/README.md)

<a href="https://capitaltools.app/devagentforce"><img src="https://capitaltools.app/devagentforce/dashboard.png" alt="DevAgentForce dashboard: agent queue, vendor limits, success rate, cost and token analytics" width="80%" /></a>

### 🛠️ [DevServer](https://github.com/sergiovision/DevServer): the open-source MVP behind it

Runs Claude Code, Codex, Gemini and GLM as one queue, with MCP and A2A interfaces. Error-class-aware retries use ~50% fewer tokens per retry. Every diff is scanned for secrets before push. Two services, one PostgreSQL.
`Python` `FastAPI` `Next.js` `TypeScript` `PostgreSQL` `pgvector` `Docker` · MIT

→ [Architecture](https://github.com/sergiovision/DevServer/blob/HEAD/docs/architecture.md) · [Design decisions](https://github.com/sergiovision/DevServer/blob/HEAD/docs/design-decisions.md)

### 📈 Trading and fintech

- **[FinCore](https://github.com/sergiovision/FinCore)** [![Stars](https://img.shields.io/github/stars/sergiovision/FinCore?style=flat&label=%E2%98%85)](https://github.com/sergiovision/FinCore): self-hosted trading and personal-finance back office with a MetaTrader 5 bridge and real-time WebSockets. `.NET 10` `Angular`. This is the legacy demo; [the current product is here](https://capitaltools.app/fincore).
- **[MQLConnector](https://github.com/sergiovision/MQLConnector)**: low-latency C++20 messaging for MetaTrader 5 [Design](https://github.com/sergiovision/MQLConnector/blob/HEAD/docs/DESIGN.md)

#### Custom builds on top of FinCore

FinCore is a base you can extend. Two examples of what I build to order:

**Your own Machine Learning price prediction models.** Plug any scikit-learn style regressor, statistical model (ETS, ARIMA, ARCH) or Hidden Markov Monte Carlo simulation into the chart. Forecasts, confidence bands, volatility analysis and backtests run side by side on any symbol and timeframe.

<img src="FinCoreMLForecast.png" alt="FinCore ML forecast: XAUUSD H1 chart with ETS, HMM Monte Carlo and ML regressor forecasts plus a confidence band" width="80%" />

**Your own highly secured crypto wallet, embedded in FinCore.** A hot wallet that can only send to your allowlist or into a guarded swap. Multi-chain balances (BTC, ETH, ERC-20, TRON), quoted swaps with slippage limits, trading-signal mirroring and a full transaction log.

<img src="FinCoreWallet.png" alt="FinCore crypto wallet: multi-chain balances, guarded swaps, signal mirror and transaction history" width="80%" />

→ **Need a custom model, wallet or trading tool?** [hi@sergego.com](mailto:hi@sergego.com)

## Where I've done it

- **Global retail, Blundstone:** designed and built from scratch a globally distributed Azure integration platform (.NET 10), production-critical for global order flow. Then a multi-agent architecture on AWS Bedrock AgentCore with governed MCP connectors to Databricks, Salesforce, Dynamics 365, SharePoint and Jira.
- **Investment banking, CompatibL:** risk and trading analytics services for a Swiss universal bank, covering PnL, market and credit risk, positions and sensitivities across OTC and ETD portfolios.
- **Retail banking, Specific Group:** Spring Boot microservices and Angular micro-frontends for BAWAG Group, Austria's second-largest bank.
- **High-traffic media, EffectiveSoft:** led 3–4 engineers on a music platform with 1M+ users and nearly 100 TB of storage; moved production from 14 servers to Debian Linux with zero downtime.

## How I build agents for regulated work

- **Fail closed.** An LLM safety judge, with prompt-injection defence in the architecture.
- **Humans approve what matters.** Human-in-the-loop on sensitive actions.
- **Every action leaves a trace.** Audit log, per-organization authorization, feature flags.
- **Spend has a ceiling.** Per-tenant LLM budgets and a token/cost ledger.

## Tech stack

**AI & agents:** LLM agents · multi-agent orchestration · MCP · RAG · LangGraph · Claude Agent SDK · Microsoft Agent Framework · Azure OpenAI · Azure AI Foundry · Azure AI Search · AWS Bedrock / AgentCore\
**Languages:** Python · C# / .NET 10 · TypeScript · Java · C++ · SQL\
**Backend & frontend:** ASP.NET Core · FastAPI · Spring Boot · REST / gRPC / GraphQL · microservices · React · Next.js · Angular\
**Data & messaging:** PostgreSQL / pgvector · SQL Server · Cosmos DB · MongoDB · Elasticsearch · Redis · Azure Service Bus · RabbitMQ\
**Cloud & delivery:** Azure · AWS · GCP · Docker · Kubernetes · Terraform · GitHub Actions · Azure DevOps · Jenkins\
**Domains:** investment banking · trading (FX, OTC, ETD) · risk analytics · fintech · enterprise AI · retail

M.Sc. Applied Systems Software Engineering (BSUIR) · English (professional), Russian (native), Portuguese (limited working)

---

**Building agents that have to work in production?** [hi@sergego.com](mailto:hi@sergego.com) · [LinkedIn](https://linkedin.com/in/sergeizhuravlev) · [sergego.com](https://www.sergego.com)
