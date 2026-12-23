# Windows Jarvis — System HLD & LLD Master Index

> **Status:** Complete (All 25 Specialist Agent HLD & LLD Documents Generated)  
> **Architecture Baseline:** Locked against [`00-cross-agent-conflicts.md`](../planning/doubts/00-cross-agent-conflicts.md) & [`system-prompt-v1.md`](../prompts/system-prompt-v1.md)

---

## 1. Locked System-Wide Architecture Summary

1. **Solution & Project Layout:** `Jarvis.sln` at repo root; `.NET 11` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Adapters.Observability`, `Jarvis.Host.Windows`) under `src/dotnet/`; `Python 3.13` (`jarvis_worker.{domain,application,adapters,host}`) under `src/python/jarvis_worker/`; tests under `tests/dotnet/` & `tests/python/`.
2. **IPC & Single Source of Truth:** Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with **Protobuf** (`.proto` in `schemas/ipc/`) + dedicated `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) for MMF frame-readiness.
3. **Canonical Tool Catalog:** [`system-prompt-v1.md`](../prompts/system-prompt-v1.md) — `open_app`, `click_element(target_id, x, y ∈ [-32768..32767])`, `type_text(clear_first, submit_enter)`, `hotkey`, `wait_for_change`, `done(success: bool)`.
4. **3-Tier Execution & Routing:**
   - **Tier 0 (`< 50 ms`):** Deterministic `.NET 11` (`Jarvis.Application`)
   - **Tier 1 (`50–300 ms`):** Strictly **Zero-LLM** (UIA + WinRT OCR + OpenCV)
   - **Tier 2A:** Local `openvino-genai` (Intel Arc iGPU) primary + optional Ollama adapter (5-min idle unload on 15.4 GB RAM)
   - **Tier 2B:** Cloud API **hard-disabled by default** (opt-in via DPAPI/Credential Manager)
5. **UI, Voice & Safety:**
   - **HUD Overlay:** WPF (`net11.0-windows10.0.26100.0`) with `AllowsTransparency="True"` + `WS_EX_TRANSPARENT | WS_EX_LAYERED | WS_EX_NOACTIVATE`
   - **Voice:** Python `Silero VAD + faster-whisper` INT8 multilingual + `Piper TTS` primary; `.NET` SAPI5 fallback (`hi-IN → en-IN → en-US`)
   - **Resilience & Safety:** `B = 25,000` tokens/task (`600` system prompt ceiling inside `2,000`-token `ContextBundle`), `T_max = 15`, `CB N = 10`, `3` `HALF-OPEN` probes, `30s` max backoff, `LLMHF_INJECTED` + `25 DIP / 100 ms` mouse kill switch (suspended while HITL modal is open; `Esc = Deny`), Aho-Corasick `[REDACTED_UNTRUSTED_INJECTION]` redaction, total perception/input block on sensitive windows.

---

## 2. Specialist Agent HLD & LLD Roster (`01`–`25`)

