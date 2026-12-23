# Agent 04 HLD & LLD: `multi-model-router-architect`

> **Agent:** `04` (`multi-model-router-architect`)  
> **Target Environment:** Windows 11 (`net11.0-windows10.0.26100.0`), Python `3.13`, `15.4 GB` System RAM, Intel Arc iGPU  
> **Sources of Truth Applied:**  
> - [`04-multi-model-router-architect-plan.md`](../../planning/agents/04-multi-model-router-architect-plan.md)  
> - [`04-multi-model-router-architect-doubts.md`](../../planning/doubts/04-multi-model-router-architect-doubts.md)  
> - [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md) (All 10 Locked Resolutions)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Architectural Scope & Ownership Boundary
Agent 04 owns the **3-tier FrugalGPT cascade routing topology**, **10-axis DNA capability profiling**, **calibrated utility threshold solver (`τ*`)**, **per-provider sliding-window circuit breaker & Full-Jitter retry**, **Tier 2A model lifecycle (5-minute idle unload + RAM pressure eviction)**, **OpenTelemetry GenAI instrumentation**, and **opt-in shadow-mode SPRT evaluation**.

Out-of-scope concerns owned by peer agents:
- **CV / WinRT OCR / UIA / Voice (`Silero VAD + faster-whisper + Piper`):** Owned by Agents `02` & `03`.
- **Context token partitioning (`600` system tokens inside `2,000`-token ceiling) & Aho-Corasick prompt-injection redaction (`[REDACTED_UNTRUSTED_INJECTION]`):** Owned by Agents `05` & `09`.
- **Canonical tool catalog (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`) & `V(args)` / Policy Gate:** Owned by Agents `06`, `07`, `08`, `09`.
- **WPF HUD (`AllowsTransparency="True"`) & HITL Modal (`Esc` = Deny):** Owned by Agents `02` & `14`.

### 1.2 Locked Decisions Applied (Conflicts #1–#10 & Agent 04 Doubts)
1. **Tier 0 (`< 50 ms`) in `.NET 11` (`Jarvis.Application`):** Deterministic fast-path (regex, cached intent, exact UIA match) executes natively in `.NET 11` so it survives a Python worker crash and avoids IPC overhead. Protected by lightweight `.NET` Policy Gate + `V(args)`.
2. **Tier 1 (`50–300 ms`) Strictly Zero-LLM:** Tier 1 is **strictly Zero-LLM** (`IUIAutomation` + WinRT `Windows.Media.Ocr` + OpenCV template/confidence scoring). No `0.5B–1.5B` language model is loaded in Tier 1, preserving the `15.4 GB` RAM budget.
3. **Tier 2A (`openvino-genai` Primary + `Ollama` Fallback + 5-Min Idle Unload):**
   - Primary runtime: in-process **`openvino-genai` (`2026.5.0`)** targeting Intel Arc iGPU with `Qwen2.5-3B-Instruct-int4-ov` (or `Phi-3.5-mini-instruct-int4-ov`).
   - Optional local HTTP fallback: **`Ollama` (`0.40.25`)** adapter when `openvino-genai` is unavailable or bypassed by user config.
   - **Memory Lifecycle:** Auto-unload Tier 2A weights after **`5 minutes` (`300s`) of inactivity**, or immediately when free system RAM drops below **`2.0 GB`** (Agent 13 hysteresis) or shared iGPU memory exceeds **`85%`**.
4. **Tier 2B (Cloud API) Hard-Disabled by Default:** Cloud inference is **hard-disabled by default** to guarantee local-first privacy. When `CB[local] == OPEN` or iGPU memory `> 85%`, the router escalates directly to `human_fallback` unless the user has explicitly opted in and provisioned an API key in Windows Credential Manager (DPAPI-protected).
5. **Cold-Start `τ*` & Shadow SPRT Disabled by Default:**
   - Cold-start confidence threshold is locked to **`τ* = 0.70`** until `>= 50` held-out desktop action traces are collected for bisection calibration.
   - **`10%` Shadow-Mode SPRT** is **disabled by default** on `15.4 GB` laptops to prevent dual-model memory thrashing; enabled only via explicit evaluation flag.
6. **Locked Resilience & Budget Constants (Conflict #8):**
   - Task token budget: `B = 25,000` tokens/task, `T_max = 15` turns.
   - Circuit breaker: sliding window `W = 60s`, `N = 10` minimum requests (`min_requests = 10`), `failure_rate >= 0.50`, `30s` cooldown, `3` `HALF_OPEN` probes.
   - Retry backoff: Full Jitter capped at **`30.0s`** (`uniform(0, min(30.0, 0.25 * 2^k))`, `max_retries = 2`).
7. **IPC & Repo Layout (Conflicts #1, #2, #3, #10):**
   - Solution `Jarvis.sln` at root; `.NET 11` projects under `src/dotnet/Jarvis.*`; Python `3.13` under `src/python/jarvis_worker/`; Protobuf (`.proto` in `schemas/ipc/`) over Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` + `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`).
   - All routed actions emit the canonical schema (`open_app`, `click_element(target_id)`, `type_text(clear_first, submit_enter)`, `hotkey`, `wait_for_change`, `done(success: bool)`, outer `{"tool","args","confidence","reason"}`) with multi-monitor coordinates `[-32768, 32767]`.
   - CI partitioned: `windows-latest` runs unit/contract/static/replay-first gates; local/self-hosted Windows 11 hardware runs Intel Arc iGPU / `4–8h` soak tests.

