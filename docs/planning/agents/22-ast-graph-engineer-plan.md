# 22 — AST Graph Engineer Implementation Plan: Windows Jarvis

**Agent:** `ast-graph-engineer` (`agents/ast-graph-engineer/agent.md`)  
**Skills Cited:**
- `skills/ast-call-graph-engineering/SKILL.md` (v1.0.1) — AST construction, CHA, RTA, Andersen's points-to analysis, multi-language AST extraction, special call-graph sources, M1–M6.
- `skills/dead-code-detection/SKILL.md` (v1.0.1) — 5-level dead code scope, CHA reachability bounds, OO liveness, Composite Dead Code Index (DCI) with AHP weights (`CR < 0.10`), REMOVE/ARCHIVE/REVIEW/RETAIN tiers.

**Scope Boundary:** This plan owns **cross-language AST parsing, inter-procedural static call-graph construction (`ast_call_graph.json`), entry-point reachability path export for `dependency-vulnerability-analyst` (Agent 18), and dead-code / unreachable symbol detection (`dead_code_report.json`) in CI**.

---

## 1. Cross-Language AST & Call-Graph Pipeline (`.NET 11` + `Python 3.13`)

- **`.NET 11` (Roslyn Semantic Model):** `tools/ast-graph/DotNetCallGraphExtractor/` uses `Microsoft.CodeAnalysis.CSharp` + `MSBuildWorkspace` on `Jarvis.sln`.
  - **Phase 1 (CHA):** Sound baseline resolving virtual/interface dispatch over `subtypes(T_decl)`.
  - **Phase 2 (RTA):** `(LiveTypes, LiveMethods)` worklist tracking `new T()` and DI `ServiceCollection` registrations to prune uninstantiated edges (`30–50%` reduction).
  - **Phase 3 (Andersen's CI):** Optional for critical safety paths (`|V_M| < 5,000`).
  - Reflection (`MethodInfo.Invoke`) tagged `UNRESOLVED_REFLECTION`.
- **`Python 3.13` (`scripts/ast/python_call_graph.py`):** Uses `ast.parse()`, import tables, class MRO (`C3`), and type hints; dynamic `getattr`/`importlib` tagged `UNRESOLVED_REFLECTION`. Cross-process Named Pipe RPC handlers linked via `IPC_NAMED_PIPE` metadata edges.

---

## 2. Entry-Point Reachability Export for Agent 18 (`ast_call_graph.json`)

- **Entry Set `E`:** `.NET` (`Program.Main`, tray/WinUI handlers, `WH_*_LL` hooks, `BackgroundService`, `NamedPipeRpcServer`) + `Python` (`jarvis_worker.__main__`, RPC loop, Silero VAD/`faster-whisper` callbacks). Test entry points tagged `TEST_ONLY`.
- **Shortest BFS Paths:** For every external NuGet/PyPI symbol, emit `reachable_from_entry`, `entry_points`, `shortest_paths`, and `unresolved_reflection_in_chain` inside `external_symbol_reachability` so Agent 18 classifies CVEs as `REACHABLE (1.0)`, `UNKNOWN_REACHABILITY (0.3)`, or `UNREACHABLE (0.0)`.

---

## 3. Dead-Code & Unreachable Symbol Detection (`dead_code_report.json`)

- **Sound CHA Lower Bound:** `Dead_CHA = V_M \ Reach_CHA(E)` (zero false positives on live code), excluding `TEST_ONLY` and `generated: true` (`[LibraryImport]`, `[ObservableProperty]`).
- **5-Level Analysis & Composite DCI:** `DCI = 0.339*S_f + 0.251*S_c + 0.182*S_b + 0.132*S_d + 0.097*S_ff` (`CR = 0.005 < 0.10`) -> `REMOVE (>= 0.70)`, `ARCHIVE [0.50, 0.70)`, `REVIEW [0.30, 0.50)`, `RETAIN (< 0.30)`. Emit `downstream_filter.live_function_ids` and `dead_function_ids`.

---

## 4. Affected Files & Verification Plan
- **Files:** `tools/ast-graph/DotNetCallGraphExtractor/`, `scripts/ast/python_call_graph.py`, `scripts/ast/merge_call_graphs.py`, `.github/workflows/ast-call-graph.yml`.
- **Verification:** RTA prunes uninstantiated `IPerceptionPort` stubs vs CHA; `external_symbol_reachability` emits concrete paths for `cv2.matchTemplate`; `[LibraryImport]` and `[Fact]` methods are excluded from `REMOVE`-tier dead code.
