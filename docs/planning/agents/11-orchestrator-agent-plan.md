# Multi-Agent Orchestration & Execution DAG Plan — Windows Jarvis

> **Agent:** `orchestrator-agent`  
> **Domain:** `Core Orchestration` (Workflow Sequencing, Parallel Fan-Out vs Sequential Gates, Handoff Contracts, Ground-Truth Verification, Rollback Routing)  
> **Exact Skills Read & Applied:**
> - `agents/orchestrator-agent/agent.md`
> - `skills/ai-agents-core/SKILL.md`
> - `skills/system-design/SKILL.md`
>
> **Scope Boundary:** This document coordinates the 11 specialist agents, defines the Phase 1–5 execution DAG, enforces handoff contracts, and specifies failure/rollback routing. It does **not** write application code, design UI/security controls, or author test cases directly.

---

## 1. Orchestration Capacity & Complexity Baseline

- **Context Budget & Quadratic Growth Control:** Each phase runs in isolated subagent contexts with explicit blueprint section injection (preventing quadratic context bloat and recall degradation past `60–70%` window utilization).
- **Amdahl's Law Serial Bottleneck:** In each phase, `Build` components with zero shared state run in **parallel fan-out**, while `Security Review` and `QA Verification` act as **sequential integration gates** so broken upstream contracts never propagate downstream.
- **Iteration Bounds:** `max_retries = 2` for transient failures; `0` blind retries on contract/scope failures.

---

## 2. Full Phase 1–5 Execution DAG (`Build -> Security Review -> QA Verification`)

```mermaid
flowchart TD
    P0["Phase 0: Architecture & Blueprint (DONE)\nsolution-architect + all 11 plans"] --> P1_SEC

    subgraph PHASE1 ["Phase 1: Core Control (Tier 0 + Kill Switch + Safety Gate)"]
        P1_SEC["security-defense-architect\nLock Allow/Deny-List & UIPI Contract"] --> P1_BUILD
        P1_BUILD["PARALLEL FAN-OUT:\ndotnet-desktop-engineer (IActuator + Hooks)\n|| loop-safety-engineer (Kill Switch + Caps)\n|| multi-model-router-architect (Tier 0 Grammar)"] --> P1_QA
        P1_QA["qa-testing-agent\nVerify --dry-run & <50ms Esc/Mouse Abort"]
    end

    P1_QA -->|"GATE 1 PASS"| P2_BUILD

    subgraph PHASE2 ["Phase 2: Native Perception (UIA + WinOCR + OpenCV + IPC)"]
        P2_BUILD["PARALLEL FAN-OUT:\nsolution-architect (IPC Schema)\n|| dotnet-desktop-engineer (UIA + WGC/DXGI + WinOCR)\n|| ai-engineer (OpenCV Match + Frame-Diff)"] --> P2_SEC
        P2_SEC["security-defense-architect\nReview Named Pipe ACL & MMF Bounds"] --> P2_QA
        P2_QA["qa-testing-agent\nValidate OpenCV PNG & FakeUia Fixture Suite"]
    end

    P2_QA -->|"GATE 2 PASS"| P3_BUILD

    subgraph PHASE3 ["Phase 3: Voice Loop (VAD + STT + TTS Barge-In)"]
        P3_BUILD["PARALLEL FAN-OUT:\ndotnet-desktop-engineer (Win Speech/Audio)\n|| ai-engineer (Silero VAD + faster-whisper + Piper)"] --> P3_SEC
        P3_SEC["security-defense-architect\nVerify Local Audio Privacy & No-PII Logs"] --> P3_QA
        P3_QA["qa-testing-agent\nVerify Voice Latency & Mic-Unavailable Fallback"]
    end

    P3_QA -->|"GATE 3 PASS"| P4_BUILD

    subgraph PHASE4 ["Phase 4: Tier 2 LLM Escalation & Guardrails"]
        P4_BUILD["PARALLEL FAN-OUT:\ncontext-engineering-agent (<2k Token Packer)\n|| prompt-generation-expert (Static Prompt + 5-Tool JSON)\n|| multi-model-router-architect (Ollama/Cloud Cascade)\n|| harness-engineering-architect (5-Stage Mediation + CB)"] --> P4_SEC
        P4_SEC["security-defense-architect\nVerify NFKC + Aho-Corasick + DPAPI + Schema"] --> P4_QA
        P4_QA["qa-testing-agent\nTest Injection Defense, CB & Backoff"]
    end

    P4_QA -->|"GATE 4 PASS"| P5_BUILD

    subgraph PHASE5 ["Phase 5: Polish, Packaging & Release"]
        P5_BUILD["PARALLEL FAN-OUT:\ndotnet-desktop-engineer (Tray/Overlay + MSIX/Installer)\n|| loop-safety-engineer (HITL Approval Dialog)"] --> P5_SEC
        P5_SEC["security-defense-architect\nFinal Manifest, Signing & Secret Scan"] --> P5_QA
        P5_QA["qa-testing-agent\nFull E2E Smoke + Regression Suite"]
    end

    P5_QA -->|"GATE 5 PASS + Ground-Truth Git Diff Check"| DONE["Release Tag"]
```

