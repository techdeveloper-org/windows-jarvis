# Agent 17 Doubts: `code-duplication-analyst`

> **Plan File:** [`17-code-duplication-analyst-plan.md`](../agents/17-code-duplication-analyst-plan.md)  
> **Status:** Resolved

1. **Question:** Which canonical IDL is the single source of truth for cross-process IPC DTOs (`IntentPayload`, `UiaElementSnapshot`, `OcrResult`, `ToolCallAction`, `SafetyGateVerdict`)—JSON Schema (`schemas/ipc/*.schema.json`) as planned by Agent 17 §4, or Protobuf/MessagePack schemas as specified by `solution-architect` (`03-orchestrated-master-plan.md` §1) and Agent 19 §2?
   - *Context / Why it matters:* Agent 17 plans `NJsonSchema`/`Corvus.JsonSchema` + `datamodel-code-generator` against `schemas/ipc/*.schema.json`, whereas `solution-architect` and Agent 19 specify Named Pipes with MessagePack/Protobuf. If Protobuf (`.proto`) is chosen for wire performance, `check_dto_drift.py` and the codegen pipeline must target `.proto` instead of `.schema.json`.
   - **Resolution:** **Resolved.** Lock **Protobuf (`schemas/ipc/*.proto`)** as the single canonical IDL; `check_dto_drift.py` verifies `Generated/` C# & `generated/` Python Protobuf outputs match `schemas/ipc/*.proto`.

2. **Question:** How should `tests/duplication/calibration_corpus.json` (`>= 30` clone pairs + `>= 30` Win32/Pydantic boilerplate pairs) be created in Phase 0/1 when no production `src/` code exists yet—synthetic fixtures up front, or default `k = 30, θ_Type3 = 0.30` until Phase 2?
   - *Context / Why it matters:* §2 requires calibrating `θ_Type3 ∈ [0.10, 0.45]` and `k ∈ {20, 30, 40, 50}` for `Precision >= 0.85` on Win32/Pydantic boilerplate. Without real Win32/Pydantic code or a signed-off synthetic corpus, threshold calibration cannot run meaningfully in Phase 1.
   - **Resolution:** **Resolved.** Use default `k = 30, θ_Type3 = 0.30` in Phase 1, and run full `calibration_corpus.json` tuning once Phase 2 Win32/Pydantic modules exist.

3. **Question:** How should Python scripts (`ast_type3_detector.py`, `pdg_type4_detector.py`) invoke Roslyn (`CSharpSyntaxTree`, `SyntaxFactory.ParseTokens`), and should Agent 17 share AST/PDG extraction with Agent 22 (`ast-graph-engineer`)?
   - *Context / Why it matters:* Parsing `.cs` from Python requires either a small `.NET` CLI AST-dumper tool or `pythonnet`. Building a separate Roslyn/Python AST parser independently of Agent 22 risks duplicating parser infrastructure across two agents.
   - **Resolution:** **Resolved.** Share Agent 22's `DotNetCallGraphExtractor` Roslyn `.NET` CLI tool (extend it with token/AST dump mode) instead of building a duplicate C#-to-Python parser.

4. **Question:** Should `tests/` (which naturally repeat Triad setup/mocking boilerplate) be excluded from the `<= 3.0%` whole-repo and `<= 2.0%` PR-diff `CloneDensity` CI-fail gates, and is `consolidation_gate.py` (`>= 80%` coverage precondition) an on-demand refactoring gate rather than a per-PR blocker?
   - *Context / Why it matters:* Blocking PRs when `tests/` share mock setup (e.g., `mock_send_input`, UIA fixtures) would create false-positive CI failures and discourage thorough Triad testing.
   - **Resolution:** **Resolved.** Exclude `tests/` and `Generated/`/`generated/` from the `<= 3.0%` / `<= 2.0%` `CloneDensity` CI gates, and run `consolidation_gate.py` as an on-demand refactoring gate rather than a per-PR blocker.
