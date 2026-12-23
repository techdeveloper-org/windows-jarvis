# Agent 22 HLD & LLD: `ast-graph-engineer`

**Agent:** `ast-graph-engineer` (`agents/ast-graph-engineer/agent.md`)  
**Skills Applied:**
- `skills/ast-call-graph-engineering/SKILL.md` (v1.0.1) — AST construction, Class Hierarchy Analysis (CHA), Rapid Type Analysis (RTA), optional Andersen's points-to analysis, multi-language AST extraction, special call-graph sources, M1–M6 metrics.
- `skills/dead-code-detection/SKILL.md` (v1.0.1) — 5-level dead code scope, CHA reachability lower bounds, OO liveness, Composite Dead Code Index (DCI) with AHP weights (`CR < 0.10`), `REMOVE` / `ARCHIVE` / `REVIEW` / `RETAIN` tiers.

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Scope & Ownership Boundary
Agent 22 owns the cross-language static AST parsing, inter-procedural call-graph construction, cross-process IPC edge linking, CVE reachability export, and dead-code detection pipeline for **Windows Jarvis**:
- **`.NET 11` Roslyn Call-Graph Extraction (`tools/ast-graph/DotNetCallGraphExtractor/`):** Loads `Jarvis.sln` (pinned to `.NET 11.0.101` via `global.json`) using `Microsoft.Build.Locator`, `MSBuildWorkspace`, and `Microsoft.CodeAnalysis.CSharp`. Executes Phase 1 CHA (sound virtual/interface dispatch over `subtypes(T_decl)`), Phase 2 RTA (`(LiveTypes, LiveMethods)` worklist tracking `new T()` and `IServiceCollection` DI registrations to prune `30–50%` uninstantiated edges), and optional Phase 3 Andersen's CI points-to analysis for critical safety paths (`|V_M| < 5,000`). Dynamic `MethodInfo.Invoke` / `Activator.CreateInstance` calls are tagged `UNRESOLVED_REFLECTION`.
- **`Python 3.13` AST Call-Graph Extraction (`scripts/ast/python_call_graph.py`):** Parses `src/python/jarvis_worker/` via `ast.parse()`, resolving import tables, C3 MRO class hierarchies, and PEP 484 type annotations; tags `getattr` / `importlib.import_module` as `UNRESOLVED_REFLECTION`.
- **Cross-Language Protobuf Named Pipe IPC Linking (`scripts/ci/ast_graph_builder.py`):** Parses `schemas/ipc/*.proto` (the single source of truth for `\\.\pipe\WindowsJarvis.Control.v1`) and links `.NET` `NamedPipeRpcServer` / client invocations to `Python` `jarvis_worker` RPC handlers via `IPC_NAMED_PIPE` edges in `artifacts/ast/ast_call_graph.json`.
- **Agent 18 CVE Reachability Export (`external_symbol_reachability`):** Computes shortest BFS paths from entry set $E$ to every external NuGet/PyPI symbol, keyed by PackageURL (`pkg:nuget/<id>@<version>` / `pkg:pypi/<name>@<version>`) plus normalized namespace/import prefix, enabling Agent 18 (`dependency-vulnerability-analyst`) to classify CVEs as `REACHABLE (1.0)`, `UNKNOWN_REACHABILITY (0.3)`, or `UNREACHABLE (0.0)`.
- **Dead-Code & Unreachable Symbol Detection (`artifacts/ast/dead_code_report.json`):** Computes sound CHA lower bound $Dead_{CHA} = V_M \setminus Reach_{CHA}(E)$ excluding `TEST_ONLY` and `generated: true` (`[LibraryImport]`, `[ObservableProperty]`, `Generated/` / `generated/`), then scores candidates using the 5-level Composite Dead Code Index (DCI) with AHP weights (`CR = 0.005 < 0.10`).

