# Agent 24 Doubts: `technical-writer-agent`

> **Plan File:** [`24-technical-writer-agent-plan.md`](../agents/24-technical-writer-agent-plan.md)  
> **Status:** Resolved

1. **Question:** Which documents in `docs/planning/**` and `docs/prompts/**` should be excluded from `markdownlint-cli2`, YAML front-matter (`diataxis_mode`, `owner`, `last_reviewed`), and `FKGL`/`Gunning Fog` readability gates?
   - *Context / Why it matters:* All 25 existing agent plans in `docs/planning/agents/` and `03-orchestrated-master-plan.md` currently lack YAML front-matter and use dense technical specs that may exceed `FKGL 10.0–12.5`. Running `docs-ci.yml` globally without exclusions would immediately break PRs on existing Phase 0 files.
   - **Resolution:** **Resolved.** Exempt `docs/planning/**` and `docs/prompts/**` from YAML front-matter and `FKGL`/`Gunning Fog` readability gates (apply `markdownlint` + `lychee` link checks only).

2. **Question:** Does `@techdeveloper-org/docs-reviewers` exist as a GitHub organization team for `CODEOWNERS`, or should `CODEOWNERS` map to individual maintainer handle(s)?
   - *Context / Why it matters:* Agent 24's `CONTRIBUTING.md` and `CODEOWNERS` rely on two-kind review separation (`CODEOWNERS` technical + `@techdeveloper-org/docs-reviewers` pooled). Referencing a non-existent GitHub team in `CODEOWNERS` silently disables required reviewer assignment or blocks merges if branch protection requires code-owner approval.
   - **Resolution:** **Resolved.** Map `CODEOWNERS` to the repo maintainer handle(s) directly (no uncreated `@techdeveloper-org/docs-reviewers` team assumption).

3. **Question:** Should `docs/reference/ipc-protocol.md` and `docs/reference/tool-schema.md` wait until their code schemas exist in Phase 1/2/4, and what is the canonical source file for `git diff --exit-code` generation?
   - *Context / Why it matters:* `docs/prompts/system-prompt-v1.md` exists now, whereas the Named Pipe + MessagePack/Protobuf IPC protocol is not yet implemented. Confirming whether `tool-schema.md` derives from `system-prompt-v1.md` (vs. future Pydantic/JSON Schema files) and deferring `ipc-protocol.md` until Phase 1/2 prevents documenting speculative wire formats.
   - **Resolution:** **Resolved.** Derive `docs/reference/tool-schema.md` from [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md) now, and defer `docs/reference/ipc-protocol.md` generation until `schemas/ipc/*.proto` lands in Phase 1/2.

4. **Question:** Should `open-planning-index-check` continue requiring all `docs/planning/agents/*.md` files to be linked directly in root `README.md`, and should readability/staleness checks be blocking or warning-only on PRs?
   - *Context / Why it matters:* Root `README.md` currently links all 25 agent plans inline. Confirming whether that table stays in `README.md` permanently (vs. moving to `docs/planning/README.md`) and whether `FKGL`/`Fog`/`last_reviewed` gates block merges avoids unexpected PR failures.
   - **Resolution:** **Resolved.** Keep the 25-agent plan index in `README.md` (or link `docs/planning/doubts/` alongside it), and keep `FKGL`/`Fog`/`last_reviewed` checks **warning-only** on PRs.

5. **Question:** Are there existing git tags for `CHANGELOG.md` (`git log A..B` from last final tag, `0.y.z` SemVer), and does Agent 24 or Agent 15 (`devops-engineer`) own the Conventional Commits PR title check in CI?
   - *Context / Why it matters:* Both Agent 15 (CI/CD) and Agent 24 (`CONTRIBUTING.md` / `CHANGELOG.md`) touch PR/release automation; clarifying ownership prevents duplicate or conflicting GitHub Actions workflows.
   - **Resolution:** **Resolved.** Verified `git tag` is currently empty (`0.1.0` will be the first tag). **Agent 15 (`devops-engineer`)** owns the Conventional Commits PR title CI check; **Agent 24** owns `CONTRIBUTING.md` and `CHANGELOG.md` generation.
