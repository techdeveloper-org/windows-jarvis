# Agent 11 HLD & LLD: `orchestrator-agent`

> **Agent:** `11` (`orchestrator-agent`)  
> **Domain:** `Core Orchestration` — Multi-Agent Execution DAG, Worktree Isolation, Handoff Contracts, Phase-Gate Verification, Rollback Routing  
> **Status:** Locked Design (HLD + LLD)  
> **Source Plans & Resolutions:** [`11-orchestrator-agent-plan.md`](../../planning/agents/11-orchestrator-agent-plan.md), [`11-orchestrator-agent-doubts.md`](../../planning/doubts/11-orchestrator-agent-doubts.md), [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership & Strict Scope Boundary
`orchestrator-agent` (`11`) owns the end-to-end **25-agent Phase 1–5 execution DAG**, isolated worktree dispatch, inter-agent handoff contract enforcement, phase-gate Definition-of-Done (DoD) verification (`git diff --stat` ground-truth checks + CI/hardware gate aggregation), and failure/rollback routing.

`orchestrator-agent` **MUST NOT**:
- Write application code (`.NET 11` or `Python 3.13`), UI XAML, security policies, or test suites.
- Bypass sequential security, static-analysis, or QA gates, or advance a phase when any `100%` critical file is missing or any gate reports a `BLOCKER`.

### 1.2 Locked Cross-Agent & Doubt Resolutions Enforced

| Decision ID | Locked Resolution Enforced by Orchestrator |
|:---|:---|
| **D1 — Repo & Project Layout** | `Jarvis.sln` at repo root; `.NET 11` projects in `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); `Python 3.13` package in `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); tests in `tests/dotnet/` & `tests/python/`; `Generated/` & `generated/` excluded from doc/lint/clone gates. |
| **D2 — IPC Single Source of Truth** | **Protobuf over Named Pipe** (`\\.\pipe\WindowsJarvis.Control.v1`, `.proto` in `schemas/ipc/`) as single source of truth for `.NET`/`Python` DTOs and `ast_call_graph` IPC edge linking; dedicated **`EventWaitHandle`** (`Local\WindowsJarvis.FrameEvent.v1`) for MMF frame-readiness. |
| **D3 — Phase 2 Pre-Gate** | `solution-architect` (`01`) produces `schemas/ipc/*.proto` in a **sequential pre-gate (`P2_PRE`) before `P2_BUILD`** so `02` (`dotnet-desktop-engineer`) and `03` (`ai-engineer`) never code against drifting IPC contracts. |
| **D4 — Isolated Git Worktrees** | Every parallel `Build` agent executes in an **isolated git worktree & branch** (`wt/p{phase}-agent-{id}-{slug}`), verified per-agent before sequential merge into the phase integration branch. |
| **D5 — Canonical Tool Schema** | [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md) (`open_app`, `click_element(target_id)`, `type_text(clear_first, submit_enter)`, `hotkey`, `wait_for_change`, `done(success: bool)`, outer `{"tool","args","confidence","reason"}`), supporting negative multi-monitor `x/y` (`-32768..32767`) and extended hotkeys (`f4, c, v, x, z, a, s, r, l`). |
| **D6 — Context & Prompt Budget** | `ContextBundle.system_tokens <= 600` inside `2,000`-token total budget (`05`, `06`). |
| **D7 — UI Framework** | **WPF (`net11.0-windows10.0.26100.0`)** with `AllowsTransparency="True"` + `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE` (zero Windows App SDK Runtime dependency for Portable ZIP). |
| **D8 — Voice & Hinglish** | **Python (`Silero VAD + faster-whisper` INT8 multilingual `small`/`base` + `Piper TTS`)** primary; `.NET` SAPI5 fallback (`hi-IN` → `en-IN` → `en-US`). |
| **D9 — Tier 0/1/2 & Resilience** | Tier 0 (`<50 ms`) in `.NET 11` (`Jarvis.Application`); Tier 1 (`50–300 ms`) strictly Zero-LLM (UIA + WinRT OCR + OpenCV); Tier 2A `openvino-genai` (Intel Arc iGPU) primary + optional Ollama adapter (idle-unload `5 min`); Tier 2B Cloud hard-disabled by default; `10%` Shadow SPRT disabled by default; `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`. |
| **D10 — Kill Switch, HITL & CI Split** | Mouse kill switch uses `LLMHF_INJECTED` + `25 DIP` / `100 ms` and **pauses** `TaskSaga`; global `>25 DIP` mouse hook suspended/scoped while HITL modal is open (`Esc` = Deny inside modal); Aho-Corasick match redacts `[REDACTED_UNTRUSTED_INJECTION]`; sensitive windows block all perception + input. CI partitioned: `windows-latest` (unit/contract/static/SCA/SAST/docs/replay-first; `Stryker.NET`/`mutmut` advisory in P1 if `.NET 11` unsupported) vs self-hosted Win11 hardware (hooks/DXGI/WGC/Intel Arc/`4–8h` soak). |

