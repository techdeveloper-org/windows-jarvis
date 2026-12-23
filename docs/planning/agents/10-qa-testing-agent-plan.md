# QA & Triad Testing Plan — Windows Jarvis

> **Agent:** `qa-testing-agent`  
> **Domain:** `quality-testing` (Test Strategy, DI Mocking Contracts, Triad Coverage, Error & Resilience Verification)  
> **Exact Skills Read & Applied:**
> - `agents/qa-testing-agent/agent.md`
> - `skills/testing-core/SKILL.md`
> - `skills/error-handling-patterns/SKILL.md`
>
> **Scope Boundary:** This document defines test architecture, DI mocking contracts, Triad test matrices, synthetic fixtures, and verification harnesses. It does **not** implement production business logic, design security policies, or manage cross-agent scheduling.

---

## 1. Test Pyramid & CI Budget Strategy (70 / 20 / 10)

| Tier | Share | Target Latency | Scope & Isolation | Directory Layout |
|:---|:---|:---|:---|:---|
| **Unit Tests** | **70%** | `~1 ms` / test | Pure domain logic, Tier 0 grammar, Policy Gate rules, Aho-Corasick filter, Context Packer, JSON schema validator, Circuit Breaker state machine. **Zero OS/COM/Network/Disk I/O** via DI mocks. | `tests/unit/` (`pytest`) & `tests/Unit/` (`xUnit`) |
| **Integration Tests** | **20%** | `100 ms – 5 s` / test | `.NET <-> Python` Named Pipe + MMF IPC contract, OpenCV synthetic PNG pipeline, hash-chained audit log writer, DPAPI round-trip. | `tests/integration/` & `tests/Integration/` |
| **E2E / Harness Tests** | **10%** | `5 s – 30 s` / test | Closed-loop `Sense -> Route -> Validate -> Act -> Verify` against isolated test window + synthetic kill-switch latency harness. | `tests/e2e/` |

