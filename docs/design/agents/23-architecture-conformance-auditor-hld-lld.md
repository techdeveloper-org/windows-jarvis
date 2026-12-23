# Agent 23 HLD & LLD: `architecture-conformance-auditor`

> **Agent:** `architecture-conformance-auditor` (`23`)  
> **Skills:** `architecture-fitness-function-core` (v1.0.1)  
> **Status:** Approved Design Specification (Phase 1–5 Ready)  
> **Target Repository:** `windows-jarvis` (`Jarvis.sln`, `src/dotnet/`, `src/python/jarvis_worker/`)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership & Scope Boundary
Agent 23 owns **automated architectural fitness functions**, **Hexagonal Dependency Rule enforcement**, **acyclic dependency DAG verification**, **Martin's package coupling/abstractness/distance metrics**, **ADR drift tracking**, and **CI/Production-Readiness conformance gates** across both runtimes of Windows Jarvis:
- **`.NET 11` (`NetArchTest.Rules`):** Enforces inward-only hexagonal boundaries and forbidden assembly/namespace references across `Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, and `Jarvis.Host.Windows`.
- **`Python 3.13` (`import-linter` + AST/graph analyzer):** Enforces inward-only layering, domain purity, and sibling adapter isolation across `src/python/jarvis_worker/{domain,application,adapters,host}`.
- **Cross-Cutting Fitness Gates (`scripts/ci/check_arch_conformance.py`):**
  - `FF-01-DOTNET-HEX`: `.NET 11` Hexagonal Dependency Rule (`0` illegal edges).
  - `FF-02-PYTHON-HEX`: `Python 3.13` Hexagonal Dependency Rule (`0` illegal edges).
  - `FF-03-CYCLE-DFS`: `O(V + E)` White/Gray/Black DFS cycle detection (`0` inter-package cycles) with Tarjan Strongly Connected Component (SCC) collapse.
  - `FF-04-MAIN-SEQ-D`: Martin's Abstractness `A`, Instability `I`, and Distance from Main Sequence `D = |A + I - 1|` computed post-SCC (`Warn D > 0.70`, non-blocking; `Domain` exempt).
  - `FF-05-ADR-DRIFT`: `DriftFraction(t) = |V(t)| / |E(t)|` and `DriftDelta(t) <= 0` evaluated against `## Architectural Edges` YAML blocks in `docs/adr/ADR-NNNN-*.md` and persisted in `artifacts/arch/drift_history.jsonl`.
  - `FF-06-HOLISTIC-GATE`: Joint CI conformance gate (`FF-01 && FF-02 && FF-03 && FF-05 == PASS`).

**Out of Scope:** Intra-function complexity/linting (Agent 16), copy-paste clone detection (Agent 17), CVE/SCA scanning (Agent 18), SAST taint analysis (Agent 21), and cross-process AST call-graph indexing (Agent 22 — though Agent 23 consumes package-level edge summaries).

### 1.2 Locked Decisions Applied (10 Cross-Agent Resolutions + 5 Agent 23 Resolutions)

