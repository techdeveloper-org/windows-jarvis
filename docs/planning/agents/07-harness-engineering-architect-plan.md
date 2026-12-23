# Implementation Plan: Windows Jarvis Execution Harness Control Loop
- **Agent:** `harness-engineering-architect`
- **Skills Read & Cited:** `agents/harness-engineering-architect/agent.md`, `skills/agent-loop-lifecycle-core/SKILL.md`, `skills/tool-call-mediation-core/SKILL.md`, `skills/stop-condition-budget-control-core/SKILL.md`, `skills/retry-backoff-circuit-breaker-core/SKILL.md`
- **Domain Scope:** Domain 50 runtime control loop (model-vs-harness split, 5-stage tool mediation, disjunctive stop predicate, budget vs rate-limit governance, quadratic replay compaction, retry/backoff, and circuit breaker). Formal derivations are delegated to `harness-mathematics-expert` and consumed as cited results below.

---

## 1. Model-vs-Harness Control Split (`agent-loop-lifecycle-core` §2, M1, M6)

| Concern | Owner | Mechanism |
|---|---|---|
| **WHAT** action to take (`a_t ∈ A_tool ∪ {done}`) | **Model (`π`)** | Proposes single tool call + arguments conditioned on `H_t` |
| **HOW** it executes (`E(s_t, a_t)`) | **Harness (`E`)** | Mediates permission, schema validation, bounded dispatch, retries, circuit breaker |
| **WHETHER** loop continues or stops | **Harness (`E`)** | Evaluates disjunctive `STOP` predicate every turn; model never self-terminates |

State transition per turn `t`: `s_{t+1} = f(s_t, a_t, o_t)` where `H_{t+1} = H_t ⊕ msg(a_t) ⊕ msg(o_t)`, `t ← t + 1`, `usage_{t+1} = usage_t + cost(a_t, o_t)`.

---

## 2. 5-Stage Synchronous Tool Mediation (`tool-call-mediation-core` §1–§5, M1–M6)

