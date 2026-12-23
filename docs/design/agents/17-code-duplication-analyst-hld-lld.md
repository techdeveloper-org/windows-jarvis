# Agent 17 HLD & LLD: `code-duplication-analyst`

> **Agent:** `code-duplication-analyst` (`agents/code-duplication-analyst/agent.md`)  
> **Skills Applied:** `code-duplication-clone-detection-core` (v1.0.1) — Roy & Cordy (2007) Type-1..4 taxonomy, Rabin-Karp (`M1`), Zhang-Shasha AST TED (`M2`), approximate PDG semantic matching (`M3`), `F1`/`Precision >= 0.85` calibration (`M4`), `CloneDensity` & `(N-1)/N` prioritization (`M5`), and consolidation-safety gates (`M6`).  
> **Rules Applied:** `C:\Users\techd\.claude\rules\12-docstrings-only.md` (Level 2.2 Docstrings-Only), `41-testing-standards-python-fastapi.md`, `28-test-coverage-enforcement.md`, `35`–`37` Triad Testing.  
> **Status:** Locked HLD & LLD (Enforces all 10 Cross-Agent Resolutions from [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md) and all 4 Doubts from [`17-code-duplication-analyst-doubts.md`](../../planning/doubts/17-code-duplication-analyst-doubts.md))

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership & Boundaries
Agent 17 (`code-duplication-analyst`) owns automated code-clone detection (Type-1 through Type-4) across `.NET 11` (`C#`) and `Python 3.13`, similarity threshold calibration, CI `CloneDensity` budgets, cross-process DTO/schema drift prevention against canonical Protobuf contracts (`schemas/ipc/*.proto`), and on-demand pre-consolidation safety gates.

- **In Scope:**
  - Multi-tier clone detection across `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`) and `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`).
  - Configuration and orchestration in `.jscpd.json`, `scripts/ci/check_duplication.py`, and `scripts/duplication/*`.
  - Cross-process DTO drift enforcement using `schemas/ipc/*.proto` as the Single Source of Truth (SSoT) so `.NET` and `Python` IPC models never diverge into hand-written duplicates.
  - Explicit exclusion of `Generated/`, `generated/`, and `tests/` from `CloneDensity` CI failure gates.
- **Out of Scope:**
  - Building a standalone C# Roslyn parser (delegated to Agent 22 `ast-graph-engineer`'s `DotNetCallGraphExtractor` CLI with token/AST dump mode).
  - General lint/style rules (Agent 16 `static-analysis-engineer`), SAST taint analysis (Agent 21 `sast-engineer`), and Clean Architecture layer-dependency checks (Agent 23 `architecture-conformance-auditor`).

### 1.2 Locked Decisions Applied (`00-cross-agent-conflicts.md` & `17-code-duplication-analyst-doubts.md`)