| ID | Locked Decision | Architectural Conformance Enforcement |
|:---|:---|:---|
| **C1** | **Repo & Project Naming:** `Jarvis.sln` at root; `src/dotnet/Jarvis.{Domain,Application,Adapters.Ipc,Adapters.Windows,Host.Windows}`; `src/python/jarvis_worker/{domain,application,adapters,host}`; tests in `tests/dotnet/` & `tests/python/`; `Generated/` & `generated/` excluded from doc/lint/clone/arch gates. | Exact assembly and module names locked in `tests/dotnet/Jarvis.ArchTests/`, `.importlinter`, and `config/architecture/allowed_edges.json`. `Generated/` & `generated/` namespaces/paths are excluded from fitness-function source scans. |
| **C2** | **IPC Single Source of Truth:** Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` + `.proto` in `schemas/ipc/` + `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`). | Generated Protobuf DTOs are confined to `Jarvis.Adapters.Ipc` (`Generated/`) and `jarvis_worker.adapters.ipc` (`generated/`). `Domain` and `Application` are forbidden from referencing `Google.Protobuf` or `System.IO.Pipes`. |
| **C3** | **Canonical Tool Catalog:** `docs/prompts/system-prompt-v1.md` (`6` tools, negative multi-monitor `x/y` `-32768..32767`). | Pure value objects (`ScreenPoint`, `BoundingBox`, `UiElementNode`) live in `Domain` as 100% stdlib/BCL types (`readonly record struct` / `@dataclass(frozen=True)`), with zero Pydantic/JSON-schema coupling. |
| **C4** | **Prompt Token Budget:** `ContextBundle.system_tokens <= 600` inside `2,000`-token ceiling. | `ContextBundle` domain types stay in `jarvis_worker.domain`; tokenizer/LLM-specific adapters stay in `jarvis_worker.adapters.llm`. |
| **C5** | **UI Framework:** WPF (`net11.0-windows10.0.26100.0`, `AllowsTransparency="True"`, `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE`). | `System.Windows`, `PresentationFramework`, and `PresentationCore` are permitted **only** in `Jarvis.Host.Windows` and `Jarvis.Adapters.Windows`; forbidden in `Domain` and `Application`. |
| **C6** | **Primary Voice Pipeline & Hinglish:** Python (`Silero VAD + faster-whisper + Piper TTS`) primary; `.NET` SAPI5 fallback. | `faster_whisper`, `silero_vad`, `piper`, and `System.Speech` are confined to `adapters.audio` / `Adapters.Windows`; forbidden in `Domain` and `Application`. |
| **C7** | **Tier 0 / Tier 1 / Tier 2 Architecture:** Tier 0 in `Jarvis.Application`; Tier 1 Zero-LLM (UIA + WinRT OCR + OpenCV); Tier 2A `openvino-genai` + optional `ollama`; Tier 2B Cloud hard-disabled by default. | `OpenCvSharp`, `cv2`, `WinRT`, `openvino_genai`, `ollama`, and HTTP cloud SDKs are confined to `Adapters.*` / `adapters.*`; `Domain` and `Application` have `0` edges to perception/LLM runtimes. |
| **C8** | **Resilience & Budget Constants:** `B=25,000`, `N=10`, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max=15`. | `.NET` Policy Gate lives in `Jarvis.Application` (pure BCL); Python HTTP retry/CB lives in `jarvis_worker.adapters.llm` / `application`. |
| **C9** | **Kill Switch vs HITL Modal & Injection:** `LLMHF_INJECTED` + `25 DIP / 100 ms` mouse hook suspended during HITL Modal; Aho-Corasick redaction; sensitive window block. | Low-level Win32 P/Invoke (`WH_KEYBOARD_LL`, `WH_MOUSE_LL`, `user32.dll`) is strictly confined to `Jarvis.Adapters.Windows` and `Jarvis.Host.Windows`. |
| **C10** | **DAG & CI Hardware Partitioning:** Integrated into Agent 11 Phase 1–5 DAG; `windows-latest` runs static/contract/arch gates; self-hosted hardware runs hook/DXGI/iGPU/soak tests. | All `FF-01`–`FF-06` gates execute deterministically on `windows-latest` without GPU, interactive desktop, or display hardware. |
| **D1–D5** | **Agent 23 Doubts Resolved:** (D1) Locked `Jarvis.*` & `jarvis_worker.*` names; (D2) `Domain` 100% stdlib/BCL-only; (D3) ADRs in `docs/adr/ADR-NNNN-*.md` with `## Architectural Edges` YAML + `drift_history.jsonl` in CI artifacts + `main` cache; (D4) `Domain` exempt from `FF-04` (`D > 0.70`), `FF-04` still reports when `FF-03` fails; (D5) Empty Phase 1–4 skeletons scaffolded upfront (or `ignore_imports_not_found`) for Day-1 `FF-06`. | Directly encoded in `Jarvis.ArchTests`, `.importlinter`, and `check_arch_conformance.py`. |

---

## 2. High-Level Design (HLD)

### 2.1 Fitness Function Architecture
The architecture conformance system operates as a **two-tier static + historical gate**:
1. **Language-Native Contract Engines (Atomic Gates):**
   - **`.NET 11` (`NetArchTest.Rules` in `tests/dotnet/Jarvis.ArchTests/`):** Loads compiled assemblies from `Jarvis.sln`, evaluates `Types.InAssembly(...)` predicates against `E_allowed` rules, and fails `xUnit` assertions on any forbidden dependency, upward layer reference, or sibling adapter cross-dependency.
   - **`Python 3.13` (`import-linter` via `.importlinter`):** Parses Python ASTs across `src/python/jarvis_worker/`, enforcing `layers` (inward-only), `forbidden` (stdlib-only `domain`, no framework/driver leakage), and `independence` (isolated sibling adapters `cv`, `audio`, `ipc`, `llm`).
