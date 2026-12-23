# Agent 15 HLD & LLD: `devops-engineer`

> **Agent:** `devops-engineer` (`agents/devops-engineer/agent.md`)  
> **Skills Applied:** `github-actions-ci` (v2.0.1), `logging-patterns` (v2.0.1)  
> **Target Repo:** `windows-jarvis`  
> **Status:** Design Complete (All 10 Cross-Agent Conflicts & 5 Agent Doubts Locked)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership & Boundaries
`devops-engineer` owns the end-to-end build, CI/CD orchestration, secret-scanning gates, pre-commit hook wiring, local Windows 11 developer bootstrap (`scripts/setup.ps1`), structured pipeline/bootstrap observability, and Windows packaging/release automation (`Portable ZIP` + conditional `MSIX`).

- **In Scope:** `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `.github/workflows/hardware-soak.yml`, `.pre-commit-config.yaml`, `scripts/setup.ps1`, `scripts/package-windows.ps1`, `scripts/smoke-test.ps1`, `scripts/download-models.ps1`, `schemas/models/model-manifest.json`, `.env.example`.
- **Out of Scope:** Application business logic, WPF HUD/UI implementation (`dotnet-desktop-engineer`, `ui-ux-designer`), Python AI/voice pipeline logic (`ai-engineer`), and static-analysis/linting rule calibration (`static-analysis-engineer`, though `devops-engineer` provides the CI & pre-commit hook slots).

### 1.2 Locked Decisions Applied (from `15-devops-engineer-doubts.md` & `00-cross-agent-conflicts.md`)

| ID | Locked Decision | How Agent 15 Enforces It |
|:---|:---|:---|
| **Conflict #1** | Repo & Project Naming: `Jarvis.sln` + `Directory.Packages.props` at root; `.NET 11` projects in `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); `Python 3.13` package in `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); tests in `tests/dotnet/` & `tests/python/`; `Generated/` and `generated/` excluded from doc/lint/clone gates. | All CI build/test/publish commands target `Jarvis.sln`, `src/dotnet/Jarvis.Host.Windows/Jarvis.Host.Windows.csproj`, `src/python/jarvis_worker/`, `tests/dotnet/`, and `tests/python/`. NuGet cache keys hash `**/*.csproj`, `**/Directory.Packages.props`, and `**/packages.lock.json`. |
| **Conflict #2** | IPC Serialization: Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`.proto` in `schemas/ipc/`) as single source of truth; dedicated `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) for MMF frame-readiness. | CI `dotnet-ci` and `python-ci` run `.proto` codegen into `Generated/` and `generated/` prior to build/test, and `smoke-test` validates the live `WindowsJarvis.Control.v1` Protobuf handshake via `--smoke-check`. |
| **Conflict #3** | Canonical Tool Schema: `docs/prompts/system-prompt-v1.md` (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`) with negative multi-monitor `x/y` (`-32768..32767`). | CI `python-ci` validates `docs/prompts/system-prompt-v1.md` schema alignment tests; no separate conflicting prompt schema is packaged. |
| **Conflict #4** | Token Budget: `ContextBundle.system_tokens <= 600` inside `2,000`-token total budget. | Packaged config defaults and `.env.example` align with `2,000`-token context ceiling. |
| **Conflict #5** | UI Framework: **WPF (`net11.0-windows10.0.26100.0`)** with `AllowsTransparency="True"` and Win32 extended styles (`zero` external Windows App SDK Runtime dependency). | Enables self-contained `win-x64` Portable ZIP distribution (`Jarvis.Host.Windows.exe`) without requiring Windows App SDK runtime bootstrapper on target machines. |
| **Conflict #6** | Primary Voice Pipeline: Python (`Silero VAD + faster-whisper` INT8 multilingual `small`/`base` + `Piper TTS`) primary; `.NET` SAPI5 fallback (`hi-IN -> en-IN -> en-US`). | `scripts/download-models.ps1` and `setup.ps1` fetch `faster-whisper`, `Piper TTS`, and `Silero VAD` weights via pinned SHA-256 manifest rather than bundling them into the Portable ZIP/MSIX. |
| **Conflict #7** | Tier Architecture: Tier 0 (`<50ms`) in `.NET 11` (`Jarvis.Application`); Tier 1 (`50–300ms`) strictly Zero-LLM; Tier 2A `openvino-genai` (Intel Arc iGPU) primary + optional Ollama; Tier 2B Cloud API hard-disabled by default; `10%` Shadow SPRT disabled by default; idle-unload Tier 2A after `5 min`. | `.env.example` defaults `JARVIS_CLOUD_FALLBACK_ENABLED=false` and `JARVIS_SHADOW_SPRT_ENABLED=false`. `setup.ps1` provisions OpenVINO INT4 model manifest + optional Ollama check. |
| **Conflict #8** | Resilience & Budget Constants: `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`. | `.env.example` and release default configs pin these exact values; CI `python-ci` / `dotnet-ci` verify them in unit tests. |
| **Conflict #9** | Kill Switch vs HITL Modal & Prompt Injection: DPI-scaled `25 DIP` / `100 ms` mouse kill switch paused while HITL modal is open (`Esc` = Deny inside modal); Aho-Corasick redaction; sensitive windows blocked. | Interactive hook/modal tests are routed exclusively to the **self-hosted Windows 11 hardware lane** (`hardware-soak.yml`), not headless `windows-latest`. |
| **Conflict #10** | DAG Coverage & CI Hardware Split: Agents `12–25` integrated into Phase 1–5 DAG; `windows-latest` runs unit/contract/static/SCA/SAST/docs/replay-first gates (`Stryker.NET`/`mutmut` advisory in Phase 1 if `.NET 11` unsupported); local/self-hosted Windows 11 hardware runs hook/DXGI/WGC/Intel Arc/`4–8h` soak tests. | Explicit two-tier runner topology: `ci.yml` (`ubuntu-latest` + `windows-latest`) vs `hardware-soak.yml` (`self-hosted, windows, x64, intel-arc`). |
| **Doubt #2** | `.NET 11.0.x` + `uv` (`uv.lock`) standardization. | `actions/setup-dotnet` uses `dotnet-version: '11.0.x'` with `dotnet-quality: 'preview'` fallback; `astral-sh/setup-uv` uses `uv.lock`; `setup.ps1` installs `uv` if absent. |
| **Doubt #3** | ML/voice weights downloaded on first-run / `setup.ps1` with pinned SHA-256 manifest + offline-cache flag. | Keeps Portable ZIP & MSIX lightweight (`< 250 MB`), avoids MSIX AppContainer size/filesystem limits, and supports air-gapped `--offline-cache` installs. |
| **Doubt #4** | **Portable ZIP as primary** release artifact; **MSIX** built & signed conditionally when `WINDOWS_CERT_PFX_BASE64` is configured. | Prevents unsigned MSIX failures on Windows 11 while shipping a signed-when-configured MSIX alongside the primary Portable ZIP. |
| **Doubt #5** | `Jarvis.Host.Windows.exe --smoke-check` contract implemented by `02` & `03` (spawns `jarvis_worker`, completes Protobuf Named Pipe handshake, exits `0` within `15s`). | `release.yml` `smoke-test` job executes `--smoke-check` against the extracted Portable ZIP with a hard `15s` timeout. |

