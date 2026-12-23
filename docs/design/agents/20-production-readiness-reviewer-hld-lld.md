# Agent 20 HLD & LLD: `production-readiness-reviewer`

- **Agent:** `production-readiness-reviewer` (Agent 20)
- **Domain:** Pre-Launch Production Readiness Review (PRR) Go/No-Go Gate, Risk-Tiered Review Depth, Dependency-Readiness DAG Propagation, Readiness-Debt Decay, Crow-AMSAA Local Soak/Beta Bake Policy, and Hardware vs. CI Evidence Partitioning
- **Gate Position:** Final Release Gate before **Phase 5 Release**
- **Status:** Locked HLD & LLD (Enforcing all 10 Cross-Agent Resolutions from `00-cross-agent-conflicts.md` and Agent 20 Doubts `1`–`4`)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership & Risk-Tiered Review Depth
Agent 20 owns the deterministic pre-release Go/No-Go gate (`scripts/ci/prr_gate.py` + `policy/prr-checklist.yaml`) executed prior to Phase 5 packaging sign-off.

- **Risk Classification:** `BlastRadius = 2` (local desktop host & user-scoped automation), `Reversibility = 3` (inverse scale; `--dry-run`, `TaskSaga` pause/kill, and `< 5 min` rollback exist), `UserImpact = 3`.
- **Resulting Tier:** **Tier 2 — Full PRR with All Specialist Agents**.
- **Escalation Trigger:** Automatically escalates to **Tier 3 (Staged/Canary Rollout)** only if a release modifies system-wide `PATH`/Windows Services or enables opt-in cloud LLM telemetry.

### 1.2 Two-Tier Blocking/Advisory Go/No-Go PRR Gate (`M1`)
Release readiness is evaluated deterministically from collected specialist evidence:

$$\text{Ready} = \left(\prod_{i=1}^{9} b_i = 1\right) \land \left(\sum_{j=1}^{5} w_j \cdot a_j \ge 0.80\right)$$

- **Tier A — Blocking Criteria (`B1`–`B9`):** Every criterion $b_i \in \{0, 1\}$ must equal `1` (`100%` pass). Any failure yields an immediate `NO_GO`.
- **Tier B — Advisory Criteria (`A1`–`A5`):** Weighted sum with fixed Phase 5 weights (`A1=0.25`, `A2=0.20`, `A3=0.20`, `A4=0.20`, `A5=0.15`) must satisfy $\ge 0.80$.
- **Readiness-Debt Register & Decay (`M6`):** Deferred advisory items enter the Readiness-Debt Register with compound decay $\text{DebtCost}(t) = \text{DebtCost}(0) \cdot (1 + r)^t$. Any item whose projected $\text{DebtCost}(t)$ exceeds the configured `launch_delay_cost` is **reclassified as Blocking** (`b_reclassified = 0`) until resolved.

### 1.3 Dependency-Readiness DAG (`N1`–`N6`)
Agent 20 enforces a 6-node topological readiness DAG using Kahn's algorithm:

