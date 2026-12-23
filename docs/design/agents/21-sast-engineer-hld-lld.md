# Agent 21 HLD & LLD: `sast-engineer`

> **Agent:** `sast-engineer` (`agents/sast-engineer/agent.md`)  
> **Skills Applied:** `application-security-core`, `devsecops-core`  
> **Status:** Design Complete (Aligned with [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md) & [`21-sast-engineer-doubts.md`](../../planning/doubts/21-sast-engineer-doubts.md))  
> **Phase:** Phase 1+ (CI Security Gate on `windows-latest`)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership & Scope Boundary
Agent 21 (`sast-engineer`) owns **first-party Static Application Security Testing (SAST)** for Windows Jarvis across `.NET 11` (`11.0.101`) and `Python 3.13`:
- **Engines Owned:**
  - `.NET 11`: Built-in Roslyn Security Analyzers (`Microsoft.CodeAnalysis.NetAnalyzers` with `<AnalysisModeSecurity>All</AnalysisModeSecurity>`) + Semgrep (`p/csharp`, `p/owasp-top-ten`, `security/semgrep/dotnet-win32.yaml`).
  - `Python 3.13`: Bandit (`bandit -r src/python/jarvis_worker -f sarif`) + Semgrep (`p/python`, `p/owasp-top-ten`, `security/semgrep/python-worker.yaml`).
- **Custom Rules Owned:** Windows desktop agent attack-surface rules covering `Process.Start`, Win32 P/Invoke buffer safety (`[LibraryImport]`, `SafeHandle`, `CharSet.Unicode`), Named Pipe (`\\.\pipe\WindowsJarvis.Control.v1`) & MMF (`Local\WindowsJarvis.FrameEvent.v1`) ACLs, `subprocess`, `eval`/`exec`, unsafe deserialization, and OCR/UIA/LLM-to-sink taint flows.
- **Outputs & Governance Owned:** SARIF v2.1.0 generation (`roslyn.sarif`, `semgrep.sarif`, `bandit.sarif`), conditional GitHub Code Scanning upload, deduplicated `artifacts/sast/sast_findings.json`, CVSS v4.0 merge gating (`scripts/ci/sast_gate.py`), triage SLAs, and `.sast-suppressions.json` governance.
- **Out of Scope (Handed Off):**
  - Third-party SCA / CVE / SBOM scanning -> `dependency-vulnerability-analyst` (Agent 18).
  - Runtime Aho-Corasick prompt-injection redaction & sensitive-window blocking -> `security-defense-architect` (Agent 09).
  - Code-style/linting (`dotnet format`, `ruff`, `mypy`) -> `static-analysis-engineer` (Agent 16).
  - Production Readiness Review aggregation -> `production-readiness-reviewer` (Agent 20).

### 1.2 Locked Cross-Agent & Agent-21 Decisions Applied

| Decision ID | Locked Resolution Applied in This Design |
|:---|:---|
| **Conflict #1 (Repo Layout)** | Root `Jarvis.sln`; `.NET 11` projects under `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); `Python 3.13` under `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); tests under `tests/dotnet/` & `tests/python/`. `Generated/` and `generated/` (Protobuf/interop generated code) are **excluded** from SAST scanning. |
| **Conflict #2 (IPC & Sync)** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`schemas/ipc/*.proto`) and `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) for MMF readiness; custom Roslyn/Semgrep rules enforce `PipeSecurity` / `MemoryMappedFileSecurity` current-user SID ACLs. |
| **Conflict #3 & #7 (Tool Schema & Tiers)** | Canonical 6-tool schema (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`) validated via `ActionPlan.model_validate_json`. Tier 0 (`<50ms`) in `.NET 11`; Tier 1 Zero-LLM; Tier 2A `openvino-genai`/`Ollama`; Tier 2B hard-disabled by default. |
| **Conflict #5 (UI Framework)** | WPF (`net11.0-windows10.0.26100.0`) with `AllowsTransparency="True"` and `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE`; P/Invoke rules target `Jarvis.Adapters.Windows` & `Jarvis.Host.Windows`. |
| **Conflict #9 (Prompt Injection)** | Aho-Corasick redaction (`[REDACTED_UNTRUSTED_INJECTION]`) & sensitive-window block; Semgrep taint rules verify untrusted OCR/UIA/LLM data passes canonical sanitizers before reaching OS sinks. |
| **Conflict #10 (CI Partitioning)** | `windows-latest` GitHub Actions runner executes all SAST gates (Roslyn, Bandit, Semgrep, `sast_gate.py`) in CI without requiring Arc iGPU or interactive desktop. |
| **Doubt #2 (SARIF Upload)** | Always persist `artifacts/sast/sast_findings.json` and `*.sarif` as downloadable CI artifacts; run `github/codeql-action/upload-sarif` (commit-SHA pinned) conditionally when repo is public or GHAS is enabled (`continue-on-error: true` fallback). |
| **Doubt #3 (Sanitizers)** | Canonical Python taint sanitizers: `ActionPlan.model_validate_json`, `validate_action_schema`, `canonicalize_allowed_path`. |
| **Doubt #4 (Roslyn .NET 11)** | Built-in `Microsoft.CodeAnalysis.NetAnalyzers` (`<AnalysisModeSecurity>All</AnalysisModeSecurity>`) covering `CA2100`, `CA3001–CA3012`, `CA5350–CA5405` on `.NET 11.0.101` with `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>` from Phase 1. |
| **Doubt #5 (Suppression & Gate)** | Repo maintainers in `CODEOWNERS` own `approved_by` in `.sast-suppressions.json` (`expires_at <= 90 days`). `CRITICAL` (`>= 9.0`) is blocking from Phase 1; `HIGH` (`7.0–8.9`) is advisory in Phase 1 bootstrap and blocking from Phase 2+. |

