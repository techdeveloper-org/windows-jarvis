# Agent 15 Doubts: `devops-engineer`

> **Plan File:** [`15-devops-engineer-plan.md`](../agents/15-devops-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** What are the exact repository directory structure, `.NET` solution/project names, and Python package names (`Jarvis.sln`, `Jarvis.Host.Windows.exe`, `jarvis_worker`, `Directory.Packages.props`)?
   - *Context / Why it matters:* `15-devops-engineer-plan.md` §1.2, §2, and §4 hardcodes `Jarvis.sln`, `Jarvis.Host.Windows.exe`, `jarvis_worker`, and `Directory.Packages.props`, none of which exist yet in the repo. Locking these names with `solution-architect`, `dotnet-desktop-engineer`, and `ai-engineer` is required before authoring `.github/workflows/ci.yml`, `release.yml`, and `scripts/setup.ps1`.
   - **Resolution:** **Resolved.** Lock `Jarvis.sln` + `Directory.Packages.props` at root, `.NET 11` projects in `src/dotnet/` (`Jarvis.Host.Windows.exe`), and Python package `jarvis_worker` in `src/python/jarvis_worker/`.

2. **Question:** Is `.NET 11.0.x` GA/available on GitHub-hosted `windows-latest` runners via `actions/setup-dotnet`, and has `ai-engineer` standardized on `uv` (`uv.lock`) for Python `3.13`?
   - *Context / Why it matters:* `03-orchestrated-master-plan.md` specifies `.NET 11.0.101` and `Python 3.13.17`, and `15-devops-engineer-plan.md` §1.2–2.1 relies on `setup-dotnet` (`11.0.x`) and `astral-sh/setup-uv` with `uv.lock`. If `.NET 11` requires `dotnet-quality: preview` or `global.json`, or if Python uses `pip`/`requirements.txt` instead of `uv.lock`, CI builds and lockfile caching will fail immediately.
   - **Resolution:** **Resolved.** `actions/setup-dotnet@v4` supports `dotnet-version: '11.0.x'` (add `dotnet-quality: 'preview'` fallback if needed). Standardize on **`uv` (`uv.lock`)** for Python `3.13` (`setup.ps1` installs `uv` since it is not pre-installed on host).

3. **Question:** Will ML/voice models (`faster-whisper`, Piper TTS, Silero VAD, OpenVINO/Ollama) be bundled inside the Portable ZIP / MSIX installer or downloaded on first run?
   - *Context / Why it matters:* `15-devops-engineer-plan.md` §2.2 packages a relocatable Python 3.13 runtime + `jarvis_worker` wheelhouse into a Portable ZIP and MSIX, while `03-orchestrated-master-plan.md` §3 depends on `faster-whisper`, Piper, Silero VAD, and OpenVINO/ONNX. Bundling weights into MSIX/ZIP can push artifact sizes to hundreds of MBs or >1 GB (and hit MSIX AppContainer filesystem constraints), whereas first-run download requires a manifest, SHA-256 verification, and offline-mode handling.
   - **Resolution:** **Resolved.** Download ML/voice weights (`faster-whisper`, Piper, Silero VAD, OpenVINO INT4) on **first-run / `setup.ps1`** with a pinned **SHA-256 manifest** (and offline-cache flag) so Portable ZIP/MSIX stays lightweight.

4. **Question:** What is the code-signing strategy for MSIX releases (`WINDOWS_CERT_PFX_BASE64`)?
   - *Context / Why it matters:* `15-devops-engineer-plan.md` §2.2 signs the MSIX *"if configured"*, but Windows 11 refuses to install an unsigned MSIX package. Before implementing `release.yml`, we need to know whether an OSS signing certificate (e.g., SignPath / Azure Trusted Signing / self-supplied PFX) will be configured, or if public releases should ship only the Portable ZIP until a cert is available.
   - **Resolution:** **Resolved.** Ship **Portable ZIP as primary** release artifact; build & sign **MSIX** conditionally when `WINDOWS_CERT_PFX_BASE64` is configured.

5. **Question:** Will `dotnet-desktop-engineer` and `ai-engineer` implement the `--smoke-check` CLI flag contract required by `release.yml`?
   - *Context / Why it matters:* `15-devops-engineer-plan.md` §2.2 (`smoke-test` job) invokes `Jarvis.Host.Windows.exe --smoke-check` and requires it to spawn the Python worker, complete the Named Pipe handshake, and exit `0` within `15s`. Meanwhile, `03-orchestrated-master-plan.md` §10 only mentions `--dry-run`. Without explicit agreement from both runtime agents, every release pipeline will fail at `smoke-test`.
   - **Resolution:** **Resolved.** Yes—`02` (`dotnet-desktop-engineer`) and `03` (`ai-engineer`) will implement `Jarvis.Host.Windows.exe --smoke-check` (spawn `jarvis_worker`, complete Protobuf Named Pipe handshake, exit `0` within `15s`).