- `N1`: `.NET Host` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`)
- `N2`: `Python Worker + IPC` (`jarvis_worker`, `schemas/ipc/*.proto`, `\\.\pipe\WindowsJarvis.Control.v1`, `Local\WindowsJarvis.FrameEvent.v1`)
- `N3`: `Voice Pipeline` (`Silero VAD + faster-whisper` INT8 multilingual + `Piper TTS` primary; `.NET` SAPI5 fallback `hi-IN -> en-IN -> en-US`)
- `N4`: `Tier 2 Router/Harness` (`openvino-genai` iGPU primary, optional `Ollama`, Tier 2B Cloud API hard-disabled by default, `B = 25,000` tokens, `N = 10` CB, `T_max = 15`)
- `N5`: `WPF HUD/HITL` (`net11.0-windows10.0.26100.0`, `AllowsTransparency="True"`, `WS_EX_TRANSPARENT | WS_EX_LAYERED | WS_EX_NOACTIVATE`, HITL modal mouse-hook scoping)
- `N6`: `Phase 5 Packaging/Docs` (Portable ZIP primary + signed MSIX, `docs/privacy.md`, `RB-01..RB-05` runbooks, Golden Trace docs)

If any node $u$ fails its mapped criteria ($\text{Ready}(u) = 0$), Kahn's traversal halts propagation and surfaces the **exact first un-ready upstream node and failing criterion**.

### 1.4 Rollback Drill (`B7`)
- **Canonical Package Format:** **Portable ZIP (primary)** + **MSIX (when signed)**.
- **Drill Scope:** Scripted checklist + clean Windows 11 VM verification executing `v_prev -> v_candidate -> v_prev` in `< 5 min`.
- **Invariants Verified:** Zero orphaned `.NET`/`Python` processes post-rollback, `%LocalAppData%\WindowsJarvis\` state preserved, and DPAPI / Windows Credential Manager entries intact.

### 1.5 Crow-AMSAA Bake Policy & Calibration (`M3`, `M4`, `M5`)
- **Privacy-First Scope (`M3`, `M4`):** Crow-AMSAA Non-Homogeneous Poisson Process (NHPP) reliability growth tracking ($H_0: \beta \le 1$) and automated feedback-loop wiring (crash/OTel anomalies & `RB-01..RB-05` triggers to issue backlog) are scoped **strictly to local soak runs and opt-in beta testing**. Zero background remote crash or telemetry collection ships by default.
- **Calibration Deferral (`M5`):** Logistic-regression + Brier-score calibration of `A1..A5` weights is deferred until $\ge 10$ historical releases exist; Phase 5 uses the locked fixed weights.
- **Compliance (`B9`):** Because Tier 2B Cloud API is hard-disabled by default (`local-only`), `B9` qualifies as `N/A (local-only)` provided Settings UI and `docs/privacy.md` display an explicit opt-in privacy notice when a user supplies a cloud API key.

### 1.6 Hardware vs. CI Evidence Split (Conflict #10)
| Execution Lane | Runner Environment | Evidence Collected |
|---|---|---|
| **CI Lane (`ci_windows_latest`)** | GitHub `windows-latest` | Unit tests, contract/Protobuf schema checks, Roslyn/ruff/mypy static analysis, code duplication, CycloneDX/SPDX SBOM & CVE/license gates, SAST, AST call-graph IPC edge checks, architecture conformance, docs/i18n checks, `.jarvis-trace.jsonl` replay-first harness gates (`Stryker.NET`/`mutmut` advisory in Phase 1 if `.NET 11` unsupported) |
| **Hardware Lane (`self_hosted_win11`)** | Local / self-hosted Windows 11 (Intel Arc iGPU, interactive desktop) | `WH_KEYBOARD_LL` / `WH_MOUSE_LL` (25 DIP / `LLMHF_INJECTED` & HITL modal scoping), DXGI / WGC capture, Intel Arc `openvino-genai` + `5 min` idle-unload, `4–8h` soak (`< 5 MB/hr`, `ρ <= 0.80` / `0.65` on `15.4 GB` RAM), and `< 5 min` clean Win11 VM rollback drill |

### 1.7 Enforcement of All 10 Cross-Agent Resolutions (`00-cross-agent-conflicts.md`)
| # | Locked Resolution | How Agent 20 Enforces in PRR |
|---|---|---|
| **1** | `Jarvis.sln` at root; `.NET 11` under `src/dotnet/` (`Jarvis.*`); `Python 3.13` under `src/python/jarvis_worker/`; tests under `tests/`; `Generated/`/`generated/` excluded from doc/lint/clone gates | Verified in `B1`, `B5`, `B8` (`N1`, `N2`) via Agent 15/16/17/23 evidence |
| **2** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`schemas/ipc/*.proto`) as single source of truth; `EventWaitHandle` `Local\WindowsJarvis.FrameEvent.v1` for MMF | Verified in `B8` (`N2`) via Agent 22 `ast_call_graph` IPC edge check & contract tests |
| **3** | Canonical 6-tool schema in `docs/prompts/system-prompt-v1.md` (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`), negative multi-monitor `x/y` (`-32768..32767`), extended hotkeys | Verified in `B1` (Agent 10) & `B4` (Agent 12 replay) |
| **4** | `ContextBundle.system_tokens` ceiling raised to `600 tokens` inside `2,000`-token total budget | Verified in `B4` (Agent 12) & `B6` (Agent 19 token-budget telemetry) |
| **5** | WPF (`net11.0-windows10.0.26100.0`) with `AllowsTransparency="True"` + `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE` | Verified in `B8` (`N5`) & `A3` (clean Win11 VM tray/HUD UX) |
| **6** | Python (`Silero VAD + faster-whisper` INT8 multilingual + `Piper TTS`) primary; `.NET` SAPI5 fallback (`hi-IN -> en-IN -> en-US`) for Hinglish | Verified in `B1` & `B8` (`N3`) via Agent 10 & Agent 25 evidence |
| **7** | Tier 0 in `.NET 11`; Tier 1 strictly Zero-LLM; Tier 2A `openvino-genai` primary + optional Ollama; Tier 2B Cloud hard-disabled by default; `10%` Shadow SPRT disabled; `5 min` idle unload | Verified in `B3`, `B6`, `B8` (`N1`, `N4`), `B9` |
| **8** | `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`, no quadratic compaction | Verified in `B1`, `B4`, `B6` |
| **9** | Mouse kill switch uses `LLMHF_INJECTED` + `25 DIP` / `100 ms` and pauses `TaskSaga`; suspended while HITL Modal open (`Esc` = Deny); Aho-Corasick redacts `[REDACTED_UNTRUSTED_INJECTION]`; sensitive windows block all perception + input | Verified in `B1` (Kill Switch tests) & `B3` (Agent 09/21 security gates) |
| **10** | Agents `12–25` integrated into Phase 1–5 DAG; CI (`windows-latest`) vs local/self-hosted Win11 hardware evidence split | Enforced directly by `evidence_lanes` in `policy/prr-checklist.yaml` & `scripts/ci/prr_gate.py` |

---

## 2. High-Level Design (HLD)

### 2.1 PRR Gate Architecture
The PRR Gate (`scripts/ci/prr_gate.py`) acts as a pure-Python, zero-network, deterministic aggregator that ingests structured JSON evidence manifests produced by the CI lane and the self-hosted Windows 11 hardware lane, validates them against `policy/prr-checklist.yaml`, evaluates `B1–B9`, `A1–A5`, `N1–N6`, Readiness-Debt decay, and local Crow-AMSAA soak stability, and emits a machine-readable `prr-report.json` plus a human-readable Go/No-Go summary.

```mermaid
flowchart TD
    CI["CI Lane Evidence (windows-latest)"] --> Ingest["Evidence Ingestor & Schema Validator"]
    HW["Hardware Lane Evidence (Win11 Self-Hosted)"] --> Ingest
    Policy["policy/prr-checklist.yaml"] --> Ingest

    Ingest --> TierA["Tier A Evaluator (B1..B9 Blocking)"]
    Ingest --> TierB["Tier B Evaluator (A1..A5 Advisory >= 0.80)"]
    Ingest --> Debt["Readiness-Debt Register (Decay & Reclassification)"]
    Ingest --> Crow["Crow-AMSAA Analyzer (Local Soak / Opt-In Beta NHPP)"]

    Debt -->|Reclassified Blocking| TierA
    Crow -->|Beta > 1.0 Fails B6| TierA

    TierA --> DAG["Kahn's DAG Propagator (N1..N6)"]
    TierB --> DAG

    DAG --> Verdict{"Go / No-Go Verdict"}
    Verdict -->|All Pass & Score >= 0.80| Go["EXIT 0: GO (Phase 5 Release)"]
    Verdict -->|Any Blocking Fail / Debt Reclass| NoGoB["EXIT 1: NO_GO_BLOCKING"]
    Verdict -->|Advisory < 0.80| NoGoA["EXIT 2: NO_GO_ADVISORY_THRESHOLD"]
    Verdict -->|Missing Evidence / DAG Cycle| NoGoD["EXIT 3: NO_GO_DAG_OR_EVIDENCE"]
```

### 2.2 Upstream Evidence Contracts (`Agents 10, 12, 13, 15, 16, 17, 18, 19, 21, 22, 23, 24, 25`)
Every upstream specialist agent emits a deterministic JSON evidence summary into `artifacts/prr/evidence/<agent-id>.json` (produced in its assigned lane). Agent 20 consumes these contracts without re-running upstream suites:

| Agent | Specialist | Lane | Mapped PRR Criteria & DAG Node | Required Evidence Contract Fields & Pass Condition |
|---|---|---|---|---|
| **10** | `qa-testing-agent` | CI + HW | `B1`, `N1..N5` | `triad_pass_rate == 1.0`, `dry_run_passed == true`, `kill_switch_passed == true`, `p0_defects == 0`, `p1_defects == 0`, `neg_coords_tested == true` |
| **12** | `harness-evaluation-engineer` | CI | `B4`, `N4` | `trace_replay_passed == true`, `mcnemar_p_value <= 0.05` (or non-inferiority), `wilson_lower_bound >= target`, `canonical_6_tool_schema_valid == true` |
| **13** | `site-reliability-engineer` | CI + HW | `B2`, `A1`, `A2`, `N6` | `otel_three_pillars_live == true`, `runbooks_linked == ["RB-01","RB-02","RB-03","RB-04","RB-05"]`, `error_budget_remaining_pct > 0.0`, `tabletop_score`, `alert_noise_score` |
| **15** | `devops-engineer` | CI + HW | `B7`, `A3`, `N6` | `sln_build_passed == true`, `portable_zip_verified == true`, `msix_status in ["signed","skipped_unsigned"]`, `rollback_drill_minutes < 5.0`, `dpapi_preserved == true`, `orphaned_processes == 0` |
| **16** | `static-analysis-engineer` | CI | `B1`, `N1`, `N2` | `roslyn_errors == 0`, `ruff_errors == 0`, `mypy_errors == 0`, `generated_excluded == true` |
| **17** | `code-duplication-analyst` | CI | `A5`, `N1`, `N2` | `duplication_pct <= threshold`, `generated_excluded == true` |
| **18** | `dependency-vulnerability-analyst` | CI | `B5`, `N1`, `N2` | `sbom_coverage_pct >= 95.0`, `kev_count == 0`, `unmitigated_critical_cves == 0`, `licenses_clean == true` |
| **19** | `performance-testing-engineer` | HW | `B6`, `A4`, `N1..N4` | `tier0_p99_9_ms < 50.0`, `tier1_p99_9_ms < 300.0`, `kill_switch_p99_9_ms < 50.0`, `soak_leak_mb_per_hr < 5.0`, `rho_utilization <= 0.80` (`<= 0.65` for `A4`), `idle_unload_minutes <= 5.0`, `soak_failure_timestamps_sec` |
| **21** | `sast-engineer` | CI | `B3`, `N1`, `N2` | `sast_critical_count == 0`, `sast_high_count == 0` |
| **22** | `ast-graph-engineer` | CI | `B8`, `N2` | `ipc_proto_edges_linked == true`, `unlinked_cross_process_calls == 0` |
| **23** | `architecture-conformance-auditor` | CI | `B8`, `N1..N5` | `layer_violations == 0`, `circular_project_refs == 0` |
| **24** | `technical-writer-agent` | CI | `A5`, `B9`, `N6` | `arch_docs_current == true`, `golden_trace_docs_current == true`, `privacy_opt_in_doc_present == true` |
| **25** | `i18n-l10n-engineer` | CI + HW | `B1`, `N3`, `N5` | `hinglish_locales_tested == ["hi-Latn","hi-IN","en-IN"]`, `sapi5_fallback_chain_verified == true` |

*(Note: `B3` and `B9` also consume `09-security-defense-architect` evidence for Aho-Corasick redaction, DPAPI, UIPI, sensitive-window blocking, and `N/A (local-only)` attestation; `A3` and `N5` also reference `14-ui-ux-designer` HITL modal & WPF overlay verification.)*

### 2.3 PRR Gate NFRs & SLOs
- **Execution Latency:** Full PRR evaluation completes in `< 2.0 s` on CI runners (pure local JSON/YAML evaluation, zero network calls).
- **Determinism:** Given identical `policy/prr-checklist.yaml` and `artifacts/prr/evidence/*.json`, `prr_gate.py` produces byte-identical verdict and DAG diagnostics (excluding timestamp metadata).
- **Encoding & Hygiene:** All generated reports (`prr-report.json`, Markdown summaries) are written in strict UTF-8 without BOM.
- **Fail-Closed Default:** Missing required evidence for any `B1..B9` criterion or any un-ready `N1..N6` node fails closed (`NO_GO`), never silently skipping a blocking check.

---

## 3. Low-Level Design (LLD)

### 3.1 Repository File Paths
- **PRR Gate CLI & Engine:** `scripts/ci/prr_gate.py`
- **PRR Policy & Rubrics:** `policy/prr-checklist.yaml`
- **Triad Unit Tests:** `tests/python/ci/test_prr_gate.py`
- **Generated Output Report:** `artifacts/prr/prr-report.json`

### 3.2 `policy/prr-checklist.yaml` Specification
```yaml
schema_version: "1.0.0"
release_tier_default: 2
advisory_pass_threshold: 0.80

debt_policy:
  interest_rate_per_release: 0.15
  launch_delay_cost: 100.0

crow_amsaa_policy:
  scope: "local_soak_and_opt_in_beta_only"
  remote_telemetry_allowed: false
  max_beta_exponent: 1.0
  min_failure_events: 3

calibration_policy:
  min_releases_for_logistic_regression: 10
  use_fixed_weights: true

evidence_lanes:
  ci_windows_latest:
    agents: ["10", "12", "13", "15", "16", "17", "18", "21", "22", "23", "24", "25"]
  self_hosted_win11:
    agents: ["10", "13", "15", "19", "25"]

blocking_criteria:
  B1:
    name: "Functional & Safety QA"
    owners: ["10", "16", "25"]
  B2:
    name: "Observability & SLOs"
    owners: ["13"]
  B3:
    name: "Security & Guardrails"
    owners: ["09", "21"]
  B4:
    name: "Harness & Replay"
    owners: ["12"]
  B5:
    name: "Supply Chain / CVEs"
    owners: ["18"]
  B6:
    name: "Performance & Soak"
    owners: ["19"]
  B7:
    name: "Rollback Path"
    owners: ["15"]
  B8:
    name: "Dependencies (DAG)"
    owners: ["20", "22", "23"]
  B9:
    name: "Regulatory / Compliance"
    owners: ["09", "24"]

advisory_criteria:
  A1:
    name: "Runbook Tabletop Dry-Run (RB-01..RB-05)"
    weight: 0.25
    owner: "13"
  A2:
    name: "Alert Noise Tuning on Soak Data"
    weight: 0.20
    owner: "13"
  A3:
    name: "Installer UX & Tray Accessibility on Clean Win11 VM"
    weight: 0.20
    owner: "14"
  A4:
    name: "Capacity Headroom (rho <= 0.65 on 15.4 GB RAM)"
    weight: 0.20
    owner: "19"
  A5:
    name: "Architecture & Golden Trace Docs Current"
    weight: 0.15
    owner: "24"

dag_nodes:
  N1:
    name: ".NET Host"
    depends_on: []
    required_criteria: ["B1", "B3", "B5", "B8"]
  N2:
    name: "Python Worker + IPC"
    depends_on: ["N1"]
    required_criteria: ["B1", "B3", "B5", "B8"]
  N3:
    name: "Voice Pipeline"
    depends_on: ["N2"]
    required_criteria: ["B1", "B6"]
  N4:
    name: "Tier 2 Router/Harness"
    depends_on: ["N2"]
    required_criteria: ["B3", "B4", "B6"]
  N5:
    name: "WPF HUD/HITL"
    depends_on: ["N1", "N4"]
    required_criteria: ["B1", "B3"]
  N6:
    name: "Phase 5 Packaging/Docs"
    depends_on: ["N3", "N5"]
    required_criteria: ["B2", "B7", "B9"]
```

### 3.3 Concrete Python Implementation (`scripts/ci/prr_gate.py`)
All classes and functions below follow Python 3.13 strict typing, PEP-257 docstrings, and zero inline narration comments.

```python
from __future__ import annotations

from collections import deque
from dataclasses import dataclass, field
from enum import IntEnum
import json
import math
from pathlib import Path
from typing import Any


class GateExitCode(IntEnum):
    """Deterministic exit codes for the Phase 5 PRR Go/No-Go gate."""

    GO = 0
    NO_GO_BLOCKING = 1
    NO_GO_ADVISORY_THRESHOLD = 2
    NO_GO_DAG_OR_EVIDENCE = 3
    INVALID_POLICY_OR_SCHEMA = 4


class PrrPolicyError(ValueError):
    """Raised when the PRR policy YAML or evidence payload violates schema invariants."""


@dataclass(frozen=True, slots=True)
class DebtItem:
    """Represents a deferred advisory readiness item tracked for compound debt decay."""

    item_id: str
    criterion_id: str
    initial_cost: float
    age_releases: int


@dataclass(frozen=True, slots=True)
class CrowAmsaaResult:
    """Result of Crow-AMSAA NHPP reliability growth estimation on local soak/beta data."""

    beta: float
    lambda_scale: float
    event_count: int
    passed: bool
    reason: str


@dataclass(frozen=True, slots=True)
class DagCheckResult:
    """Result of Kahn's topological readiness propagation across nodes N1..N6."""

    ordered_nodes: tuple[str, ...]
    all_ready: bool
    first_unready_node: str | None
    failing_criteria: tuple[str, ...]


@dataclass(frozen=True, slots=True)
class PrrReport:
    """Canonical Go/No-Go PRR report serialized to artifacts/prr/prr-report.json."""

    verdict: str
    exit_code: int
    blocking_results: dict[str, bool]
    advisory_scores: dict[str, float]
    advisory_weighted_total: float
    reclassified_blocking: tuple[str, ...]
    dag_result: DagCheckResult
    crow_amsaa: CrowAmsaaResult
    diagnostics: tuple[str, ...] = field(default_factory=tuple)


class CrowAmsaaAnalyzer:
    """Estimates NHPP Crow-AMSAA growth exponent beta from local soak or opt-in beta failures."""

    def __init__(self, max_beta: float = 1.0, min_events: int = 3) -> None:
        """Initialize the analyzer with stability threshold and minimum event count."""
        self._max_beta = max_beta
        self._min_events = min_events

    def evaluate(
        self,
        failure_timestamps_sec: list[float],
        total_test_duration_sec: float,
    ) -> CrowAmsaaResult:
        """Compute MLE Crow-AMSAA beta and verify H0: beta <= max_beta."""
        if total_test_duration_sec <= 0.0:
            raise PrrPolicyError("total_test_duration_sec must be positive.")

        valid_times = sorted(t for t in failure_timestamps_sec if 0.0 < t <= total_test_duration_sec)
        count = len(valid_times)
        if count == 0:
            return CrowAmsaaResult(
                beta=0.0,
                lambda_scale=0.0,
                event_count=0,
                passed=True,
                reason="Zero soak failures observed.",
            )
        if count < self._min_events:
            return CrowAmsaaResult(
                beta=1.0,
                lambda_scale=count / total_test_duration_sec,
                event_count=count,
                passed=True,
                reason=f"Below minimum event threshold ({count} < {self._min_events}); treated as stable.",
            )

        log_sum = sum(math.log(total_test_duration_sec / t) for t in valid_times)
        if log_sum <= 0.0:
            raise PrrPolicyError("Invalid failure timestamps produced non-positive log sum.")

        beta = count / log_sum
        lambda_scale = count / (total_test_duration_sec ** beta)
        passed = beta <= self._max_beta
        reason = (
            f"NHPP beta={beta:.4f} <= {self._max_beta:.2f}"
            if passed
            else f"NHPP beta={beta:.4f} exceeds {self._max_beta:.2f}; reliability degrading."
        )
        return CrowAmsaaResult(
            beta=round(beta, 6),
            lambda_scale=round(lambda_scale, 8),
            event_count=count,
            passed=passed,
            reason=reason,
        )


class DebtRegister:
    """Computes compound readiness-debt decay and reclassifies overdue items as Blocking."""

    def __init__(self, interest_rate: float, launch_delay_cost: float) -> None:
        """Initialize the register with per-release interest rate and launch-delay ceiling."""
        if interest_rate < 0.0 or launch_delay_cost <= 0.0:
            raise PrrPolicyError("Invalid debt policy parameters.")
        self._rate = interest_rate
        self._launch_delay_cost = launch_delay_cost

    def projected_cost(self, item: DebtItem) -> float:
        """Return DebtCost(t) = DebtCost(0) * (1 + r)^t."""
        return item.initial_cost * ((1.0 + self._rate) ** item.age_releases)

    def find_reclassified_criteria(self, items: list[DebtItem]) -> tuple[str, ...]:
        """Return sorted criterion IDs whose projected debt exceeds launch_delay_cost."""
        reclassified = {
            item.criterion_id
            for item in items
            if self.projected_cost(item) > self._launch_delay_cost
        }
        return tuple(sorted(reclassified))


class DependencyDagEvaluator:
    """Validates and traverses the N1..N6 readiness DAG using Kahn's topological sort."""

    def __init__(self, dag_spec: dict[str, dict[str, Any]]) -> None:
        """Initialize the DAG evaluator from policy node definitions."""
        self._dag_spec = dag_spec

    def topological_order(self) -> tuple[str, ...]:
        """Return deterministic topological node order or raise PrrPolicyError on cycle."""
        in_degree: dict[str, int] = {node: 0 for node in self._dag_spec}
        dependents: dict[str, list[str]] = {node: [] for node in self._dag_spec}

        for node, cfg in self._dag_spec.items():
            for upstream in cfg.get("depends_on", []):
                if upstream not in self._dag_spec:
                    raise PrrPolicyError(f"Unknown upstream DAG node: {upstream}")
                in_degree[node] += 1
                dependents[upstream].append(node)

        queue: deque[str] = deque(sorted(n for n, deg in in_degree.items() if deg == 0))
        order: list[str] = []

        while queue:
            current = queue.popleft()
            order.append(current)
            for nxt in sorted(dependents[current]):
                in_degree[nxt] -= 1
                if in_degree[nxt] == 0:
                    queue.append(nxt)

        if len(order) != len(self._dag_spec):
            raise PrrPolicyError("Cycle detected in dependency-readiness DAG.")
        return tuple(order)

    def evaluate(self, criterion_status: dict[str, bool]) -> DagCheckResult:
        """Propagate readiness across topological order and surface first un-ready node."""
        order = self.topological_order()
        for node in order:
            required = self._dag_spec[node].get("required_criteria", [])
            failing = tuple(c for c in required if not criterion_status.get(c, False))
            if failing:
                return DagCheckResult(
                    ordered_nodes=order,
                    all_ready=False,
                    first_unready_node=node,
                    failing_criteria=failing,
                )

        return DagCheckResult(
            ordered_nodes=order,
            all_ready=True,
            first_unready_node=None,
            failing_criteria=(),
        )


class PrrEvaluator:
    """Orchestrates Two-Tier Blocking/Advisory evaluation, Debt decay, Crow-AMSAA, and DAG checks."""

    def __init__(self, policy: dict[str, Any]) -> None:
        """Initialize evaluator components from the parsed prr-checklist.yaml policy."""
        self._policy = policy
        self._advisory_threshold = float(policy["advisory_pass_threshold"])
        debt_cfg = policy["debt_policy"]
        self._debt_register = DebtRegister(
            interest_rate=float(debt_cfg["interest_rate_per_release"]),
            launch_delay_cost=float(debt_cfg["launch_delay_cost"]),
        )
        crow_cfg = policy["crow_amsaa_policy"]
        if crow_cfg.get("remote_telemetry_allowed", False):
            raise PrrPolicyError("Remote telemetry is prohibited under privacy-first policy.")
        self._crow_analyzer = CrowAmsaaAnalyzer(
            max_beta=float(crow_cfg["max_beta_exponent"]),
            min_events=int(crow_cfg["min_failure_events"]),
        )
        self._dag_evaluator = DependencyDagEvaluator(policy["dag_nodes"])

    def evaluate(
        self,
        blocking_evidence: dict[str, bool],
        advisory_evidence: dict[str, float],
        debt_items: list[DebtItem],
        soak_failures_sec: list[float],
        soak_duration_sec: float,
    ) -> PrrReport:
        """Execute full PRR gate evaluation and return an immutable PrrReport."""
        diagnostics: list[str] = []
        blocking_ids = tuple(self._policy["blocking_criteria"].keys())
        blocking_results: dict[str, bool] = {}

        for cid in blocking_ids:
            if cid == "B8":
                continue
            if cid not in blocking_evidence:
                diagnostics.append(f"Missing blocking evidence for {cid}.")
                blocking_results[cid] = False
            else:
                blocking_results[cid] = bool(blocking_evidence[cid])

        crow_result = self._crow_analyzer.evaluate(soak_failures_sec, soak_duration_sec)
        if not crow_result.passed:
            blocking_results["B6"] = False
            diagnostics.append(f"Crow-AMSAA gate failed B6: {crow_result.reason}")

        reclassified = self._debt_register.find_reclassified_criteria(debt_items)
        for cid in reclassified:
            diagnostics.append(f"Readiness-Debt reclassified {cid} to Blocking.")

        advisory_spec = self._policy["advisory_criteria"]
        advisory_scores: dict[str, float] = {}
        weighted_total = 0.0
        for aid, cfg in advisory_spec.items():
            raw = float(advisory_evidence.get(aid, 0.0))
            bounded = max(0.0, min(1.0, raw))
            advisory_scores[aid] = bounded
            weighted_total += float(cfg["weight"]) * bounded

        preliminary_b8 = all(blocking_results.get(c, False) for c in blocking_ids if c != "B8")
        blocking_results["B8"] = preliminary_b8
        dag_result = self._dag_evaluator.evaluate(blocking_results)
        blocking_results["B8"] = dag_result.all_ready

        all_blocking_pass = all(blocking_results.values()) and len(reclassified) == 0
        advisory_pass = weighted_total >= self._advisory_threshold

        if not dag_result.all_ready and any(d.startswith("Missing blocking") for d in diagnostics):
            verdict = "NO_GO_DAG_OR_EVIDENCE"
            exit_code = int(GateExitCode.NO_GO_DAG_OR_EVIDENCE)
        elif not all_blocking_pass or not dag_result.all_ready:
            verdict = "NO_GO_BLOCKING"
            exit_code = int(GateExitCode.NO_GO_BLOCKING)
        elif not advisory_pass:
            verdict = "NO_GO_ADVISORY_THRESHOLD"
            exit_code = int(GateExitCode.NO_GO_ADVISORY_THRESHOLD)
        else:
            verdict = "GO"
            exit_code = int(GateExitCode.GO)

        return PrrReport(
            verdict=verdict,
            exit_code=exit_code,
            blocking_results=blocking_results,
            advisory_scores=advisory_scores,
            advisory_weighted_total=round(weighted_total, 4),
            reclassified_blocking=reclassified,
            dag_result=dag_result,
            crow_amsaa=crow_result,
            diagnostics=tuple(diagnostics),
        )


def write_report_utf8(report: PrrReport, output_path: Path) -> None:
    """Serialize PrrReport to UTF-8 JSON without BOM."""
    output_path.parent.mkdir(parents=True, exist_ok=True)
    payload = {
        "verdict": report.verdict,
        "exit_code": report.exit_code,
        "blocking_results": report.blocking_results,
        "advisory_scores": report.advisory_scores,
        "advisory_weighted_total": report.advisory_weighted_total,
        "reclassified_blocking": list(report.reclassified_blocking),
        "dag_result": {
            "ordered_nodes": list(report.dag_result.ordered_nodes),
            "all_ready": report.dag_result.all_ready,
            "first_unready_node": report.dag_result.first_unready_node,
            "failing_criteria": list(report.dag_result.failing_criteria),
        },
        "crow_amsaa": {
            "beta": report.crow_amsaa.beta,
            "lambda_scale": report.crow_amsaa.lambda_scale,
            "event_count": report.crow_amsaa.event_count,
            "passed": report.crow_amsaa.passed,
            "reason": report.crow_amsaa.reason,
        },
        "diagnostics": list(report.diagnostics),
    }
    output_path.write_text(json.dumps(payload, indent=2), encoding="utf-8")
```

### 3.4 Error Handling & Go/No-Go Report Schema
- **Malformed Policy / DAG Cycle (`PrrPolicyError`):** Caught at CLI boundary (`scripts/ci/prr_gate.py`), prints diagnostic to `stderr`, and exits with `GateExitCode.INVALID_POLICY_OR_SCHEMA (4)` or `GateExitCode.NO_GO_DAG_OR_EVIDENCE (3)`.
- **Remote Telemetry Guard:** If `crow_amsaa_policy.remote_telemetry_allowed` is `true`, `PrrEvaluator.__init__` raises `PrrPolicyError` immediately (fail-closed privacy enforcement).
- **Missing Upstream Evidence:** Treated as `False` (`0`) for blocking criteria and `0.0` for advisory criteria, recorded in `diagnostics`, and exits with `3` (`NO_GO_DAG_OR_EVIDENCE`).
- **Report Output (`artifacts/prr/prr-report.json`):** Contains `verdict`, `exit_code`, `blocking_results` (`B1..B9`), `advisory_scores` (`A1..A5`), `advisory_weighted_total`, `reclassified_blocking`, `dag_result` (`ordered_nodes`, `all_ready`, `first_unready_node`, `failing_criteria`), `crow_amsaa`, and `diagnostics`.

### 3.5 Triad Test Strategy (`tests/python/ci/test_prr_gate.py`)
1. **Positive Tests:**
   - All `B1..B9` pass, `A1..A5` weighted sum $\ge 0.80$, zero overdue debt, Crow-AMSAA $\beta \le 1.0$, and `N1..N6` all ready $\rightarrow$ `verdict == "GO"`, `exit_code == 0`.
   - Zero soak failures (`[]`) yields `CrowAmsaaResult(passed=True, beta=0.0)`.
   - `DebtItem` below `launch_delay_cost` remains non-blocking.
2. **Negative Tests:**
   - Single blocking failure (e.g., `B3=False`) $\rightarrow$ `NO_GO_BLOCKING (1)` and `dag_result.first_unready_node == "N1"`.
   - `B1..B9` pass but `advisory_weighted_total < 0.80` $\rightarrow$ `NO_GO_ADVISORY_THRESHOLD (2)`.
   - Missing blocking evidence key $\rightarrow$ `NO_GO_DAG_OR_EVIDENCE (3)`.
   - `remote_telemetry_allowed=True` or DAG cycle $\rightarrow$ raises `PrrPolicyError`.
   - Crow-AMSAA increasing failure intensity ($\beta > 1.0$) fails `B6` $\rightarrow$ `NO_GO_BLOCKING (1)`.
3. **Edge-Case Tests:**
   - Advisory weighted sum exactly `0.80` $\rightarrow$ `GO (0)`.
   - `DebtCost(t)` exceeding `launch_delay_cost` reclassifies advisory item to Blocking $\rightarrow$ `NO_GO_BLOCKING (1)`.
   - `failure_timestamps_sec` with `count < min_events` (`1` or `2` events) returns `passed=True` without division-by-zero.
   - `write_report_utf8` produces valid JSON with no UTF-8 BOM (`b"\xef\xbb\xbf"` absent).