---

## 2. High-Level Design (HLD)

### 2.1 SAST Pipeline Architecture

```mermaid
flowchart TD
    PR["PR / Push / Nightly Schedule (windows-latest)"] --> Checkout["Checkout & Path Filter<br/>(Exclude Generated/ & generated/)"]

    Checkout --> DotnetBuild["dotnet build Jarvis.sln -c Release<br/>(AnalysisModeSecurity=All, ErrorLog=roslyn.sarif)"]
    Checkout --> SemgrepDotnet["Semgrep .NET Scan<br/>(p/csharp, p/owasp-top-ten, security/semgrep/dotnet-win32.yaml)"]
    Checkout --> BanditPy["Bandit Python Scan<br/>(bandit -r src/python/jarvis_worker -f sarif)"]
    Checkout --> SemgrepPy["Semgrep Python Scan<br/>(p/python, p/owasp-top-ten, security/semgrep/python-worker.yaml)"]

    DotnetBuild --> RoslynSarif["artifacts/sast/roslyn.sarif"]
    SemgrepDotnet --> SemgrepDotnetSarif["artifacts/sast/semgrep-dotnet.sarif"]
    BanditPy --> BanditSarif["artifacts/sast/bandit.sarif"]
    SemgrepPy --> SemgrepPySarif["artifacts/sast/semgrep-python.sarif"]

    RoslynSarif --> Gate["scripts/ci/sast_gate.py<br/>Normalize, Deduplicate, Validate Suppressions, Score CVSS v4.0"]
    SemgrepDotnetSarif --> Gate
    BanditSarif --> Gate
    SemgrepPySarif --> Gate
    Supp[".sast-suppressions.json<br/>(CODEOWNERS approved_by, <=90d TTL)"] --> Gate

    Gate --> Findings["artifacts/sast/sast_findings.json"]
    Gate --> Artifacts["Upload CI Artifacts<br/>(*.sarif + sast_findings.json)"]
    Gate --> CondUpload{"Public Repo or<br/>GHAS Enabled?"}
    CondUpload -- Yes --> CodeQLUpload["github/codeql-action/upload-sarif<br/>(SHA-pinned, continue-on-error: true)"]
    CondUpload -- No --> Verdict

    Gate --> Verdict{"Severity Gate<br/>(Phase 1 vs Phase 2+)"}
    Verdict -- "CRITICAL >= 9.0<br/>or Expired Suppression<br/>or Bare #nosec/#pragma" --> Fail["FAIL Build (Exit 1)"]
    Verdict -- "HIGH 7.0-8.9<br/>(Phase 2+)" --> Fail
    Verdict -- "Pass / Phase 1 Advisory HIGH" --> Pass["PASS Gate -> PRR (Agent 20)"]
```

### 2.2 CI & Production Readiness Review (PRR) Contracts