---

## 2. High-Level Design (HLD)

### 2.1 Full 25-Agent Phase 1–5 Execution DAG

All **25** specialist agents (`01`–`25`) are placed into deterministic Phase 1–5 nodes:
- **Sequential Pre-Gates:** `P1_SEC` (`09` locks Allow/Deny-List & UIPI contract before P1 Build); `P2_PRE` (`01` locks `schemas/ipc/*.proto` & MMF contract before P2 Build); `P5_UX_PRE` (`14` locks WPF XAML `ResourceDictionary` tokens & HITL/HUD specs before P5 Build).
- **Parallel Build Fan-Outs (Isolated Git Worktrees):** Independent implementation agents run concurrently in dedicated worktrees and merge sequentially post-check.
- **Sequential Quality, Observability, Eval & Release Gates:**
  - **Phase 1+ CI Quality Gate (`P{n}_CI_QUAL`):** `16` (`static-analysis-engineer`), `17` (`code-duplication-analyst`), `18` (`dependency-vulnerability-analyst`), `21` (`sast-engineer`), `22` (`ast-graph-engineer`), `23` (`architecture-conformance-auditor`).
  - **Phase 2–4 Observability & Soak Gate (`P{n}_OBS`):** `13` (`site-reliability-engineer`), `19` (`performance-testing-engineer`).
  - **Phase 4 Eval Gate (`P4_EVAL`):** `12` (`harness-evaluation-engineer`).
  - **Phase 5 UX, Packaging, PRR, Docs & i18n Gates:** `14` (`ui-ux-designer`), `15` (`devops-engineer`), `20` (`production-readiness-reviewer`), `24` (`technical-writer-agent`), `25` (`i18n-l10n-engineer`).