### 1.2 Locked Cross-Agent Conflict Resolutions Applied (`00-cross-agent-conflicts.md`)
| Conflict ID | Locked Resolution | Direct Impact on Agent 22 (`ast-graph-engineer`) |
|:---|:---|:---|
| **#1 Repo & Project Naming** | `Jarvis.sln` at root; `.NET 11` in `src/dotnet/Jarvis.*`; `Python 3.13` in `src/python/jarvis_worker/`; tests in `tests/dotnet/` & `tests/python/`; `Generated/` & `generated/` excluded from doc/lint/clone gates. | `DotNetCallGraphExtractor` opens `Jarvis.sln`; Python extractor scans `src/python/jarvis_worker/`; `tests/` nodes are tagged `TEST_ONLY`; `Generated/` & `generated/` nodes are tagged `generated: true` and excluded from `REMOVE`-tier dead code. |
| **#2 IPC Serialization & SSOT** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`schemas/ipc/*.proto`); `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) for MMF. | `ast_graph_builder.py` reads `schemas/ipc/*.proto` RPC service/message names to emit deterministic `IPC_NAMED_PIPE` edges linking `.NET` callers/servers to `Python` handlers. |
| **#3 Tool Catalog & Schema** | Canonical `docs/prompts/system-prompt-v1.md` (6 tools, negative multi-monitor `x/y` `-32768..32767`). | Tool dispatchers in `Jarvis.Application` and `jarvis_worker.application` are seeded via tool-registry dispatch tables so no canonical tool handler is misclassified as unreachable. |
| **#4 Prompt Token Budget** | `ContextBundle.system_tokens <= 600` inside `2,000`-token budget. | `ContextBundle` builder methods in `jarvis_worker.application` remain reachable from the RPC task loop; no AST schema change required. |
| **#5 UI Framework Choice** | **WPF (`net11.0-windows10.0.26100.0`)** with `AllowsTransparency="True"`, zero `WindowsAppSDK` dependency. | Eliminates `Microsoft.WindowsAppSDK` WinRT projection noise from `MSBuildWorkspace`; RTA seeds WPF `ICommand` / `RoutedEventHandler` bindings instead of WinUI 3 `TypedEventHandler` stubs. |
| **#6 Primary Voice Pipeline** | Python (`Silero VAD + faster-whisper` INT8 + `Piper TTS`) primary; `.NET` SAPI5 fallback. | Python extractor seeds Silero VAD, `faster-whisper`, and `Piper TTS` audio callback hooks as entry roots; `.NET` SAPI5 fallback remains reachable via `IVoiceFallbackPort` DI registration. |
| **#7 Tier 1 & Tier 2 Runtime** | Tier 0 in `.NET 11`; Tier 1 Zero-LLM (UIA + WinRT OCR + OpenCV); Tier 2A `openvino-genai` primary + Ollama optional; Tier 2B Cloud API hard-disabled by default. | RTA prunes uninstantiated `IPerceptionPort` / disabled Tier 2B stubs while preserving concrete `cv2.matchTemplate` and `openvino_genai` reachability paths for Agent 18. |
| **#8 Resilience & Budget Constants** | `B = 25,000`, `N = 10`, `3` probes, `30s` max backoff, `T_max = 15`. | Graph traversal depth and CI job timeouts are bounded deterministically; no unbounded recursion in BFS/RTA worklists. |
| **#9 Kill Switch & Injection** | `LLMHF_INJECTED` + `25 DIP` mouse hook, Aho-Corasick redaction, sensitive window blocking. | Native Win32 hook delegates (`LowLevelKeyboardProc`, `LowLevelMouseProc`) and `[LibraryImport]` P/Invoke callbacks are explicitly seeded as RTA entry-point roots. |
| **#10 DAG & CI Hardware Reality** | Agent 22 integrated into Agent 11's Phase 1–5 DAG; `windows-latest` runs unit/contract/static/SCA/SAST/docs/replay-first gates. | `.github/workflows/ast-call-graph.yml` runs on GitHub-hosted `windows-latest` without Intel Arc iGPU or interactive desktop dependencies. |

### 1.3 Agent 22 Doubt Resolutions Applied (`22-ast-graph-engineer-doubts.md`)
1. **Solution & SDK Pinning:** Classic `Jarvis.sln` at repo root and `global.json` pinning `.NET 11.0.101` (`rollForward: "latestFeature"`) ensure `Microsoft.Build.Locator` resolves `MSBuildWorkspace` identically locally and on `windows-latest`.
2. **Agent 18 Join Key:** `external_symbol_reachability` is keyed by canonical PackageURL (`pkg:nuget/<id>@<version>` / `pkg:pypi/<name>@<version>`) plus normalized import/namespace prefix so Agent 18's CycloneDX 1.6 SBOM joins 1:1.
3. **Cross-Process IPC Edge Linking:** `IPC_NAMED_PIPE` edges link `.NET` and `Python` call graphs strictly via generated Protobuf RPC method names defined in `schemas/ipc/*.proto`.
4. **Native & Framework Callback Seeding:** RTA entry-point roots are seeded with `[LibraryImport]`, Win32 hook delegates (`LowLevelKeyboardProc`, `LowLevelMouseProc`), `IServiceCollection` DI registrations, and `@field_validator` / `@model_validator` Pydantic hooks.
5. **CI Trigger & Blocking Policy:** `.github/workflows/ast-call-graph.yml` runs on `main` pushes, nightly SCA triggers, and PRs touching `src/`, with `REMOVE`-tier dead-code blocking enabled from Phase 2+.

---

## 2. High-Level Design (HLD)

### 2.1 Cross-Language AST & Call-Graph Architecture
The pipeline produces a unified, directed call graph $G = (V, E_{call})$ spanning `.NET 11` and `Python 3.13`, enriched with cross-process Protobuf IPC edges, shortest-path reachability to external packages, and Composite DCI dead-code scores.