---

## 2. High-Level Design (HLD)

### 2.1 3-Tier FrugalGPT Routing Hierarchy
Requests enter `.NET 11` (`Jarvis.Application`), pass through Tier 0 deterministic matching, then (if unresolved) cross the Protobuf Named Pipe (`\\.\pipe\WindowsJarvis.Control.v1`) to `jarvis_worker` for Tier 1 Zero-LLM perception scoring, and finally escalate to Tier 2A (`openvino-genai` / `Ollama`) or `human_fallback` (with Tier 2B Cloud gated behind explicit opt-in).

```mermaid
flowchart TD
    Q["User Intent / Step Observation<br/>(Jarvis.Host.Windows -> Jarvis.Application)"] --> T0{"Tier 0: .NET Deterministic Fast-Path<br/>(Regex, Cached Intent, Exact UIA)<br/>SLA: < 50 ms"}
    T0 -->|"g_0(q) >= 0.95 & V(args) OK"| A0["Execute Tier 0 Action<br/>(c_0 = $0, Zero IPC)"]
    T0 -->|"g_0(q) < 0.95"| IPC["Protobuf Named Pipe<br/>\\\\.\\pipe\\WindowsJarvis.Control.v1"]

    IPC --> T1{"Tier 1: Python Zero-LLM Scorer<br/>(UIA + WinRT OCR + OpenCV)<br/>SLA: 50 - 300 ms"}
    T1 -->|"g_1(q) >= tau* (0.70 cold-start)"| A1["Return Tier 1 Action<br/>(Canonical Tool JSON)"]
    T1 -->|"g_1(q) < tau*"| MEM{"RAM >= 2.0 GB Free &<br/>iGPU <= 85% & CB[2A] != OPEN?"}

    MEM -->|"Yes"| T2A["Tier 2A: Local 3B-7B INT4<br/>Primary: openvino-genai (Intel Arc)<br/>Fallback: Ollama HTTP<br/>5-min Idle Unload"]
    T2A -->|"conf_cal >= tau_2* & Schema Valid"| A2A["Return Tier 2A Action"]
    T2A -->|"CB Trips / Timeout / Low Conf"| OPT

    MEM -->|"No (OPEN / Memory Pressure)"| OPT{"Tier 2B Cloud<br/>Explicitly Opted-In &<br/>DPAPI Key Present?"}
    OPT -->|"No (Default)"| HF["human_fallback<br/>(WPF HITL Modal / Clarify)"]
    OPT -->|"Yes & CB[2B] != OPEN"| T2B["Tier 2B: Cloud API<br/>(Full Jitter <= 30s)"]
    T2B -->|"Success"| A2B["Return Tier 2B Action"]
    T2B -->|"Failure"| HF
```