```mermaid
flowchart TD
    P0["Phase 0: Architecture & Blueprint (DONE)<br/>01 solution-architect + 25 agent plans + 10 conflict resolutions"] --> P1_SEC

    subgraph PHASE1 ["Phase 1: Core Control (Tier 0 + Kill Switch + Safety Gate + Repo Scaffold)"]
        P1_SEC["PRE-GATE: 09 security-defense-architect<br/>Lock Allow/Deny-List, Sensitive-Window Block & UIPI"] --> P1_BUILD
        P1_BUILD["PARALLEL WORKTREES (P1_BUILD):<br/>02 dotnet-desktop-engineer (Jarvis.sln, IActuator, Hooks, PolicyGate)<br/>|| 08 loop-safety-engineer (KillSwitch 25 DIP/100ms, TaskSaga Pause, T_max=15)<br/>|| 04 multi-model-router-architect (Tier 0 .NET Grammar + pyproject.toml)<br/>|| 15 devops-engineer (CI Workflow: windows-latest + self-hosted)"] --> P1_MERGE
        P1_MERGE["Sequential Worktree Merge + git diff --stat"] --> P1_QUAL
        P1_QUAL["CI QUALITY GATE: 16, 17, 18, 21, 22, 23"] --> P1_QA
        P1_QA["QA GATE 1: 10 qa-testing-agent<br/>--dry-run & <50ms Esc/25-DIP Kill-Switch"]
    end

    P1_QA -->|"GATE 1 PASS"| P2_PRE

    subgraph PHASE2 ["Phase 2: Native Perception & Protobuf IPC"]
        P2_PRE["PRE-GATE (SEQUENTIAL): 01 solution-architect<br/>Lock schemas/ipc/*.proto + NamedPipe + FrameEvent MMF"] --> P2_BUILD
        P2_BUILD["PARALLEL WORKTREES (P2_BUILD):<br/>02 dotnet-desktop-engineer (NamedPipe Server, MMF, UIA STA, WGC/DXGI, WinOCR)<br/>|| 03 ai-engineer (Python Protobuf Client, MMF Reader, OpenCV Match + Frame-Diff)"] --> P2_MERGE
        P2_MERGE["Sequential Worktree Merge + Protobuf Codegen"] --> P2_SEC
        P2_SEC["SECURITY GATE: 09 security-defense-architect<br/>Named Pipe ACL & MMF Bounds"] --> P2_QUAL
        P2_QUAL["CI QUALITY + OBS/PERF GATE:<br/>16, 17, 18, 21, 22, 23 + 13 SRE (OTel) + 19 Perf"] --> P2_QA
        P2_QA["QA GATE 2: 10 qa-testing-agent<br/>OpenCV PNG, Negative Multi-Monitor & FakeUia Fixtures"]
    end

    P2_QA -->|"GATE 2 PASS"| P3_BUILD

    subgraph PHASE3 ["Phase 3: Voice Loop (VAD + Multilingual STT + Piper TTS + SAPI5 Fallback)"]
        P3_BUILD["PARALLEL WORKTREES (P3_BUILD):<br/>03 ai-engineer (Silero VAD + faster-whisper INT8 small/base + Piper TTS)<br/>|| 02 dotnet-desktop-engineer (Audio Capture/Playback + SAPI5 hi-IN->en-IN->en-US Fallback)<br/>|| 25 i18n-l10n-engineer (Hinglish hi-Latn/hi-IN/en-IN Lexicon & Prompts)"] --> P3_MERGE
        P3_MERGE["Sequential Worktree Merge"] --> P3_SEC
        P3_SEC["SECURITY GATE: 09 security-defense-architect<br/>Local Audio Privacy & No-PII Logs"] --> P3_QUAL
        P3_QUAL["CI QUALITY + OBS/PERF GATE:<br/>16, 17, 18, 21, 22, 23 + 13 SRE + 19 Voice Latency"] --> P3_QA
        P3_QA["QA GATE 3: 10 qa-testing-agent<br/>Voice Latency, Barge-In & Mic-Unavailable Fallback"]
    end

    P3_QA -->|"GATE 3 PASS"| P4_BUILD

    subgraph PHASE4 ["Phase 4: Tier 2 LLM Escalation, Context Packer & Guardrails"]
        P4_BUILD["PARALLEL WORKTREES (P4_BUILD):<br/>05 context-engineering-agent (<2k Token Packer, system_tokens<=600, <=512x512 ROI)<br/>|| 06 prompt-generation-expert (system-prompt-v1.md + 6-Tool JSON Schema)<br/>|| 04 multi-model-router-architect (openvino-genai Arc iGPU + Ollama + 5min Unload)<br/>|| 07 harness-engineering-architect (5-Stage Mediation, B=25k, N=10 CB, 3 Probes, 30s Backoff)"] --> P4_MERGE
        P4_MERGE["Sequential Worktree Merge"] --> P4_SEC
        P4_SEC["SECURITY GATE: 09 security-defense-architect<br/>NFKC + Aho-Corasick Redaction + DPAPI Opt-In + Schema"] --> P4_QUAL
        P4_QUAL["CI QUALITY + OBS/PERF + EVAL GATE:<br/>16, 17, 18, 21, 22, 23 + 13 SRE + 19 Soak + 12 harness-evaluation-engineer"] --> P4_QA
        P4_QA["QA GATE 4: 10 qa-testing-agent<br/>Injection Redaction, CB Trip & Backoff"]
    end

    P4_QA -->|"GATE 4 PASS"| P5_UX_PRE

    subgraph PHASE5 ["Phase 5: WPF HUD/HITL, Packaging, Docs, i18n & PRR"]
        P5_UX_PRE["PRE-GATE (SEQUENTIAL): 14 ui-ux-designer<br/>Lock WPF XAML ResourceDictionary Tokens & HUD/HITL Specs"] --> P5_BUILD
        P5_BUILD["PARALLEL WORKTREES (P5_BUILD):<br/>02 dotnet-desktop-engineer (WPF Click-Through HUD & Tray)<br/>|| 08 loop-safety-engineer (HITL Modal + Scoped Mouse Hook Pause)<br/>|| 15 devops-engineer (release.yml, Portable ZIP, MSIX Packaging)<br/>|| 24 technical-writer-agent (User/Ops/Architecture Docs)<br/>|| 25 i18n-l10n-engineer (Localized WPF Strings & Hinglish Voice Pack)"] --> P5_MERGE
        P5_MERGE["Sequential Worktree Merge"] --> P5_SEC
        P5_SEC["SECURITY GATE: 09 security-defense-architect<br/>Final Manifest, Signing & Secret Scan"] --> P5_QUAL
        P5_QUAL["CI QUALITY + PRR GATE:<br/>16, 17, 18, 21, 22, 23 + 13 SRE + 19 Final Perf + 20 production-readiness-reviewer"] --> P5_QA
        P5_QA["QA GATE 5: 10 qa-testing-agent<br/>Full E2E Smoke + Regression Suite (CI + Self-Hosted Win11)"]
    end

    P5_QA -->|"GATE 5 PASS + Ground-Truth Git Diff Check"| DONE["Release Tag"]
```