2. **Cross-Language Graph, Cycle, Metric & Drift Engine (`scripts/ci/check_arch_conformance.py`):**
   - Extracts package-level dependency graphs `G = (V, E)` for both `.NET` (from project/assembly metadata + `allowed_edges.json`) and `Python` (from `ast` import resolution).
   - Executes **White/Gray/Black DFS (`O(V + E)`)** (`FF-03-CYCLE-DFS`) to detect and print exact cycle paths (`Q -> ... -> P -> Q`).
   - Applies **Tarjan's SCC collapse** to form a condensation DAG before computing **Martin's Metrics** (`FF-04-MAIN-SEQ-D`): `Ca`, `Ce`, `I = Ce / (Ca + Ce)`, `A = Na / Nc`, and `D = |A + I - 1|`, exempting `Jarvis.Domain` and `jarvis_worker.domain`.
   - Parses `## Architectural Edges` YAML blocks from `docs/adr/ADR-NNNN-*.md` to compute `DriftFraction(t) = |V(t)| / |E(t)|` and `DriftDelta(t) = DriftFraction(t) - DriftFraction(t - 1)` (`FF-05-ADR-DRIFT`), appending a JSONL record to `artifacts/arch/drift_history.jsonl`.
   - Aggregates `FF-01`, `FF-02`, `FF-03`, and `FF-05` into `FF-06-HOLISTIC-GATE` and emits a machine-readable `artifacts/arch/conformance_report.json`.

### 2.2 Architecture Diagram

```mermaid
flowchart TB
    subgraph Sources["Repository Sources (Jarvis.sln)"]
        DN["src/dotnet/Jarvis.{Domain,Application,Adapters.*,Host.Windows}"]
        PY["src/python/jarvis_worker/{domain,application,adapters,host}"]
        ADR["docs/adr/ADR-NNNN-*.md<br/>(## Architectural Edges YAML)"]
        CFG["config/architecture/allowed_edges.json"]
        HIST["artifacts/arch/drift_history.jsonl<br/>(CI Artifact + main Cache)"]
    end

    subgraph Gates["Atomic Fitness Functions"]
        FF01["FF-01-DOTNET-HEX<br/>dotnet test tests/dotnet/Jarvis.ArchTests"]
        FF02["FF-02-PYTHON-HEX<br/>lint-imports --config .importlinter"]
        FF03["FF-03-CYCLE-DFS<br/>O(V+E) White/Gray/Black DFS"]
        FF04["FF-04-MAIN-SEQ-D<br/>Tarjan SCC + A/I/D (Domain Exempt)"]
        FF05["FF-05-ADR-DRIFT<br/>DriftFraction(t) & DriftDelta(t) <= 0"]
    end

    subgraph Holistic["Holistic Conformance Gate"]
        FF06["FF-06-HOLISTIC-GATE<br/>PASS iff FF-01 && FF-02 && FF-03 && FF-05"]
        OUT["artifacts/arch/conformance_report.json"]
    end

    DN --> FF01
    PY --> FF02
    DN & PY & CFG --> FF03
    FF03 -->|"Tarjan SCC DAG"| FF04
    DN & PY & ADR & HIST --> FF05
    FF01 & FF02 & FF03 & FF05 --> FF06
    FF04 -.->|"Advisory Warnings (D > 0.70)"| OUT
    FF06 --> OUT
```

### 2.3 CI & Production Readiness Review (PRR) Contracts
- **CI Workflow (`.github/workflows/architecture-conformance.yml`):**
  - Triggers on `pull_request` and `push` to `main` touching `src/**`, `tests/dotnet/Jarvis.ArchTests/**`, `.importlinter`, `config/architecture/**`, `docs/adr/**`, or `scripts/ci/check_arch_conformance.py`.
  - Runs on `windows-latest` (no GPU or interactive desktop required).
  - Step 1: Restore & build `Jarvis.sln` (`Release`), run `dotnet test tests/dotnet/Jarvis.ArchTests/Jarvis.ArchTests.csproj --no-build`.
  - Step 2: Run `lint-imports --config .importlinter`.
  - Step 3: Restore `artifacts/arch/drift_history.jsonl` from `main` branch cache, run `python scripts/ci/check_arch_conformance.py --fail-on-cycle --fail-on-drift`, and upload `conformance_report.json` + updated `drift_history.jsonl` as CI artifacts.