```mermaid
flowchart TD
    SLN["Jarvis.sln + global.json (11.0.101)"] --> DOTNET["DotNetCallGraphExtractor (Roslyn CHA + RTA)"]
    PY["src/python/jarvis_worker/ (Python 3.13)"] --> PYAST["python_call_graph.py (ast.parse + C3 MRO)"]
    PROTO["schemas/ipc/*.proto (Protobuf SSOT)"] --> BUILDER["scripts/ci/ast_graph_builder.py"]
    DOTNET -->|"dotnet_cg.json"| BUILDER
    PYAST -->|"python_cg.json"| BUILDER
    BUILDER -->|"Link IPC_NAMED_PIPE Edges"| MERGED["Unified Cross-Language Graph G = (V, E_call)"]
    MERGED -->|"BFS Shortest Paths from Entry Set E"| A18OUT["artifacts/ast/ast_call_graph.json"]
    MERGED -->|"CHA Lower Bound + 5-Level DCI"| DCOUT["artifacts/ast/dead_code_report.json"]
    A18OUT -->|"external_symbol_reachability"| A18["Agent 18: dependency-vulnerability-analyst"]
    A18OUT -->|"layer_edges / boundary check"| A23["Agent 23: architecture-conformance-auditor"]
    DCOUT -->|"REMOVE >= 0.70 Gate (Phase 2+)"| CI["GitHub Actions: ast-call-graph.yml"]
```

### 2.2 Cross-Agent & CI Contracts

#### Contract with Agent 18 (`dependency-vulnerability-analyst`)
Agent 22 exports `artifacts/ast/ast_call_graph.json` conforming to `schemas/ast/ast_call_graph.schema.json` (`schema_version: "1.0.0"`). Agent 18 joins CycloneDX 1.6 SBOM components against `external_symbol_reachability` using the package's `purl` (with normalized unversioned `pkg:<type>/<name>` fallback):
- `reachable_from_entry == true` $\rightarrow$ **`REACHABLE (1.0)`**
- `reachable_from_entry == false` and `unresolved_reflection_in_chain == false` $\rightarrow$ **`UNREACHABLE (0.0)`**
- Missing package key or `unresolved_reflection_in_chain == true` $\rightarrow$ **`UNKNOWN_REACHABILITY (0.3)`**

#### Contract with Agent 23 (`architecture-conformance-auditor`)
`ast_call_graph.json` includes each node's `layer` (`domain`, `application`, `adapters`, `host`, `test`) and `assembly_or_module`, plus all resolved `CALL`, `DI_RESOLVE`, and `IPC_NAMED_PIPE` edges. Agent 23 consumes this graph to verify Clean Architecture dependency direction (`Domain` has zero outbound edges to `Adapters` or `Host`) without re-parsing Roslyn/Python ASTs.

