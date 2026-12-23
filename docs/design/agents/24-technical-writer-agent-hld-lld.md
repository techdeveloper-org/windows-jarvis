# Agent 24 HLD & LLD: `technical-writer-agent`

> **Agent:** `24-technical-writer-agent`  
> **Status:** Locked Design Specification (Phase 0 -> Phase 1-5 Ready)  
> **Sources:** [`24-technical-writer-agent-plan.md`](../../planning/agents/24-technical-writer-agent-plan.md), [`24-technical-writer-agent-doubts.md`](../../planning/doubts/24-technical-writer-agent-doubts.md), [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md), `C:\Users\techd\.claude\rules\11-documentation-files.md`, `C:\Users\techd\.claude\rules\12-docstrings-only.md`

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Domain Ownership & Boundaries
Agent 24 (`technical-writer-agent`) owns the **Diataxis Docs-as-Code Architecture**, **Root Documentation Governance**, **Automated Documentation CI Gates**, and **Release-Notes / Changelog Engineering** for Windows Jarvis:

- **Information Architecture (Diataxis Two-Axis Model):** Every user- and contributor-facing document occupies exactly one cell of `(Need in {Acquisition, Application}) x (Cognition in {Action, Cognition})`:
  - `docs/quickstart.md` -> **Tutorial** (first-time Windows 11 users; Carroll minimalism + Cowan chunk limit `<= 4`).
  - `docs/contributing.md` & `docs/troubleshooting.md` -> **How-to Guide** (`.NET 11` & `Python 3.13` contributors; operators resolving runtime errors).
  - `docs/reference/tool-schema.md` & `docs/reference/ipc-protocol.md` -> **Reference** (single-source-of-truth generated/verified specs).
  - `docs/explanation/3-tier-architecture.md` & `README.md` -> **Explanation / Orientation** (evaluators, architects, reviewers).
  - `CHANGELOG.md` -> **Release Record (Reference)** (Keep a Changelog 1.1.0 + SemVer 2.0.0).
- **Root Documentation Governance (`11-documentation-files.md`):** Only the five canonical documentation files are permitted at repository root in Git: `SRS.md`, `README.md`, `CLAUDE.md`, `VERSION` (or `version.txt`), and `CHANGELOG.md`.
  - **Prohibited at Root:** `CONTRIBUTING.md`, `API.md`, `ARCHITECTURE.md`, `DESIGN.md`, `NOTES.md`, `TODO.md`, `ROADMAP.md`, `DECISIONS.md`, `INSTALL.md`, `USAGE.md`.
  - **Locked Placement:** `CONTRIBUTING.md` moves to **`docs/contributing.md`**; `README.md` and `CHANGELOG.md` remain at repository root.
- **CI Gates (`lychee` & `markdownlint`):** Automated linting, offline anchor/relative-link verification, root-governance checks, open-planning index sync, and schema-drift detection executed via `scripts/ci/docs_gate.py` and `.github/workflows/docs-ci.yml` on `windows-latest`.

### 1.2 Locked Cross-Agent & Doubt Resolutions Applied
All 10 resolutions from [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md) and all 5 resolutions from [`24-technical-writer-agent-doubts.md`](../../planning/doubts/24-technical-writer-agent-doubts.md) are enforced:

