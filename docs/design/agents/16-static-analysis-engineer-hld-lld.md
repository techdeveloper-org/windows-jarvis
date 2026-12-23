# Agent 16 HLD & LLD: `static-analysis-engineer`

> **Agent:** `static-analysis-engineer` (`agents/static-analysis-engineer/agent.md`)  
> **Skills:** `static-code-analysis-engine-core` (v1.0.1), `linting-style-governance-core` (v1.1.0)  
> **Status:** Locked Design Specification (Phase 1–5 Ready)  
> **Rule Baseline:** `C:\Users\techd\.claude\rules\12-docstrings-only.md` (Level 2.2)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership & Boundaries
Agent 16 (`static-analysis-engineer`) owns cross-language static-analysis configuration, code-smell thresholds, suppression governance, differential CI analysis integration, `12-docstrings-only.md` enforcement, and UTF-8 without BOM verification across the Windows Jarvis monorepo.

| Owned By Agent 16 | Explicitly Out of Scope (Delegated Owner) |
|:---|:---|
| `.editorconfig`, `Directory.Build.props`, `pyproject.toml` (`[tool.ruff]`, `[tool.mypy]`) | Security SAST / secret scanning (`security-defense-architect` / `sast-engineer` — Agents 09, 21) |
| Roslyn `CA*`/`IDE*`/`CS*` severity calibration for `.NET 11` (`net11.0-windows10.0.26100.0`) | Dependency CVE/SCA scanning (Agent 18 `dependency-vulnerability-analyst`) |
| `ruff` + `mypy --strict` configuration for `Python 3.13` | Clone/duplication detection (Agent 17 `code-duplication-analyst`) |
| `scripts/ci/check_docstrings_and_bom.py` (`12-docstrings-only.md` + UTF-8 no-BOM gate) | AST call-graph generation `ast_call_graph.json` (Agent 22 `ast-graph-engineer`) |
| `scripts/ci/check_suppressions.py` (suppression budget & `JR_m >= 0.5` gate) | `.github/workflows/ci.yml` runner orchestration (Agent 15 `devops-engineer`) |
| Enforcement Coverage Matrix & SARIF/OTel diagnostic emission | Architectural layer-dependency conformance (Agent 23 `architecture-conformance-auditor`) |

### 1.2 Locked Cross-Agent & Doubt Resolutions Applied
All 10 locked resolutions from `00-cross-agent-conflicts.md` and all 5 resolutions from `16-static-analysis-engineer-doubts.md` are enforced in this design:

1. **Repo & Project Naming (Conflict #1, Doubt #1):**
   - Solution at repo root: `Jarvis.sln`.
   - `.NET 11` projects under `src/dotnet/`: `Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`.
   - `Python 3.13` package under `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`).
   - Tests under `tests/dotnet/` and `tests/python/`.