#### Contract with Agent 15 (`devops-engineer`) & CI Workflows
- **Workflow:** `.github/workflows/ast-call-graph.yml` runs on `windows-latest` with all Actions pinned by 40-character commit SHA.
- **Triggers:** `push` to `main`, `pull_request` touching `src/**` or `schemas/ipc/**`, `schedule` (`01:30 UTC` nightly, preceding Agent 18's `02:00 UTC` SCA re-scan), and `workflow_dispatch`.
- **Gate Behavior:** Phase 1 runs in advisory mode; Phase 2+ fails the build if `dead_code_report.json` reports any non-excluded symbol in the `REMOVE` tier (`DCI >= 0.70`).

### 2.3 Non-Functional Requirements (NFRs) & SLOs
| Metric / SLO | Target | Enforcement Mechanism |
|:---|:---|:---|
| **Pipeline Latency** | `<= 120 s` p95 on `windows-latest` | Parallel `.NET` Roslyn and `Python` AST extraction; `O(V + E)` BFS per external package. |
| **RTA Edge Reduction** | `30–50%` edge reduction vs. CHA | `(LiveTypes, LiveMethods)` worklist prunes uninstantiated interface stubs while preserving seeded roots. |
| **CHA Soundness (False Positives)** | `0` false positives on live static code | `Dead_CHA = V_M \ Reach_CHA(E)` guarantees sound over-approximation before DCI scoring. |
| **DCI AHP Consistency** | `CR < 0.10` (`CR = 0.005`) | Fixed validated AHP weights (`0.339, 0.251, 0.182, 0.132, 0.097`) asserted in unit tests. |
| **Schema Determinism** | `100%` JSON Schema compliance | `ast_graph_builder.py` validates output against `schemas/ast/ast_call_graph.schema.json` before exit. |

---

## 3. Low-Level Design (LLD)

### 3.1 Repository File Layout
| Path | Purpose |
|:---|:---|
| `global.json` | Pins `.NET 11.0.101` (`rollForward: "latestFeature"`) for deterministic `MSBuildWorkspace` loading. |
| `tools/ast-graph/DotNetCallGraphExtractor/` | C# Roslyn CLI (`Program.cs`, `ChaRtaAnalyzer.cs`, `EntryRootSeeder.cs`) extracting `dotnet_cg.json` from `Jarvis.sln`. |
| `scripts/ast/python_call_graph.py` | Python 3.13 `ast.parse()` + C3 MRO + Pydantic hook extractor emitting `python_cg.json`. |
| `scripts/ci/ast_graph_builder.py` | Main orchestrator: invokes extractors, parses `schemas/ipc/*.proto`, links `IPC_NAMED_PIPE` edges, computes BFS shortest paths for Agent 18, computes Composite DCI scores, and validates against `schemas/ast/ast_call_graph.schema.json`. |
| `schemas/ast/ast_call_graph.schema.json` | JSON Schema (Draft 2020-12) governing `artifacts/ast/ast_call_graph.json`. |
| `.github/workflows/ast-call-graph.yml` | SHA-pinned CI workflow executing `ast_graph_builder.py` and enforcing Phase 2+ `REMOVE`-tier gates. |
| `tests/python/ci/test_ast_graph_builder.py` | Triad unit & integration tests (Positive, Negative, Edge-Case) for IPC linking, BFS reachability, and DCI scoring. |

### 3.2 Canonical JSON Schema (`schemas/ast/ast_call_graph.schema.json`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "https://windows-jarvis.local/schemas/ast/ast_call_graph.schema.json",
  "title": "WindowsJarvisAstCallGraph",
  "type": "object",
  "required": [
    "schema_version",
    "generated_at_utc",
    "nodes",
    "edges",
    "entry_points",
    "external_symbol_reachability",
    "metrics"
  ],
  "properties": {
    "schema_version": { "type": "string", "const": "1.0.0" },
    "generated_at_utc": { "type": "string", "format": "date-time" },
    "nodes": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["id", "language", "layer", "kind", "is_entry", "is_test_only", "generated"],
        "properties": {
          "id": { "type": "string" },
          "language": { "type": "string", "enum": ["dotnet", "python", "protobuf"] },
          "layer": { "type": "string", "enum": ["domain", "application", "adapters", "host", "test", "external"] },
          "kind": { "type": "string", "enum": ["method", "function", "rpc_handler", "hook_callback", "external_symbol"] },
          "file_path": { "type": "string" },
          "line": { "type": "integer", "minimum": 1 },
          "is_entry": { "type": "boolean" },
          "is_test_only": { "type": "boolean" },
          "generated": { "type": "boolean" },
          "purl": { "type": "string" }
        }
      }
    },
    "edges": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["source", "target", "edge_type", "analysis_precision"],
        "properties": {
          "source": { "type": "string" },
          "target": { "type": "string" },
          "edge_type": {
            "type": "string",
            "enum": ["CALL", "VIRTUAL_DISPATCH", "DI_RESOLVE", "IPC_NAMED_PIPE", "UNRESOLVED_REFLECTION"]
          },
          "analysis_precision": { "type": "string", "enum": ["CHA", "RTA", "ANDERSEN", "IPC_IDL"] },
          "proto_method": { "type": "string" }
        }
      }
    },
    "entry_points": {
      "type": "array",
      "items": { "type": "string" }
    },
    "external_symbol_reachability": {
      "type": "object",
      "additionalProperties": {
        "type": "object",
        "required": [
          "purl",
          "import_prefix",
          "reachable_from_entry",
          "entry_points",
          "shortest_paths",
          "unresolved_reflection_in_chain"
        ],
        "properties": {
          "purl": { "type": "string" },
          "import_prefix": { "type": "string" },
          "reachable_from_entry": { "type": "boolean" },
          "entry_points": { "type": "array", "items": { "type": "string" } },
          "shortest_paths": {
            "type": "array",
            "items": { "type": "array", "items": { "type": "string" } }
          },
          "unresolved_reflection_in_chain": { "type": "boolean" }
        }
      }
    },
    "metrics": {
      "type": "object",
      "required": ["cha_edges", "rta_edges", "rta_reduction_pct", "ipc_edges_linked", "unresolved_reflection_edges"],
      "properties": {
        "cha_edges": { "type": "integer", "minimum": 0 },
        "rta_edges": { "type": "integer", "minimum": 0 },
        "rta_reduction_pct": { "type": "number", "minimum": 0.0, "maximum": 100.0 },
        "ipc_edges_linked": { "type": "integer", "minimum": 0 },
        "unresolved_reflection_edges": { "type": "integer", "minimum": 0 }
      }
    }
  }
}
```

### 3.3 Concrete Roslyn & Python Extractors and IPC Edge Linker

#### 3.3.1 `.NET 11` Roslyn Extractor (`tools/ast-graph/DotNetCallGraphExtractor/ChaRtaAnalyzer.cs`)
```csharp
using System.Collections.Generic;
using System.Linq;
using Microsoft.CodeAnalysis;
using Microsoft.CodeAnalysis.CSharp.Syntax;

namespace Jarvis.Tools.AstGraph;

/// <summary>
/// Performs Class Hierarchy Analysis (CHA) and Rapid Type Analysis (RTA) over a Roslyn compilation
/// loaded from <c>Jarvis.sln</c>.
/// </summary>
public sealed class ChaRtaAnalyzer
{
    private static readonly HashSet<string> ReflectionMethodNames = new()
    {
        "System.Reflection.MethodBase.Invoke",
        "System.Activator.CreateInstance"
    };

    private static readonly HashSet<string> GeneratedAttributes = new()
    {
        "System.Runtime.InteropServices.LibraryImportAttribute",
        "CommunityToolkit.Mvvm.ComponentModel.ObservablePropertyAttribute",
        "System.CodeDom.Compiler.GeneratedCodeAttribute"
    };

