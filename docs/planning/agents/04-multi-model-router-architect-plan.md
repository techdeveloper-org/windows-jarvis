# Windows Jarvis — Multi-Model Router Architect Plan (`04-multi-model-router-architect-plan.md`)

**Agent:** `multi-model-router-architect`
**Skills Read & Cited:**
- `agents/multi-model-router-architect/agent.md`
- `skills/multi-model-routing-core/SKILL.md`
- `skills/model-capability-profiling-core/SKILL.md`
- `skills/api-orchestration-stack-core/SKILL.md`

**Target Environment:** Windows 11, Python 3.13, 15.4 GB RAM, Intel Arc iGPU (local OpenVINO `INT4` 3B–7B models + optional cloud API fallback).
**Scope Boundary:** 3-tier FrugalGPT cascade topology, 10-axis DNA capability profiling, calibrated utility threshold `τ*`, per-provider circuit breaker + retry/backoff, OTel observability, and shadow-mode SPRT rollout. (CV/voice/guardrail implementation and context-token partitioning are out of scope and owned by `03` and `05`.)

---

## 1. 3-Tier FrugalGPT Cascade Architecture

```
Query q (+ DNA task vector R_t, context_len)
   │
   ▼
[Tier 0: Deterministic / Fast-Path] (regex, cached intent, exact UIA match)
   │  g_0(q) >= 0.95  ──▶ Return Tier 0 Action (c_0 ≈ $0, <10ms)
   │  g_0(q) <  0.95
   ▼
[Tier 1: Lightweight Local Router / Small Model] (e.g., 0.5B–1.5B INT4 or classifier)
   │  compat(Tier1, t) >= 0.75 AND conf_cal >= τ*  ──▶ Return Tier 1 Action (~150ms)
   │  compat < 0.75 OR conf_cal < τ*
   ▼
[Tier 2A: Local 3B–7B INT4/OpenVINO on Intel Arc iGPU] (C3 >= 0.65, C6 >= 0.65)
   │  conf_cal >= τ_2* AND CB[local] != OPEN ──▶ Return Tier 2A Action (TTFT <= 800ms, p99 <= 3.0s)
   │  conf_cal < τ_2* OR CB[local] == OPEN (or user opted-in cloud)
   ▼
[Tier 2B: Optional Cloud API] (e.g., Claude Sonnet / GPT-4o-mini) ─▶ [Human Fallback]
```

### 1.1 Cascade Expected Cost & Break-Even (`multi-model-routing-core` M3)
For `N = 3` tiers with per-tier unit costs `c_i` and acceptance probability `q_i(q) = P(g(q, a_i) >= τ_i | prior tiers failed)`:
```
E[cost(q)] = c_0 + Σ_{i=1}^{N-1} c_i * Π_{j=0}^{i-1} (1 - q_j(q))
```
- **Break-Even Condition:** Escalating from Tier 1 to Tier 2 is cost-effective iff `c_1 / c_2 < q_1(q)`. With `c_0 ≈ 0`, `c_1 = 0.05` (normalized), `c_2 = 1.0`, Tier 1 saves cost whenever `q_1 > 5%`.

---

## 2. Model Capability Profiling (DNA Framework)

### 2.1 10-Axis DNA Vector & Confidence (`model-capability-profiling-core` §1–§3, M1)
Each candidate model `m` carries a `CapabilityProfile` normalized via **SOTA-relative normalization** (`v_i(m) = r_i(m) / max_k r_i(k) ∈ [0, 1]`):
- Axes: `C1` Reasoning, `C2` Coding, `C3` Extraction (IFEval), `C4` Summarization, `C5` Creative, `C6` Function Calling (BFCL), `C7` Long-Context (NIAH), `C8` Multilingual, `C9` Multimodal, `C10` Safety (STRONG-REJECT F1).
- Per-axis confidence: `confidence_i = min(1.0, sqrt(n_items / 200)) * protocol_compliance_factor` (`1.0` standard, `0.75` modified, `0.5` self-reported).

### 2.2 Windows Jarvis Eligibility Gates & Task Vectors
- **Hard Eligibility Floor (Tier 2 Local 3B–7B INT4/OpenVINO & Cloud):**
  - `C3 (Extraction / JSON compliance) >= 0.65`
  - `C6 (Function / Tool Calling AST accuracy) >= 0.65`
  - `TTFT <= 800 ms` (Intel Arc iGPU prefill SLA)
  - `p99_latency <= 3.0 s`
  - Context length check: `request_tokens <= effective_context_ceiling(m)`
- **Task Requirement Vector `R_t` (Desktop Action Planning):**
  `R_desktop = [C1=0.50, C2=0.20, C3=0.85, C4=0.10, C5=0.00, C6=0.90, C7=0.20, C8=0.10, C9=0.30, C10=0.40]`
- **Cosine Compatibility & Composite Score (`model-capability-profiling-core` M3, M5):**
  `compat(m, t) = (R_t · DNA_m) / (||R_t||_2 * ||DNA_m||_2) ∈ [0, 1]`
  `S(m, t) = α * compat(m, t) + β * S_cost(m) + γ * S_lat(m)`
  Local-first weights: `α = 0.50, β = 0.20, γ = 0.30`, subject to `compat(Tier1, t) >= 0.75` and `compat(m, t) >= 0.60`.
