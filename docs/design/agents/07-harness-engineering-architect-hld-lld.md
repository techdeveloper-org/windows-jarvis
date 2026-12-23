# Agent 07 HLD & LLD: `harness-engineering-architect`

> **System:** Windows Jarvis (`Jarvis.sln`)  
> **Agent Role:** `harness-engineering-architect` (Domain 50: Runtime Control Loop, Tool Mediation, Budget & Resilience Governance)  
> **Source Inputs:** [`07-harness-engineering-architect-plan.md`](../../planning/agents/07-harness-engineering-architect-plan.md), [`07-harness-engineering-architect-doubts.md`](../../planning/doubts/07-harness-engineering-architect-doubts.md), [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md)  
> **Status:** Canonical Design Specification (All 10 Cross-Agent Conflicts & Agent 07 Doubts Locked)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Control-Loop Ownership Split
Windows Jarvis splits runtime execution across two processes connected over Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` (Protobuf `.proto` in `schemas/ipc/`):

| Process / Assembly | Runtime | Owned Harness Responsibilities |
|---|---|---|
| **`.NET 11` OS Host** (`src/dotnet/Jarvis.Application/`) | Outer `TaskSaga` | Task lifecycle state machine, `stopWhen(s_t)` kill-switch & stagnation signals, Tier 0 (`< 50 ms`) fast-path, Tier 1 (`50-300 ms`) Zero-LLM execution, lightweight synchronous Stage 2 (`PolicyGate`) + Stage 3 (`V(args)`) for Tier 0/1, HITL modal suspension/resume, `IActuator` dispatch, cumulative stock budget `B` & `T_max` enforcement |
| **`Python 3.13` Cognitive Worker** (`src/python/jarvis_worker/application/harness/`) | Inner Tier 2 Loop | Tier 2 LLM HTTP/inference calls (`openvino-genai` primary / Ollama optional; Tier 2B Cloud disabled by default), Token-Bucket rate limiter `(C=5, r=1.0/s, W=1)`, Full-Jitter Exponential Backoff (`k=3`, `cap=30.0s`), 3-State Circuit Breaker (`N=10`, `3` `HALF-OPEN` probes), Tier 2 5-stage tool-call mediation & `V(args)` pre-check |

### 1.2 Locked Numerical Constants & Architectural Decisions
1. **Cumulative Stock Budget (`B`):** `25,000` tokens/task (hard economic stop; no intra-run recovery).
2. **Hard Turn Cap (`T_max`):** `15` turns/task.
3. **Circuit Breaker Window (`N`):** `10` calls rolling window (`theta = 0.5`, trips at `F >= 5` failures).
4. **Circuit Breaker `HALF-OPEN` Probes:** `3` consecutive probe successes required to transition `HALF-OPEN -> CLOSED`; any probe failure trips back to `OPEN`.
5. **Retry Backoff Cap:** `30.0s` max backoff (`base = 1.0s`, `b = 2`, `k = 3` total attempts = `1` initial + `2` retries, `<= 10%` whole-loop retry budget).
6. **Token-Bucket Rate Limiter (`(C, r, W)`):** `C = 5` tokens burst capacity, `r = 1.0` token/sec sustained refill, `W = 1` max concurrent in-flight Tier 2 inference (`asyncio.Semaphore(1)`).
7. **Tier 0 / Tier 1 Mediation:** Synchronous lightweight `.NET` Stage 2 (`PolicyGate`) + Stage 3 (`V(args)`) with `< 1 ms` overhead and zero LLM loop/token bookkeeping.
8. **Quadratic Compaction Dropped:** `C_s = 3,000` summarization is removed. Agent 05's sliding window (last `3` compressed steps `<= 200` tokens + differential UIA/OCR `<= 1,050` tokens + `system_tokens <= 600` tokens) keeps every Tier 2 turn `< 2,000` tokens with zero extra LLM calls.
9. **Non-Roster Agent Reference Removed:** All references to `harness-mathematics-expert` are removed; parameter derivations are frozen as locked constants.

### 1.3 Enforcement of All 10 Cross-Agent Locked Resolutions

| # | Conflict Area | Locked Resolution Enforced in Agent 07 |
|---|---|---|
| **1** | **Repo & Project Naming** | Uses `Jarvis.sln`; `.NET 11` code in `src/dotnet/Jarvis.Application/` & `tests/dotnet/Jarvis.Application.Tests/`; Python in `src/python/jarvis_worker/application/harness/` & `tests/python/harness/`; `Generated/`/`generated/` excluded from lint/doc/clone gates. |
| **2** | **IPC & Single Source of Truth** | All `.NET <-> Python` harness commands/observations use Protobuf DTOs generated from `schemas/ipc/*.proto` over `\\.\pipe\WindowsJarvis.Control.v1`; frame readiness uses `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`). |
| **3** | **Canonical 6-Tool Catalog** | `V(args)` validates strictly against `system-prompt-v1.md`: `open_app`, `click_element(target_id)`, `type_text(clear_first, submit_enter)`, `hotkey`, `wait_for_change`, `done(success: bool)`, outer `{"tool","args","confidence","reason"}`, negative multi-monitor `x/y` (`-32768..32767`), extended hotkeys (`f4, c, v, x, z, a, s, r, l`). |
| **4** | **System Prompt Token Budget** | `HarnessBudgetTracker` accounts for `ContextBundle.system_tokens <= 600` inside the `< 2,000`-token per-turn ceiling and `B = 25,000` task ceiling. |
| **5** | **UI Framework (WPF)** | HITL approval requests from Stage 2 (`REQUIRE_APPROVAL`) dispatch to the WPF (`net11.0-windows10.0.26100.0`) modal overlay. |
| **6** | **Voice Pipeline Ownership** | Python primary (`Silero VAD + faster-whisper + Piper`), `.NET` SAPI5 fallback; transcribed intents enter `TaskSaga` identically regardless of source. |
| **7** | **Tier 1/2 Runtime Architecture** | Tier 0 (`< 50 ms`) in `.NET 11`; Tier 1 (`50-300 ms`) strictly Zero-LLM; Tier 2A `openvino-genai` primary + optional Ollama (5-min idle unload); Tier 2B Cloud hard-disabled (`CB[local] == OPEN` -> `human_fallback` unless DPAPI opt-in); 10% Shadow SPRT disabled by default. |
| **8** | **Resilience & Budget Constants** | `B = 25,000`, `N = 10`, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`, no quadratic compaction, lightweight `.NET` Gate + `V(args)` for Tier 0/1, Python owns LLM HTTP/retry/CB. |
| **9** | **Kill Switch vs HITL & Injection** | Mouse kill switch (`LLMHF_INJECTED` + DPI-scaled `25 DIP` over `100 ms`) pauses `TaskSaga`; global `> 25 DIP` hook is suspended while WPF HITL modal is open (`Esc` = Deny inside modal). Aho-Corasick redacts `[REDACTED_UNTRUSTED_INJECTION]` + logs; sensitive windows (KeePass/1Password/Winlogon) block all perception + input. |
| **10** | **DAG & CI Hardware Reality** | Unit/contract/static/replay-first harness tests run on `windows-latest`; live hook/DXGI/WGC/Intel Arc/soak tests run on self-hosted Windows 11 hardware. |

---

## 2. High-Level Design (HLD)

### 2.1 Harness Lifecycle & Model-vs-Harness Split
1. **Model (`pi`)** proposes **WHAT** action to take (`a_t in A_tool union {done}`) conditioned on bounded context `H_t` (`< 2,000` tokens/turn).
2. **Harness (`E`)** owns **HOW** `a_t` executes (5-stage mediation, `V(args)`, bounded dispatch, retry, CB) and **WHETHER** the loop continues (`STOP` predicate).
3. **Disjunctive `STOP` Predicate & Strict Precedence:**
   ```text
   STOP(s_t, t, tokens_t) = isFinal(a_t) OR stopWhen(s_t) OR (tokens_t >= B) OR (t >= T_max)
   ```
   Evaluated in strict order at the end of every turn `t`:
   1. `isFinal(a_t)` (`a_t.tool == "done"`) -> `finishReason = "stop"` (success wins even if `t == T_max` or `tokens_t == B`).
   2. `stopWhen(s_t)` (exogenous `X_kill`, sensitive-window lock, `CB[local] == OPEN` without cloud opt-in, or stagnation/ping-pong abort) -> `finishReason = "aborted"`.
   3. `tokens_t >= B` (`B = 25,000`) -> `finishReason = "length"`.
   4. `t >= T_max` (`T_max = 15`) -> `finishReason = "aborted"` (safety net; returns last available state).
   - Intermediate non-terminal turns emit `finishReason = "tool-calls"`.

### 2.2 End-to-End Architecture Diagram

```mermaid
flowchart TD
    User["User Intent (Voice / Hotkey)"] --> Saga["NET TaskSaga (Outer Loop)"]
    Saga --> KillCheck{"stopWhen(s_t) / Sensitive Window?"}
    KillCheck -- Yes --> Abort["Terminate: finishReason = aborted"]
    KillCheck -- No --> TierRoute{"Tier Router"}

    TierRoute -- "Tier 0 (<50ms) / Tier 1 (50-300ms)" --> NetGate["NET Lightweight PolicyGate + V(args) (<1ms)"]
    NetGate -- "DENY / V=0" --> ObsInject["Inject Structured Observation"]
    NetGate -- "REQUIRE_APPROVAL" --> Hitl["WPF HITL Modal (Suspend >25 DIP Hook)"]
    Hitl -- Approved --> Actuator["NET IActuator Bounded Dispatch"]
    Hitl -- "Denied / Esc" --> ObsInject
    NetGate -- ALLOW --> Actuator

    TierRoute -- "Tier 2 (LLM Cognitive)" --> IpcReq["Protobuf Request via Named Pipe"]
    IpcReq --> PyWorker["Python Tier2ExecutionHarness"]
    PyWorker --> Bucket["TokenBucket (C=5, r=1/s, W=1)"]
    Bucket --> CB{"3-State CircuitBreaker (N=10, 3 Probes)"}
    CB -- "OPEN (No Cloud Opt-In)" --> HumanFallback["Return CB_OPEN -> human_fallback"]
    CB -- "CLOSED / HALF-OPEN" --> Retry["Full-Jitter Backoff (k=3, cap=30s)"]
    Retry --> LLM["openvino-genai / Ollama"]
    LLM --> PyMediate["Python Stage 1-3: Intercept, Gate, V(args)"]
    PyMediate -- "V=0" --> PyObs["Return Validation Error Observation"]
    PyMediate -- "V=1" --> IpcResp["Protobuf ActionStep -> NET"]
    IpcResp --> NetGate

    Actuator --> StopEval{"STOP Predicate (isFinal > stopWhen > B >= 25k > T_max >= 15)"}
    ObsInject --> StopEval
    PyObs --> StopEval
    HumanFallback --> Abort
    StopEval -- "STOP == false (tool-calls)" --> Saga
    StopEval -- "STOP == true" --> Done["Emit Final TaskResult + OTel Span"]
```

### 2.3 Upstream & Downstream Contracts
- **Upstream (`Agent 05` Context & `Agent 06` Prompt):** Receives `ContextBundle` (`system_tokens <= 600`, differential UIA/OCR `<= 1,050`, last `3` steps `<= 200`, total `< 2,000`) and enforces `system-prompt-v1.md` 6-tool JSON output (`{"tool","args","confidence","reason"}`).
- **Upstream (`Agent 08` Loop Safety & `Agent 09` Security):** Consumes `stopWhen(s_t)` signals (`X_kill`, stagnation detector, sensitive-window block) and Aho-Corasick sanitized observations (`[REDACTED_UNTRUSTED_INJECTION]`).
- **Downstream (`Agent 02` / `Agent 14` WPF Host & `IActuator`):** Sends `REQUIRE_APPROVAL` to WPF HITL modal (which suspends `> 25 DIP` mouse hook while open) and dispatches validated `ToolCall`s to `IActuator` under per-tool timeouts (`10s` for `open_app`/`wait_for_change`; `3s` for `click_element`/`type_text`/`hotkey`).
- **Downstream (`Agent 13` SRE):** Emits OpenTelemetry traces (`jarvis.harness.saga`, `jarvis.harness.mediate`, `jarvis.harness.llm_call`) and counters (`jarvis_tokens_used`, `jarvis_cb_state`, `jarvis_retry_count`).

### 2.4 Non-Functional Requirements (NFRs) & Service Level Objectives (SLOs)

| Metric | Target / SLO | Mechanism |
|---|---|---|
| **Tier 0 Gate + `V(args)` Overhead** | `< 1 ms` p99 (inside `< 50 ms` Tier 0 budget) | Synchronous in-process `.NET` dictionary/schema check; zero allocations on hot path |
| **Tier 1 Gate + `V(args)` Overhead** | `< 1 ms` p99 (inside `50-300 ms` Tier 1 budget) | Reuses same lightweight `.NET` gate; zero LLM token accounting |
| **Task Token Ceiling (`B`)** | `<= 25,000` tokens/task | Hard monotonic counter in `TaskSaga`; `finishReason = "length"` at `>= 25,000` |
| **Task Turn Ceiling (`T_max`)** | `<= 15` turns/task | Hard turn counter; `finishReason = "aborted"` at `>= 15` |
| **Retry Budget & Backoff** | `k <= 3` attempts, `cap = 30.0s`, `<= 10%` loop retries | Full-Jitter `U(0, min(30.0, 1.0 * 2^n))` on `429/5xx/timeout` only |
| **CB False-Trip & Blast Radius** | `N = 10`, `F >= 5` trips; `3` `HALF-OPEN` probes | Fails fast when `OPEN`; routes to `human_fallback` if cloud opt-in disabled |
| **Host RAM Discipline** | Fits `15.4 GB` Windows 11 laptop | `W = 1` (`asyncio.Semaphore(1)`), no summarization model, 5-min Tier 2A idle unload |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact File Paths

#### `.NET 11` (`src/dotnet/Jarvis.Application/` & `tests/dotnet/Jarvis.Application.Tests/`)
- `src/dotnet/Jarvis.Application/Harness/TaskSaga.cs`
- `src/dotnet/Jarvis.Application/Harness/TaskSagaState.cs`
- `src/dotnet/Jarvis.Application/Harness/LightweightPolicyGate.cs`
- `src/dotnet/Jarvis.Application/Harness/ToolSchemaValidator.cs`
- `src/dotnet/Jarvis.Application/Harness/StopPredicateEvaluator.cs`
- `tests/dotnet/Jarvis.Application.Tests/Harness/TaskSagaTests.cs`
- `tests/dotnet/Jarvis.Application.Tests/Harness/LightweightPolicyGateTests.cs`
- `tests/dotnet/Jarvis.Application.Tests/Harness/ToolSchemaValidatorTests.cs`
- `tests/dotnet/Jarvis.Application.Tests/Harness/StopPredicateEvaluatorTests.cs`

#### `Python 3.13` (`src/python/jarvis_worker/application/harness/` & `tests/python/harness/`)
- `src/python/jarvis_worker/application/harness/__init__.py`
- `src/python/jarvis_worker/application/harness/tier2_harness.py`
- `src/python/jarvis_worker/application/harness/token_bucket.py`
- `src/python/jarvis_worker/application/harness/retry_policy.py`
- `src/python/jarvis_worker/application/harness/circuit_breaker.py`
- `src/python/jarvis_worker/application/harness/tool_mediation.py`
- `tests/python/harness/test_tier2_harness.py`
- `tests/python/harness/test_token_bucket.py`
- `tests/python/harness/test_retry_policy.py`
- `tests/python/harness/test_circuit_breaker.py`
- `tests/python/harness/test_tool_mediation.py`

### 3.2 Concrete `.NET 11` Classes (`Jarvis.Application.Harness`)

```csharp
namespace Jarvis.Application.Harness;

/// <summary>
/// Represents the lifecycle states of the outer <see cref="TaskSaga"/> state machine.
/// </summary>
public enum TaskSagaState
{
    Idle = 0,
    Running = 1,
    AwaitingHitl = 2,
    Paused = 3,
    Completed = 4,
    Aborted = 5
}

/// <summary>
/// Defines the terminal and intermediate stop reasons emitted by the harness.
/// </summary>
public enum FinishReason
{
    ToolCalls = 0,
    Stop = 1,
    Length = 2,
    Aborted = 3
}

/// <summary>
/// Evaluates the disjunctive STOP predicate with strict precedence:
/// isFinal &gt; stopWhen &gt; (tokens &gt;= B) &gt; (turn &gt;= T_max).
/// </summary>
public sealed class StopPredicateEvaluator
{
    public const int DefaultTokenBudgetB = 25_000;
    public const int DefaultMaxTurnsTMax = 15;

    /// <summary>
    /// Evaluates whether the saga must terminate after turn <paramref name="turn"/>.
    /// </summary>
    /// <param name="isFinal">True when the proposed tool is <c>done</c>.</param>
    /// <param name="stopWhenTriggered">True when kill-switch, sensitive-window, or stagnation fires.</param>
    /// <param name="cumulativeTokens">Cumulative task tokens consumed so far.</param>
    /// <param name="turn">One-based completed turn index.</param>
    /// <returns>Tuple indicating whether to stop and the canonical <see cref="FinishReason"/>.</returns>
    public (bool ShouldStop, FinishReason Reason) Evaluate(
        bool isFinal,
        bool stopWhenTriggered,
        int cumulativeTokens,
        int turn)
    {
        if (isFinal)
        {
            return (true, FinishReason.Stop);
        }

        if (stopWhenTriggered)
        {
            return (true, FinishReason.Aborted);
        }

        if (cumulativeTokens >= DefaultTokenBudgetB)
        {
            return (true, FinishReason.Length);
        }

        if (turn >= DefaultMaxTurnsTMax)
        {
            return (true, FinishReason.Aborted);
        }

        return (false, FinishReason.ToolCalls);
    }
}
```

```csharp
namespace Jarvis.Application.Harness;

/// <summary>
/// Policy decision returned by <see cref="LightweightPolicyGate"/>.
/// </summary>
public enum GateDecision
{
    Allow = 0,
    RequireApproval = 1,
    Deny = 2
}

/// <summary>
/// Synchronous Stage 2 permission gate for Tier 0, Tier 1, and Tier 2 actions (&lt; 1 ms).
/// </summary>
public sealed class LightweightPolicyGate
{
    private static readonly HashSet<string> AllowedTools = new(StringComparer.Ordinal)
    {
        "open_app", "click_element", "type_text", "hotkey", "wait_for_change", "done"
    };

    private static readonly HashSet<string> ProtectedKeywords = new(StringComparer.OrdinalIgnoreCase)
    {
        "uac", "elevated", "format", "regedit", "credential", "password", "keepass", "1password", "winlogon"
    };

    /// <summary>
    /// Evaluates tool permission independent of model confidence or rationale text.
    /// </summary>
    /// <param name="toolName">Canonical tool identifier.</param>
    /// <param name="targetContext">Normalized target window/element metadata.</param>
    /// <param name="isSensitiveWindowActive">True when a credential/security window is focused.</param>
    /// <returns>A <see cref="GateDecision"/> enforcing least-privilege execution.</returns>
    public GateDecision Evaluate(string toolName, string targetContext, bool isSensitiveWindowActive)
    {
        if (!AllowedTools.Contains(toolName))
        {
            return GateDecision.Deny;
        }

        if (isSensitiveWindowActive && toolName is not ("wait_for_change" or "done"))
        {
            return GateDecision.Deny;
        }

        if (toolName is "wait_for_change" or "done")
        {
            return GateDecision.Allow;
        }

        foreach (var keyword in ProtectedKeywords)
        {
            if (targetContext.Contains(keyword, StringComparison.OrdinalIgnoreCase))
            {
                return GateDecision.RequireApproval;
            }
        }

        return GateDecision.Allow;
    }
}

/// <summary>
/// Decidable total predicate V(args) validating the canonical 6-tool catalog and multi-monitor bounds.
/// </summary>
public sealed class ToolSchemaValidator
{
    private const int MinCoord = -32768;
    private const int MaxCoord = 32767;

    private static readonly HashSet<string> AllowedHotkeys = new(StringComparer.OrdinalIgnoreCase)
    {
        "ctrl", "alt", "shift", "win", "enter", "tab", "esc", "backspace", "delete",
        "up", "down", "left", "right", "f4", "c", "v", "x", "z", "a", "s", "r", "l"
    };

    /// <summary>
    /// Validates tool arguments against canonical schema rules before actuator dispatch.
    /// </summary>
    /// <param name="toolName">Canonical tool name.</param>
    /// <param name="args">Parsed argument dictionary.</param>
    /// <returns>Validation result with structured error details when invalid.</returns>
    public (bool IsValid, string? ErrorField, string? Expected) Validate(
        string toolName,
        IReadOnlyDictionary<string, object?> args)
    {
        return toolName switch
        {
            "open_app" => args.TryGetValue("app_name", out var app) && app is string s && !string.IsNullOrWhiteSpace(s)
                ? (true, null, null)
                : (false, "app_name", "non-empty string"),

            "click_element" => ValidateClickElement(args),

            "type_text" => args.TryGetValue("text", out var txt) && txt is string
                ? (true, null, null)
                : (false, "text", "string"),

            "hotkey" => ValidateHotkey(args),

            "wait_for_change" => args.TryGetValue("timeout_ms", out var ms) && ms is int i && i is >= 100 and <= 10_000
                ? (true, null, null)
                : (false, "timeout_ms", "integer in [100, 10000]"),

            "done" => args.TryGetValue("success", out var ok) && ok is bool
                ? (true, null, null)
                : (false, "success", "boolean"),

            _ => (false, "tool", "one of canonical 6 tools")
        };
    }

    private static (bool, string?, string?) ValidateClickElement(IReadOnlyDictionary<string, object?> args)
    {
        var hasTarget = args.TryGetValue("target_id", out var tid) && tid is string s && !string.IsNullOrWhiteSpace(s);
        if (!hasTarget)
        {
            return (false, "target_id", "non-empty string");
        }

        if (args.TryGetValue("x", out var xObj) && xObj is int x && (x < MinCoord || x > MaxCoord))
        {
            return (false, "x", "integer in [-32768, 32767]");
        }

        if (args.TryGetValue("y", out var yObj) && yObj is int y && (y < MinCoord || y > MaxCoord))
        {
            return (false, "y", "integer in [-32768, 32767]");
        }

        return (true, null, null);
    }

    private static (bool, string?, string?) ValidateHotkey(IReadOnlyDictionary<string, object?> args)
    {
        if (!args.TryGetValue("keys", out var keysObj) || keysObj is not IEnumerable<string> keys)
        {
            return (false, "keys", "non-empty string array");
        }

        var keyList = keys.ToList();
        if (keyList.Count == 0 || keyList.Any(k => !AllowedHotkeys.Contains(k)))
        {
            return (false, "keys", "canonical hotkey subset");
        }

        return (true, null, null);
    }
}
```

```csharp
namespace Jarvis.Application.Harness;

/// <summary>
/// Outer runtime saga orchestrating Tier 0/1 fast paths, Tier 2 IPC delegation,
/// HITL modal suspension, and STOP predicate enforcement.
/// </summary>
public sealed class TaskSaga
{
    private readonly LightweightPolicyGate _policyGate;
    private readonly ToolSchemaValidator _schemaValidator;
    private readonly StopPredicateEvaluator _stopEvaluator;

    public TaskSagaState State { get; private set; } = TaskSagaState.Idle;
    public int CurrentTurn { get; private set; }
    public int CumulativeTokens { get; private set; }

    /// <summary>
    /// Initializes a new <see cref="TaskSaga"/> instance with required harness guards.
    /// </summary>
    public TaskSaga(
        LightweightPolicyGate policyGate,
        ToolSchemaValidator schemaValidator,
        StopPredicateEvaluator stopEvaluator)
    {
        _policyGate = policyGate;
        _schemaValidator = schemaValidator;
        _stopEvaluator = stopEvaluator;
    }

    /// <summary>
    /// Executes synchronous Stage 2 + Stage 3 mediation for Tier 0/1/2 tool proposals.
    /// </summary>
    public (bool CanDispatch, string ObservationError) MediateAction(
        string toolName,
        IReadOnlyDictionary<string, object?> args,
        string targetContext,
        bool isSensitiveWindowActive)
    {
        var gate = _policyGate.Evaluate(toolName, targetContext, isSensitiveWindowActive);
        if (gate == GateDecision.Deny)
        {
            return (false, $"POLICY_DENIED: tool={toolName}");
        }

        if (gate == GateDecision.RequireApproval)
        {
            State = TaskSagaState.AwaitingHitl;
            return (false, "HITL_REQUIRED");
        }

        var (isValid, field, expected) = _schemaValidator.Validate(toolName, args);
        if (!isValid)
        {
            return (false, $"SCHEMA_INVALID: field={field}, expected={expected}");
        }

        return (true, string.Empty);
    }

    /// <summary>
    /// Records turn usage and evaluates the terminal STOP predicate.
    /// </summary>
    public (bool ShouldStop, FinishReason Reason) CompleteTurn(
        bool isFinal,
        bool stopWhenTriggered,
        int turnTokens)
    {
        CurrentTurn++;
        CumulativeTokens += Math.Max(0, turnTokens);

        var (shouldStop, reason) = _stopEvaluator.Evaluate(
            isFinal,
            stopWhenTriggered,
            CumulativeTokens,
            CurrentTurn);

        if (shouldStop)
        {
            State = reason == FinishReason.Stop ? TaskSagaState.Completed : TaskSagaState.Aborted;
        }
        else
        {
            State = TaskSagaState.Running;
        }

        return (shouldStop, reason);
    }

    /// <summary>
    /// Transitions the saga to <see cref="TaskSagaState.Paused"/> on human mouse/Esc intervention.
    /// </summary>
    public void PauseForUserIntervention()
    {
        if (State == TaskSagaState.Running)
        {
            State = TaskSagaState.Paused;
        }
    }
}
```

### 3.3 Concrete `Python 3.13` Classes (`jarvis_worker.application.harness`)

```python
from __future__ import annotations

import asyncio
import random
import time
from collections import deque
from dataclasses import dataclass
from enum import Enum
from typing import Awaitable, Callable, TypeVar

T = TypeVar("T")


class CircuitState(str, Enum):
    """Three-state circuit breaker lifecycle states."""

    CLOSED = "CLOSED"
    OPEN = "OPEN"
    HALF_OPEN = "HALF_OPEN"


class CircuitOpenError(RuntimeError):
    """Raised when a call is rejected fast because the circuit breaker is OPEN."""


class TokenBucketRateLimiter:
    """Async token-bucket rate limiter (C=5, r=1.0/s, W=1) governing Tier 2 LLM flow."""

    def __init__(
        self,
        capacity: float = 5.0,
        refill_rate_per_sec: float = 1.0,
        max_concurrency: int = 1,
    ) -> None:
        """Initialize the token bucket and concurrency semaphore.

        Args:
            capacity: Maximum burst token capacity C.
            refill_rate_per_sec: Sustained refill rate r in tokens/second.
            max_concurrency: Maximum concurrent in-flight inference calls W.
        """
        self._capacity = capacity
        self._refill_rate = refill_rate_per_sec
        self._tokens = capacity
        self._last_refill = time.monotonic()
        self._lock = asyncio.Lock()
        self._semaphore = asyncio.Semaphore(max_concurrency)

    async def acquire(self, weight: float = 1.0) -> asyncio.Semaphore:
        """Wait until sufficient tokens are available and return the concurrency semaphore."""
        await self._semaphore.acquire()
        try:
            while True:
                async with self._lock:
                    now = time.monotonic()
                    elapsed = max(0.0, now - self._last_refill)
                    self._tokens = min(self._capacity, self._tokens + elapsed * self._refill_rate)
                    self._last_refill = now
                    if self._tokens >= weight:
                        self._tokens -= weight
                        return self._semaphore
                    wait_seconds = (weight - self._tokens) / self._refill_rate
                await asyncio.sleep(wait_seconds)
        except BaseException:
            self._semaphore.release()
            raise


class FullJitterBackoffPolicy:
    """Full-Jitter exponential backoff policy (k=3, base=1.0s, b=2, cap=30.0s)."""

    def __init__(
        self,
        max_attempts: int = 3,
        base_seconds: float = 1.0,
        multiplier: float = 2.0,
        cap_seconds: float = 30.0,
    ) -> None:
        """Configure retry bounds and full-jitter backoff parameters."""
        self.max_attempts = max_attempts
        self.base_seconds = base_seconds
        self.multiplier = multiplier
        self.cap_seconds = cap_seconds

    def compute_delay(self, retry_index: int) -> float:
        """Compute U(0, min(cap, base * b^n)) for zero-based retry index n."""
        ceiling = min(self.cap_seconds, self.base_seconds * (self.multiplier ** retry_index))
        return random.uniform(0.0, ceiling)


class ThreeStateCircuitBreaker:
    """3-state circuit breaker (N=10 rolling window, theta=0.5, 3 HALF-OPEN probes)."""

    def __init__(
        self,
        window_size: int = 10,
        failure_threshold: float = 0.5,
        cooldown_seconds: float = 30.0,
        max_cooldown_seconds: float = 300.0,
        half_open_probes_required: int = 3,
    ) -> None:
        """Initialize rolling failure window and state transition thresholds."""
        self._window_size = window_size
        self._failure_threshold = failure_threshold
        self._base_cooldown = cooldown_seconds
        self._max_cooldown = max_cooldown_seconds
        self._half_open_probes_required = half_open_probes_required
        self._outcomes: deque[bool] = deque(maxlen=window_size)
        self._state = CircuitState.CLOSED
        self._opened_at = 0.0
        self._consecutive_trips = 0
        self._half_open_successes = 0

    @property
    def state(self) -> CircuitState:
        """Return current circuit breaker state, promoting OPEN to HALF_OPEN after cooldown."""
        if self._state == CircuitState.OPEN:
            cooldown = min(
                self._max_cooldown,
                self._base_cooldown * (2 ** max(0, self._consecutive_trips - 1)),
            )
            if (time.monotonic() - self._opened_at) >= cooldown:
                self._state = CircuitState.HALF_OPEN
                self._half_open_successes = 0
        return self._state

    def allow_request(self) -> bool:
        """Return True if a request is permitted under the current breaker state."""
        return self.state != CircuitState.OPEN

    def record_success(self) -> None:
        """Record a successful dependency call and advance HALF_OPEN recovery if applicable."""
        current = self.state
        if current == CircuitState.HALF_OPEN:
            self._half_open_successes += 1
            if self._half_open_successes >= self._half_open_probes_required:
                self._state = CircuitState.CLOSED
                self._consecutive_trips = 0
                self._outcomes.clear()
            return
        self._outcomes.append(True)

    def record_failure(self) -> None:
        """Record a failed dependency call and trip OPEN if window threshold is reached."""
        current = self.state
        if current == CircuitState.HALF_OPEN:
            self._trip_open()
            return

        self._outcomes.append(False)
        if len(self._outcomes) >= self._window_size:
            failures = sum(1 for ok in self._outcomes if not ok)
            if (failures / len(self._outcomes)) >= self._failure_threshold:
                self._trip_open()

    def _trip_open(self) -> None:
        self._state = CircuitState.OPEN
        self._opened_at = time.monotonic()
        self._consecutive_trips += 1
        self._half_open_successes = 0


@dataclass(frozen=True)
class Tier2CallResult:
    """Normalized outcome of a Tier 2 LLM call through rate limiter, CB, and retry."""

    success: bool
    payload: dict | None
    retryable: bool
    error_code: str | None = None
    attempts_used: int = 1


class Tier2ExecutionHarness:
    """Orchestrates Tier 2 LLM HTTP/inference calls with TokenBucket, CB, and Full-Jitter Retry."""

    RETRYABLE_CODES = frozenset({"429", "500", "502", "503", "504", "TIMEOUT", "CONN_RESET"})

    def __init__(
        self,
        rate_limiter: TokenBucketRateLimiter,
        circuit_breaker: ThreeStateCircuitBreaker,
        retry_policy: FullJitterBackoffPolicy,
    ) -> None:
        """Initialize the Tier 2 execution harness with resilience primitives."""
        self._rate_limiter = rate_limiter
        self._circuit_breaker = circuit_breaker
        self._retry_policy = retry_policy

    async def execute_llm_call(
        self,
        call_fn: Callable[[], Awaitable[dict]],
        classify_error: Callable[[Exception], str],
    ) -> Tier2CallResult:
        """Execute an LLM call with nested retry inside CLOSED/HALF_OPEN circuit breaker."""
        if not self._circuit_breaker.allow_request():
            return Tier2CallResult(
                success=False,
                payload=None,
                retryable=False,
                error_code="CB_OPEN_HUMAN_FALLBACK",
                attempts_used=0,
            )

        semaphore = await self._rate_limiter.acquire(weight=1.0)
        try:
            for attempt in range(self._retry_policy.max_attempts):
                try:
                    payload = await call_fn()
                    self._circuit_breaker.record_success()
                    return Tier2CallResult(
                        success=True,
                        payload=payload,
                        retryable=False,
                        attempts_used=attempt + 1,
                    )
                except Exception as exc:
                    code = classify_error(exc)
                    is_retryable = code in self.RETRYABLE_CODES
                    if not is_retryable or attempt + 1 >= self._retry_policy.max_attempts:
                        if is_retryable:
                            self._circuit_breaker.record_failure()
                        return Tier2CallResult(
                            success=False,
                            payload=None,
                            retryable=is_retryable,
                            error_code=code,
                            attempts_used=attempt + 1,
                        )
                    await asyncio.sleep(self._retry_policy.compute_delay(attempt))
        finally:
            semaphore.release()

        return Tier2CallResult(
            success=False,
            payload=None,
            retryable=False,
            error_code="EXHAUSTED",
            attempts_used=self._retry_policy.max_attempts,
        )
```

### 3.4 State Transitions, Error Handling & OpenTelemetry

#### State Transitions
- **`TaskSagaState`:** `Idle -> Running` on task start; `Running -> AwaitingHitl` on `REQUIRE_APPROVAL` (suspending global `> 25 DIP` mouse hook); `AwaitingHitl -> Running` on user approval or `Running` with injected `POLICY_DENIED` observation on `Esc`/Deny; `Running -> Paused` on `> 25 DIP` mouse movement or `Esc` kill switch; `Running -> Completed` on `isFinal(a_t)`; `Running -> Aborted` on `stopWhen(s_t)` or `t >= 15`.
- **`CircuitState`:** `CLOSED -> OPEN` when `F >= 5` over `N = 10` calls; `OPEN -> HALF_OPEN` after cooldown `tau` (`30s * 2^(trips-1)`, capped at `300s`); `HALF_OPEN -> CLOSED` after `3` consecutive probe successes; `HALF_OPEN -> OPEN` on any probe failure.

#### Error Handling & OTel Instrumentation
- **Non-Retryable (`400/401/403/404/422`, `V(args) = 0`):** Never retried and never trip the circuit breaker; immediately injected as structured `retryable: false` observations so the model can replan.
- **Retryable (`429/5xx/TIMEOUT/CONN_RESET`):** Retried up to `k = 3` attempts with Full-Jitter backoff inside `CLOSED`; if all `3` fail, recorded as a CB failure.
- **OpenTelemetry Spans & Metrics:**
  - `jarvis.harness.saga` (`.NET`): attributes `task.id`, `turn.index`, `tokens.cumulative`, `finish.reason`.
  - `jarvis.harness.gate` (`.NET`): attributes `tool.name`, `gate.decision`, `schema.valid`, `duration.ms`.
  - `jarvis.harness.tier2_call` (`Python`): attributes `cb.state`, `retry.attempts`, `error.code`, `bucket.tokens`.

### 3.5 Triad Testing Strategy (`tests/dotnet/` & `tests/python/`)

| Test Category | `.NET 11` (`Jarvis.Application.Tests`) | `Python 3.13` (`tests/python/harness/`) | CI Runner |
|---|---|---|---|
| **Positive** | `TaskSaga` completes on `done(success=true)` with `FinishReason.Stop`; `ToolSchemaValidator` accepts all 6 canonical tools including negative multi-monitor `x/y` (`-1920, -1080`) | `TokenBucketRateLimiter` admits burst `C=5` & enforces `W=1`; `ThreeStateCircuitBreaker` recovers `OPEN -> HALF_OPEN -> CLOSED` after `3` probe successes; `FullJitterBackoffPolicy` succeeds within `k=3` | `windows-latest` |
| **Negative** | `LightweightPolicyGate` returns `Deny` for unknown tools & sensitive windows (`KeePass`/`Winlogon`); `ToolSchemaValidator` rejects invalid `timeout_ms` or non-canonical hotkeys (`V(args) = 0`) | Non-retryable `400/422` fails immediately without retry or CB trip; `CB_OPEN_HUMAN_FALLBACK` returned fast when `OPEN` | `windows-latest` |
| **Edge-Case** | Precedence tie-break: `isFinal=true` at `turn=15` and `tokens=25000` returns `FinishReason.Stop` (not `Length`/`Aborted`); `stopWhen=true` beats `tokens >= 25000` | `HALF_OPEN` probe #3 failure trips back to `OPEN` with doubled cooldown (`60s`, capped `300s`); `N=10` rolling window with `4` failures stays `CLOSED`, `5th` trips `OPEN` | `windows-latest` (unit) + Self-Hosted Win11 (live IPC/hook/soak) |
