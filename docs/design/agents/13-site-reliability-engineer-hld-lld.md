# Agent 13 HLD & LLD: `site-reliability-engineer`

> **Agent:** `site-reliability-engineer`  
> **Domain Scope:** Steady-State Production Reliability — Unified Local OpenTelemetry, SLIs/SLOs & Error Budgets, Capacity Planning (15.4 GB RAM / Intel Arc iGPU), Log Retention, and Runbook Diagnostics  
> **References:** [`13-site-reliability-engineer-plan.md`](../../planning/agents/13-site-reliability-engineer-plan.md), [`13-site-reliability-engineer-doubts.md`](../../planning/doubts/13-site-reliability-engineer-doubts.md), [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md), [`system-prompt-v1.md`](../../prompts/system-prompt-v1.md)

---

## 1. Scope, Ownership & Locked Decisions Applied

Agent 13 (`site-reliability-engineer`) owns end-to-end production reliability, local observability, SLO/error-budget governance, hardware capacity protection, log rotation/retention, and operational runbooks (`RB-01`–`RB-05`) across both the `.NET 11` host (`Jarvis.Host.Windows`) and `Python 3.13` worker (`jarvis_worker`).

### 1.1 Core Responsibilities
1. **Unified Local OpenTelemetry (Traces, Metrics, Structured JSON Logs):**
   - Embedded in-process `.NET` OTel ring buffer (`<= 128 MB`, `200 MB` hard cap including MMF metadata) backed by a local SQLite/JSONL sink; `Python 3.13` forwards spans/metrics/logs over the Named Pipe (`\\.\pipe\WindowsJarvis.Control.v1`) / OTLP loopback (`127.0.0.1`) so tail-based sampling runs locally without a separate OTel Collector process.
   - Bounded metric label cardinality (`runtime`, `tier`, `tool`, `outcome`). High-cardinality or sensitive fields (`correlation_id`, `window_title`, `ocr_text`, `pid`, `file_path`) are **banned** on metric dimensions.
   - Priority/tail-based trace sampling: `~4.04%` head-sampling for routine Tier 0/1 executions, and **100% tail-sampling** for errors, Policy Gate `DENY`, UIPI `0x5` aborts, Global Kill Switch triggers, and latency outliers (Tier 0 `> 50 ms`, Tier 1 `> 300 ms`).
   - DDSketch (`α = 0.01`) quantile tracking for `jarvis.action.duration_ms` and Critical-Path DAG attribution (`CP(root)`) across `.NET` and `Python` spans.
2. **Tier 0/1/2 & Kill-Switch SLOs / Error Budgets:**
   - 30-day rolling error budgets (`43,200 min`) for Tier 0 (`< 50 ms` @ `99.9%`), Tier 1 (`< 300 ms` @ `99.5%`), Global Kill Switch (`< 50 ms` @ `99.95%`), Worker Crash Recovery (`< 2,000 ms` @ `99.9%`), and Action Success (`99.5%`), plus Composite SLO (`0.999^5 ≈ 99.5%`).
   - Multi-window burn-rate alerting (`1h/5m >= 14.4` Immediate Banner, `6h/30m >= 6.0` Urgent Warning, `1d/2h >= 3.0` Diagnostic, `3d/6h >= 1.0` Slow Drift).
   - Release-freeze error budgets are computed strictly from **local pre-release soak/canary runs** (and optional opt-in beta crash reports), preserving zero background cloud telemetry by default.
3. **15.4 GB RAM / Intel Arc iGPU Capacity Alerts & Hysteresis:**
   - Queueing ceiling `L_max <= 4` (`ρ_max = 80%`), Intel Arc iGPU concurrency cap `N* = 2`, `.NET` hard ceiling `700 MB` (Gen2 GC `< 15 ms`), `Python` hard ceiling `1.2 GB` (leak slope `< 5 MB/hr`).
   - Tier 2A (`openvino-genai` primary / `Ollama` optional adapter) auto-unloads when free RAM `< 2.0 GB` (or after `5 min` idle) and re-enables only when free RAM `> 3.5 GB` (`1.5 GB` hysteresis + `30s` cooldown).
4. **Canonical 6-Tool Schema Enforcement:**
   - Metric `tool` dimension enum is locked to `{open_app, click_element, type_text, hotkey, wait_for_change, done}`, matching `docs/prompts/system-prompt-v1.md` (`done(success: bool)`, multi-monitor `x/y` `-32768..32767`, extended hotkeys).

### 1.2 All 10 Cross-Agent Conflict Resolutions Applied