| # | Agent | Domain | HLD & LLD Document |
|:---|:---|:---|:---|
| 01 | `solution-architect` | System Architecture | [01-solution-architect-hld-lld.md](agents/01-solution-architect-hld-lld.md) |
| 02 | `dotnet-desktop-engineer` | `.NET` Desktop OS Layer | [02-dotnet-desktop-engineer-hld-lld.md](agents/02-dotnet-desktop-engineer-hld-lld.md) |
| 03 | `ai-engineer` | Perception, Voice & LLM Adapter | [03-ai-engineer-hld-lld.md](agents/03-ai-engineer-hld-lld.md) |
| 04 | `multi-model-router-architect` | Tier 0/1/2 Routing | [04-multi-model-router-architect-hld-lld.md](agents/04-multi-model-router-architect-hld-lld.md) |
| 05 | `context-engineering-agent` | Context & Token Budgeting | [05-context-engineering-agent-hld-lld.md](agents/05-context-engineering-agent-hld-lld.md) |
| 06 | `prompt-generation-expert` | Prompts & Tool Schema | [06-prompt-generation-expert-hld-lld.md](agents/06-prompt-generation-expert-hld-lld.md) |
| 07 | `harness-engineering-architect` | Saga, Policy Gate & Resilience | [07-harness-engineering-architect-hld-lld.md](agents/07-harness-engineering-architect-hld-lld.md) |
| 08 | `loop-safety-engineer` | Kill Switch & Stagnation | [08-loop-safety-engineer-hld-lld.md](agents/08-loop-safety-engineer-hld-lld.md) |
| 09 | `security-defense-architect` | Prompt Injection & OS Security | [09-security-defense-architect-hld-lld.md](agents/09-security-defense-architect-hld-lld.md) |
| 10 | `qa-testing-agent` | Triad QA & Mocked Harness | [10-qa-testing-agent-hld-lld.md](agents/10-qa-testing-agent-hld-lld.md) |
| 11 | `orchestrator-agent` | 25-Agent Phase 1–5 DAG | [11-orchestrator-agent-hld-lld.md](agents/11-orchestrator-agent-hld-lld.md) |
| 12 | `harness-evaluation-engineer` | Deterministic Replay & Evals | [12-harness-evaluation-engineer-hld-lld.md](agents/12-harness-evaluation-engineer-hld-lld.md) |
| 13 | `site-reliability-engineer` | OTel, SLOs & Capacity | [13-site-reliability-engineer-hld-lld.md](agents/13-site-reliability-engineer-hld-lld.md) |
| 14 | `ui-ux-designer` | WPF HUD, Motion & HITL UX | [14-ui-ux-designer-hld-lld.md](agents/14-ui-ux-designer-hld-lld.md) |
| 15 | `devops-engineer` | CI/CD, Bootstrap & Packaging | [15-devops-engineer-hld-lld.md](agents/15-devops-engineer-hld-lld.md) |
| 16 | `static-analysis-engineer` | Roslyn, Ruff, Mypy & Docstrings | [16-static-analysis-engineer-hld-lld.md](agents/16-static-analysis-engineer-hld-lld.md) |
| 17 | `code-duplication-analyst` | Clone & DTO Drift Gates | [17-code-duplication-analyst-hld-lld.md](agents/17-code-duplication-analyst-hld-lld.md) |
| 18 | `dependency-vulnerability-analyst` | SBOM, CVE & License Gates | [18-dependency-vulnerability-analyst-hld-lld.md](agents/18-dependency-vulnerability-analyst-hld-lld.md) |
| 19 | `performance-testing-engineer` | HDR Benchmarks & Soak Tests | [19-performance-testing-engineer-hld-lld.md](agents/19-performance-testing-engineer-hld-lld.md) |
| 20 | `production-readiness-reviewer` | Two-Tier Go/No-Go PRR Gate | [20-production-readiness-reviewer-hld-lld.md](agents/20-production-readiness-reviewer-hld-lld.md) |
| 21 | `sast-engineer` | First-Party SAST & Win32 Rules | [21-sast-engineer-hld-lld.md](agents/21-sast-engineer-hld-lld.md) |
| 22 | `ast-graph-engineer` | Cross-Language AST & DCI | [22-ast-graph-engineer-hld-lld.md](agents/22-ast-graph-engineer-hld-lld.md) |
| 23 | `architecture-conformance-auditor` | NetArchTest & import-linter | [23-architecture-conformance-auditor-hld-lld.md](agents/23-architecture-conformance-auditor-hld-lld.md) |
| 24 | `technical-writer-agent` | Diataxis Docs-as-Code | [24-technical-writer-agent-hld-lld.md](agents/24-technical-writer-agent-hld-lld.md) |
| 25 | `i18n-l10n-engineer` | Hinglish, Unicode & IME/TTS | [25-i18n-l10n-engineer-hld-lld.md](agents/25-i18n-l10n-engineer-hld-lld.md) |
