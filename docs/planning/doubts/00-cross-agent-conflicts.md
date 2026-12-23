# Cross-Agent Conflicts & Doubts Index — Windows Jarvis

> **Status:** Resolved (All 10 Cross-Agent Conflicts Locked)  
> **Scope:** Top 10 cross-agent contradictions surfaced across all 25 specialist agents (`01`–`25`) after reviewing `README.md`, `02-selected-agents-and-skills.md`, `03-orchestrated-master-plan.md`, `docs/prompts/system-prompt-v1.md`, and each agent's plan.

---

## Top 10 Cross-Agent Conflicts to Resolve First

1. **Repo & Project Naming (`Agents 15, 16, 17, 21, 22, 23, 25`):** Plans disagree on `.NET` / `Python` folder and assembly names (`Jarvis.Domain` / `Jarvis.Host.Windows` / `jarvis_worker` vs `src/dotnet/Jarvis.*` / `src/python/jarvis_worker/` vs `Jarvis.Hud` / `jarvis_core`), and `.sln` vs `.slnx`.
   - **Resolution:** **Resolved.** Lock `Jarvis.sln` at repo root; `.NET 11` projects under `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); `Python 3.13` package under `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); tests under `tests/dotnet/` & `tests/python/`; generated code in `Generated/` / `generated/` excluded from doc/lint/clone gates.
2. **IPC Serialization & Single Source of Truth (`Agents 01, 11, 17, 22`):** `01` & `11` leave Named Pipe wire format open (`Protobuf` vs `MessagePack`), `17` assumes `JSON Schema` (`schemas/ipc/*.schema.json`) as canonical IDL, and `22` needs an IDL/method convention to link cross-process call-graph edges.
   - **Resolution:** **Resolved.** Lock **Named Pipe (`\\.\pipe\WindowsJarvis.Control.v1`) with Protobuf (`.proto` in `schemas/ipc/`)** as single source of truth for `.NET` & `Python` DTOs + `ast_call_graph` IPC edge linking; use dedicated **`EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`)** for MMF frame-readiness.
3. **Tool Catalog & Schema Mismatch (`Agents 03, 05, 06, 10, 12, 13`):**
   - `03` (`ActionStep`) uses `click, double_click, scroll, wait, abort` with `x, y` (`ge=0`).
   - `system-prompt-v1.md` uses `open_app, click_element(target_id), type_text(clear_first, submit_enter), hotkey(13 keys), wait_for_change, done(success: bool)` in `{"tool","args","confidence","reason"}`.
   - `06` uses `element_id, fallback_coords, clear_existing, press_enter, 23 hotkey keys, done(status)`.
   - `13` mentions `tool ∈ {6 tools}`.
   - `03` & `06` block negative coordinates (`ge=0`), conflicting with multi-monitor negative `x/y` tested by `10` and supported by `01`/`02`.
   - **Resolution:** **Resolved.** Lock [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md) (`open_app`, `click_element(target_id)`, `type_text(clear_first, submit_enter)`, `hotkey`, `wait_for_change`, `done(success: bool)`, outer `{"tool","args","confidence","reason"}`), updated to allow negative multi-monitor `x/y` (`-32768..32767`) and extended hotkeys (`f4, c, v, x, z, a, s, r, l`). Align `03`, `06`, `10`, `12`, `13` to this canonical schema.