| # | Conflict Area | Locked Resolution Enforced by Agent 13 |
|---|---|---|
| 1 | **Repo & Project Naming** | `Jarvis.sln` at root; `.NET 11` observability adapter in `src/dotnet/Jarvis.Adapters.Observability/`; `Python 3.13` telemetry adapter in `src/python/jarvis_worker/adapters/telemetry/`; tests in `tests/dotnet/` & `tests/python/`; `Generated/`/`generated/` excluded from doc/lint/clone gates. |
| 2 | **IPC Serialization & IDL** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`.proto` in `schemas/ipc/`) carries W3C `traceparent`, `correlation_id`, and `TelemetryBatch` payloads; `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) signals MMF frame-readiness without polling. |
| 3 | **Canonical 6-Tool Schema** | Metric `tool` label enum locked to `{open_app, click_element, type_text, hotkey, wait_for_change, done}`. |
| 4 | **System Prompt Token Budget** | Telemetry records only `system_tokens` (`<= 600`) and `total_tokens` (`<= 2,000`) counts—never raw prompt text or OCR content. |
| 5 | **UI Framework (WPF)** | Burn-rate `"Immediate Banner"`, `"Urgent Warning"`, and Tier 2A RAM auto-unload events emit `SreAlertEvent` to Agent 14's WPF Status Pill (`Degraded / Warning` state) + system tray toast notification. |
| 6 | **Primary Voice Pipeline** | `Python` (`Silero VAD + faster-whisper + Piper TTS`) and `.NET` SAPI5 fallback (`hi-IN` → `en-IN` → `en-US`) emit `runtime` spans under `jarvis.voice.*` with RED/USE metrics. |
| 7 | **Tier 1 & Tier 2 Architecture** | Tier 0 (`< 50 ms`) spans originate in `.NET` (`Jarvis.Application`); Tier 1 (`50–300 ms`) is strictly Zero-LLM; Tier 2A (`openvino-genai` / `Ollama`) enforces `< 2.0 GB` unload / `> 3.5 GB` re-enable + `5 min` idle unload; Tier 2B Cloud is hard-disabled by default. |
| 8 | **Resilience & Budget Constants** | Telemetry tracks `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, and `T_max = 15` step ceiling. |
| 9 | **Kill Switch & Prompt Injection** | Kill-switch telemetry distinguishes `LLMHF_INJECTED` + `25 DIP / 100 ms` pauses from HITL-modal-scoped suspension; Aho-Corasick `[REDACTED_UNTRUSTED_INJECTION]` and sensitive-window blocks emit tamper-evident `SHA256(record \|\| prev_hash)` audit records. |
| 10 | **DAG Coverage & CI Hardware** | `windows-latest` CI runs unit/contract/static/replay-first telemetry tests; self-hosted Windows 11 hardware runs `4–8h` soak/canary budget gates, DXGI/WGC, and Intel Arc iGPU capacity tests. |

---

## 2. High-Level Design (HLD)

### 2.1 Telemetry, SLO & Capacity Architecture

```mermaid
flowchart LR
    subgraph PY["Python 3.13 Worker (jarvis_worker)"]
        PY_ACT["Tier 1/2A & Voice Spans"]
        PY_BUF["OtlpLoopbackForwarder\n(Bounded Batch Queue)"]
        PY_ACT --> PY_BUF
    end

    subgraph NET["NET 11 Host (Jarvis.Host.Windows)"]
        NET_ACT["Tier 0, Policy Gate & Kill Switch"]
        PIPE["Named Pipe / OTLP Loopback\n(\\\\.\\pipe\\WindowsJarvis.Control.v1)"]
        RING["Embedded OTel Ring Buffer\n(<= 128 MB, 200 MB Cap w/ MMF)"]
        TAIL["TailSampler & DDSketch\n(4.04% Head / 100% Error+Outlier)"]
        SLO["MultiWindowSloEvaluator\n(30d Budgets & Burn-Rate)"]
        CAP["HardwareCapacityMonitor\n(15.4 GB RAM / Arc iGPU N*=2 / L<=4)"]
        LOG["HashChainedAuditLogger\n(50 MB x 10 + 500 MB Audit Cap)"]
        SQLITE[("Local SQLite + JSONL Sink\n(%LOCALAPPDATA%\\WindowsJarvis\\)")]
        HUD["Agent 14 WPF Status Pill\n(Degraded/Warning + Tray Toast)"]
        ROUTER["Agent 04 Tier 2A Lifecycle\n(Unload <2.0 GB / Re-enable >3.5 GB)"]

        NET_ACT --> RING
        PY_BUF --> PIPE --> RING
        RING --> TAIL --> SQLITE
        TAIL --> SLO
        SLO --> HUD
        CAP --> HUD
        CAP --> ROUTER
        NET_ACT --> LOG --> SQLITE
    end
```

### 2.2 Upstream & Downstream Contracts

