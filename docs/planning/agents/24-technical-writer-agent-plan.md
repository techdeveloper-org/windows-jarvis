# Technical Writing & Docs-as-Code Plan — Windows Jarvis

- **Agent:** `technical-writer-agent`
- **Domain Scope:** Docs-as-Code Architecture, Diataxis Information Architecture, Dual-Formula Readability & Cognitive-Load Governance, Automated CI Gates (`lychee` & `markdownlint`), Changelog/Release-Notes Engineering, and Open-Planning Index Maintenance
- **Exact Skills Read & Cited:**
  - `agents/technical-writer-agent/agent.md`
  - `skills/technical-writing-core/SKILL.md`
  - `skills/docs-as-code-pipeline-core/SKILL.md`
  - `skills/release-notes-changelog-core/SKILL.md`

---

## 1. Diataxis Two-Axis Document Map (`technical-writing-core` §1, M3)

Every document occupies exactly one cell of `(Need ∈ {Acquisition, Application}) × (Cognition ∈ {Action, Cognition})`:

| Document Path | Diataxis Mode | Audience | Target Readability (FKGL / Fog) |
|---|---|---|---|
| `README.md` | **Orientation / Explanation** | Evaluators, new contributors | FKGL `9.0–11.0` / Fog `10.0–12.0` |
| `docs/quickstart.md` | **Tutorial** | First-time Windows 11 users | FKGL `7.0–9.0` / Fog `8.0–10.0` |
| `CONTRIBUTING.md` | **How-to Guide** | `.NET 11` & `Python 3.13` contributors | FKGL `8.5–10.5` / Fog `9.5–11.5` |
| `docs/troubleshooting.md` | **How-to Guide** | Users/operators hitting errors | FKGL `7.5–9.5` / Fog `8.5–10.5` |
| `docs/reference/ipc-protocol.md` | **Reference** | `.NET` / `Python` integrators | FKGL `10.0–12.5` / Fog `11.0–13.5` |
| `docs/reference/tool-schema.md` | **Reference** | Tier 2 LLM & schema maintainers | FKGL `10.0–12.5` / Fog `11.0–13.5` |
| `docs/explanation/3-tier-architecture.md` | **Explanation** | Architects & reviewers | FKGL `10.0–12.0` / Fog `11.0–13.0` |
| `CHANGELOG.md` | **Reference (Release Record)** | Users, admins, security reviewers | Utility-density ordered (`M4`) |

---

## 2. Core Document Specifications

- **`README.md` & Open Planning Index:** Progressive disclosure with `Open Planning & Project Status` kept 100% in sync with `docs/planning/agents/*.md` via CI index check.
- **`docs/quickstart.md` (Tutorial):** Carroll's minimalism (working `"Open Notepad"` command in `< 5 min`, `Safe Mode` training wheels) + Cowan's limit (`chunks_per_step <= 4`).
- **`CONTRIBUTING.md` (How-to):** Same-repo PR coupling (`g >= 0.85`), 1-command local parity (`pwsh -File scripts/docs-check.ps1`), Conventional Commits PR titles, and two-kind review separation (`CODEOWNERS` technical + `@techdeveloper-org/docs-reviewers` pooled).
- **`CHANGELOG.md`:** Keep a Changelog 1.1.0 + SemVer 2.0.0 (`0.y.z` pre-1.0.0 convention), `git log A..B` from last final tag with revert net-set reduction, 12-point release-note gate (`>= 10/12`).
- **`docs/reference/` & `docs/troubleshooting.md`:** Single-source-of-truth schema tables (`git diff --exit-code` verified in CI) and symptom-first recovery steps.

---

## 3. Dual-Formula Readability & Docs-as-Code CI Pipeline

- **Dual Readability Gate (`M1`, `M2`):** Track both `FKGL` and `Gunning Fog` with raw word/sentence/syllable counts; YAML front-matter (`diataxis_mode`, `owner`, `applies_to`, `last_reviewed`, `source_globs`) prevents staleness.
- **CI Critical Path (`.github/workflows/docs-ci.yml`):**
  - Blocking on PR: `markdownlint-cli2`, `lychee --offline` (anchors & relative links), `open-planning-index-check`, and `code-sample-check`.
  - Nightly cron (non-blocking on PR): `lychee` external URL check with `--cache --max-cache-age 1d`.
  - `.lycheeignore` / `markdownlint-disable` entries require owner + expiry date.

---

## 4. Phased Implementation & Verification
- **Phase 1:** `.markdownlint-cli2.jsonc`, `.lychee.toml`, `.github/workflows/docs-ci.yml`, `CODEOWNERS`, `scripts/docs-check.ps1`.
- **Phase 2:** `CONTRIBUTING.md`, `CHANGELOG.md`, `docs/quickstart.md` (Diataxis `0` violations, Cowan `<= 4`).
- **Phase 3:** `docs/reference/{ipc-protocol,tool-schema}.md`, `docs/troubleshooting.md`, `docs/explanation/3-tier-architecture.md`.
- **Phase 4:** Open-planning index CI verification (`100%` of `docs/planning/agents/*.md` linked in `README.md`).