---

## 2. High-Level Design (HLD)

### 2.1 CI/CD Pipeline & Release Architecture
To respect GitHub Actions billing (`windows-latest` = **2× minute multiplier** vs `ubuntu-latest` = **1×**), the pipeline uses a **Linux-first gate + parallel Windows fan-out + conditional hardware lane** topology:

1. **Pre-Flight Gate (`ubuntu-latest`, 1× cost):** `secret-scan` (`gitleaks`) runs on every `push` and `pull_request` (even when `docs/**` or `*.md` changes skip heavy Windows builds).
2. **Parallel Build & Test (`windows-latest`, 2× cost):** `dotnet-ci` (`.NET 11` + Protobuf codegen + `xUnit`) and `python-ci` (`Python 3.13` + `uv` + `pytest`) execute in parallel once `secret-scan` passes.
3. **Quality & Governance Gates (`windows-latest` / `ubuntu-latest`):** Invokes hook slots for `static-analysis-engineer` (`16`), `code-duplication-analyst` (`17`), `dependency-vulnerability-analyst` (`18`), `sast-engineer` (`21`), `ast-graph-engineer` (`22`), `architecture-conformance-auditor` (`23`), and `technical-writer-agent` (`24`). Mutation testing (`Stryker.NET` / `mutmut`) runs as `continue-on-error: true` (advisory) in Phase 1 until `.NET 11` support is verified.
4. **Release Pipeline (`release.yml`):** Triggered by `v*.*.*` tags or `workflow_dispatch` (`dry_run` supported). Runs `verify-gate` -> `build-bundle` (self-contained `.NET 11` `win-x64` + relocatable Python 3.13 + `jarvis_worker` wheelhouse + Portable ZIP + conditional signed MSIX + `SHA256SUMS.txt`) -> `smoke-test` (`Jarvis.Host.Windows.exe --smoke-check`) -> `publish-release`.
5. **Hardware & Soak Lane (`hardware-soak.yml`):** Runs on `self-hosted` Windows 11 Intel Arc iGPU hardware (nightly / pre-release) for interactive desktop hooks (`WH_KEYBOARD_LL`/`WH_MOUSE_LL`), DXGI/WGC capture, `openvino-genai` inference, and `4–8h` soak tests.