| Direction | Counterpart Agent | Contract / Interface | Payload & Semantics |
|---|---|---|---|
| **Upstream** | Agent 02 (`dotnet-desktop-engineer`) | `ITelemetrySink`, `IHealthProbe` | Emits Tier 0 spans (`< 50 ms`), Global Kill Switch abort timestamps (`kill_abort_ms`), Gen2 GC pause durations, and `.NET` working-set bytes. |
| **Upstream** | Agent 03 (`ai-engineer`) & Agent 04 (`multi-model-router-architect`) | `TelemetryBatch` (Protobuf over Named Pipe / OTLP loopback) | Emits `traceparent`, `correlation_id`, Tier 1/2A spans, `system_tokens`/`total_tokens`, `N*` iGPU concurrency, and CB state (`OPEN`/`HALF-OPEN`/`CLOSED`). |
| **Upstream** | Agent 08 (`loop-safety-engineer`) & Agent 09 (`security-defense-architect`) | `AuditEventRecord` | Emits Policy Gate `DENY`, UIPI `0x5`, `[REDACTED_UNTRUSTED_INJECTION]`, and sensitive-window block events for `SHA256(record \|\| prev_hash)` chaining. |
| **Downstream** | Agent 14 (`ui-ux-designer`) | `SreAlertEvent` (in-process observable) | Transitions WPF Status Pill to `Degraded / Warning` and triggers system tray toast for `1h/5m >= 14.4`, `6h/30m >= 6.0`, or Tier 2A RAM auto-unload. |
| **Downstream** | Agent 04 (`multi-model-router-architect`) | `CapacityThrottleCommand` (Named Pipe control message) | Signals `UnloadTier2A` when free RAM `< 2.0 GB` (or `5 min` idle) and `EnableTier2A` when free RAM `> 3.5 GB` after `30s` cooldown. |
| **Downstream** | Agent 15 (`devops-engineer`) & Agent 20 (`production-readiness-reviewer`) | `SoakBudgetReport` (JSON artifact) | Exports 30-day equivalent burn-rate & error-budget remaining `%` from local `4–8h` soak/canary runs to gate git-tag release freezes (`<= 0%`). |

### 2.3 Non-Functional Requirements (NFRs), SLIs & SLOs

| Capability | SLI Formula | 30-Day SLO | Error Budget (`43,200 m`) | Burn-Rate Alert Thresholds |
|---|---|---|---|---|
| **Tier 0 Fast Path** | `count(tier0_duration_ms < 50) / count(tier0_valid)` | **99.9%** | `43.2 min/month` | `1h/5m >= 14.4` (Banner), `6h/30m >= 6.0` (Warning) |
| **Tier 1 Perception Path** | `count(tier1_duration_ms < 300) / count(tier1_valid)` | **99.5%** | `216.0 min/month` | `1h/5m >= 14.4` (Banner), `6h/30m >= 6.0` (Warning) |
| **Global Kill Switch** | `count(kill_abort_ms < 50) / count(kill_triggers)` | **99.95%** | `21.6 min/month` | `1h/5m >= 14.4` (Immediate Banner + `RB-01`) |
| **Worker Crash Recovery** | `count(worker_restart_ms < 2000) / count(worker_crashes)` | **99.9%** | `43.2 min/month` | `>= 3` restarts in `5m` (`RB-02`) |
| **Action Success (No-Crash)** | `count(outcome != unhandled_error) / count(valid_commands)` | **99.5%** | `216.0 min/month` | `1d/2h >= 3.0` (Diagnostic), `3d/6h >= 1.0` (Drift) |
| **Composite End-to-End** | `A_STT × A_Router × A_IPC × A_Actuator × A_Verifier` | **99.5%** (`0.999^5`) | `216.0 min/month` | Release freeze if remaining budget `<= 0%` |

- **Telemetry Overhead Budget:** Embedded `.NET` OTel ring buffer `<= 128 MB` (`200 MB` total cap with MMF), `< 1.5%` CPU overhead, zero blocking on Tier 0/Kill Switch hot paths (`TryWrite` non-blocking ring buffer).
- **Log Rotation & Retention:** `%LOCALAPPDATA%\WindowsJarvis\logs\` — `50 MB` per file, max `10` gzipped files (`500 MB` cap per runtime); `Metrics: 30d`, `Traces: 14d`, `Audit/Error Logs: 30d` (or opt-in `180d` compliance profile with a **dedicated `500 MB` `audit_events` cap** isolated from debug logs).

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Module Layout

```text
src/dotnet/Jarvis.Adapters.Observability/
├── Jarvis.Adapters.Observability.csproj
├── Contracts/
│   ├── TelemetryEnums.cs
│   ├── SloModels.cs
│   └── CapacityModels.cs
├── Tracing/
│   ├── BoundedOtelRingBuffer.cs
│   └── TailBasedTraceSampler.cs
├── Metrics/
│   ├── DdSketchQuantileTracker.cs
│   └── MultiWindowSloEvaluator.cs
├── Capacity/
│   └── HardwareCapacityMonitor.cs
└── Logging/
    └── HashChainedAuditLogger.cs

src/python/jarvis_worker/adapters/telemetry/
├── __init__.py
├── contracts.py
├── otlp_loopback_forwarder.py
└── gpu_capacity_probe.py
```

### 3.2 `.NET 11` Observability Classes (`src/dotnet/Jarvis.Adapters.Observability/`)

#### 3.2.1 `Contracts/TelemetryEnums.cs` & `Contracts/SloModels.cs`
Locks the canonical 6-tool enum, bounded metric labels, and SLO/capacity records.

```csharp
namespace Jarvis.Adapters.Observability.Contracts;

