# Standards: NIST AI RMF as the main frame

I do not learn every detail of each tool. I learn to **understand, measure and respond** to the risk of AI systems. NIST AI RMF names these steps. I use it as the frame across all 4 tracks.

## NIST AI RMF track

| Function | What it means | My skills | My proof |
|---|---|---|---|
| **Govern** | Rules, roles and approval for AI | Threat modeling, human approval for agent actions | P2 threat model, P4 approval step |
| **Map** | Context and risks: who is affected and how | OWASP LLM Top 10, MITRE ATLAS, STRIDE | P1 attack tags, P2 threat model |
| **Measure** | Evals, red-teaming, metrics | Evals, LLM-as-judge, prompt injection, observability | P1 scorecard, P4 detection rate |
| **Manage** | Controls, incidents, rollback | Secrets management, supply chain, release strategies, detection and response | P2 controls, P3 signed images, P4 fixes |

**Status:** ⬜ Not started · 🟨 Learning · ✅ Proven

| Function | Status | Proof |
|---|---|---|
| Govern | ⬜ | |
| Map | 🟨 | [P1 attack tags](https://github.com/jhehey99/injection-arena/blob/master/docs/standards.md) |
| Measure | 🟨 | P1 milestone 1 (in progress) |
| Manage | ⬜ | |

## Other standards that I use

| Standard | Use | Where |
|---|---|---|
| OWASP Top 10 for LLM Applications 2025 | The common risks of LLM apps | P1, P4 |
| MITRE ATLAS | Attacker techniques against AI systems | P1, P4 |
| STRIDE | Threat model of a cloud service | P2 |
| SLSA | Levels of supply chain security | P3 |
| ISO/IEC 42001 | AI management system for a company. Read only, no certificate | Later |

## Rule

Each project result names the standard and the function that it proves. Example: "P1 milestone 1 measures LLM01 on 10 attacks (NIST Measure)."