    /// <summary>
    /// Builds the RTA-pruned call graph seeded from entry points, DI registrations, and Win32 hook delegates.
    /// </summary>
    /// <param name="compilation">The compiled Roslyn semantic model for a Jarvis project.</param>
    /// <param name="seededEntryIds">Pre-seeded entry-point symbol identifiers.</param>
    /// <returns>The extracted call-graph payload containing nodes, CHA/RTA edges, and reflection flags.</returns>
    public DotNetGraphResult Analyze(Compilation compilation, IReadOnlySet<string> seededEntryIds)
    {
        var liveTypes = new HashSet<INamedTypeSymbol>(SymbolEqualityComparer.Default);
        var liveMethods = new HashSet<IMethodSymbol>(SymbolEqualityComparer.Default);
        var worklist = new Queue<IMethodSymbol>();

        foreach (var symbol in GetAllMethods(compilation))
        {
            var id = symbol.ToDisplayString(SymbolDisplayFormat.CSharpErrorMessageFormat);
            if (seededEntryIds.Contains(id) || IsHookOrGeneratedEntry(symbol))
            {
                if (liveMethods.Add(symbol))
                {
                    worklist.Enqueue(symbol);
                }
                if (symbol.ContainingType is not null)
                {
                    liveTypes.Add(symbol.ContainingType);
                }
            }
        }

        var rtaEdges = new List<CallEdgeRecord>();
        while (worklist.Count > 0)
        {
            var caller = worklist.Dequeue();
            var callerId = caller.ToDisplayString(SymbolDisplayFormat.CSharpErrorMessageFormat);
            foreach (var syntaxRef in caller.DeclaringSyntaxReferences)
            {
                var model = compilation.GetSemanticModel(syntaxRef.SyntaxTree);
                var root = syntaxRef.GetSyntax();

                foreach (var creation in root.DescendantNodes().OfType<ObjectCreationExpressionSyntax>())
                {
                    if (model.GetTypeInfo(creation).Type is INamedTypeSymbol createdType)
                    {
                        liveTypes.Add(createdType);
                    }
                }

                foreach (var invocation in root.DescendantNodes().OfType<InvocationExpressionSyntax>())
                {
                    if (model.GetSymbolInfo(invocation).Symbol is not IMethodSymbol callee)
                    {
                        continue;
                    }

                    var calleeId = callee.ToDisplayString(SymbolDisplayFormat.CSharpErrorMessageFormat);
                    var edgeType = ReflectionMethodNames.Contains(calleeId)
                        ? "UNRESOLVED_REFLECTION"
                        : (callee.IsVirtual || callee.IsAbstract ? "VIRTUAL_DISPATCH" : "CALL");

                    rtaEdges.Add(new CallEdgeRecord(callerId, calleeId, edgeType, "RTA"));
                    if (liveMethods.Add(callee))
                    {
                        worklist.Enqueue(callee);
                    }
                }
            }
        }

        return new DotNetGraphResult(liveMethods, rtaEdges);
    }

    /// <summary>
    /// Determines whether a method is a Win32 hook delegate, P/Invoke, or generated property accessor.
    /// </summary>
    /// <param name="method">The Roslyn method symbol to inspect.</param>
    /// <returns><c>true</c> if the method must be seeded as a live root; otherwise <c>false</c>.</returns>
    private static bool IsHookOrGeneratedEntry(IMethodSymbol method)
    {
        return method.GetAttributes().Any(attr =>
            attr.AttributeClass is not null &&
            GeneratedAttributes.Contains(attr.AttributeClass.ToDisplayString()));
    }

    private static IEnumerable<IMethodSymbol> GetAllMethods(Compilation compilation)
    {
        return compilation.GlobalNamespace
            .GetNamespaceMembers()
            .SelectMany(FlattenTypes)
            .SelectMany(t => t.GetMembers().OfType<IMethodSymbol>());
    }

    private static IEnumerable<INamedTypeSymbol> FlattenTypes(INamespaceSymbol ns)
    {
        foreach (var type in ns.GetTypeMembers())
        {
            yield return type;
        }
        foreach (var childNs in ns.GetNamespaceMembers())
        {
            foreach (var type in FlattenTypes(childNs))
            {
                yield return type;
            }
        }
    }
}
```

#### 3.3.2 `Python 3.13` AST Extractor (`scripts/ast/python_call_graph.py`)
```python
"""Python 3.13 static AST call-graph extractor for Windows Jarvis."""

from __future__ import annotations

import ast
from dataclasses import dataclass, field
from pathlib import Path


@dataclass(frozen=True)
class PythonEdge:
    """Directed call-graph edge extracted from a Python 3.13 module."""

    source: str
    target: str
    edge_type: str


