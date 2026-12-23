# Site Reliability Engineering Plan — Windows Jarvis

- **Agent:** `site-reliability-engineer`
- **Domain Scope:** Steady-State Production Reliability — Unified Local OpenTelemetry, SLIs/SLOs & Error Budgets, Capacity Planning (15.4 GB RAM / Intel Arc iGPU), Log Retention, and Runbook Diagnostics
- **Exact Skills Read & Cited:**
  - `agents/site-reliability-engineer/agent.md`
  - `skills/observability-engineering-core/SKILL.md`
  - `skills/slo-error-budget-management-core/SKILL.md`
  - `skills/capacity-planning-reliability-core/SKILL.md`

---

## 1. Unified Local OpenTelemetry Architecture (`.NET 11` + `Python 3.13`)

### 1.1 Three-Pillar Mapping & Cardinality Control (M1)
- **Metrics:** Bounded label product (`runtime ∈ {dotnet, python}`, `tier ∈ {0, 1, 2}`, `tool ∈ {6 tools}`, `outcome ∈ {ok, error, timeout, denied}`). **BANNED on metrics:** `correlation_id`, `window_title`, `ocr_text`, `pid`, `file_path`.
- **Traces:** Propagate W3C `traceparent` + `correlation_id` across Named Pipe headers & MMF metadata.
- **Structured JSON Logs:** JSON lines correlated via `trace_id` & `span_id`, preserving `SHA256(record || prev_hash)` for security audit logs.

### 1.2 Priority / Tail-Based Trace Sampling & DDSketch Quantiles (M2, M5–M6)
- Head-sample routine Tier 0/1 runs at `~4.04%`, while **100% tail-sampling** all errors, Policy Gate `DENY`, UIPI `0x5` aborts, Global Kill Switch triggers, and Tier 0 `>50 ms` / Tier 1 `>300 ms` outliers.
- Use **DDSketch** (`α = 0.01`) for `jarvis.action.duration_ms` and Critical-Path DAG attribution (`CP(root)`) across concurrent `.NET` and `Python` spans.
- Track **RED** (Rate, Errors, Duration) and **USE** (Utilization, Saturation, Errors — leading indicator).

---

## 2. Explicit SLIs, SLOs, Composite SLO & Error Budgets (30-Day Rolling Window)

| Capability | SLI Definition | SLO Target | Error Budget (`43,200 m`) |
|---|---|---|---|
| **Tier 0 Fast Path** | `count(tier0_duration_ms < 50) / count(tier0_valid)` | **99.9%** | `43.2 min/month` |
| **Tier 1 Perception Path** | `count(tier1_duration_ms < 300) / count(tier1_valid)` | **99.5%** | `216.0 min/month` |
| **Global Kill Switch** | `count(kill_abort_ms < 50) / count(kill_triggers)` | **99.95%** | `21.6 min/month` |
| **Worker Crash Recovery** | `count(worker_restart_ms < 2000) / count(worker_crashes)` | **99.9%** | `43.2 min/month` |
| **Action Success (No-Crash)** | `count(outcome != unhandled_error) / count(valid_commands)` | **99.5%** | `216.0 min/month` |

- **Composite End-to-End SLO:** `A_system = A_STT × A_Router × A_IPC × A_Actuator × A_Verifier` (`0.999^5 ≈ 99.5%`).
- **Multi-Window Burn-Rate Alerts:** `1h/5m >= 14.4` (Immediate Banner), `6h/30m >= 6.0` (Urgent Warning), `1d/2h >= 3.0` (Diagnostic), `3d/6h >= 1.0` (Slow Drift). Release freeze triggers when remaining error budget `<= 0%`.

---

## 3. Hardware Capacity Planning: 15.4 GB RAM & Intel Arc iGPU

- **Queueing Ceiling (M1):** Keep IPC/perception queue depth `L_max <= 4`, bounding sustainable utilization at `ρ_max = 80%`.
- **15.4 GB RAM Allocation:**
  - Windows 11 OS + Apps: `6.0–7.5 GB` (alert at `> 85%` / `13.1 GB` commit)
  - `.NET 11` Host: `250–450 MB` (hard ceiling `700 MB`, Gen2 GC pause `< 15 ms`)
  - `Python 3.13` Worker: `400–800 MB` (hard ceiling `1.2 GB`, leak slope `< 5 MB/hr`)
  - Local Tier 2 LLM (Ollama Q4_K_M, on-demand): `0 MB` idle / `4.5 GB` active (auto-unload if free RAM `< 2.0 GB`)
  - OTel Ring Buffer + MMF: `64–128 MB` (`200 MB` cap)
- **USL & Hysteresis (M2, M4):** Cap Intel Arc iGPU worker pool at `N* = 2` concurrent tasks; unload local LLM `< 2.0 GB` free RAM and re-enable `> 3.5 GB` free (`1.5 GB` hysteresis + `30s` cooldown).

---

## 4. Log Rotation, Retention & Runbooks (`RB-01`–`RB-05`)

- **Rotation:** `50 MB` per file, max `10` gzipped files (`500 MB` cap per runtime) in `%LOCALAPPDATA%\WindowsJarvis\logs\`.
- **Retention:** Metrics `30d`, Traces `14d`, Audit/Error Logs `30d` (or `180d` compliance profile).
- **Runbooks:**
  - `RB-01: KillSwitchLatencyBreach` (`P99.9 >= 50ms`)
  - `RB-02: PythonWorkerCrashLoop` (`restart >= 2000ms` or `>= 3` in `5m`)
  - `RB-03: RamOrArcIgpuSaturation` (`RAM > 85%` or iGPU `> 80%` for `60s`)
  - `RB-04: Tier0OrTier1LatencyBurn` (`burn_rate >= 6.0`)
  - `RB-05: IpcPipeBackpressure` (`L > 4` for `30s`)
