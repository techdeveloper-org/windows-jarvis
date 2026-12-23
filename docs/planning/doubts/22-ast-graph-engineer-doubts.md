# Agent 22 Doubts: `ast-graph-engineer`

> **Plan File:** [`22-ast-graph-engineer-plan.md`](../agents/22-ast-graph-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** What is the exact solution file name/format (`Jarvis.sln` vs `.slnx`) and location, and should `DotNetCallGraphExtractor` pin `.NET 11.0.101` via `global.json`?
   - *Context / Why it matters:* `tools/ast-graph/DotNetCallGraphExtractor/` uses `Microsoft.CodeAnalysis.CSharp` + `MSBuildWorkspace` against `Jarvis.sln`. Newer .NET SDKs default to `.slnx`, and `MSBuildWorkspace` fails at runtime if `Microsoft.Build.Locator` resolves a mismatched SDK version on local Windows vs. GitHub Actions runners.
   - **Resolution:** **Resolved.** Lock classic **`Jarvis.sln`** at repo root and pin **`global.json`** (`11.0.101` with `rollForward: latestFeature`) so `Microsoft.Build.Locator` resolves consistently locally and in CI.

2. **Question:** What is the exact JSON schema and symbol ID format expected by Agent 18 (`dependency-vulnerability-analyst`) in `ast_call_graph.json` (`external_symbol_reachability`)?
   - *Context / Why it matters:* Agent 22 emits `reachable_from_entry`, `entry_points`, `shortest_paths`, and `unresolved_reflection_in_chain` so Agent 18 can weight CVEs (`REACHABLE (1.0)`, `UNKNOWN_REACHABILITY (0.3)`, `UNREACHABLE (0.0)`). Without an agreed symbol key convention (e.g., PackageURL `pkg:nuget/...` / `pkg:pypi/opencv-python` vs. runtime import names like `cv2.matchTemplate`), Agent 18's CVE-to-call-graph join will silently miss vulnerable packages.
   - **Resolution:** **Resolved.** Key `external_symbol_reachability` by **PackageURL (`pkg:nuget/<id>` / `pkg:pypi/<name>`)** plus normalized import/namespace prefix so Agent 18's CycloneDX SBOM joins 1:1.

3. **Question:** How should `merge_call_graphs.py` detect and link cross-process `IPC_NAMED_PIPE` edges between `.NET` (`NamedPipeRpcServer`) and `Python` (`jarvis_worker.__main__`)?
   - *Context / Why it matters:* `03-orchestrated-master-plan.md` (§1) leaves Named Pipes with MessagePack/Protobuf as an architectural choice without finalized RPC method names or a `.proto`/IDL contract. Static AST parsers cannot infer dynamic string-keyed RPC dispatch unless there is a shared IDL, enum, or decorator/attribute convention to match caller to callee.
   - **Resolution:** **Resolved.** Link `IPC_NAMED_PIPE` edges via **generated Protobuf RPC method names** from `schemas/ipc/*.proto` (both `.NET` `NamedPipeRpcServer` and `Python` handlers implement the exact `.proto` service/message names).

4. **Question:** How should RTA and `dead_code_report.json` treat `.NET` WinRT/P-Invoke callbacks (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`, `TypedEventHandler`) and `Python` framework callbacks (`pydantic` validators, Silero VAD / `faster-whisper` hooks)?
   - *Context / Why it matters:* Agent 22 excludes `TEST_ONLY` and `generated: true` (`[LibraryImport]`, `[ObservableProperty]`), and uses RTA tracking `new T()` and `ServiceCollection` registrations. Unhandled native/framework callbacks or reflection-based DI registrations risk being falsely pruned by RTA or flagged in `REMOVE (>= 0.70)` tier.
   - **Resolution:** **Resolved.** Seed RTA entry-point roots with `[LibraryImport]`, Win32 hook delegates (`LowLevelKeyboardProc`, `LowLevelMouseProc`), `ServiceCollection` DI registrations, and `@field_validator`/`@model_validator` Pydantic hooks.

5. **Question:** Should `.github/workflows/ast-call-graph.yml` run on every PR as a blocking gate on `REMOVE`-tier dead code, or run on `main`/nightly/Agent 18 triggers?
   - *Context / Why it matters:* Loading `MSBuildWorkspace`, running RTA, and computing BFS shortest paths for all external NuGet/PyPI symbols adds non-trivial CI latency; running it blocking on every PR before Phase 1–2 code stabilizes could slow iteration.
   - **Resolution:** **Resolved.** Run `ast-call-graph.yml` on **`main` pushes, nightly SCA triggers, and PRs touching `src/`** (with `REMOVE`-tier dead-code blocking enabled from Phase 2+).
