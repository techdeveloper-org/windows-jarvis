# Agent 19 HLD & LLD: `performance-testing-engineer`

> **System:** Windows Jarvis (`NT 10.0.26320.0`, `.NET 11.0.101`, `Python 3.13.17`, `15.4 GB` RAM, `Intel(R) Arc(TM) Graphics`)  
> **Domain:** Domain 42 — Quality Engineering & Software Testing (Performance, Load, Stress, Spike, Soak, Queueing-Theory Verification)  
> **Status:** Design Complete (All 10 Cross-Agent Conflicts & Agent 19 Doubts Enforced)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Agent Ownership & Boundaries

`performance-testing-engineer` (Agent 19) owns the quantitative verification of latency, throughput, IPC overhead, memory stability, and queueing-theory capacity across the Windows Jarvis `.NET 11` host (`Jarvis.*`) and `Python 3.13` worker (`jarvis_worker`).

- **In Scope:**
  - **HDR Histogram Latency Benchmarks (`s = 3`, relative error `<= 0.1%`):** Enforcing `P50`, `P90`, `P95`, `P99`, `P99.9` percentiles (mean latency is banned as an SLA metric) across:
    - **Tier 0 Fast Path:** Deterministic grammar -> Named Pipe (`\\.\pipe\WindowsJarvis.Control.v1`) -> `SendInput` (`P99 < 50 ms`, `error <= 0.1%`, `Apdex >= 0.94` at `T = 50 ms`).
    - **Tier 1 Native Perception (Zero-LLM):** `IUIAutomation` / `Windows.Media.Ocr` / OpenCV (`P99 < 300 ms`, `error <= 0.1%`, `Apdex >= 0.94` at `T = 300 ms`).
    - **Global Kill Switch:** `WH_KEYBOARD_LL` (`Esc`) / `WH_MOUSE_LL` (`LLMHF_INJECTED` + DPI-scaled `25 DIP` cumulative delta over `100 ms`) (`P99.9 < 50 ms`, `0.0%` hard-zero error rate, `Apdex >= 0.94` at `T = 50 ms`).
    - **MMF & Named Pipe IPC:** Control channel Protobuf round-trip (`P99 < 2.0 ms` for `<= 16 KB`); MMF zero-copy ring buffer (`4 x 33.5 MB = ~134 MB`, `200 MB` cap, `EventWaitHandle` `Local\WindowsJarvis.FrameEvent.v1`) `1920x1080` and foreground `3840x2160` frame handoff (`P99 < 3.0 ms`, drop-oldest back-pressure).
  - **15.4 GB RAM / Intel Arc iGPU Soak Leak Tests:** Operating point `rho ~= 0.70` for `30 min` (PR gate) and `4–8 hours` (Pre-Phase-5 release soak). Linear regression `M(t) = a + b*t` sampled every `30 s` post-warmup: steady-state idle/Tier 0–1 ceilings `Python 3.13 < 1.2 GB` and `.NET 11 < 700 MB`, slope `b < 5 MB/hr` (`< 1%` max heap/hr), `.NET 11` Gen2 GC pause `P99 < 15 ms` via ETW/`EventCounters`. Tier 2A `openvino-genai` (`~2–4 GB` INT4 model, `N* = 2`, `5 min` idle unload) is tracked under a separate `<= 6.5 GB` Tier-2 peak memory budget.
  - **Queueing-Theory Verification:** Analytical + empirical verification of Little's Law (`VU = TPS * (R + t_think + t_pacing)`), saturation knee detection (`Delta R_k / Delta N_k > 2 * Delta R_{k-1} / Delta N_{k-1}`), M/M/1 (STA UIA thread, Kill-Switch hook) and M/M/c Erlang-C (Python/iGPU pool `c = 2`) with `rho = lambda / (c * mu) <= 0.80` and `SL(T_SLA) = 1 - C(c, A) * exp(-(c*mu - lambda) * T_SLA) >= p_target`, plus stress (`rho > 1.0`) and `2–5x` `5-min` spike recovery (`<= 30 s`).
  - **Statistical Regression Gating:** Welch's t-test + Cohen's `d` (`P95 <= baseline * 1.05` and `d < 0.8`), committed hardware-profiled baselines in `tests/perf/baselines/<profile>.json`, and signed JSON SLA deliverables for `production-readiness-reviewer` (Agent 20).
- **Out of Scope (Delegated):**
  - Functional unit/integration/E2E correctness (`qa-testing-agent`, Agent 10).
  - LLM accuracy/hallucination evals (`harness-evaluation-engineer`, Agent 12).
  - Production OpenTelemetry collector deployment and SLO alerting (`site-reliability-engineer`, Agent 13).

### 1.2 Locked Cross-Agent & Agent-19 Resolutions Applied

