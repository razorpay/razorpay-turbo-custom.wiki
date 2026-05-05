# Agent Readiness Score — razorpay/razorpay-turbo-custom

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-05_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /27 | 0% | Not Ready |
| CI/CD | 0 | /12 | 0% | Not Ready |
| **Aggregate** | **4** | **/53** | **7.5%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no argo workflow E2E runs in last 7 days; excluded from denominator)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures: AGENTS.md missing, .agents/ missing, .claude/ missing, all repo-skill modules missing, agentfill not installed — both AGENTS.md and .agents/ absent → score 0 |
| C2 | Codebase navigability | 4 | 4 | 100%: no qualifying subdirectories with ≥15 source files (iOS CocoaPod with thin Pod/ structure) |
| C3 | Context freshness | 0 | 4 | No repo-skill docs present; no frontmatter to evaluate |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% (no SonarQube project key; iOS mobile SDK, no server-side UT reporting) |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% (no MCC logs in 30-day window — not onboarded) |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% (no MCC logs in 30-day window — not onboarded) |
| T2 | API & gRPC contract docs | 0 | 5 | No APIs: iOS CocoaPod with no go.mod, buf.yaml, swagger.yaml, or openapi.yaml; no server-side contract |
| T3 | Devstack v2 readiness | 0 | 5 | No devstack support: no kube-manifests/dev/razorpay-turbo-custom/ entry, no helmfile.yaml in service repo |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: 0% (no devstack deployment data in nonprod Coralogix) |
| T4 (E2E SR) | E2E test success rate | N/A | — | E2E SR: N/A (no argo workflow runs in 7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/ directory; none of the standard platform skills present |
| D2 | Deployment automation | 0 | 4 | spinacode: not found (iOS CocoaPod; no Spinnaker pipeline applicable) |
| D3 | CI speed & build hygiene | 0 | 3 | No .github/workflows/ directory; no GitHub Actions CI at all |
| D4 | Take-it-live config | 0 | 1 | absent |

## Summary

`razorpay-turbo-custom` is an iOS CocoaPod (Swift) that packages Razorpay's Turbo in-app UPI payment flow, so most backend SDLC scoring dimensions don't apply — there are no server-side APIs, no Spinnaker pipelines, no devstack, and no GitHub Actions workflows. The sole bright spot is C2 (4/4): the repo has no large source-heavy subdirectories requiring AGENTS.md coverage. The entire Context pillar is otherwise 0 because AGENTS.md, .agents/, .claude/, and all repo-skill knowledge docs are completely absent. The single highest-leverage fix is adding a root-level AGENTS.md describing the Pod/ directory structure (core/, headless/, ui/) and how the CocoaPod is versioned and released, giving agents a reliable orientation point before exploring the framework's codebase.

---

*Cloned to `/tmp/agent-readiness-score-razorpay-turbo-custom` — re-run after changes are pushed.*