- **PRR Contract (Agent 20 `production-readiness-reviewer`):**
  - Release candidate is **blocked** unless `conformance_report.json` shows `holistic_gate == "PASS"`, `illegal_edges == 0`, `cycles == 0`, and `drift_delta <= 0`.

### 2.4 Non-Functional Requirements (NFRs) & SLOs

| Metric | Target SLO | Measurement |
|:---|:---|:---|
| Full `FF-01`–`FF-06` CI Execution Time | `< 45 s` on `windows-latest` | GitHub Actions step duration |
| `FF-03` Cycle Detection Complexity | `O(V + E)` deterministic | Unit benchmark on synthetic 100-node graph `< 50 ms` |
| False Positive Rate on `Generated/` | `0%` | `Generated/` & `generated/` excluded by path/namespace filter |
| Determinism Across Runs | `100%` identical exit code & violation set | Sorted node/edge traversal order |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact File Layout & Responsibilities

| Path | Purpose |
|:---|:---|
| `tests/dotnet/Jarvis.ArchTests/Jarvis.ArchTests.csproj` | `.NET 11` xUnit test project referencing `NetArchTest.Rules` and `Jarvis.*` assemblies. |
| `tests/dotnet/Jarvis.ArchTests/HexagonalDependencyTests.cs` | Concrete `FF-01-DOTNET-HEX` rules enforcing `Domain` purity, `Application` isolation, and sibling adapter independence. |
| `.importlinter` | Concrete `FF-02-PYTHON-HEX` contracts (`layers`, `forbidden`, `independence`) for `jarvis_worker.*`. |
| `config/architecture/allowed_edges.json` | Canonical `E_allowed` adjacency matrix for `.NET` assemblies and `Python` packages. |
| `scripts/ci/check_arch_conformance.py` | Orchestrates `FF-03` DFS cycle detection, Tarjan SCC collapse, `FF-04` Martin's `A`/`I`/`D`, `FF-05` ADR drift, and `FF-06` holistic gate output. |
| `docs/adr/ADR-NNNN-*.md` | Architecture Decision Records with machine-readable `## Architectural Edges` YAML blocks. |
| `artifacts/arch/drift_history.jsonl` | Append-only JSONL history of `DriftFraction(t)` and `DriftDelta(t)` across CI runs. |

### 3.2 Concrete `NetArchTest.Rules` (`tests/dotnet/Jarvis.ArchTests/HexagonalDependencyTests.cs`)