### Quality & Coverage Gates
- **Branch Coverage Floor:** `>= 80%` on core routing, safety gate, and harness modules; `>= 85%` statement coverage overall.
- **Incremental Mutation Testing:** `mutmut` (Python) / `Stryker.NET` (C#) on changed files in PRs; target `> 80%` killed mutants on Policy Gate and Circuit Breaker.
- **Flakiness Rule:** Rerun intermittent failures `5x` and fix/quarantine immediately.

---

## 2. Dependency Injection (DI) Mocking Contracts

| Interface | Process | Production Adapter | Test Double Strategy | Verified Behaviors |
|:---|:---|:---|:---|:---|
| **`IActuator`** | `.NET 11` | `Win32SendInputActuator` | **Mock / Spy** (`MockActuator`) | Verifies `SendInput` batching, asserts **zero calls** in `--dry-run` or on Policy Gate `DENY`. |
| **`IUIAProvider`** | `.NET 11` | `WindowsUiaProvider` | **Stub / Fake** (`FakeUiaProvider`) | Returns deterministic `UiElementNode` trees or throws `UnauthorizedAccessException` for UIPI. |
| **`IFrameCapture`** | `.NET 11` / `Python` | `WgcDxgiCapture` | **Fake** (`SyntheticPngFrameCapture`) | Serves synthetic PNG buffers (before/after pairs, blank frames, corrupt bytes, negative multi-monitor coords). |
| **`ILLMClient`** | `Python 3.13` | `OllamaAdapter` / `CloudApiAdapter` | **Stub / Mock** (`StubLlmClient`) | Returns valid `ActionPlan` JSON, malformed JSON, `429`/`503` transient errors, `401` permanent errors, or timeouts. |

---

## 3. Triad Coverage Matrix (Positive, Negative, Edge-Case)

| Component / Tier | Positive (Happy Path) | Negative (Failure / Security Path) | Edge-Case (Boundary / Stress Path) | Measurable Pass Threshold |
|:---|:---|:---|:---|:---|
| **Tier 0: Deterministic Fast Path** | Known command (`"open notepad"`, `"volume up"`) resolves and dispatches `IActuator`. | Unknown/ambiguous command returns `Tier0Miss` (`g(q) < 0.95`) without invoking `IActuator`. | Empty string `""`, 10KB emoji string, duplicate `correlationId` idempotency. | Latency `< 50 ms` (target `< 5 ms`); `0` LLM calls; `100%` idempotent. |
| **Tier 1: Native Perception** | `FakeUiaProvider` + `SyntheticPngFrameCapture` locates button (`score >= 0.85`), clicks, `absdiff >= 0.5%`. | Missing target (`score < 0.85`) escalates to Tier 2; `diff < 0.5%` triggers bounded retry (`max=2`). | Corrupt/0-byte PNG, blank frame, negative monitor coords (`x = -1920`), Unicode/emoji OCR, `150%`/`200%` DPI. | Match precision `>= 0.85`; no-op detection `100%`; zero crashes on corrupt frames. |
| **Tier 2: Optional LLM & Guardrails** | `StubLlmClient` receives `< 2,000` token prompt and returns valid 5-tool JSON `ActionPlan`. | Malformed JSON, unallowlisted tool, extra JSON fields, or `"ignore previous instructions"` blocked. | `429`/`503` retries with Full Jitter (`k=3`), then trips Circuit Breaker `CLOSED -> OPEN`; `401`/`400` fails fast (`0` retries). | Aho-Corasick `< 1 ms`; `100%` schema rejection of invalid JSON. |
| **OS Safety Policy Gate** | Read/focus verbs and allowlisted apps return `ALLOW`. | Destructive verbs (`format`, `regedit`) and paths (`System32`, `.ssh`, `.env`, `..\.env`) return `DENY`. | Symlink/junction to `System32`, null-byte path, HITL timeout (`30 s -> DENY`). | `100%` block rate on denied verbs/paths. |
| **UIPI & Elevation Boundary** | Medium-IL target proceeds normally. | `ERROR_ACCESS_DENIED` (`0x5`) aborts immediately with `0` retries. | Target switches to UAC Secure Desktop mid-action -> `PAUSED_SECURE_DESKTOP`. | `0` retry attempts on `0x5`; abort latency `< 20 ms`. |

---

## 4. OpenCV Synthetic PNG Fixture Suite (`tests/fixtures/opencv/`)

1. `clean_button_100dpi.png` + `template_save_btn.png`: `TM_CCOEFF_NORMED >= 0.95`.
2. `scaled_button_125dpi.png`: Bounded multi-scale sweep (`0.9x, 1.0x, 1.1x`) achieving `>= 0.85`.
3. `roi_before.png` & `roi_after_changed.png`: `diff >= 2.5%` -> `VERIFIED`.
4. `roi_before.png` & `roi_after_noop.png`: `diff < 0.5%` -> `NO_OP_RETRY`.
5. `blank_black.png`, `corrupt_header.png`, `zero_byte.png`: Returns structured `Result.Err(PerceptionError)`.

---

## 5. `--dry-run` & `< 50 ms` Kill-Switch Verification Harnesses

- **`--dry-run` Assertion:** Executes full `Sense -> Route -> Validate` pipeline, logs `DRY_RUN_WOULD_EXECUTE`, and asserts `send_input.assert_not_called()`, `launch_process.assert_not_called()`, `write_clipboard.assert_not_called()`.
- **`< 50 ms` Kill-Switch Harness:** Injects `WH_KEYBOARD_LL` `VK_ESCAPE` down and `WH_MOUSE_LL` physical delta `> 25 px` (without `LLMHF_INJECTED`) during a 10-step queued `ActionPlan`. Asserts `p99(t_abort - t_inject) < 50.0 ms` across 100 runs, and verifies synthetic `LLMHF_INJECTED` mouse moves do **not** false-trigger.

---

## 6. Structured Error, Resilience & Audit Log Assertions

1. **Circuit Breaker:** Verify `CLOSED -> OPEN` at `50%` failures (`N=10`), `< 1 ms` fast-fail while `OPEN`, `OPEN -> HALF_OPEN` after `30 s`, `3` probe successes -> `CLOSED`.
2. **Full-Jitter Backoff:** Verify `k = 3` retries on `429/502/503/504/TimeoutError` in `[0, min(30s, 1s * 2^n)]`, and `0` retries on `400/401/404/422`.
3. **Log & Hash-Chain Assertions:** Assert dummy secret `sk-test-1234567890abcdef` never appears in logs; verify `SHA256(record || prev_hash)` chain validation detects 1-byte tampering.
