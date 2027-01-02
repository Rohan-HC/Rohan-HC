<div align="center">

<a href="https://rohan-hc.github.io/">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=26&pause=1200&color=1D4ED8&center=true&vCenter=true&width=680&lines=Hi%2C+I%27m+Rohan;Applied+AI+%26+Backend+Engineer;Apache+Camel+Contributor;Building+evaluated+AI+agents" alt="Typing SVG" />
</a>

<p>
  <a href="https://rohan-hc.github.io/"><img src="https://img.shields.io/badge/Portfolio-rohan--hc.github.io-1D4ED8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="https://www.linkedin.com/in/rohanhc"><img src="https://img.shields.io/badge/LinkedIn-rohanhc-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:rohanhcedu@gmail.com"><img src="https://img.shields.io/badge/Email-rohanhcedu@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

<p>
  <img src="https://img.shields.io/badge/Apache%20Camel-3%20merged%20PRs-D22128?style=for-the-badge&logo=apache&logoColor=white" alt="Apache Camel" />
  <img src="https://img.shields.io/badge/MSc%20Advanced%20Computer%20Science-University%20of%20York-1D4ED8?style=for-the-badge&logo=academicons&logoColor=white" alt="MSc Advanced Computer Science, University of York" />
  <img src="https://img.shields.io/badge/Leeds%2C%20UK-Open%20to%20relocate-0F766E?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Leeds, UK — open to relocate" />
</p>

</div>

**Early-career software engineer** (MSc Advanced Computer Science, University of York) building **evaluated AI agents**, RAG pipelines and event-driven backends in Java, Python and Rust — systems that show their evidence through tests, evals, release gates and honest limits.

---

## Start here

### [RiskForge AI](https://github.com/Rohan-HC/RiskForgeAI) · [Live demo](https://riskforge-ai.pages.dev/)