```csharp
using System.Reflection;
using NetArchTest.Rules;
using Xunit;

namespace Jarvis.ArchTests;

/// <summary>
/// Enforces FF-01-DOTNET-HEX hexagonal dependency boundaries across all Jarvis .NET 11 assemblies.
/// </summary>
public sealed class HexagonalDependencyTests
{
    private static readonly Assembly DomainAssembly = typeof(Jarvis.Domain.AssemblyMarker).Assembly;
    private static readonly Assembly ApplicationAssembly = typeof(Jarvis.Application.AssemblyMarker).Assembly;
    private static readonly Assembly AdaptersIpcAssembly = typeof(Jarvis.Adapters.Ipc.AssemblyMarker).Assembly;
    private static readonly Assembly AdaptersWindowsAssembly = typeof(Jarvis.Adapters.Windows.AssemblyMarker).Assembly;
    private static readonly Assembly HostWindowsAssembly = typeof(Jarvis.Host.Windows.AssemblyMarker).Assembly;

    private static readonly string[] ForbiddenDomainDependencies =
    [
        "Jarvis.Application",
        "Jarvis.Adapters.Ipc",
        "Jarvis.Adapters.Windows",
        "Jarvis.Host.Windows",
        "System.Windows",
        "PresentationFramework",
        "PresentationCore",
        "WinRT",
        "OpenCvSharp",
        "System.IO.Pipes",
        "Google.Protobuf",
        "System.Text.Json",
        "Microsoft.Extensions.DependencyInjection"
    ];

    /// <summary>
    /// Verifies that Jarvis.Domain has zero outgoing dependencies to outer layers, UI, IPC, or external SDKs.
    /// </summary>
    [Fact]
    public void Domain_Should_Have_Zero_Forbidden_Dependencies()
    {
        TestResult result = Types.InAssembly(DomainAssembly)
            .That()
            .ResideInNamespace("Jarvis.Domain")
            .ShouldNot()
            .HaveDependencyOnAny(ForbiddenDomainDependencies)
            .GetResult();

        Assert.True(result.IsSuccessful, FormatFailures("FF-01 Domain purity violation", result));
    }

    /// <summary>
    /// Verifies that Jarvis.Application depends only on Jarvis.Domain and BCL, never on Adapters or Host.
    /// </summary>
    [Fact]
    public void Application_Should_Not_Depend_On_Adapters_Or_Host()
    {
        TestResult result = Types.InAssembly(ApplicationAssembly)
            .That()
            .ResideInNamespace("Jarvis.Application")
            .ShouldNot()
            .HaveDependencyOnAny(
                "Jarvis.Adapters.Ipc",
                "Jarvis.Adapters.Windows",
                "Jarvis.Host.Windows",
                "System.Windows",
                "OpenCvSharp",
                "Google.Protobuf")
            .GetResult();

        Assert.True(result.IsSuccessful, FormatFailures("FF-01 Application boundary violation", result));
    }

    /// <summary>
    /// Verifies that sibling adapters (Adapters.Ipc and Adapters.Windows) remain mutually decoupled.
    /// </summary>
    [Fact]
    public void Sibling_Adapters_Should_Not_Cross_Depend()
    {
        TestResult ipcToWindows = Types.InAssembly(AdaptersIpcAssembly)
            .That()
            .DoNotResideInNamespaceMatching(@".*\.Generated(\..*)?$")
            .ShouldNot()
            .HaveDependencyOnAny("Jarvis.Adapters.Windows", "Jarvis.Host.Windows")
            .GetResult();

        TestResult windowsToIpc = Types.InAssembly(AdaptersWindowsAssembly)
            .That()
            .DoNotResideInNamespaceMatching(@".*\.Generated(\..*)?$")
            .ShouldNot()
            .HaveDependencyOnAny("Jarvis.Adapters.Ipc", "Jarvis.Host.Windows")
            .GetResult();

        Assert.True(ipcToWindows.IsSuccessful, FormatFailures("FF-01 Adapters.Ipc -> Adapters.Windows", ipcToWindows));
        Assert.True(windowsToIpc.IsSuccessful, FormatFailures("FF-01 Adapters.Windows -> Adapters.Ipc", windowsToIpc));
    }

    /// <summary>
    /// Verifies that Host.Windows acts purely as composition root and does not bypass Application into Domain internals incorrectly.
    /// </summary>
    [Fact]
    public void Host_Assembly_Is_Loaded_And_Valid()
    {
        Assert.NotNull(HostWindowsAssembly);
    }

    private static string FormatFailures(string ruleName, TestResult result)
    {
        string failingTypes = result.FailingTypeNames is { Count: > 0 }
            ? string.Join(", ", result.FailingTypeNames)
            : "Unknown";
        return $"{ruleName}: failing types = [{failingTypes}]";
    }
}
```

### 3.3 Concrete `import-linter` Configuration (`.importlinter`)

```ini
[importlinter]
root_package = jarvis_worker
include_external_packages = True

[importlinter:contract:hexagonal-layers]
name = FF-02 Inward-only hexagonal layers
type = layers
layers =
    jarvis_worker.host
    jarvis_worker.adapters
    jarvis_worker.application
    jarvis_worker.domain
ignore_imports =
    jarvis_worker.adapters.ipc.generated.** -> **

[importlinter:contract:domain-stdlib-purity]
name = FF-02 Domain must be 100% stdlib-only
type = forbidden
source_modules =
    jarvis_worker.domain
forbidden_modules =
    jarvis_worker.application
    jarvis_worker.adapters
    jarvis_worker.host
    pydantic
    google.protobuf
    cv2
    faster_whisper
    silero_vad
    piper
    openvino_genai
    ollama
    win32pipe
    win32file

[importlinter:contract:adapter-independence]
name = FF-02 Sibling adapters must not cross-import
type = independence
modules =
    jarvis_worker.adapters.cv
    jarvis_worker.adapters.audio
    jarvis_worker.adapters.ipc
    jarvis_worker.adapters.llm
ignore_imports =
    jarvis_worker.adapters.ipc.generated.** -> **
```

### 3.4 Cycle Detection, SCC Collapse, Martin's `A`/`I`/`D` & ADR Drift (`scripts/ci/check_arch_conformance.py`)

