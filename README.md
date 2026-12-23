# Windows Jarvis

> A **Skydive-style, local-first AI desktop agent for Windows** built around **Windows Native APIs + UI Automation + Windows OCR + OpenCV**, with **rare, optional LLM escalation** only when truly needed.

---

## What Is Windows Jarvis?

**Windows Jarvis** is an open-source, transparent effort to build a fast, reliable, voice-and-text controlled desktop assistant for **Windows 10/11** — inspired by the real-time computer-use feel of **OpenAI Skydive**, without locking you into expensive cloud vision calls for every single click.

Instead of sending high-resolution screenshots to a cloud AI model on every action, Windows Jarvis uses a **local-first hybrid pipeline**:
- **Windows Native APIs** (`IUIAutomation`, `Windows.Media.Ocr`, Win32 `SendInput`, Speech/TTS, Desktop Duplication) do the heavy lifting in milliseconds.
- **OpenCV** handles visual perception where accessibility trees fall short (custom icons, canvas/Electron UIs, frame-diff state verification, and visual debug overlays).
- **Optional LLM Router (Local or Cloud API)** is invoked **rarely** — only when a command is multi-step, ambiguous, or needs reasoning.

---

## How It Works

Windows Jarvis runs a **closed-loop control cycle** (`Sense → Route → Validate → Act → Verify`) with a **3-Tier Intent & Perception Funnel**:

```mermaid
flowchart TD
    MIC["Voice / Text Command"] --> STT["Speech-to-Text (Windows Speech / Local STT)"]
    STT --> ROUTER{"3-Tier Intent Router"}

    ROUTER -->|"Tier 0: Known Command (<50ms, 0 LLM)"| T0["Deterministic Windows APIs & Hotkeys"]
    ROUTER -->|"Tier 1: Screen Target (50-300ms, 0 LLM)"| T1["UI Automation + Windows OCR + OpenCV"]
    ROUTER -->|"Tier 2: Ambiguous / Multi-Step (Rare)"| T2["Optional LLM Planner -> Structured JSON Actions"]

    T0 --> GATE["Safety Policy Gate & Schema Validator"]
    T1 --> GATE
    T2 --> GATE

    GATE --> EXEC["Windows Native Actuator (SendInput / UIA / Shell)"]
    EXEC --> VERIFY["Post-Action Verifier (OpenCV Frame Diff + UIA Check)"]
    VERIFY -->|"Needs Next Step"| ROUTER
    VERIFY -->|"Complete / Stopped"| TTS["Windows Native TTS Feedback"]

    KILL["Global Kill Switch (Esc / Physical Mouse Move)"] -.->|"Instant Pause / Abort"| EXEC
```

### The 3-Tier Funnel
1. **Tier 0 — Deterministic Fast Path (`< 50 ms`, Zero LLM):**
   App launching, window focus/snap, volume/media controls, lock screen, system shortcuts, and deterministic command patterns.
2. **Tier 1 — Native Perception Path (`50–300 ms`, Zero LLM):**
   - **Windows UI Automation (`IUIAutomation`)** reads exact button names, input fields, and bounding boxes directly from Windows.
   - **Windows OCR (`Windows.Media.Ocr`)** extracts on-screen text offline.
   - **OpenCV** locates custom icons/templates, detects UI changes via frame-diffing, and verifies whether an action actually succeeded.
3. **Tier 2 — Rare Hybrid LLM Escalation:**
   When Tier 0 and Tier 1 cannot resolve a complex or unfamiliar workflow, a compact representation (UIA tree + OCR text + optional cropped region) is sent to a pluggable LLM (local Ollama or an optional API key) to return **strictly schema-validated JSON tool calls** — never arbitrary unverified code.

### Built-In Safety (Human-in-the-Loop)
- **Global Kill Switch:** Pressing `Esc` or physically moving your mouse immediately pauses/aborts agent control.
- **Permission Tiers:** Read/focus actions run fast; destructive actions (deleting files, sending messages, admin commands, payments) require explicit confirmation.
- **Prompt-Injection Defense:** On-screen text read via OCR/UIA is treated strictly as untrusted data, never as executable instructions.

---

## Key Benefits

- **Blazing Fast:** Most everyday commands execute locally in `10–300 ms` without waiting on cloud round-trips.
- **Near-Zero API Cost:** 70–85%+ of routine desktop actions require **zero LLM tokens**.
- **Privacy-First:** Voice, screen frames, and UI trees stay on your Windows machine by default.
- **Hardware-Friendly:** Engineered to run smoothly on standard Windows laptops (e.g., `16 GB` RAM / integrated graphics) without needing a massive local GPU for 30B+ vision models.
- **100% Open & Transparent:** Architecture decisions, agent orchestrations, system prompts, and roadmaps are all documented openly inside [`docs/planning/`](docs/planning/).

