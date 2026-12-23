# Agent 13 Doubts: `site-reliability-engineer`

> **Plan File:** [`13-site-reliability-engineer-plan.md`](../agents/13-site-reliability-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** Which local telemetry backend/collector will ingest OTel metrics, traces, and DDSketch quantiles, and which process performs cross-process `100%` tail-based sampling?
   - *Context / Why it matters:* `13-site-reliability-engineer-plan.md` §1–2 specifies unified `.NET 11` + `Python 3.13` OTel observability, `~4.04%` head sampling with `100%` tail-sampling of errors/outliers, DDSketch (`α = 0.01`), and a `64–128 MB` (`200 MB` cap) OTel Ring Buffer. Tail-based sampling across two processes requires buffering spans until root-span completion; without naming the exact local store/aggregator (e.g., embedded `.NET` ring buffer + SQLite vs. local OTel Collector), cross-process traces cannot be tail-sampled and could breach the `200 MB` RAM cap.
   - **Resolution:** **Resolved.** Use an **embedded in-process `.NET` OTel ring buffer (`<= 128 MB`) + local SQLite/JSONL sink** (`Python` forwards spans over Named Pipe/OTLP loopback) so tail-sampling runs locally without a separate OTel Collector process.

2. **Question:** What is the 6th tool in `tool ∈ {6 tools}`, and should metric enums stay aligned with `prompt-generation-expert`'s 5-tool catalog?
   - *Context / Why it matters:* `13-site-reliability-engineer-plan.md` §1.1 restricts metric labels to `tool ∈ {6 tools}`, whereas `03-orchestrated-master-plan.md` §6 lists 5 tools (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`). An undocumented 6th tool (or mismatch with Tier 0 actions) will cause metric schema validation errors or uncategorized `other` buckets.
   - **Resolution:** **Resolved.** The 6th tool is **`done`** (matching `5` action tools + `done` in `system-prompt-v1.md`). Lock metric enum to `{open_app, click_element, type_text, hotkey, wait_for_change, done}`.

3. **Question:** How should `"Immediate Banner"` (`1h/5m >= 14.4`), `"Urgent Warning"` (`6h/30m >= 6.0`), and Ollama RAM auto-unload notifications be surfaced to the user?
   - *Context / Why it matters:* `13-site-reliability-engineer-plan.md` §2–3 defines burn-rate alert banners and automatic LLM unloading (`< 2.0 GB` free RAM, `1.5 GB` hysteresis), but `14-ui-ux-designer-plan.md` §2.2 only defines 5 HUD pill states (`Idle`, `Listening`, `Thinking`, `Acting`, `Paused/Killed`) with no alert banner or degraded-mode state. If the UI contract is not agreed upon, SRE alerts will either stay invisible in logs or be built as ad-hoc popups that violate HUD UX rules.
   - **Resolution:** **Resolved.** Add a **`Degraded / Warning` state** to Agent 14's WPF Status Pill (plus system tray toast notification for `"Immediate Banner"` / `"Urgent Warning"` / Tier 2A RAM auto-unload).

4. **Question:** What telemetry source governs the `"Release freeze triggers when remaining error budget <= 0%"` policy for a local-first desktop app?
   - *Context / Why it matters:* `13-site-reliability-engineer-plan.md` §2 ties release freezes to a 30-day rolling error budget, while `README.md` emphasizes privacy-first local execution (no cloud telemetry by default) and `15-devops-engineer-plan.md` releases via git tags. We need to confirm whether release-freeze budgets are computed from pre-release soak/canary test runs or opt-in user telemetry.
   - **Resolution:** **Resolved.** Release-freeze error budgets are computed strictly from **local pre-release soak/canary runs** (and optional opt-in beta crash reports), preserving zero background telemetry by default.

5. **Question:** When is the `180d` compliance log retention profile enabled, and does the `500 MB` per-runtime rotation cap (`50 MB × 10` files) override `180d` retention?
   - *Context / Why it matters:* `13-site-reliability-engineer-plan.md` §4 specifies `50 MB` per file, max `10` gzipped files (`500 MB` cap), and `Audit/Error Logs 30d (or 180d compliance profile)`. Without a clear precedence rule, high-volume debug/audit runs could silently overwrite 180-day compliance logs.
   - **Resolution:** **Resolved.** `180d` compliance profile is opt-in via config; `audit_events` uses a separate **`500 MB` dedicated cap** (never overwritten by debug logs) and archives oldest gzipped chunks only when `500 MB` is exceeded.