### 2.2 Complete 25-Agent Handoff Contract Matrix

| # | Agent | Phase(s) | Consumes (Input Contract) | Produces (Output Deliverable) | Strict Scope Boundary (`MUST NOT DO`) |
|:---|:---|:---|:---|:---|:---|
| 01 | `solution-architect` | P0, P2 Pre | Hardware constraints (`15.4 GB` RAM, Win11), requirements | Hexagonal ports, `schemas/ipc/*.proto`, MMF `FrameEvent` contract, ADRs | Implement Win32 P/Invoke, OpenCV, or LLM prompts |
| 02 | `dotnet-desktop-engineer` | P1, P2, P3, P5 | Port contracts, UIPI spec, `.proto` contract, `14` XAML tokens | `.NET 11` host (`Jarvis.*`), hooks, UIA STA, WGC/DXGI, WinOCR, Pipe server, SAPI5 fallback, WPF HUD | Implement Python OpenCV, LLM routing, or prompts |
| 03 | `ai-engineer` | P2, P3 | `.proto` & MMF contracts, `25` Hinglish spec | `src/python/jarvis_worker/` (OpenCV, Silero VAD + `faster-whisper` INT8 + Piper TTS, `Tier2Client`) | Touch `.NET` Win32 APIs, `SendInput`, or hooks |
| 04 | `multi-model-router-architect` | P1, P4 | Tier 0/1/2 latency & confidence thresholds | `.NET` Tier 0 grammar, `openvino-genai` Arc iGPU + Ollama cascade, `5 min` idle-unload | Implement low-level OCR/OpenCV or prompts |
| 05 | `context-engineering-agent` | P4 | UIA/OCR tree, action history, `system_tokens <= 600` | `<2,000`-token differential `ContextBundle` packer, `<=512x512` ROI cropper | Modify LLM routing thresholds or tool schemas |
| 06 | `prompt-generation-expert` | P4 | Context schema, canonical 6-tool spec | Static `system-prompt-v1.md`, JSON Schemas (`additionalProperties: false`, negative `x/y`) | Implement runtime loop, retries, or OS actuation |
| 07 | `harness-engineering-architect` | P4 | Tool schemas, resilience constants (`B=25k, N=10, 3 probes, 30s`) | 5-stage tool mediation, token budget caps, Full-Jitter retry, Circuit Breaker | Implement OS kill-switch hooks or security policy |
| 08 | `loop-safety-engineer` | P1, P5 | Hook events, OpenCV delta stream, `14` HITL spec | `Esc` + `25 DIP/100ms` mouse kill switch (`<50ms`), `TaskSaga` pause, `T_max=15`, HITL logic | Implement LLM prompts or Win32 capture/OCR |
| 09 | `security-defense-architect` | P1–P5 Sec | Architecture, IPC/MMF/tool boundaries, manifests | STRIDE, UIPI guard, sensitive-window block, `NFKC` + Aho-Corasick redaction, DPAPI opt-in, Pipe ACLs | Write feature business logic or QA test suites |
| 10 | `qa-testing-agent` | P1–P5 QA | Target file list, contracts, security spec | 70/20/10 Triad tests, DI mocks, PNG/FakeUia fixtures, `--dry-run` & `<50ms` harness | Modify production business logic or deploy builds |
| 11 | `orchestrator-agent` | P1–P5 | Phase plans, worktree diffs, gate verdicts | Phase dispatch manifests, worktree merge plan, gate verdicts, rollback routing | Write app code, UI, security rules, or tests |
| 12 | `harness-evaluation-engineer` | P4 | `ActionPlan` harness, `system-prompt-v1.md`, golden tasks | Offline/replay-first LLM eval suite, accuracy/latency scorecards | Modify production router or prompt text directly |
| 13 | `site-reliability-engineer` | P2–P5 | `.NET` & `Python` telemetry emitters | OTel traces/metrics/logs schema, SLO burn-rate alerts, `4–8h` soak health checks | Write feature actuation or perception code |
| 14 | `ui-ux-designer` | P5 Pre | WPF `net11.0-windows10.0.26100.0` constraints, HITL/HUD flows | WPF XAML `ResourceDictionary` tokens, click-through HUD & HITL modal specs | Implement C# code-behind or hook logic |
| 15 | `devops-engineer` | P1, P5 | `Jarvis.sln`, `pyproject.toml`, CI/hardware partition spec | GitHub Actions CI (`windows-latest` + self-hosted), `release.yml`, Portable ZIP, MSIX | Modify application domain logic |
| 16 | `static-analysis-engineer` | P1–P5 CI | `.NET 11` & `Python 3.13` source (excluding `Generated/`) | Roslyn/Ruff/Mypy/Pyright gate config & zero-warning enforcement | Suppress rules without architectural sign-off |
| 17 | `code-duplication-analyst` | P1–P5 CI | Source trees (excluding `Generated/`) | Clone detection thresholds & duplicate-block findings | Refactor application code directly |
| 18 | `dependency-vulnerability-analyst` | P1–P5 CI | NuGet lockfiles, `pyproject.toml`/uv lock, SBOM | CVE/license scan verdicts & pinned dependency policy | Override security blocks without `09` sign-off |
| 19 | `performance-testing-engineer` | P2–P5 | Latency SLOs (`<50ms` Tier 0, `50–300ms` Tier 1, `15.4 GB` RAM) | Benchmark & `4–8h` soak reports (memory RSS, GPU/CPU, p95/p99 latency) | Alter runtime algorithms directly |
| 20 | `production-readiness-reviewer` | P5 | P1–P4 gate logs, SRE SLOs, `09` security sign-off | Final PRR checklist & go/no-go release verdict | Waive `BLOCKER` defects |
| 21 | `sast-engineer` | P1–P5 CI | `.NET` & `Python` source | Semgrep/Bandit/Security-analyzer SAST scan verdicts | Disable SAST rules |
| 22 | `ast-graph-engineer` | P1–P5 CI | `.proto` contracts, `.NET` & `Python` ASTs | Cross-process `ast_call_graph` with Protobuf IPC edge linking | Modify business logic |
| 23 | `architecture-conformance-auditor` | P1–P5 CI | Hexagonal layer rules (`Domain -> Application -> Adapters -> Host`) | Layer-dependency & boundary conformance report | Edit source files |
| 24 | `technical-writer-agent` | P5 | ADRs, `.proto`, `system-prompt-v1.md`, `release.yml` | User guide, operator runbook, architecture & troubleshooting docs | Invent undocumented runtime behavior |
| 25 | `i18n-l10n-engineer` | P3, P5 | Voice & WPF UI string catalogs | `hi-Latn`/`hi-IN`/`en-IN` Hinglish voice lexicon & localized WPF `.resx` resources | Change core English tool schema keys |