### 2.2 Pipeline & Bootstrap Flow (Mermaid)

```mermaid
flowchart TD
    Dev["Developer Workstation (Windows 11)"] -->|"scripts/setup.ps1"| LocalEnv[".venv (Py 3.13) + .NET 11 + Models (SHA-256)"]
    Dev -->|"git commit"| PreCommit[".pre-commit-config.yaml (gitleaks, actionlint, lint slots)"]
    PreCommit -->|"git push / PR"| Trigger["GitHub Actions (ci.yml)"]

    subgraph CI ["ci.yml (Concurrency: cancel-in-progress)"]
        Trigger --> SecretScan["secret-scan (ubuntu-latest, 1x, gitleaks)"]
        SecretScan -->|pass| DotnetCI["dotnet-ci (windows-latest, 2x, .proto + Jarvis.sln)"]
        SecretScan -->|pass| PythonCI["python-ci (windows-latest, 2x, uv + pytest)"]
        SecretScan -->|pass| GovGates["static/SCA/SAST/AST/arch gates (advisory Stryker Phase 1)"]
        DotnetCI --> Summary["ci-summary (ubuntu-latest, JSON audit)"]
        PythonCI --> Summary
        GovGates --> Summary
    end

    Tag["Tag v*.*.* / workflow_dispatch"] --> Verify["verify-gate (windows-latest)"]
    Verify --> Bundle["build-bundle (Portable ZIP + conditional signed MSIX + SHA256SUMS)"]
    Bundle --> Smoke["smoke-test (Jarvis.Host.Windows.exe --smoke-check <= 15s)"]
    Smoke -->|dry_run == false| Release["publish-release (ubuntu-latest, GH Release)"]

    Nightly["Nightly / Pre-Release"] --> SelfHosted["hardware-soak.yml (self-hosted Win11 + Intel Arc iGPU)"]
    SelfHosted --> HardwareTests["Hooks + DXGI/WGC + OpenVINO INT4 + 4-8h Soak"]
```

### 2.3 Upstream & Downstream Contracts

| Peer Agent | Direction | Contract |
|:---|:---|:---|
| `01` `solution-architect` | Upstream -> `15` | Owns `schemas/ipc/*.proto` and `Jarvis.sln` layer boundaries (`Generated/` / `generated/`). `15` compiles `.proto` before build/test. |
| `02` `dotnet-desktop-engineer` | Upstream <-> `15` | Implements WPF `net11.0-windows10.0.26100.0` `Jarvis.Host.Windows.exe` and `--smoke-check` CLI flag; `15` packages self-contained `win-x64` output. |
| `03` `ai-engineer` | Upstream <-> `15` | Owns `src/python/jarvis_worker/`, `uv.lock`, Named Pipe handshake handler, and model list; `15` packages relocatable Python + `jarvis_worker` wheelhouse and `model-manifest.json`. |
| `10` `qa-testing-agent` & `19` `performance-testing-engineer` | `15` -> Downstream | `15` provides `ci.yml` (`windows-latest` unit/contract) and `hardware-soak.yml` (`self-hosted` interactive/soak) execution harnesses + TRX/JUnit/Cobertura artifacts. |
| `16`, `17`, `18`, `21`, `22`, `23`, `24` | `15` <-> Downstream | `15` exposes pre-commit hook slots and CI job hooks while respecting `static-analysis-engineer` rule ownership and `Generated/`/`generated/` exclusions. |
| `13` `site-reliability-engineer` & `20` `production-readiness-reviewer` | `15` -> Downstream | Consumes structured JSONL bootstrap/CI logs, `SHA256SUMS.txt`, `build-manifest.json`, and `smoke-test` pass evidence as release sign-off gates. |