| Contract | Producer | Consumer | Schema / Interface |
|:---|:---|:---|:---|
| **SAST Gate Report** | `scripts/ci/sast_gate.py` | GitHub Actions, Agent 20 (`production-readiness-reviewer`) | `artifacts/sast/sast_findings.json` (summary counts by CVSS tier, deduplicated findings, suppression audit, `gate_status`: `PASS \| FAIL`) |
| **SARIF v2.1.0 Bundles** | Roslyn, Semgrep, Bandit | GitHub Code Scanning (`upload-sarif`), CI Artifacts | `artifacts/sast/{roslyn,semgrep-dotnet,semgrep-python,bandit}.sarif` |
| **Suppression Registry** | Maintainers (`CODEOWNERS`) | `scripts/ci/sast_gate.py` | `.sast-suppressions.json` |
| **PRR Security Evidence** | Agent 21 CI Workflow | Agent 20 PRR Checklist | Zero open `CRITICAL` findings; zero expired suppressions; `100%` negative-fixture detection in `tests/python/sast/` |

### 2.3 Non-Functional Requirements (NFRs) & SLOs

| Metric | Target / SLO | Enforcement Mechanism |
|:---|:---|:---|
| **PR Incremental Scan Latency** | `<= 180 seconds` end-to-end on `windows-latest` | Parallel matrix/steps for `.NET 11` and `Python 3.13`; Semgrep `--exclude` on `Generated/`, `generated/`, `bin/`, `obj/` |
| **Nightly Full Scan Latency** | `<= 600 seconds` | Full ruleset (`p/csharp`, `p/python`, `p/owasp-top-ten`, custom rules) across all `src/` |
| **Custom Rule Recall (Negative Fixtures)** | `100%` detection on known-bad fixtures | `tests/python/sast/test_sast_rules.py` & `tests/fixtures/sast/` |
| **Triage & Remediation SLAs** | `CRITICAL (>= 9.0)`: Triage `<= 4h`, Fix `<= 24h`<br/>`HIGH (7.0–8.9)`: Triage `<= 24h`, Fix `<= 7d`<br/>`MEDIUM (4.0–6.9)`: Fix `<= 30d` | Enforced via `sast_gate.py` + `expires_at <= 90 days` cap on `.sast-suppressions.json` |
| **Deterministic Deduplication** | `0` duplicate `(file, line, cwe_id)` pairs in `sast_findings.json` | Canonical key `sha256(normalized_file_path + ":" + start_line + ":" + cwe_id)` |

---

## 3. Low-Level Design (LLD)

### 3.1 Canonical File Layout

| Path | Purpose |
|:---|:---|
| `security/semgrep/dotnet-win32.yaml` | Custom Semgrep rules for `.NET 11` (`Process.Start`, P/Invoke, `Assembly.Load`/`BinaryFormatter`, Named Pipe & MMF ACLs) |
| `security/semgrep/python-worker.yaml` | Custom Semgrep rules for `Python 3.13` (`subprocess`, `eval`/`exec`, unsafe deserialization, OCR/UIA/LLM taint flow) |
| `scripts/ci/sast_gate.py` | SARIF v2.1.0 aggregator, deduplicator, bare-suppression scanner, `.sast-suppressions.json` validator, CVSS v4.0 gate |
| `.sast-suppressions.json` | Central suppression registry with `finding_key`, `status_rationale`, `approved_by` (`CODEOWNERS`), `expires_at` (`<= 90d`) |
| `Directory.Build.props` | Enables `Microsoft.CodeAnalysis.NetAnalyzers`, `<AnalysisModeSecurity>All</AnalysisModeSecurity>`, `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`, and `ErrorLog` SARIF output |
| `pyproject.toml` | Bandit configuration (`targets = ["src/python/jarvis_worker"]`, `exclude_dirs = ["generated", "tests"]`) |
| `.github/workflows/sast-security-gate.yml` | CI workflow executing Roslyn, Bandit, Semgrep, `sast_gate.py`, artifact upload, and conditional `upload-sarif` |

### 3.2 `.NET 11` Roslyn & Custom Semgrep Rules (`security/semgrep/dotnet-win32.yaml`)

#### 3.2.1 Roslyn Security Analyzers (`Directory.Build.props`)
- **Package/SDK:** Built-in `.NET 11.0.101` `Microsoft.CodeAnalysis.NetAnalyzers` (`<EnableNETAnalyzers>true</EnableNETAnalyzers>`, `<AnalysisModeSecurity>All</AnalysisModeSecurity>`, `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`).
- **Rules Enforced:**
  - `CA2100`: SQL/Command injection review.
  - `CA3001–CA3012`: Injection & taint-flow analyzers (SQL, XSS, LDAP, XPath, XML, path traversal, command injection).
  - `CA5350–CA5405`: Weak cryptography, insecure deserialization, hardcoded keys, certificate validation bypass.