| ID | Locked Decision | Enforcement in Agent 19 Design |
|---|---|---|
| **C1** | `Jarvis.sln` at root; `.NET 11` under `src/dotnet/Jarvis.*`; `Python 3.13` under `src/python/jarvis_worker/`; generated code in `Generated/` / `generated/` excluded from gates. | `tests/perf/dotnet/Jarvis.Perf.Benchmarks.csproj` references `Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`. Python benchmarks import `jarvis_worker.*`. |
| **C2** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`schemas/ipc/*.proto`) as SSOT + `EventWaitHandle` `Local\WindowsJarvis.FrameEvent.v1` for MMF. | IPC benchmark suite measures Protobuf encode/pipe/decode round-trip (`P99 < 2.0 ms`) and `EventWaitHandle`-signaled MMF slot handoff (`P99 < 3.0 ms`). |
| **C3** | Canonical `system-prompt-v1.md` 6-tool catalog (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`), negative multi-monitor coords (`-32768..32767`). | Synthetic workload generators emit valid canonical Protobuf/JSON tool payloads including negative multi-monitor coordinates. |
| **C4** | `ContextBundle.system_tokens <= 600` inside `2,000`-token ceiling. | Tier 2 soak workload validates token budget compliance (`<= 600` system, `<= 2,000` total) without quadratic history compaction. |
| **C5** | WPF (`net11.0-windows10.0.26100.0`) with `AllowsTransparency="True"` + `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE`. | Soak test exercises WPF HUD overlay rendering alongside Tier 0/1 to capture WPF + `.NET 11` Gen2 GC pauses (`P99 < 15 ms`). |
| **C6** | Python (`Silero VAD + faster-whisper` INT8 + `Piper TTS`) primary voice; `.NET` SAPI5 fallback. | Voice-to-Tier-0 synthetic soak workload exercises Python `jarvis_worker` audio pipeline memory ceiling (`< 1.2 GB` excluding Tier 2A model). |
| **C7** | Tier 0 in `.NET 11`; Tier 1 strictly Zero-LLM; Tier 2A `openvino-genai` (Intel Arc) primary + `5 min` idle unload; Tier 2B Cloud disabled; `10%` Shadow SPRT disabled. | Benchmarks isolate `.NET 11` Tier 0 (`< 50 ms`) and Zero-LLM Tier 1 (`50–300 ms`); soak validates Tier 2A `5 min` idle unload and `<= 6.5 GB` peak budget. |
| **C8** | `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`. | Stress test validates CB transitions and `30 s` backoff bounds under `rho > 1.0` without OOM. |
| **C9** | Mouse kill switch (`LLMHF_INJECTED` + `25 DIP` / `100 ms`) pauses `TaskSaga`; suspended while HITL Modal open (`Esc` = Deny). | Kill-switch benchmark runs `n >= 2,000` samples via `--dry-run` + `IHookSource` virtual-input harness; verifies HITL modal suspension path does not false-trigger. |
| **C10** | CI vs Local Hardware Split: `windows-latest` runs unit/contract/static/replay-first gates; local/self-hosted Windows 11 (`NT 10.0.26320.0`, `15.4 GB` RAM, `Intel Arc`) runs hooks/DXGI/WGC/`30 min` & `4–8h` soaks + HDR benchmarks. | Dual-mode pipeline: `ci-advisory` / `replay-only` on `windows-latest`, full hardware-pinned `perf-gate` on local/self-hosted Windows 11 with signed JSON reports uploaded for PRR. |
| **D1–D4** | Signed JSON reports for PRR; Tier 2A `<= 6.5 GB` separate from `< 1.2 GB` Python / `< 700 MB` `.NET` steady-state; MMF `4 x 33.5 MB` (`~134 MB`); `--dry-run` + `IHookSource`; `tests/perf/baselines/<profile>.json` advisory in Phase 1–2, blocking in Phase 3+. | All four Agent 19 doubt resolutions are directly codified in `HardwareProfileConfig`, `VirtualHookHarness`, `BaselineComparator`, and `SignedReportEmitter`. |

---

## 2. High-Level Design (HLD)

### 2.1 Benchmark & Soak Architecture

The performance engineering subsystem operates as an isolated, deterministic verification harness across both runtimes without modifying production hot paths (except consuming the agreed `--dry-run` and `IHookSource` test seam).

```mermaid
flowchart TB
    subgraph Triggers["Execution Environments (Conflict 10 Split)"]
        CI["GitHub windows-latest<br/>(Unit / Replay / Advisory Only)"]
        LOCAL["Local / Self-Hosted Win11<br/>NT 10.0.26320.0 | 15.4 GB | Intel Arc"]
    end

    subgraph Harness["Perf Harness (tests/perf/)"]
        BDN[".NET 11 BenchmarkDotNet + HdrHistogram<br/>(Tier 0, Kill Switch, MMF, Named Pipe)"]
        PYB["Python 3.13 pytest-benchmark + HdrHistogram<br/>(Tier 1 Zero-LLM, Protobuf, Erlang-C)"]
        SOAK["Dual-Process Soak & Spike Orchestrator<br/>(30m PR / 4-8h Release, ETW Gen2 GC)"]
    end

    subgraph SUT["System Under Test (--dry-run + IHookSource)"]
        DOTNET[".NET 11 Host (Jarvis.Application / Adapters)<br/>Tier 0 Fast Path & WH_KEYBOARD/MOUSE_LL"]
        IPC["Named Pipe (Protobuf) + MMF Ring (134 MB)<br/>EventWaitHandle FrameEvent.v1"]
        PYTHON["Python 3.13 Worker (jarvis_worker)<br/>Tier 1 (UIA/OCR/OpenCV) & Tier 2A (OpenVINO)"]
    end

    subgraph Gates["Statistical & Capacity Analysis"]
        STAT["Welch's t-test + Cohen's d<br/>P95 <= baseline*1.05 & d < 0.8"]
        LEAK["OLS Memory Regression M(t)=a+b*t<br/>b < 5 MB/hr | Gen2 P99 < 15 ms"]
        QT["Little's Law & Erlang-C Verifier<br/>rho <= 0.80 | Knee & 30s Spike Recovery"]
        SIGN["Signed SLA Report Emitter<br/>tests/perf/reports/<build_id>/"]
    end

    CI -.->|"Replay / Advisory"| PYB
    LOCAL -->|"Blocking Phase 3+"| BDN & PYB & SOAK
    BDN --> DOTNET
    BDN --> IPC
    PYB --> PYTHON
    SOAK --> DOTNET & IPC & PYTHON
    BDN & PYB --> STAT
    SOAK --> LEAK & QT
    STAT & LEAK & QT --> SIGN
```

### 2.2 Upstream & Downstream Contracts

| Direction | Counterpart Agent | Contract / Interface |
|---|---|---|
| **Upstream** | Agent 01 (`solution-architect`) | `schemas/ipc/*.proto` DTOs, `\\.\pipe\WindowsJarvis.Control.v1`, `Local\WindowsJarvis.FrameEvent.v1`, `4 x 33.5 MB` MMF layout. |
| **Upstream** | Agent 02 (`dotnet-desktop-engineer`) | `--dry-run` CLI flag and `IHookSource` virtual-input seam in `Jarvis.Adapters.Windows` exercising real Named Pipe and hook callback paths. |
| **Upstream** | Agent 03 (`ai-engineer`) & Agent 04 (`multi-model-router-architect`) | `jarvis_worker` Tier 1 Zero-LLM pipeline entrypoints, Tier 2A `openvino-genai` (`N* = 2`, `5 min` idle unload) lifecycle hooks. |
| **Upstream** | Agent 08 (`loop-safety-engineer`) | `LLMHF_INJECTED` + `25 DIP / 100 ms` Kill Switch state machine and HITL modal suspension contract. |
| **Upstream** | Agent 13 (`site-reliability-engineer`) | Shared OpenTelemetry (`OTel`) metric schema (`jarvis.perf.*`) and ETW `EventCounters` configuration. |
| **Downstream** | Agent 20 (`production-readiness-reviewer`) | Signed JSON SLA Compliance Statement + 7 mandatory deliverables in `tests/perf/reports/<build_id>/`. |
| **Downstream** | Agent 11 (`orchestrator-agent`) & Agent 15 (`devops-engineer`) | Exit codes (`0` pass/advisory, `2` SLA breach in Phase 3+) for self-hosted PR and Pre-Phase-5 release gates. |

### 2.3 NFRs, SLOs & Quantitative Gates

| Metric / Path | Sample & Warmup Protocol | Hard Gate | Regression Gate | Error / Stability Gate |
|---|---|---|---|---|
| **Tier 0 Fast Path** | `120 s` (`200` calls) warmup; `>= 3` runs, `n >= 1,000` | `P99 < 50 ms` | `P95 <= base * 1.05` & `d < 0.8` | `<= 0.1%` err, `Apdex >= 0.94` (`T=50ms`) |
| **Tier 1 Native Perception** | `120 s` (`200` calls) warmup; `>= 3` runs, `n >= 1,000` | `P99 < 300 ms` | `P95 <= base * 1.05` & `d < 0.8` | `<= 0.1%` err, `Apdex >= 0.94` (`T=300ms`) |
| **Global Kill Switch** | `120 s` warmup; `>= 3` runs, `n >= 2,000` | `P99.9 < 50 ms` | `P95 <= base * 1.05` & `d < 0.8` | `0.0%` err (hard zero), `Apdex >= 0.94` |
| **Named Pipe Protobuf** | `<= 16 KB` payload, `n >= 2,000` | `P99 < 2.0 ms` | `P95 <= base * 1.05` & `d < 0.8` | `0.0%` framing/deser errors |
| **MMF Ring Handoff** | `1920x1080` & `3840x2160` BGRA, `4 x 33.5 MB` | `P99 < 3.0 ms` | `P95 <= base * 1.05` & `d < 0.8` | Zero slot corruption; drop-oldest on full |
| **Soak Memory & GC** | `rho ~= 0.70`, `30m` PR / `4–8h` release, `30 s` sample | `Py < 1.2 GB`, `.NET < 700 MB`, `T2A <= 6.5 GB` | Slope `b < 5 MB/hr` (`< 1%/hr`) | `.NET` Gen2 GC `P99 < 15 ms` |
| **Queueing & Spike** | M/M/1 & M/M/c (`c = 2`), `2–5x` `5-min` spike | `rho <= 0.80`, `SL(T_SLA) >= p_target` | Knee `Delta R_k / Delta N_k <= 2x` prev | `P99` recovers `<= 30 s`; no OOM at `rho > 1` |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Directory & File Layout (`tests/perf/`)

```text
tests/perf/
├── baselines/
│   └── win11-nt26320-15gb-arc.json          # Committed hardware-profiled golden baselines
├── reports/
│   └── <build_id>/
│       ├── hdr-percentiles.json             # Deliverable 1: P50..P99.9 HDR tables
│       ├── throughput-latency-curve.json    # Deliverable 2: VU sweep & knee point
│       ├── apdex-summary.json               # Deliverable 3: Apdex >= 0.94 summary
│       ├── regression-report.json           # Deliverable 4: Welch's t, p, Cohen's d
│       ├── soak-memory-regression.json      # Deliverable 5: OLS slopes + Gen2 GC P99
│       ├── queueing-erlangc-worksheet.json  # Deliverable 6: Little's Law & Erlang-C
│       └── sla-compliance-signed.json       # Deliverable 7: SHA-256 signed PRR manifest
├── dotnet/
│   ├── Jarvis.Perf.Benchmarks.csproj        # net11.0-windows10.0.26100.0 + BenchmarkDotNet + HdrHistogram
│   ├── Program.cs                           # BenchmarkSwitcher + hardware-profile guard
│   ├── Harness/
│   │   ├── VirtualHookHarness.cs            # IHookSource + --dry-run Named Pipe driver
│   │   └── HdrStatsExporter.cs              # s=3 HDR Histogram & Apdex calculator
│   └── Suites/
│       ├── Tier0FastPathBenchmarks.cs       # Grammar -> Named Pipe -> SendInput (--dry-run)
│       ├── KillSwitchBenchmarks.cs          # WH_KEYBOARD_LL / WH_MOUSE_LL (n >= 2000)
│       └── IpcTransportBenchmarks.cs        # Protobuf Named Pipe & 134 MB MMF ring handoff
└── python/
    ├── pyproject.toml                       # pytest-benchmark, hdrhistogram, scipy, psutil, opentelemetry-api
    ├── conftest.py                          # Hardware profile fixture & phase gate mode (advisory/blocking)
    ├── analysis/
    │   ├── __init__.py
    │   ├── hdr_gate.py                      # HDR Histogram (s=3), Apdex, Welch's t-test, Cohen's d
    │   ├── leak_detector.py                 # OLS M(t)=a+b*t memory slope & Gen2 GC verifier
    │   ├── queueing_verifier.py             # Little's Law, Erlang-C C(c,A), knee detector
    │   └── report_signer.py                 # Signed SLA Compliance Statement emitter for PRR
    ├── suites/
    │   ├── test_tier1_perception_bench.py   # Zero-LLM UIA / WinRT OCR / OpenCV P99 < 300 ms
    │   ├── test_ipc_protobuf_bench.py       # Python-side Protobuf & MMF EventWaitHandle latency
    │   └── test_queueing_stress.py          # Erlang-C (c=2), rho > 1.0 degradation, 2-5x spike recovery
    └── soak/
        └── soak_runner.py                   # 30m PR / 4-8h Release orchestrator + ETW Gen2 GC collector
```

### 3.2 Concrete `.NET 11` Benchmark & Harness Classes

All code follows strict Level 2.2 Docstrings-Only (`12-docstrings-only.md`) and C# Standards (`csharp-standards.md`) with `<Nullable>enable</Nullable>` and zero inline narration comments.

```csharp
// tests/perf/dotnet/Harness/HdrStatsExporter.cs
#nullable enable
using System;
using System.Collections.Generic;
using HdrHistogram;

namespace Jarvis.Perf.Benchmarks.Harness;

/// <summary>
/// Computes HDR Histogram latency percentiles, Apdex scores, and Welch's t-test / Cohen's d
/// regression statistics for Windows Jarvis performance gates.
/// </summary>
public sealed class HdrStatsExporter
{
    private readonly LongHistogram _histogram;

    /// <summary>
    /// Initializes a new <see cref="HdrStatsExporter"/> with three significant value digits
    /// (maximum relative error &lt;= 0.1%).
    /// </summary>
    /// <param name="highestTrackableMicros">Upper bound in microseconds (default 60 seconds).</param>
    public HdrStatsExporter(long highestTrackableMicros = 60_000_000L)
    {
        _histogram = new LongHistogram(1L, highestTrackableMicros, 3);
    }

    /// <summary>
    /// Records a single latency observation in microseconds.
    /// </summary>
    /// <param name="latencyMicros">Measured duration in microseconds.</param>
    public void RecordMicros(long latencyMicros)
    {
        long clamped = Math.Clamp(latencyMicros, 1L, _histogram.HighestTrackableValue);
        _histogram.RecordValue(clamped);
    }

    /// <summary>
    /// Computes percentile summary (P50, P90, P95, P99, P99.9) and Apdex score in milliseconds.
    /// </summary>
    /// <param name="apdexTargetMs">Target latency threshold T in milliseconds.</param>
    /// <returns>Immutable percentile and Apdex snapshot.</returns>
    public LatencySummary ExportSummary(double apdexTargetMs)
    {
        long satisfiedCount = 0;
        long toleratingCount = 0;
        double satisfiedBoundMicros = apdexTargetMs * 1_000.0;
        double toleratingBoundMicros = 4.0 * satisfiedBoundMicros;

        foreach (var bucket in _histogram.RecordedValues())
        {
            double valueMicros = bucket.ValueIteratedTo;
            long count = bucket.CountAddedInThisIterationStep;
            if (valueMicros <= satisfiedBoundMicros)
            {
                satisfiedCount += count;
            }
            else if (valueMicros <= toleratingBoundMicros)
            {
                toleratingCount += count;
            }
        }

        long total = Math.Max(1L, _histogram.TotalCount);
        double apdex = (satisfiedCount + 0.5 * toleratingCount) / total;

        return new LatencySummary(
            SampleCount: _histogram.TotalCount,
            P50Ms: _histogram.GetValueAtPercentile(50.0) / 1_000.0,
            P90Ms: _histogram.GetValueAtPercentile(90.0) / 1_000.0,
            P95Ms: _histogram.GetValueAtPercentile(95.0) / 1_000.0,
            P99Ms: _histogram.GetValueAtPercentile(99.0) / 1_000.0,
            P999Ms: _histogram.GetValueAtPercentile(99.9) / 1_000.0,
            Apdex: apdex);
    }
}

/// <summary>
/// Immutable latency percentile and Apdex summary in milliseconds.
/// </summary>
public sealed record LatencySummary(
    long SampleCount,
    double P50Ms,
    double P90Ms,
    double P95Ms,
    double P99Ms,
    double P999Ms,
    double Apdex);
```

```csharp
// tests/perf/dotnet/Suites/KillSwitchBenchmarks.cs
#nullable enable
using System;
using System.Diagnostics;
using BenchmarkDotNet.Attributes;
using BenchmarkDotNet.Engines;
using Jarvis.Adapters.Windows.Hooks;
using Jarvis.Perf.Benchmarks.Harness;

namespace Jarvis.Perf.Benchmarks.Suites;

/// <summary>
/// Measures Global Kill Switch (<c>WH_KEYBOARD_LL</c> Esc and <c>WH_MOUSE_LL</c> &gt; 25 DIP / 100 ms)
/// dispatch latency via <see cref="IHookSource"/> without hijacking the live desktop.
/// </summary>
[SimpleJob(RunStrategy.Monitoring, launchCount: 1, warmupCount: 200, iterationCount: 3, invocationCount: 2000)]
public class KillSwitchBenchmarks
{
    private VirtualHookHarness _harness = null!;
    private HdrStatsExporter _hdr = null!;

    /// <summary>
    /// Initializes the virtual hook harness in <c>--dry-run</c> mode and binds the HDR recorder.
    /// </summary>
    [GlobalSetup]
    public void Setup()
    {
        _harness = new VirtualHookHarness(dryRun: true);
        _hdr = new HdrStatsExporter();
    }

    /// <summary>
    /// Disposes virtual hook and Named Pipe test resources.
    /// </summary>
    [GlobalCleanup]
    public void Cleanup()
    {
        _harness.Dispose();
    }

    /// <summary>
    /// Benchmarks synthetic <c>Esc</c> key kill-switch signal propagation to <c>TaskSaga</c> pause.
    /// </summary>
    [Benchmark(Description = "KillSwitch_Esc_DryRun")]
    public void BenchmarkEscapeKillSwitch()
    {
        long start = Stopwatch.GetTimestamp();
        _harness.InjectVirtualKey(VirtualKeyCode.Escape);
        long elapsedMicros = (long)((Stopwatch.GetTimestamp() - start) * 1_000_000.0 / Stopwatch.Frequency);
        _hdr.RecordMicros(elapsedMicros);
    }

    /// <summary>
    /// Benchmarks cumulative <c>25 DIP / 100 ms</c> mouse delta kill-switch detection excluding <c>LLMHF_INJECTED</c>.
    /// </summary>
    [Benchmark(Description = "KillSwitch_Mouse25Dip_DryRun")]
    public void BenchmarkMouseDeltaKillSwitch()
    {
        long start = Stopwatch.GetTimestamp();
        _harness.InjectPhysicalMouseDelta(dxDip: 26.0, dyDip: 0.0, injectedFlag: false);
        long elapsedMicros = (long)((Stopwatch.GetTimestamp() - start) * 1_000_000.0 / Stopwatch.Frequency);
        _hdr.RecordMicros(elapsedMicros);
    }
}
```

### 3.3 Concrete `Python 3.13` Analysis, Queueing & Soak Classes

```python
# tests/perf/python/analysis/hdr_gate.py
"""HDR Histogram percentile, Apdex, Welch's t-test, and Cohen's d regression gates."""

from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Sequence

from hdrh.histogram import HdrHistogram
from scipy import stats


@dataclass(frozen=True, slots=True)
class GateEvaluation:
    """Result of evaluating latency samples against hard SLA and baseline regression gates."""

    p50_ms: float
    p90_ms: float
    p95_ms: float
    p99_ms: float
    p999_ms: float
    apdex: float
    welch_t: float
    p_value: float
    cohens_d: float
    passed_hard_sla: bool
    passed_regression_gate: bool


class HdrLatencyGate:
    """Evaluates millisecond latency distributions using HDR Histogram (s=3, <=0.1% error)."""

    def __init__(self, target_sla_ms: float, percentile_key: str = "p99", apdex_min: float = 0.94) -> None:
        """Initialize the latency gate.

        Args:
            target_sla_ms: Hard upper latency bound in milliseconds (e.g., 50.0 or 300.0).
            percentile_key: Percentile enforced against target_sla_ms ('p99' or 'p999').
            apdex_min: Minimum acceptable Apdex score (default 0.94).
        """
        self._target_sla_ms = target_sla_ms
        self._percentile_key = percentile_key
        self._apdex_min = apdex_min

    def evaluate(
        self,
        current_samples_ms: Sequence[float],
        baseline_samples_ms: Sequence[float],
        baseline_p95_ms: float,
        advisory_only: bool = False,
    ) -> GateEvaluation:
        """Compute HDR percentiles, Apdex, Welch's t-test, and Cohen's d against baseline.

        Args:
            current_samples_ms: Measured latencies in milliseconds (post-warmup).
            baseline_samples_ms: Golden baseline latency samples in milliseconds.
            baseline_p95_ms: Committed baseline P95 latency in milliseconds.
            advisory_only: When True (Phase 1-2), regression failures are recorded without blocking.

        Returns:
            GateEvaluation containing percentiles, statistical metrics, and pass/fail flags.

        Raises:
            ValueError: If current_samples_ms or baseline_samples_ms has fewer than 2 elements.
        """
        if len(current_samples_ms) < 2 or len(baseline_samples_ms) < 2:
            raise ValueError("At least 2 samples are required in both current and baseline series.")

        hist = HdrHistogram(1, 60_000_000, 3)
        satisfied = 0
        tolerating = 0
        for sample_ms in current_samples_ms:
            micros = max(1, min(60_000_000, int(round(sample_ms * 1000.0))))
            hist.record_value(micros)
            if sample_ms <= self._target_sla_ms:
                satisfied += 1
            elif sample_ms <= 4.0 * self._target_sla_ms:
                tolerating += 1

        p50 = hist.get_value_at_percentile(50.0) / 1000.0
        p90 = hist.get_value_at_percentile(90.0) / 1000.0
        p95 = hist.get_value_at_percentile(95.0) / 1000.0
        p99 = hist.get_value_at_percentile(99.0) / 1000.0
        p999 = hist.get_value_at_percentile(99.9) / 1000.0
        apdex = (satisfied + 0.5 * tolerating) / len(current_samples_ms)

        t_stat, p_val = stats.ttest_ind(current_samples_ms, baseline_samples_ms, equal_var=False)
        cohens_d = self._compute_cohens_d(current_samples_ms, baseline_samples_ms)

        checked_val = p999 if self._percentile_key == "p999" else p99
        hard_ok = checked_val < self._target_sla_ms and apdex >= self._apdex_min
        regression_ok = advisory_only or (p95 <= baseline_p95_ms * 1.05 and cohens_d < 0.8)

        return GateEvaluation(
            p50_ms=p50,
            p90_ms=p90,
            p95_ms=p95,
            p99_ms=p99,
            p999_ms=p999,
            apdex=apdex,
            welch_t=float(t_stat),
            p_value=float(p_val),
            cohens_d=cohens_d,
            passed_hard_sla=hard_ok,
            passed_regression_gate=regression_ok,
        )

    @staticmethod
    def _compute_cohens_d(a: Sequence[float], b: Sequence[float]) -> float:
        """Compute pooled-variance Cohen's d effect size between two sample sequences."""
        n_a, n_b = len(a), len(b)
        mean_a = sum(a) / n_a
        mean_b = sum(b) / n_b
        var_a = sum((x - mean_a) ** 2 for x in a) / (n_a - 1)
        var_b = sum((x - mean_b) ** 2 for x in b) / (n_b - 1)
        pooled_sd = math.sqrt(((n_a - 1) * var_a + (n_b - 1) * var_b) / (n_a + n_b - 2))
        if pooled_sd == 0.0:
            return 0.0
        return (mean_a - mean_b) / pooled_sd
```

```python
# tests/perf/python/analysis/leak_detector.py
"""Ordinary Least Squares (OLS) memory leak regression and ceiling verifier."""

from __future__ import annotations

from dataclasses import dataclass
from typing import Sequence


@dataclass(frozen=True, slots=True)
class LeakRegressionResult:
    """Memory stability regression output for a single process."""

    process_name: str
    intercept_mb: float
    slope_mb_per_hour: float
    peak_mb: float
    ceiling_mb: float
    passed: bool


class MemoryLeakDetector:
    """Fits M(t) = a + b*t via OLS on post-warmup memory samples to detect leaks."""

    def __init__(self, max_slope_mb_per_hour: float = 5.0) -> None:
        """Initialize the detector with the maximum allowed leak slope.

        Args:
            max_slope_mb_per_hour: Upper bound on positive memory growth rate (default 5.0 MB/hr).
        """
        self._max_slope = max_slope_mb_per_hour

    def analyze(
        self,
        process_name: str,
        timestamps_sec: Sequence[float],
        rss_mb: Sequence[float],
        ceiling_mb: float,
    ) -> LeakRegressionResult:
        """Fit linear memory growth and verify both slope and absolute ceiling gates.

        Args:
            process_name: Identifier such as 'python_worker' or 'dotnet_host'.
            timestamps_sec: Monotonic sample timestamps in seconds (post-warmup).
            rss_mb: Working-set / RSS observations in megabytes.
            ceiling_mb: Hard process memory ceiling in megabytes.

        Returns:
            LeakRegressionResult containing fitted slope, peak memory, and pass/fail verdict.

        Raises:
            ValueError: If input sequences differ in length or contain fewer than 2 points.
        """
        if len(timestamps_sec) != len(rss_mb) or len(timestamps_sec) < 2:
            raise ValueError("timestamps_sec and rss_mb must have equal length >= 2.")

        hours = [(t - timestamps_sec[0]) / 3600.0 for t in timestamps_sec]
        n = len(hours)
        mean_x = sum(hours) / n
        mean_y = sum(rss_mb) / n

        denom = sum((x - mean_x) ** 2 for x in hours)
        slope = 0.0 if denom == 0.0 else sum((x - mean_x) * (y - mean_y) for x, y in zip(hours, rss_mb)) / denom
        intercept = mean_y - slope * mean_x
        peak = max(rss_mb)

        passed = slope < self._max_slope and peak < ceiling_mb
        return LeakRegressionResult(
            process_name=process_name,
            intercept_mb=intercept,
            slope_mb_per_hour=slope,
            peak_mb=peak,
            ceiling_mb=ceiling_mb,
            passed=passed,
        )
```

```python
# tests/perf/python/analysis/queueing_verifier.py
"""Little's Law, Erlang-C (M/M/c), and saturation-knee verification utilities."""

from __future__ import annotations

from dataclasses import dataclass
import math
from typing import Sequence


@dataclass(frozen=True, slots=True)
class ErlangCResult:
    """Queueing-theory verification metrics for an M/M/c service pool."""

    utilization_rho: float
    erlang_c_prob: float
    service_level: float
    passed: bool


class QueueingVerifier:
    """Verifies Little's Law VU sizing, Erlang-C SLA compliance, and throughput knee detection."""

    @staticmethod
    def compute_virtual_users(tps: float, mean_response_s: float, think_s: float, pacing_s: float) -> int:
        """Compute required virtual users using Little's Law: VU = TPS * (R + t_think + t_pacing).

        Args:
            tps: Target transactions per second.
            mean_response_s: Mean response time R in seconds.
            think_s: Think time in seconds.
            pacing_s: Pacing interval in seconds.

        Returns:
            Ceiling integer number of virtual users.
        """
        return math.ceil(tps * (mean_response_s + think_s + pacing_s))

    @staticmethod
    def verify_erlang_c(
        arrival_rate_lambda: float,
        service_rate_mu: float,
        servers_c: int,
        target_sla_s: float,
        p_target: float,
        max_rho: float = 0.80,
    ) -> ErlangCResult:
        """Evaluate M/M/c utilization and Erlang-C service level SL(T_SLA).

        Args:
            arrival_rate_lambda: Request arrival rate lambda (requests/sec).
            service_rate_mu: Per-server service rate mu (requests/sec).
            servers_c: Number of parallel workers c (e.g., 2 for Intel Arc iGPU pool).
            target_sla_s: SLA latency threshold T_SLA in seconds.
            p_target: Minimum required fraction of requests completing within T_SLA.
            max_rho: Maximum allowed utilization (default 0.80).

        Returns:
            ErlangCResult with rho, C(c, A), SL(T_SLA), and pass/fail verdict.

        Raises:
            ValueError: If servers_c < 1 or service_rate_mu <= 0.
        """
        if servers_c < 1 or service_rate_mu <= 0.0:
            raise ValueError("servers_c must be >= 1 and service_rate_mu must be > 0.")

        traffic_a = arrival_rate_lambda / service_rate_mu
        rho = traffic_a / servers_c
        if rho >= 1.0:
            return ErlangCResult(utilization_rho=rho, erlang_c_prob=1.0, service_level=0.0, passed=False)

        sum_terms = sum((traffic_a ** k) / math.factorial(k) for k in range(servers_c))
        last_term = ((traffic_a ** servers_c) / math.factorial(servers_c)) * (1.0 / (1.0 - rho))
        p_wait = last_term / (sum_terms + last_term)
        service_level = 1.0 - p_wait * math.exp(-(servers_c * service_rate_mu - arrival_rate_lambda) * target_sla_s)

        passed = rho <= max_rho and service_level >= p_target
        return ErlangCResult(
            utilization_rho=rho,
            erlang_c_prob=p_wait,
            service_level=service_level,
            passed=passed,
        )

    @staticmethod
    def detect_saturation_knee(loads_n: Sequence[int], p99_latencies_ms: Sequence[float]) -> int | None:
        """Return the first load level N_k where marginal latency slope doubles: dR_k/dN_k > 2 * dR_{k-1}/dN_{k-1}.

        Args:
            loads_n: Strictly increasing concurrency / load levels.
            p99_latencies_ms: Corresponding P99 latencies in milliseconds.

        Returns:
            The load level N_k at the saturation knee, or None if no knee is observed.
        """
        if len(loads_n) != len(p99_latencies_ms) or len(loads_n) < 3:
            return None

        prev_slope = (p99_latencies_ms[1] - p99_latencies_ms[0]) / max(1, loads_n[1] - loads_n[0])
        for idx in range(2, len(loads_n)):
            curr_slope = (p99_latencies_ms[idx] - p99_latencies_ms[idx - 1]) / max(1, loads_n[idx] - loads_n[idx - 1])
            if prev_slope > 0.0 and curr_slope > 2.0 * prev_slope:
                return loads_n[idx]
            prev_slope = curr_slope
        return None
```

### 3.4 Error Handling, Hardware Guard & OpenTelemetry Instrumentation

- **Hardware-Profile Pre-Flight Guard:** Both `Program.cs` and `conftest.py` inspect `Environment.OSVersion` (`>= 10.0.26320`), total physical RAM (`~15.4 GB`), and Intel Arc iGPU adapter presence before running blocking gates. On `windows-latest` CI runners, suites automatically switch to `ci-advisory` / `replay-only` mode (never failing on missing iGPU or interactive desktop).
- **Named Pipe & MMF Fault Isolation:** If `\\.\pipe\WindowsJarvis.Control.v1` or `Local\WindowsJarvis.FrameEvent.v1` fails to open within `5,000 ms`, the harness aborts cleanly with exit code `3` (harness infrastructure error) rather than recording synthetic timeout samples into the HDR Histogram.
- **OpenTelemetry (`OTel`) Export:** Every benchmark and soak run emits OTel metrics (`jarvis.perf.latency.p99`, `jarvis.perf.apdex`, `jarvis.perf.memory.slope_mb_hr`, `jarvis.perf.gc.gen2_p99_ms`, `jarvis.perf.erlangc.rho`) tagged with `build_id`, `hardware_profile`, and `phase_gate_mode` (`advisory` vs `blocking`), matching Agent 13's collector schema.

### 3.5 Triad Test Strategy (Positive, Negative, Edge-Case)

In compliance with `28-test-coverage-enforcement.md`, `35-positive-testing-standards.md`, `36-negative-testing-standards.md`, and `37-edge-case-testing-standards.md`, the performance analysis modules themselves (`HdrStatsExporter`, `HdrLatencyGate`, `MemoryLeakDetector`, `QueueingVerifier`) are covered by deterministic unit tests:

| Category | Test Cases |
|---|---|
| **Positive** | Valid HDR `s=3` percentile & `Apdex >= 0.94` calculation; OLS slope `< 5 MB/hr` pass on flat/noisy RSS series; Erlang-C `rho <= 0.80` & `SL(T_SLA) >= p_target` pass; Phase 3+ regression pass when `P95 <= base * 1.05` and `d < 0.8`. |
| **Negative** | Hard SLA failure when `P99 >= 50 ms` (Tier 0) or `P99.9 >= 50 ms` (Kill Switch); blocking regression failure when `d >= 0.8` or `P95 > base * 1.05`; leak failure when `b >= 5.0 MB/hr` or `peak >= ceiling_mb`; `ValueError` on `< 2` samples or `servers_c < 1`. |
| **Edge-Case** | Zero-variance identical baseline/current series (`pooled_sd == 0.0 -> d = 0.0`); `rho >= 1.0` saturation returning `passed = False, service_level = 0.0` without division-by-zero; negative multi-monitor coordinates (`-32768..32767`) in synthetic Tier 0 payloads; `advisory_only=True` in Phase 1–2 allowing baseline recording. |