### 2.2 Escalation Contracts & Mathematical Foundations

#### A. Cascade Expected Cost & Break-Even
For `N = 3` tiers with unit cost `c_i` and conditional acceptance probability `q_i(q) = P(g(q, a_i) >= τ_i | prior tiers failed)`:
$$E[\text{cost}(q)] = c_0 + \sum_{i=1}^{N-1} c_i \prod_{j=0}^{i-1} (1 - q_j(q))$$
Escalating from Tier 1 (`c_1 ≈ 0.02` normalized compute) to Tier 2A (`c_2 = 1.0`) is cost-effective whenever `c_1 / c_2 < q_1(q)` (`q_1 > 2%`).

#### B. 10-Axis DNA Capability Profiling & Eligibility Gates
Every Tier 2 model `m` carries a `CapabilityProfile` normalized via SOTA-relative scaling (`v_i(m) = r_i(m) / max_k r_i(k) ∈ [0, 1]`):
- **Axes:** `C1` Reasoning, `C2` Coding, `C3` Extraction (`IFEval`), `C4` Summarization, `C5` Creative, `C6` Function Calling (`BFCL`), `C7` Long-Context (`NIAH`), `C8` Multilingual, `C9` Multimodal, `C10` Safety (`STRONG-REJECT` F1).
- **Per-Axis Confidence:** `confidence_i = min(1.0, sqrt(n_items / 200)) * protocol_compliance_factor` (`1.0` standard, `0.75` modified, `0.50` self-reported).
- **Hard Eligibility Floor (Tier 2A/2B):**
  - `C3 >= 0.65` (strict JSON / canonical tool schema compliance)
  - `C6 >= 0.65` (tool-calling AST accuracy)
  - `TTFT <= 800 ms` (Intel Arc iGPU prefill SLA)
  - `p99_latency <= 3.0 s`
  - `request_tokens <= effective_context_ceiling(m)` (within `2,000`-token `ContextBundle`)
- **Desktop Action Task Vector (`R_desktop`):**
  `[C1=0.50, C2=0.20, C3=0.85, C4=0.10, C5=0.00, C6=0.90, C7=0.20, C8=0.10, C9=0.30, C10=0.40]`
- **Composite Selection Score:**
  `compat(m, t) = (R_t · DNA_m) / (||R_t||_2 * ||DNA_m||_2)` (must satisfy `compat(m, t) >= 0.60`).
  `S(m, t) = 0.50 * compat(m, t) + 0.20 * S_cost(m) + 0.30 * S_lat(m)`.
- **Drift & Divergence:** EWMA per axis (`EWMA_i(t) = 0.3 * v_i(t) + 0.7 * EWMA_i(t-1)`), alerting if `|v_i(t) - EWMA_i(t-1)| > 2.5 * σ_i`; `JSD(P || Q) ∈ [0, ln 2]` gate before model weight swaps.

#### C. Calibrated Utility Threshold `τ*`
- **Cold-Start Rule:** `τ* = 0.70` when `< 50` held-out desktop action traces are available.
- **Post-Warmup Calibration:** Temperature scaling `c_cal = σ(logit(c_raw) / T_calib)` minimizing ECE, followed by bisection on `[0.50, 0.98]` (tolerance `1e-4`) solving `h(τ*) = (C_loss + C_esc) / (R + C_loss)`.

### 2.3 Non-Functional Requirements (NFRs) & SLOs

