# 15 — DevOps Engineer Implementation Plan: Windows Jarvis

**Agent:** `devops-engineer` (`agents/devops-engineer/agent.md`)  
**Skills Cited:**
- `skills/github-actions-ci/SKILL.md` (v2.0.1) — Workflow architecture, concurrency control (`cancel-in-progress`), OS billing math (`2x` Windows multiplier), lockfile-keyed caching, artifact retention, SHA-pinned third-party actions, minimal `GITHUB_TOKEN` permissions, script-injection prevention, release automation (M1–M6)
- `skills/logging-patterns/SKILL.md` (v2.0.1) — Structured JSON logging, standard log fields, `correlation_id` propagation, log level semantics, PII/secret exclusion, log retention/sampling (M1–M6)

**Scope Boundary:** This plan covers CI/CD pipelines, secret scanning, pre-commit hook wiring, local Windows 11 developer bootstrap (`setup.ps1`), structured pipeline/bootstrap observability, and Windows packaging/release automation. It does **not** implement application business logic, UI, or static-analysis rule calibration/linting governance (owned by `static-analysis-engineer`).

---

## 1. CI/CD Architecture & Cost/Performance Baseline (`github-actions-ci` M1, M2, M4, M5)

### 1.1 Runner & Billing Math
- **Target Runner:** `windows-latest` (required for `.NET 11` Windows Desktop/WinRT/UIA build, `xUnit` Windows integration tests, and MSIX/Windows packaging).
- **OS Cost Multiplier (`github-actions-ci` M5):** `windows-latest` incurs a **2× minute multiplier** vs. Linux. To control CI minutes:
  1. **Concurrency Cancellation (`M1`):** Every PR/branch workflow sets `concurrency: group: ${{ github.workflow }}-${{ github.ref }}, cancel-in-progress: true`, eliminating redundant Windows-billed runs on rapid pushes.
  2. **Parallel Job DAG (`M5` Step 2):** `secret-scan` (`ubuntu-latest`, `1×` cost, ~20s) gates parallel `dotnet-build-test` (`windows-latest`) + `python-test` (`windows-latest`) -> `package-smoke` (`windows-latest`, `main`/tags/`workflow_dispatch` only).
  3. **Path Filtering:** Skip heavy Windows build/test jobs on pure `docs/**` or `*.md` changes via `paths-ignore` on `pull_request` (keeping `secret-scan` active).

### 1.2 Caching Strategy (`github-actions-ci` M2, M5 Step 3)
Key caches strictly on **lockfile hashes**:
- **NuGet (`.NET 11`):** Path `${{ env.USERPROFILE }}\.nuget\packages`, Key `${{ runner.os }}-nuget-${{ hashFiles('**/*.csproj', '**/Directory.Packages.props', '**/packages.lock.json') }}`.
- **Python 3.13 (`uv` / `pip`):** `astral-sh/setup-uv` with `enable-cache: true` and `cache-dependency-glob: "**/uv.lock"`, Cache path `${{ env.LOCALAPPDATA }}\uv\cache`.

### 1.3 Security Hardening (`github-actions-ci` §27–29, M6)
- **Minimal `GITHUB_TOKEN` Permissions:** Top-level `permissions: contents: read`; elevate `contents: write` only in the `release` job.
- **SHA Pinning:** Every third-party action (`actions/checkout`, `actions/setup-dotnet`, `actions/setup-python`, `astral-sh/setup-uv`, `actions/cache`, `actions/upload-artifact`, `actions/download-artifact`, `gitleaks/gitleaks-action`, `softprops/action-gh-release`) pinned to exact 40-char commit SHA with trailing version comment.
- **Script Injection Prevention:** Never interpolate `${{ github.event.* }}` directly inside `run:`; bind to `env:` first.
- **Secret Scanning Gate:** `gitleaks` gates every push/PR before build/package stages.

---

## 2. GitHub Actions Workflows (`.github/workflows/`)

### 2.1 Primary CI Workflow: `.github/workflows/ci.yml`
**Triggers:** `push` (`[main, develop]`), `pull_request` (`[main, develop]`), `workflow_dispatch`.
1. **`secret-scan` (`ubuntu-latest`):** `actions/checkout` (`fetch-depth: 0`) + `gitleaks` + SARIF artifact (`retention-days: 14`).
2. **`dotnet-ci` (`windows-latest`, `needs: secret-scan`):** `.NET 11.0.x` + NuGet cache + `dotnet build Jarvis.sln -c Release --no-restore` + `dotnet test` (TRX + Cobertura coverage, `retention-days: 30`).
3. **`python-ci` (`windows-latest`, `needs: secret-scan`):** `Python 3.13` + `uv` cache + `uv sync --frozen --dev` + `pytest` (JUnit XML + coverage XML, `retention-days: 30`).
4. **`ci-summary` (`ubuntu-latest`, `needs: [secret-scan, dotnet-ci, python-ci]`, `if: always()`):** Emit structured JSON pipeline audit record to `$GITHUB_STEP_SUMMARY` and fail if any upstream job != `success`.