### 2.4 NFRs & SLOs
- **PR CI Feedback Time:** `secret-scan` `< 45s`; full `ci.yml` `< 8 min` on cache hit.
- **Cache Hit Ratio:** `>= 90%` on PRs without lockfile (`uv.lock`, `packages.lock.json`, `Directory.Packages.props`, `*.csproj`) changes.
- **Windows Runner Cost Efficiency:** Zero wasted Windows minutes on `docs/**` / `*.md`-only PRs and superseded commits (`cancel-in-progress: true`).
- **Release Smoke-Check SLO:** `Jarvis.Host.Windows.exe --smoke-check` completes Protobuf Named Pipe handshake and exits `0` in `<= 15s`.
- **Bootstrap Idempotency:** `scripts/setup.ps1` produces identical healthy state across 2+ consecutive runs without overwriting existing `.env` or corrupted partial caches.
- **Security Posture:** Zero plaintext secrets in repo/artifacts; 100% SHA-pinned third-party GitHub Actions; `GITHUB_TOKEN` least-privilege.

---

## 3. Low-Level Design (LLD)

### 3.1 Repository File Map (Exact Paths)

| Path | Purpose |
|:---|:---|
| `.github/workflows/ci.yml` | Primary PR/push CI (`secret-scan`, `dotnet-ci`, `python-ci`, `ci-summary`). |
| `.github/workflows/release.yml` | Tag/manual release (`verify-gate`, `build-bundle`, `smoke-test`, `publish-release`). |
| `.github/workflows/hardware-soak.yml` | Self-hosted Windows 11 Intel Arc iGPU workflow (hooks, DXGI/WGC, OpenVINO, 4–8h soak). |
| `.pre-commit-config.yaml` | Local commit gates (`gitleaks`, `pre-commit-hooks`, `actionlint`, static-analysis slots). |
| `scripts/setup.ps1` | Idempotent Windows 11 developer bootstrap with JSONL logging and model download. |
| `scripts/download-models.ps1` | Downloads & SHA-256 verifies ML/voice models (`schemas/models/model-manifest.json`), supports `-OfflineCache`. |
| `scripts/package-windows.ps1` | Builds self-contained `.NET 11` + relocatable Python 3.13 Portable ZIP, conditional signed MSIX, `SHA256SUMS.txt`, and `build-manifest.json`. |
| `scripts/smoke-test.ps1` | Extracts Portable ZIP, verifies `SHA256SUMS.txt`, runs `Jarvis.Host.Windows.exe --smoke-check` with `15s` timeout. |
| `schemas/models/model-manifest.json` | Pinned URLs, versions, and SHA-256 digests for `faster-whisper`, `Piper TTS`, `Silero VAD`, and `OpenVINO INT4` models. |
| `.env.example` | Canonical environment template with locked defaults (`JARVIS_CLOUD_FALLBACK_ENABLED=false`, `B=25000`, `N=10`, etc.). |

### 3.2 GitHub Actions Workflows

#### 3.2.1 `.github/workflows/ci.yml`
- **Triggers:**
  - `push`: `branches: [main, develop]`
  - `pull_request`: `branches: [main, develop]`, `paths-ignore: ['docs/**', '*.md']` (Note: `secret-scan` can be kept active on a separate lightweight workflow or `pull_request` without `paths-ignore` if doc secrets must be scanned; to keep `ci.yml` self-contained and zero-waste, `secret-scan` runs on `push` to all branches and `pull_request`, while `dotnet-ci`/`python-ci` check a `dorny/paths-filter` or `git diff` output when only `docs/**`/`*.md` changed).
  - `workflow_dispatch`
- **Top-Level Security & Concurrency:**
  - `permissions: contents: read`
  - `concurrency: group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true`
