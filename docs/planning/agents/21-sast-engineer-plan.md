# 21 — SAST Engineer Implementation Plan: Windows Jarvis

**Agent:** `sast-engineer` (`agents/sast-engineer/agent.md`)  
**Skills Cited:**
- `skills/application-security-core/SKILL.md` — OWASP Top 10 (2021), CWE taxonomy mapping, taint analysis (sources, sinks, sanitizers), injection & secure coding patterns, M1–M3 scanner performance & false-positive math.
- `skills/devsecops-core/SKILL.md` — SAST tool integration (Semgrep CI, Roslyn/CodeQL/Bandit), custom YAML rule authoring, incremental PR vs. nightly full scanning, baseline suppression, SARIF standardized reporting, and CI security gates.

**Scope Boundary:** This plan owns **first-party static application security testing (SAST)** across `.NET 11` (`Jarvis.*`) and `Python 3.13` (`jarvis_worker/`), custom security rules for Windows desktop agent risks (`Process.Start`, `subprocess`, `eval`, Win32 P/Invoke buffer safety), SARIF upload to GitHub Code Scanning, `sast_findings.json` generation, CVSS v4.0 severity gating, triage SLAs, and false-positive suppression governance.

---

## 1. Multi-Language SAST Toolchain (`.NET 11` + `Python 3.13`)

| Runtime | Primary Engine | Secondary / Semantic Engine | Rulesets & Profiles |
|:---|:---|:---|:---|
| **`.NET 11` (`src/dotnet/Jarvis.*`)** | **Roslyn Security Analyzers** (`CA2100`, `CA3001–CA3012`, `CA5350–CA5405`) | **Semgrep** (`p/csharp`, `p/owasp-top-ten`, `.semgrep/dotnet-win32.yml`) | Compiler taint & inter-procedural flow + custom Win32/P/Invoke rules |
| **`Python 3.13` (`src/python/jarvis_worker/`)** | **Bandit** (`bandit -r src/python/jarvis_worker -f sarif`) | **Semgrep** (`p/python`, `p/owasp-top-ten`, `.semgrep/python-worker.yml`) | AST security checks + Semgrep OCR/LLM taint tracking |

- **Deduplication:** Canonical key `sha256(normalized_file_path + ":" + start_line + ":" + cwe_id)` collapses overlapping findings into a single entry with `tools_reported`. Dependency findings route to `dependency-vulnerability-analyst` (Agent 18).

---

## 2. Custom SAST Rules for Windows Jarvis Attack Surface

### 2.1 `.NET 11` (`.semgrep/dotnet-win32.yml`)
1. **Unsafe `Process.Start` (`CWE-78`):** Flag `UseShellExecute = true`, `cmd.exe`/`powershell.exe`, or string-interpolated `Arguments`; require `UseShellExecute = false` + `ArgumentList` + allowlist.
2. **Win32 P/Invoke Buffer Safety (`CWE-119/120/787`):** Flag raw `IntPtr`/`void*` without bounds checks, unchecked `Marshal.Copy`, or `CharSet.Ansi` on Windows 11 Unicode APIs; require `[LibraryImport]` + `SafeHandle`.
3. **Code Injection (`CWE-94/502`):** Ban `Assembly.Load(byte[])`, `CSharpCodeProvider`, `Roslyn.Scripting`, `BinaryFormatter`.
4. **Named Pipe / MMF ACLs (`CWE-284`):** Flag `NamedPipeServerStream` without `PipeSecurity` (current user SID) or `MemoryMappedFile` without ACL.

### 2.2 `Python 3.13` (`.semgrep/python-worker.yml` + `pyproject.toml`)
1. **Unsafe `subprocess` (`CWE-78`):** Flag `shell=True`, `os.system`, `os.popen`.
2. **Dynamic Code Execution (`CWE-94/95`):** Hard-ban `eval()`, `exec()`, `compile()`, dynamic `__import__()`.
3. **Unsafe Deserialization (`CWE-502`):** Ban `pickle.loads`, `yaml.load` (require `yaml.safe_load`), `torch.load(..., weights_only=False)`.
4. **Taint-Flow Rule (`CWE-78/22`):** Sources (`extract_ocr_text`, `query_ui_tree`, `llm_plan_response`) -> Sinks (`subprocess.*`, `open()`, `os.remove`) unless passing `validate_action_schema` / `canonicalize_allowed_path`.

---

## 3. SARIF Output, Merge Gates & Suppression Governance

- **SARIF v2.1.0:** Generate `roslyn.sarif`, `semgrep.sarif`, `bandit.sarif` -> upload via `github/codeql-action/upload-sarif` (SHA-pinned) -> aggregate into `artifacts/sast/sast_findings.json`.
- **Merge Gates & SLAs:**
  - `CRITICAL (>= 9.0)`: Hard `REJECTED` (Triage `<= 4h`, Fix `<= 24h`)
  - `HIGH (7.0–8.9)`: `FAIL` unless `remediated` / `accepted_risk` with named owner (Triage `<= 24h`, Fix `<= 7d`)
  - `MEDIUM (4.0–6.9)`: `PASS` with tracking ticket (Fix `<= 30d`)
- **Suppressions:** Bare `# nosec` / `# pragma warning disable` blocked; requires `.sast-suppressions.json` entry with `status_rationale`, `approved_by`, and `expires_at <= 90 days`.

---

## 4. Affected Files & Verification Plan
- **Files:** `.semgrep/dotnet-win32.yml`, `.semgrep/python-worker.yml`, `.sast-suppressions.json`, `scripts/sast/aggregate_sast.py`, `.github/workflows/sast-security-gate.yml`.
- **Verification:** Negative fixtures (`UseShellExecute=true`, `eval(ocr_text)`, `subprocess(..., shell=True)`) trigger 100% detection; duplicate Bandit+Semgrep hits collapse cleanly; expired suppressions fail `aggregate_sast.py`.