### 2.3 Orchestration Non-Functional Requirements (NFRs & SLOs)

| Metric | Target / Bound | Enforcement Mechanism |
|:---|:---|:---|
| **Context Window Utilization** | `<= 65%` per subagent dispatch | Isolated phase/agent dispatch; inject only scoped blueprint & contract sections |
| **Transient Retry Cap** | `max_retries = 2` | Exponential backoff on git/CI/tool transient errors; `0` blind retries on contract failures |
| **Critical File Presence** | `100%` of phase critical files; `>= 80%` total manifest | Ground-truth `git diff --stat` check before `GATE N PASS` |
| **Worktree Isolation** | `1` worktree per parallel Build agent | Zero shared working-tree writes during `P{n}_BUILD` |
| **Hardware/CI Partitioning** | `100%` unit/static/SAST in `windows-latest`; `100%` hook/DXGI/Arc/soak on self-hosted Win11 | CI matrix routing; `Stryker.NET`/`mutmut` advisory in P1 if `.NET 11` unsupported |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Phase-Gate & Critical-File Manifest Schema

The orchestrator tracks phase execution using a deterministic JSON/YAML state manifest (`orchestration-state.json`):

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "JarvisPhaseManifest",
  "type": "object",
  "required": ["phase_id", "pre_gates", "parallel_build_worktrees", "post_gates", "critical_files", "min_manifest_ratio"],
  "properties": {
    "phase_id": { "enum": ["P1", "P2", "P3", "P4", "P5"] },
    "pre_gates": { "type": "array", "items": { "type": "string" } },
    "parallel_build_worktrees": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["agent_id", "branch", "worktree_path", "owned_paths", "verify_cmd"],
        "properties": {
          "agent_id": { "type": "string" },
          "branch": { "type": "string", "pattern": "^wt/p[1-5]-agent-[0-9]{2}-[a-z0-9-]+$" },
          "worktree_path": { "type": "string" },
          "owned_paths": { "type": "array", "items": { "type": "string" } },
          "verify_cmd": { "type": "string" }
        }
      }
    },
    "post_gates": { "type": "array", "items": { "type": "string" } },
    "critical_files": { "type": "array", "items": { "type": "string" } },
    "min_manifest_ratio": { "type": "number", "const": 0.80 }
  }
}
```

#### Locked `100%` Critical Files Per Phase

| Phase | Sequential Pre-Gate | `100%` Critical Files (Zero Tolerance if Missing) |
|:---|:---|:---|
| **Phase 1** | `09` (`P1_SEC`) | `Jarvis.sln`, `src/dotnet/Jarvis.Domain/`, `src/dotnet/Jarvis.Application/` (`IActuator`, `PolicyGate`, `KillSwitch`), `pyproject.toml`, `.github/workflows/ci.yml` |
| **Phase 2** | `01` (`P2_PRE`) | `schemas/ipc/*.proto`, `src/dotnet/Jarvis.Adapters.Ipc/` (NamedPipe + MMF `FrameEvent`), `src/dotnet/Jarvis.Adapters.Windows/` (UIA/WGC/WinOCR), `src/python/jarvis_worker/adapters/` (Protobuf + OpenCV) |
| **Phase 3** | *(Gate 2 Pass)* | `src/python/jarvis_worker/adapters/voice/` (Silero VAD + `faster-whisper` + Piper), `src/dotnet/Jarvis.Adapters.Windows/` (Audio + SAPI5 fallback), `i18n` Hinglish lexicon |
| **Phase 4** | *(Gate 3 Pass)* | `docs/prompts/system-prompt-v1.md`, `FrugalCascadeRouter` (`openvino-genai` + Ollama), `ActionPlan` 5-stage mediation harness (`B=25000`, `N=10`, `3` probes, `30s` backoff), `ContextBundle` packer (`system_tokens<=600`) |
| **Phase 5** | `14` (`P5_UX_PRE`) | WPF XAML `ResourceDictionary` + HUD/Tray (`Jarvis.Host.Windows`), HITL Modal + scoped hook pause, `.github/workflows/release.yml`, `20` PRR sign-off report |

### 3.2 Handoff Payload Contracts (Orchestrator ↔ Specialist Agents)

Every agent invocation uses a typed **Dispatch Payload** and must return a **Completion Receipt**:

```json
{
  "dispatch": {
    "phase_id": "P2",
    "stage": "P2_BUILD",
    "agent_id": "02",
    "worktree_path": "../wt-p2-02-dotnet",
    "branch": "wt/p2-agent-02-dotnet",
    "locked_inputs": ["schemas/ipc/control.proto", "schemas/ipc/frame.proto"],
    "owned_paths": ["src/dotnet/Jarvis.Adapters.Ipc/**", "src/dotnet/Jarvis.Adapters.Windows/**"],
    "forbidden_paths": ["src/python/**", "schemas/ipc/**"]
  },
  "receipt": {
    "status": "COMPLETE | BLOCKED | FAILED",
    "changed_files": ["..."],
    "local_verify_passed": true,
    "blockers": []
  }
}
```

### 3.3 Worktree Lifecycle & Phase-Gate Verification Rules

1. **Worktree Spawn (`P{n}_BUILD`):**
   - `git worktree add -b wt/p{n}-agent-{id}-{slug} ../wt-p{n}-{id} phase-{n}-base`
   - Disjoint `owned_paths` enforced: if two agents touch overlapping paths outside `Generated/`/`generated/`, reject merge and route to `01` (`solution-architect`) to split ownership.
2. **Sequential Merge & Ground-Truth Diff:**
   - Merge each `wt/p{n}-agent-{id}-{slug}` into `phase-{n}-integration` only after `local_verify_passed == true`.
   - Run `git diff --stat phase-{n}-base..phase-{n}-integration` and assert:
     - `critical_files_present == 100%`
     - `manifest_files_present / expected_files >= 0.80`
     - `0` unowned/out-of-scope file modifications.
3. **Sequential Post-Gates (`GATE N PASS`):**
   - `P{n}_SEC` (`09`): `0` `BLOCKER` findings.
   - `P{n}_CI_QUAL` (`16, 17, 18, 21, 22, 23`): clean pass on `windows-latest` (`Generated/` & `generated/` excluded from doc/lint/clone gates).
   - `P{n}_OBS` (`13, 19`, Phases 2–5) & `P4_EVAL` (`12`, Phase 4) & `P5_PRR` (`20`, Phase 5): SLOs & eval thresholds met.
   - `P{n}_QA` (`10`): Triad tests pass on `windows-latest` (unit/contract/replay) + self-hosted Win11 (hooks/DXGI/WGC/Arc/soak).

### 3.4 Error Handling, Rollback Routing & Orchestration Telemetry (OTel)

| Failure Class | Detection Signal | Orchestrator Action |
|:---|:---|:---|
| **Transient (Tool / Runner / Network)** | Exit code != 0 with transient signature | Retry same node (`max_retries = 2`) with backoff; preserve worktree state. |
| **Scope / Path Violation** | `git diff --name-only` touches `forbidden_paths` | Reject worktree merge immediately (`0` blind retries); re-dispatch agent on clean worktree. |
| **Contract / Gate Failure (`SEC`, `CI_QUAL`, `QA`, `EVAL`)** | `BLOCKER` in gate receipt or failed test/eval | Halt downstream phases; route itemized defect to owning `Build` agent worktree → re-merge → re-run `SEC` → `CI_QUAL` → `QA`. |
| **Architectural / Cross-Agent Drift** | Incompatible `.proto`, budget, or layer violation across `>= 2` agents | **Reverse-dependency rollback** (`git reset --hard phase-{n}-base` on integration branch, prune worktrees in `QA -> SEC -> Build` order), re-invoke `01` (`solution-architect`), escalate to user. |

**Orchestration OTel Spans:** Emit `jarvis.orchestrator.phase` (`phase_id`, `gate_status`, `critical_file_ratio`), `jarvis.orchestrator.worktree` (`agent_id`, `branch`, `merge_duration_ms`, `conflict_detected`), and `jarvis.orchestrator.gate` (`gate_id`, `agent_ids`, `verdict`, `retry_count`) to `13` (`site-reliability-engineer`) pipeline logs.

### 3.5 Triad Test Strategy (70 / 20 / 10) for `orchestrator-agent`

| Category | Share | Target Scenarios |
|:---|:---|:---|
| **Positive (Happy Path)** | **70%** | Valid Phase 1–5 DAG traversal; `P2_PRE` (`01`) completes before `P2_BUILD` (`02 \|\| 03`); `P5_UX_PRE` (`14`) completes before `P5_BUILD`; isolated worktree sequential merge with `100%` critical files and `>= 80%` manifest passes `GATE N PASS`. |
| **Negative (Failure & Policy)** | **20%** | Missing `1` critical file (e.g., `schemas/ipc/control.proto`) blocks `GATE 2 PASS`; overlapping `owned_paths` between parallel worktrees aborts merge; `BLOCKER` from `09` or `21` halts `P{n}_QA` and routes defect to owning agent; `0` blind retries on contract failure. |
| **Edge Cases (Boundaries)** | **10%** | Exact `80%` manifest boundary passes while `79.9%` fails; `max_retries = 2` transient runner failure succeeds on attempt 2 and escalates on attempt 3; architectural drift triggers reverse-dependency rollback (`QA -> SEC -> Build`) and worktree cleanup. |