/// <summary>
/// Bounded runtime identifiers permitted on OpenTelemetry metric dimensions.
/// </summary>
public enum TelemetryRuntime
{
    Dotnet,
    Python
}

/// <summary>
/// Bounded execution tier identifiers aligned with the Windows Jarvis routing model.
/// </summary>
public enum ExecutionTier
{
    Tier0 = 0,
    Tier1 = 1,
    Tier2 = 2
}

/// <summary>
/// Canonical 6-tool schema enum locked to system-prompt-v1.md.
/// </summary>
public enum CanonicalToolName
{
    OpenApp,
    ClickElement,
    TypeText,
    Hotkey,
    WaitForChange,
    Done
}

/// <summary>
/// Bounded outcome values permitted on OpenTelemetry metric dimensions.
/// </summary>
public enum ActionOutcome
{
    Ok,
    Error,
    Timeout,
    Denied
}

/// <summary>
/// Severity levels surfaced to the WPF Status Pill and system tray notifications.
/// </summary>
public enum SreAlertSeverity
{
    Healthy,
    SlowDrift,
    Diagnostic,
    UrgentWarning,
    ImmediateBanner
}

/// <summary>
/// Represents a completed span buffered for tail-based sampling decisions.
/// </summary>
public sealed record BufferedSpanRecord(
    string TraceId,
    string SpanId,
    string? ParentSpanId,
    TelemetryRuntime Runtime,
    ExecutionTier Tier,
    CanonicalToolName? Tool,
    ActionOutcome Outcome,
    double DurationMs,
    bool IsPolicyDenied,
    bool IsUipiAbort,
    bool IsKillSwitchTrigger,
    long TimestampUtcMs);

/// <summary>
/// Represents a multi-window burn-rate alert dispatched to the UI and runbook engine.
/// </summary>
public sealed record SreAlertEvent(
    string SloName,
    SreAlertSeverity Severity,
    double BurnRate,
    double RemainingErrorBudgetPercent,
    string RunbookId,
    string Message,
    long TimestampUtcMs);
```

#### 3.2.2 `Tracing/BoundedOtelRingBuffer.cs` & `Tracing/TailBasedTraceSampler.cs`
Implements the `<= 128 MB` lock-free bounded ring buffer and `4.04%` head / `100%` tail-sampling policy.

```csharp
using System.Collections.Concurrent;
using Jarvis.Adapters.Observability.Contracts;

namespace Jarvis.Adapters.Observability.Tracing;

/// <summary>
/// Lock-free bounded in-memory ring buffer capping local telemetry memory at 128 MB.
/// </summary>
public sealed class BoundedOtelRingBuffer
{
    private const int DefaultMaxBytes = 128 * 1024 * 1024;
    private const int EstimatedBytesPerSpan = 512;

    private readonly ConcurrentQueue<BufferedSpanRecord> _queue = new();
    private readonly int _maxItems;
    private int _currentCount;
    private long _droppedCount;

    /// <summary>
    /// Initializes a bounded ring buffer with an explicit memory ceiling.
    /// </summary>
    public BoundedOtelRingBuffer(int maxBytes = DefaultMaxBytes)
    {
        if (maxBytes <= EstimatedBytesPerSpan)
        {
            throw new ArgumentOutOfRangeException(nameof(maxBytes), "Buffer ceiling must exceed one span.");
        }

        _maxItems = maxBytes / EstimatedBytesPerSpan;
    }

    /// <summary>
    /// Gets the total number of spans evicted due to ring buffer saturation.
    /// </summary>
    public long DroppedCount => Interlocked.Read(ref _droppedCount);

    /// <summary>
    /// Attempts to enqueue a span without blocking the Tier 0 or Kill Switch hot path.
    /// </summary>
    public void Enqueue(BufferedSpanRecord span)
    {
        ArgumentNullException.ThrowIfNull(span);

        _queue.Enqueue(span);
        int newCount = Interlocked.Increment(ref _currentCount);
        if (newCount > _maxItems && _queue.TryDequeue(out _))
        {
            Interlocked.Decrement(ref _currentCount);
            Interlocked.Increment(ref _droppedCount);
        }
    }

    /// <summary>
    /// Drains up to the requested batch size of buffered spans for tail-sampling evaluation.
    /// </summary>
    public IReadOnlyList<BufferedSpanRecord> DrainBatch(int maxBatchSize)
    {
        if (maxBatchSize <= 0)
        {
            return Array.Empty<BufferedSpanRecord>();
        }

        var batch = new List<BufferedSpanRecord>(Math.Min(maxBatchSize, Math.Max(0, _currentCount)));
        while (batch.Count < maxBatchSize && _queue.TryDequeue(out var item))
        {
            Interlocked.Decrement(ref _currentCount);
            batch.Add(item);
        }

        return batch;
    }
}

/// <summary>
/// Evaluates traces using ~4.04% deterministic head-sampling and 100% tail-sampling for anomalies.
/// </summary>
public sealed class TailBasedTraceSampler
{
    private const double HeadSampleRate = 0.0404;
    private const double Tier0OutlierMs = 50.0;
    private const double Tier1OutlierMs = 300.0;

