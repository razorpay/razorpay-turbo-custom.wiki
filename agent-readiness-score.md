# Agent Readiness Score — razorpay/razorpay-turbo-custom

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-06_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.5% | Not Ready |
| Testing | 0 | /30 | 0.0% | Not Ready |
| CI/CD | 0 | /14 | 0.0% | Not Ready |
| **Aggregate** | **4** | **/58** | **6.9%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures; AGENTS.md + .agents/ both missing |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (≥15 src files) — pre-compiled iOS SDK with binary frameworks |
| C3 | Context freshness | 0 | 4 | No repo-skill docs; Freshness Score: 0/4 |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no Sonar project found |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | No go.mod, no buf.yaml, no swagger/openapi — iOS SDK, no server API |
| T3 | Devstack v2 readiness | 0 | 5 | No devstack support — iOS mobile SDK, not a backend service |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: no data (7d) — not applicable |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: no data (7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .github/workflows/ — no CI at all |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — iOS pod, no backend deployment pipeline |
| D3 | CI speed & build hygiene | 0 | 3 | p50: no repo-owned CI; only semgrep platform scan visible |
| D4 | Take-it-live config | 0 | 1 | absent |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (worker surface false positive from xcframework binary), dashboard: no, alert: no |

## Summary

razorpay-turbo-custom is a CocoaPod distributing Razorpay's Turbo in-app UPI SDK as pre-compiled iOS frameworks (Swift v2.1.10); it is not a backend service and most scorecard criteria do not apply. The Testing and CI/CD pillars score zero because the repo has no GitHub Actions workflows, no Sonar project, no devstack, and no deployment pipeline. The only positive is C2=4 due to the trivially small source footprint (binary frameworks, no source-heavy directories to document). The single highest-leverage action is adding a `.github/workflows/` CI pipeline with basic build/test/lint steps and a `CLAUDE.md` to describe the SDK's release process and usage patterns.