- **Jobs:**
  1. `secret-scan` (`runs-on: ubuntu-latest`, `1×`):
     - `actions/checkout@<40-char-sha> # v4` with `fetch-depth: 0`
     - `gitleaks/gitleaks-action@<40-char-sha> # v2` generating `gitleaks.sarif`
     - `actions/upload-artifact@<40-char-sha> # v4` (`retention-days: 14`)
     - Path-change detection step outputting `code_changed=true|false` (ignores `docs/**`, `*.md`).
  2. `dotnet-ci` (`runs-on: windows-latest`, `needs: secret-scan`, `if: needs.secret-scan.outputs.code_changed == 'true'`):
     - `actions/setup-dotnet@<40-char-sha> # v4` with `dotnet-version: '11.0.x'`, `dotnet-quality: 'preview'` (fallback-safe for `.NET 11.0.101`).
     - `actions/cache@<40-char-sha> # v4` for `${{ env.USERPROFILE }}\.nuget\packages` keyed on `${{ runner.os }}-nuget-${{ hashFiles('**/*.csproj', '**/Directory.Packages.props', '**/packages.lock.json') }}`.
     - Protobuf codegen step: compile `schemas/ipc/*.proto` -> `src/dotnet/Jarvis.Adapters.Ipc/Generated/`.
     - `dotnet restore Jarvis.sln` -> `dotnet build Jarvis.sln -c Release --no-restore` -> `dotnet test Jarvis.sln -c Release --no-build --filter "Category!=Hardware&Category!=Soak" --logger "trx;LogFileName=dotnet-results.trx" --collect:"XPlat Code Coverage"`.
     - Advisory Phase 1 mutation step (`continue-on-error: true`): `dotnet tool run dotnet-stryker` if `.NET 11` target is supported.
     - `actions/upload-artifact@<40-char-sha> # v4` (`retention-days: 30`) for TRX + Cobertura XML.
  3. `python-ci` (`runs-on: windows-latest`, `needs: secret-scan`, `if: needs.secret-scan.outputs.code_changed == 'true'`):
     - `actions/setup-python@<40-char-sha> # v5` (`python-version: '3.13'`).
     - `astral-sh/setup-uv@<40-char-sha> # v5` (`enable-cache: true`, `cache-dependency-glob: '**/uv.lock'`).
     - `uv sync --frozen --dev`
     - Protobuf codegen step: compile `schemas/ipc/*.proto` -> `src/python/jarvis_worker/generated/`.
     - `uv run pytest tests/python -m "not hardware and not soak" --junitxml=artifacts/pytest-results.xml --cov=jarvis_worker --cov-report=xml:artifacts/python-coverage.xml`
     - `actions/upload-artifact@<40-char-sha> # v4` (`retention-days: 30`).
  4. `ci-summary` (`runs-on: ubuntu-latest`, `needs: [secret-scan, dotnet-ci, python-ci]`, `if: always()`):
     - Emits single-line JSON audit record to `$GITHUB_STEP_SUMMARY` (`timestamp`, `correlation_id`, `run_id`, `jobs` statuses) and exits non-zero if any required upstream job failed or was cancelled unexpectedly.