    /// <summary>
    /// Determines whether a completed trace must be persisted to the local SQLite/JSONL sink.
    /// </summary>
    public bool ShouldPersistTrace(IReadOnlyList<BufferedSpanRecord> traceSpans)
    {
        ArgumentNullException.ThrowIfNull(traceSpans);
        if (traceSpans.Count == 0)
        {
            return false;
        }

        foreach (var span in traceSpans)
        {
            if (IsTailSampledAnomaly(span))
            {
                return true;
            }
        }

        return IsDeterministicHeadSampled(traceSpans[0].TraceId);
    }

    private static bool IsTailSampledAnomaly(BufferedSpanRecord span)
    {
        if (span.Outcome != ActionOutcome.Ok ||
            span.IsPolicyDenied ||
            span.IsUipiAbort ||
            span.IsKillSwitchTrigger)
        {
            return true;
        }

        return (span.Tier == ExecutionTier.Tier0 && span.DurationMs > Tier0OutlierMs) ||
               (span.Tier == ExecutionTier.Tier1 && span.DurationMs > Tier1OutlierMs);
    }

    private static bool IsDeterministicHeadSampled(string traceId)
    {
        if (string.IsNullOrEmpty(traceId))
        {
            return false;
        }

        uint hash = 2166136261u;
        foreach (char c in traceId)
        {
            hash ^= c;
            hash *= 16777619u;
        }

        double normalized = (hash % 10000u) / 10000.0;
        return normalized < HeadSampleRate;
    }
}
```

#### 3.2.3 `Metrics/DdSketchQuantileTracker.cs` & `Metrics/MultiWindowSloEvaluator.cs`
Implements `α = 0.01` DDSketch latency quantiles and multi-window burn-rate alerts (`1h/5m >= 14.4`, `6h/30m >= 6.0`, `1d/2h >= 3.0`, `3d/6h >= 1.0`).

```csharp
using System.Collections.Concurrent;
using Jarvis.Adapters.Observability.Contracts;

namespace Jarvis.Adapters.Observability.Metrics;

/// <summary>
/// Logarithmic DDSketch quantile estimator with relative accuracy alpha = 0.01.
/// </summary>
public sealed class DdSketchQuantileTracker
{
    private const double Alpha = 0.01;
    private readonly double _gamma = (1.0 + Alpha) / (1.0 - Alpha);
    private readonly double _logGamma = Math.Log((1.0 + Alpha) / (1.0 - Alpha));
    private readonly ConcurrentDictionary<int, long> _buckets = new();
    private long _totalCount;

    /// <summary>
    /// Records a positive duration sample in milliseconds into the logarithmic bucket table.
    /// </summary>
    public void Record(double valueMs)
    {
        if (double.IsNaN(valueMs) || double.IsInfinity(valueMs) || valueMs < 0)
        {
            return;
        }

        double clamped = Math.Max(valueMs, 0.001);
        int index = (int)Math.Ceiling(Math.Log(clamped) / _logGamma);
        _buckets.AddOrUpdate(index, 1, static (_, count) => count + 1);
        Interlocked.Increment(ref _totalCount);
    }

    /// <summary>
    /// Computes the approximate value at the requested quantile in [0.0, 1.0].
    /// </summary>
    public double GetQuantile(double quantile)
    {
        if (quantile is < 0.0 or > 1.0)
        {
            throw new ArgumentOutOfRangeException(nameof(quantile));
        }

        long count = Interlocked.Read(ref _totalCount);
        if (count == 0)
        {
            return 0.0;
        }

        long targetRank = (long)Math.Ceiling(quantile * count);
        long cumulative = 0;

        foreach (var kvp in _buckets.OrderBy(static k => k.Key))
        {
            cumulative += kvp.Value;
            if (cumulative >= targetRank)
            {
                return 2.0 * Math.Pow(_gamma, kvp.Key) / (_gamma + 1.0);
            }
        }

        return 0.0;
    }
}

/// <summary>
/// Evaluates multi-window SLO burn rates and 30-day rolling error budgets.
/// </summary>
public sealed class MultiWindowSloEvaluator
{
    /// <summary>
    /// Evaluates short and long window error rates against the SLO target and returns an alert if breached.
    /// </summary>
    public SreAlertEvent Evaluate(
        string sloName,
        double sloTarget,
        double longWindowErrorRate,
        double shortWindowErrorRate,
        double thirtyDayErrorRate,
        string runbookId,
        long timestampUtcMs)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(sloName);
        ArgumentException.ThrowIfNullOrWhiteSpace(runbookId);

        double errorBudgetFraction = Math.Max(1e-9, 1.0 - sloTarget);
        double longBurn = longWindowErrorRate / errorBudgetFraction;
        double shortBurn = shortWindowErrorRate / errorBudgetFraction;
        double effectiveBurn = Math.Min(longBurn, shortBurn);
        double remainingPercent = Math.Max(0.0, (1.0 - (thirtyDayErrorRate / errorBudgetFraction)) * 100.0);

