# Agent Readiness Score — razorpay/razorpay-turbo-custom

> Scored by `/agent-readiness-score`. Band scale: <30 Not Ready | 30–54 Needs Work | 55–79 Assisted | 80+ Ready.

_Last scored: 2026-05-07_

| Pillar | Score | /Max | % | Band |
|--------|-------|------|---|------|
| Context | 4 | /14 | 28.6% | Not Ready |
| Testing | 0 | /30 | 0.0% | Not Ready |
| CI/CD | 0 | /14 | 0.0% | Not Ready |
| **Aggregate** | **4** | **/58** | **6.9%** | **Not Ready** |

## Sub-criterion Breakdown

| # | Sub-criterion | Score | Max | Key Evidence |
|---|--------------|-------|-----|--------------|
| C1 | Agent-ready plugin outputs | 0 | 6 | 20 failures — AGENTS.md, .agents/, .claude/, CLAUDE.md all missing |
| C2 | Codebase navigability | 4 | 4 | No qualifying subdirs (≥15 src files); 100% navigability coverage |
| C3 | Context freshness | 0 | 4 | No repo-skill docs with frontmatter found |
| T1 (UT) | Unit test coverage | 0 | 4 | No SonarQube project found; no unit tests detected |
| T1 (SLIT) | SLIT / integration coverage | 0 | 4 | No SLIT coverage found in Coralogix MCC logs |
| T1 (E2E) | E2E coverage | 0 | 4 | No E2E coverage — BrowserStack 404, no Argo workflows |
| T2 | API & gRPC contract docs | 0 | 5 | iOS CocoaPod SDK — no REST/gRPC API; no proto/swagger/openapi found |
| T3 | Devstack v2 readiness | 0 | 4 | Not in kube-manifests dev/; mobile SDK not deployable as server service |
| T4 (Uptime) | Devstack deployment SR | 0 | 4 | No kube deployment in nonprod namespace razorpay-turbo-custom |
| T4 (E2E SR) | E2E test success rate | 0 | 3 | No argo_workflows_e2e_status_total metrics found |
| D1 | Agent skill coverage in CI | 0 | 4 | No .agents/skills/; no .github/ directory present |
| D2 | Deployment automation | 0 | 4 | Not found in spinacode (all 3 lookup passes failed) |
| D3 | CI speed & build hygiene | 0 | 4 | No GitHub Actions CI workflows; p50 CI duration not measurable |
| D4 | Take-it-live config | 0 | 1 | take-it-live.yaml absent |
| D5 | Baseline monitoring | 0 | 4 | No baseline metrics; no vajra-iac dashboard; no alert-rules entry |

## Summary

`razorpay-turbo-custom` is an iOS Swift CocoaPod SDK distributing pre-built `.xcframework` binaries for Razorpay Turbo in-app UPI payments. The repo scores its only 4 points on C2 navigability (small repo with no large source directories). Every other signal scores 0 because:

- **Context (C1, C3):** No agentic scaffolding — AGENTS.md, .agents/, .claude/, and CLAUDE.md are all absent. No freshness frontmatter in any docs.
- **Testing (T1–T4):** No CI pipeline exists (no .github/workflows/), no SonarQube project, no Coralogix MCC coverage logs, no BrowserStack project, no Argo E2E workflows. As a mobile SDK, T2/T3/T4 are structurally N/A but not formally excepted.
- **CI/CD (D1–D5):** No GitHub Actions, no Spinnaker pipeline in spinacode, no take-it-live.yaml, no devstack deployment, no baseline monitoring dashboard or alerts.

The repo had 0 commits since the last scoring run (2026-05-06), so scores are unchanged.

**Highest-leverage fixes:**
1. Add AGENTS.md + `.agents/skills/repo-skill/` to unlock C1 (up to +6 points)
2. Add a GitHub Actions workflow for release gating to enable D3 scoring
3. Consider formal exceptions for T2, T3, T4-Uptime, T4-E2E, D2, D4, D5 if this SDK will never be deployed as a server-side service
