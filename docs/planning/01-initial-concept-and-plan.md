# Windows Jarvis — Open Planning Log 01: Initial Concept & Architecture

> **Date:** 2026-12-23  
> **Organization:** `techdeveloper-org`  
> **Status:** Foundation & Architecture Planning

---

## 1. Core Vision

Build a **Skydive-style Windows desktop AI agent ("Windows Jarvis")** that feels responsive, natural, and safe, while staying **local-first**:

- **Primary Engine:** Windows Native APIs (`IUIAutomation`, `Windows.Media.Ocr`, `Win32 SendInput`, `Windows.Media.SpeechRecognition` / `SpeechSynthesis`, DXGI/WGC screen capture).
- **Visual Engine:** **OpenCV** for template matching, custom UI icons, frame-diff state verification, and visual debug overlays.
- **LLM Usage:** **Rare & Pluggable** — used only when deterministic rules + native UIA/OCR/OpenCV cannot disambiguate a multi-step or complex user request.

---

## 2. Key Architectural Insight (System Prompt vs. Closed Loop)

A common pitfall in desktop agents is trying to generate a new prompt or raw script per voice command and running it blindly. Instead, Windows Jarvis separates:

1. **Static System Prompt + Tool Schema:** A fixed, versioned catalog of safe, schema-validated Windows tools (`open_app`, `click_element`, `type_text`, `hotkey`, etc.) stored openly in this repo.
2. **Structured Action Plan (JSON Tool Calls):** When Tier 2 LLM is needed, it outputs validated `ActionCommand` JSON objects — never arbitrary unverified code.
3. **Closed Control Loop (`Sense → Route → Validate → Act → Verify`):** Every step verifies screen/UI state before moving on, and immediately yields to the user on `Esc` or physical mouse movement.

---

## 3. Target 3-Tier Funnel

| Tier | Mechanism | Typical Latency | LLM Cost |
|:---|:---|:---|:---|
| **Tier 0** | Deterministic command grammar + Windows APIs / Hotkeys | `< 50 ms` | None |
| **Tier 1** | Windows UI Automation (`IUIAutomation`) + Windows OCR + OpenCV | `50–300 ms` | None |
| **Tier 2** | Pluggable LLM Router (local small model or optional API key) | `500 ms–3 s` | Minimal / Rare |

---

## 4. Planned Phases (Subject to Multi-Agent Final Plan)

- **Phase 0:** Git & GitHub setup, open `README.md`, open planning docs, and multi-agent orchestrated final blueprint.
- **Phase 1:** Core Windows Control MVP (zero LLM) — DPI-aware `SendInput`, app/window/audio ops, `--dry-run`, `Esc` + mouse-move kill switch, safety policy gate.
- **Phase 2:** Native Perception — Screen capture + `IUIAutomation` + `Windows.Media.Ocr` + OpenCV verification/template matching.
- **Phase 3:** Voice Loop — Push-to-talk / wake word STT + Windows TTS + mid-action voice interruption.
- **Phase 4:** Optional Hybrid LLM Escalation — Compact UIA/OCR context packing, schema validation, token budget guard, circuit breaker.
- **Phase 5:** Skydive-style Visual Polish — Lightweight status overlay, virtual cursor indicator, Hinglish STT enhancement, full test hardening.

---

## 5. Transparency Commitment

Every design decision, agent orchestration plan, system prompt, and architecture diagram for Windows Jarvis will be committed openly in `docs/` so contributors and learners can follow the entire build process step by step.