| ID | Locked Decision | How Agent 17 Enforces It |
|:---|:---|:---|
| **Conflict #1** | Repo & Project Naming: `Jarvis.sln` at root; `.NET 11` in `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); `Python 3.13` in `src/python/jarvis_worker/`; tests in `tests/dotnet/` & `tests/python/`; `Generated/` & `generated/` excluded from doc/lint/clone gates. | `.jscpd.json` and `scripts/ci/check_duplication.py` scan `src/dotnet/` and `src/python/jarvis_worker/`, enforcing `<= 1.0%` on `Jarvis.Domain` & `jarvis_worker/domain/` while excluding `**/Generated/**`, `**/generated/**`, `tests/**`, `obj/`, `bin/`, `__pycache__/`, `.venv/`. |
| **Conflict #2** | IPC Serialization & SSoT: Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with **Protobuf (`schemas/ipc/*.proto`)** as SSoT for `.NET` & `Python` DTOs and `ast_call_graph` IPC edges; `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) for MMF frames. | `check_dto_drift.py` parses `schemas/ipc/*.proto` (not `.schema.json`), verifies freshness of `Generated/` & `generated/` Protobuf outputs, and blocks hand-written C# `record`/`class` or Python `BaseModel`/`dataclass` mirrors (`Jaccard >= 0.70` or `δ_norm < 0.35`). |
| **Conflict #3** | Canonical Tool Schema: `docs/prompts/system-prompt-v1.md` (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`) with signed `int32` coordinates (`-32768..32767`) and extended hotkeys. | `check_dto_drift.py` flags any secondary hand-written tool-catalog schema or duplicate `ActionStep` model outside the canonical `.proto` + `system-prompt-v1.md` contract. |
| **Conflict #4** | Token Budget: `ContextBundle.system_tokens <= 600` inside `2,000`-token ceiling. | Duplication scanner avoids duplicating prompt-template strings across modules; `ContextBundle` DTO parity is governed by `schemas/ipc/*.proto`. |
| **Conflict #5** | UI Framework: WPF (`net11.0-windows10.0.26100.0`) with `AllowsTransparency="True"`. | XAML code-behind (`*.xaml.cs`) is scanned under `Jarvis.Host.Windows`, excluding `*.g.cs` and `*.g.i.cs` WPF designer-generated files. |
| **Conflict #6** | Primary Voice Pipeline: Python (`Silero VAD + faster-whisper` + `Piper TTS`) primary; `.NET` SAPI5 fallback. | Cross-language duplication checks treat Python voice pipeline and `.NET` SAPI5 fallback as distinct bounded implementations; shared `AudioTranscript` / `VoicePrompt` DTOs must come from `schemas/ipc/*.proto`. |
| **Conflict #7** | Tier 0/1/2 Runtime: Tier 0 in `.NET 11`, Tier 1 Zero-LLM, Tier 2A `openvino-genai` primary + optional Ollama, Tier 2B Cloud disabled by default. | Type-4 PDG detector specifically monitors Tier 1 (`UIA`/`OCR`/`OpenCV`) and Tier 2A adapter wrappers for duplicated retry/polling loops. |
| **Conflict #8** | Resilience & Budget Constants: `B = 25,000`, `N = 10`, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`. | Prevents duplicate hardcoded resilience constant tables across `Jarvis.Application` and `jarvis_worker.application` by flagging cloned retry/circuit-breaker blocks. |
| **Conflict #9** | Kill Switch vs HITL Modal & Prompt Injection: Scoped `25 DIP` mouse hook, Aho-Corasick redaction, sensitive window blocking. | Ensures safety-gate constants and redaction patterns are not duplicated between `.NET` `SafetyPolicyGate` and Python pre-filters without canonical IPC backing. |
| **Conflict #10** | DAG & CI Hardware Split: `schemas/ipc/*.proto` pre-gate before `P2_BUILD`; `windows-latest` runs static/duplication/contract gates; self-hosted runs hardware soak. | `scripts/ci/check_duplication.py` runs deterministically in `ci.yml` (`windows-latest` / `ubuntu-latest`) with zero GPU or interactive desktop requirement. |
| **Doubt #1** | Lock `schemas/ipc/*.proto` as canonical IDL (replacing JSON Schema). | All DTO drift checks target `.proto` AST/message definitions and `protoc` generated outputs. |
| **Doubt #2** | Phase 1 defaults `k = 30`, `θ_Type3 = 0.30`; full `calibration_corpus.json` tuning in Phase 2. | Phase 1 CI ships with `k = 30, θ_Type3 = 0.30`; Phase 2 runs grid calibration (`Precision >= 0.85`, max `F1`) on real Win32/Pydantic modules. |
| **Doubt #3** | Share Agent 22's `DotNetCallGraphExtractor` Roslyn CLI tool. | `scripts/duplication/` invokes `DotNetCallGraphExtractor --mode tokens|ast-pdg` for `.cs` files rather than maintaining a separate Roslyn parser. |
| **Doubt #4** | Exclude `tests/` and `Generated/`/`generated/` from `<= 3.0%` / `<= 2.0%` CI gates; `consolidation_gate.py` is on-demand. | `tests/` is excluded from `CloneDensity` fail gates; `consolidation_gate.py` runs manually/on-demand before refactoring PRs. |

---

## 2. High-Level Design (HLD)

### 2.1 Clone Detection & DTO Drift Pipeline
The duplication analysis pipeline executes in four deterministic stages, producing a unified JSON report (`artifacts/duplication/clone_report.json`), a GitHub-compatible SARIF 2.1.0 file (`artifacts/duplication/duplication.sarif`), and OpenTelemetry telemetry:

