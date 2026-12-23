<div align="center">

![Rohit Mishra — Founder and systems builder](assets/profile-hero.svg)

**Founder of Garuda · Data engineer · Independent systems builder**

I build infrastructure that helps humans and AI agents understand, change and verify software — without losing the knowledge they worked to acquire.

[**Garuda**](https://getgaruda.in/) · [**Open source**](https://github.com/myshra777-ai/garuda) · [**LinkedIn**](https://www.linkedin.com/in/rohit-mishra-73714016b/) · [**Email**](mailto:myshra777@gmail.com)

</div>

---

## What I'm building

### [Garuda — Software that remembers why.](https://github.com/myshra777-ai/garuda)

**Don't guess. Verify the code you and your AI write.**

An AI can write a change in seconds. The harder question is what that change affects, whether it respects the team's architecture and how the next engineer or AI agent will know what happened.

Garuda connects source code, engineering documents, runtime evidence and AI agents. Its deterministic Engine checks supported changes against code and policy, exposes evidence gaps and records tamper-evident receipts for supported checks.

> **Understand the system → Brief the agent → Verify the change → Record the evidence → Resume with context.**

| System | What it does | Where it stands |
| :--- | :--- | :--- |
| [**Garuda Engine**](https://github.com/myshra777-ai/garuda) | Dependency graphs, blast radius, policy checks, MCP tools, PR change briefs and evidence receipts | **Open source** · [v2.1.0](https://github.com/myshra777-ai/garuda/releases/tag/v2.1.0) |
| **Garuda Teams** | Organization-level change review, ownership, approvals and evidence | Commercial design-partner track |
| **Garuda Harness** | Bounded AI-agent execution, verification, recovery and handoff | Commercial development track |
| **Garuda Knowledge Base** | Living, code-verified institutional memory that belongs to the organization rather than a model provider | Planned · foundations implemented |

The Engine works locally without requiring model inference for supported deterministic checks. It is not a replacement for tests or human review. Teams and Harness are under development; the broader Knowledge Base is a planned product.

**Change your model. Keep your knowledge.** Compatible assistants can already recover authorized checkpoints in a shared workspace. My longer-term goal is to let different assistants resume engineering work using reliable, portable knowledge of what was built, why, and what remains unverified.

[Quick start](https://github.com/myshra777-ai/garuda/blob/main/QUICKSTART.md) · [Architecture](https://github.com/myshra777-ai/garuda/blob/main/docs/ARCHITECTURE.md) · [Public roadmap](https://github.com/myshra777-ai/garuda/blob/main/ROADMAP.md) · [Limitations](https://github.com/myshra777-ai/garuda/blob/main/docs/LIMITATIONS.md)

## Engineering evidence

I prefer to show what a system can do, how we tested it and where it failed.

### December 2026 research programme

| Research measurement | Recorded result |
| :--- | ---: |
| Repositories evaluated | **30** |
| External tools evaluated across applicable tasks | **8** |
| Local deterministic trials | **567** |
| Matching normalized graph fingerprints | **90/90** |
| Recorded graph relationships across the frozen corpus | **1,309,223** |
| Complete analysis flags | **20/30** |

These are maintainer-led, scoped research results from the [December evidence register](https://github.com/myshra777-ai/garuda/blob/main/docs/benchmarks/DECEMBER_2026_UPDATE.md), with a December 11 evidence cutoff. Repeatability does not imply completeness or correctness; these are not independent certification, release-binary measurements or a universal tool ranking.

### From benchmarks to real codebase audits

- [**Open-source architecture audit**](https://github.com/myshra777-ai/garuda/blob/main/docs/case-studies/OPEN_SOURCE_AUDIT_2026.md) — mapped 11 codebases (12.76 million source lines) on one laptop; reported dependency hubs, written-rule violations and rules that could not be checked automatically.
- [**Garuda × cloudflared**](https://github.com/myshra777-ai/garuda-cloudflared-evidence) — public offline evaluation with pinned inputs, synthetic controls, recorded runs and a documented miss in a live-agent candidate. No Cloudflare service was probed, and this is not a Cloudflare endorsement.
- [**Engine v2.1.0 verification**](https://github.com/myshra777-ai/garuda/blob/main/RELEASE_NOTES.md) — release checks for mixed-language graph analysis, test reporting, schema upgrades and target-specific evaluation. The notes also document remaining limitations.

[Reproduce the experiments](https://github.com/myshra777-ai/garuda/blob/main/docs/benchmarks/RESEARCH_RECORD.md) · [Inspect benchmark methodology](https://github.com/myshra777-ai/garuda/blob/main/BENCHMARKS.md) · [Follow engineering progress](https://github.com/myshra777-ai/garuda/blob/main/GARUDA_PROGRESS.md)

## Other projects

| Project | Focus |
| :--- | :--- |
| **Aether 2.0** | Independent project in my engineering portfolio. Currently private; technical details will follow when ready. |
| [**AWS streaming data pipeline**](https://github.com/myshra777-ai/aws-netflix-streaming-pipeline) | Near-real-time, serverless clickstream ingestion and analytics using Firehose, S3, Glue, Spark, Parquet and Athena. |

## About me

My background spans computer science, information technology, military science and strategic operations. I work across the full engineering lifecycle: designing systems, implementing them, deploying them, diagnosing failures and improving reliability.

I'm particularly interested in:

- Distributed systems, software architecture and deterministic computation
- AI infrastructure, agent orchestration and portable engineering memory
- Data engineering, cloud infrastructure, operational reliability and developer tooling
- Cryptographic provenance, verifiable evidence and applied software research

I build by questioning assumptions, implementing, breaking, measuring, correcting, retesting and publishing what the evidence actually supports. Failures are research findings, not inconvenient statistics.

## Let's work together

I'm looking to learn from engineers, open-source maintainers, AI infrastructure researchers, early design partners and investors building the next generation of software infrastructure.

If your team has a complex codebase, is losing context across AI sessions, or wants to challenge Garuda with a real engineering problem, I'd like to hear from you.

[**Try Garuda**](https://getgaruda.in/) · [**Open an issue**](https://github.com/myshra777-ai/garuda/issues) · [**Talk to me**](mailto:myshra777@gmail.com)

---

<div align="center">

**Build deliberately. Test relentlessly. Publish transparently.**

*सत्यमेव जयते · Satyamev Jayate · Truth alone triumphs.*

</div>
