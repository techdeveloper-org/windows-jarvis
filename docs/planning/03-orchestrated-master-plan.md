# Windows Jarvis — Orchestrated Technical Master Plan

> **Status:** Complete Planning Blueprint (Ready for Phase 1 Implementation)  
> **Orchestration Rule:** 20 non-overlapping specialist agents from `claude-global-library` (`agents_all.json` / `skills_all.json`), each reading only its own `agent.md` and assigned `SKILL.md` files.  
> **Deep Individual Plans:** Full standalone technical specifications per agent live in [`docs/planning/agents/`](agents/) (`01` through `20`).  
> **Target Host:** Windows 11 (`NT 10.0.26320.0`), Python `3.13.17`, .NET `11.0.101`, `15.4 GB` RAM, Intel(R) Arc(TM) Graphics.

---

## Table of Contents
1. [Solution Architecture (`solution-architect`)](#1-solution-architect)
2. [Windows Native OS Layer (`dotnet-desktop-engineer`)](#2-dotnet-desktop-engineer)
3. [OpenCV Perception, Audio Glue & Tier 2 Adapter (`ai-engineer`)](#3-ai-engineer)
4. [3-Tier Intent & Model Routing (`multi-model-router-architect`)](#4-multi-model-router-architect)
5. [Context Packing & Token Budget (`context-engineering-agent`)](#5-context-engineering-agent)
6. [Static System Prompt & JSON Tool Catalog (`prompt-generation-expert`)](#6-prompt-generation-expert)
7. [Runtime Execution Harness (`harness-engineering-architect`)](#7-harness-engineering-architect)
8. [Human-in-the-Loop & Loop Safety (`loop-safety-engineer`)](#8-loop-safety-engineer)
9. [Security & Threat Model (`security-defense-architect`)](#9-security-defense-architect)
10. [Triad Testing & Verification (`qa-testing-agent`)](#10-qa-testing-agent)
11. [Phase 1–5 Implementation Sequencing (`orchestrator-agent`)](#11-orchestrator-agent)

---

## 1. `solution-architect`
**Skills Used:** `clean-architecture`, `system-design`, `event-driven-architecture`

### Clean Architecture & Hybrid Split
Windows Jarvis uses a **Modular Monolith with Hexagonal (Ports & Adapters) boundaries** split across two local processes to fit the `15.4 GB` RAM budget cleanly:

- **Core Domain (Entities):** Immutable value objects (`ScreenPoint`, `BoundingBox`, `UiElementNode`, `ActionIntent`, `ConfidenceScore`) and domain invariants (confirmation rules for destructive actions). Inner layers never import OS or ML frameworks.
- **Application (Use Cases):** Single-responsibility orchestrators (`ResolveIntentUseCase`, `ExecuteDesktopActionUseCase`, `EscalatePerceptionUseCase`) communicating via narrow ports (`IPerceptionPort`, `IInputActuationPort`, `IReasoningPort`, `IEventBus`).
- **Recommended Two-Process Split:**
  - **.NET 11 (C#) — OS Host & Actuation Daemon:** Owns Windows Native APIs (`IUIAutomation`, WGC/DXGI capture, `Windows.Media.Ocr`, Win32 `SendInput`, Speech/TTS, tray/overlay UI). Eliminates Python-to-COM marshaling overhead and guarantees STA apartment correctness.
  - **Python 3.13 — Perception & Cognitive Worker:** Owns OpenCV template/feature matching, Intel Arc iGPU-accelerated local models (ONNX/OpenVINO), and rare optional LLM escalation.
  - **IPC Boundary (Anti-Corruption Layer):** Named Pipes (or local gRPC over Named Pipe) with MessagePack/Protobuf for control commands, plus **Memory-Mapped Files (shared memory)** for zero-copy raw frame handoff.

### Event-Driven Pipeline Contracts
- **Standard Envelope:** `{ eventId, eventType, timestamp, correlationId, causationId, schemaVersion }`.
- **Commands:** `CaptureFrame`, `QueryUiTree`, `PerformInputAction` (idempotent via `correlationId`).
- **Events:** `WakeWordDetected`, `ScreenStateCaptured`, `UiTreeIndexed`, `ActionExecuted`, `EscalationRequested`.
- **Back-pressure:** Bounded ring-buffer for live frames (drop-oldest on saturation); at-least-once with idempotency keys for input actions.

---

## 2. `dotnet-desktop-engineer`
**Skills Used:** `windows-desktop-dotnet-core`

### DPI Awareness & Coordinate Normalization
- Declare **Per-Monitor V2 DPI Awareness** (`DPI_AWARENESS_CONTEXT_PER_MONITOR_AWARE_V2`) in the application manifest so `GetDpiForMonitor` and `WM_DPICHANGED` are accurate across mixed-DPI displays.
- Normalize all coordinates at the native boundary into **physical screen pixels** before passing to `SendInput` or matching DXGI/WGC frames.

### Semantic Perception (`IUIAutomation`, `Windows.Media.Ocr`, DXGI/WGC)
- **`IUIAutomation`:** Run on a dedicated **STA thread** (`[STAThread]`). Use `IUIAutomationCacheRequest` to prefetch `Name`, `ControlType`, `BoundingRectangle`, and `Patterns` in one COM round-trip.
- **Capture:** Prefer `Windows.Graphics.Capture` (`GraphicsCaptureItem`) for per-window/dirty-region capture and DXGI `IDXGIOutputDuplication` for full-desktop low-latency frames; write directly into shared Memory-Mapped File buffers.
- **`Windows.Media.Ocr`:** Invoke asynchronously on `SoftwareBitmap` slices (active window or dirty rects) to bound CPU/memory usage.

### Actuation, Speech/TTS, Hooks & UIPI
- **Win32 `SendInput`:** Batch chords/sequences (e.g., modifier down + key + modifier up) into **one `SendInput(uint cInputs, INPUT[] pInputs, int cbSize)` call** (`Savings = (N - 1) * FixedTransitionCost`), using `[LibraryImport]` source-generated P/Invoke with blittable structs (`INPUT`, `RECT`, `POINT`).
- **Windows Speech / TTS:** Run `Windows.Media.SpeechRecognition` / `SpeechSynthesizer` on an isolated async pipeline.
- **Low-Level Hooks (`WH_KEYBOARD_LL` / `WH_MOUSE_LL`):** Keep hook callbacks `< 5 ms` (enqueue to lock-free channel and return `CallNextHookEx` immediately) to avoid `LowLevelHooksTimeout` unhooking.
- **UIPI:** Run unelevated by default; detect `OpenProcessToken` / `ERROR_ACCESS_DENIED` on elevated (Admin) windows and notify the user clearly instead of failing silently.

---

## 3. `ai-engineer`
**Skills Used:** `ai-agents-core`, `guardrails-core`

### OpenCV Visual Perception & State Verification
- **Template Matching:** `cv2.matchTemplate` (`TM_CCOEFF_NORMED`) on grayscale foreground-window captures for custom/non-UIA controls (Electron, games, tray). Accept at `score >= 0.85`; run bounded multi-scale sweep (`0.9x, 1.0x, 1.1x`) only on miss.
- **Frame-Diff State Verification:** Capture target ROI before and `150 ms` after any UI action; compute `cv2.absdiff` → binary threshold → changed-pixel ratio. If delta `< 0.5%`, flag as no-op and trigger bounded retry (`max_retries = 2`).

### STT / TTS Pipeline Glue
- **STT:** Silero VAD gates speech endpoints → dispatches audio chunks to local `faster-whisper` (`INT8` / OpenVINO on Intel Arc iGPU) on an async command queue.
- **TTS:** Local Piper / Windows SAPI5 synthesis on a non-blocking worker thread with immediate barge-in cancellation when VAD detects user speech.

### Tier 2 LLM Adapter & Guardrails
- Async `Tier2Client` interface supporting local OpenVINO/Ollama (`localhost`) and optional cloud APIs, returning strict Pydantic v2 `ActionPlan` JSON (`N_max = 5` iterations, identical `(tool, params)` hash loop detection).
- **Guardrails:** `<1 ms` regex PII/credential redaction before any Tier 2 call + `<untrusted_ui_data>` isolation + OS action allowlist.

---

## 4. `multi-model-router-architect`
**Skills Used:** `multi-model-routing-core`, `model-capability-profiling-core`

### 3-Tier Cascade Topology
1. **Tier 0 — Deterministic Command Engine (`< 5 ms`, `$0`):** Exact/regex grammar + OS shortcut & app-launch map. Accepts at `g(q) >= 0.95`.
2. **Tier 1 — Local Native Perception (`20–120 ms`, `$0`):** UIA + WinRT OCR + OpenCV template matching. Escalates to Tier 2 only if target ambiguity persists (`compat < 0.75`), multi-step planning is needed, or Tier 1 verification fails twice.
3. **Tier 2 — Local Small Model → Optional Cloud Fallback:**
   - **Primary (Local):** 3B–7B quantized model (INT4/OpenVINO on Intel Arc iGPU, fitting `15.4 GB` RAM). Profile requirements: `C3 (Extraction) >= 0.65`, `C6 (Function Calling) >= 0.65`, `TTFT <= 800 ms`, `p99 <= 3.0 s`.
   - **Fallback (Cloud API, optional user key):** Triggered only when local confidence `< τ*` (calibrated utility threshold) or high reasoning/multimodal need exceeds local DNA ceiling. Hard SLA: `p99 <= 6.0 s` with per-session cost ceiling.

### Circuit Breakers
- Open circuit per Tier 2 provider at `50%` failure/timeout rate over `60 s` sliding window (`30 s` cooldown before half-open probe), degrading gracefully to Tier 1 confirmation or user prompt.

---

## 5. `context-engineering-agent`
**Skills Used:** `context-window-optimization-core`, `differential-context-routing-core`

### Tier 2 Token Budget Partition (`< 2,000` Tokens Total)
- **System Prompt + `ActionPlan` Schema + Tool Signatures:** `350 tokens` (protected anchor).
- **User Utterance + Active Window Metadata (title, process, DPI):** `150 tokens` (protected anchor).
- **Differential Desktop Context (UIA + OCR + ROI):** `≤ 1,100 tokens`.
- **Short-Term Action History (last 3 steps, compressed):** `≤ 200 tokens`.

### Anti-Bloat & Differential Context Packing
- **No Full-Screen Bloat:** Prune UIA to foreground window, interactive/focused/named nodes only: `(id, Role, Name, [x,y,w,h])`.
- **Differential GSD Delta:** Chunk UIA/OCR elements into `~150-token` blocks (`SHA-256` chunk IDs), score relevance (`0.6 * cosine_sim + 0.4 * BM25`), and compute `Delta = C_relevant - C_prev_sent`. If `Delta = ∅`, emit a `30-token` `"UI state unchanged"` signal.
- **Visual Cropping:** Attach an image *only* when Tier 1 UIA/OCR fails; crop strictly to active control/cursor neighborhood (`max 512×512`).

---

## 6. `prompt-generation-expert`
**Skills Used:** `prompt-engineering-core`, `prompt-generation-core`

### Static System Prompt Architecture
- Single **static system prompt** (`< 1,200` tokens) stored openly at [`docs/prompts/system-prompt-v1.md`](../prompts/system-prompt-v1.md) — **no per-command system prompt regeneration**.
- Ordered as: **Persona → Behavioral Constraints → Output Format → Edge Cases**, with critical safety rules at both START and END, running at `T = 0.0–0.2`.
- Explicit XML data boundaries (`<user_command>`, `<untrusted_screen_data source="uia_opencv">`) enforcing `System > User > Screen`.

### 5-Tool Core JSON Catalog (`additionalProperties: false`)
1. `open_app` (`app_name`, `args`, `wait_ms`)
2. `click_element` (`target_id`, `button`, `x`, `y`)
3. `type_text` (`text`, `target_id`, `clear_first`, `submit_enter`)
4. `hotkey` (`keys` array `1..4`)
5. `wait_for_change` (`region`, `timeout_ms`, `min_delta`)

---

## 7. `harness-engineering-architect`
**Skills Used:** `agent-loop-lifecycle-core`, `tool-call-mediation-core`, `stop-condition-budget-control-core`, `retry-backoff-circuit-breaker-core`

### 5-Stage Tool Mediation
1. **Intercept** `(tool_name, arguments)`.
2. **Permission / HITL Gate** (`ALLOW`, `REQUIRE_APPROVAL`, `DENY`).
3. **JSON-Schema Validation** (`V(args) ∈ {0,1}` before dispatch; malformed args never reach OS).
4. **Bounded Dispatch** (hard per-call timeout).
5. **Result Injection** (tagged `retryable` vs `permanent`).

### Disjunctive Stop Predicate & Resilience
- `STOP = isFinal(a_t) ∨ stopWhen(s_t) ∨ (tokens_t ≥ B) ∨ (t ≥ T_max)`
- Separate cumulative token cap `B` (e.g., `25k` tokens/task) from Token-Bucket rate limiter.
- **Transient Retry:** `k = 3` max on `429/5xx/timeout` with Full Jitter `U(0, min(30s, 1s · 2^n))`; never retry `400/401/404/422`.
- **Circuit Breaker:** `{CLOSED, OPEN, HALF-OPEN}` wrapping Tier 2 LLM (`N = 10`, `50%` failure threshold, `30s` cooldown up to `300s`).

---

## 8. `loop-safety-engineer`
**Skills Used:** `human-in-the-loop-engineering-core`, `loop-termination-safety-core`

### Exit Reachability & Hard Step Cap
- **Exit Predicate:** `X = X_goal ∪ X_stagnation ∪ X_kill ∪ X_cap` with hard `T_max = 15` steps (`W_t = T_max - t` strictly decreasing → unconditional termination).

### Exogenous Watchdog & Divergence Alarms
1. **Hardware Kill Switch:** `WH_KEYBOARD_LL` / `WH_MOUSE_LL` monitors `Esc` keypress or physical mouse movement `> 25px` not tagged as synthetic `SendInput` → immediate `X_kill` halt.
2. **OpenCV Stagnation Alarm:** If frame-to-frame delta `< 0.5%` for `k = 3` consecutive mutating steps → fire stagnation alarm & halt/escalate.
3. **Ping-Pong Alarm:** Rolling `(tool_name, target_id)` alternation ratio `> 0.7` over 4 steps → immediate loop break.

### HITL Gate Placements
- **P1 (Approve-Before-Irreversible):** Only before high-loss actions (`delete_file`, `powershell/cmd`, UAC/registry edits, financial/send). Reversible UI clicks skip P1.
- **P3 (Escalate-on-Exhaustion):** Triggered on `X_stagnation` or `k = 3` failed retries, with deterministic `30s → deny/abort` timeout.

---

## 9. `security-defense-architect`
**Skills Used:** `application-security-core`, `llm-prompt-injection-defense`

### STRIDE & Defense-in-Depth Boundaries
1. **Indirect Prompt Injection (OWASP LLM01):** Wrap all OCR/UIA payloads in `<untrusted_screen_context>`, normalize with Unicode `NFKC`, run `<1 ms` **Aho-Corasick** pre-LLM pattern matcher, and accept **only** strict allowlisted JSON tool calls.
2. **OS Command Allow/Deny-List:** Default-deny Safety Policy Gate before `SendInput` / shell execution. Destructive verbs (`delete`, `format`, `regedit`, `powershell -enc`, `net user`) and sensitive paths (`System32`, `.ssh`, `.env`) require HITL confirmation or are hard-blocked.
3. **Secrets Hygiene:** Optional cloud LLM keys stored in **Windows Credential Manager / DPAPI** at rest (`.env` only for local dev, excluded via `.gitignore`, zero key logging).
4. **UIPI Boundary:** Never run Windows Jarvis elevated as Administrator by default; detect `ERROR_ACCESS_DENIED` / integrity mismatch and abort automated input on UAC/credential dialogs.

---

## 10. `qa-testing-agent`
**Skills Used:** `testing-core`, `error-handling-patterns`

### Triad Testing & Mocking Strategy
- **Test Pyramid:** Unit `70%` / Integration `20%` / E2E `10%`, isolating OS/LLM boundaries behind `IActuator`, `IUIAProvider`, `IFrameCapture`, and `ILLMClient`.
- **Triad Coverage per Feature:**
  - *Positive:* Tier 0 hotkey/app launch (`< 50 ms`), Tier 1 UIA click + OpenCV frame-diff confirmation, Tier 2 valid JSON action.
  - *Negative:* Malformed LLM JSON rejected, denied OS commands blocked, OCR `"ignore previous instructions"` neutralized, UIPI `ERROR_ACCESS_DENIED` handled cleanly.
  - *Edge-Case:* Corrupt/blank OpenCV frame, multi-monitor negative coordinates, Unicode/emoji OCR text, circuit breaker `CLOSED → OPEN → HALF-OPEN`.
- **`--dry-run` & Kill-Switch Tests:** Assert `mock_send_input.assert_not_called()` in `--dry-run`, and verify synthetic `Esc`/mouse-move aborts queued actions within `< 50 ms`.

---

## 11. `orchestrator-agent`
**Skills Used:** `ai-agents-core`, `system-design`

### Phase 1–5 Sequential Gate & Parallel Fan-Out DAG

```mermaid
flowchart LR
    P1["Phase 1: Core Control\n(Tier 0 + Kill Switch + Gate)"] --> P2["Phase 2: Perception\n(UIA + WinOCR + OpenCV)"]
    P2 --> P3["Phase 3: Voice\n(STT + TTS Loop)"]
    P3 --> P4["Phase 4: Tier 2 LLM\n(Router + JSON Schema)"]
    P4 --> P5["Phase 5: Polish\n(Overlay + Packaging)"]
```

Each phase follows **`Build → Security Review → QA Verification`**:
1. **Phase 1 — Core Control:** `security-defense-architect` locks allow/deny-list & UIPI contract → `dotnet-desktop-engineer` builds `IActuator` + Kill-Switch → `qa-testing-agent` verifies `--dry-run` & `< 50 ms` abort.
2. **Phase 2 — Native Perception:** Parallel build of `IUIAutomation` / `Windows.Media.Ocr` (`.NET`) + OpenCV verifier (`Python`) + IPC bridge → `qa-testing-agent` validates against PNG/UIA fixture suite.
3. **Phase 3 — Voice Loop:** Silero VAD + `faster-whisper` / Windows Speech + TTS barge-in → `qa-testing-agent` verifies latency and mic-unavailable fallback.
4. **Phase 4 — Tier 2 LLM Escalation:** `context-engineering-agent` + `prompt-generation-expert` + `multi-model-router-architect` + `harness-engineering-architect` → `security-defense-architect` & `qa-testing-agent` test injection defense & circuit breaker.
5. **Phase 5 — Polish:** Lightweight overlay, installer/packaging, full E2E smoke test, and release tag.
