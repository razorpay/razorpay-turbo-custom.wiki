# Agent Readiness Score — razorpay/razorpay-turbo-custom

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-03_

## Score Summary

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /24 | 16.7% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 0 | /15 | 0.0% | Not Ready |
| **Aggregate** | **4** | **/67** | **6.0%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E runs in 7d, excluded from denominator)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures; AGENTS.md missing, .agents/ missing |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (≥15 files); 100% coverage |
| C3 | Context freshness | 0 | 4 | No docs with sources/extracted_at frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | No Sonar project key found; UT: 0% |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | No Sonar project key found; SLIT: 0% |
| T1 (E2E) | E2E coverage | 0 | 5 | No Sonar project key found; E2E: 0% |
| T2 | API & gRPC contract docs | 0 | 5 | iOS SDK — no go.mod, no buf.yaml, no swagger/openapi |
| T3 | Devstack v2 readiness | 0 | 6 | Not found in kube-manifests dev/; no helmfile.yaml |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | No Coralogix metrics (no devstack deployment) |
| T4 (E2E SR) | E2E test success rate | N/A | — | No argo_workflows_e2e_status_total data (7d) |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no .github/workflows/ |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (v3 or root) |
| D3 | CI speed & build hygiene | 0 | 3 | No repo-owned CI jobs (only semgrep platform scan) |
| D4 | Take-it-live config | 0 | 1 | take-it-live.yaml absent |

## Summary

`razorpay-turbo-custom` is an iOS CocoaPod SDK library (Razorpay Turbo in-app UPI Payments, v2.1.9) — not a backend service — which explains most of the zero scores across Testing, CI/CD, and Devstack signals. The repo has no CI/CD workflows, no Sonar coverage, no spinacode deployment config, and no devstack presence whatsoever. The sole bright spot is C2 (navigability), which scores full marks because the repo is small and flat with no large subdirectories. The weakest pillar is Testing (0/28), driven by the complete absence of Sonar projects and E2E infrastructure. The single highest-leverage fix is bootstrapping `.agents/` and `AGENTS.md` with agent-ready plugin outputs (C1), which would immediately unlock context scoring and raise the aggregate out of "Not Ready" band.

---

*Cloned to `/tmp/agent-readiness-score-razorpay-turbo-custom` — re-run after changes are pushed.*
