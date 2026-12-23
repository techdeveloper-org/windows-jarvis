# Implementation Plan: Windows Jarvis Loop Termination Safety, Alarms & HITL Topology
- **Agent:** `loop-safety-engineer`
- **Skills Read & Cited:** `agents/loop-safety-engineer/agent.md`, `skills/loop-termination-safety-core/SKILL.md`, `skills/human-in-the-loop-engineering-core/SKILL.md`, `skills/feedback-control-loops-core/SKILL.md`
- **Domain Scope:** Domain 51 theory & topology (exit reachability proof, variant function, exogenous watchdog, divergence/oscillation alarms, and HITL gate placements P1/P3 with timeout edges). Runtime enforcement of stop predicates, retry/circuit-breaker execution, and approval callbacks is handed off to Domain 50 (`harness-engineering-architect`). Novel optimal-stopping/index derivations delegate to `loop-mathematics-expert`.

---

## 1. Three Termination Questions & Exit Reachability Proof (`loop-termination-safety-core` §1, M5)

1. **Optimal (When SHOULD it stop?):** Stop on goal completion (`X_goal`) or when marginal progress drops below step cost (stagnation alarm `X_stagnation`).
2. **Certain (When CAN it stop with a guarantee?):** Unconditionally within `T_max = 15` steps via monotone variant function `W_t`.
3. **Safe (What if it DOESN'T stop?):** Exogenous hardware kill (`X_kill`), OpenCV stagnation alarm (`X_stagnation`), and ping-pong oscillation alarm (`> 0.7` alternation) fire strictly inside the `T_max = 15` ceiling.

### 1.1 Explicit Exit Predicate & Reachability Proof
Define the loop tuple `(S, T, E, X)` with explicit disjunctive exit predicate:

```
X = X_goal ∪ X_stagnation ∪ X_kill ∪ X_cap
```

- `X_goal`: Model emits `done` tool call.
- `X_stagnation`: Visual delta `< 0.5%` for `k = 3` consecutive turns (livelock/no-progress exit).
- `X_kill`: Exogenous user interrupt (`Esc` key or physical mouse delta `> 25px`).
- `X_cap`: Hard turn ceiling `t ≥ T_max` where `T_max = 15`.

**Variant-Function Termination Proof (M5):**
Define `W : S → ℕ` as:

```
W_t = T_max - t,   with T_max = 15,  t_0 = 0
```

1. **Bounded Below:** `W_t ∈ {0, 1, ..., 15}` (well-ordered on `ℕ`).
2. **Strict Descent:** Every loop iteration increments `t ← t + 1`, so `W_{t+1} = W_t - 1 < W_t` unconditionally, regardless of LLM output or stochastic UI state.
3. **Base Implies Exit:** `W_t = 0 ⟹ t = 15 = T_max ⟹ X_cap ⊆ X` holds.
Because a strictly decreasing sequence in `ℕ` cannot be infinite, `X` is unconditionally reachable from every state `s_0 ∈ S` in at most `15` steps.

---

## 2. Exogenous Watchdog & Divergence Alarms (`loop-termination-safety-core` §4, M6; `feedback-control-loops-core` M5)

### 2.1 Exogenous Hardware Watchdog (`X_kill`)
- **Independence Requirement (§4):** Watchdog MUST execute outside the LLM/harness control flow and NEVER read the loop's self-reported progress.
- **Signal Source:** Windows low-level hooks `WH_KEYBOARD_LL` and `WH_MOUSE_LL` on a dedicated OS thread:
  - `Esc` key-down event (physical hardware scan code, not injected `SendInput`).
  - Physical mouse displacement `Δ_mouse = sqrt((x_now - x_prev)^2 + (y_now - y_prev)^2) > 25px` while not inside a harness-dispatched `click_element` synthetic move window.
- **Response Edge:** `X_kill` fires immediately → transitions loop to `STOP` (handed to D50 `stopWhen`) and aborts pending tool dispatch.

### 2.2 OpenCV Stagnation Alarm (`X_stagnation` — Livelock Detector)
- **Heartbeat Variable:** Perceptual screen-state delta `Δ_screen[t]` (normalized pixel/SSIM diff between pre-action and post-action desktop frames).
- **Trigger:** `Δ_screen[t] < 0.005` (`< 0.5%` visual change) for `k = 3` consecutive turns (`t - 2, t - 1, t`).
- **Response Edge:** Fires `X_stagnation` → transitions to `P3` (Escalate-on-exhaustion) or clean abort if no recoverable path exists. Sitting at `k = 3` ensures detection fires well inside `T_max = 15`.

### 2.3 Ping-Pong Oscillation Alarm (`feedback-control-loops-core` M5)
- **Signal:** Track action/state error sequence `e[k]` (or UI state hash transitions) over sliding window `W = 4` steps.
- **Sign-Alternation Ratio:**

```
ρ_alt = #{ k : sgn(Δe[k]) ≠ sgn(Δe[k-1]), Δe[k]·Δe[k-1] ≠ 0 } / (W - 1)
```

- **Trigger:** `ρ_alt > 0.7` over the `W = 4` step window (exceeds the `2/3 ≈ 0.667` iid noise floor).
- **Response Edge:** First occurrence → damp intervention / inject monotone progress constraint (velocity-form anti-windup per `feedback-control-loops-core` M2); second occurrence in same run → trigger `P3` human escalation / abort.

---

## 3. HITL Gate Placements P1 & P3 (`human-in-the-loop-engineering-core` §2, M1, M5, M6)

Each gate is authored as a graph edge `h = (G, ⊣, R)` with checkpointable state `s` and a mandatory timeout edge (M1 condition 2: prevents unreachable exit under human absence).

### 3.1 P1 — Approve-Before-Irreversible (`G_1`)
- **Trigger Set `G_1`:** `{ s : irreversible(a(s), s) ∧ E[loss | a wrong] ≥ L_min }`:
  - File deletion (`del`, `Remove-Item`), registry modification, UAC/admin elevation, credential/payment submission, system shutdown/kill.
  - Reversible actions (window focus, scrolling, opening read-only apps) are **excluded** per M6 cost test (`p_err · p_catch · L < c_h + λ·W`).
- **Checkpoint & Resume Map `R_1`:**
  - `approve` → resume into D50 dispatch of `a(s)`.
  - `deny` → inject denial observation, return to planning node with `a` excluded.
  - `modify(δ)` → re-enter D50 schema validation before dispatch.
- **Deterministic Timeout Edge:** `30s` elapsed with no human response → **deterministic `deny` / abort** (prevents infinite stall; runtime timer mechanics handed to D50 `tool-call-mediation-core`).

### 3.2 P3 — Escalate-on-Exhaustion (`G_3`)
- **Trigger Set `G_3`:** `{ s : X_stagnation ∨ (ping_pong_repeat ≥ 2) ∨ (t ≥ T_max ∧ ¬X_goal) }`.
- **Checkpoint & Resume Map `R_3`:**
  - `take-over` → human takes desktop control; loop exits cleanly with `human_resolved` terminal.
  - `retry_with_hint(δ)` → reset stagnation counter, resume with user hint (bounded by remaining `W_t`).
  - `30s timeout` → **deterministic `abort`** and surface last checkpointed summary.

---

## 4. India-Layer & D50 Handoff Specification

- **India Regulatory Scope Determination:** `N/A` for local-first single-user Windows 11 personal desktop agent (no third-party Data Fiduciary processing or CERT-In covered entity infrastructure in default local mode). *If deployed on an enterprise CERT-In-covered endpoint, attach timestamped detection + classifiable payload (`loop_id`, `effect_class`) to `X_stagnation` / ping-pong alarms for the 6-hour reporting edge, and add `P5` DPDP §11–§13 rights-escalation edge.*

### Domain 50 (`harness-engineering-architect`) Enforcement Handoff Table
| Requirement (Owned by D51 Theory) | Enforced Parameter / Edge (Owned by D50 Runtime) |
|---|---|
| `W_t = 15 - t` hard bound (`X_cap`) | `T_max = 15` disjunct in `STOP` predicate |
| `X_kill` (`Esc` / `>25px` mouse delta) | `stopWhen(s_t)` hook returning `finishReason = "aborted"` |
| `X_stagnation` (`<0.5%` OpenCV delta × 3) | `stopWhen(s_t)` / `P3` escalation trigger |
| Ping-pong alarm (`ρ_alt > 0.7` over `W=4`) | Damping / `P3` escalation trigger |
| `P1` & `P3` HITL gates + `30s → deny/abort` | `tool-call-mediation-core` approval callback & `30s` timer |

---

## 5. Implementation Checklist
- [ ] Formalize `X = X_goal ∪ X_stagnation ∪ X_kill ∪ X_cap` and verify `W_t = 15 - t` descent on all paths.
- [ ] Isolate `WH_KEYBOARD_LL` / `WH_MOUSE_LL` watchdog on independent OS thread (`Esc` + `>25px` delta).
- [ ] Wire OpenCV frame-diff heartbeat (`<0.5%` for `k=3`) independent of LLM self-report.
- [ ] Wire sliding-window `ρ_alt > 0.7` (`W=4`) ping-pong detector.
- [ ] Author `P1` (irreversible actions) and `P3` (exhaustion) graph edges with checkpoint state and `30s → deny/abort` timeout edge.
- [ ] Hand off all enforcement predicates and `30s` callback timers to `harness-engineering-architect` (D50).