| Metric / Component | Target SLO | Enforcement Mechanism |
|:---|:---|:---|
| **Tier 0 Latency (`.NET 11`)** | `< 50 ms` (p99) | In-process regex/UIA lookup, zero IPC |
| **Tier 1 Latency (Zero-LLM)** | `50 – 300 ms` (p95) | UIA + WinRT OCR + OpenCV confidence |
| **Tier 2A TTFT (`openvino-genai`)** | `<= 800 ms` | Intel Arc iGPU `INT4` prefill |
| **Tier 2A Total Latency** | `<= 3.0 s` (p99) | `2,000`-token `ContextBundle` cap |
| **Tier 2A Idle Unload** | `300 s` (`5 min`) | Background timer + `< 2.0 GB` RAM trigger |
| **Circuit Breaker Window** | `60 s`, `N >= 10`, `>= 50%` fail | `30 s` OPEN cooldown, `3` HALF-OPEN probes |
| **Retry Backoff** | Full Jitter, cap `30.0 s` | `max_retries = 2` on transient `429/503/504/timeout` |
| **Task Token Budget** | `B = 25,000` tokens, `T_max = 15` | Hard stop + `human_fallback` on exhaustion |
| **Privacy Guarantee** | `0` unintended cloud calls | Tier 2B hard-disabled unless DPAPI opt-in |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Repository & Module Paths (Conflict #1)

```text
src/
├── dotnet/
│   └── Jarvis.Application/
│       └── Routing/
│           ├── ITier0Router.cs
│           ├── Tier0FastPathRouter.cs
│           └── Tier0RouteResult.cs
└── python/
    └── jarvis_worker/
        ├── domain/
        │   └── routing/
        │       ├── models.py
        │       └── protocols.py
        ├── application/
        │   └── routing/
        │       ├── capability_registry.py
        │       ├── threshold_solver.py
        │       ├── circuit_breaker.py
        │       ├── retry_policy.py
        │       ├── cascade_router.py
        │       └── sprt_shadow.py
        └── adapters/
            └── llm/
                ├── openvino_adapter.py
                ├── ollama_adapter.py
                └── cloud_adapter.py
tests/
├── dotnet/
│   └── Jarvis.Application.Tests/
│       └── Routing/
│           └── Tier0FastPathRouterTests.cs
└── python/
    └── routing/
        ├── test_capability_registry.py
        ├── test_cascade_router.py
        ├── test_circuit_breaker.py
        └── test_threshold_solver.py
```

### 3.2 `.NET 11` Tier 0 Deterministic Router (`src/dotnet/Jarvis.Application/Routing/`)

```csharp
namespace Jarvis.Application.Routing;

/// <summary>
/// Represents the deterministic Tier 0 routing outcome evaluated in .NET 11.
/// </summary>
/// <param name="Matched">True when Tier 0 resolved the request with confidence >= 0.95.</param>
/// <param name="Confidence">Deterministic match confidence in [0.0, 1.0].</param>
/// <param name="ToolName">Canonical tool name from system-prompt-v1 (e.g., open_app, hotkey).</param>
/// <param name="ArgumentsJson">Serialized canonical tool arguments validated by V(args).</param>
/// <param name="Reason">Short deterministic rationale for audit logging.</param>
public sealed record Tier0RouteResult(
    bool Matched,
    double Confidence,
    string? ToolName,
    string? ArgumentsJson,
    string Reason);

/// <summary>
/// Evaluates user intents against deterministic regex, cached intent, and exact UIA rules in under 50 ms.
/// </summary>
public interface ITier0Router
{
    /// <summary>
    /// Attempts to resolve an intent deterministically without crossing IPC to Python.
    /// </summary>
    /// <param name="normalizedIntent">Normalized user command text.</param>
    /// <param name="activeWindowTitle">Foreground window title for context-aware exact matching.</param>
    /// <param name="cancellationToken">Cancellation token enforcing the 50 ms Tier 0 budget.</param>
    /// <returns>A <see cref="Tier0RouteResult"/> indicating whether Tier 0 handled the request.</returns>
    ValueTask<Tier0RouteResult> TryRouteAsync(
        string normalizedIntent,
        string activeWindowTitle,
        CancellationToken cancellationToken);
}
```

### 3.3 Python `3.13` Domain Models (`src/python/jarvis_worker/domain/routing/models.py`)

```python
from enum import Enum
from typing import Literal
from pydantic import BaseModel, Field


class CBState(str, Enum):
    """Circuit breaker finite-state machine states."""

    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class RuntimeBackend(str, Enum):
    """Supported inference and zero-LLM execution backends."""

    TIER1_ZERO_LLM = "tier1_zero_llm"
    OPENVINO_GENAI = "openvino_genai"
    OLLAMA_HTTP = "ollama_http"
    CLOUD_OPT_IN = "cloud_opt_in"
    HUMAN_FALLBACK = "human_fallback"


class CapabilityProfile(BaseModel):
    """10-axis DNA capability profile and SLA telemetry for a candidate model."""

    model_id: str
    version: str
    backend: RuntimeBackend
    dna: list[float] = Field(..., min_length=10, max_length=10)
    confidence: list[float] = Field(..., min_length=10, max_length=10)
    ttft_ms_p50: float = Field(..., ge=0.0)
    latency_ms_p99: float = Field(..., ge=0.0)
    effective_context_ceiling: int = Field(..., ge=512)
    relative_cost: float = Field(..., ge=0.0)


class RouteDecision(BaseModel):
    """Immutable routing decision emitted by FrugalCascadeRouter."""

    selected_tier: Literal[
        "tier1_zero_llm",
        "tier2_local_openvino",
        "tier2_local_ollama",
        "tier2_cloud",
        "human_fallback",
    ]
    model_id: str
    compat_score: float = Field(..., ge=0.0, le=1.0)
    calibrated_confidence: float = Field(..., ge=0.0, le=1.0)
    tau_threshold: float = Field(..., ge=0.5, le=0.98)
    circuit_state: CBState
    reason: str
```

### 3.4 Core Routing Algorithms (`src/python/jarvis_worker/application/routing/`)

#### A. DNA Capability Registry & Eligibility Gate (`capability_registry.py`)

```python
import math
from jarvis_worker.domain.routing.models import CapabilityProfile

DESKTOP_TASK_VECTOR: tuple[float, ...] = (
    0.50,
    0.20,
    0.85,
    0.10,
    0.00,
    0.90,
    0.20,
    0.10,
    0.30,
    0.40,
)


class CapabilityRegistry:
    """Validates hard eligibility floors and ranks models via DNA cosine compatibility."""

    MIN_C3_EXTRACTION = 0.65
    MIN_C6_FUNCTION_CALLING = 0.65
    MAX_TTFT_MS = 800.0
    MAX_P99_MS = 3000.0
    MIN_COMPAT = 0.60

    def __init__(self, profiles: list[CapabilityProfile]) -> None:
        """Initialize the registry with candidate model profiles."""
        self._profiles = {p.model_id: p for p in profiles}

    def is_eligible(self, profile: CapabilityProfile, request_tokens: int) -> bool:
        """Check whether a model satisfies Windows Jarvis hard capability and latency floors."""
        return (
            profile.dna[2] >= self.MIN_C3_EXTRACTION
            and profile.dna[5] >= self.MIN_C6_FUNCTION_CALLING
            and profile.ttft_ms_p50 <= self.MAX_TTFT_MS
            and profile.latency_ms_p99 <= self.MAX_P99_MS
            and request_tokens <= profile.effective_context_ceiling
        )

    def cosine_compatibility(
        self,
        profile: CapabilityProfile,
        task_vector: tuple[float, ...] = DESKTOP_TASK_VECTOR,
    ) -> float:
        """Compute cosine similarity between a model DNA vector and task requirement vector."""
        dot = sum(a * b for a, b in zip(task_vector, profile.dna, strict=True))
        norm_t = math.sqrt(sum(a * a for a in task_vector))
        norm_m = math.sqrt(sum(b * b for b in profile.dna))
        if norm_t == 0.0 or norm_m == 0.0:
            return 0.0
        return max(0.0, min(1.0, dot / (norm_t * norm_m)))

    def select_best(
        self,
        candidates: list[CapabilityProfile],
        request_tokens: int,
    ) -> tuple[CapabilityProfile, float] | None:
        """Return the highest-scoring eligible model and its compatibility score."""
        best_pair: tuple[CapabilityProfile, float] | None = None
        best_composite = -1.0
        for profile in candidates:
            if not self.is_eligible(profile, request_tokens):
                continue
            compat = self.cosine_compatibility(profile)
            if compat < self.MIN_COMPAT:
                continue
            s_cost = max(0.0, 1.0 - min(1.0, profile.relative_cost))
            s_lat = max(0.0, 1.0 - min(1.0, profile.latency_ms_p99 / self.MAX_P99_MS))
            composite = 0.50 * compat + 0.20 * s_cost + 0.30 * s_lat
            if composite > best_composite:
                best_composite = composite
                best_pair = (profile, compat)
        return best_pair
```

#### B. Calibrated Threshold Solver (`threshold_solver.py`)

```python
import math
from typing import Callable


class CalibratedThresholdSolver:
    """Computes temperature-scaled confidence and optimal utility threshold tau*."""

    COLD_START_TAU = 0.70
    MIN_CALIBRATION_TRACES = 50

    def calibrate_confidence(self, raw_confidence: float, temperature: float) -> float:
        """Apply temperature scaling to a raw probability in (0, 1)."""
        clamped = min(max(raw_confidence, 1e-6), 1.0 - 1e-6)
        logit = math.log(clamped / (1.0 - clamped))
        scaled = logit / max(temperature, 1e-3)
        return 1.0 / (1.0 + math.exp(-scaled))

    def solve_tau(
        self,
        trace_count: int,
        success_curve: Callable[[float], float] | None,
        c_loss: float,
        c_esc: float,
        reward: float,
    ) -> float:
        """Solve for optimal tau* via bisection, or return 0.70 during cold-start."""
        if trace_count < self.MIN_CALIBRATION_TRACES or success_curve is None:
            return self.COLD_START_TAU

        target = (c_loss + c_esc) / (reward + c_loss)
        low, high = 0.50, 0.98
        for _ in range(32):
            mid = 0.5 * (low + high)
            if success_curve(mid) < target:
                low = mid
            else:
                high = mid
            if (high - low) <= 1e-4:
                break
        return round(0.5 * (low + high), 4)
```

#### C. Sliding-Window Circuit Breaker & Full-Jitter Retry (`circuit_breaker.py`, `retry_policy.py`)

```python
import random
import time
from collections import deque
from jarvis_worker.domain.routing.models import CBState


class SlidingWindowCircuitBreaker:
    """Time-windowed circuit breaker (W=60s, N=10, 50% fail, 30s cooldown, 3 probes)."""

    def __init__(
        self,
        window_seconds: float = 60.0,
        min_requests: int = 10,
        failure_threshold: float = 0.50,
        cooldown_seconds: float = 30.0,
        probe_limit: int = 3,
    ) -> None:
        """Initialize circuit breaker parameters aligned with Conflict #8."""
        self._window_seconds = window_seconds
        self._min_requests = min_requests
        self._failure_threshold = failure_threshold
        self._cooldown_seconds = cooldown_seconds
        self._probe_limit = probe_limit
        self._state = CBState.CLOSED
        self._opened_at = 0.0
        self._half_open_successes = 0
        self._events: deque[tuple[float, bool]] = deque()

    @property
    def state(self) -> CBState:
        """Return current circuit state, transitioning OPEN -> HALF_OPEN after cooldown."""
        if (
            self._state == CBState.OPEN
            and (time.monotonic() - self._opened_at) >= self._cooldown_seconds
        ):
            self._state = CBState.HALF_OPEN
            self._half_open_successes = 0
        return self._state

    def allow_request(self) -> bool:
        """Return True if the provider is eligible to receive a request."""
        return self.state != CBState.OPEN

    def record_outcome(self, success: bool) -> CBState:
        """Record a call outcome and update the circuit breaker state machine."""
        now = time.monotonic()
        current = self.state
        if current == CBState.HALF_OPEN:
            if success:
                self._half_open_successes += 1
                if self._half_open_successes >= self._probe_limit:
                    self._state = CBState.CLOSED
                    self._events.clear()
            else:
                self._trip_open(now)
            return self._state

        self._events.append((now, success))
        self._evict_expired(now)
        if len(self._events) >= self._min_requests:
            failures = sum(1 for _, ok in self._events if not ok)
            if (failures / len(self._events)) >= self._failure_threshold:
                self._trip_open(now)
        return self._state

    def _evict_expired(self, now: float) -> None:
        """Drop outcomes older than the sliding window."""
        cutoff = now - self._window_seconds
        while self._events and self._events[0][0] < cutoff:
            self._events.popleft()

    def _trip_open(self, now: float) -> None:
        """Transition circuit to OPEN and reset probe counters."""
        self._state = CBState.OPEN
        self._opened_at = now
        self._half_open_successes = 0


def compute_full_jitter_delay(
    attempt: int,
    base_seconds: float = 0.25,
    cap_seconds: float = 30.0,
) -> float:
    """Compute Full Jitter backoff capped at 30.0s per Conflict #8."""
    upper = min(cap_seconds, base_seconds * (2**attempt))
    return random.uniform(0.0, upper)
```

#### D. Tier 2A Idle-Unload & Cascade Router (`cascade_router.py`)

```python
import time
from jarvis_worker.application.routing.capability_registry import CapabilityRegistry
from jarvis_worker.application.routing.circuit_breaker import SlidingWindowCircuitBreaker
from jarvis_worker.domain.routing.models import CBState, CapabilityProfile, RouteDecision


class FrugalCascadeRouter:
    """Routes Python-side requests across Tier 1 (Zero-LLM), Tier 2A (Local), and Tier 2B/Human."""

    IDLE_UNLOAD_SECONDS = 300.0
    MIN_FREE_RAM_GB = 2.0
    MAX_IGPU_UTIL_PCT = 85.0

    def __init__(
        self,
        registry: CapabilityRegistry,
        local_cb: SlidingWindowCircuitBreaker,
        cloud_cb: SlidingWindowCircuitBreaker,
        cloud_opted_in: bool = False,
        shadow_sprt_enabled: bool = False,
    ) -> None:
        """Initialize the cascade router with privacy-first defaults."""
        self._registry = registry
        self._local_cb = local_cb
        self._cloud_cb = cloud_cb
        self._cloud_opted_in = cloud_opted_in
        self._shadow_sprt_enabled = shadow_sprt_enabled
        self._last_tier2a_used = 0.0
        self._tier2a_loaded = False

    def should_unload_tier2a(self, free_ram_gb: float) -> bool:
        """Return True when Tier 2A weights must be unloaded due to idle timeout or RAM pressure."""
        if not self._tier2a_loaded:
            return False
        if free_ram_gb < self.MIN_FREE_RAM_GB:
            return True
        return (time.monotonic() - self._last_tier2a_used) >= self.IDLE_UNLOAD_SECONDS

    def mark_tier2a_unloaded(self) -> None:
        """Record that Tier 2A model weights have been released from memory."""
        self._tier2a_loaded = False

    def route(
        self,
        tier1_confidence: float,
        tau_star: float,
        request_tokens: int,
        free_ram_gb: float,
        igpu_mem_pct: float,
        local_candidates: list[CapabilityProfile],
        cloud_candidates: list[CapabilityProfile],
    ) -> RouteDecision:
        """Select the lowest-cost eligible tier satisfying confidence and resource gates."""
        if tier1_confidence >= tau_star:
            return RouteDecision(
                selected_tier="tier1_zero_llm",
                model_id="zero_llm_uia_ocr_cv",
                compat_score=1.0,
                calibrated_confidence=tier1_confidence,
                tau_threshold=tau_star,
                circuit_state=CBState.CLOSED,
                reason="Tier 1 Zero-LLM confidence met tau*.",
            )

        local_memory_ok = (
            free_ram_gb >= self.MIN_FREE_RAM_GB and igpu_mem_pct <= self.MAX_IGPU_UTIL_PCT
        )
        if local_memory_ok and self._local_cb.allow_request():
            selected = self._registry.select_best(local_candidates, request_tokens)
            if selected is not None:
                profile, compat = selected
                self._tier2a_loaded = True
                self._last_tier2a_used = time.monotonic()
                tier_name = (
                    "tier2_local_openvino"
                    if profile.backend.value == "openvino_genai"
                    else "tier2_local_ollama"
                )
                return RouteDecision(
                    selected_tier=tier_name,
                    model_id=profile.model_id,
                    compat_score=compat,
                    calibrated_confidence=tier1_confidence,
                    tau_threshold=tau_star,
                    circuit_state=self._local_cb.state,
                    reason="Escalated to Tier 2A local inference.",
                )

        if self._cloud_opted_in and self._cloud_cb.allow_request():
            selected_cloud = self._registry.select_best(cloud_candidates, request_tokens)
            if selected_cloud is not None:
                profile, compat = selected_cloud
                return RouteDecision(
                    selected_tier="tier2_cloud",
                    model_id=profile.model_id,
                    compat_score=compat,
                    calibrated_confidence=tier1_confidence,
                    tau_threshold=tau_star,
                    circuit_state=self._cloud_cb.state,
                    reason="Local unavailable; routed to opt-in Tier 2B Cloud.",
                )

        return RouteDecision(
            selected_tier="human_fallback",
            model_id="none",
            compat_score=0.0,
            calibrated_confidence=tier1_confidence,
            tau_threshold=tau_star,
            circuit_state=self._local_cb.state,
            reason="Local gated/unavailable and Tier 2B Cloud hard-disabled.",
        )
```

### 3.5 Error Handling & OpenTelemetry (OTel) Instrumentation

- **Error Classification:**
  - *Transient (Retry with Full Jitter `<= 30s`, `max_retries=2`, then record CB failure):* `429`, `503`, `504`, socket/pipe timeout, `500` (single retry).
  - *Non-Transient (Fail fast, no retry):* `400`, `401`, `403`, `404`, `422`, schema validation error after repair, DPAPI key missing.
- **OTel Span Attributes (Emitted on every `RouteDecision` & LLM invocation):**
  - `gen_ai.system`: `"openvino_genai"` | `"ollama"` | `"cloud_opt_in"` | `"zero_llm"`
  - `gen_ai.request.model`: `RouteDecision.model_id`
  - `gen_ai.usage.input_tokens` / `gen_ai.usage.output_tokens`
  - `jarvis.router.tier`: `RouteDecision.selected_tier`
  - `jarvis.router.tau_star`: `float`
  - `jarvis.router.compat_score`: `float`
  - `jarvis.router.circuit_state`: `"closed"` | `"open"` | `"half_open"`
  - `llm.ttft_ms`: `float`

### 3.6 Triad Test Strategy (Positive, Negative, Edge-Case)

| Category | Test Target | Assertions |
|:---|:---|:---|
| **Positive** | `Tier0FastPathRouterTests.cs` | Deterministic intent resolves in `< 50 ms` with `Confidence >= 0.95` and valid canonical tool JSON. |
| **Positive** | `test_cascade_router.py` | `tier1_confidence >= 0.70` returns `tier1_zero_llm`; `tier1_confidence < 0.70` selects `tier2_local_openvino` when `C3 >= 0.65, C6 >= 0.65`. |
| **Positive** | `test_circuit_breaker.py` | `CLOSED -> OPEN` at `5/10` failures in `60s`; `OPEN -> HALF_OPEN` after `30s`; `3/3` probe successes restore `CLOSED`. |
| **Negative** | `test_cascade_router.py` | `CB[local] == OPEN` with `cloud_opted_in=False` routes strictly to `human_fallback` (zero cloud calls). |
| **Negative** | `test_capability_registry.py` | Models with `C3 < 0.65`, `C6 < 0.65`, `TTFT > 800 ms`, or `request_tokens > ceiling` are rejected. |
| **Edge-Case** | `test_cascade_router.py` | `free_ram_gb < 2.0` or `igpu_mem_pct > 85%` triggers `should_unload_tier2a == True` and blocks Tier 2A; `300s` idle triggers unload. |
| **Edge-Case** | `test_threshold_solver.py` | `trace_count < 50` returns cold-start `τ* = 0.70`; `min_requests < 10` keeps CB `CLOSED`. |
