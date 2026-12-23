# 16 — Static Analysis Engineer Implementation Plan: Windows Jarvis

**Agent:** `static-analysis-engineer` (`agents/static-analysis-engineer/agent.md`)  
**Skills Cited:**
- `skills/static-code-analysis-engine-core/SKILL.md` (v1.0.1) — Single-pass multi-rule AST/CFG visitor architecture, multi-metric AND-condition code-smell predicates, Precision/Recall/F1 rule tuning, percentile-based FPR threshold derivation, dependency-graph-reachability differential CI analysis, CI-gate economics (M1–M6)
- `skills/linting-style-governance-core/SKILL.md` (v1.1.0) — Cost-sensitive Bayes severity calibration, auto-fix idempotency & semantic-preservation classification (`SYNTAX_ONLY` / `SEMANTIC_ADJACENT` / `BEHAVIORAL`), cross-language taxonomy mapping, OR-gated suppression-comment governance, fingerprint-keyed ratchet rollout, §8 Policy-to-Enforcement-Gate Traceability (M1–M6, §8)
- **Rule Referenced:** `C:\Users\techd\.claude\rules\12-docstrings-only.md` (Level 2.2 — Docstrings-Only, zero inline narration comments)

**Scope Boundary:** This plan owns cross-language static-analysis configuration, code-smell thresholds, differential analysis design, `12-docstrings-only.md` automated enforcement, UTF-8 without BOM verification, suppression governance, and the Enforcement Coverage Matrix. It does **not** perform security SAST/secret scanning (owned by `devops-engineer` / `security-defense-architect`).

---

## 1. Rule-Engine Architecture & Differential CI Design (`static-code-analysis-engine-core` M1, M5)

### 1.1 Single-Pass Multi-Rule Visitor Architecture (`M1`)
- **C# `.NET 11` (Roslyn):** `CompilationWithAnalyzers` executes all `CA*`, `IDE*`, `CS*`, and custom `DiagnosticAnalyzer` rules in one syntax/semantic-model walk (eliminating `(k - 1)·c_trav·n` redundant traversals).
- **Python `3.13` (`ruff` + custom AST checker):** `ruff` runs a single-pass Rust AST visitor across `E`, `W`, `F`, `D`, `B`, `C901`, `UP`, `I`, `SIM`, `RUF`. Our custom `12-docstrings-only.md` checker (`scripts/analysis/check_docstrings_and_comments.py`) runs a single `ast.walk` + `tokenize.generate_tokens` pass per file.

### 1.2 Differential / Incremental CI Analysis (`M5`)
On PRs, compute `Affected(S) = { v ∈ V : ∃ path s -> v in G^R for s ∈ S } ∪ S` from `git diff` over the static import/project graph `G`, running full `O(N)` scans on `push` to `main` and nightly schedules.

---

## 2. Cross-Language Tooling & Configuration

### 2.1 C# `.NET 11` (`Directory.Build.props` + `.editorconfig`)
- `<Nullable>enable</Nullable>`, `<ImplicitUsings>enable</ImplicitUsings>`, `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`, `<AnalysisLevel>latest-all</AnalysisLevel>`, `<EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>`, `<GenerateDocumentationFile>true</GenerateDocumentationFile>` (makes `CS1591` missing XML doc a build error).
- `.editorconfig`: `charset = utf-8` (without BOM), `dotnet_diagnostic.CA1502.severity = error` (`max_cyclomatic_complexity = 10`).

### 2.2 Python `3.13` (`pyproject.toml`)
- **`[tool.ruff]`:** `target-version = "py313"`, `line-length = 100`, `select = ["E", "W", "F", "I", "B", "UP", "D", "C901", "SIM", "ARG", "PIE", "PT", "RUF"]`, `pydocstyle.convention = "google"` (`D100`–`D107`), `mccabe.max-complexity = 10`.
- **`[tool.mypy]`:** `python_version = "3.13"`, `strict = true`, `plugins = ["pydantic.mypy"]`.

---

## 3. Severity Calibration, Smell Thresholds & Suppression Governance

