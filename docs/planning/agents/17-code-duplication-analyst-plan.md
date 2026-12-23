# 17 — Code Duplication Analyst Implementation Plan: Windows Jarvis

**Agent:** `code-duplication-analyst` (`agents/code-duplication-analyst/agent.md`)  
**Skills Cited:**
- `skills/code-duplication-clone-detection-core/SKILL.md` (v1.0.1) — Roy & Cordy (2007) Type-1 through Type-4 clone taxonomy, Rabin-Karp rolling-hash token windowing with identifier/literal normalization (`M1`), Zhang-Shasha tree-edit-distance Type-3 near-miss detection (`M2`), PDG-based approximate semantic-clone matching with NP-completeness justification (`M3`), Precision/Recall/F1 threshold calibration (`M4`), `CloneDensity` and `(N-1)/N` consolidation-fraction prioritization (`M5`), and the Parameterizability / Semantic-Drift / Test-Coverage consolidation-safety checklist (`M6`).
- **Rule Referenced:** `C:\Users\techd\.claude\rules\12-docstrings-only.md` (Level 2.2 Docstrings-Only).

**Scope Boundary:** This plan owns clone/duplication detection (Type-1 through Type-4) across `.NET 11` (C#) and `Python 3.13`, similarity threshold calibration, CI `<= 3%` clone-density budgets, cross-process DTO/schema drift prevention between C# `Jarvis.Domain` and Python Pydantic mirrors, and pre-consolidation refactoring-safety gates.

---

## 1. Multi-Tier Clone Detection Architecture (Type-1 to Type-4)

- **Type-1 & Type-2 (Rabin-Karp Rolling-Hash Token Windowing, `M1`):** Lex `.cs` (Roslyn `SyntaxFactory.ParseTokens`) and `.py` (`tokenize.generate_tokens`) into token streams; slide `k = 30`-token window with `b = 257`, `q = 2^61 - 1`, verifying every hash hit by direct token comparison. Type-1 uses raw tokens; Type-2 normalizes identifiers to `ID` and literals by kind (`NUM`, `STR`, `BOOL`, `NULL`). Tooling: `jscpd` + `scripts/duplication/rk_clone_scan.py`.
- **Type-3 (Zhang-Shasha AST Tree Edit Distance, `M2`):** Parse functions via Roslyn (`CSharpSyntaxTree`) and Python `ast.parse`; declare Type-3 when `δ_norm(T1, T2) = δ(T1, T2) / max(|T1|, |T2|) < θ_Type3` (`θ_Type3 = 0.30` calibrated tool convention).
- **Type-4 (Approximate PDG Semantic Clone Matching, `M3`):** Exact PDG subgraph isomorphism is **NP-complete** and forbidden at scale. Use intra-procedural PDG vertex fingerprinting `(in_deg, out_deg, k-hop_op_multiset)` + backward/forward slice dependency comparison to catch semantically equivalent retry loops, UIA polling, and OpenCV pipelines.

---

## 2. Threshold Calibration & Anti-Shortcut Reporting (`M4`)

- Calibrate `θ_Type3 ∈ [0.10, 0.45]` and `k ∈ {20, 30, 40, 50}` on `tests/duplication/calibration_corpus.json` (`>= 30` clone pairs + `>= 30` Win32/Pydantic boilerplate pairs) maximizing `F1` subject to `Precision >= 0.85`.
- Exclude generated files (`*.g.cs`, `obj/`, `bin/`, `__pycache__/`, generated IPC stubs) explicitly.
- Every clean scanned file must emit an explicit `SKIPPED: <file> — reason: ... — evidence: max δ_norm=<val>` entry in `artifacts/duplication/clone_report.json` (no silent skips).

---

## 3. CI Clone-Ratio Budgets & Consolidation Prioritization (`M5`)

`CloneDensity = ( Σ_{c∈C} N_c · L_c ) / TotalLOC`:
- Whole Repository: `<= 3.0%` (CI fail)
- `Jarvis.Domain` / Shared Contracts: `<= 1.0%` (CI fail)
- New / Modified PR Diff: `<= 2.0%` (block PR merge)
- Per-module (`Jarvis.UI`, `Jarvis.Native`, `jarvis_python`): `<= 3.5%` (warn + rank top `(N-1)/N` targets)

---

## 4. Cross-Process DTO & Schema Drift Prevention (C# vs. Python)

- **Single Source of Truth:** Define cross-process IPC DTOs (`IntentPayload`, `UiaElementSnapshot`, `OcrResult`, `ToolCallAction`, `SafetyGateVerdict`) once in `schemas/ipc/*.schema.json`.
- **Generated Mirrors:** Generate C# `sealed record` types into `src/Jarvis.Domain/Generated/` (`NJsonSchema` / `Corvus.JsonSchema`) and Python Pydantic v2 models into `src/jarvis_python/contracts/generated/` (`datamodel-code-generator`).
- **Drift Gate (`scripts/duplication/check_dto_drift.py`):** Blocks CI if any hand-written C# `record` or Python `BaseModel` mirrors an existing canonical JSON Schema (`Jaccard >= 0.70` or `δ_norm < θ_DTO`).

---

## 5. Refactoring & Helper-Extraction Safety Gates (`M6`)

Before merging any clone class into a shared helper:
1. **Parameterizability Gate:** Edit script `D_i` must contain only literals, identifiers, or pure expressions (reject differing `if` / `try/catch` control flow unless strategy/delegate parameterized).
2. **Semantic-Drift Verification Gate:** Require differential property test (`pytest` / `xUnit`) or signed domain-owner confirmation.
3. **Test-Coverage Precondition:** Every clone instance must have `>= 80%` branch/line coverage (`coverlet` / `pytest-cov`) before consolidation.

---

## 6. Affected Files & Verification Plan
- **Files:** `scripts/duplication/rk_clone_scan.py`, `.jscpd.json`, `tests/duplication/calibration_corpus.json`, `scripts/duplication/ast_type3_detector.py`, `scripts/duplication/pdg_type4_detector.py`, `scripts/duplication/check_dto_drift.py`, `scripts/duplication/consolidation_gate.py`, `.github/workflows/ci.yml`.
- **Verification:** Synthetic Type-1..4 unit tests pass; `rk_clone_scan.py --max-density 0.03` and `check_dto_drift.py` exit `0` on clean baseline and `1` on injected `>3%` clone or ungenerated DTO mirror.