### 2.2 Packaging & Release Workflow: `.github/workflows/release.yml`
**Triggers:** `push` (`tags: ['v*.*.*']`), `workflow_dispatch` (`version_tag`, `prerelease`, `dry_run`).
1. **`verify-gate` (`windows-latest`):** Re-run `gitleaks`, `.NET 11` `Release` build + `xUnit`, and `Python 3.13` `pytest`.
2. **`build-bundle` (`windows-latest`, `needs: verify-gate`):**
   - Self-contained `.NET 11` publish (`-c Release -r win-x64 --self-contained true`).
   - Relocatable Python 3.13 runtime + `jarvis_worker` wheelhouse under `dist/staging/worker/`.
   - Portable ZIP (`dist/windows-jarvis-${{ env.VERSION }}-win-x64-portable.zip`) + MSIX package (signed via `WINDOWS_CERT_PFX_BASE64` in `finally`-scrubbed temp file if configured).
   - Generate `dist/SHA256SUMS.txt` and build manifest JSON.
3. **`smoke-test` (`windows-latest`, `needs: build-bundle`):** Extract portable ZIP, verify SHA-256, run `Jarvis.Host.Windows.exe --smoke-check` (verifies Python worker spawns, Named Pipe handshake succeeds, exits `0` within `15s`).
4. **`publish-release` (`ubuntu-latest`, `needs: smoke-test`, `if: ${{ !inputs.dry_run }}`):** Attach portable ZIP, MSIX, and `SHA256SUMS.txt` via `softprops/action-gh-release`.

---

## 3. Pre-Commit Hook Configuration (`.pre-commit-config.yaml`)
- **`gitleaks/gitleaks`:** Blocks commits containing API keys/tokens/credentials (`--staged`).
- **`pre-commit/pre-commit-hooks`:** `check-yaml`, `check-json`, `check-merge-conflict`, `detect-private-key`, `check-added-large-files --maxkb=2048`.
- **`rhysd/actionlint`:** Validates `.github/workflows/*.yml` locally.
- **Static-Analysis Hook Slots:** Reserves local hook entrypoints invoking `ruff`, `mypy`, `dotnet format`, and docstring/BOM gates owned by `static-analysis-engineer`.

---

## 4. Local Dev Bootstrap Script (`scripts/setup.ps1`)
Idempotent Windows 11 developer bootstrap emitting structured JSONL logs (`logs/bootstrap-{ts}.jsonl`):
1. Verify Windows 11 build, `.NET 11` SDK, `Python 3.13`, and `uv` (remediation message unless `-AutoInstall` is passed).
2. Create `.venv` targeting Python 3.13 (`uv venv --python 3.13 .venv`) + `uv sync --frozen --dev`.
3. Run `dotnet restore Jarvis.sln` + `dotnet build Jarvis.sln --no-restore`.
4. Install `pre-commit` hooks (`uv run pre-commit install`).
5. Copy `.env.example` -> `.env` only if absent (`Test-Path` guard).
6. Run fast unit smoke tests (`pytest -q --maxfail=1` and `dotnet test --no-build --filter Category=Unit`).

---

## 5. Pipeline & Bootstrap Observability (`logging-patterns`)
- Single-line JSON logs with `timestamp` (UTC), `level`, `service`, `version`, `environment`, `correlation_id`, `message`, `duration_ms`.
- Zero secrets/PII in stdout/logs; propagate `JARVIS_CORRELATION_ID` across child processes.

---

## 6. Affected Files & Verification Plan
- **Files:** `.github/workflows/ci.yml`, `.github/workflows/release.yml`, `.pre-commit-config.yaml`, `scripts/setup.ps1`, `scripts/package-windows.ps1`, `scripts/smoke-test.ps1`, `.env.example`.
- **Verification:** `actionlint` clean, `pre-commit run --all-files` clean, `setup.ps1` idempotent across 2 consecutive runs, `ci.yml` cache hit on PR, `release.yml` `dry_run: true` smoke test passes.
