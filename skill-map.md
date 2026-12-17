# Skill map

**Levels:** L1 Foundation · L2 Practitioner · L3 Advanced
**Status:** ⬜ Not started · 🟨 Learning · ✅ Proven (with a proof link)

A skill gets ✅ only when a project or a log entry proves it. Then add it to "What I can do" in the [README](README.md).

## ☁️ Cloud (Azure first)

| Skill | Level | Project | Status | Proof |
|---|---|---|---|---|
| Identity: Entra ID, RBAC, managed identity | L1 | P2 | ⬜ | |
| Containers on Azure Container Apps | L1 | P2 | ⬜ | |
| Infrastructure as code: Bicep or Terraform | L2 | P2 | ⬜ | |
| Networking: VNet, private endpoints, DNS | L2 | P2 | ⬜ | |
| Cost control: budgets, scale to zero | L2 | P2 | ⬜ | |
| Reliability: multi-region, failover | L3 | later | ⬜ | |

## 🔁 DevOps

| Skill | Level | Project | Status | Proof |
|---|---|---|---|---|
| CI with GitHub Actions | L1 | P1 | ⬜ | |
| Containers: Docker, small images, image scans | L1 | P2 | ⬜ | |
| CD with OIDC to Azure (no stored secrets) | L2 | P3 | ⬜ | |
| Observability: OpenTelemetry traces, logs, metrics | L2 | P4 | ⬜ | |
| Release strategies: canary, rollback | L3 | P2 | ⬜ | |
| Supply chain: SBOM, image signing, provenance | L3 | P3 | ⬜ | |

## 🤖 AI

| Skill | Level | Project | Status | Proof |
|---|---|---|---|---|
| Agent loop and tool use (no framework) | L1 | P1 | 🟨 | |
| Evals and LLM-as-judge | L2 | P1 | ⬜ | |
| MCP servers and clients | L2 | P1 | ⬜ | |
| Frameworks: LangGraph, Microsoft Agent Framework, Claude Agent SDK | L2 | P1 | ⬜ | |
| Multi-agent systems | L3 | P1, P4 | ⬜ | |
| Agent observability and cost control | L3 | P4 | ⬜ | |

## 🔒 Security

| Skill | Level | Project | Status | Proof |
|---|---|---|---|---|
| OWASP Top 10 for LLM applications | L1 | P1 | 🟨 | |
| Threat modeling with STRIDE | L1 | P2 | ⬜ | |
| Secrets management: Key Vault, no secrets in code | L1 | P2 | ⬜ | |
| Prompt injection and AI red-teaming | L2 | P1 | 🟨 | |
| Supply chain security | L3 | P3 | ⬜ | |
| Detection and response with cloud logs | L3 | P4 | ⬜ | |

## Projects

| # | Project | ☁️ | 🔁 | 🤖 | 🔒 |
|---|---|---|---|---|---|
| P1 | [Injection Arena](projects/01-injection-arena.md) | | ● | ● | ● |
| P2 | [Arena on Azure](projects/02-arena-on-azure.md) | ● | ● | | ● |
| P3 | [Signed pipeline](projects/03-signed-pipeline.md) | ● | ● | | ● |
| P4 | [Agent SOC](projects/04-agent-soc.md) | ● | ● | ● | ● |