- **Drift & Divergence Monitoring:**
  - Track EWMA per axis: `EWMA_i(t) = 0.3 * v_i(t) + 0.7 * EWMA_i(t-1)`; alert if `|v_i(t) - EWMA_i(t-1)| > 2.5 * σ_i`.
  - Compute `JSD(P || Q) ∈ [0, log 2]` between model versions before swapping weights.

---

## 3. Calibrated Utility Threshold `τ*` (`multi-model-routing-core` §5, M4)

- **Confidence Calibration:** `c_cal = σ(logit(c_raw) / T_calib)` where `T_calib = argmin_T ECE(T)` on held-out desktop action traces.
- **Utility Function & Optimal Root `τ*` (via Bisection):**
  `h(τ*) = P(quality_high | c_cal = τ*) = (C_loss + C_esc) / (R + C_loss)`
  Solve for `τ*` on `[0.50, 0.98]` via bisection over isotonic/logistic fit of `h(τ)` (tolerance `1e-4`).

---

## 4. Per-Provider Circuit Breaker, Retry & OTel (`api-orchestration-stack-core` §2–§3, §6)

- **State Machine (`CLOSED` <-> `OPEN` <-> `HALF_OPEN`):**
  - **Window:** Time-based sliding window `W = 60s`, `min_requests = 10`.
  - **Trip Threshold:** `CLOSED -> OPEN` when `failure_rate >= 0.50` (`50%`) AND `request_count >= 10`.
  - **Cooldown:** Stay `OPEN` for `wait_duration = 30s` (fast-fail `503` / immediate failover to next tier).
  - **Recovery Probe:** `OPEN -> HALF_OPEN` after `30s`; allow `limited_probe_calls = 3`. If `3/3` succeed -> `CLOSED`; any probe failure -> `OPEN`.
- **Retry with Full Jitter:**
  - Retry only transient errors (`429`, `503`, `504`, timeout; `500` once). Never retry `400/401/403/404/422`.
  - `sleep_full(k) = uniform(0, min(cap=8.0s, base=0.25s * 2^k))`, `max_retries = 2`.

---

## 5. Shadow-Mode SPRT Rollout (`api-orchestration-stack-core` §8, M3)

- **Traffic Split:** `10%` of eligible requests mirrored asynchronously to shadow candidate `M_B` (zero added user latency).
- **Wald SPRT Parameters:** `α = 0.05`, `β = 0.10`, `δ = 0.02`, `σ = 0.10`.
  - Upper boundary: `A = (1 - β) / α = 18.0` (`ln A = 2.8904`).
  - Lower boundary: `B = β / (1 - α) = 0.1053` (`ln B = -2.2513`).

---

## 6. Pydantic/Python Interfaces

```python
from enum import Enum
from typing import Literal
from pydantic import BaseModel, Field

class CBState(str, Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"

class CapabilityProfile(BaseModel):
    model_id: str
    version: str
    dna: list[float] = Field(..., min_length=10, max_length=10)
    confidence: list[float] = Field(..., min_length=10, max_length=10)
    ttft_ms_p50: float
    latency_ms_p99: float
    effective_context_ceiling: int

class RouteDecision(BaseModel):
    selected_tier: Literal["tier0_deterministic", "tier1_small", "tier2_local", "tier2_cloud", "human_fallback"]
    model_id: str
    compat_score: float
    calibrated_confidence: float
    tau_threshold: float
    circuit_state: CBState
```

---

## 7. Edge Cases & Implementation Checklist

- **Edge Cases:**
  - Low-RAM contention on 15.4 GB host: if Intel Arc iGPU shared memory > 85%, trip local Tier 2 soft-limit and route to optional Cloud API (if authorized) or Tier 1.
  - Cold-start `min_requests < 10` in 60s window: circuit breaker stays `CLOSED` to prevent premature lockout.
  - Cloud API disabled (offline / privacy mode): `Tier 2B` marked `DISABLED`; `Tier 2A` failure escalates directly to `human_fallback`.
- **Checklist:**
  - [ ] Implement `CapabilityProfile` registry with `C3 >= 0.65`, `C6 >= 0.65`, `TTFT <= 800ms`, `p99 <= 3.0s` gates.
  - [ ] Implement 3-tier `FrugalCascadeRouter` (`g(q) >= 0.95` Tier 0, `compat >= 0.75` Tier 1, Tier 2 local/cloud).
  - [ ] Implement `CalibratedThresholdSolver` (temperature scaling + bisection for `τ*`).
  - [ ] Implement `SlidingWindowCircuitBreaker` (`50%` / `60s`, `min_requests=10`, `30s` cooldown, `3` probes) + Full Jitter retry.
  - [ ] Implement `ShadowSPRTRunner` (`10%` async split, `α=0.05, β=0.10`, `A=18.0, B=0.1053`).
  - [ ] Emit OTel GenAI spans (`gen_ai.system`, `gen_ai.usage.*`, `llm.ttft`, `circuit_breaker_state`).