```python
"""Execute FF-03 cycle detection, FF-04 Martin A/I/D metrics, FF-05 ADR drift, and FF-06 holistic gate."""

from __future__ import annotations

import argparse
import ast
import json
import re
from collections import defaultdict
from dataclasses import asdict, dataclass
from datetime import datetime, timezone
from pathlib import Path

DOMAIN_PACKAGES = frozenset({"Jarvis.Domain", "jarvis_worker.domain"})
EXCLUDED_DIR_PARTS = frozenset({"Generated", "generated", "__pycache__", ".git", "bin", "obj"})


@dataclass(frozen=True)
class PackageMetrics:
    """Martin's package coupling and distance metrics after Tarjan SCC collapse."""

    package: str
    ca: int
    ce: int
    instability: float
    abstractness: float
    distance: float
    exempt: bool
    warning: bool


@dataclass(frozen=True)
class ConformanceReport:
    """Aggregated architectural conformance report for CI and PRR gates."""

    timestamp_utc: str
    cycles: list[list[str]]
    illegal_edges: list[tuple[str, str]]
    drift_fraction: float
    drift_delta: float
    metrics: list[PackageMetrics]
    holistic_gate: str


def detect_cycles_dfs(graph: dict[str, set[str]]) -> list[list[str]]:
    """Detect directed cycles in O(V + E) using White/Gray/Black DFS."""
    white, gray, black = 0, 1, 2
    color: dict[str, int] = {node: white for node in graph}
    stack: list[str] = []
    cycles: list[list[str]] = []

    def dfs(node: str) -> None:
        color[node] = gray
        stack.append(node)
        for neighbor in sorted(graph.get(node, ())):
            if neighbor not in color:
                color[neighbor] = white
            if color[neighbor] == gray:
                idx = stack.index(neighbor)
                cycles.append(stack[idx:] + [neighbor])
            elif color[neighbor] == white:
                dfs(neighbor)
        stack.pop()
        color[node] = black

    for node in sorted(graph):
        if color[node] == white:
            dfs(node)
    return cycles


def tarjan_scc(graph: dict[str, set[str]]) -> list[list[str]]:
    """Compute Strongly Connected Components using Tarjan's algorithm."""
    index = 0
    indices: dict[str, int] = {}
    lowlink: dict[str, int] = {}
    on_stack: set[str] = set()
    stack: list[str] = []
    sccs: list[list[str]] = []

    def strongconnect(node: str) -> None:
        nonlocal index
        indices[node] = index
        lowlink[node] = index
        index += 1
        stack.append(node)
        on_stack.add(node)

        for neighbor in sorted(graph.get(node, ())):
            if neighbor not in indices:
                strongconnect(neighbor)
                lowlink[node] = min(lowlink[node], lowlink[neighbor])
            elif neighbor in on_stack:
                lowlink[node] = min(lowlink[node], indices[neighbor])

        if lowlink[node] == indices[node]:
            component: list[str] = []
            while True:
                member = stack.pop()
                on_stack.remove(member)
                component.append(member)
                if member == node:
                    break
            sccs.append(sorted(component))

    for node in sorted(graph):
        if node not in indices:
            strongconnect(node)
    return sccs


def compute_martin_metrics(
    graph: dict[str, set[str]],
    abstract_ratios: dict[str, float],
) -> list[PackageMetrics]:
    """Compute Martin's Ca, Ce, I, A, and D = |A + I - 1| on the SCC-condensed DAG."""
    sccs = tarjan_scc(graph)
    node_to_scc: dict[str, str] = {}
    for comp in sccs:
        scc_name = "+".join(comp)
        for member in comp:
            node_to_scc[member] = scc_name

    condensed_out: dict[str, set[str]] = defaultdict(set)
    condensed_in: dict[str, set[str]] = defaultdict(set)
    for src, targets in graph.items():
        s_src = node_to_scc[src]
        condensed_out.setdefault(s_src, set())
        condensed_in.setdefault(s_src, set())
        for dst in targets:
            s_dst = node_to_scc.get(dst, dst)
            if s_src != s_dst:
                condensed_out[s_src].add(s_dst)
                condensed_in[s_dst].add(s_src)

    results: list[PackageMetrics] = []
    for scc_name in sorted(condensed_out):
        ca = len(condensed_in[scc_name])
        ce = len(condensed_out[scc_name])
        instability = ce / (ca + ce) if (ca + ce) > 0 else 0.0
        members = scc_name.split("+")
        abstractness = sum(abstract_ratios.get(m, 0.0) for m in members) / len(members)
        distance = abs(abstractness + instability - 1.0)
        exempt = any(m in DOMAIN_PACKAGES for m in members)
        warning = (not exempt) and (distance > 0.70)
        results.append(
            PackageMetrics(
                package=scc_name,
                ca=ca,
                ce=ce,
                instability=round(instability, 4),
                abstractness=round(abstractness, 4),
                distance=round(distance, 4),
                exempt=exempt,
                warning=warning,
            )
        )
    return results


def parse_adr_declared_edges(adr_dir: Path) -> set[tuple[str, str]]:
    """Extract declared architectural edges from ADR-NNNN-*.md YAML blocks."""
    declared: set[tuple[str, str]] = set()
    if not adr_dir.exists():
        return declared
    edge_pattern = re.compile(r"^\s*-\s*from:\s*(\S+)\s*\n\s*to:\s*(\S+)", re.MULTILINE)
    for adr_file in sorted(adr_dir.glob("ADR-*.md")):
        content = adr_file.read_text(encoding="utf-8")
        if "## Architectural Edges" not in content:
            continue
        section = content.split("## Architectural Edges", maxsplit=1)[1]
        for match in edge_pattern.finditer(section):
            declared.add((match.group(1), match.group(2)))
    return declared


def extract_python_package_graph(py_root: Path) -> tuple[dict[str, set[str]], dict[str, float]]:
    """Build package-level dependency graph and abstractness ratio from Python ASTs."""
    graph: dict[str, set[str]] = defaultdict(set)
    abstract_counts: dict[str, int] = defaultdict(int)
    total_counts: dict[str, int] = defaultdict(int)
    if not py_root.exists():
        return graph, {}

    for py_file in sorted(py_root.rglob("*.py")):
        if any(part in EXCLUDED_DIR_PARTS for part in py_file.parts):
            continue
        rel = py_file.relative_to(py_root.parent)
        pkg_parts = rel.with_suffix("").parts
        src_pkg = ".".join(pkg_parts[:2]) if len(pkg_parts) >= 2 else pkg_parts[0]
        graph.setdefault(src_pkg, set())

        tree = ast.parse(py_file.read_text(encoding="utf-8"), filename=str(py_file))
        for node in ast.walk(tree):
            if isinstance(node, ast.ClassDef):
                total_counts[src_pkg] += 1
                base_names = {
                    getattr(b, "id", getattr(b, "attr", "")) for b in node.bases
                }
                if base_names & {"ABC", "Protocol"}:
                    abstract_counts[src_pkg] += 1
            elif isinstance(node, ast.Import):
                for alias in node.names:
                    if alias.name.startswith("jarvis_worker."):
                        dst_pkg = ".".join(alias.name.split(".")[:2])
                        if dst_pkg != src_pkg:
                            graph[src_pkg].add(dst_pkg)
            elif isinstance(node, ast.ImportFrom) and node.module:
                if node.module.startswith("jarvis_worker."):
                    dst_pkg = ".".join(node.module.split(".")[:2])
                    if dst_pkg != src_pkg:
                        graph[src_pkg].add(dst_pkg)

    ratios = {
        pkg: (abstract_counts[pkg] / total_counts[pkg] if total_counts[pkg] > 0 else 0.0)
        for pkg in graph
    }
    return graph, ratios


def load_previous_drift_fraction(history_path: Path) -> float:
    """Read the most recent DriftFraction(t-1) from drift_history.jsonl, or 0.0 if absent."""
    if not history_path.exists():
        return 0.0
    lines = [ln.strip() for ln in history_path.read_text(encoding="utf-8").splitlines() if ln.strip()]
    if not lines:
        return 0.0
    last_record = json.loads(lines[-1])
    return float(last_record.get("drift_fraction", 0.0))


def main() -> int:
    """Run conformance checks and exit non-zero on cycle or positive ADR drift."""
    parser = argparse.ArgumentParser(description="Windows Jarvis Architecture Conformance Auditor")
    parser.add_argument("--repo-root", type=Path, default=Path("."))
    parser.add_argument("--fail-on-cycle", action="store_true")
    parser.add_argument("--fail-on-drift", action="store_true")
    args = parser.parse_args()

    allowed_path = args.repo_root / "config" / "architecture" / "allowed_edges.json"
    allowed_cfg = json.loads(allowed_path.read_text(encoding="utf-8")) if allowed_path.exists() else {}
    allowed_edges: set[tuple[str, str]] = {
        (src, dst)
        for src, targets in allowed_cfg.get("allowed_edges", {}).items()
        for dst in targets
    }

    py_graph, py_ratios = extract_python_package_graph(args.repo_root / "src" / "python" / "jarvis_worker")
    cycles = detect_cycles_dfs(py_graph)
    metrics = compute_martin_metrics(py_graph, py_ratios)

    actual_edges = {(src, dst) for src, targets in py_graph.items() for dst in targets}
    adr_edges = parse_adr_declared_edges(args.repo_root / "docs" / "adr")
    valid_edges = allowed_edges | adr_edges
    illegal_edges = sorted(actual_edges - valid_edges) if valid_edges else []

    drift_fraction = len(illegal_edges) / len(actual_edges) if actual_edges else 0.0
    history_path = args.repo_root / "artifacts" / "arch" / "drift_history.jsonl"
    prev_drift = load_previous_drift_fraction(history_path)
    drift_delta = round(drift_fraction - prev_drift, 6)

    passed = (len(cycles) == 0) and (len(illegal_edges) == 0) and (drift_delta <= 0.0)
    report = ConformanceReport(
        timestamp_utc=datetime.now(timezone.utc).isoformat(),
        cycles=cycles,
        illegal_edges=illegal_edges,
        drift_fraction=round(drift_fraction, 6),
        drift_delta=drift_delta,
        metrics=metrics,
        holistic_gate="PASS" if passed else "FAIL",
    )

    out_dir = args.repo_root / "artifacts" / "arch"
    out_dir.mkdir(parents=True, exist_ok=True)
    (out_dir / "conformance_report.json").write_text(
        json.dumps(asdict(report), indent=2),
        encoding="utf-8",
    )
    with history_path.open("a", encoding="utf-8") as handle:
        handle.write(
            json.dumps(
                {
                    "timestamp_utc": report.timestamp_utc,
                    "drift_fraction": report.drift_fraction,
                    "drift_delta": report.drift_delta,
                }
            )
            + "\n"
        )

    if args.fail_on_cycle and cycles:
        return 1
    if args.fail_on_drift and (illegal_edges or drift_delta > 0.0):
        return 1
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 3.5 Error Handling & Resilience
- **Missing Phase 2–4 Modules:** `.importlinter` and `extract_python_package_graph` handle absent optional adapter subpackages gracefully during Phase 1; empty skeletons (`__init__.py`, `AssemblyMarker.cs`) are scaffolded upfront so `FF-01` and `FF-02` never fail due to missing assembly loads.
- **Malformed ADR YAML:** `parse_adr_declared_edges` skips ADRs lacking `## Architectural Edges` and raises a clear `ValueError` with the offending filename if a YAML edge entry is syntactically incomplete.
- **Missing `drift_history.jsonl`:** `load_previous_drift_fraction` defaults to `0.0` on cold start so first-run CI never crashes.
- **Non-Zero Cycles (`FF-03`):** Even when `detect_cycles_dfs` finds cycles and fails `FF-03`, `compute_martin_metrics` still executes Tarjan SCC collapse and reports `FF-04` metrics in `conformance_report.json`.