---

## Open Planning & Project Status

This repository is being built **in the open from Day 0**:
- [`docs/planning/01-initial-concept-and-plan.md`](docs/planning/01-initial-concept-and-plan.md) — Initial concept validation, 3-tier architecture, safety model, and phased roadmap.
- [`docs/planning/02-selected-agents-and-skills.md`](docs/planning/02-selected-agents-and-skills.md) — Exact 11 non-overlapping specialist agents & skills selected from `claude-global-library`.
- [`docs/planning/03-orchestrated-master-plan.md`](docs/planning/03-orchestrated-master-plan.md) — High-level multi-agent orchestrated summary.
- [`docs/planning/agents/`](docs/planning/agents/) — **25 Individual Deep Agent Plans** (each agent wrote its own standalone plan using only its own skills):
  - [`01-solution-architect-plan.md`](docs/planning/agents/01-solution-architect-plan.md)
  - [`02-dotnet-desktop-engineer-plan.md`](docs/planning/agents/02-dotnet-desktop-engineer-plan.md)
  - [`03-ai-engineer-plan.md`](docs/planning/agents/03-ai-engineer-plan.md)
  - [`04-multi-model-router-architect-plan.md`](docs/planning/agents/04-multi-model-router-architect-plan.md)
  - [`05-context-engineering-agent-plan.md`](docs/planning/agents/05-context-engineering-agent-plan.md)
  - [`06-prompt-generation-expert-plan.md`](docs/planning/agents/06-prompt-generation-expert-plan.md)
  - [`07-harness-engineering-architect-plan.md`](docs/planning/agents/07-harness-engineering-architect-plan.md)
  - [`08-loop-safety-engineer-plan.md`](docs/planning/agents/08-loop-safety-engineer-plan.md)
  - [`09-security-defense-architect-plan.md`](docs/planning/agents/09-security-defense-architect-plan.md)
  - [`10-qa-testing-agent-plan.md`](docs/planning/agents/10-qa-testing-agent-plan.md)
  - [`11-orchestrator-agent-plan.md`](docs/planning/agents/11-orchestrator-agent-plan.md)
  - [`12-harness-evaluation-engineer-plan.md`](docs/planning/agents/12-harness-evaluation-engineer-plan.md)
  - [`13-site-reliability-engineer-plan.md`](docs/planning/agents/13-site-reliability-engineer-plan.md)
  - [`14-ui-ux-designer-plan.md`](docs/planning/agents/14-ui-ux-designer-plan.md)
  - [`15-devops-engineer-plan.md`](docs/planning/agents/15-devops-engineer-plan.md)
  - [`16-static-analysis-engineer-plan.md`](docs/planning/agents/16-static-analysis-engineer-plan.md)
  - [`17-code-duplication-analyst-plan.md`](docs/planning/agents/17-code-duplication-analyst-plan.md)
  - [`18-dependency-vulnerability-analyst-plan.md`](docs/planning/agents/18-dependency-vulnerability-analyst-plan.md)
  - [`19-performance-testing-engineer-plan.md`](docs/planning/agents/19-performance-testing-engineer-plan.md)
  - [`20-production-readiness-reviewer-plan.md`](docs/planning/agents/20-production-readiness-reviewer-plan.md)
  - [`21-sast-engineer-plan.md`](docs/planning/agents/21-sast-engineer-plan.md)
  - [`22-ast-graph-engineer-plan.md`](docs/planning/agents/22-ast-graph-engineer-plan.md)
  - [`23-architecture-conformance-auditor-plan.md`](docs/planning/agents/23-architecture-conformance-auditor-plan.md)
  - [`24-technical-writer-agent-plan.md`](docs/planning/agents/24-technical-writer-agent-plan.md)
  - [`25-i18n-l10n-engineer-plan.md`](docs/planning/agents/25-i18n-l10n-engineer-plan.md)
- [`docs/prompts/system-prompt-v1.md`](docs/prompts/system-prompt-v1.md) — Static versioned system prompt & 5-tool JSON schema for rare Tier 2 LLM escalation.

> **Current Phase:** Phase 0 Complete (Open Architecture & Multi-Agent Master Plan Committed). Ready for Phase 1 implementation.