1. **Scope Discovery & Exclusion Filter:** Enumerates `.cs` and `.py` files under `src/dotnet/` and `src/python/jarvis_worker/`, strictly excluding `Generated/`, `generated/`, `tests/`, `*.g.cs`, `*.g.i.cs`, `obj/`, `bin/`, `__pycache__/`, and `.venv/`.
2. **Multi-Tier Clone Detection (Type-1 through Type-4):**
   - **Type-1 & Type-2 (`jscpd` + `rk_clone_scan.py`):** Tokenizes `.cs` via Agent 22's `DotNetCallGraphExtractor --mode tokens` and `.py` via `tokenize.generate_tokens`. Slides a `k = 30`-token Rabin-Karp rolling hash (`b = 257`, `q = 2^61 - 1`) with direct token-slice verification on hash hits. Type-1 compares raw tokens; Type-2 normalizes identifiers to `ID` and literals by kind (`NUM`, `STR`, `BOOL`, `NULL`).
   - **Type-3 (`ast_type3_detector.py`):** Parses function/method ASTs (`.cs` via `DotNetCallGraphExtractor --mode ast-pdg`, `.py` via `ast.parse`) and computes normalized Zhang-Shasha Tree Edit Distance `δ_norm(T1, T2) = δ(T1, T2) / max(|T1|, |T2|)`. Pairs with `δ_norm < θ_Type3` (`0.30`) are classified as Type-3 near-miss clones.
   - **Type-4 (`pdg_type4_detector.py`):** Because exact PDG subgraph isomorphism is **NP-complete** and intractable at repo scale, computes intra-procedural PDG vertex fingerprints `(in_deg, out_deg, k-hop_op_multiset)` (`k_hop = 2`) plus backward/forward slice dependency comparison to detect semantically equivalent retry loops, UIA polling loops, and OpenCV pipelines.