| ID | Locked Decision | Impact on Agent 24 Deliverables |
|---|---|---|
| **C1** | `Jarvis.sln` at root; `.NET 11` under `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); `Python 3.13` under `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); tests under `tests/dotnet/` & `tests/python/`; `Generated/` & `generated/` excluded from doc/lint/clone gates. | `docs/contributing.md`, `.markdownlint.jsonc`, `.lychee.toml`, and `scripts/ci/docs_gate.py` reference exact locked paths and exclude `**/Generated/**` and `**/generated/**`. |
| **C2** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`.proto` in `schemas/ipc/`) as single source of truth; `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) for MMF frame-readiness. | `docs/reference/ipc-protocol.md` is generated from `schemas/ipc/*.proto` (deferred until Phase 1/2 lands `.proto` files). |
| **C3** | Canonical 5-tool + `done` schema in [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md): `open_app`, `click_element(target_id, button, x: -32768..32767, y: -32768..32767)`, `type_text(text, target_id, clear_first, submit_enter)`, `hotkey(keys)` (1..4 from 23 keys), `wait_for_change(region, timeout_ms, min_delta)`, `done(summary, success)`, outer `{"tool","args","confidence","reason"}`. | `docs/reference/tool-schema.md` is derived directly from `docs/prompts/system-prompt-v1.md` and verified with `git diff --exit-code`. |
| **C4** | `ContextBundle.system_tokens <= 600` inside `2,000`-token budget. | `docs/explanation/3-tier-architecture.md` documents the `600 / 2,000` token ceiling. |
| **C5** | WPF (`net11.0-windows10.0.26100.0`) with `AllowsTransparency="True"` + `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE` (zero Windows App SDK Runtime dependency). | `docs/quickstart.md` & `docs/contributing.md` document Portable ZIP + `.NET 11` WPF prerequisites. |
| **C6** | Python (`Silero VAD + faster-whisper` INT8 multilingual `small`/`base` + `Piper TTS`) primary voice pipeline with Hinglish (`hi-Latn`/`hi-IN`/`en-IN`) support; `.NET` SAPI5 fallback (`hi-IN` -> `en-IN` -> `en-US`). | `docs/quickstart.md` & `docs/troubleshooting.md` cover Hinglish voice setup and SAPI5 fallback behavior. |
| **C7** | Tier 0 (`< 50 ms`) in `.NET 11` (`Jarvis.Application`); Tier 1 (`50-300 ms`) strictly Zero-LLM (UIA + WinRT OCR + OpenCV); Tier 2A `openvino-genai` (Intel Arc iGPU) primary + optional Ollama; Tier 2B Cloud API hard-disabled by default; `10%` Shadow SPRT disabled by default; idle-unload Tier 2A after `5 min`. | `docs/explanation/3-tier-architecture.md` & `docs/quickstart.md` reflect Zero-LLM Tier 1 and local-first privacy defaults. |
| **C8** | `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`. | `docs/explanation/3-tier-architecture.md` & `docs/troubleshooting.md` cite exact resilience constants. |
| **C9** | Mouse kill switch (`LLMHF_INJECTED` + DPI-scaled `25 DIP` / `100 ms`), suspended/scoped during HITL Modal (`Esc` = Deny inside modal); Aho-Corasick redacts `[REDACTED_UNTRUSTED_INJECTION]` + logs; sensitive windows block all perception + input. | `docs/quickstart.md` ("Safe Mode" & Kill Switch section) & `docs/troubleshooting.md` document exact `Esc` / mouse-delta behavior. |
| **C10** | Agents `12-25` integrated into `11`'s Phase 1-5 DAG; `windows-latest` runs docs/unit/contract/static/SCA/SAST/replay gates; local Windows 11 hardware runs hook/DXGI/WGC/Intel Arc/soak tests. | `docs/contributing.md` documents local parity vs `windows-latest` CI vs hardware-in-the-loop test tiers. |
| **D1** | Exempt `docs/planning/**` and `docs/prompts/**` from YAML front-matter and `FKGL`/`Gunning Fog` readability gates (apply `markdownlint` + `lychee` link checks only). | Implemented in `scripts/ci/docs_gate.py` path-exclusion rules. |
| **D2** | Map `.github/CODEOWNERS` directly to repo maintainer handle(s) (no uncreated `@techdeveloper-org/docs-reviewers` team). | `docs/contributing.md` & `.github/CODEOWNERS` use maintainer handles directly. |
| **D3** | Derive `docs/reference/tool-schema.md` from `docs/prompts/system-prompt-v1.md` now; defer `docs/reference/ipc-protocol.md` until `schemas/ipc/*.proto` lands in Phase 1/2. | Phase-gated generator in `scripts/ci/docs_gate.py`. |
| **D4** | Keep 25-agent plan index in root `README.md` (with `docs/planning/doubts/` linked alongside); keep `FKGL`/`Fog`/`last_reviewed` checks **warning-only** on PRs. | `docs_gate.py` exits `0` on readability/staleness warnings (emits GitHub Actions `::warning::` annotations). |
| **D5** | `git tag` is currently empty (`0.1.0` will be first tag); Agent 15 (`devops-engineer`) owns Conventional Commits PR title CI check; Agent 24 owns `docs/contributing.md` and `CHANGELOG.md` generation. | `CHANGELOG.md` generator handles empty-tag baseline (`HEAD` / initial commit -> `0.1.0`). |

---

## 2. High-Level Design (HLD)

### 2.1 Docs-as-Code Pipeline Architecture
The documentation lifecycle treats Markdown, schema-derived references, and release notes as first-class build artifacts verified on every PR (`windows-latest`) and nightly external link sweep:

```mermaid
flowchart LR
    subgraph Sources["Canonical Sources of Truth"]
        SP["docs/prompts/system-prompt-v1.md"]
        PROTO["schemas/ipc/*.proto (Phase 1/2)"]
        PLANS["docs/planning/agents/*.md & doubts/*.md"]
        GIT["Git History (Conventional Commits)"]
    end

    subgraph Generators["Agent 24 Generators (scripts/ci/docs_gate.py)"]
        G1["tool-schema.md Generator"]
        G2["ipc-protocol.md Generator (Phase 1/2)"]
        G3["CHANGELOG.md Release Builder"]
    end

    subgraph Artifacts["Managed Documentation"]
        ROOT["Root: README.md, CHANGELOG.md"]
        DOCS["docs/: quickstart.md, contributing.md,\ntroubleshooting.md, explanation/, reference/"]
    end

    subgraph Gates["CI & Local Parity Gates (windows-latest)"]
        M["markdownlint-cli2\n(.markdownlint.jsonc)"]
        L1["lychee --offline\n(.lychee.toml - PR Blocking)"]
        L2["lychee external\n(Nightly Cron)"]
        PY["docs_gate.py:\n- Root Governance (11-doc-files)\n- Planning Index Sync\n- Schema Drift (git diff)\n- Readability & Staleness (Warning-Only)"]
    end

    SP --> G1 --> DOCS
    PROTO --> G2 --> DOCS
    GIT --> G3 --> ROOT
    PLANS --> PY
    ROOT --> M & L1 & L2 & PY
    DOCS --> M & L1 & L2 & PY
```

### 2.2 Upstream & Downstream Agent Contracts
| Peer Agent | Direction | Contract / Artifact Exchanged |
|---|---|---|
| **Agent 01** (`solution-architect`) | Upstream | Provides `schemas/ipc/*.proto` (Named Pipe `WindowsJarvis.Control.v1`, `FrameEvent.v1`) used to generate `docs/reference/ipc-protocol.md` in Phase 1/2. |
| **Agent 06** (`prompt-generation-expert`) | Upstream | Owns `docs/prompts/system-prompt-v1.md`; Agent 24 parses its canonical 5-tool + `done` block into `docs/reference/tool-schema.md`. |
| **Agent 11** (`orchestrator-agent`) | Bidirectional | Integrates Agent 24 into Phase 1-5 DAG; Agent 24 keeps `README.md` Open Planning Index 100% synced with `docs/planning/agents/*.md`. |
| **Agent 15** (`devops-engineer`) | Peer / Downstream | Owns `.github/workflows/` CI runners and Conventional Commits PR-title check; consumes `scripts/ci/docs_gate.py`, `.markdownlint.jsonc`, `.lychee.toml` in `docs-ci.yml`. |
| **Agent 22 / 23** (`ast-graph-engineer`, `architecture-conformance-auditor`) | Peer | Enforces `11-documentation-files.md` root governance and verifies `Generated/` / `generated/` exclusions match across lint/doc/AST gates. |
| **Agent 25** (`i18n-l10n-engineer`) | Upstream | Supplies Hinglish (`hi-Latn`/`hi-IN`/`en-IN`) command examples and SAPI5 fallback matrix documented in `docs/quickstart.md` & `docs/troubleshooting.md`. |

### 2.3 Non-Functional Requirements (NFRs) & SLOs
- **PR Gate Latency SLO:** `markdownlint-cli2` + `lychee --offline` + `docs_gate.py` must complete in **`<= 45 s`** on `windows-latest`.
- **Zero False-Positive Breakage:** `docs/planning/**`, `docs/prompts/**`, `Generated/`, and `generated/` are strictly exempted from YAML front-matter and `FKGL`/`Gunning Fog` checks; readability & `last_reviewed` staleness checks emit **non-blocking warnings** on PRs.
- **Cognitive Load & Readability Targets:**
  - `docs/quickstart.md`: Tutorial mode, `FKGL 7.0-9.0` / `Fog 8.0-10.0`, Cowan `chunks_per_step <= 4`, time-to-first-working-command `< 5 min`.
  - `docs/contributing.md`: How-to mode, `FKGL 8.5-10.5` / `Fog 9.5-11.5`.
  - `docs/reference/*`: Reference mode, `FKGL 10.0-12.5` / `Fog 11.0-13.5`, `0` schema drift (`git diff --exit-code`).
- **Release Quality Gate:** `CHANGELOG.md` entries must satisfy Keep a Changelog 1.1.0 + SemVer 2.0.0 (`0.y.z` pre-1.0.0) and score `>= 10 / 12` on the release-note checklist.
- **Encoding:** All generated and authored Markdown, JSONC, TOML, and Python files must be strict **UTF-8 without BOM** with LF (`\n`) line endings.

---

## 3. Low-Level Design (LLD)

### 3.1 Exact File Layout & Ownership
| File Path | Diataxis / Config Role | Status |
|---|---|---|
| `README.md` | Orientation / Explanation + 25-agent Open Planning Index (`docs/planning/agents/*.md` & `doubts/*.md`) | Root (Permitted) |
| `CHANGELOG.md` | Release Record (Keep a Changelog 1.1.0, SemVer `0.y.z`) | Root (Permitted) |
| `docs/contributing.md` | How-to Guide (moved from root per `11-documentation-files.md`) | `docs/` |
| `docs/quickstart.md` | Tutorial (First-time Windows 11 setup, Safe Mode, `"Open Notepad"` in `< 5 min`) | `docs/` |
| `docs/troubleshooting.md` | How-to Guide (Symptom-first recovery: Kill Switch `Esc`, SAPI5 fallback, OpenVINO iGPU, Named Pipe) | `docs/` |
| `docs/explanation/3-tier-architecture.md` | Explanation (Tier 0 `.NET 11` / Tier 1 Zero-LLM / Tier 2A `openvino-genai` / `600`-token prompt) | `docs/explanation/` |
| `docs/reference/tool-schema.md` | Reference (Auto-derived from `docs/prompts/system-prompt-v1.md`) | `docs/reference/` |
| `docs/reference/ipc-protocol.md` | Reference (Auto-derived from `schemas/ipc/*.proto` in Phase 1/2) | `docs/reference/` (Deferred) |
| `.markdownlint.jsonc` | `markdownlint-cli2` rule config (root + `docs/`, excludes `Generated/` & `generated/`) | Repo Root |
| `.lychee.toml` | `lychee` offline/online link-checker config (excludes `Generated/`, `generated/`, `.git/`) | Repo Root |
| `scripts/ci/docs_gate.py` | Unified Python 3.13 CLI for root governance, planning index, schema sync, readability, & changelog | `scripts/ci/` |
| `.github/CODEOWNERS` | Maps `README.md`, `CHANGELOG.md`, `docs/**` directly to repo maintainer handle(s) | `.github/` |

### 3.2 Configuration Specifications

#### `.markdownlint.jsonc`
```jsonc
{
  "default": true,
  "MD013": false,
  "MD024": { "siblings_only": true },
  "MD033": { "allowed_elements": ["details", "summary", "br", "kbd"] },
  "MD041": false,
  "ignores": [
    "**/Generated/**",
    "**/generated/**",
    "node_modules/**",
    ".venv/**"
  ]
}
```

#### `.lychee.toml`
```toml
verbose = "warn"
no_progress = true
exclude_path = [
  "Generated",
  "generated",
  "node_modules",
  ".venv"
]
exclude = [
  "^mailto:",
  "^http://localhost",
  "^http://127\\.0\\.0\\.1",
  "^\\\\\\\\\\.\\\\pipe\\\\"
]
max_cache_age = "1d"
include_fragments = true
```

### 3.3 Concrete Document Specifications

#### `docs/quickstart.md` (Tutorial)
1. **Front-Matter:** `diataxis_mode: tutorial`, `owner: @techdeveloper-org/maintainers` (maintainer handle), `applies_to: Windows 11 (x64)`, `last_reviewed: YYYY-MM-DD`, `source_globs: ["src/dotnet/Jarvis.Host.Windows/**"]`.
2. **Structure (Cowan `<= 4` chunks per step):**
   - **Step 1 — Verify Prerequisites:** Windows 11, `.NET 11` Desktop Runtime (or Portable ZIP), optional Intel Arc iGPU driver.
   - **Step 2 — Launch in Safe Mode:** Start `Jarvis.Host.Windows.exe --safe-mode` (HUD click-through overlay + `Esc` Kill Switch active, Tier 2B Cloud API hard-disabled).
   - **Step 3 — First Command (`< 5 min`):** Speak or type `"Open Notepad"` (or Hinglish `"Notepad kholo"`) -> Tier 0/1 Zero-LLM resolves `open_app("notepad.exe")` -> verify Notepad opens.
   - **Step 4 — Emergency Stop:** Press `Esc` or move physical mouse `> 25 DIP` in `100 ms` to pause `TaskSaga`.

#### `docs/contributing.md` (How-to Guide)
1. **Repo Layout Map:** Exact paths from Conflict 1 (`Jarvis.sln`, `src/dotnet/Jarvis.*`, `src/python/jarvis_worker/*`, `tests/dotnet/`, `tests/python/`, `schemas/ipc/`).
2. **Local Parity Check:** Single command `pwsh -File scripts/docs-check.ps1` (runs `markdownlint-cli2`, `lychee --offline`, and `python scripts/ci/docs_gate.py check`).
3. **PR & Review Rules:** Conventional Commits PR title (enforced by Agent 15 CI), same-repo doc-code coupling, and `.github/CODEOWNERS` maintainer review.

#### `docs/reference/tool-schema.md` (Generated Reference)
Parsed deterministically from the `AVAILABLE TOOLS (5-Tool Core):` fenced block inside [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md):
- Emits a Markdown table + JSON contract for `open_app`, `click_element` (`x, y in -32768..32767`), `type_text`, `hotkey` (`23` allowed keys), `wait_for_change`, and `done`, plus the outer `{"tool","args","confidence","reason"}` envelope.
- CI runs `python scripts/ci/docs_gate.py sync-tool-schema --check` (or `git diff --exit-code docs/reference/tool-schema.md`) to guarantee `0` drift.

### 3.4 `scripts/ci/docs_gate.py` — Concrete Validation & Changelog Automation

```python
"""CI documentation gate and changelog generator for Windows Jarvis."""

from __future__ import annotations

import argparse
import re
import subprocess
import sys
from datetime import date, datetime
from pathlib import Path

PERMITTED_ROOT_DOCS: frozenset[str] = frozenset(
    {"SRS.md", "README.md", "CLAUDE.md", "VERSION", "version.txt", "CHANGELOG.md"}
)
EXEMPT_READABILITY_PREFIXES: tuple[str, ...] = (
    "docs/planning/",
    "docs/prompts/",
    "Generated/",
    "generated/",
)
STALE_DAYS_THRESHOLD = 90
CHANGELOG_TYPES: dict[str, str] = {
    "feat": "Added",
    "fix": "Fixed",
    "refactor": "Changed",
    "perf": "Changed",
    "docs": "Changed",
    "security": "Security",
    "remove": "Removed",
}


def check_root_governance(repo_root: Path) -> list[str]:
    """Verify only permitted root documentation files exist at repository root."""
    errors: list[str] = []
    for entry in repo_root.iterdir():
        if not entry.is_file():
            continue
        is_doc = entry.suffix.lower() == ".md" or entry.name in {"VERSION", "version.txt"}
        if is_doc and entry.name not in PERMITTED_ROOT_DOCS:
            errors.append(
                f"Root governance violation (11-documentation-files.md): "
                f"'{entry.name}' is not permitted at root; move under docs/."
            )
    return errors


def check_planning_index(repo_root: Path) -> list[str]:
    """Verify all docs/planning/agents/*.md files are linked in root README.md."""
    readme_path = repo_root / "README.md"
    agents_dir = repo_root / "docs" / "planning" / "agents"
    if not readme_path.exists() or not agents_dir.exists():
        return ["Missing README.md or docs/planning/agents/ directory."]

    readme_text = readme_path.read_text(encoding="utf-8")
    errors: list[str] = []
    for plan_file in sorted(agents_dir.glob("*.md")):
        if plan_file.name not in readme_text:
            errors.append(f"Open planning index drift: '{plan_file.name}' not linked in README.md.")
    return errors


def _count_syllables(word: str) -> int:
    """Estimate English syllable count for FKGL and Gunning Fog readability."""
    cleaned = re.sub(r"[^a-z]", "", word.lower())
    if not cleaned:
        return 0
    if len(cleaned) <= 3:
        return 1
    cleaned = re.sub(r"(?:[^laeiouy]es|ed|[^laeiouy]e)$", "", cleaned)
    cleaned = re.sub(r"^y", "", cleaned)
    vowels = re.findall(r"[aeiouy]{1,2}", cleaned)
    return max(1, len(vowels))


def compute_readability(markdown_text: str) -> tuple[float, float]:
    """Compute (FKGL, Gunning Fog) scores after stripping code blocks and front-matter."""
    body = re.sub(r"^---\n.*?\n---\n", "", markdown_text, count=1, flags=re.DOTALL)
    body = re.sub(r"```.*?```", "", body, flags=re.DOTALL)
    sentences = [s for s in re.split(r"[.!?]+", body) if s.strip()]
    words = re.findall(r"[A-Za-z]+", body)
    if not sentences or not words:
        return (0.0, 0.0)

    syllables = sum(_count_syllables(w) for w in words)
    complex_words = sum(1 for w in words if _count_syllables(w) >= 3)
    w_per_s = len(words) / len(sentences)
    s_per_w = syllables / len(words)
    fkgl = 0.39 * w_per_s + 11.8 * s_per_w - 15.59
    fog = 0.4 * (w_per_s + 100.0 * (complex_words / len(words)))
    return (round(fkgl, 2), round(fog, 2))


def check_frontmatter_and_readability(repo_root: Path) -> list[str]:
    """Return non-blocking warnings for front-matter staleness and FKGL/Fog bounds."""
    warnings: list[str] = []
    docs_dir = repo_root / "docs"
    if not docs_dir.exists():
        return warnings

    for md_file in sorted(docs_dir.rglob("*.md")):
        rel = md_file.relative_to(repo_root).as_posix()
        if rel.startswith(EXEMPT_READABILITY_PREFIXES):
            continue
        text = md_file.read_text(encoding="utf-8")
        fm_match = re.match(r"^---\n(.*?)\n---\n", text, flags=re.DOTALL)
        if not fm_match:
            warnings.append(f"::warning file={rel}::Missing YAML front-matter (diataxis_mode, owner, last_reviewed).")
            continue
        fm_block = fm_match.group(1)
        rev_match = re.search(r"^last_reviewed:\s*(\d{4}-\d{2}-\d{2})", fm_block, flags=re.MULTILINE)
        if rev_match:
            reviewed_dt = datetime.strptime(rev_match.group(1), "%Y-%m-%d").date()
            if (date.today() - reviewed_dt).days > STALE_DAYS_THRESHOLD:
                warnings.append(f"::warning file={rel}::Document stale (> {STALE_DAYS_THRESHOLD} days since last_reviewed).")
        fkgl, fog = compute_readability(text)
        if fkgl > 12.5 or fog > 13.5:
            warnings.append(f"::warning file={rel}::High cognitive load (FKGL={fkgl}, Fog={fog}).")
    return warnings


def sync_tool_schema(repo_root: Path, check_only: bool) -> int:
    """Derive docs/reference/tool-schema.md from docs/prompts/system-prompt-v1.md."""
    src = repo_root / "docs" / "prompts" / "system-prompt-v1.md"
    dest = repo_root / "docs" / "reference" / "tool-schema.md"
    src_text = src.read_text(encoding="utf-8")
    matches = re.findall(r"^- ([a-z_]+):\s*(\{.*\})$", src_text, flags=re.MULTILINE)
    if not matches:
        print("ERROR: Could not extract tool definitions from system-prompt-v1.md", file=sys.stderr)
        return 1

    lines = [
        "---",
        "diataxis_mode: reference",
        "owner: maintainer",
        f"last_reviewed: {date.today().isoformat()}",
        "source_globs:",
        "  - docs/prompts/system-prompt-v1.md",
        "---",
        "",
        "# Canonical Tool Schema Reference",
        "",
        "> Auto-generated from [`docs/prompts/system-prompt-v1.md`](../prompts/system-prompt-v1.md). Do not edit manually.",
        "",
        "| Tool | JSON Schema Signature |",
        "|---|---|",
    ]
    for tool_name, signature in matches:
        escaped = signature.replace("|", "\\|")
        lines.append(f"| `{tool_name}` | `{escaped}` |")
    rendered = "\n".join(lines) + "\n"

    if check_only:
        if not dest.exists():
            print(f"ERROR: Missing generated reference {dest}", file=sys.stderr)
            return 1
        current = dest.read_text(encoding="utf-8")
        if re.sub(r"last_reviewed: \d{4}-\d{2}-\d{2}", "", current) != re.sub(
            r"last_reviewed: \d{4}-\d{2}-\d{2}", "", rendered
        ):
            print("ERROR: docs/reference/tool-schema.md is out of sync with system-prompt-v1.md.", file=sys.stderr)
            return 1
        return 0

    dest.parent.mkdir(parents=True, exist_ok=True)
    dest.write_text(rendered, encoding="utf-8")
    return 0


def generate_changelog_section(repo_root: Path, version: str) -> str:
    """Build a Keep a Changelog 1.1.0 section from Conventional Commits since last tag."""
    tag_proc = subprocess.run(
        ["git", "describe", "--tags", "--abbrev=0"],
        cwd=repo_root,
        capture_output=True,
        text=True,
        check=False,
    )
    rev_range = f"{tag_proc.stdout.strip()}..HEAD" if tag_proc.returncode == 0 else "HEAD"
    log_proc = subprocess.run(
        ["git", "log", rev_range, "--pretty=format:%s"],
        cwd=repo_root,
        capture_output=True,
        text=True,
        check=True,
    )
    buckets: dict[str, list[str]] = {v: [] for v in set(CHANGELOG_TYPES.values())}
    for subject in log_proc.stdout.splitlines():
        m = re.match(r"^([a-z]+)(?:\(([^)]+)\))?!?:\s*(.+)$", subject.strip())
        if not m:
            continue
        ctype, scope, desc = m.groups()
        section = CHANGELOG_TYPES.get(ctype)
        if section:
            prefix = f"**{scope}:** " if scope else ""
            buckets[section].append(f"- {prefix}{desc}")

    out = [f"## [{version}] - {date.today().isoformat()}"]
    for heading in ("Added", "Changed", "Fixed", "Removed", "Security"):
        if buckets.get(heading):
            out.append(f"### {heading}")
            out.extend(buckets[heading])
    return "\n".join(out) + "\n"


def main() -> int:
    """CLI entrypoint for docs_gate.py."""
    parser = argparse.ArgumentParser(description="Windows Jarvis Docs-as-Code Gate")
    parser.add_argument("command", choices=["check", "sync-tool-schema", "changelog"])
    parser.add_argument("--root", type=Path, default=Path("."))
    parser.add_argument("--check", action="store_true")
    parser.add_argument("--version", default="0.1.0")
    args = parser.parse_args()

    if args.command == "sync-tool-schema":
        return sync_tool_schema(args.root, check_only=args.check)
    if args.command == "changelog":
        print(generate_changelog_section(args.root, args.version))
        return 0

    errors = check_root_governance(args.root) + check_planning_index(args.root)
    for warning in check_frontmatter_and_readability(args.root):
        print(warning)
    for err in errors:
        print(f"::error::{err}", file=sys.stderr)
    return 1 if errors else 0


if __name__ == "__main__":
    raise SystemExit(main())
```

### 3.5 Triad Test Strategy (`tests/python/test_docs_gate.py`)
All tests run on `windows-latest` via `pytest` with `tmp_path` isolation (no hardware dependency):

| Triad Category | Test Case | Expected Outcome |
|---|---|---|
| **Positive** | Valid repo root (`README.md`, `CHANGELOG.md`, `VERSION`), all `docs/planning/agents/*.md` linked in `README.md`, `docs/contributing.md` with valid front-matter | `docs_gate.py check` exits `0` with `0` errors and `0` warnings. |
| **Positive** | `sync-tool-schema` run against `docs/prompts/system-prompt-v1.md` | Generates `docs/reference/tool-schema.md` containing all 6 tools (`open_app`, `click_element` with `-32768..32767`, `type_text`, `hotkey`, `wait_for_change`, `done`); `--check` exits `0`. |
| **Positive** | `generate_changelog_section` with empty `git tag` history and Conventional Commits (`feat(ipc): ...`, `fix(hud): ...`) | Emits `## [0.1.0] - YYYY-MM-DD` with `### Added` and `### Fixed` buckets. |
| **Negative** | `CONTRIBUTING.md` or `ARCHITECTURE.md` placed at repo root | `check_root_governance` returns violation citing `11-documentation-files.md`; `docs_gate.py check` exits `1`. |
| **Negative** | New `docs/planning/agents/26-new-agent-plan.md` not linked in `README.md` | `check_planning_index` flags missing link; `docs_gate.py check` exits `1`. |
| **Negative** | Manual edit introduces drift in `docs/reference/tool-schema.md` | `sync-tool-schema --check` exits `1`. |
| **Edge-Case** | Dense technical spec in `docs/planning/` or `docs/prompts/` without YAML front-matter and `FKGL > 15` | Exempted by `EXEMPT_READABILITY_PREFIXES`; `0` errors and `0` warnings. |
| **Edge-Case** | `docs/quickstart.md` has `last_reviewed` > 90 days old or `FKGL = 13.0` | Emits `::warning::` annotation only; `docs_gate.py check` still exits `0` (warning-only on PRs). |
| **Edge-Case** | Generated files in `Generated/` and `generated/` containing broken links or lint issues | Excluded by `.markdownlint.jsonc`, `.lychee.toml`, and `docs_gate.py`. |