Toolset size is **6 tools** (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`) — aligned with the **3–5 deeply-known tools** target and well below the empirical **15–20 tool / <80% accuracy cliff** (M2/M5).

Every tool call passes synchronously through 5 harness-owned stages before the next LLM call:

1. **Intercept:** Capture `(tool_name, raw_args, tool_call_id)` from model response.
2. **Permission Gate:** Evaluate harness policy `gate(tool_name, args, s_t) ∈ {ALLOW, REQUIRE_APPROVAL, DENY}` (independent of model text).
   - `read / wait` (`wait_for_change`, `done`): `ALLOW`.
   - `UI action` (`open_app`, `click_element`, `type_text`, `hotkey`): `ALLOW` unless target matches protected/destructive class (e.g., elevated admin prompt, `del`/`format`, credential field, `Alt+F4` on unsaved work), which returns `REQUIRE_APPROVAL` and invokes the HITL callback.
   - Denied or timed-out approvals are **never** silently dropped; they inject a structured denial observation so the model can replan.
3. **JSON Schema Validation `V(args) ∈ {0, 1}`:** Decidable total predicate checking `args ⊨ Schema` (`additionalProperties: false`, types, bounds). Soundness guarantee: `D ⊆ V⁻¹(1)` — malformed arguments are **never** dispatched; on `V(args) = 0`, inject a structured validation error (`field`, `expected`) as `o_t`.
4. **Bounded Dispatch:** Execute inside a per-tool wall-clock timeout (e.g., `10s` for `open_app`/`wait_for_change`, `3s` for `click_element`/`type_text`/`hotkey`).
5. **Result Injection:** Normalize outcome into a tool-result observation keyed to `tool_call_id`:
   - Success payload (truncated/summarized to fit context headroom).
   - Error payload tagged explicitly as `retryable: true | false` (errors are observations, **never** unhandled loop crashes).

---

## 3. Disjunctive Stop Predicate & `finishReason` Taxonomy (`stop-condition-budget-control-core` §2, M1)

### 3.1 Stop Predicate & Precedence Order
Evaluated at the end of every turn `t`:

```
STOP(s_t, t, tokens_t) = isFinal(a_t) ∨ stopWhen(s_t) ∨ (tokens_t ≥ B) ∨ (t ≥ T_max)
```

Strict evaluation precedence (prevents mislabeling a completed final turn as an abort):
1. `isFinal(a_t)` (`a_t == done`) → `finishReason = "stop"` (success wins)
2. `stopWhen(s_t)` (exogenous kill / stagnation / ping-pong abort signal) → `finishReason = "aborted"`
3. `tokens_t ≥ B` (cumulative stock budget exhausted) → `finishReason = "length"` (hard economic stop; distinct from single-turn `max_tokens` truncation)
4. `t ≥ T_max` (hard turn cap, `T_max = 15`) → `finishReason = "aborted"` (last-resort safety net; recovers last available state)

`tool-calls` is the intermediate step `finishReason` while `STOP == false`.

---

## 4. Stock Budget `B` vs Flow Rate Limiter `(C, r)` & Quadratic Replay Compaction

### 4.1 Orthogonal Governance (`stop-condition-budget-control-core` §6, M4, M5)
- **Cumulative Stock Budget `B`:** Running counter `tokens_t = Σ_{i=1}^t w_i ≤ B` (e.g., `B = 60,000` tokens/run). Governs total spend (`∫ (dW/dt) dt ≤ B`). No intra-run recovery — hitting `B` is a hard stop.
- **Token-Bucket Rate Limiter `(C, r)`:** Governs instantaneous flow (`dW/dt ≤ r`) with burst capacity `C` (tokens) and sustained refill rate `r` (tokens/sec).
  - Admit request of size `w` iff bucket level `L ≥ w`; otherwise throttle/wait `max(0, (w - L) / r)`.
  - Coupled via Little's Law `N = X · W` (`N_max = r · W / w̄`) to bound concurrent in-flight calls.

### 4.2 Quadratic Replay Cost & Break-Even Compaction (`stop-condition-budget-control-core` §3, §4, §7, M2, M3, M6)
Because stateless LLM calls replay full history `H_t`, cumulative input tokens grow quadratically:

```
Cost_replay(T) = Σ_{t=1}^{T} c·t = c · T(T + 1) / 2 = Θ(T²)
```

Compaction (summarizing older `<untrusted_screen_data>` turns with compression ratio `ρ ∈ (0, 1)` at one-time overhead `C_s`) is governed by the break-even horizon (delegated/verified via `harness-mathematics-expert`):

```
T_min = sqrt(2 · C_s / (ρ · c))
θ_max = T - C_s / (ρ · c)
θ* ≈ ρ · T   (token threshold θ_tok ≈ c · ρ · T)
```

- **Windows Jarvis Calibration:** With UIA+OCR turn growth `c ≈ 2,000` tokens/turn, target compression `ρ = 0.6`, summarization cost `C_s = 3,000` tokens:
  - `T_min = sqrt(2 · 3000 / (0.6 · 2000)) = sqrt(5) ≈ 2.24` turns.
  - Given `T_max = 15`, `θ* ≈ 0.6 × 15 = 9` turns (`θ_tok ≈ 18,000` tokens), and `θ_max = 15 - 3000/1200 = 12.5`.
  - **Rule:** Never compact if remaining expected horizon `< T_min`; compact once when `tokens_t ≥ θ_tok` and `T_max - t > T_min`.

---

## 5. Full-Jitter Exponential Backoff & 3-State Circuit Breaker (`retry-backoff-circuit-breaker-core` §1–§4, M1–M6)

### 5.1 Retry Policy (Transient Failures Only)
- **Retryable Classes ONLY:** `429 Too Many Requests`, `500/502/503/504`, network/LLM timeouts, connection resets.
- **Non-Retryable (Fail Immediately to Model Observation):** `400 Bad Request`, `401/403 Auth`, `404`, `422` / JSON-Schema validation failures.
- **Per-Call Cap:** `k = 3` total attempts (1 initial + 2 retries).
  - Under transient failure rate `p`, `P(success within k) = 1 - p^k` and `E[attempts] = (1 - p^k) / (1 - p)`.
- **Whole-Loop Retry Budget:** Maximum `10%` of total loop calls may be retries, charged against `B` and `T_max`.
- **Full-Jitter Exponential Backoff:**

```
delay(n) = U(0, min(cap, base · b^n)),   n ∈ {0, 1}
```

With `base = 1.0s`, `b = 2`, `cap = 16.0s`, saturation round `n* = ceil(log_2(16/1)) = 4`. Full jitter decorrelates concurrent callers (`E[collisions] = N(N-1)/(2m)` vs `m=1` deterministic spike) and halves expected wait (`D(n)/2`).

### 5.2 3-State Circuit Breaker (Systemic Failures)
Wraps external/flaky dependencies (LLM endpoint, UIA bridge) with retry nested *inside* `CLOSED`:

```
  [CLOSED] ──(F ≥ θ·N over rolling window N)──► [OPEN]
     ▲                                             │
     │ (probe succeeds)                            │ (cooldown τ elapsed)
     └─────────────── [HALF-OPEN] ◄────────────────┘
                           │
                           └──(probe fails)──► [OPEN] (restart τ with backoff)
```

- **Parameters (justified via Binomial tail M5 against baseline noise `r_0`):**
  - Rolling window `N = 20`, failure threshold `θ = 0.5` (`F ≥ 10` failures trips `CLOSED → OPEN`; for `r_0 = 0.10`, false-trip probability `≈ 1.3 × 10^-9`).
  - Cooldown `τ = 30s` (exponential backoff on consecutive trips up to `300s` cap).
  - `HALF-OPEN` admits `1` probe call; success → `CLOSED`, failure → `OPEN`.
- **Fail-Fast Guarantee:** While `OPEN`, calls fail immediately without hitting the dependency or waiting on backoff, bounding blast radius to `O(θ·N·k·c + (Δt/τ)·c)` instead of `Λ·Δt·k·c` (M6).

---

## 6. Implementation Checklist
- [ ] Enforce model-vs-harness split (`π` proposes; `E` validates, gates, dispatches, and stops).
- [ ] Implement 5-stage synchronous mediation pipeline with `V(args)` JSON Schema guard before dispatch.
- [ ] Tag all tool errors `retryable: true | false` and inject as observations.
- [ ] Implement disjunctive `STOP` predicate with exact precedence (`isFinal` > `stopWhen` > `tokens ≥ B` > `t ≥ T_max`).
- [ ] Deploy independent stock counter `B` and token-bucket `(C, r)` limiter.
- [ ] Enable compaction only when `tokens_t ≥ θ_tok` and remaining turns `> T_min`.
- [ ] Wire Full-Jitter backoff (`k=3`, `429/5xx/timeout` only) inside `CLOSED` circuit breaker (`N=20, θ=0.5, τ=30s`).
- [ ] Delegate any custom parameter re-derivation (e.g., variable `c` or non-stationary `r_0`) to `harness-mathematics-expert`.
