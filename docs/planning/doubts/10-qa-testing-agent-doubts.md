# Agent 10 Doubts: `qa-testing-agent`

> **Plan File:** [`10-qa-testing-agent-plan.md`](../agents/10-qa-testing-agent-plan.md)  
> **Status:** Resolved

1. **Question:** Which test tiers run in GitHub Actions CI (`windows-latest`) vs local/self-hosted Windows 11 hardware?
   - *Context / Why it matters:* `10-plan` §4–§5 includes `WH_KEYBOARD_LL`/`WH_MOUSE_LL` `< 50 ms` kill-switch harnesses (`100` runs), DPAPI round-trips, Named Pipe + MMF IPC, and OpenCV synthetic PNG pipelines. Headless CI runners lack interactive desktop sessions and Intel Arc iGPUs, so low-level hooks and WGC/DXGI tests will fail or flake unless explicitly partitioned between CI and local hardware gates.
   - **Resolution:** **Resolved.** Partition tests: **`windows-latest` CI** runs unit, contract, static, SCA/SAST, OpenCV synthetic PNG, Named Pipe loopback, and Replay-First gates; **local/self-hosted Windows 11 hardware** runs `WH_KEYBOARD_LL`/`WH_MOUSE_LL`, DXGI/WGC, Intel Arc iGPU, and soak tests.

2. **Question:** What are the canonical DI interface names and process owners across `.NET 11` and `Python 3.13`?
   - *Context / Why it matters:* `10-plan` §2 defines `IActuator`, `IUIAProvider`, `IFrameCapture` (listed as `.NET 11 / Python`), and `ILLMClient`, whereas `03-orchestrated-master-plan.md` §1 (`solution-architect`) defines `IPerceptionPort`, `IInputActuationPort`, `IReasoningPort`, and `IEventBus`. Unifying the interface names and which process owns `IFrameCapture` prevents writing `xUnit`/`pytest` test doubles against mismatched contracts.
   - **Resolution:** **Resolved.** Lock `01` Hexagonal port names (`IPerceptionPort`, `IInputActuationPort`, `IReasoningPort`, `IEventBus`) as the canonical DI interfaces; `.NET` owns `IFrameCapture` (DXGI/WGC producer) & `IInputActuationPort`, while `Python` owns `IReasoningPort` & OpenCV consumer.

3. **Question:** Is `Stryker.NET` + `mutmut` PR mutation testing (`> 80%` killed mutants) mandatory on `.NET 11.0.101` and `Python 3.13.17` from Phase 1, or phased/advisory if tooling compatibility issues arise?
   - *Context / Why it matters:* `10-plan` §1 sets mutation testing (`Stryker.NET` / `mutmut`) and `>= 80%` branch / `>= 85%` statement coverage as PR gates. `.NET 11` (`11.0.101`) is very new, so `Stryker.NET` support on `.NET 11` and `mutmut` behavior on Windows (`Python 3.13.17`) could block PRs if not verified or given a fallback.
   - **Resolution:** **Resolved.** Make `Stryker.NET` / `mutmut` **advisory** (non-blocking) in Phase 1 until `.NET 11.0.101` & Windows `mutmut` compatibility are verified in CI, while enforcing `>= 80%` branch / `>= 85%` statement coverage as blocking.

4. **Question:** How should the `< 50 ms` kill-switch E2E test simulate a "non-injected" physical `Esc` or `> 25px` mouse move on Windows?
   - *Context / Why it matters:* `10-plan` §5 requires injecting `VK_ESCAPE` and `> 25px` mouse movement *without* `LLMHF_INJECTED` across 100 runs. Because Win32 `SendInput` always sets `LLMHF_INJECTED`, a pure Win32 E2E test cannot emit non-injected events without an `IHookSource` test double or synthetic hook-dispatcher abstraction.
   - **Resolution:** **Resolved.** Introduce an `IHookSource` abstraction in `Jarvis.Adapters.Windows` so `< 50 ms` kill-switch tests inject deterministic non-injected `Esc` / `> 25 DIP` mouse events across 100 runs without `LLMHF_INJECTED` interference.

5. **Question:** Can we freeze the exact schema and resilience constants (see Agent 06 Q1 & Agent 07 Q1) before writing `tests/unit/` and `tests/Unit/`?
   - *Context / Why it matters:* `10-plan` §3 & §6 currently assert against `5-tool JSON ActionPlan`, `N = 10` circuit breaker window, `3` `HALF-OPEN` probes, and `30s` backoff cap—all of which conflict with `06-plan` and `07-plan`. Freezing these values first avoids rewriting the Triad test suite later.
   - **Resolution:** **Resolved.** Frozen per Agent 06 Q1 (`system-prompt-v1.md`) and Agent 07 Q1 (`B=25,000`, `N=10`, `3` `HALF-OPEN` probes, `30s` max backoff).
