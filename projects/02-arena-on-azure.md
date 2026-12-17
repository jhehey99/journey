# P2 · Arena on Azure

**Tracks:** ☁️ Cloud · 🔁 DevOps · 🔒 Security
**Status:** ⬜ Starts after P1 milestone 2

## Goal

Run the Injection Arena as a secure, low-cost service on Azure. Other people can submit an agent and get a score.

## Why it matters

A real service needs identity, networking, secrets and cost control. A tutorial app does not teach these.

## Milestones

| # | Build | Skill |
|---|---|---|
| 1 | Threat model of the service (STRIDE), before code | Threat modeling |
| 2 | Docker image of the arena, small and scanned | Containers |
| 3 | Bicep or Terraform for Container Apps, Key Vault, Log Analytics | Infrastructure as code |
| 4 | Managed identity to Key Vault. No keys in code or in settings | Identity, secrets management |
| 5 | Private endpoints and a VNet | Networking |
| 6 | Scale to zero, a budget, canary release with rollback | Cost control, release strategies |

## Result

Fill in when done: architecture diagram, monthly cost, threat model.

## Lessons

Fill in after each milestone.
