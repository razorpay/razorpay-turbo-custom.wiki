# Agent Readiness Score — razorpay/razorpay-turbo-custom

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 29% | Not Ready |
| Testing | 0 | /30 | 0% | Not Ready |
| CI/CD | 0 | /14 | 0% | Not Ready |
| **Aggregate** | **4** | **/58** | **7%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures — AGENTS.md + .agents/ both missing |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (≥15 src files); 100% coverage |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project found |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — no MCC logs, no CI workflows, no wiki history |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — no MCC logs, no CI workflows, no wiki history |
| T2 | API & gRPC contract docs | 0 | 5 | iOS CocoaPod SDK — no REST/gRPC API; no swagger/openapi |
| T3 | Devstack v2 readiness | 0 | 5 | Not in kube-manifests dev/; mobile SDK — not a server-side service |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: N/A — no devstack deployment |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: N/A — no argo workflow runs |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no .github/ directory |
| D2 | Deployment automation | 0 | 4 | spinacode: not found (all 3 passes failed) |
| D3 | CI speed & build hygiene | 0 | 3 | p50: N/A — no GitHub Actions CI present |
| D4 | Take-it-live config | 0 | 1 | absent — no take-it-live.yaml |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (worker detection was false positive from vendored pods), dashboard: no, alert: no |

## Summary

This is an iOS Swift CocoaPod SDK (`razorpay-turbo-custom`) distributing pre-built frameworks for Razorpay Turbo in-app UPI payments. The repo scores its only points on C2 navigability since it is small with no large source directories, but earns 0 across every other signal because it lacks agentic scaffolding (AGENTS.md, .agents/, CLAUDE.md), has no CI pipeline at all, no SonarQube coverage, no Spinnaker deployment pipeline, and no devstack support (not applicable as a mobile SDK). The weakest pillars are Testing (0/30) and CI/CD (0/14) — unsurprising for a pre-compiled framework distribution repo. The single highest-leverage fix is adding an AGENTS.md and `.agents/skills/` repo-skill to unlock C1, followed by introducing a GitHub Actions workflow for release gating.
