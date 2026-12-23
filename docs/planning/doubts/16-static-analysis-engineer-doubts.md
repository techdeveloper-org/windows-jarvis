# Agent 16 Doubts: `static-analysis-engineer`

> **Plan File:** [`16-static-analysis-engineer-plan.md`](../agents/16-static-analysis-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** What is the exact `.NET 11` solution/project structure (e.g., `Jarvis.sln`, `Jarvis.Domain`, `Jarvis.UI`, `Jarvis.Native`) and `src/` folder layout, and should we lock those names before configuring `Directory.Build.props`, `pyproject.toml`, and `check_suppressions.py`?
   - *Context / Why it matters:* Agent 16 enforces `0` suppressions specifically in `Jarvis.Domain`, Agent 17 references `src/Jarvis.Domain/Generated/`, `src/jarvis_python/contracts/generated/`, `Jarvis.UI`, `Jarvis.Native`, `jarvis_python`, and Agent 18 references `Jarvis.sln`. If paths or assembly names change in Phase 1, suppression budgets and CI scripts will silently skip modules or fail.
   - **Resolution:** **Resolved.** Lock `Jarvis.sln` + `src/dotnet/Jarvis.{Domain,Application,Adapters.Ipc,Adapters.Windows,Host.Windows}` and `src/python/jarvis_worker/` before writing `Directory.Build.props`, `pyproject.toml`, and `check_suppressions.py`.

2. **Question:** Should generated files—specifically Agent 17's `src/Jarvis.Domain/Generated/` (`NJsonSchema`/`Corvus.JsonSchema`) and `src/jarvis_python/contracts/generated/` (`datamodel-code-generator`), plus Agent 2's `[LibraryImport]` P/Invoke source-generated files (`*.g.cs`)—be explicitly excluded from `CS1591`, `ruff D100`–`D107`, `mypy --strict`, and `check_docstrings_and_comments.py`?
   - *Context / Why it matters:* `Directory.Build.props` sets `<GenerateDocumentationFile>true</GenerateDocumentationFile>` + `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` (`CS1591` = build error), and `pyproject.toml` enables `D100`–`D107` and `strict = true`. Without explicit exclusions for generated code, IPC schema generation and P/Invoke marshaling will immediately break the build.
   - **Resolution:** **Resolved.** Exclude `**/Generated/**`, `**/generated/**`, `obj/**`, and `*.g.cs` from `CS1591`, `ruff D100`–`D107`, `mypy --strict`, and `check_docstrings_and_comments.py`.

3. **Question:** Does `scripts/analysis/check_docstrings_and_comments.py` (enforcing `12-docstrings-only.md`) apply only to `src/`, or also to `tests/` and `scripts/`—and what exact comment prefixes are permitted alongside `# WHY:` / `// WHY:`?
   - *Context / Why it matters:* `check_docstrings_and_comments.py` rejects any inline comment inside function/method bodies unless it matches `TODO:`, `FIXME:`, suppression markers, or `# WHY:` / `// WHY:`. Applying this blindly to `tests/` can block standard test-section or fixture notes, and misaligned suppression syntax could conflict with `check_suppressions.py` (`JR_m >= 0.5`).
   - **Resolution:** **Resolved.** Scope `check_docstrings_and_comments.py` strictly to `src/` (exempt `tests/` and `scripts/`), permitting `# WHY:` / `// WHY:`, `TODO:`, `FIXME:`, and justified suppression tags (`# noqa:` / `# pragma warning disable`).

4. **Question:** Are `.NET 11.0.101`, `Python 3.13.17`, `ruff`, and `mypy` available on the GitHub Actions Windows runner without preview flags, and which noisy `<AnalysisLevel>latest-all</AnalysisLevel>` rules (e.g., `ConfigureAwait` or `LoggerMessage` rules) should be downgraded in `.editorconfig` for a desktop STA WinUI/WPF/tray app?
   - *Context / Why it matters:* Combining `latest-all` with `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` in a `.NET 11` desktop app with COM/STA (`IUIAutomation`, `WH_KEYBOARD_LL`) can block Phase 1 compilation on analyzer rules that do not apply to desktop STA threads.
   - **Resolution:** **Resolved.** `actions/setup-dotnet@v4` (`11.0.x`) + `ruff`/`mypy` run on `windows-latest`; downgrade `CA2007` (`ConfigureAwait` — not used in WPF/STA) and `CA1848` (`LoggerMessage` source-gen optional) to `suggestion` in `.editorconfig`.

5. **Question:** For §1.2 Differential CI Analysis (`Affected(S)` over static import/project graph `G`), should Agent 16 build its own lightweight dependency walker or consume `ast_call_graph.json` from Agent 22 (`ast-graph-engineer`)—and should PRs still run full `dotnet build` / `ruff` while the codebase is small?
   - *Context / Why it matters:* Agent 22 owns `ast_call_graph.json`, while Agent 15 owns `.github/workflows/ci.yml`. Duplicating a graph builder risks inconsistent incremental CI behavior and wasted Phase 1 effort.
   - **Resolution:** **Resolved.** Run full `dotnet build` / `ruff` / `mypy` on PRs during Phase 1–2 while the codebase is small, and consume Agent 22's `ast_call_graph.json` for `Affected(S)` differential CI once available.