2. **Generated Code Exclusions (Conflicts #1 & #2, Doubt #2):**
   - Protobuf generated code from `schemas/ipc/*.proto` (`**/Generated/**`, `**/generated/**`), `[LibraryImport]` P/Invoke source-generated files (`*.g.cs`), and `obj/**` / `bin/**` are explicitly excluded from `CS1591`, `ruff D100`–`D107`, `mypy --strict`, `check_docstrings_and_bom.py`, and suppression-budget checks.
3. **WPF Desktop STA Calibration (Conflict #5, Doubt #4):**
   - `Jarvis.Host.Windows` targets WPF `net11.0-windows10.0.26100.0` (`AllowsTransparency="True"`, Win32 hooks `WH_KEYBOARD_LL`/`WH_MOUSE_LL`, COM/STA `IUIAutomation`).
   - `<AnalysisLevel>latest-all</AnalysisLevel>` is paired with `.editorconfig` downgrades of `CA2007` (`ConfigureAwait` — invalid/unnecessary on WPF STA `SynchronizationContext`) and `CA1848` (`LoggerMessage` source-gen optional) to `suggestion` so Phase 1 builds are not blocked by false positives.
4. **Scope of `12-docstrings-only.md` Gate (Doubt #3):**
   - `scripts/ci/check_docstrings_and_bom.py` enforces `12-docstrings-only.md` **strictly on `src/`** (`src/dotnet/` and `src/python/`), exempting `tests/` and `scripts/` from inline-comment rejection while still enforcing UTF-8 without BOM across **all** tracked text/source/config/doc files.
   - Permitted inline comment prefixes inside `src/` function/method bodies: `# WHY:` / `// WHY:`, `TODO:`, `FIXME:`, and justified suppression tags (`# noqa: ...`, `# type: ignore[...]`, `# pragma warning disable ...`).
5. **Differential CI & Runner Partitioning (Conflict #10, Doubt #5):**
   - On `windows-latest` GitHub Actions runners (`.NET 11.0.x` via `actions/setup-dotnet@v4`, `Python 3.13`), Phase 1–2 PRs run full `dotnet build` / `ruff` / `mypy --strict` while the codebase is small; once Agent 22's `ast_call_graph.json` is available, PRs compute `Affected(S) = { v ∈ V : ∃ path s -> v in G^R for s ∈ S } ∪ S` for incremental runs, with full `O(N)` scans on `push` to `main` and nightly schedules.
   - Conflicts #3, #4, #6, #7, #8, #9 (canonical tool catalog, `600`-token system prompt ceiling, Python voice primary, Zero-LLM Tier 1, `B = 25,000` budget, kill-switch/HITL scoping) are respected as non-code-modifying domain invariants; static-analysis gates never rewrite or auto-fix `SEMANTIC_ADJACENT` or `BEHAVIORAL` logic in those modules.

---

## 2. High-Level Design (HLD)

### 2.1 Static Analysis Architecture
The static analysis pipeline uses a **single-pass multi-rule AST/semantic-model visitor architecture** (`static-code-analysis-engine-core` M1) combined with **cost-sensitive Bayes severity calibration** (`linting-style-governance-core` M1, M6):

- **.NET 11 Track (Roslyn):** `CompilationWithAnalyzers` evaluates `CS*` compiler diagnostics (including `CS1591` XML doc and `CS8600`–`CS8604` nullable reference types), `CA*` (.NET analyzers at `latest-all`), and `IDE*` code-style rules in a single syntax/semantic pass per project, emitting SARIF v2.1.0 (`ErrorLog`).
- **Python 3.13 Track (`ruff` + `mypy`):** `ruff` executes a single-pass Rust AST visitor across `E, W, F, I, B, UP, D, C901, SIM, ARG, PIE, PT, RUF` and emits SARIF v2.1.0. `mypy --strict` (with `pydantic.mypy`) performs full type checking across `src/python/jarvis_worker/`.
- **Custom Governance Track (`scripts/ci/`):**
  - `check_docstrings_and_bom.py`: Single-pass `tokenize` + `ast.walk` (Python) and lexical/brace-depth scanner (C#) over `src/` modified/new files (`git diff --diff-filter=AM`), plus strict UTF-8 no-BOM (`bytes[:3] != b"\xef\xbb\xbf"`) across all tracked files.
  - `check_suppressions.py`: Enforces per-module suppression caps (`0` in `Jarvis.Domain`, `<= 3` elsewhere), bans bare `# noqa` / `# type: ignore` / `#pragma warning disable`, and validates justification ratio `JR_m >= 0.5`.

```mermaid
flowchart TD
    Dev["Developer / Pre-Commit"] -->|"SYNTAX_ONLY auto-fix: ruff format, ruff check --fix I001, dotnet format whitespace"| Local["Local Working Tree"]
    Local -->|"git push / PR"| CI["GitHub Actions: windows-latest"]
    CI --> Diff{"PR Differential or Full Scan?"}
    Diff -->|"Phase 1-2 PR / main / nightly"| Full["Full O(N) Target Set"]
    Diff -->|"Phase 3+ PR with ast_call_graph.json"| Incr["Affected(S) = Reachable(G^R, S) U S"]
    Full --> DotNet[".NET 11: dotnet build -warnaserror (Roslyn CA/IDE/CS1591)"]
    Full --> PyRuff["Python 3.13: ruff check --output-format=sarif"]
    Full --> PyMypy["Python 3.13: mypy --strict src/python/jarvis_worker"]
    Full --> Custom["scripts/ci/check_docstrings_and_bom.py + check_suppressions.py"]
    Incr --> DotNet
    Incr --> PyRuff
    Incr --> PyMypy
    Incr --> Custom
    DotNet -->|"jarvis-dotnet.sarif"| Agg["SARIF & OTel Diagnostic Aggregator"]
    PyRuff -->|"jarvis-ruff.sarif"| Agg
    PyMypy -->|"mypy-junit / text -> SARIF"| Agg
    Custom -->|"doc-bom.sarif + OTel spans"| Agg
    Agg --> Gate{"Any Severity == error?"}
    Gate -->|"Yes"| Fail["Block Merge (Exit != 0)"]
    Gate -->|"No"| Pass["Pass Static Gate (Exit 0)"]
```

### 2.2 CI & IDE Contracts
- **IDE Contract (VS 2026 / VS Code / Rider):** `.editorconfig` and `Directory.Build.props` are loaded natively by Roslyn and `ruff`/`mypy` language servers, ensuring local IDE squiggles match CI `TreatWarningsAsErrors` 1:1.
- **Pre-Commit Contract (`.pre-commit-config.yaml`):** Runs **only** `SYNTAX_ONLY` idempotent fixers (`ruff format`, `ruff check --select I001 --fix`, `dotnet format whitespace`) plus `check_docstrings_and_bom.py --staged` so developers get sub-5s feedback without unattended semantic rewrites.
- **CI Contract (`.github/workflows/ci.yml`):** Invokes `dotnet build Jarvis.sln --configuration Release --no-restore`, `ruff check`, `mypy --strict`, `python scripts/ci/check_docstrings_and_bom.py --ci`, and `python scripts/ci/check_suppressions.py --ci`, uploading all `.sarif` artifacts to GitHub Code Scanning.

### 2.3 Non-Functional Requirements (NFRs) & SLOs
| Metric | Target SLO | Measurement & Enforcement |
|:---|:---|:---|
| Pre-commit hook latency (staged files) | `p95 <= 5.0 s` | Timed via `.pre-commit-config.yaml` + OTel span |
| Full CI static-analysis gate duration | `p95 <= 180 s` on `windows-latest` | GitHub Actions job step timing |
| Differential PR scan speedup (Phase 3+) | `>= 50%` reduction vs full `O(N)` | `Affected(S)` node count / `|V|` |
| False-Positive Rate (FPR) on `error` rules | `<= 0.5%` (`FPR_AND <= 0.0025` for smells) | Quantile calibration `α = 0.05` at `N >= 100` modules |
| Auto-fix idempotency | `100%` (`f(f(x)) == f(x)`) | CI verification `ruff format --check` after fix |
| `Jarvis.Domain` suppression count | `0` (hard invariant) | `check_suppressions.py` exit code `1` |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Configuration Paths & Specifications

#### 3.1.1 `.editorconfig` (Repo Root: `C:\Users\techd\Documents\workspace-spring-tool-suite-4-4.27.0-new\windows-jarvis\.editorconfig`)
```ini
root = true

[*]
charset = utf-8
end_of_line = crlf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 4

[*.{py,pyi,yml,yaml,toml,json,md,proto}]
end_of_line = lf

[*.{yml,yaml,json,md}]
indent_size = 2

[*.cs]
indent_size = 4
# Cyclomatic complexity <= 10 (error)
dotnet_diagnostic.CA1502.severity = error
dotnet_code_quality.CA1502.threshold = 10
# Maintainability & desktop STA calibrations (Doubt #4)
dotnet_diagnostic.CA2007.severity = suggestion
dotnet_diagnostic.CA1848.severity = suggestion
# Nullability & XML docs enforced as errors
dotnet_diagnostic.CS1591.severity = error
dotnet_diagnostic.CS8600.severity = error
dotnet_diagnostic.CS8602.severity = error
dotnet_diagnostic.CS8603.severity = error
dotnet_diagnostic.CS8604.severity = error
# Formatting remains warning/auto-fixable
dotnet_diagnostic.IDE0055.severity = warning

[src/dotnet/**/Generated/**/*.cs]
generated_code = true
dotnet_diagnostic.CS1591.severity = none
dotnet_diagnostic.CA1502.severity = none

[*.g.cs]
generated_code = true
dotnet_diagnostic.CS1591.severity = none
```

#### 3.1.2 `Directory.Build.props` (Repo Root: `Directory.Build.props`)
Applied to all projects under `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`) and `tests/dotnet/`:
```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0-windows10.0.26100.0</TargetFramework>
    <LangVersion>latest</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <AnalysisLevel>latest-all</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
    <ErrorLog>$(BaseIntermediateOutputPath)$(MSBuildProjectName).sarif,version=2.1</ErrorLog>
  </PropertyGroup>

  <PropertyGroup Condition="$(MSBuildProjectDirectory.Contains('tests'))">
    <GenerateDocumentationFile>false</GenerateDocumentationFile>
    <TreatWarningsAsErrors>false</TreatWarningsAsErrors>
  </PropertyGroup>
</Project>
```
- **Generated Code Exclusion:** `.editorconfig` (`generated_code = true` on `src/dotnet/**/Generated/**/*.cs` and `*.g.cs`) suppresses `CS1591` and `CA*` diagnostics inside Protobuf and `[LibraryImport]` P/Invoke generated files without disabling `<GenerateDocumentationFile>true</GenerateDocumentationFile>` for hand-written `src/` code.

#### 3.1.3 `pyproject.toml` (Repo Root: `pyproject.toml`)
```toml
[tool.ruff]
target-version = "py313"
line-length = 100
src = ["src/python", "tests/python"]
extend-exclude = [
    "src/python/jarvis_worker/**/generated/**",
    "**/Generated/**",
]

[tool.ruff.lint]
select = ["E", "W", "F", "I", "B", "UP", "D", "C901", "SIM", "ARG", "PIE", "PT", "RUF"]
ignore = ["D203", "D213"]

[tool.ruff.lint.per-file-ignores]
"tests/python/**/*.py" = ["D100", "D101", "D102", "D103", "D104", "D107", "ARG001"]
"scripts/**/*.py" = ["D100", "D103"]

[tool.ruff.lint.pydocstyle]
convention = "google"

[tool.ruff.lint.mccabe]
max-complexity = 10

[tool.mypy]
python_version = "3.13"
strict = true
plugins = ["pydantic.mypy"]
mypy_path = "src/python"
exclude = [
    "^src/python/jarvis_worker/.*/generated/",
]
```

### 3.2 `scripts/ci/check_docstrings_and_bom.py` & `scripts/ci/check_suppressions.py`

#### 3.2.1 `scripts/ci/check_docstrings_and_bom.py`
- **CLI Modes:** `--staged` (pre-commit `git diff --cached --diff-filter=AM`), `--ci` (PR diff `git diff origin/main...HEAD --diff-filter=AM`, or all tracked files on `main`), `--sarif <path>` (optional SARIF v2.1.0 output).
- **Check 1 — UTF-8 Without BOM (All Tracked Text/Source/Config/Doc Files):**
  - Reads raw bytes; fails with rule `WJ-BOM-001` (`error`) if `raw[:3] == b"\xef\xbb\xbf"` or if `raw.decode("utf-8")` raises `UnicodeDecodeError`.
  - Binary extensions (`.png`, `.ico`, `.exe`, `.dll`, `.onnx`, `.bin`, `.wav`) are skipped via extension allowlist/denylist.
- **Check 2 — `12-docstrings-only.md` Inline Narration Gate (`src/` Only):**
  - **Scope:** Strictly `src/dotnet/**/*.cs` and `src/python/**/*.py`, excluding `**/Generated/**`, `**/generated/**`, `obj/**`, `bin/**`, and `*.g.cs`.
  - **Python AST + Token Pass:** Uses `ast.parse` to collect `[node.lineno, node.end_lineno]` intervals for all `FunctionDef`, `AsyncFunctionDef`, and `ClassDef` bodies (excluding the docstring `Expr(Constant(str))` node). Iterates `tokenize.generate_tokens` once; any `COMMENT` token whose line falls inside a function/method body is rejected with rule `WJ-DOC-001` (`error`) unless it matches:
    `^#\s*(WHY:|TODO:|FIXME:|noqa:\s*\S+|type:\s*ignore\[.+\]|pragma:)`
  - **C# Lexical/Brace Pass:** Strips string/char literals and tracks brace depth `{` / `}` inside type/method declarations. Any `//` or `/* */` comment inside a method/accessor body (excluding XML `///` doc comments) is rejected with `WJ-DOC-001` (`error`) unless it matches:
    `^//\s*(WHY:|TODO:|FIXME:|pragma\s+warning\s+(disable|restore)\s+\S+)`

#### 3.2.2 `scripts/ci/check_suppressions.py`
- Scans `src/dotnet/` and `src/python/` (excluding generated paths) for `# noqa`, `# type: ignore`, `#pragma warning disable`, and `[SuppressMessage]`.
- Enforces:
  - **Domain Zero-Tolerance:** `Jarvis.Domain` (`src/dotnet/Jarvis.Domain/` and `src/python/jarvis_worker/domain/`) allows **`0`** suppressions (`WJ-SUP-001`).
  - **Module Budget:** Max `3` suppressions per module elsewhere (`WJ-SUP-002`).
  - **No Bare Suppressions:** `# noqa` without rule code or `# type: ignore` without `[code]` fails (`WJ-SUP-003`).
  - **Justification Ratio:** `JR_m >= 0.5` (at least 50% of suppressions include an inline `-- <reason>` or `Justification = "..."` explanation) (`WJ-SUP-004`).

### 3.3 Concrete Analyzer Rules, Code-Smell Thresholds & Enforcement Matrix

| Rule / Smell ID | Target | Threshold / Predicate | Severity |
|:---|:---|:---|:---|
| `CS1591` / `D100`–`D107` | Public/protected types & members | Missing XML doc / Google docstring | `error` |
| `CS8600`–`CS8604` / `mypy --strict` | Nullability & type annotations | Any untyped or nullable dereference | `error` |
| `CA1502` / `C901` | Method/function complexity | Cyclomatic complexity `V(G) > 10` | `error` |
| `WJ-SM-LONG-METHOD` | Method/function smell | `LOC(m) > 50 AND CC(m) > 10` | `warning` (escalates to `error` after `N >= 100` calibration) |
| `WJ-SM-GOD-CLASS` | Class smell | `LOC(c) > τ_LOC_G AND CBO(c) > τ_Co AND LCOM(c) > τ_LCOM` | `warning` (`α = 0.05` quantile calibration) |
| `WJ-BOM-001` | All tracked text files | `raw[:3] == b"\xef\xbb\xbf"` or invalid UTF-8 | `error` |
| `WJ-DOC-001` | `src/` method bodies | Inline narration comment not matching `WHY:`/`TODO:`/`FIXME:`/suppression | `error` |
| `WJ-SUP-001`..`004` | `src/` suppressions | `Jarvis.Domain > 0`, module `> 3`, bare suppression, `JR_m < 0.5` | `error` |
| `IDE0055` / `E501` / `I001` | Formatting & import sort | Style / line length `> 100` | `warning` (`SYNTAX_ONLY` auto-fix) |

### 3.4 Error Handling, SARIF v2.1.0 & OpenTelemetry Output
- **Deterministic Exit Codes:**
  - `0`: Zero `error`-level diagnostics (`warning`/`suggestion` allowed).
  - `1`: One or more `error`-level diagnostics detected (CI gate fails).
  - `2`: Tool/invocation error (malformed `git diff`, unreadable file, invalid CLI flag) — fails closed in CI (`--ci`), never silently passes.
- **SARIF v2.1.0 Emission:**
  - Roslyn writes `$(BaseIntermediateOutputPath)$(MSBuildProjectName).sarif`.
  - `ruff check --output-format=sarif --output-file=artifacts/sarif/ruff.sarif`.
  - `check_docstrings_and_bom.py --sarif artifacts/sarif/doc-bom.sarif` writes valid SARIF v2.1.0 `runs[].results[]` with `ruleId`, `level`, `locations[].physicalLocation` (`uri`, `region.startLine`).
- **OpenTelemetry (OTel) Instrumentation:**
  - `check_docstrings_and_bom.py` and `check_suppressions.py` emit optional OTel JSON spans (`static_analysis.gate.duration_ms`, `static_analysis.files_scanned`, `static_analysis.errors_count`, `static_analysis.bom_failures`) when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, supporting CI SLO tracking without adding runtime dependencies to `Jarvis.Host.Windows`.

### 3.5 Triad Test Strategy (`tests/python/ci/` & `tests/dotnet/`)
Following `35-positive-testing-standards.md`, `36-negative-testing-standards.md`, and `37-edge-case-testing-standards.md`:

| Test Category | Target | Concrete Test Cases |
|:---|:---|:---|
| **Positive** | `check_docstrings_and_bom.py`, `check_suppressions.py`, Roslyn/Ruff | Valid Google docstrings & XML `///` docs pass; `# WHY: ...` and `// WHY: ...` inside bodies pass; `TODO:`/`FIXME:` pass; `tests/` & `scripts/` inline comments are exempted; `Jarvis.Domain` with `0` suppressions passes; UTF-8 no-BOM passes. |
| **Negative** | `check_docstrings_and_bom.py`, `check_suppressions.py`, Roslyn/Ruff | `# increment counter` inside `src/python/` function fails `WJ-DOC-001`; `// drain queue` inside `src/dotnet/` method fails `WJ-DOC-001`; `\xEF\xBB\xBF` BOM header fails `WJ-BOM-001`; missing `///` on public C# class fails `CS1591`; bare `# noqa` fails `WJ-SUP-003`; suppression in `Jarvis.Domain` fails `WJ-SUP-001`. |
| **Edge-Case** | `check_docstrings_and_bom.py`, `Directory.Build.props` | Files in `src/dotnet/**/Generated/` and `*.g.cs` with missing docstrings/comments are excluded and pass; string literals containing `"// not a comment"` or `"# not a comment"` do not trigger `WJ-DOC-001`; empty 0-byte `.py`/`.cs` files pass `WJ-BOM-001`; CRLF vs LF line endings do not cause false positives; `Stryker.NET` / `mutmut` remain advisory in Phase 1 if `.NET 11` is unsupported. |