4. **System Prompt Token Budget Conflict (`Agents 05, 06`):** `05` hard-caps `system_tokens <= 350` inside an `1,800`-token ceiling, while `06` & `03-master-plan.md` allow `< 1,200` tokens for `system-prompt-v1.md` + tool catalog.
   - **Resolution:** **Resolved.** Raise `ContextBundle.system_tokens` ceiling in `05` to **`600 tokens`** (matching `system-prompt-v1.md`'s ~450 tokens) inside the `2,000`-token total budget.
5. **UI Framework Choice (`Agents 02, 14`):** `WinUI 3 (WindowsAppSDK unpackaged)` vs `WPF` (`AllowsTransparency="True"`) vs `DirectComposition/WebView2` for the click-through HUD overlay, virtual cursor, and HITL modal.
   - **Resolution:** **Resolved.** Lock **WPF (`net11.0-windows10.0.26100.0`)** with `AllowsTransparency="True"` + `WS_EX_TRANSPARENT | WS_EX_LAYERED | WS_EX_NOACTIVATE` (zero external Windows App SDK Runtime dependency for Portable ZIP).
6. **Primary Voice Pipeline Owner & Hinglish Support (`Agents 02, 03, 25`):** `02` treats WinRT `SpeechRecognizer`/`SpeechSynthesizer` as primary; `03` treats Python `Silero VAD + faster-whisper + Piper` as primary (using English-only models); `25` needs `hi-Latn`/`hi-IN`/`en-IN` Hinglish support.
   - **Resolution:** **Resolved.** Lock **Python (`Silero VAD + faster-whisper` INT8 multilingual `small`/`base` + `Piper TTS`)** as primary voice pipeline, with `.NET` SAPI5 `SpeechSynthesizer` as fallback (`hi-IN` → `en-IN` → `en-US` when `hi-IN` SAPI5 pack is absent, as verified on host).
7. **Tier 1 & Tier 2 Runtime Architecture (`Agents 01, 03, 04`):**
   - `README.md` / `01` / `03-master-plan.md` say **Tier 1 is Zero-LLM**, while `04` §1 describes Tier 1 as a `0.5B–1.5B INT4` small model.
   - `01` puts Tier 0 in Python in one section yet claims Tier 0 survives a Python crash in another.
   - `04` uses `OpenVINO` vs `Ollama` for Tier 2A, and leaves `10%` Shadow-Mode SPRT + idle model unload policy open on `15.4 GB` RAM.
   - **Resolution:** **Resolved.** Tier 0 (`< 50 ms`) lives in **`.NET 11` (`Jarvis.Application`)**; Tier 1 (`50–300 ms`) is **strictly Zero-LLM** (UIA + WinRT OCR + OpenCV); Tier 2A uses **`openvino-genai` (Intel Arc iGPU) primary** + optional **Ollama** adapter; **Tier 2B Cloud API is hard-disabled by default** (`CB[local] == OPEN` → `human_fallback` unless user opts in via DPAPI/Credential Manager); `10%` Shadow SPRT disabled by default; idle-unload Tier 2A after `5 min`.
8. **Resilience & Budget Constants (`Agents 07, 09, 10`):** Stock budget `B` (`60k` vs `25k`), CB window `N` (`20` vs `10`), `HALF-OPEN` probes (`1` vs `3`), and backoff cap (`16s` vs `30s`) differ across plans.
   - **Resolution:** **Resolved.** Lock `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`, and drop redundant quadratic history compaction. Tier 0/1 use lightweight `.NET` Policy Gate + `V(args)`; Python owns LLM HTTP/retry/CB.
9. **Kill Switch vs HITL Modal & Prompt Injection Handling (`Agents 02, 08, 09, 10, 14`):**
   - Moving the mouse to click `"Approve Action"` in `14`'s HITL modal will trip `08`'s `> 25 px` global mouse kill switch unless scoped/paused.
   - `Esc` is both global `X_kill` (`08`) and modal `Deny` (`14`).
   - `09`'s Aho-Corasick pre-filter says both `Escalate/Abort` and `[REDACTED_UNTRUSTED_INJECTION]` (while `06` expects the LLM to read & summarize an injected email).
   - **Resolution:** **Resolved.** Mouse kill switch uses `LLMHF_INJECTED` + DPI-scaled `25 DIP` cumulative delta over `100 ms` and **pauses** `TaskSaga`; global `> 25 DIP` mouse hook is **suspended/scoped** while HITL Modal is open (`Esc` = Deny inside modal). Aho-Corasick match **redacts** `[REDACTED_UNTRUSTED_INJECTION]` + logs; sensitive windows (KeePass/1Password/Winlogon) block **all** perception + input.
10. **DAG Coverage & CI Hardware Reality (`Agents 10, 11, 12, 15, 18, 19, 20, 22, 23, 24`):**
    - `11` (`orchestrator-agent`) only models **11 agents** in its Phase 1–5 DAG, leaving Agents **12–25** unplaced.
    - `windows-latest` GitHub runners lack Intel Arc iGPUs, interactive desktops (for `WH_KEYBOARD_LL`/`WH_MOUSE_LL`/DXGI/WGC), and `4–8h` soak capacity, and `.NET 11.0.101` compatibility with `WindowsAppSDK`, `Stryker.NET`, and Roslyn security analyzers needs confirmation.
    - **Resolution:** **Resolved.** Integrate Agents `12–25` into `11`'s Phase 1–5 DAG (`solution-architect` IPC Schema as sequential pre-gate before `P2_BUILD`; isolated git worktrees for parallel `Build`). Partition CI: `windows-latest` runs unit/contract/static/SCA/SAST/docs/replay-first gates (`Stryker.NET`/`mutmut` advisory in Phase 1 if `.NET 11` unsupported); local/self-hosted Windows 11 hardware runs hook/DXGI/WGC/Intel Arc/`4–8h` soak tests.

---

## Individual Agent Doubt Files (`01`–`25`)

| # | Agent | Doubt File |
|:---|:---|:---|
| 01 | `solution-architect` | [01-solution-architect-doubts.md](01-solution-architect-doubts.md) |
| 02 | `dotnet-desktop-engineer` | [02-dotnet-desktop-engineer-doubts.md](02-dotnet-desktop-engineer-doubts.md) |
| 03 | `ai-engineer` | [03-ai-engineer-doubts.md](03-ai-engineer-doubts.md) |
| 04 | `multi-model-router-architect` | [04-multi-model-router-architect-doubts.md](04-multi-model-router-architect-doubts.md) |
| 05 | `context-engineering-agent` | [05-context-engineering-agent-doubts.md](05-context-engineering-agent-doubts.md) |
| 06 | `prompt-generation-expert` | [06-prompt-generation-expert-doubts.md](06-prompt-generation-expert-doubts.md) |
| 07 | `harness-engineering-architect` | [07-harness-engineering-architect-doubts.md](07-harness-engineering-architect-doubts.md) |
| 08 | `loop-safety-engineer` | [08-loop-safety-engineer-doubts.md](08-loop-safety-engineer-doubts.md) |
| 09 | `security-defense-architect` | [09-security-defense-architect-doubts.md](09-security-defense-architect-doubts.md) |
| 10 | `qa-testing-agent` | [10-qa-testing-agent-doubts.md](10-qa-testing-agent-doubts.md) |
| 11 | `orchestrator-agent` | [11-orchestrator-agent-doubts.md](11-orchestrator-agent-doubts.md) |
| 12 | `harness-evaluation-engineer` | [12-harness-evaluation-engineer-doubts.md](12-harness-evaluation-engineer-doubts.md) |
| 13 | `site-reliability-engineer` | [13-site-reliability-engineer-doubts.md](13-site-reliability-engineer-doubts.md) |
| 14 | `ui-ux-designer` | [14-ui-ux-designer-doubts.md](14-ui-ux-designer-doubts.md) |
| 15 | `devops-engineer` | [15-devops-engineer-doubts.md](15-devops-engineer-doubts.md) |
| 16 | `static-analysis-engineer` | [16-static-analysis-engineer-doubts.md](16-static-analysis-engineer-doubts.md) |
| 17 | `code-duplication-analyst` | [17-code-duplication-analyst-doubts.md](17-code-duplication-analyst-doubts.md) |
| 18 | `dependency-vulnerability-analyst` | [18-dependency-vulnerability-analyst-doubts.md](18-dependency-vulnerability-analyst-doubts.md) |
| 19 | `performance-testing-engineer` | [19-performance-testing-engineer-doubts.md](19-performance-testing-engineer-doubts.md) |
| 20 | `production-readiness-reviewer` | [20-production-readiness-reviewer-doubts.md](20-production-readiness-reviewer-doubts.md) |
| 21 | `sast-engineer` | [21-sast-engineer-doubts.md](21-sast-engineer-doubts.md) |
| 22 | `ast-graph-engineer` | [22-ast-graph-engineer-doubts.md](22-ast-graph-engineer-doubts.md) |
| 23 | `architecture-conformance-auditor` | [23-architecture-conformance-auditor-doubts.md](23-architecture-conformance-auditor-doubts.md) |
| 24 | `technical-writer-agent` | [24-technical-writer-agent-doubts.md](24-technical-writer-agent-doubts.md) |
| 25 | `i18n-l10n-engineer` | [25-i18n-l10n-engineer-doubts.md](25-i18n-l10n-engineer-doubts.md) |