- **SARIF Output:** `dotnet build Jarvis.sln -c Release /p:ErrorLog=artifacts/sast/roslyn.sarif,version=2.1` (excluding `Generated/`).

#### 3.2.2 Custom Semgrep Rules (`security/semgrep/dotnet-win32.yaml`)

| Rule ID | CWE | Severity / CVSS | Pattern & Enforcement |
|:---|:---|:---|:---|
| `jarvis-dotnet-unsafe-process-start` | `CWE-78` | `CRITICAL` (`9.3`) | Flags `Process.Start(...)` or `ProcessStartInfo` with `UseShellExecute = true`, `cmd.exe`/`powershell.exe`, or interpolated `Arguments`. Requires `UseShellExecute = false`, `ArgumentList.Add(...)`, and executable allowlist. |
| `jarvis-dotnet-pinvoke-buffer-safety` | `CWE-119`, `CWE-120`, `CWE-787` | `HIGH` (`7.8`) | Flags `[DllImport]` (legacy), `CharSet.Ansi`, raw `IntPtr`/`void*` without `SafeHandle`, or `Marshal.Copy` without length bounds in `src/dotnet/Jarvis.Adapters.Windows/`. Requires `[LibraryImport(..., StringMarshalling = StringMarshalling.Utf16)]` + `SafeHandle`. |
| `jarvis-dotnet-code-injection-deser` | `CWE-94`, `CWE-502` | `CRITICAL` (`9.4`) | Hard-bans `Assembly.Load(byte[])`, `CSharpCodeProvider`, `CSharpScript.EvaluateAsync`, and `BinaryFormatter.Deserialize`. |
| `jarvis-dotnet-ipc-missing-acl` | `CWE-284` | `HIGH` (`8.1`) | Flags `new NamedPipeServerStream(...)` without `NamedPipeServerStreamAcl.Create(..., PipeSecurity)` restricted to `WindowsIdentity.GetCurrent().User`, and `MemoryMappedFile.CreateNew(...)` without `MemoryMappedFileSecurity` ACL. |

### 3.3 `Python 3.13` Bandit & Custom Semgrep Rules (`security/semgrep/python-worker.yaml`)

#### 3.3.1 Bandit (`pyproject.toml`)
- Command: `bandit -r src/python/jarvis_worker -x "*/generated/*" -f sarif -o artifacts/sast/bandit.sarif`
- Covers `B102` (`exec_used`), `B301–B306` (`pickle`/temp), `B404/B602–B607` (`subprocess` shell injection), `B501–B506` (`yaml.load`, TLS verification).

#### 3.3.2 Custom Semgrep Rules (`security/semgrep/python-worker.yaml`)

| Rule ID | CWE | Severity / CVSS | Pattern & Enforcement |
|:---|:---|:---|:---|
| `jarvis-py-unsafe-subprocess` | `CWE-78` | `CRITICAL` (`9.3`) | Flags `subprocess.run(..., shell=True)`, `subprocess.Popen(..., shell=True)`, `os.system(...)`, `os.popen(...)`. |
| `jarvis-py-dynamic-code-exec` | `CWE-94`, `CWE-95` | `CRITICAL` (`9.5`) | Hard-bans `eval(...)`, `exec(...)`, `compile(...)`, and dynamic `__import__(...)` across `src/python/jarvis_worker/`. |
| `jarvis-py-unsafe-deserialization` | `CWE-502` | `CRITICAL` (`9.1`) | Bans `pickle.loads(...)`, `pickle.load(...)`, `yaml.load(...)` (without `Loader=SafeLoader`), and `torch.load(..., weights_only=False)`. |
| `jarvis-py-untrusted-taint-to-sink` | `CWE-78`, `CWE-22` | `CRITICAL` (`9.0`) | Semgrep `mode: taint` rule:<br/>**Sources:** `extract_ocr_text(...)`, `query_ui_tree(...)`, `llm_plan_response(...)`, `ipc_control_request(...)`<br/>**Sanitizers:** `ActionPlan.model_validate_json(...)`, `validate_action_schema(...)`, `canonicalize_allowed_path(...)`<br/>**Sinks:** `subprocess.*(...)`, `open(...)`, `os.remove(...)`, `pathlib.Path.unlink(...)`, `shutil.*(...)` |

### 3.4 `scripts/ci/sast_gate.py` & Suppression Governance

