# Agent 12 Doubts: `harness-evaluation-engineer`

> **Plan File:** [`12-harness-evaluation-engineer-plan.md`](../agents/12-harness-evaluation-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** What is the canonical parameter name (`target_id` vs. `element_id`) for `click_element` and the exact tool count (`5` vs. `6`) across the catalog and trace schema?
   - *Context / Why it matters:* `12-harness-evaluation-engineer-plan.md` §1.4 shows a golden trace calling `click_element` with `"element_id": "uia_save_btn"`, whereas `03-orchestrated-master-plan.md` §6 (`prompt-generation-expert`) defines `click_element` with `target_id` and `additionalProperties: false` (and `13-site-reliability-engineer-plan.md` §1.1 mentions `tool ∈ {6 tools}` vs. the 5-tool catalog). If golden traces use `element_id`, Stage 1 Replay-First CI Gate will fail strict JSON-schema validation.
   - **Resolution:** **Resolved.** Use **`target_id`** (matching `system-prompt-v1.md`), and standardize on the **5 action tools + `done` (`6` total)** across golden traces and schema validation.

2. **Question:** How and when will the `n >= 50` human-labeled trajectories (for G-Eval affine calibration) and `n = 203–385` gold dataset cases be created, and can Stage 2 statistical gates be deferred until Phase 4?
   - *Context / Why it matters:* `12-harness-evaluation-engineer-plan.md` §3 requires `n >= 50` human-labeled trajectories (`κ >= 0.60` or `α >= 0.80`) and `203–385` gold cases (`tier0_commands.jsonl`, `tier1_perception.jsonl`, `tier2_multistep.jsonl`, `safety_injection.jsonl`). Because `README.md` shows Phase 0 is just complete with no runtime code yet, attempting to enforce Stage 2 statistical gates in CI before trajectories exist will block all PRs unless an interim bootstrap gate is agreed upon.
   - **Resolution:** **Resolved.** Defer Stage 2 statistical gates (`n >= 50` G-Eval, `n = 203–385` gold cases) until **Phase 4**; Phases 1–3 enforce Stage 1 Replay-First deterministic CI gates only.

3. **Question:** Should `.jarvis-trace.jsonl` reuse `ai-engineer`'s `<1 ms` regex PII redactor or define a separate scrubber, and where should gold datasets live (Git LFS vs. regular repo vs. external artifact)?
   - *Context / Why it matters:* `12-harness-evaluation-engineer-plan.md` §1.4–1.5 uses angle-bracket placeholders (`<APP_1>`, `<EMAIL_1>`, `<WINDOW_TITLE_1>`), while `03-orchestrated-master-plan.md` §3 also specifies PII/credential redaction in `ai-engineer`. Duplicating scrubbers risks token drift and violates `02-selected-agents-and-skills.md` boundaries, while committing large JSONL datasets directly to git could violate `15-devops-engineer-plan.md`'s `check-added-large-files --maxkb=2048` pre-commit hook.
   - **Resolution:** **Resolved.** Reuse `ai-engineer`'s `< 1 ms` shared PII redactor module; keep each `.jsonl` gold dataset `< 2 MB` (sharded if needed) or use Git LFS for larger replay fixtures.

4. **Question:** Where does the Stage 2 `"Live/Sampled k-Run Gate"` (`k >= 59` runs) execute—on GitHub-hosted `windows-latest` runners, a self-hosted runner with Ollama/Intel Arc iGPU, or a nightly/manual workflow?
   - *Context / Why it matters:* `15-devops-engineer-plan.md` §1–2 runs `ci.yml` on GitHub-hosted `windows-latest` runners (`2×` minute multiplier, no local Ollama or Intel Arc iGPU). Running `k >= 59` live LLM/desktop runs per PR on GitHub-hosted runners will either fail without local models or exhaust CI minutes/cloud API budgets.
   - **Resolution:** **Resolved.** Run Stage 2 `k >= 59` live runs on **local/self-hosted Windows 11 hardware** (nightly/pre-release), never on `windows-latest` PR runners.

5. **Question:** Which process (`.NET 11` host or `Python 3.13` worker) owns writing `.jarvis-trace.jsonl`, and how are `uia_snapshot` (`.NET`) and `opencv_roi` / `d_i` (`Python`) joined for Tier 0, Tier 1, and Tier 2 runs?
   - *Context / Why it matters:* `12-harness-evaluation-engineer-plan.md` §1.4 combines `.NET`-owned UIA data and `Python`-owned OpenCV/LLM data into one trace step, and §2 swaps adapters for `MockActuator`, `FakeUiaProvider`, and `SyntheticRoiHashProvider`. Without a defined cross-process trace-assembly and mock-injection boundary, Tier 0/1 runs cannot be replayed deterministically.
   - **Resolution:** **Resolved.** **`.NET 11` (`Jarvis.Host.Windows`)** owns writing `.jarvis-trace.jsonl`, receiving `opencv_roi` / `d_i` fields from `Python` via Protobuf `ActionExecuted` / `StepTrace` events, and injecting `MockActuator`/`FakeUiaProvider` via DI for replay.