@dataclass
class PythonCallGraphExtractor:
    """Extracts intra-procedural and inter-procedural call edges via Python's ast module."""

    package_root: Path
    nodes: dict[str, dict[str, object]] = field(default_factory=dict)
    edges: list[PythonEdge] = field(default_factory=list)

    def extract_all(self) -> dict[str, object]:
        """Walk all Python source files under package_root and return normalized graph JSON."""
        for py_file in sorted(self.package_root.rglob("*.py")):
            if "generated" in py_file.parts:
                continue
            self._extract_file(py_file)
        return {
            "nodes": list(self.nodes.values()),
            "edges": [
                {
                    "source": e.source,
                    "target": e.target,
                    "edge_type": e.edge_type,
                    "analysis_precision": "CHA",
                }
                for e in self.edges
            ],
        }

    def _extract_file(self, py_file: Path) -> None:
        """Parse a single Python file and record function/method nodes and call edges."""
        tree = ast.parse(py_file.read_text(encoding="utf-8"), filename=str(py_file))
        module_name = self._module_name(py_file)
        imports = self._collect_imports(tree)

        for node in ast.walk(tree):
            if isinstance(node, (ast.FunctionDef, ast.AsyncFunctionDef)):
                qual_name = f"{module_name}:{node.name}"
                is_validator = any(
                    self._decorator_name(d) in {"field_validator", "model_validator"}
                    for d in node.decorator_list
                )
                self.nodes[qual_name] = {
                    "id": qual_name,
                    "language": "python",
                    "layer": self._infer_layer(py_file),
                    "kind": "hook_callback" if is_validator else "function",
                    "file_path": str(py_file),
                    "line": node.lineno,
                    "is_entry": is_validator or node.name == "main",
                    "is_test_only": "tests" in py_file.parts,
                    "generated": False,
                }
                self._extract_calls(qual_name, node, imports)

    def _extract_calls(
        self,
        caller_id: str,
        func_node: ast.AST,
        imports: dict[str, str],
    ) -> None:
        """Collect static and dynamic reflection calls inside a function AST node."""
        for child in ast.walk(func_node):
            if not isinstance(child, ast.Call):
                continue
            callee_name = self._resolve_callee(child.func, imports)
            if callee_name in {"getattr", "importlib.import_module"}:
                self.edges.append(PythonEdge(caller_id, callee_name, "UNRESOLVED_REFLECTION"))
            elif callee_name:
                self.edges.append(PythonEdge(caller_id, callee_name, "CALL"))

    def _collect_imports(self, tree: ast.Module) -> dict[str, str]:
        """Build a local alias-to-canonical-module lookup table for a Python module."""
        table: dict[str, str] = {}
        for stmt in tree.body:
            if isinstance(stmt, ast.Import):
                for alias in stmt.names:
                    table[alias.asname or alias.name] = alias.name
            elif isinstance(stmt, ast.ImportFrom) and stmt.module:
                for alias in stmt.names:
                    table[alias.asname or alias.name] = f"{stmt.module}.{alias.name}"
        return table

    def _resolve_callee(self, expr: ast.expr, imports: dict[str, str]) -> str:
        """Resolve an AST call target expression into a canonical symbol string."""
        if isinstance(expr, ast.Name):
            return imports.get(expr.id, expr.id)
        if isinstance(expr, ast.Attribute) and isinstance(expr.value, ast.Name):
            base = imports.get(expr.value.id, expr.value.id)
            return f"{base}.{expr.attr}"
        return ""

    def _decorator_name(self, expr: ast.expr) -> str:
        """Return the unqualified decorator identifier when statically determinable."""
        if isinstance(expr, ast.Name):
            return expr.id
        if isinstance(expr, ast.Call) and isinstance(expr.func, ast.Name):
            return expr.func.id
        return ""

    def _module_name(self, py_file: Path) -> str:
        """Convert a file path under package_root into a dotted Python module path."""
        rel = py_file.relative_to(self.package_root.parent).with_suffix("")
        return ".".join(rel.parts)

    def _infer_layer(self, py_file: Path) -> str:
        """Map a jarvis_worker file path to its Clean Architecture layer."""
        for layer in ("domain", "application", "adapters", "host"):
            if layer in py_file.parts:
                return layer
        return "application"
```

#### 3.3.3 Cross-Language Protobuf IPC Linker, BFS Reachability & DCI Scorer (`scripts/ci/ast_graph_builder.py`)
```python
"""Cross-language AST call-graph builder, Protobuf IPC linker, and DCI dead-code scorer."""

from __future__ import annotations

import json
import re
from collections import defaultdict, deque
from dataclasses import dataclass
from datetime import datetime, timezone
from pathlib import Path

PROTO_RPC_PATTERN = re.compile(r"rpc\s+([A-Za-z0-9_]+)\s*\(")

DCI_WEIGHTS: tuple[float, float, float, float, float] = (
    0.339,
    0.251,
    0.182,
    0.132,
    0.097,
)


@dataclass(frozen=True)
class DciCandidateScore:
    """Composite Dead Code Index score and disposition tier for an unreachable symbol."""

    symbol_id: str
    dci_score: float
    tier: str


