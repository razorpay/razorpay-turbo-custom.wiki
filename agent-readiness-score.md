# Agent Readiness Score — razorpay/razorpay-turbo-custom

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-04_

## Summary Table

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /28 | 0.0% | Not Ready |
| CI/CD | 0 | /12 | 0.0% | Not Ready |
| **Aggregate** | **4** | **/54** | **7.4%** | **Not Ready** |

> Exceptions applied: `T4-E2E (N/A — no E2E run data available; service is a mobile iOS CocoaPod with no devstack/E2E infrastructure)`

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures, 2 warnings — AGENTS.md and .agents/ both missing |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (≥15 src files); coverage = 100% |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter |
| T1 (UT) | Unit test coverage | 0 | 3 | UT: 0% — no Sonar UT project found |
| T1 (SLIT) | SLIT / integration coverage | 0 | 6 | SLIT: 0% — not onboarded to MCC |
| T1 (E2E) | E2E coverage | 0 | 5 | E2E: 0% — not onboarded to MCC |
| T2 | API & gRPC contract docs | 0 | 5 | iOS CocoaPod — no go.mod, buf.yaml, swagger, or openapi |
| T3 | Devstack v2 readiness | 0 | 6 | Not in kube-manifests dev/; no helmfile.yaml |
| T4 (Uptime) | Devstack deployment SR | 0 | 3 | Uptime: 0% — no devstack deployment |
| T4 (E2E SR) | E2E test success rate | N/A | — | No E2E runs in last 7d; excluded from denominator |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no skills in CI |
| D2 | Deployment automation | 0 | 4 | spinacode: not found |
| D3 | CI speed & build hygiene | 0 | 3 | p50: N/A — no repo-owned CI workflows; only platform semgrep scan |
| D4 | Take-it-live config | 0 | 1 | take-it-live.yaml: absent |

## Summary

`razorpay-turbo-custom` is an iOS CocoaPod SDK (not a backend service), which explains why most backend-oriented signals score zero — there is no devstack, no Go-based API contract docs, no spinacode deployment, and no MCC-tracked test coverage. The only positive signal is codebase navigability (C2=4) because the repo is very small with no large subdirectories. The weakest pillars are Testing (0/28) and CI/CD (0/12), with neither MCC coverage nor any repo-owned CI workflows present. The single highest-leverage fix is adding an `AGENTS.md` at the root and a `.agents/skills/repo-skill/` structure to unlock C1 points, but more impactful long-term would be onboarding unit test coverage to SonarQube and wiring at least one agent skill (e.g. `code-review`) into CI.

---

*Cloned to `/tmp/agent-readiness-score-razorpay-turbo-custom` — re-run after changes are pushed.*
