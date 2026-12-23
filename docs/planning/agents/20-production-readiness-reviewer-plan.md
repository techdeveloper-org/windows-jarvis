# Production Readiness Review (PRR) Go/No-Go Plan — Windows Jarvis

- **Agent:** `production-readiness-reviewer`
- **Domain Scope:** Pre-Launch Production Readiness Review (PRR) Go/No-Go Gate, Risk-Tiered Review Depth, Dependency-Readiness DAG Propagation, Readiness-Debt Decay, Crow-AMSAA Bake Time, Automated Feedback-Loop Wiring, and PRR Score Calibration
- **Gate Position:** Final Gate before **Phase 5 Release**
- **Exact Skills Read & Cited:**
  - `agents/production-readiness-reviewer/agent.md`
  - `skills/production-readiness-review-core/SKILL.md`

---

## 1. Risk-Tiered Review Depth (`production-readiness-review-core` §2, M2)

- **BlastRadius = 2**, **Reversibility = 3** (inverse; rollback & `--dry-run` exist), **UserImpact = 3**.
- **Resulting Tier:** **Tier 2 — Full PRR with All Specialist Agents** (escalates to **Tier 3 Staged/Canary Rollout** if installer modifies system-wide PATH/services or enables cloud LLM telemetry).

---

## 2. Two-Tier PRR Gate: Blocking vs. Advisory (`M1`)

`Ready = ( Π b_i = 1 ) AND ( Σ w_j · a_j >= 0.80 )`

### 2.1 Tier A — Blocking Criteria (`B1–B9`, 100% PASS Required)
| ID | Category | Consumed Evidence Source | Pass Condition |
|---|---|---|---|
| **B1** | Functional & Safety QA | `qa-testing-agent` | Triad tests + `--dry-run` + Kill Switch `100%` pass; `0` P0/P1 defects |
| **B2** | Observability & SLOs | `site-reliability-engineer` | Local OTel 3-pillars live, `RB-01..RB-05` linked, error budget `> 0%` |
| **B3** | Security & Guardrails | `security-defense-architect` | LLM01 Aho-Corasick, OS allow/deny-list, DPAPI, UIPI cleared (`0` Critical/High) |
| **B4** | Harness & Replay | `harness-evaluation-engineer` | `.jarvis-trace.jsonl` replay & McNemar/Wilson gates passing |
| **B5** | Supply Chain / CVEs | `dependency-vulnerability-analyst` | CycloneDX/SPDX SBOM `>= 95%`, `0` KEV/unmitigated Criticals, licenses clean |
| **B6** | Performance & Soak | `performance-testing-engineer` | Tier 0 `<50ms`, Tier 1 `<300ms`, Kill `<50ms` P99.9, soak `<5 MB/hr`, `ρ <= 0.80` |
| **B7** | Rollback Path | `devops-engineer` / `dotnet-desktop-engineer` | MSIX/MSI & config rollback drill `< 5 min` |
| **B8** | Dependencies (DAG) | `production-readiness-reviewer` | All upstream DAG nodes `Ready(u) = 1` |
| **B9** | Regulatory / Compliance | `security-defense-architect` | DPDP/CERT-In sign-off or `N/A (local-only)` attestation |

### 2.2 Tier B — Advisory Criteria (`A1–A5`, Weighted Sum `>= 0.80`)
- `A1` (`0.25`): Runbook tabletop dry-run (`RB-01..RB-05`)
- `A2` (`0.20`): Alert noise tuning on soak data
- `A3` (`0.20`): Installer UX & tray accessibility on clean Win11 VM
- `A4` (`0.20`): Capacity headroom (`ρ <= 0.65` nominal on 15.4 GB)
- `A5` (`0.15`): Architecture & Golden Trace docs current

---

## 3. Dependency-Readiness DAG & Readiness-Debt Register (`M6`)

- Topological Kahn's check across `N1 (.NET Host) .. N6 (Phase 5 Installer)` surfaces the exact first un-ready upstream node and criterion if blocked.
- Deferred advisory items enter the Readiness-Debt Register (`DebtCost(t) = DebtCost(0) · (1 + r)^t`); any item whose projected debt exceeds launch-delay cost is **reclassified as Blocking**.

---

## 4. Rollback Drill, Crow-AMSAA Bake Time & Score Calibration

- **Rollback Drill:** Verify `v_prev -> v_candidate -> v_prev` on clean Win11 VM leaves zero orphaned processes and preserves DPAPI credentials.
- **Crow-AMSAA Bake Time (`M3`):** Staged canary ring continues until rolling NHPP exponent stabilizes (`H_0: β <= 1`).
- **Automated Feedback Loop (`M4`) & Calibration (`M5`):** Wire crash/OTel anomalies and `RB-01..RB-05` triggers to issue backlog; calibrate PRR weights via logistic regression + Brier score every 10 releases.