        SreAlertSeverity severity = effectiveBurn switch
        {
            >= 14.4 => SreAlertSeverity.ImmediateBanner,
            >= 6.0 => SreAlertSeverity.UrgentWarning,
            >= 3.0 => SreAlertSeverity.Diagnostic,
            >= 1.0 => SreAlertSeverity.SlowDrift,
            _ => SreAlertSeverity.Healthy
        };

        string message = severity == SreAlertSeverity.Healthy
            ? $"{sloName} within SLO budget ({remainingPercent:F1}% remaining)."
            : $"{sloName} burn rate {effectiveBurn:F2}x exceeded threshold ({remainingPercent:F1}% budget remaining).";

        return new SreAlertEvent(
            sloName,
            severity,
            effectiveBurn,
            remainingPercent,
            runbookId,
            message,
            timestampUtcMs);
    }
}
```

#### 3.2.4 `Capacity/HardwareCapacityMonitor.cs`
Enforces the `15.4 GB` RAM headroom, `L_max <= 4` queue depth, Intel Arc iGPU `N* = 2` cap, and `< 2.0 GB` unload / `> 3.5 GB` re-enable hysteresis with `30s` cooldown.

```csharp
namespace Jarvis.Adapters.Observability.Capacity;

/// <summary>
/// Action emitted by the capacity monitor to protect the 15.4 GB RAM and Intel Arc iGPU budget.
/// </summary>
public enum CapacityAction
{
    None,
    UnloadTier2A,
    EnableTier2A,
    BackpressureAlert
}

/// <summary>
/// Snapshot of host memory, queue depth, and Intel Arc iGPU concurrency.
/// </summary>
public sealed record CapacitySnapshot(
    double FreeRamGb,
    double TotalRamUtilizationPercent,
    int IpcQueueDepth,
    int ActiveArcIgpuWorkers,
    long DotnetWorkingSetMb,
    long PythonWorkingSetMb,
    long TimestampUtcMs);

/// <summary>
/// Monitors 15.4 GB RAM, queue depth L_max <= 4, and Intel Arc iGPU N* = 2 with hysteresis.
/// </summary>
public sealed class HardwareCapacityMonitor
{
    private const double UnloadFreeRamGb = 2.0;
    private const double ReEnableFreeRamGb = 3.5;
    private const long CooldownMs = 30_000;
    private const int MaxQueueDepth = 4;

    private bool _tier2AUnloaded;
    private long _lastTransitionUtcMs;

    /// <summary>
    /// Evaluates a hardware capacity snapshot and returns any required lifecycle or alert action.
    /// </summary>
    public CapacityAction Evaluate(CapacitySnapshot snapshot)
    {
        ArgumentNullException.ThrowIfNull(snapshot);

        if (!_tier2AUnloaded && snapshot.FreeRamGb < UnloadFreeRamGb)
        {
            _tier2AUnloaded = true;
            _lastTransitionUtcMs = snapshot.TimestampUtcMs;
            return CapacityAction.UnloadTier2A;
        }

        if (_tier2AUnloaded &&
            snapshot.FreeRamGb > ReEnableFreeRamGb &&
            (snapshot.TimestampUtcMs - _lastTransitionUtcMs) >= CooldownMs)
        {
            _tier2AUnloaded = false;
            _lastTransitionUtcMs = snapshot.TimestampUtcMs;
            return CapacityAction.EnableTier2A;
        }

        if (snapshot.IpcQueueDepth > MaxQueueDepth || snapshot.TotalRamUtilizationPercent > 85.0)
        {
            return CapacityAction.BackpressureAlert;
        }

        return CapacityAction.None;
    }
}
```

#### 3.2.5 `Logging/HashChainedAuditLogger.cs`
Enforces `SHA256(record || prev_hash)` chaining, `50 MB x 10` rotation, and the dedicated `500 MB` `audit_events` cap (preserving opt-in `180d` compliance logs).

```csharp
using System.Security.Cryptography;
using System.Text;

namespace Jarvis.Adapters.Observability.Logging;

/// <summary>
/// Writes tamper-evident SHA-256 hash-chained audit records with a dedicated 500 MB cap.
/// </summary>
public sealed class HashChainedAuditLogger : IDisposable
{
    private const long MaxChunkBytes = 50L * 1024 * 1024;
    private const long DedicatedAuditCapBytes = 500L * 1024 * 1024;

    private readonly string _auditDirectory;
    private readonly object _syncLock = new();
    private string _previousHash = new('0', 64);
    private FileStream? _activeStream;
    private long _currentChunkBytes;