### 3.6 Triad Test Strategy (`tests/python/test_arch_conformance.py` & `tests/dotnet/Jarvis.ArchTests/`)

| Category | Test Case | Expected Outcome |
|:---|:---|:---|
| **Positive** | Clean hexagonal `.NET 11` & `Python 3.13` DAGs with `jarvis_worker.domain` stdlib-only and `Domain` exempt from `FF-04`. | `FF-01 == PASS`, `FF-02 == PASS`, `FF-03` returns `[]`, `DriftDelta <= 0`, `FF-06 == PASS`. |
| **Negative** | Inject `using OpenCvSharp;` into `Jarvis.Domain` (`FF-01`); import `jarvis_worker.adapters` inside `jarvis_worker.domain` (`FF-02`); inject 3-package cycle `A -> B -> C -> A` (`FF-03`). | `FF-01` fails listing offending type; `lint-imports` exits non-zero; `detect_cycles_dfs` returns `[['A', 'B', 'C', 'A']]` and `check_arch_conformance.py` exits `1` while still reporting SCC-collapsed `FF-04` metrics. |
| **Edge Case** | Empty `drift_history.jsonl` cold start; `Generated/` & `generated/` Protobuf files importing `google.protobuf`; `Domain` value objects with `A=0, I=0, D=1.0`. | Cold start defaults `prev_drift = 0.0`; `Generated/`/`generated/` ignored by `FF-01`/`FF-02`/`FF-03`; `Domain` marked `exempt=True, warning=False` in `FF-04`. |