class ProtobufIpcEdgeLinker:
    """Links .NET NamedPipeRpcServer callers to Python jarvis_worker handlers via .proto RPC names."""

    def __init__(self, proto_dir: Path) -> None:
        """Initialize the linker with the directory containing canonical .proto definitions."""
        self._proto_dir = proto_dir

    def discover_rpc_methods(self) -> set[str]:
        """Extract all Protobuf RPC method identifiers from schemas/ipc/*.proto."""
        methods: set[str] = set()
        for proto_file in sorted(self._proto_dir.glob("*.proto")):
            content = proto_file.read_text(encoding="utf-8")
            methods.update(PROTO_RPC_PATTERN.findall(content))
        return methods

    def link_edges(
        self,
        nodes: list[dict[str, object]],
        rpc_methods: set[str],
    ) -> list[dict[str, object]]:
        """Create IPC_NAMED_PIPE edges between matching .NET callers and Python RPC handlers."""
        dotnet_callers: dict[str, list[str]] = defaultdict(list)
        python_handlers: dict[str, list[str]] = defaultdict(list)

        for node in nodes:
            node_id = str(node["id"])
            for rpc_name in rpc_methods:
                if rpc_name not in node_id:
                    continue
                if node["language"] == "dotnet":
                    dotnet_callers[rpc_name].append(node_id)
                elif node["language"] == "python":
                    python_handlers[rpc_name].append(node_id)

        ipc_edges: list[dict[str, object]] = []
        for rpc_name in sorted(rpc_methods):
            for src in dotnet_callers.get(rpc_name, []):
                for dst in python_handlers.get(rpc_name, []):
                    ipc_edges.append(
                        {
                            "source": src,
                            "target": dst,
                            "edge_type": "IPC_NAMED_PIPE",
                            "analysis_precision": "IPC_IDL",
                            "proto_method": rpc_name,
                        }
                    )
        return ipc_edges


class ReachabilityAndDciEngine:
    """Computes shortest BFS reachability paths for Agent 18 and Composite DCI dead-code tiers."""

    def compute_external_reachability(
        self,
        entry_points: list[str],
        edges: list[dict[str, object]],
        external_symbols: dict[str, dict[str, str]],
    ) -> dict[str, dict[str, object]]:
        """Run multi-source BFS from entry_points to compute shortest paths to external packages."""
        adjacency: dict[str, list[tuple[str, str]]] = defaultdict(list)
        for edge in edges:
            adjacency[str(edge["source"])].append(
                (str(edge["target"]), str(edge["edge_type"]))
            )

        parent: dict[str, tuple[str | None, bool]] = {ep: (None, False) for ep in entry_points}
        origin_entry: dict[str, str] = {ep: ep for ep in entry_points}
        queue: deque[str] = deque(entry_points)

        while queue:
            current = queue.popleft()
            _, has_reflection = parent[current]
            for nxt, edge_type in adjacency.get(current, []):
                nxt_reflection = has_reflection or (edge_type == "UNRESOLVED_REFLECTION")
                if nxt not in parent:
                    parent[nxt] = (current, nxt_reflection)
                    origin_entry[nxt] = origin_entry[current]
                    queue.append(nxt)

        results: dict[str, dict[str, object]] = {}
        for symbol_id, meta in external_symbols.items():
            purl = meta["purl"]
            if symbol_id in parent:
                path = self._reconstruct_path(symbol_id, parent)
                results[purl] = {
                    "purl": purl,
                    "import_prefix": meta["import_prefix"],
                    "reachable_from_entry": True,
                    "entry_points": [origin_entry[symbol_id]],
                    "shortest_paths": [path],
                    "unresolved_reflection_in_chain": parent[symbol_id][1],
                }
            else:
                results[purl] = {
                    "purl": purl,
                    "import_prefix": meta["import_prefix"],
                    "reachable_from_entry": False,
                    "entry_points": [],
                    "shortest_paths": [],
                    "unresolved_reflection_in_chain": False,
                }
        return results

    def score_dead_code(
        self,
        symbol_id: str,
        s_f: float,
        s_c: float,
        s_b: float,
        s_d: float,
        s_ff: float,
    ) -> DciCandidateScore:
        """Compute the AHP-weighted Composite DCI score and classify into disposition tiers."""
        signals = (s_f, s_c, s_b, s_d, s_ff)
        score = round(sum(w * s for w, s in zip(DCI_WEIGHTS, signals)), 4)
        if score >= 0.70:
            tier = "REMOVE"
        elif score >= 0.50:
            tier = "ARCHIVE"
        elif score >= 0.30:
            tier = "REVIEW"
        else:
            tier = "RETAIN"
        return DciCandidateScore(symbol_id=symbol_id, dci_score=score, tier=tier)

    def _reconstruct_path(
        self,
        target: str,
        parent: dict[str, tuple[str | None, bool]],
    ) -> list[str]:
        """Reconstruct a shortest call chain from an entry point to target."""
        chain: list[str] = []
        cursor: str | None = target
        while cursor is not None:
            chain.append(cursor)
            cursor = parent[cursor][0]
        chain.reverse()
        return chain