[![CI](https://github.com/Rohan-HC/RiskForgeAI/actions/workflows/ci.yml/badge.svg)](https://github.com/Rohan-HC/RiskForgeAI/actions/workflows/ci.yml)
[![License: Apache 2.0](https://img.shields.io/badge/license-Apache--2.0-blue)](https://github.com/Rohan-HC/RiskForgeAI/blob/main/LICENSE)

Simulated financial-risk harness for testing tool-calling AI agents. It compares what an agent claims with what actually committed, then traces discrepancies back to tool calls, faults and policy decisions.

- Unsafe actions **15/30 → 0/30**
- Task completion **10/30 → 30/30**
- **104** automated tests

Run the demo (published on PyPI as `riskforge-ai` 0.2.1):

```bash
uvx riskforge-ai demo
```

---

## More projects

<table>
<tr>
<td width="50%" valign="top">

### IncidentPilot
LangGraph incident-response agent with deterministic evidence gates and human approval.

- Restricted tool calls + RAG
- **82** automated tests and CI
- [Case study](https://rohan-hc.github.io/projects/incidentpilot/)

[Repo](https://github.com/Rohan-HC/IncidentPilot)

</td>
<td width="50%" valign="top">

### NASA Mars RAG
Hybrid BM25 + dense retrieval over NASA papers with ACLs and citations.

- **94.1% Hit@4** on a 20-case benchmark
- Reciprocal rank fusion
- [Case study](https://rohan-hc.github.io/projects/mars/)

[Repo](https://github.com/Rohan-HC/Nasa-Mars_RAG)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### OrderFlow
Spring Boot order API with a Kafka transactional outbox.

- Idempotent consumers, retries, DLQs
- Testcontainers + Kubernetes
- [Case study](https://rohan-hc.github.io/projects/orderflow/)

[Repo](https://github.com/Rohan-HC/orderflow)

</td>
<td width="50%" valign="top">

### tiny-llm-from-scratch
A GPT-style LLM built end to end in 11 phases — byte-level BPE, transformer, training, LoRA, KV cache, quantization, evals and a guardrailed RAG/tool agent.

- **2,919 tests passing**
- [Case study](https://rohan-hc.github.io/projects/tiny-llm/)

[Repo](https://github.com/Rohan-HC/tiny-llm-from-scratch)

</td>
</tr>
</table>

---

## Merged open-source contributions

| Project | What landed | Links |
|---|---|---|
| **Apache Camel 4.25.0** | 3 merged PRs adding `application-json` DataType transformers for Jira, Solr and AWS (S3, SQS, EC2), with 96 unit tests and docs | [#32491](https://github.com/apache/camel/pull/32491) · [#32493](https://github.com/apache/camel/pull/32493) · [#32495](https://github.com/apache/camel/pull/32495) · [all PRs](https://github.com/apache/camel/pulls?q=is%3Apr+author%3ARohan-HC) |
| **rocketmq-rust** | Merged refactor naming the three one-way handler rejection cases in `rocketmq-transport` | [#16182](https://github.com/mxsm/rocketmq-rust/pull/16182) |
| **hol-guard** | Fixed OpenCode plugin detection in the scanner: npm-packaged OpenCode plugins are recognised from `package.json` and their manifest preferred over stray Codex manifests; OpenCode scans also run skill-security and MCP analyzer checks | [#11183](https://github.com/hashgraph-online/hol-guard/pull/11183) |
| **clevis** | Fixed horizontal page overflow in the Next.js app shell (`min-w-0` on `SidebarInset`, positioned jobs-table scroll wrapper) with regression tests | [#2482](https://github.com/nazarli-shabnam/clevis/pull/2482) |

<details>
<summary><strong>Open PRs in review (3)</strong></summary>

- [foundry-rs/foundry #19756](https://github.com/foundry-rs/foundry/pull/19756) — `feat(cast): infer storage layout from bytecode`
- [Graphify-Labs/graphify #6310](https://github.com/Graphify-Labs/graphify/pull/6310) — Objective-C protocol literal references
- [mem0ai/mem0 #8444](https://github.com/mem0ai/mem0/pull/8444) — clear existing SQLite entity links on Memory.reset()

</details>

---

## Tech I build with

<p>
  <img src="https://skillicons.dev/icons?i=java,python,spring,fastapi,docker,kubernetes,postgres,kafka,redis,azure,aws,git,githubactions,linux&perline=14" alt="Java, Python, Spring, FastAPI, Docker, Kubernetes, PostgreSQL, Kafka, Redis, Azure, AWS, Git, GitHub Actions, Linux" />
</p>

---

## GitHub activity

<div align="center">

<img src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=Rohan-HC&theme=tokyonight" alt="Profile summary" width="100%" />

<img src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=Rohan-HC&theme=tokyonight" alt="Repos per language" width="49%" />
<img src="https://github-profile-summary-cards.vercel.app/api/cards/most-commit-language?username=Rohan-HC&theme=tokyonight" alt="Most commit language" width="49%" />

<img src="https://streak-stats.demolab.com?user=Rohan-HC&theme=tokyonight&hide_border=true" alt="GitHub streak" width="100%" />

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Rohan-HC&theme=tokyo-night&hide_border=true" alt="Activity graph" width="100%" />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rohan-HC/Rohan-HC/output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rohan-HC/Rohan-HC/output/snake.svg" />
  <img alt="Snake animation of my contribution graph" src="https://raw.githubusercontent.com/Rohan-HC/Rohan-HC/output/snake.svg" width="100%" />
</picture>

</div>

---

## What I'm looking for

Graduate / early-career software engineering roles in **backend, platform or AI engineering** (UK, open to relocate). If you're hiring or just want to talk about agent evaluation, RAG or Apache Camel, email me at [rohanhcedu@gmail.com](mailto:rohanhcedu@gmail.com).

<details>
<summary><strong>About the forks</strong></summary>

Forks in this account are branches used to open pull requests upstream. The merged ones are listed above.

</details>