3. **Cross-Process `.proto` DTO Drift Gate (`check_dto_drift.py`):** Parses `schemas/ipc/*.proto` message definitions, verifies that `Generated/` (C#) and `generated/` (Python) artifacts match the `.proto` SHA-256 manifest, and scans non-generated `.cs` `record`/`class` and `.py` `BaseModel`/`dataclass` types for structural mirrors (`Jaccard >= 0.70` or `δ_norm < 0.35`).
4. **Budget Evaluation, Anti-Shortcut Reporting & On-Demand Consolidation (`M5` / `M6`):**
   - Computes `CloneDensity = ( Σ_{c∈C} N_c · L_c ) / TotalLOC` globally, per-domain, and per-PR diff, ranking top refactoring candidates by consolidation fraction `(N - 1) / N`.
   - Emits an explicit `SKIPPED: <file> — reason: <reason> — evidence: max δ_norm=<val>` record for every clean scanned file (zero silent skips).
   - Provides `consolidation_gate.py` as an **on-demand** refactoring pre-check (verifies parameterizability, differential property tests, and `>= 80%` branch/line coverage before merging clone classes).

### 2.2 Pipeline Architecture (Mermaid)

```mermaid
flowchart TD
    Trigger["CI / Pre-Commit Trigger (ci.yml)"] --> Orchestrator["scripts/ci/check_duplication.py"]
    Orchestrator --> Discovery["Scope Filter (src/dotnet, src/python; exclude Generated/, generated/, tests/)"]

    Discovery --> CSharpExtract["Agent 22 DotNetCallGraphExtractor (--mode tokens / ast-pdg)"]
    Discovery --> PyExtract["Python stdlib (tokenize + ast)"]

    CSharpExtract --> T12["Type-1 & Type-2: jscpd + rk_clone_scan.py (k=30)"]
    PyExtract --> T12
    CSharpExtract --> T3["Type-3: ast_type3_detector.py (Zhang-Shasha TED < 0.30)"]
    PyExtract --> T3
    CSharpExtract --> T4["Type-4: pdg_type4_detector.py (PDG Vertex Fingerprints)"]
    PyExtract --> T4

    Proto["schemas/ipc/*.proto (SSoT)"] --> DriftGate["check_dto_drift.py (Freshness + Mirror Check)"]
    Discovery --> DriftGate

    T12 --> Aggregator["Budget & Anti-Shortcut Aggregator"]
    T3 --> Aggregator
    T4 --> Aggregator
    DriftGate --> Aggregator

    Aggregator --> Report["artifacts/duplication/clone_report.json"]
    Aggregator --> Sarif["artifacts/duplication/duplication.sarif"]
    Aggregator --> OTel["OTel Span + Metrics"]
    Aggregator --> GateCheck{"Budgets & Drift Pass?"}
    GateCheck -->|Yes| Exit0["Exit 0 (Pass)"]
    GateCheck -->|No| Exit1["Exit 1 (Fail CI / Block PR)"]

    OnDemand["Developer Refactoring Request"] --> ConsGate["consolidation_gate.py (>=80% cov + Param + Diff Test)"]
```

### 2.3 CI Contracts & Integration
- **GitHub Actions (`.github/workflows/ci.yml`):**
  - Runs `duplication-gate` job after `dotnet-ci` / `python-ci` build Agent 22's `DotNetCallGraphExtractor` and `.proto` codegen.
  - **PR Mode (`--mode pr-diff --base-ref ${{ github.base_ref }}`):** Enforces `<= 2.0%` PR-diff `CloneDensity`, `<= 1.0%` in `Jarvis.Domain` / `jarvis_worker/domain/`, and `0` `.proto` DTO drift violations.
  - **Main / Push Mode (`--mode full`):** Enforces `<= 3.0%` whole-repo `CloneDensity`, `<= 1.0%` domain `CloneDensity`, `<= 3.5%` per-module advisory warning + `(N-1)/N` leaderboard, and `0` `.proto` DTO drift violations.
  - **Artifacts:** Uploads `artifacts/duplication/clone_report.json` and `artifacts/duplication/duplication.sarif` (`github/codeql-action/upload-sarif@v3`).
- **Pre-Commit (`.pre-commit-config.yaml`):** Runs fast `jscpd` + `check_dto_drift.py --staged` on staged `.cs`/`.py`/`.proto` files (`< 3s` target).

### 2.4 Non-Functional Requirements (NFRs) & Service-Level Objectives (SLOs)

| Metric / NFR | Target / SLO | Enforcement Mechanism |
|:---|:---|:---|
| **Full-Repo Scan Latency** | `<= 20 s` p95 on `windows-latest` (`<= 50k` LOC) | Parallel file tokenization + incremental AST/PDG hashing |
| **PR-Diff Scan Latency** | `<= 6 s` p95 (`<= 3 s` in pre-commit) | Scoped to changed files + candidate neighborhood |
| **Memory Ceiling** | `<= 512 MB` RSS during full scan | Streaming token windows; bounded PDG k-hop maps |
| **Detection Precision** | `>= 0.85` (maximizing `F1` on `calibration_corpus.json`) | Phase 1 defaults (`k=30, θ_Type3=0.30`); Phase 2 calibrated |
| **False-Positive Immunity** | `0` CI failures from `Generated/`, `generated/`, `tests/` | Explicit path/attribute exclusion + anti-shortcut audit |
| **Tool-Error Behavior** | Fail-closed (`exit 2`) on malformed `.proto` or extractor crash | Never silently pass when a parser or `.proto` file fails |

---

## 3. Low-Level Design (LLD)

### 3.1 `.jscpd.json` Configuration
Placed at repository root (`.jscpd.json`), governing Type-1/Type-2 baseline token scanning across `.NET 11` and `Python 3.13`:

```json
{
  "threshold": 3.0,
  "minTokens": 30,
  "minLines": 5,
  "maxLines": 500,
  "maxSize": "1mb",
  "mode": "strict",
  "format": ["csharp", "python"],
  "path": [
    "src/dotnet",
    "src/python/jarvis_worker"
  ],
  "ignore": [
    "**/Generated/**",
    "**/generated/**",
    "**/*.g.cs",
    "**/*.g.i.cs",
    "**/*.Designer.cs",
    "**/obj/**",
    "**/bin/**",
    "**/__pycache__/**",
    "**/.venv/**",
    "tests/**"
  ],
  "reporters": ["json", "console"],
  "output": "artifacts/duplication/jscpd",
  "absolute": false,
  "gitignore": true
}
```

### 3.2 Unified CI Entry Point (`scripts/ci/check_duplication.py`)
`scripts/ci/check_duplication.py` is the single CLI entry point invoked by `.github/workflows/ci.yml` and local developers. It orchestrates the modular detectors in `scripts/duplication/` and enforces all budgets.

- **CLI Signature:**
  ```powershell
  uv run python scripts/ci/check_duplication.py `
    --mode full `
    --config .jscpd.json `
    --proto-dir schemas/ipc `
    --dotnet-extractor tools/DotNetCallGraphExtractor/bin/Release/net11.0/DotNetCallGraphExtractor.exe `
    --output-json artifacts/duplication/clone_report.json `
    --output-sarif artifacts/duplication/duplication.sarif
  ```
- **Module Composition (`scripts/duplication/`):**
  - `rk_clone_scan.py`: Rabin-Karp rolling hash (`k = 30`, `b = 257`, `q = 2^61 - 1`) over normalized tokens (Type-1 raw, Type-2 normalized `ID`/`NUM`/`STR`/`BOOL`/`NULL`).
  - `ast_type3_detector.py`: Zhang-Shasha Tree Edit Distance on function-level ASTs (`θ_Type3 = 0.30`).
  - `pdg_type4_detector.py`: Intra-procedural PDG vertex fingerprinting `(in_deg, out_deg, 2-hop_op_multiset)` + slice dependency Jaccard similarity (`>= 0.80` flags Type-4 semantic clone).
  - `check_dto_drift.py`: Protobuf SSoT validator & cross-process DTO mirror detector.
  - `consolidation_gate.py`: **On-demand** `M6` refactoring gate (invoked via `--consolidate <clone_class_id>`, never blocks normal PRs).

### 3.3 Concrete Clone Thresholds & Budgets

| Scope / Tier | Parameter / Metric | Locked Value | CI Action |
|:---|:---|:---|:---|
| **Type-1 / Type-2** | Rolling-hash window `k`, base `b`, prime `q` | `k = 30`, `b = 257`, `q = 2^61 - 1` | Counted in `CloneDensity` |
| **Type-3 (AST TED)** | `δ_norm(T1, T2) = δ(T1, T2) / max(|T1|, |T2|)` | `< θ_Type3` (`0.30` Phase 1; calibrated `[0.10, 0.45]` Phase 2) | Counted in `CloneDensity` + SARIF |
| **Type-4 (PDG)** | Vertex fingerprint + slice Jaccard | `Jaccard >= 0.80` (`k_hop = 2`) | SARIF warning + `(N-1)/N` rank |
| **Whole Repository** | `CloneDensity` (`src/dotnet` + `src/python/jarvis_worker`) | `<= 3.0%` | **Exit 1** (Fail CI) |
| **Domain Core** | `Jarvis.Domain` + `jarvis_worker/domain/` | `<= 1.0%` | **Exit 1** (Fail CI) |
| **PR Diff** | Added/modified lines in PR | `<= 2.0%` | **Exit 1** (Block PR merge) |
| **Per-Module** | `Jarvis.UI`/`Host`, `Jarvis.Adapters.*`, `jarvis_worker/*` | `<= 3.5%` | **Warn** + emit top `(N-1)/N` targets |
| **On-Demand `M6`** | Pre-consolidation coverage (`coverlet` / `pytest-cov`) | `>= 80.0%` branch/line | Blocks `--consolidate` only |

### 3.4 Cross-Process DTO Drift Checks (`check_dto_drift.py`)
1. **Canonical `.proto` Parsing:** Parses all `schemas/ipc/*.proto` files to extract canonical `message` names and normalized `(field_name, proto_type)` sets (e.g., `IntentPayload`, `UiaElementSnapshot`, `OcrResult`, `ToolCallAction`, `SafetyGateVerdict`, `ContextBundle`).
2. **Generated Artifact Freshness Check:** Computes SHA-256 of `schemas/ipc/*.proto` and compares against `schemas/ipc/.proto-codegen.sha256` + checks existence of corresponding types in `src/dotnet/Jarvis.Adapters.Ipc/Generated/` and `src/python/jarvis_worker/adapters/ipc/generated/`. Stale or missing generated code fails CI (`exit 1`).
3. **Hand-Written Mirror Detection:** Scans all non-generated C# `record`/`class` declarations in `src/dotnet/` and Python `BaseModel`/`dataclass` classes in `src/python/jarvis_worker/`.
   - **Mapping:** Normalizes field names (`snake_case` <-> `PascalCase`) and types (`int32` <-> `int`, `string` <-> `str`, `bool` <-> `bool`, `repeated` <-> `list`).
   - **Trigger:** Any non-generated class matching a `.proto` message with field-set `Jaccard >= 0.70` or structural `δ_norm < 0.35` (or any duplicate `ActionStep` / tool-catalog schema diverging from `docs/prompts/system-prompt-v1.md`) fails CI with rule ID `JARVIS-DUP-DTO-001`.
   - **Allowed Domain Adapters:** Thin domain mappers in `Adapters` that convert generated Protobuf messages to Domain entities are permitted when they do not redefine raw IPC wire fields as standalone DTOs.

### 3.5 Error Handling, Anti-Shortcut Reporting & SARIF / OTel Output
- **Deterministic Exit Codes:**
  - `0`: All `CloneDensity` budgets and `.proto` DTO drift checks passed.
  - `1`: Budget exceeded (`> 3.0%` repo, `> 1.0%` domain, `> 2.0%` PR diff) or DTO drift violation detected.
  - `2`: Infrastructure/parser failure (missing `DotNetCallGraphExtractor`, malformed `.proto`, unreadable `.jscpd.json`, or `0` files scanned). Never fails open.
- **Anti-Shortcut JSON Report (`artifacts/duplication/clone_report.json`):**
  - Lists `summary` (`total_loc`, `clone_density`, `domain_density`, `pr_diff_density`, `dto_drift_count`), `clones` (ranked by `(N - 1) / N`), `dto_violations`, and `file_audit` where every clean scanned file has an explicit entry:
    `"SKIPPED: src/dotnet/Jarvis.Domain/Entities/TaskSaga.cs — reason: below_threshold — evidence: max δ_norm=0.74"`.
- **SARIF 2.1.0 (`artifacts/duplication/duplication.sarif`):**
  - Rule IDs: `JARVIS-DUP-T12` (Type-1/2), `JARVIS-DUP-T3` (Type-3), `JARVIS-DUP-T4` (Type-4), `JARVIS-DUP-DTO-001` (Protobuf DTO drift).
  - Includes primary and `relatedLocations` for clone pairs so GitHub Security / PR annotations highlight both sides.
- **OpenTelemetry Instrumentation:**
  - Span: `duplication.scan` with attributes `jarvis.duplication.mode`, `jarvis.duplication.files_scanned`, `jarvis.duplication.duration_ms`.
  - Metrics: `jarvis.duplication.clone_density` (gauge), `jarvis.duplication.dto_drift_violations` (counter), `jarvis.duplication.skipped_files` (counter).

### 3.6 Triad Test Strategy (`tests/python/duplication/`)
All test suites follow `12-docstrings-only.md` (Level 2.2 Docstrings-Only) and Triad coverage (`Positive`, `Negative`, `Edge-Case`):

| Category | Test File | What Is Verified |
|:---|:---|:---|
| **Positive** | `test_rk_and_ast_clones.py` | Detects injected Type-1 exact copy, Type-2 renamed-identifier copy, Type-3 near-miss (`δ_norm = 0.18 < 0.30`), and Type-4 semantically equivalent retry loop; verifies `SKIPPED` evidence emitted for clean files. |
| **Positive** | `test_dto_drift_proto.py` | Passes when `Generated/` & `generated/` match `schemas/ipc/*.proto` hashes; passes `check_duplication.py` with exit `0` on clean baseline. |
| **Negative** | `test_budget_and_drift_failures.py` | Exits `1` when injected clone pushes repo `> 3.0%`, `Jarvis.Domain` `> 1.0%`, or PR diff `> 2.0%`; exits `1` (`JARVIS-DUP-DTO-001`) on hand-written `IntentPayload` C# `record` or Python `BaseModel` mirror; exits `2` on missing `DotNetCallGraphExtractor` or malformed `.proto`. |
| **Edge-Case** | `test_exclusions_and_boundaries.py` | Confirms `Generated/`, `generated/`, `*.g.cs`, and `tests/` are excluded from `CloneDensity` fail gates; tests boundary `δ_norm == 0.30` (strictly `< 0.30`), empty files (`0` tokens), and `consolidation_gate.py` rejecting `< 80%` coverage. |
