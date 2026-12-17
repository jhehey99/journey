# P3 · Signed pipeline

**Tracks:** 🔁 DevOps · 🔒 Security · ☁️ Cloud
**Status:** ⬜ Starts after P2 milestone 3

## Goal

Make a pipeline that proves where each container image comes from. Azure runs only signed images.

## Why it matters

Attackers now attack the build pipeline, not only the app. Supply chain security is a skill that few engineers have.

## Milestones

| # | Build | Skill |
|---|---|---|
| 1 | GitHub Actions deploys to Azure with OIDC. No stored secrets | CD with OIDC |
| 2 | Dependency scan and image scan. The build fails on a critical finding | Supply chain security |
| 3 | SBOM for each image | Supply chain security |
| 4 | Sign each image. Add build provenance | Supply chain security |
| 5 | Azure refuses an unsigned image | Supply chain security, identity |
| 6 | Attack your own pipeline: try to push a bad image. Record the result | Red-teaming |

## Result

Fill in when done: the pipeline diagram, a recording of the refused bad image.

## Lessons

Fill in after each milestone.
