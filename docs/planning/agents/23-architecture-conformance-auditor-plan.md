# 23 — Architecture Conformance Auditor Implementation Plan: Windows Jarvis

**Agent:** `architecture-conformance-auditor` (`agents/architecture-conformance-auditor/agent.md`)  
**Skills Cited:**
- `skills/architecture-fitness-function-core/SKILL.md` (v1.0.1) — Fitness-function M1 taxonomy, `O(|E|)` `E_allowed` edge-membership enforcement (M2), Martin's Abstractness `A` (M3) & Distance `D` extending cited Instability `I` (M4), ADR drift scoring `DriftFraction(t)` & `DriftDelta(t)` (M5), and `O(V+E)` DFS cycle detection with Tarjan SCC collapse (M6).

**Scope Boundary:** This plan owns **automated architectural fitness functions, Hexagonal Dependency Rule enforcement (`NetArchTest.Rules` for `.NET 11` and `import-linter` for `Python 3.13`), DFS cycle detection with SCC collapse, Martin's `A`/`I`/`D` reporting, ADR drift tracking, and CI conformance gates**.

---

## 1. Fitness Function Inventory (`FF-01` to `FF-06`)

| ID | Target Constraint | M1 Classification | Gate Threshold |
|:---|:---|:---|:---|
| `FF-01-DOTNET-HEX` | `.NET 11` Hexagonal Dependency Rule (`E_allowed`) | Atomic, Triggered (CI), Static | `0` illegal edges |
| `FF-02-PYTHON-HEX` | `Python 3.13` Hexagonal Dependency Rule (`E_allowed`) | Atomic, Triggered (CI), Static | `0` illegal edges |
| `FF-03-CYCLE-DFS` | Acyclic package dependency DAG (`O(V+E)` DFS) | Atomic, Triggered (CI), Static | `0` inter-package cycles |
| `FF-04-MAIN-SEQ-D` | Martin's `A`, cited `I`, `D = |A + I - 1|` (post-SCC) | Atomic, Triggered (CI), Static | Warn `D > 0.70` |
| `FF-05-ADR-DRIFT` | `DriftFraction(t)` & `DriftDelta(t)` vs ADRs | Atomic, Triggered (CI), Dynamic | `DriftDelta <= 0` |
| `FF-06-HOLISTIC-GATE` | Joint conformance (`FF-01 && FF-02 && FF-03 && FF-05`) | Holistic, Triggered (CI), Static | All constituent gates `PASS` |

---

## 2. Hexagonal Dependency Rule Enforcement (`E_allowed` in `config/architecture/allowed_edges.json`)

- **`.NET 11` (`NetArchTest.Rules` in `tests/Jarvis.ArchitectureTests/`):**
  - `Jarvis.Domain` has **0** dependencies on `Jarvis.Application`, `Jarvis.Adapters.*`, `Jarvis.Host.Windows`, `System.Windows`, `WinRT`, `OpenCvSharp`, `System.IO.Pipes`, or DI containers.
  - `Jarvis.Application` has **0** dependencies on `Jarvis.Adapters.*` or `Jarvis.Host.Windows`.
  - Sibling adapters (`Windows`, `Ipc`) do not cross-depend.
- **`Python 3.13` (`import-linter` in `pyproject.toml`):**
  - `forbidden`: `jarvis_worker.domain` cannot import `application`, `adapters`, `cv2`, `faster_whisper`, `openvino`, or `win32pipe`.
  - `layers`: `host -> adapters -> application -> domain` (inward-only).
  - `independence`: `adapters.{cv,audio,ipc,llm}` isolated.

---

## 3. Cycle Detection (M6), SCC Collapse & Martin's `A`/`I`/`D` Metrics (M3–M4)

- Run White/Gray/Black DFS (`O(V+E)`) in `scripts/arch/audit_architecture.py` first; any cycle fails `FF-03-CYCLE-DFS` and prints `Q -> ... -> P -> Q`.
- Collapse any cycle via Tarjan SCC before computing cited `I = Ce / (Ca + Ce)`, `A = Na / Nc`, and `D = |A + I - 1|`.
- Track `DriftFraction(t) = |V(t)| / |E(t)|` and `DriftDelta(t)` in `artifacts/arch/drift_history.jsonl`.

---

## 4. Affected Files & Verification Plan
- **Files:** `config/architecture/allowed_edges.json`, `tests/Jarvis.ArchitectureTests/HexagonalDependencyTests.cs`, `pyproject.toml` (`[tool.importlinter]`), `scripts/arch/audit_architecture.py`, `.github/workflows/architecture-conformance.yml`.
- **Verification:** Injecting `using OpenCvSharp;` into `Jarvis.Domain` fails `FF-01`; importing `adapters` in `jarvis_worker/domain/` fails `lint-imports` (`FF-02`); synthetic 3-package cycle fails `FF-03` and triggers SCC collapse.