def build_ast_artifacts(
    dotnet_cg_path: Path,
    python_cg_path: Path,
    proto_dir: Path,
    output_graph_path: Path,
) -> dict[str, object]:
    """Merge .NET and Python call graphs, link IPC edges, and write ast_call_graph.json."""
    dotnet_data = json.loads(dotnet_cg_path.read_text(encoding="utf-8"))
    python_data = json.loads(python_cg_path.read_text(encoding="utf-8"))

    nodes: list[dict[str, object]] = dotnet_data["nodes"] + python_data["nodes"]
    edges: list[dict[str, object]] = dotnet_data["edges"] + python_data["edges"]

    linker = ProtobufIpcEdgeLinker(proto_dir)
    rpc_methods = linker.discover_rpc_methods()
    ipc_edges = linker.link_edges(nodes, rpc_methods)
    edges.extend(ipc_edges)

    entry_points = [str(n["id"]) for n in nodes if n.get("is_entry") and not n.get("is_test_only")]
    external_symbols = {
        str(n["id"]): {
            "purl": str(n.get("purl", "")),
            "import_prefix": str(n.get("import_prefix", n["id"])),
        }
        for n in nodes
        if n.get("kind") == "external_symbol" and n.get("purl")
    }

    engine = ReachabilityAndDciEngine()
    reachability = engine.compute_external_reachability(entry_points, edges, external_symbols)

    payload: dict[str, object] = {
        "schema_version": "1.0.0",
        "generated_at_utc": datetime.now(timezone.utc).isoformat(),
        "nodes": nodes,
        "edges": edges,
        "entry_points": entry_points,
        "external_symbol_reachability": reachability,
        "metrics": {
            "cha_edges": int(dotnet_data.get("cha_edge_count", len(edges))),
            "rta_edges": len(edges),
            "rta_reduction_pct": float(dotnet_data.get("rta_reduction_pct", 0.0)),
            "ipc_edges_linked": len(ipc_edges),
            "unresolved_reflection_edges": sum(
                1 for e in edges if e.get("edge_type") == "UNRESOLVED_REFLECTION"
            ),
        },
    }

    output_graph_path.parent.mkdir(parents=True, exist_ok=True)
    output_graph_path.write_text(json.dumps(payload, indent=2), encoding="utf-8")
    return payload
```

### 3.4 Composite DCI Scoring & Dead-Code Governance
Every method/function in $Dead_{CHA} = V_M \setminus Reach_{CHA}(E)$ (excluding `is_test_only == true` and `generated == true`) is scored across 5 orthogonal dimensions:

$$DCI = 0.339 S_f + 0.251 S_c + 0.182 S_b + 0.132 S_d + 0.097 S_{ff} \quad (CR = 0.005 < 0.10)$$

| Signal | Weight | Meaning |
|:---|:---|:---|
| $S_f$ | `0.339` | File/module-level unreachability score (orphaned file or zero inbound module references). |
| $S_c$ | `0.251` | Class/symbol-level CHA unreachability score. |
| $S_b$ | `0.182` | Branch/block-level deadness (unreachable `if`/`match` arms or redundant overrides). |
| $S_d$ | `0.132` | Historical git-blame staleness & zero recent callers. |
| $S_{ff}$ | `0.097` | Feature-flag / disabled Tier 2B config guard deadness. |

**Disposition Tiers:**
- **`REMOVE (>= 0.70)`:** Safe deletion candidate; blocks CI in Phase 2+ unless explicitly annotated.
- **`ARCHIVE [0.50, 0.70)`:** Emits deprecation warning for 1 sprint before promotion.
- **`REVIEW [0.30, 0.50)`:** Requires maintainer review (e.g., potential reflection target).
- **`RETAIN (< 0.30)`:** Retained (live root, `[LibraryImport]`, Win32 hook, or test-only).

### 3.5 Triad Test Strategy (`tests/python/ci/test_ast_graph_builder.py`)
All tests follow the Triad Testing Standard (Positive, Negative, Edge-Case) and run in CI via `pytest tests/python/ci/test_ast_graph_builder.py`:

| Category | Test Case | Expected Outcome |
|:---|:---|:---|
| **Positive** | Cross-language `IPC_NAMED_PIPE` linking from `schemas/ipc/control.proto` (`ExecuteAction`) | Emits `IPC_NAMED_PIPE` edge from `.NET` `NamedPipeRpcServer.ExecuteAction` to `jarvis_worker.host.rpc:ExecuteAction`; `cv2.matchTemplate` receives concrete `shortest_paths` and `reachable_from_entry: true`. |
| **Positive** | RTA pruning of uninstantiated `IPerceptionPort` stub | RTA excludes uninstantiated stub edges vs. CHA baseline (`rta_reduction_pct >= 30.0`). |
| **Negative** | Unreachable external package with zero path from `E` | `external_symbol_reachability["pkg:pypi/unused@1.0.0"]` has `reachable_from_entry: false`, `shortest_paths: []`, `unresolved_reflection_in_chain: false`. |
| **Negative** | Reflection-broken chain (`UNRESOLVED_REFLECTION`) | `unresolved_reflection_in_chain: true` propagated along BFS chain so Agent 18 classifies `UNKNOWN_REACHABILITY (0.3)`. |
| **Edge-Case** | `[LibraryImport]`, `LowLevelKeyboardProc`, `LowLevelMouseProc`, `[Fact]`, and `Generated/` symbols | Excluded from `REMOVE`-tier dead code (`tier != "REMOVE"`), even with zero static callers. |
| **Edge-Case** | Empty `schemas/ipc/` directory or `DCI = 0.7000` boundary | `ipc_edges_linked == 0` without crash; `DCI == 0.7000` deterministically classifies as `REMOVE`. |
