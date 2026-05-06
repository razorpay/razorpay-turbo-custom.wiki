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
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures — AGENTS.md missing, .agents/ missing, no repo-skill docs, no CLAUDE.md |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (≥15 src files) — pre-compiled iOS SDK with binary XCFrameworks |
| C3 | Context freshness | 0 | 4 | No repo-skill docs; Freshness Score: 0/4 |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no SonarQube project found; no GitHub Actions CI |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC (Coralogix unavailable; wiki fallback: not_found) |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC (Coralogix unavailable; wiki fallback: not_found) |
| T2 | API & gRPC contract docs | 0 | 5 | No go.mod, buf.yaml, swagger, or openapi — iOS SDK, no server API |
| T3 | Devstack v2 readiness | 0 | 5 | No devstack support — iOS mobile SDK, not a backend service |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: N/A — not a deployed backend service |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | E2E SR: N/A — no E2E runs in 7d |
| D1 | Agent skill coverage in CI | 0 | 4 | No .github/workflows/ — no CI pipeline at all; only semgrep platform scan |
| D2 | Deployment automation | 0 | 4 | spinacode: not found — iOS pod, no backend deployment pipeline |
| D3 | CI speed & build hygiene | 0 | 3 | p50: N/A — no repo-owned CI jobs; only semgrep platform scan visible in check runs |
| D4 | Take-it-live config | 0 | 1 | absent — no take-it-live.yaml (non-Go repo; deterministic check skipped) |
| D5 | Baseline-monitoring | 0 | 2 | metrics: no (D5 script "worker" surface is a false positive from xcframework binary vendor files), dashboard: no, alert: no |

## Summary

`razorpay-turbo-custom` is a CocoaPod distributing Razorpay's Turbo in-app UPI SDK as pre-compiled iOS XCFrameworks (Swift, v2.1.10); it is not a backend service and most scorecard criteria are not applicable. The Testing and CI/CD pillars score zero because the repo has no GitHub Actions workflows, no SonarQube project, no devstack, and no deployment pipeline — only a platform-managed Semgrep scan runs on PRs. The only positive score is C2=4 due to trivially small source footprint (binary frameworks, no source-heavy directories requiring documentation). The single highest-leverage action is adding a `.github/workflows/` CI pipeline with build/test/lint steps and a `CLAUDE.md` describing the SDK's release process and usage patterns.
