# P4 · Agent SOC

**Tracks:** 🤖 AI · 🔒 Security · ☁️ Cloud · 🔁 DevOps
**Status:** ⬜ Starts after P2 and P3

## Goal

Build an AI agent that reads the cloud logs of P2 and P3, finds attacks and proposes a fix. A human approves each fix.

## Why it matters

Security teams get too many alerts. An agent can find the important ones. But logs are data that an attacker controls, so the agent itself is a target. Test the agent with the Injection Arena from P1.

## Milestones

| # | Build | Skill |
|---|---|---|
| 1 | OpenTelemetry traces and logs from P2 into one place | Observability |
| 2 | Attack scenarios on your own P2 service, with labels | Detection and response |
| 3 | Triage agent: it reads logs and ranks incidents | Agent loop, tool use |
| 4 | Evals: how many labeled attacks does the agent find? | Evals |
| 5 | Human approval before each fix | Multi-agent systems |
| 6 | Attack the agent with log injection, using P1 | Prompt injection, red-teaming |

## Result

Fill in when done: detection rate, cost for each incident, demo video.

## Lessons

Fill in after each milestone.
