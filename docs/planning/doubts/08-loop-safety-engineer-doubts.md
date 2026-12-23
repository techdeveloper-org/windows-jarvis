# Agent 08 Doubts: `loop-safety-engineer`

> **Plan File:** [`08-loop-safety-engineer-plan.md`](../agents/08-loop-safety-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** How should the physical mouse-move kill switch (`> 25px`) distinguish real user movement from synthetic agent movement, and should `25px` be DPI-scaled?
   - *Context / Why it matters:* `08-plan` §2.1 triggers `X_kill` when mouse delta `> 25px` occurs "while not inside a harness-dispatched `click_element` synthetic move window," whereas `10-qa-testing-agent-plan.md` §5 relies on the Win32 `LLMHF_INJECTED` flag on `WH_MOUSE_LL`. Using a time-window risks missing real user aborts during a click or false-triggering on cursor jumps; also, `25px` unscaled behaves differently at `100%` vs `200%` DPI (`10-plan` §3 tests `150%/200%` DPI).
   - **Resolution:** **Resolved.** Filter synthetic agent moves using Win32 **`LLMHF_INJECTED`** on `WH_MOUSE_LL`, and trigger `X_kill` when non-injected cumulative movement exceeds **`25 DIP` (DPI-scaled)** over a `100 ms` window.

2. **Question:** Should `Esc` act as an unconditional global kill switch at all times, or only when Jarvis is actively executing an action/plan—and should the hook swallow `Esc` or pass it through?
   - *Context / Why it matters:* `08-plan` §2.1 binds `WH_KEYBOARD_LL` `Esc` to `X_kill`. Since `Esc` is heavily used in normal Windows apps (closing modals, exiting fullscreen, VS Code), firing or swallowing `Esc` when Jarvis is idle (or passing it through to the target app during an active abort) needs an explicit UX decision.
   - **Resolution:** **Resolved.** `Esc` acts as global `X_kill` **only while a `TaskSaga` is active** (pass through untouched when Jarvis is `Idle`, and swallow `Esc` on active abort so it doesn't accidentally close the user's target app dialog).

3. **Question:** Should `X_stagnation` (`< 0.5%` delta for `k = 3`) be computed over the full screen or the active-window/target ROI, and should `wait_for_change` turns count toward `k = 3`?
   - *Context / Why it matters:* `03-master-plan.md` §8 says `"k = 3 consecutive mutating steps"`, whereas `08-plan` §2.2 says `"k = 3 consecutive turns"` on `"desktop frames"`. Typing into a small text field or calling `wait_for_change` during a slow load can easily produce `< 0.5%` full-screen pixel change and falsely trip `X_stagnation`.
   - **Resolution:** **Resolved.** Compute `X_stagnation` (`< 0.5%` delta for `k = 3`) over the **active-window / target ROI** (not full screen), counting **mutating** steps only (`click_element`, `type_text`, `hotkey`, `open_app`) and excluding `wait_for_change`.

4. **Question:** What is the concrete signal for the ping-pong oscillation alarm (`ρ_alt > 0.7` over `W = 4`)?
   - *Context / Why it matters:* `03-master-plan.md` §8 defines ping-pong via `(tool_name, target_id)` alternation, while `08-plan` §2.3 defines `ρ_alt` using `sgn(Δe[k])` on a scalar error sequence `e[k]` (or UI state hash transitions) without defining how `e[k]` is computed for discrete UI actions. Also, `08-plan` delegates novel derivations to `loop-mathematics-expert`, which is not in the 25-agent roster.
   - **Resolution:** **Resolved.** Compute ping-pong `ρ_alt` over **`(tool_name, target_id, ui_state_hash)`** transitions across `W = 4` steps (triggering if the exact 2-step cycle repeats `>= 2` times / `ρ_alt > 0.7`). Remove references to non-roster `loop-mathematics-expert`.

5. **Question:** What UI/voice modality is used for `P1` (Approve-Before-Irreversible) and `P3` (Escalate-on-Exhaustion), and what input format does `modify(δ)` accept?
   - *Context / Why it matters:* Both `P1` and `P3` have a `30s -> deny/abort` timeout (`08-plan` §3). If the user is using voice hands-free, a silent visual modal may time out; if a modal steals window focus, it can break subsequent `click_element`/`type_text` steps after `approve` or `modify(δ)`.
   - **Resolution:** **Resolved.** Support **dual modality** for `P1`/`P3`: non-focus-stealing WPF HITL Modal (mouse/keyboard) **plus** voice confirmation (`"approve"` / `"deny"`), restoring previous foreground window focus before resuming `TaskSaga`. `modify(δ)` accepts a short text/voice correction injected into the next Tier 2 turn.
