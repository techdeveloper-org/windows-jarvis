# Selected Agents & Skills Roster — Windows Jarvis

> **Source of Truth:**  
> - `claude-global-library/knowledge-graph/_master/agents_all.json` (539 agents)  
> - `claude-global-library/knowledge-graph/_master/skills_all.json` (1,062 skills)  
> **Rule:** Strict non-overlapping boundaries. Every agent uses **only** its assigned skills and writes **only** its owned architecture/plan section.

---

## Agent & Skill Mapping

| # | Agent | Domain | Assigned Skills | Exclusive Responsibility (No Mixing) |
|:---|:---|:---|:---|:---|
| 1 | `orchestrator-agent` | Core Orchestration | `ai-agents-core`, `system-design`, `error-handling-patterns`, `prompt-engineering-core` | Cross-agent DAG sequencing, handoff contracts, and phase-gate order |
| 2 | `solution-architect` | System Architecture | `clean-architecture`, `system-design`, `event-driven-architecture`, `api-design-core` | Overall module boundaries, Tier 0/1/2 data flow, and interface contracts |
| 3 | `dotnet-desktop-engineer` | `dotnet-engineering` | `windows-desktop-dotnet-core`, `csharp-language-core`, `csharp-design-patterns-core` | Windows Native OS layer: DPI awareness, `IUIAutomation`, `Windows.Media.Ocr`, DXGI/WGC capture, Win32 `SendInput`, Windows Speech/TTS |
| 4 | `ai-engineer` | `aiml` | `ai-agents-core`, `guardrails-core`, `llm-safety-core`, `python-core` | OpenCV perception (template match, frame-diff verification), STT/TTS glue, optional Tier 2 LLM adapter |
| 5 | `multi-model-router-architect` | Routing | `multi-model-routing-core`, `model-capability-profiling-core`, `api-orchestration-stack-core` | Tier 0 → Tier 1 → Tier 2 escalation rules, local Ollama vs optional cloud API selection |
| 6 | `context-engineering-agent` | `context-engineering` | `context-window-optimization-core`, `differential-context-routing-core`, `multi-agent-context-isolation-core` | Minimal UIA/OCR delta context packing, token budget limits, and context isolation |
| 7 | `prompt-generation-expert` | `aiml` / `prompt-engineering` | `prompt-engineering-core`, `prompt-generation-core` | Static System Prompt, JSON Tool Catalog schema, and untrusted-screen-data delimiters |
| 8 | `harness-engineering-architect` | `harness-engineering` | `agent-loop-lifecycle-core`, `tool-call-mediation-core`, `stop-condition-budget-control-core`, `retry-backoff-circuit-breaker-core`, `agent-routing-dispatch-policy-core` | Runtime control loop, JSON-schema tool mediation, budget caps, retry backoff, circuit breaker |
| 9 | `loop-safety-engineer` | `loop-engineering` | `human-in-the-loop-engineering-core`, `loop-termination-safety-core`, `feedback-control-loops-core` | `Esc` + physical mouse-move kill switch, max-step cap, stagnation detection, confirmation gates |
| 10 | `security-defense-architect` | `cybersecurity` | `application-security-core`, `security-governance-compliance`, `llm-prompt-injection-defense` | Indirect prompt injection defense, OS allow/deny-list, API key protection, UIPI/elevation handling |
| 11 | `qa-testing-agent` | `quality-testing` | `testing-core`, `python-core`, `error-handling-patterns`, `logging-patterns` | Triad test strategy (positive, negative, edge-case), mocked Win32/UIA/OpenCV/LLM test harness |
| 12 | `harness-evaluation-engineer` | `harness-engineering` | `agent-regression-harness-core`, `deterministic-replay-trace-core`, `eval-harness-design-core` | Deterministic replay of recorded UIA/OpenCV/voice sessions & statistical agent regression evals |
| 13 | `site-reliability-engineer` | `sre-production-operations` | `observability-engineering-core`, `slo-error-budget-management-core`, `capacity-planning-reliability-core` | Unified local OTel traces/metrics/logs, Tier 0/1/2 & kill-switch SLOs/error budgets, 15.4 GB RAM / iGPU capacity alerts |
| 14 | `ui-ux-designer` | `frontend` | `ui-ux-core`, `design-tokens-core`, `animations-core`, `design-systems-implementation` | Skydive-style HUD overlay UX, virtual cursor/highlight motion, Fluent OKLCH tokens, HITL modal UX & WCAG AA accessibility |
| 15 | `devops-engineer` | `devops-cloud` | `github-actions-ci`, `logging-patterns`, `system-design`, `testing-core` | GitHub Actions CI/CD (`.NET 11` + `Python 3.13`), pre-commit hooks, `setup.ps1` bootstrap, Windows MSIX/portable ZIP release |
| 16 | `static-analysis-engineer` | `code-quality-static-analysis` | `linting-style-governance-core`, `static-code-analysis-engine-core` | Roslyn analyzers (`.NET`), `ruff`/`mypy --strict` (`Python`), `12-docstrings-only.md` & UTF-8 no-BOM CI gates |
| 17 | `code-duplication-analyst` | `code-quality-static-analysis` | `code-duplication-clone-detection-core` | Cross-repo Type-1 to Type-4 clone detection (`.NET 11` & `Python 3.13`), cross-process DTO drift prevention, helper-extraction gates |
| 18 | `dependency-vulnerability-analyst` | `devsecops` | `devsecops-core`, `vulnerability-management-core` | NuGet + PyPI SBOM (CycloneDX/SPDX), CVE scanning (`dotnet`/`pip-audit`/OSV/KEV), reachability & license allowlist gates |
| 19 | `performance-testing-engineer` | `quality-testing` | `performance-testing-core` | Pre-release HDR Histogram latency benchmarks, MMF IPC throughput, 15.4 GB RAM soak leak tests, Erlang-C load verification |
| 20 | `production-readiness-reviewer` | `sre-production-operations` | `production-readiness-review-core` | Final two-tier Blocking/Advisory Go/No-Go PRR gate, dependency DAG check, rollback drill & Crow-AMSAA bake policy |
| 21 | `sast-engineer` | `devsecops` | `application-security-core`, `devsecops-core` | First-party code SAST (`Semgrep`, `Bandit`, Roslyn Security Analyzers), custom Win32/subprocess/taint rules, SARIF upload |
| 22 | `ast-graph-engineer` | `reverse-engineering` | `ast-call-graph-engineering`, `dead-code-detection` | Cross-language `ast_call_graph.json` export (for Agent 18 CVE reachability) & Composite DCI dead-code detection |
| 23 | `architecture-conformance-auditor` | `code-quality-static-analysis` | `architecture-fitness-function-core` | Automated `NetArchTest` (`.NET`) & `import-linter` (`Python`) Dependency Rule fitness functions, DFS cycle & ADR drift gates |
| 24 | `technical-writer-agent` | `ai-agent-tooling-documentation-engineering` | `technical-writing-core`, `docs-as-code-pipeline-core`, `release-notes-changelog-core` | Diataxis docs-as-code (`CONTRIBUTING.md`, `CHANGELOG.md`, `quickstart.md`, `reference/`), `lychee` & `markdownlint` CI gates |
| 25 | `i18n-l10n-engineer` | `i18n-l10n-engineering` | `i18n-l10n-math-foundations-core`, `locale-aware-formatting-core` | `hi-Latn`/`hi-IN`/`en-IN`/`en-US` Unicode `NFC`/`NFKC`, grapheme safety, IME/`KEYEVENTF_UNICODE`, `.resx`/ICU bundles & Hinglish TTS |