#### 3.2.2 `.github/workflows/release.yml`
- **Triggers:** `push: tags: ['v*.*.*']`, `workflow_dispatch` with inputs `version_tag` (`string`), `prerelease` (`boolean`, default `false`), `dry_run` (`boolean`, default `true`).
- **Permissions:** Top-level `contents: read`; `publish-release` overrides `permissions: contents: write`.
- **Script Injection Prevention:** All `${{ inputs.version_tag }}` and `${{ github.ref_name }}` values are bound to `env:` variables (`RELEASE_TAG`, `DRY_RUN`) before PowerShell/Bash execution.
- **Jobs:**
  1. `verify-gate` (`runs-on: windows-latest`): Runs `gitleaks`, `.proto` codegen, `.NET 11` `Release` build + non-hardware `xUnit`, and `Python 3.13` non-hardware `pytest`.
  2. `build-bundle` (`runs-on: windows-latest`, `needs: verify-gate`):
     - Invokes `pwsh -NoProfile -File scripts/package-windows.ps1 -Version $env:RELEASE_VERSION`.
     - **Portable ZIP Staging (`dist/staging/`):**
       - `dotnet publish src/dotnet/Jarvis.Host.Windows/Jarvis.Host.Windows.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=false -o dist/staging/`
       - Relocatable Python 3.13 embeddable/venv + `jarvis_worker` wheelhouse copied to `dist/staging/worker/`.
       - `.env.example` + `schemas/models/model-manifest.json` copied to `dist/staging/`.
       - Compressed to `dist/windows-jarvis-$VERSION-win-x64-portable.zip`.
     - **Conditional MSIX Signing:**
       - Only if `env.WINDOWS_CERT_PFX_BASE64` is non-empty: decodes PFX to `$env:TEMP\jarvis-sign-$PID.pfx`, runs `makeappx.exe` + `signtool.exe sign /fd SHA256`, and **always** deletes the temp PFX inside a PowerShell `try { ... } finally { Remove-Item -Force -ErrorAction SilentlyContinue }`.
       - If `WINDOWS_CERT_PFX_BASE64` is unset, logs `WARN` (`msix_skipped_no_cert`) and ships Portable ZIP as primary artifact.
     - **Checksums & Manifest:** Generates `dist/SHA256SUMS.txt` and `dist/build-manifest.json` (recording `.NET` SDK version, Python version, commit SHA, artifact SHA-256s).
  3. `smoke-test` (`runs-on: windows-latest`, `needs: build-bundle`):
     - Invokes `pwsh -NoProfile -File scripts/smoke-test.ps1 -ZipPath dist/windows-jarvis-$VERSION-win-x64-portable.zip -ChecksumsPath dist/SHA256SUMS.txt`.
     - Verifies SHA-256 match, extracts ZIP to clean temp directory, runs `Jarvis.Host.Windows.exe --smoke-check` with a `15s` watchdog timeout, asserts exit code `0` (verifying `jarvis_worker` spawn + `\\.\pipe\WindowsJarvis.Control.v1` Protobuf handshake).
  4. `publish-release` (`runs-on: ubuntu-latest`, `needs: smoke-test`, `if: ${{ github.event_name == 'push' || !inputs.dry_run }}`, `permissions: contents: write`):
     - Downloads `dist/` artifacts and attaches Portable ZIP, optional signed MSIX, `SHA256SUMS.txt`, and `build-manifest.json` via `softprops/action-gh-release@<40-char-sha> # v2`.

#### 3.2.3 `.github/workflows/hardware-soak.yml`
- **Triggers:** `schedule: [{ cron: '0 2 * * *' }]`, `workflow_dispatch`.
- **Runner:** `runs-on: [self-hosted, windows, x64, intel-arc]`.
- **Scope:** Executes tests tagged `Category=Hardware` / `Category=Soak` (`dotnet test`) and `-m "hardware or soak"` (`pytest`):
  - `WH_KEYBOARD_LL` / `WH_MOUSE_LL` kill-switch & HITL modal suspension (`Conflict #9`).
  - DXGI Desktop Duplication / WGC frame capture + `Local\WindowsJarvis.FrameEvent.v1` MMF latency.
  - `openvino-genai` Intel Arc iGPU INT4 inference + `5 min` idle-unload verification (`Conflict #7`).
  - `4–8h` stability soak run with memory/handle leak thresholds.

### 3.3 Pre-Commit Configuration (`.pre-commit-config.yaml`)
- `exclude: '(^|/)(Generated|generated)/'` (enforces `Conflict #1` exclusion of generated Protobuf code).
- **Hooks:**
  1. `gitleaks/gitleaks` (`rev: v8.x`, `args: ["protect", "--staged", "--redact", "--verbose"]`).
  2. `pre-commit/pre-commit-hooks`: `check-yaml`, `check-json`, `check-merge-conflict`, `detect-private-key`, `check-added-large-files --maxkb=2048`.
  3. `rhysd/actionlint`: validates `.github/workflows/*.yml`.
  4. **Static-Analysis Hook Slots (owned by `static-analysis-engineer`):**
     - `ruff-check` & `ruff-format` (`src/python/`, `tests/python/`).
     - `mypy` (`src/python/jarvis_worker/`).
     - `dotnet-format` (`dotnet format Jarvis.sln --verify-no-changes`).
     - `utf8-no-bom-check` & `docstring-gate` (local PowerShell/Python hook slot).