    /// <summary>
    /// Initializes the hash-chained audit logger targeting the dedicated audit directory.
    /// </summary>
    public HashChainedAuditLogger(string auditDirectory)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(auditDirectory);
        _auditDirectory = auditDirectory;
        Directory.CreateDirectory(_auditDirectory);
    }

    /// <summary>
    /// Appends a JSON audit payload chained to the previous record's SHA-256 digest.
    /// </summary>
    public string AppendRecord(string jsonPayload)
    {
        ArgumentException.ThrowIfNullOrWhiteSpace(jsonPayload);

        lock (_syncLock)
        {
            EnsureStreamOpen();
            string chainedInput = string.Concat(jsonPayload, "|", _previousHash);
            byte[] digest = SHA256.HashData(Encoding.UTF8.GetBytes(chainedInput));
            string currentHash = Convert.ToHexString(digest).ToLowerInvariant();
            string line = $"{{\"prev\":\"{_previousHash}\",\"hash\":\"{currentHash}\",\"payload\":{jsonPayload}}}\n";
            byte[] bytes = Encoding.UTF8.GetBytes(line);

            _activeStream!.Write(bytes, 0, bytes.Length);
            _activeStream.Flush();
            _currentChunkBytes += bytes.Length;
            _previousHash = currentHash;

            if (_currentChunkBytes >= MaxChunkBytes)
            {
                RotateChunk();
            }

            return currentHash;
        }
    }

    /// <summary>
    /// Releases the underlying audit file stream.
    /// </summary>
    public void Dispose()
    {
        lock (_syncLock)
        {
            _activeStream?.Dispose();
            _activeStream = null;
        }
    }

    private void EnsureStreamOpen()
    {
        if (_activeStream is not null)
        {
            return;
        }

        string path = Path.Combine(_auditDirectory, $"audit_{DateTime.UtcNow:yyyyMMdd_HHmmss}.jsonl");
        _activeStream = new FileStream(path, FileMode.Append, FileAccess.Write, FileShare.Read);
        _currentChunkBytes = _activeStream.Length;
    }

    private void RotateChunk()
    {
        _activeStream?.Dispose();
        _activeStream = null;
        _currentChunkBytes = 0;

        var files = new DirectoryInfo(_auditDirectory)
            .GetFiles("audit_*.jsonl*")
            .OrderBy(static f => f.CreationTimeUtc)
            .ToList();

        long totalBytes = files.Sum(static f => f.Length);
        int index = 0;
        while (totalBytes > DedicatedAuditCapBytes && index < files.Count - 1)
        {
            totalBytes -= files[index].Length;
            files[index].Delete();
            index++;
        }
    }
}
```

### 3.3 `Python 3.13` Telemetry Classes (`src/python/jarvis_worker/adapters/telemetry/`)

#### 3.3.1 `contracts.py` & `otlp_loopback_forwarder.py`
Forwards bounded `Python` spans/metrics to the `.NET` host over Named Pipe / OTLP loopback without blocking Tier 1/2A execution.

```python
from __future__ import annotations

from collections import deque
from dataclasses import dataclass
from enum import Enum
from typing import Protocol


class CanonicalTool(str, Enum):
    """Canonical 6-tool enum locked to system-prompt-v1.md."""

    OPEN_APP = "open_app"
    CLICK_ELEMENT = "click_element"
    TYPE_TEXT = "type_text"
    HOTKEY = "hotkey"
    WAIT_FOR_CHANGE = "wait_for_change"
    DONE = "done"


class ActionOutcome(str, Enum):
    """Bounded outcome labels permitted on metric dimensions."""

    OK = "ok"
    ERROR = "error"
    TIMEOUT = "timeout"
    DENIED = "denied"


@dataclass(frozen=True, slots=True)
class PythonSpanPayload:
    """Immutable span record forwarded from Python 3.13 to the .NET OTel ring buffer."""

    trace_id: str
    span_id: str
    parent_span_id: str | None
    tier: int
    tool: CanonicalTool | None
    outcome: ActionOutcome
    duration_ms: float
    timestamp_utc_ms: int


class PipeTransport(Protocol):
    """Transport abstraction for sending Protobuf TelemetryBatch frames over Named Pipe."""

    def send_telemetry_batch(self, spans: list[PythonSpanPayload]) -> bool:
        """Transmits a batch of spans to the .NET host; returns False on backpressure."""
        ...


class OtlpLoopbackForwarder:
    """Bounded non-blocking span forwarder for the Python 3.13 worker."""

    def __init__(self, transport: PipeTransport, max_queue_size: int = 2048) -> None:
        """Initializes the forwarder with a bounded deque to prevent memory growth."""
        if max_queue_size <= 0:
            raise ValueError("max_queue_size must be positive")
        self._transport = transport
        self._queue: deque[PythonSpanPayload] = deque(maxlen=max_queue_size)
        self._dropped_count = 0

    @property
    def dropped_count(self) -> int:
        """Returns the count of spans evicted when the local queue reached capacity."""
        return self._dropped_count

    def record_span(self, span: PythonSpanPayload) -> None:
        """Buffers a span in O(1) time without blocking the caller."""
        if len(self._queue) == self._queue.maxlen:
            self._dropped_count += 1
        self._queue.append(span)

    def flush_batch(self, max_batch: int = 64) -> int:
        """Flushes up to max_batch spans over the Named Pipe; requeues on transient failure."""
        if max_batch <= 0 or not self._queue:
            return 0

        batch: list[PythonSpanPayload] = []
        while self._queue and len(batch) < max_batch:
            batch.append(self._queue.popleft())

        if not self._transport.send_telemetry_batch(batch):
            for item in reversed(batch):
                if len(self._queue) < (self._queue.maxlen or 0):
                    self._queue.appendleft(item)
                else:
                    self._dropped_count += 1
            return 0

        return len(batch)