---

## 3. Exact Handoff Contracts Across All 11 Agents

| # | Agent | Consumes (Input Contract) | Produces (Output Deliverable) | Strict Scope Boundary (`MUST NOT DO`) |
|:---|:---|:---|:---|:---|
| 1 | `orchestrator-agent` | Phase plans, GSD state, `git diff --stat` | Phase dispatch prompts, progress reports, gate verdicts | Write app code, UI, security rules, or tests. |
| 2 | `solution-architect` | Requirements & hardware constraints (`15.4 GB` RAM, Win11) | Hexagonal ports, IPC MessagePack/MMF schema, ADRs | Implement Win32 P/Invoke, OpenCV, or LLM prompts. |
| 3 | `dotnet-desktop-engineer` | Port contracts + UIPI spec | `.NET 11` OS Host (DPI, UIA STA, WGC/DXGI, WinOCR, `SendInput`, hooks, Pipe server) | Implement Python OpenCV, LLM routing, or prompts. |
| 4 | `ai-engineer` | MMF frame contract + `ILLMClient` interface | `Python 3.13` worker (OpenCV, Silero VAD + `faster-whisper` + Piper, `Tier2Client`) | Touch `.NET` Win32 APIs, `SendInput`, or hooks. |
| 5 | `multi-model-router-architect` | Tier 0/1/2 latency & confidence thresholds | 3-Tier cascade router, utility calibration | Implement low-level OCR/OpenCV or prompts. |
| 6 | `context-engineering-agent` | UIA/OCR tree + action history | `< 2,000` token differential context packer, `<=512x512` ROI cropper | Modify LLM routing thresholds or tool schemas. |
| 7 | `prompt-generation-expert` | Context schema + 5-tool spec | Static `system-prompt-v1.md`, JSON Schemas (`additionalProperties: false`) | Implement runtime loop, retries, or OS actuation. |
| 8 | `harness-engineering-architect` | Tool schemas + budget/CB specs | 5-stage tool mediation, budget caps, Full-Jitter retry, Circuit Breaker | Implement OS kill-switch hooks or security policy rules. |
| 9 | `loop-safety-engineer` | Hook events + OpenCV delta stream | `Esc` + `>25px` mouse kill-switch (`<50ms`), `T_max=15`, stagnation/ping-pong alarms, HITL gates | Implement LLM prompts or Win32 capture/OCR. |
| 10 | `security-defense-architect` | Architecture & IPC/tool boundaries | STRIDE, `NFKC` + Aho-Corasick, default-deny OS Policy Gate, DPAPI spec, UIPI guard | Write feature business logic or QA test suites. |
| 11 | `qa-testing-agent` | Target file list + contracts + security spec | 70/20/10 Triad tests, DI mocks, PNG fixtures, `--dry-run` & `<50ms` kill-switch harness | Modify production business logic or deploy builds. |

---

## 4. Definition-of-Done (DoD) Per Phase

Every phase requires: (1) Expected file manifest `>= 80%` present in `git diff --stat` (`100%` critical files), (2) Security Review `COMPLETE` with zero `BLOCKER`s, (3) QA Verification `APPROVED` with Triad matrix, and (4) Clean compile/test run.

---

## 5. Failure, Escalation & Rollback Routing Policy

- **Recoverable (Transient):** Retry same step (`max_retries = 2`).
- **Blocking (Contract / Gate Failure):** Halt downstream phases; route itemized defect to owning build agent -> re-run Security -> re-run QA.
- **Fatal (Architectural / Cross-Squad Drift):** Rollback phase changes in reverse dependency order (`QA -> Security -> Build`), re-invoke `solution-architect`, and escalate to user.