### 3.4 Developer Bootstrap (`scripts/setup.ps1`)
- **Parameters:** `[switch]$AutoInstall`, `[switch]$SkipModels`, `[string]$OfflineCacheDir = ""`, `[switch]$SkipSmokeTests`.
- **Execution Steps (Idempotent):**
  1. Initialize `JARVIS_CORRELATION_ID` (UUIDv4) and JSONL log file `logs/bootstrap-<yyyyMMddTHHmmssZ>.jsonl`.
  2. **Toolchain Verification:** Check Windows 11 build (`>= 22000`), `.NET 11` SDK (`dotnet --list-sdks`), `Python 3.13`, and `uv`. If missing and `-AutoInstall` is set, install `uv` via official installer / `winget`; otherwise log structured `ERROR` with exact remediation command and exit `1`.
  3. **Python Environment:** Run `uv venv --python 3.13 .venv` (if `.venv` absent) and `uv sync --frozen --dev`.
  4. **Protobuf Codegen & .NET Build:** Generate `.proto` stubs into `Generated/` & `generated/`, then run `dotnet restore Jarvis.sln` and `dotnet build Jarvis.sln --no-restore`.
  5. **Pre-Commit Wiring:** Run `uv run pre-commit install`.
  6. **Environment File Guard:** Copy `.env.example` -> `.env` **only** if `!(Test-Path .env)`.
  7. **Model Weights (`scripts/download-models.ps1`):** Unless `-SkipModels`, read `schemas/models/model-manifest.json`, verify existing files by SHA-256, and download missing `faster-whisper`, `Piper TTS`, `Silero VAD`, and `OpenVINO INT4` weights (or copy from `-OfflineCacheDir` when offline).
  8. **Fast Unit Smoke Tests:** Unless `-SkipSmokeTests`, run `uv run pytest tests/python -m "not hardware and not soak" -q --maxfail=1` and `dotnet test Jarvis.sln --no-build --filter "Category=Unit"`.

### 3.5 Error Handling & OTel/CI Observability (`logging-patterns`)
- **Structured JSONL Schema:** Every PowerShell script (`setup.ps1`, `package-windows.ps1`, `smoke-test.ps1`, `download-models.ps1`) and `ci-summary` emits single-line UTF-8 (no BOM) JSON objects:
  ```json
  {
    "timestamp": "2026-12-23T12:30:00.123Z",
    "level": "INFO",
    "service": "jarvis-devops",
    "version": "1.0.0",
    "environment": "local-dev",
    "correlation_id": "a1b2c3d4-...",
    "step": "dotnet-build",
    "message": "Jarvis.sln built successfully",
    "duration_ms": 4120
  }
  ```
- **Correlation Propagation:** `JARVIS_CORRELATION_ID` is exported to child processes (`dotnet`, `uv`, `Jarvis.Host.Windows.exe --smoke-check`) so CI/bootstrap logs correlate directly with host/worker OTel spans.
- **Secret & PII Redaction:** `WINDOWS_CERT_PFX_BASE64`, `GITHUB_TOKEN`, `.env` values, and user paths containing usernames are masked (`[REDACTED]`) before writing to JSONL logs or `$GITHUB_STEP_SUMMARY`.
- **Failure Handling:** Non-zero child exit codes immediately emit an `ERROR` JSONL record with `exit_code` and `step`, perform `finally` cleanup of temporary signing/staging artifacts, and exit with the failing code.

### 3.6 Triad Verification Plan

| Category | Test / Check | Expected Outcome |
|:---|:---|:---|
| **Positive** | Run `actionlint` on `.github/workflows/*.yml`; run `pre-commit run --all-files`; run `scripts/setup.ps1` twice consecutively; trigger `release.yml` with `dry_run: true`. | Zero workflow lint errors; `setup.ps1` exits `0` on both runs without overwriting `.env`; `smoke-test` passes `--smoke-check` within `15s` and verifies `SHA256SUMS.txt`. |
| **Negative** | Commit a dummy secret (`AWS_ACCESS_KEY_ID`) to test branch; run `smoke-test.ps1` against a tampered ZIP (1-byte flip); run `setup.ps1` without `uv` and without `-AutoInstall`. | `gitleaks` blocks commit/CI before `dotnet-ci`/`python-ci`; `smoke-test.ps1` fails on SHA-256 mismatch before executing `Jarvis.Host.Windows.exe`; `setup.ps1` logs remediation and exits `1`. |
| **Edge-Case** | Run `release.yml` with `WINDOWS_CERT_PFX_BASE64` unset; push a `docs/**`-only PR; run `setup.ps1 -OfflineCacheDir <path>` with no network; terminate `package-windows.ps1` mid-signing. | MSIX skipped cleanly with `WARN` while Portable ZIP ships; `docs/**` PR skips `windows-latest` build/test jobs; offline cache passes SHA-256 verification; `finally` block scrubs temp `.pfx`. |
