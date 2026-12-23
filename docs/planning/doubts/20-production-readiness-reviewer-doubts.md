# Agent 20 Doubts: `production-readiness-reviewer`

> **Plan File:** [`20-production-readiness-reviewer-plan.md`](../agents/20-production-readiness-reviewer-plan.md)  
> **Status:** Resolved

1. **Question:** Given `README.md` commits to a **privacy-first, local-first** architecture (and Agent 13 uses local OTel), are **Crow-AMSAA Canary Bake Time (`M3`)** and **Automated Feedback-Loop Wiring (`M4`)** scoped strictly to local soak / opt-in beta testing, rather than remote crash/telemetry collection?
   - *Context / Why it matters:* Agent 20 §1 escalates to Tier 3 Staged/Canary Rollout if cloud telemetry is enabled, and §4 wires crash/OTel anomalies to the issue backlog and tracks a rolling canary NHPP exponent (`H_0: β <= 1`). Shipping background telemetry without explicit user opt-in would violate the project's privacy-first promise.
   - **Resolution:** **Resolved.** Scope `M3` (Crow-AMSAA) and `M4` strictly to **local soak / opt-in beta testing**; zero background remote crash or telemetry collection by default.

2. **Question:** For `B9` (Regulatory / Compliance: "DPDP/CERT-In sign-off or `N/A (local-only)` attestation"), does supporting optional user-supplied cloud LLM API keys in Tier 2 still qualify as `N/A (local-only)` or require a formal privacy/data-handling disclosure in the installer and docs?
   - *Context / Why it matters:* `B9` is a Blocking PRR gate (`100%` pass required). Ambiguity over whether optional cloud LLM fallback triggers DPDP/CERT-In documentation could stall Phase 5 Go/No-Go sign-off.
   - **Resolution:** **Resolved.** Because Tier 2B Cloud API is **hard-disabled by default** (`local-only` default), `B9` qualifies as `N/A (local-only)` with an explicit **opt-in privacy notice** shown in Settings & `docs/privacy.md` when a user enables a cloud API key.

3. **Question:** What is the canonical Windows release/rollback package format—**MSIX + portable ZIP** (per Agent 15 `devops-engineer`) or **MSIX/MSI** (per Agent 20 `B7`)—and will the `< 5 min` `v_prev -> v_candidate -> v_prev` rollback drill (preserving DPAPI credentials) be automated on a VM or executed as a manual checklist?
   - *Context / Why it matters:* `B7` (Rollback Path) and `A3` (Installer UX on clean Win11 VM) directly depend on whether MSI, MSIX, or portable ZIP is the official installer, and portable ZIPs have no built-in OS rollback transaction.
   - **Resolution:** **Resolved.** Canonical release format is **Portable ZIP (primary)** + **MSIX (when signed)**; `B7` rollback drill restores `v_prev` ZIP/MSIX while preserving `%LocalAppData%\WindowsJarvis\` & DPAPI Credential Manager entries (`< 5 min`, scripted checklist + VM verification).

4. **Question:** What are the exact 6 nodes `N1..N6` in the Dependency-Readiness DAG (§3), and what concrete numeric rubric defines `A1–A5` (`0.25, 0.20, 0.20, 0.20, 0.15` for `>= 0.80`) and `DebtCost(t)` reclassification before 10 releases exist for logistic-regression calibration (`M5`)?
   - *Context / Why it matters:* Currently only `N1 (.NET Host)` and `N6 (Phase 5 Installer)` are named, and `DebtCost(0)`, `r`, and `launch-delay cost` have no concrete values—meaning Advisory-to-Blocking reclassification (`M6`) and the `>= 0.80` score gate cannot be evaluated deterministically.
   - **Resolution:** **Resolved.** Lock `N1..N6`: `N1` `.NET Host`, `N2` `Python Worker + IPC`, `N3` `Voice Pipeline`, `N4` `Tier 2 Router/Harness`, `N5` `WPF HUD/HITL`, `N6` `Phase 5 Packaging/Docs`. Use fixed Phase 5 weights `A1..A5` (`>= 0.80` threshold) and defer `M5` logistic-regression calibration until `>= 10` releases exist.
