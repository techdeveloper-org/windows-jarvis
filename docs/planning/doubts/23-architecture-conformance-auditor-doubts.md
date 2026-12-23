# Agent 23 Doubts: `architecture-conformance-auditor`

> **Plan File:** [`23-architecture-conformance-auditor-plan.md`](../agents/23-architecture-conformance-auditor-plan.md)  
> **Status:** Resolved

1. **Question:** What are the exact finalized `.NET` assembly names and `Python` package names for `config/architecture/allowed_edges.json`, `HexagonalDependencyTests.cs`, and `[tool.importlinter]`?
   - *Context / Why it matters:* Agent 23 assumes `Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.*`, `Jarvis.Host.Windows`, and `jarvis_worker.{domain,application,adapters,host}`, which conflict with Agent 21 (`src/dotnet/Jarvis.*`) and Agent 25 (`src/Jarvis.Hud`, `src/jarvis_core`). `NetArchTest.Rules` and `import-linter` fail immediately if assembly/module names do not match the actual projects.
   - **Resolution:** **Resolved.** Lock **`src/dotnet/Jarvis.{Domain,Application,Adapters.Ipc,Adapters.Windows,Host.Windows}`** and **`src/python/jarvis_worker/{domain,application,adapters,host}`** (`tests/dotnet/Jarvis.ArchitectureTests/`).

2. **Question:** Are `Pydantic` (`BaseModel`) or `System.Text.Json` serialization attributes allowed inside `Domain`, or must `Jarvis.Domain` / `jarvis_worker.domain` be 100% stdlib-only?
   - *Context / Why it matters:* `FF-01-DOTNET-HEX` and `FF-02-PYTHON-HEX` enforce `0` illegal edges out of `Domain`. Meanwhile, `03-orchestrated-master-plan.md` (§3) uses Pydantic v2 `ActionPlan` models. If `ActionPlan` or domain entities inherit from `pydantic.BaseModel` in `domain/`, `import-linter` needs an explicit allowlist entry in `allowed_edges.json` or `Domain` must use pure `@dataclass`/POCOs with adapter DTOs.
   - **Resolution:** **Resolved.** Keep `Jarvis.Domain` and `jarvis_worker.domain` **100% stdlib/BCL-only** (`@dataclass(frozen=True)` / C# `readonly record struct`); keep Pydantic v2 models and Protobuf DTOs in `Application`/`Adapters`.

3. **Question:** Where will ADRs be stored, what machine-readable format will `audit_architecture.py` parse for `FF-05-ADR-DRIFT`, and where is `artifacts/arch/drift_history.jsonl` persisted?
   - *Context / Why it matters:* Currently only `docs/planning/` and `docs/prompts/` exist (no `docs/adr/` directory). Computing `DriftFraction(t)` and `DriftDelta(t) <= 0` requires both a standardized ADR format for declared architectural edges and persistent storage of `drift_history.jsonl` across CI runs (e.g., committed in-repo vs. CI cache/artifact).
   - **Resolution:** **Resolved.** Store ADRs in **`docs/adr/ADR-NNNN-*.md`** with a standard `## Architectural Edges` YAML block, and persist `drift_history.jsonl` in CI artifacts + `main` branch cache.

4. **Question:** Are `Domain` / DTO-heavy assemblies exempt from `FF-04-MAIN-SEQ-D` (`Warn D > 0.70`), and should `FF-04` still report metrics when `FF-03-CYCLE-DFS` fails?
   - *Context / Why it matters:* Concrete domain value objects (`ScreenPoint`, `BoundingBox`, `UiElementNode` in `03-orchestrated-master-plan.md` §1) with zero outgoing dependencies (`I = 0`) and concrete classes (`A = 0`) naturally yield `D = |0 + 0 - 1| = 1.0`, which would permanently trigger `D > 0.70` warnings unless `Domain` is excluded or uses interfaces.
   - **Resolution:** **Resolved.** **Exempt `Jarvis.Domain` and `jarvis_worker.domain`** from `FF-04-MAIN-SEQ-D` (value objects naturally have `D ≈ 1.0`), and still report `FF-04` metrics even when `FF-03` fails.

5. **Question:** Should `architecture-conformance.yml` (`FF-06-HOLISTIC-GATE`) allow missing Phase 2–4 layers (`Adapters.OpenCv`, `jarvis_worker.adapters.llm`) to be skipped during Phase 1, or will all empty project/package skeletons be scaffolded upfront?
   - *Context / Why it matters:* `import-linter` and `NetArchTest` error out if configured modules/assemblies do not exist yet.
   - **Resolution:** **Resolved.** Scaffold empty Phase 1–4 project/package skeletons upfront in Phase 1 (or use `ignore_imports_not_found` per phase) so `FF-06` runs cleanly from Day 1.