```

#### 3.3.2 `gpu_capacity_probe.py`
Enforces `N* = 2` concurrent Intel Arc iGPU tasks and tracks `L_max <= 4` queue saturation.

```python
from __future__ import annotations

import asyncio


class ArcIgpuConcurrencyGate:
    """Caps concurrent Intel Arc iGPU inference/perception tasks at N* = 2."""

    def __init__(self, max_concurrent: int = 2, max_queue_depth: int = 4) -> None:
        """Initializes the semaphore and queue-depth ceiling aligned with USL analysis."""
        if max_concurrent <= 0 or max_queue_depth <= 0:
            raise ValueError("Concurrency and queue limits must be positive")
        self._semaphore = asyncio.Semaphore(max_concurrent)
        self._max_queue_depth = max_queue_depth
        self._waiting = 0

    @property
    def queue_depth(self) -> int:
        """Returns the current number of tasks waiting for an Arc iGPU slot."""
        return self._waiting

    async def acquire_slot(self, timeout_sec: float = 0.5) -> bool:
        """Attempts to acquire an iGPU execution slot, rejecting immediately if L > L_max."""
        if self._waiting >= self._max_queue_depth:
            return False

        self._waiting += 1
        try:
            await asyncio.wait_for(self._semaphore.acquire(), timeout=timeout_sec)
            return True
        except TimeoutError:
            return False
        finally:
            self._waiting -= 1

    def release_slot(self) -> None:
        """Releases a previously acquired Arc iGPU execution slot."""
        self._semaphore.release()
```

### 3.4 Error Handling & Runbook Mapping

| Failure Mode | Detection Signal | Automated Mitigation | Runbook |
|---|---|---|---|
| Ring buffer saturation (`> 128 MB`) | `DroppedCount > 0` | Evict oldest non-anomaly head-sampled spans; preserve 100% anomaly spans | `RB-04` |
| Named Pipe backpressure (`L > 4` for `30s`) | `OtlpLoopbackForwarder.flush_batch == 0` or `IpcQueueDepth > 4` | Requeue up to `2048` spans; trigger `CapacityAction.BackpressureAlert` | `RB-05` |
| Free RAM `< 2.0 GB` | `HardwareCapacityMonitor.Evaluate` | Emit `UnloadTier2A` + WPF `Degraded / Warning` + system tray toast | `RB-03` |
| Kill Switch `P99.9 >= 50 ms` | `DdSketchQuantileTracker.GetQuantile(0.999) >= 50` | Trigger `ImmediateBanner` (`1h/5m >= 14.4`) + halt automation saga | `RB-01` |
| Python worker crash loop (`>= 3` in `5m`) | `worker_restart_ms >= 2000` or restart counter | Transition `TaskSaga` to `Paused/Killed`; surface `RB-02` diagnostic | `RB-02` |

### 3.5 Triad Test Strategy (`tests/dotnet/` & `tests/python/`)

1. **Positive Tests:**
   - `BoundedOtelRingBuffer` enqueues/drains spans without blocking and preserves `TailBasedTraceSampler` `100%` retention on `ActionOutcome.Error`, `IsPolicyDenied`, `IsUipiAbort`, `IsKillSwitchTrigger`, and Tier 0 `> 50 ms` / Tier 1 `> 300 ms` outliers.
   - `DdSketchQuantileTracker` estimates `P50`, `P95`, `P99.9` within `±1%` relative error (`α = 0.01`).
   - `HardwareCapacityMonitor` transitions `None` → `UnloadTier2A` (`< 2.0 GB`) → `EnableTier2A` (`> 3.5 GB` after `30s` cooldown).
   - `HashChainedAuditLogger` produces verifiable `SHA256(payload|prev_hash)` chains across chunk rotations.
2. **Negative Tests:**
   - Reject invalid `maxBytes <= 512`, out-of-range quantiles (`< 0` or `> 1`), null/whitespace `sloName` or `jsonPayload`, and non-positive `max_queue_size` in `OtlpLoopbackForwarder`.
   - `OtlpLoopbackForwarder.flush_batch` returns `0` and requeues spans when `PipeTransport.send_telemetry_batch` returns `False`.
3. **Edge-Case Tests:**
   - Ring buffer wrap-around at exact `128 MB` boundary (`DroppedCount` increments without throwing).
   - Hysteresis anti-flap: RAM oscillating between `2.1 GB` and `3.4 GB` or recovering `> 3.5 GB` before `30s` cooldown must **not** re-enable Tier 2A.
   - `ArcIgpuConcurrencyGate` rejects immediately when `queue_depth == 4` (`L_max`), and `HashChainedAuditLogger` enforces the `500 MB` dedicated cap without deleting the active chunk.
