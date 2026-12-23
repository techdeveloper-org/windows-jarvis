# Agent 19 Doubts: `performance-testing-engineer`

> **Plan File:** [`19-performance-testing-engineer-plan.md`](../agents/19-performance-testing-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** Where will the `30 min` PR soak gate, `4–8 hour` Pre-Phase-5 release soak, and HDR Histogram benchmarks run—on a self-hosted runner on the target Windows 11 laptop (`NT 10.0.26320.0`, `15.4 GB` RAM, `Intel(R) Arc(TM) Graphics`), or locally with signed reports uploaded for PRR?
   - *Context / Why it matters:* Standard GitHub `windows-latest` runners lack Intel Arc iGPU, have noisy shared CPUs (breaking `P95 <= baseline × 1.05` and `Cohen's d < 0.8` gates), and time out at 6 hours (blocking `4–8 hour` release soaks).
   - **Resolution:** **Resolved.** Run `30 min` PR soaks and `4–8 hour` Pre-Phase-5 release soaks + HDR Histogram benchmarks on **local / self-hosted Windows 11 hardware** (`NT 10.0.26320.0`, `15.4 GB` RAM, `Intel Arc`) and upload signed JSON reports for PRR.

2. **Question:** Do the `Python 3.13 < 1.2 GB` and `.NET 11 < 700 MB` soak memory ceilings include the local Tier 2 3B–7B INT4/OpenVINO model (`N* = 2`) and the `64–128 MB` (`200 MB` cap) MMF ring buffer—and is `64–128 MB` sufficient for multi-monitor/4K (`3840×2160`) frames?
   - *Context / Why it matters:* A 3B–7B INT4 model typically consumes ~2–4 GB of system/iGPU shared memory on a `15.4 GB` laptop, exceeding `1.2 GB` if counted inside the Python process ceiling; similarly, a single 4K BGRA frame is ~33 MB, leaving only 2–3 slots in a `64–128 MB` ring buffer.
   - **Resolution:** **Resolved.** The `Python < 1.2 GB` and `.NET < 700 MB` ceilings cover **steady-state idle/Tier 0–1** (excluding the Tier 2A `~2–4 GB` OpenVINO model, which is tracked under a separate `<= 6.5 GB` Tier-2 peak budget). Keep MMF ring at `4 × 33.5 MB` (`~134 MB`, foreground monitor/window scoped).

3. **Question:** How should the Tier 0 (`SendInput`) and Global Kill Switch (`WH_KEYBOARD_LL` `Esc` / `WH_MOUSE_LL` `>25 px`, `n >= 2,000` samples) benchmarks run without hijacking the host desktop or tripping Windows `LowLevelHooksTimeout`?
   - *Context / Why it matters:* Running `>= 1,000` Tier 0 and `>= 2,000` Kill Switch invocations on a live desktop requires a deterministic `--dry-run` / virtual-input test harness mode (agreed with `dotnet-desktop-engineer` and `qa-testing-agent`) that still exercises the real Named Pipe and hook channel.
   - **Resolution:** **Resolved.** Run Tier 0 and Kill Switch (`n >= 2,000`) benchmarks against `--dry-run` + `IHookSource` virtual-input harness (exercising the real Named Pipe + hook channel without hijacking the live desktop).

4. **Question:** Where are golden performance baselines stored (e.g., git-tracked JSON in `tests/performance/baselines/` vs CI artifact), and how is the initial baseline established without blocking Phase 1/2 PRs?
   - *Context / Why it matters:* The statistical regression gate (`P95 <= baseline × 1.05` & `Cohen's d < 0.8`) cannot evaluate until an initial baseline is committed and pinned to a specific hardware profile.
   - **Resolution:** **Resolved.** Commit hardware-profiled baselines under `tests/performance/baselines/<profile>.json`; Phase 1–2 PRs record baselines in advisory mode before turning on `P95 <= baseline × 1.05` & `Cohen's d < 0.8` blocking gates in Phase 3+.