#### 3.4.1 Processing Pipeline in `scripts/ci/sast_gate.py`
1. **Inline Suppression Audit (Fail-Fast):** Scans `src/dotnet/` and `src/python/jarvis_worker/` (excluding `Generated/` and `generated/`) for bare inline suppressions:
   - Python: `# nosec`, `# noqa: S`
   - `.NET`: `#pragma warning disable CA` / `[SuppressMessage("Security", ...)]`
   - Any match not backed by a valid `.sast-suppressions.json` entry triggers an immediate `FAIL`.
2. **SARIF v2.1.0 Ingestion & Path Normalization:** Parses `roslyn.sarif`, `semgrep-dotnet.sarif`, `semgrep-python.sarif`, `bandit.sarif`. Normalizes Windows `\` to `/` and strips workspace prefixes. Drops any result whose normalized path matches `**/Generated/**` or `**/generated/**`.
3. **Deduplication:** Computes `finding_key = sha256(f"{normalized_file_path}:{start_line}:{cwe_id}")`. Collapses identical hits across Bandit/Semgrep/Roslyn into a single record with `tools_reported: list[str]` and highest CVSS v4.0 score.
4. **Suppression Validation (`.sast-suppressions.json`):**
   - Required fields per entry: `finding_key`, `rule_id`, `status_rationale`, `approved_by` (must match a handle in `CODEOWNERS`), `created_at`, `expires_at`.
   - Enforces `(expires_at - created_at) <= 90 days` and `expires_at > now_utc`. Expired or unapproved suppressions fail the gate (`exit 1`).
5. **Severity Gating (`--phase 1 | 2`):**
   - `CRITICAL (CVSS >= 9.0)` (unsuppressed): **Hard `FAIL` (`exit 1`) in all phases.**
   - `HIGH (7.0–8.9)` (unsuppressed): **`WARN` (advisory) in Phase 1 bootstrap; Hard `FAIL` (`exit 1`) in Phase 2+.**
   - `MEDIUM (4.0–6.9)` & `LOW`: `PASS` (recorded in `artifacts/sast/sast_findings.json` for 30-day tracking).
6. **Output:** Writes `artifacts/sast/sast_findings.json` with schema version, timestamp, phase, counts, `gate_status`, and deduplicated findings list.

#### 3.4.2 Error Handling & SARIF Upload Resilience
- **Missing/Corrupt SARIF File:** If an expected scanner `.sarif` file is missing or invalid JSON, `sast_gate.py` logs a structured error, marks `gate_status = "FAIL"`, and exits with code `2` (never silently passes with 0 findings).
- **GitHub Code Scanning Upload:** `.github/workflows/sast-security-gate.yml` always uploads `artifacts/sast/` via `actions/upload-artifact`, and conditionally invokes `github/codeql-action/upload-sarif@<pinned-sha>` with `continue-on-error: true` when `github.event.repository.private == false || vars.GHAS_ENABLED == 'true'`.

### 3.5 Triad Test Strategy (`tests/python/sast/`)

Following the project's Triad testing standard (Positive, Negative, Edge-Case) executed on `windows-latest`:

| Test Category | Test Cases in `tests/python/sast/test_sast_rules.py` | Expected Outcome |
|:---|:---|:---|
| **Positive (Clean Code)** | Valid `[LibraryImport]` + `SafeHandle`, `NamedPipeServerStreamAcl` with current-user SID, `ActionPlan.model_validate_json` + `canonicalize_allowed_path` before `open()`, `ArgumentList` with `UseShellExecute = false`. | `0` findings from custom Semgrep/Bandit/Roslyn rules; `sast_gate.py` exits `0` (`PASS`). |
| **Negative (Vulnerable Fixtures)** | Isolated fixtures in `tests/fixtures/sast/` containing: `UseShellExecute = true`, `Marshal.Copy` raw `IntPtr`, `BinaryFormatter`, `subprocess(..., shell=True)`, `eval(ocr_text)`, `extract_ocr_text()` -> `open()` without sanitizer, bare `# nosec`. | `100%` detection on every fixture; `sast_gate.py` exits `1` (`FAIL`). |
| **Edge-Case (Governance & Dedup)** | (a) Overlapping Bandit + Semgrep hit at same `(file, line, CWE-78)` -> collapses to 1 entry with `tools_reported = ["bandit", "semgrep"]`.<br/>(b) Expired suppression (`expires_at < today`) or `TTL > 90 days` -> `FAIL` (`exit 1`).<br/>(c) Files under `src/dotnet/Jarvis.Adapters.Ipc/Generated/` -> excluded.<br/>(d) Missing/malformed `.sarif` -> `FAIL` (`exit 2`). | Exact deduplication, strict governance rejection, clean `Generated/` exclusion, fail-closed on missing SARIF. |