### 3.1 Cost-Sensitive Bayes Severity Calibration (`M1`, `M6`)
- **`error` (CI-Blocking):** Null-safety/type errors (`CS8600+`, `mypy --strict`), missing public docstrings (`CS1591`, `ruff D100`–`D107`), inline narration comments in new/modified functions, cyclomatic complexity `> 10` (`CA1502`, `C901`), UTF-8 BOM violations.
- **`warning` / Pre-Commit Auto-Fix:** Pure style/formatting (`IDE0055`, `E501`, `I001`).

### 3.2 Multi-Metric Code-Smell Predicates (`M2`, `M3`, `M4`)
- **Long Method:** `LOC(m) > 50 AND CC(m) > 10`.
- **God Class:** `LOC(c) > τ_LOC_G AND CBO(c) > τ_Co AND LCOM(c) > τ_LCOM`.
- **Calibration:** Derive `τ = Quantile_{1-α}(s(x) | known_clean)` at `α = 0.05` (`FPR_AND ≈ 0.0025`) once `N >= 100` clean modules exist.

### 3.3 Auto-Fix Safety & Suppression Governance (`M2`, `M4`, `M5`, `M6`)
- Only `SYNTAX_ONLY` idempotent fixers (`ruff format`, `dotnet format whitespace`, `I001`) run unattended in pre-commit; `SEMANTIC_ADJACENT` (`SIM`, `B`) and `BEHAVIORAL` refactors never auto-apply unattended.
- **Suppressions:** Max `3` per module (`0` in `Jarvis.Domain`), mandatory justification (`JR_m >= 0.5`), bare `# noqa` / `# type: ignore` blocked.
- **Ratchet:** Fingerprint-keyed `(file, rule_id, sha256(ast_span))` with `90-day` staleness re-triage if ever needed.

---

## 4. Automated `12-docstrings-only.md` & UTF-8 No-BOM Gates

1. **`scripts/analysis/check_docstrings_and_comments.py`:** Parses modified/new `.py` and `.cs` files from `git diff --diff-filter=AM`. Rejects any inline comment inside function/method bodies unless it matches `TODO:`, `FIXME:`, suppression markers, or `# WHY:` / `// WHY:` algorithm notes.
2. **`scripts/analysis/check_utf8_nobom.py`:** Verifies first 3 bytes `!= b"\xef\xbb\xbf"` and strict UTF-8 decoding across all tracked source/config/doc files.

---

## 5. Enforcement Coverage Matrix (`linting-style-governance-core` §8)

| Stated Rule | Mechanically Checkable? | Enforcement Mechanism | Status |
|:---|:---|:---|:---|
| Public/protected docstrings in C# | Yes | `CS1591` + `TreatWarningsAsErrors` | `ENFORCED` |
| Public/protected docstrings in Python | Yes | `ruff D100`–`D107` | `ENFORCED` |
| Zero inline narration comments (`12-docstrings-only.md`) | Yes | `check_docstrings_and_comments.py` | `ENFORCED` |
| Explain *why* not *what* in allowed comments | No (semantic) | Human code review | `NOT-MECHANICALLY-CHECKABLE` |
| Strict typing / nullable | Yes | `mypy --strict` + `<Nullable>enable</Nullable>` | `ENFORCED` |
| Cyclomatic complexity `V(G) <= 10` | Yes | `CA1502` + `ruff C901` | `ENFORCED` |
| UTF-8 without BOM | Yes | `check_utf8_nobom.py` | `ENFORCED` |
| Suppression justification `JR_m >= 0.5` | Yes | `check_suppressions.py` | `ENFORCED` |

---

## 6. Affected Files & Verification Plan
- **Files:** `.editorconfig`, `Directory.Build.props`, `pyproject.toml`, `scripts/analysis/check_utf8_nobom.py`, `scripts/analysis/check_docstrings_and_comments.py`, `scripts/analysis/check_suppressions.py`, `.github/workflows/ci.yml`, `.pre-commit-config.yaml`.
- **Verification:** `CS1591` & `CS8602` fail `dotnet build`; `ruff` + `mypy --strict` pass; unit tests confirm `check_docstrings_and_comments.py` rejects `# increment counter` and allows `# WHY:` / `# TODO:`; `check_utf8_nobom.py` rejects `\xEF\xBB\xBF`.
