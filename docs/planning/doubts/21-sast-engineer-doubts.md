# Agent 21 Doubts: `sast-engineer`

> **Plan File:** [`21-sast-engineer-plan.md`](../agents/21-sast-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** What is the canonical source directory layout and project/package naming across `.NET 11` and `Python 3.13`?
   - *Context / Why it matters:* Agent 21 targets `src/dotnet/Jarvis.*` and `src/python/jarvis_worker/`, whereas Agent 23 targets `Jarvis.Domain` / `Jarvis.Host.Windows` / `jarvis_worker.domain` (with `tests/Jarvis.ArchitectureTests/`), and Agent 25 targets `src/Jarvis.Hud/Resources/` and `src/jarvis_core/locales/`. Since no `src/` directories exist yet (Phase 0 complete), guessing the wrong paths will cause `.semgrep/dotnet-win32.yml`, `.semgrep/python-worker.yml`, and `bandit -r` in `sast-security-gate.yml` to scan non-existent folders and silently pass with 0 findings.
   - **Resolution:** **Resolved.** Lock **`src/dotnet/Jarvis.*`** and **`src/python/jarvis_worker/`** as canonical source roots; update Agent 23 & 25 paths to match.

2. **Question:** Is the GitHub repository public (or licensed with GitHub Advanced Security), and which pinned commit SHA should be used for `github/codeql-action/upload-sarif`?
   - *Context / Why it matters:* Agent 21's CI pipeline uploads `roslyn.sarif`, `semgrep.sarif`, and `bandit.sarif` via `github/codeql-action/upload-sarif`. On private repos without GHAS, SARIF upload fails the workflow. Knowing this upfront determines whether SARIF stays as a downloadable CI artifact (`artifacts/sast/sast_findings.json`) or uploads to GitHub Code Scanning.
   - **Resolution:** **Resolved.** Always save `artifacts/sast/sast_findings.json` + `.sarif` as CI artifacts, and run `github/codeql-action/upload-sarif` (pinned by commit SHA) conditionally when the repo is public or GHAS is enabled (`continue-on-error: true` fallback).

3. **Question:** What are the exact Python sanitizer function names for the custom `CWE-78/22` taint-flow rule (`extract_ocr_text`, `query_ui_tree`, `llm_plan_response` -> `subprocess.*`, `open()`, `os.remove`)?
   - *Context / Why it matters:* Agent 21's Semgrep rule requires untrusted sources to pass through `validate_action_schema` or `canonicalize_allowed_path`. However, `03-orchestrated-master-plan.md` (§3) specifies Pydantic v2 `ActionPlan` validation in Python and a 5-stage mediation layer (§7), and OCR/UIA originate in `.NET 11` before crossing Named Pipe IPC. If Agents 3/7/9 use `ActionPlan.model_validate` or different helper names, Semgrep will flood PRs with `HIGH`/`CRITICAL` false positives.
   - **Resolution:** **Resolved.** Recognize `ActionPlan.model_validate_json`, `validate_action_schema`, and `canonicalize_allowed_path` as canonical sanitizers in `.semgrep/python-worker.yml`.

4. **Question:** Which exact NuGet Roslyn analyzer packages provide `CA2100`, `CA3001–CA3012`, and `CA5350–CA5405` on `.NET 11` (`11.0.101`), and should `TreatWarningsAsErrors` apply to them from Phase 1?
   - *Context / Why it matters:* Several `CA3001–CA3012` rules historically live in external packages (`Microsoft.CodeAnalysis.NetAnalyzers` or `SecurityCodeScan`) whose compatibility with `.NET 11.0.101` needs confirmation before wiring `Directory.Build.props` and `roslyn.sarif` generation.
   - **Resolution:** **Resolved.** Use built-in .NET SDK `Microsoft.CodeAnalysis.NetAnalyzers` (`<AnalysisModeSecurity>All</AnalysisModeSecurity>`) for `CA2100`/`CA3001–CA3012`/`CA5350–CA5405` on `.NET 11.0.101` with `TreatWarningsAsErrors` enabled from Phase 1.

5. **Question:** Who is authorized to populate `approved_by` in `.sast-suppressions.json` and own `accepted_risk` for `HIGH` findings (with `<= 4h` CRITICAL / `<= 24h` HIGH triage SLAs)?
   - *Context / Why it matters:* Bare `# nosec` / `# pragma warning disable` are blocked, and `aggregate_sast.py` fails on missing `approved_by` or expired suppressions (`<= 90 days`). For an open-source repo, the maintainer/reviewer handle(s) and whether `HIGH` gates start in blocking vs. advisory mode during Phase 1 bootstrap must be decided.
   - **Resolution:** **Resolved.** Repo maintainer(s) in `CODEOWNERS` own `approved_by` in `.sast-suppressions.json`; `CRITICAL` is blocking from Phase 1, `HIGH` is advisory in Phase 1 bootstrap and blocking from Phase 2+.
