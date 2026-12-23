# Agent 03 Doubts: `ai-engineer`

> **Plan File:** [`03-ai-engineer-plan.md`](../agents/03-ai-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** How should the **tool schema mismatch** between `03-ai-engineer-plan.md` §4 (`ActionStep`) and `03-orchestrated-master-plan.md` §6 (`prompt-generation-expert` / `docs/prompts/system-prompt-v1.md`) be resolved?
   - *Context / Why it matters:* `03` §4 validates LLM output against `tool: Literal["click", "double_click", "type_text", "hotkey", "scroll", "wait", "abort"]` with `x, y, text, keys`, whereas `03-orchestrated-master-plan.md` §6 defines a **5-Tool Core JSON Catalog**: `open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change` (with `target_id`, `button`, `clear_first`, `submit_enter`, `app_name`, `wait_ms`, `min_delta`). As written, `ActionPlan.model_validate_json()` in `03` will reject 100% of Tier 2 LLM outputs generated using `system-prompt-v1.md`.
   - **Resolution:** **Resolved.** Align `03` Pydantic `ActionPlan` strictly to [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md) (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done` + outer `{"tool","args","confidence","reason"}`).

2. **Question:** Should `ActionStep.x` and `ActionStep.y` allow negative integers (`ge=-32768`) to support multi-monitor virtual-screen coordinates?
   - *Context / Why it matters:* `03` §4 sets `x: Optional[int] = Field(default=None, ge=0, le=7680)` and `y: ... ge=0, le=4320`, which directly contradicts `03` §7 (*"Multi-monitor negative coordinates (x < 0 on secondary display left of primary)"*) and `02` §1.3 (`SM_XVIRTUALSCREEN` can be negative).
   - **Resolution:** **Resolved.** Allow signed coordinates `ge=-32768, le=32767` for both `x` and `y` in `ActionPlan` and `system-prompt-v1.md` (already updated).

3. **Question:** Which component owns LLM HTTP calls, retries, and circuit breaking — `Tier2Client` (`03` §4) or `FrugalCascadeRouter` (`04` §4)?
   - *Context / Why it matters:* `03` §4 builds `httpx.AsyncClient` with `max=2` corrective JSON retries and `asyncio.Semaphore(1)`, while `04` §4 builds a per-provider `SlidingWindowCircuitBreaker` (`50%` failure over `60 s`) and Full Jitter retry (`max_retries=2`). Without a clear boundary, retries will stack (`2 × 2`) and schema-validation retries in `03` could trip `04`'s availability circuit breaker.
   - **Resolution:** **Resolved.** `FrugalCascadeRouter` (`04`) owns transport HTTP calls, Full Jitter retries (`max_retries=2`), and the Circuit Breaker (`N=10`). `03` (`Tier2Client`) handles only `ActionPlan` JSON schema validation and corrective re-prompting (at most 1 corrective retry, counted as semantic, not transport failure).

4. **Question:** Are the local voice/AI model weights (`faster-whisper` `distil-small.en`/`small` INT8, Silero VAD, Piper `en_US-lessac-medium.onnx`) expected to be downloaded automatically at setup, and do they need **Hinglish / `hi-IN` / `en-IN`** support in Phase 3?
   - *Context / Why it matters:* `03` §3.2–3.3 specifies English-only models (`distil-small.en`, `en_US-lessac-medium.onnx`), whereas `02-selected-agents-and-skills.md` (Agent 25 `i18n-l10n-engineer`) lists `hi-Latn`/`hi-IN`/`en-IN`/`en-US` and Hinglish TTS. Using `.en` Whisper and `en_US` Piper will break Hindi/Hinglish voice commands.
   - **Resolution:** **Resolved.** Download models on first-run setup with SHA-256 verification (via `setup.ps1` / `jarvis_worker` bootstrap), and use multilingual `faster-whisper` (`small`/`base` INT8, not `.en`-only) for `en` + `hi` / Hinglish support.

5. **Question:** Should the `150 ms` post-action settle delay (`03` §2.2 `await asyncio.sleep(0.150)`) be fixed or configurable per action type (e.g., `click` vs `open_app` / `hotkey`)?
   - *Context / Why it matters:* Launching an app or triggering a heavy UI transition often takes `300–1,500 ms` before pixels change. A hardcoded `150 ms` wait before `cv2.absdiff` will falsely flag slow UI updates as `< 0.5%` NO-OPs and trigger `max_retries = 2` duplicate clicks/launches.
   - **Resolution:** **Resolved.** Make post-action settle delay configurable per tool: `150 ms` for `click_element`/`type_text`/`hotkey`, and `500–1,000 ms` (or `wait_for_change`) for `open_app`.
