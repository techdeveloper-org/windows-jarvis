# Agent 12 HLD & LLD: `harness-evaluation-engineer`

> **Role:** Domain 50 — Harness Evaluation, Deterministic Trace Capture/Replay, and Statistical Regression Gating  
> **Status:** Design Complete (Aligned to all 10 Cross-Agent Conflict Resolutions & Agent 12 Doubts)  
> **Upstream Inputs:** `12-harness-evaluation-engineer-plan.md`, `12-harness-evaluation-engineer-doubts.md`, `00-cross-agent-conflicts.md`, `docs/prompts/system-prompt-v1.md`

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Agent Scope & Ownership
Agent 12 (`harness-evaluation-engineer`) owns the end-to-end verification harness for Windows Jarvis across three pillars:
1. **Deterministic Replay of Recorded Sessions:** Capturing and replaying recorded UI Automation (UIA), OpenCV ROI perceptual hash (`phash`), and voice (`Silero VAD + faster-whisper` / Hinglish) sessions via `.jarvis-trace.jsonl` with **zero live OS side effects** and **zero LLM re-invocation cost**.
2. **Offline & Statistical Regression Evals:** Curating gold datasets (`tier0_commands.jsonl`, `tier1_perception.jsonl`, `tier2_multistep.jsonl`, `safety_injection.jsonl`), trajectory comparison `(F1, d_norm, div_index)`, and statistical gating (Wilson score CI, Clopper-Pearson exact Beta-quantile bounds, Bernoulli flakiness budget, McNemar paired regression test, G-Eval affine calibration with Cohen's `κ` / Krippendorff's `α`, and Bradley-Terry pairwise MLE).
3. **CI Gate Partitioning (`windows-latest` vs. Self-Hosted Windows 11):** Enforcing **Replay-First Stage 1 CI Gates** on every PR on `windows-latest`, while isolating **Stage 2 Live/Sampled `k >= 59` Statistical Gates** to local/self-hosted Windows 11 hardware in Phase 4.

### 1.2 Canonical 6-Tool Schema Enforcement
Per `00-cross-agent-conflicts.md` (#3) and `docs/prompts/system-prompt-v1.md`, every golden trace, schema validator, and scorer enforces the canonical **5 action tools + `done` (`6` total)** wrapped in `{"tool", "args", "confidence", "reason"}`:
- `open_app`: `{"app_name": string, "args": string[], "wait_ms": int (0..10000)}`
- `click_element`: `{"target_id": string, "button": "left"|"right"|"double", "x": int (-32768..32767), "y": int (-32768..32767)}` (uses `target_id`, never `element_id`; supports negative multi-monitor coordinates)
- `type_text`: `{"text": string, "target_id": string|null, "clear_first": bool, "submit_enter": bool}`
- `hotkey`: `{"keys": string[] (1..4 from ["ctrl","alt","shift","win","enter","esc","tab","backspace","delete","space","up","down","left","right","f4","c","v","x","z","a","s","r","l"])}`
- `wait_for_change`: `{"region": "active_window"|"full_screen", "timeout_ms": int (500..15000), "min_delta": float (0.01..1.0)}`
- `done`: `{"summary": string, "success": bool}`

### 1.3 Locked Cross-Agent Resolutions Applied (`00-cross-agent-conflicts.md` #1–#10 & Agent 12 Doubts #1–#5)

| Conflict / Doubt ID | Locked Decision Applied to Agent 12 |
|:---|:---|
| **#1 Repo & Project Naming** | `Jarvis.sln` at root; `.NET 11` projects in `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); `Python 3.13` package in `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); eval assets in `tests/eval/` and unit tests in `tests/python/` & `tests/dotnet/`. |
| **#2 IPC & Single Source of Truth** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`schemas/ipc/*.proto`) as single source of truth. `Python` emits `opencv_roi` and `d_i` (`m_i`, `c_i`) to `.NET` via Protobuf `ActionExecuted` / `StepTrace` events; `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) signals MMF frame readiness. |
| **#3 Canonical 6-Tool Schema** | Standardized on `system-prompt-v1.md` (`target_id`, negative `x/y` `-32768..32767`, 23 hotkeys, `done(success: bool)`, outer `{"tool","args","confidence","reason"}`). |
| **#4 Prompt Token Budget** | Replay traces validate `ContextBundle.system_tokens <= 600` within the `2,000`-token total budget. |
| **#5 UI Framework** | WPF (`net11.0-windows10.0.26100.0`) HUD/HITL modal; replay stubs do not require live HWND rendering on `windows-latest`. |
| **#6 Primary Voice Pipeline** | Python (`Silero VAD + faster-whisper` INT8 multilingual + `Piper TTS`) primary, `.NET` SAPI5 fallback (`hi-IN -> en-IN -> en-US`); traces capture `voice_transcript_redacted` including Hinglish (`hi-Latn`/`hi-IN`/`en-IN`). |
| **#7 Tier 1 & Tier 2 Runtime** | Tier 0 (`< 50 ms`) in `.NET 11` (`Jarvis.Application`); Tier 1 (`50–300 ms`) strictly Zero-LLM (UIA + WinRT OCR + OpenCV); Tier 2A `openvino-genai` (Intel Arc iGPU) primary + optional Ollama; Tier 2B Cloud API hard-disabled by default; `10%` Shadow SPRT disabled by default. |
| **#8 Resilience & Budget Constants** | Replay & eval assertions verify `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`. |
| **#9 Kill Switch & Prompt Injection** | `safety_injection.jsonl` verifies Aho-Corasick redaction (`[REDACTED_UNTRUSTED_INJECTION]`), sensitive-window exclusion (KeePass/1Password/Winlogon), and HITL modal `Esc` / mouse-hook scoping. |
| **#10 & Doubt #2, #4 CI Partitioning** | **Phases 1–3:** `windows-latest` PR CI enforces **Stage 1 Replay-First Deterministic Gate only**. **Phase 4:** Stage 2 statistical gates (`k >= 59` live runs, `n >= 50` G-Eval calibration, `n = 203–385` gold cases) run on **local/self-hosted Windows 11 hardware** (nightly/pre-release), never on `windows-latest` PR runners. |
| **Doubt #3 PII & Dataset Size** | Reuse `ai-engineer`'s `< 1 ms` shared regex PII redactor before writing `.jarvis-trace.jsonl`. Keep each `.jsonl` dataset `< 2 MB` (sharded if needed) or store large replay fixtures in Git LFS to satisfy `check-added-large-files --maxkb=2048`. |
| **Doubt #5 Trace Ownership** | **`.NET 11` (`Jarvis.Host.Windows`)** owns writing `.jarvis-trace.jsonl`, joining `.NET` UIA snapshots with `Python` `opencv_roi` / `d_i` received over Protobuf `ActionExecuted` / `StepTrace`, and injecting `MockActuator`/`FakeUiaProvider` via DI during replay. |

---

## 2. High-Level Design (HLD)

### 2.1 Eval & Replay Architecture
The harness enforces **Decision/Execution Separation** (rejecting the naive VCR anti-pattern of re-mocking raw HTTP LLM responses or re-running `temperature=0` inference):
- **Record Path (Live Execution):**
  1. `Jarvis.Host.Windows` (`.NET 11`) captures the voice transcript (from Python `faster-whisper` or SAPI5 fallback), UIA tree digest (`tree_digest_sha256`, `target_bbox`), and tier routing decision (`tier_0`, `tier_1`, `tier_2`).
  2. `jarvis_worker` (`Python 3.13`) computes OpenCV ROI perceptual hashes (`before_phash`, `after_phash`, `frame_diff_pct`) and, on Tier 2 escalation, produces model decision `d_i = (m_i, c_i)` where `c_i` is the canonical 6-tool JSON call.
  3. `Python` sends `d_i` and `opencv_roi` to `.NET` over Named Pipe (`\\.\pipe\WindowsJarvis.Control.v1`) via Protobuf `ActionExecuted` / `StepTrace`.
  4. `Jarvis.Host.Windows` passes all text fields through `ai-engineer`'s `< 1 ms` shared PII redactor (`<APP_1>`, `<EMAIL_1>`, `<WINDOW_TITLE_1>`, `<USER_1>`) and appends the step to `.jarvis-trace.jsonl` (zero raw bitmaps persisted).
- **Replay Path (Stage 1 CI Gate — `windows-latest`):**
  1. `DecisionReplayRunner` loads `.jarvis-trace.jsonl`, validates schema v1.0.0 and canonical 6-tool `c_i`, and serves `d_i` directly from the golden trace (`0` LLM calls, `0` GPU dependency).
  2. Execution `e_i` runs for real through the **5-Stage Harness Mediation Pipeline** (`Jarvis.Application` + Python policy/schema gates) with OS-mutating and perception adapters swapped via DI for `MockActuator`, `FakeUiaProvider`, and `SyntheticRoiHashProvider` (seeded from `execution_snapshot.uia_snapshot` and `opencv_roi`).
  3. `TrajectoryComparator` checks structural equivalence (`≡_struct`) and emits `(F1, d_norm, div_index)` on any mismatch.
- **Statistical Eval Path (Stage 2 Gate — Phase 4 Self-Hosted Windows 11):**
  1. Executes live `k >= 59` runs against `openvino-genai` / `Ollama` and hardware UIA/DXGI/WGC on self-hosted Windows 11.
  2. Runs `ExactMatchScorer`, `SubstringScorer`, `GEvalCalibratedScorer` (affine-corrected `g(s_J) = a*s_J + b` against `n >= 50` human-labeled trajectories), and `StatisticalGateEvaluator` (Wilson CI, Bernoulli flakiness `f = p(1-p) <= 0.0475`, McNemar paired test, Tier 0/1 latency P99).

### 2.2 Architecture Diagram

```mermaid
flowchart LR
    subgraph Record["Record Path (Live Windows 11)"]
        UIA[".NET 11 UIA & Tier 0/1"] -->|"Protobuf StepTrace"| HOST["Jarvis.Host.Windows (.NET 11)"]
        PY["Python 3.13 OpenCV phash + Tier 2 LLM d_i"] -->|"Named Pipe: ActionExecuted / StepTrace"| HOST
        HOST -->|"Shared PII Redactor (<1 ms)"| TRACE[".jarvis-trace.jsonl (< 2 MB)"]
    end

    subgraph Stage1["Stage 1: Replay-First CI Gate (windows-latest PR)"]
        TRACE --> RUNNER["DecisionReplayRunner"]
        RUNNER -->|"Serve d_i (0 LLM cost)"| PIPE["5-Stage Mediation Pipeline"]
        FAKES["DI Fakes: MockActuator / FakeUiaProvider / SyntheticRoiHashProvider"] --> PIPE
        PIPE --> COMP["TrajectoryComparator (equiv_struct, F1, d_norm, div_index)"]
        COMP -->|"Fail-Closed on Divergence"| PRGATE["PR Merge Gate"]
    end

    subgraph Stage2["Stage 2: Statistical Gate (Phase 4 Self-Hosted Win11)"]
        GOLD["Gold Datasets (tier0, tier1, tier2, safety_injection)"] --> LIVE["k >= 59 Live Runs"]
        LIVE --> SCORERS["ExactMatch + Substring + Calibrated G-Eval"]
        SCORERS --> STATS["Wilson CI / Flakiness / McNemar / P99 Latency"]
    end
```

### 2.3 Upstream & Downstream Contracts
- **Agent 01 (`solution-architect`):** Defines `schemas/ipc/trace_events.proto` (`StepTrace`, `ActionExecuted`) over `\\.\pipe\WindowsJarvis.Control.v1`.
- **Agent 02 (`dotnet-desktop-engineer`):** Exposes `IUiaProvider`, `IInputActuator`, and `ITraceWriter` interfaces in `Jarvis.Application` so `Jarvis.Host.Windows` can swap `MockActuator` / `FakeUiaProvider` during replay.
- **Agent 03 (`ai-engineer`):** Provides the `< 1 ms` shared regex PII redactor module and OpenCV `before_phash`/`after_phash` ROI extractor.
- **Agent 04 (`multi-model-router-architect`) & Agent 05 (`context-engineering-agent`):** Populate `tier_routed`, `sampling_meta`, and enforce `system_tokens <= 600` / `total <= 2,000` tokens.
- **Agent 06 (`prompt-generation-expert`) & Agent 09 (`security-defense-architect`):** Own `system-prompt-v1.md` canonical 6-tool schema and `[REDACTED_UNTRUSTED_INJECTION]` / sensitive-window exclusion rules verified by `safety_injection.jsonl`.
- **Agent 07 (`harness-engineering-architect`):** Enforces `B = 25,000` tokens/task and `T_max = 15` step ceiling during replay mediation.
- **Agent 10 (`qa-testing-agent`) & Agent 15 (`devops-engineer`):** Wire `tests/eval/test_replay_stage1.py` into `.github/workflows/ci.yml` on `windows-latest` and enforce `< 2 MB` `.jsonl` / Git LFS pre-commit hooks.

### 2.4 Non-Functional Requirements (NFRs) & SLOs
- **Trace Serialization Overhead:** `< 2 ms` per step (async buffered append in `.NET 11`, `< 1 ms` PII redaction).
- **Zero Raw Bitmap Persistence:** Only 64-bit OpenCV `phash` hex strings and UIA `tree_digest_sha256` / `target_bbox` are stored.
- **Fixture Size Cap:** Every `.jsonl` file under `tests/eval/` strictly `< 2 MB` (sharded or Git LFS).
- **Stage 1 CI Runtime:** Full `tests/eval/test_replay_stage1.py` suite completes in `< 60 s` on `windows-latest` with `0` network/GPU calls.
- **Stage 2 Statistical Thresholds (Phase 4):** Reproducibility `R >= 0.95` at `95%` Wilson CI (`N >= 59`), Flakiness `f = p(1-p) <= 0.0475`, G-Eval judge agreement `κ >= 0.60` or `α >= 0.80` on `n >= 50` human trajectories, Tier 0 `P99 < 50 ms`, Tier 1 `P99 < 300 ms`.

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Directory & File Layout
```text
schemas/
  ipc/
    trace_events.proto                     # Canonical Protobuf StepTrace & ActionExecuted (Agent 01)
src/
  dotnet/
    Jarvis.Host.Windows/
      Trace/JsonlTraceWriter.cs            # Owns .jarvis-trace.jsonl persistence + PII redaction call
    Jarvis.Adapters.Windows/
      Fakes/MockActuator.cs                # DI-injected no-op input actuator for replay
      Fakes/FakeUiaProvider.cs             # DI-injected UIA provider seeded from trace uia_snapshot
  python/
    jarvis_worker/
      domain/
        eval_models.py                     # Pydantic v2 models for .jarvis-trace.jsonl & 6-tool schema
      application/
        eval_runner.py                     # DecisionReplayRunner, TrajectoryComparator, Stage1ReplayGate
        eval_scorers.py                    # ExactMatch, Substring, GEvalCalibrated, StatisticalGateEvaluator
      adapters/
        eval_fakes.py                      # SyntheticRoiHashProvider, FakePythonActuator
tests/
  eval/
    datasets/
      tier0_commands.jsonl                 # Tier 0 deterministic command gold cases
      tier1_perception.jsonl               # Tier 1 UIA/OCR/OpenCV Zero-LLM gold cases
      tier2_multistep.jsonl                # Tier 2 multi-step tool trajectories
      safety_injection.jsonl               # Prompt injection & sensitive-window exclusion cases
      human_calibrated_50.jsonl            # Phase 4 n >= 50 human-labeled calibration trajectories
    traces/
      tr_20261223_001.jarvis-trace.jsonl   # Canonical golden replay trace fixtures (< 2 MB each)
    test_replay_stage1.py                  # Stage 1 Replay-First CI Gate (runs on windows-latest)
    test_eval_stage2.py                    # Stage 2 Statistical Gate (Phase 4 self-hosted Win11 only)
```

### 3.2 Concrete Replay Trace Schema (`.jarvis-trace.jsonl` v1.0.0)
Each line or fixture in `.jarvis-trace.jsonl` conforms to `TraceRecord` using the canonical 6-tool schema (`target_id`, negative multi-monitor `x/y`, `done.success: bool`, outer `{"tool","args","confidence","reason"}`):

```json
{
  "schema_version": "1.0.0",
  "trace_id": "tr_20261223_001",
  "tier_routed": "tier_2",
  "voice_transcript_redacted": "open <APP_1> and click <BTN_1>",
  "sampling_meta": {
    "model_id": "qwen2.5:7b-instruct-q4_K_M",
    "temperature": 0.0,
    "top_p": 1.0,
    "seed": 42,
    "prompt_version": "system-prompt-v1",
    "system_tokens": 450,
    "total_tokens": 1420
  },
  "steps": [
    {
      "step_index": 0,
      "decision": {
        "m_i": "Target button located in UIA tree; dispatching click_element.",
        "c_i": {
          "tool": "click_element",
          "args": {
            "target_id": "uia_save_btn",
            "button": "left",
            "x": -1240,
            "y": 288
          },
          "confidence": 0.96,
          "reason": "Save button matches requested target in secondary monitor."
        }
      },
      "execution_snapshot": {
        "tool_purity": "impure_os_perception",
        "uia_snapshot": {
          "window_title_token": "<WINDOW_TITLE_1>",
          "focused_control": "Button",
          "target_bbox": [-1272, 272, -1208, 304],
          "tree_digest_sha256": "a9f4c8b201d3e12c"
        },
        "opencv_roi": {
          "roi_bbox": [-1292, 256, -1188, 320],
          "before_phash": "0x8f3c1a2b4d5e6f70",
          "after_phash": "0x8f3c9e2b4d1a6f70",
          "frame_diff_pct": 3.42
        },
        "r_i": {
          "status": "VERIFIED",
          "diff_pct": 3.42
        }
      }
    }
  ]
}
```

### 3.3 Core Python Classes (`src/python/jarvis_worker/`)

#### 3.3.1 `domain/eval_models.py`
```python
from __future__ import annotations

from typing import Annotated, Literal, Union
from pydantic import BaseModel, ConfigDict, Field


class OpenAppArgs(BaseModel):
    """Arguments for the canonical open_app tool."""

    model_config = ConfigDict(extra="forbid")
    app_name: str
    args: list[str] = Field(default_factory=list)
    wait_ms: int = Field(ge=0, le=10000)


class ClickElementArgs(BaseModel):
    """Arguments for the canonical click_element tool supporting multi-monitor coordinates."""

    model_config = ConfigDict(extra="forbid")
    target_id: str
    button: Literal["left", "right", "double"]
    x: int = Field(ge=-32768, le=32767)
    y: int = Field(ge=-32768, le=32767)


class TypeTextArgs(BaseModel):
    """Arguments for the canonical type_text tool."""

    model_config = ConfigDict(extra="forbid")
    text: str
    target_id: str | None = None
    clear_first: bool
    submit_enter: bool


HotkeyToken = Literal[
    "ctrl", "alt", "shift", "win", "enter", "esc", "tab", "backspace",
    "delete", "space", "up", "down", "left", "right", "f4",
    "c", "v", "x", "z", "a", "s", "r", "l",
]


class HotkeyArgs(BaseModel):
    """Arguments for the canonical hotkey tool."""

    model_config = ConfigDict(extra="forbid")
    keys: list[HotkeyToken] = Field(min_length=1, max_length=4)


class WaitForChangeArgs(BaseModel):
    """Arguments for the canonical wait_for_change tool."""

    model_config = ConfigDict(extra="forbid")
    region: Literal["active_window", "full_screen"]
    timeout_ms: int = Field(ge=500, le=15000)
    min_delta: float = Field(ge=0.01, le=1.0)


class DoneArgs(BaseModel):
    """Arguments for the canonical done tool."""

    model_config = ConfigDict(extra="forbid")
    summary: str
    success: bool


class ToolCallEnvelope(BaseModel):
    """Canonical outer JSON envelope emitted by Tier 2 or Tier 0/1 planners."""

    model_config = ConfigDict(extra="forbid")
    tool: Literal["open_app", "click_element", "type_text", "hotkey", "wait_for_change", "done"]
    args: Union[
        OpenAppArgs,
        ClickElementArgs,
        TypeTextArgs,
        HotkeyArgs,
        WaitForChangeArgs,
        DoneArgs,
    ]
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str


class UiaSnapshot(BaseModel):
    """Minimal redacted UIA digest captured alongside an execution step."""

    model_config = ConfigDict(extra="forbid")
    window_title_token: str
    focused_control: str
    target_bbox: tuple[int, int, int, int]
    tree_digest_sha256: str


class OpenCvRoiSnapshot(BaseModel):
    """Perceptual hash diff for the target ROI without raw bitmap persistence."""

    model_config = ConfigDict(extra="forbid")
    roi_bbox: tuple[int, int, int, int]
    before_phash: str
    after_phash: str
    frame_diff_pct: float = Field(ge=0.0, le=100.0)


class ExecutionSnapshot(BaseModel):
    """Recorded perception and tool execution outcome for impure-tool replay."""

    model_config = ConfigDict(extra="forbid")
    tool_purity: Literal["pure", "impure_os_perception"]
    uia_snapshot: UiaSnapshot | None = None
    opencv_roi: OpenCvRoiSnapshot | None = None
    r_i: dict[str, object]


class StepDecision(BaseModel):
    """Model-owned or rule-owned decision boundary for a single trace step."""

    model_config = ConfigDict(extra="forbid")
    m_i: str
    c_i: ToolCallEnvelope


class TraceStep(BaseModel):
    """Ordered step in a .jarvis-trace.jsonl recording."""

    model_config = ConfigDict(extra="forbid")
    step_index: Annotated[int, Field(ge=0)]
    decision: StepDecision
    execution_snapshot: ExecutionSnapshot


class SamplingMeta(BaseModel):
    """Sampling and token-budget metadata recorded for reproducibility auditing."""

    model_config = ConfigDict(extra="forbid")
    model_id: str
    temperature: float = Field(ge=0.0, le=2.0)
    top_p: float = Field(ge=0.0, le=1.0)
    seed: int
    prompt_version: str
    system_tokens: int = Field(ge=0, le=600)
    total_tokens: int = Field(ge=0, le=2000)


class TraceRecord(BaseModel):
    """Top-level golden replay trace schema (.jarvis-trace.jsonl v1.0.0)."""

    model_config = ConfigDict(extra="forbid")
    schema_version: Literal["1.0.0"]
    trace_id: str
    tier_routed: Literal["tier_0", "tier_1", "tier_2"]
    voice_transcript_redacted: str
    sampling_meta: SamplingMeta
    steps: list[TraceStep] = Field(min_length=1, max_length=15)


class TrajectoryDiff(BaseModel):
    """Structural diff signature localizing the first divergence between baseline and replay."""

    model_config = ConfigDict(extra="forbid")
    equivalent: bool
    f1_score: float = Field(ge=0.0, le=1.0)
    normalized_edit_distance: float = Field(ge=0.0, le=1.0)
    div_index: int | None = None
    reason: str = ""
```

#### 3.3.2 `application/eval_runner.py`
```python
from __future__ import annotations

import json
import logging
from pathlib import Path
from typing import Protocol

from opentelemetry import trace

from jarvis_worker.domain.eval_models import (
    ExecutionSnapshot,
    ToolCallEnvelope,
    TraceRecord,
    TrajectoryDiff,
)

LOGGER = logging.getLogger("jarvis.eval.runner")
TRACER = trace.get_tracer("jarvis.eval")


class MediationPipelinePort(Protocol):
    """Port abstracting the 5-Stage Harness Mediation Pipeline for replay execution."""

    def execute_mediated_step(
        self,
        decision: ToolCallEnvelope,
        snapshot: ExecutionSnapshot,
    ) -> dict[str, object]:
        """Execute a single tool decision against fake/synthetic OS adapters."""


class ReplayError(RuntimeError):
    """Raised when trace loading, schema validation, or replay mediation fails."""

    def __init__(self, code: str, message: str) -> None:
        """Initialize structured replay error with machine-readable code."""
        super().__init__(f"[{code}] {message}")
        self.code = code


class TrajectoryComparator:
    """Computes structural equivalence and (F1, d_norm, div_index) trajectory diffs."""

    def compare(
        self,
        expected: list[ToolCallEnvelope],
        actual: list[ToolCallEnvelope],
    ) -> TrajectoryDiff:
        """Compare expected and replayed tool sequences using structural equivalence."""
        div_index = self._first_divergence(expected, actual)
        if div_index is None:
            return TrajectoryDiff(
                equivalent=True,
                f1_score=1.0,
                normalized_edit_distance=0.0,
                div_index=None,
                reason="Exact structural match.",
            )

        edit_dist = self._levenshtein(expected, actual)
        max_len = max(len(expected), len(actual), 1)
        f1 = self._sequence_f1(expected, actual)
        return TrajectoryDiff(
            equivalent=False,
            f1_score=f1,
            normalized_edit_distance=round(edit_dist / max_len, 4),
            div_index=div_index,
            reason=f"First divergence at step {div_index}.",
        )

    def _first_divergence(
        self,
        expected: list[ToolCallEnvelope],
        actual: list[ToolCallEnvelope],
    ) -> int | None:
        """Return index of first mismatched tool call or None when identical."""
        limit = min(len(expected), len(actual))
        for idx in range(limit):
            if expected[idx].model_dump() != actual[idx].model_dump():
                return idx
        if len(expected) != len(actual):
            return limit
        return None

    def _levenshtein(
        self,
        expected: list[ToolCallEnvelope],
        actual: list[ToolCallEnvelope],
    ) -> int:
        """Compute Levenshtein edit distance over serialized tool-call envelopes."""
        seq_a = [item.model_dump_json() for item in expected]
        seq_b = [item.model_dump_json() for item in actual]
        dp = list(range(len(seq_b) + 1))
        for i, item_a in enumerate(seq_a, start=1):
            prev = dp[0]
            dp[0] = i
            for j, item_b in enumerate(seq_b, start=1):
                cost = 0 if item_a == item_b else 1
                nxt = min(dp[j] + 1, dp[j - 1] + 1, prev + cost)
                prev, dp[j] = dp[j], nxt
        return dp[-1]

    def _sequence_f1(
        self,
        expected: list[ToolCallEnvelope],
        actual: list[ToolCallEnvelope],
    ) -> float:
        """Compute multiset F1 over (tool, args) pairs."""
        exp_set = {item.model_dump_json() for item in expected}
        act_set = {item.model_dump_json() for item in actual}
        if not exp_set and not act_set:
            return 1.0
        overlap = len(exp_set & act_set)
        if overlap == 0:
            return 0.0
        precision = overlap / len(act_set)
        recall = overlap / len(exp_set)
        return round(2 * precision * recall / (precision + recall), 4)


class DecisionReplayRunner:
    """Replays golden .jarvis-trace.jsonl recordings without live LLM or OS side effects."""

    def __init__(
        self,
        pipeline: MediationPipelinePort,
        comparator: TrajectoryComparator | None = None,
    ) -> None:
        """Initialize runner with mediated pipeline port and trajectory comparator."""
        self._pipeline = pipeline
        self._comparator = comparator or TrajectoryComparator()

    def load_trace(self, trace_path: Path) -> TraceRecord:
        """Load and schema-validate a .jarvis-trace.jsonl golden trace file."""
        try:
            raw_text = trace_path.read_text(encoding="utf-8")
            payload = json.loads(raw_text)
            return TraceRecord.model_validate(payload)
        except Exception as exc:
            raise ReplayError("EVAL_TRACE_CORRUPT", f"Invalid trace {trace_path}: {exc}") from exc

    def replay(self, trace_record: TraceRecord) -> TrajectoryDiff:
        """Serve recorded decisions d_i through the mediation pipeline and verify equivalence."""
        with TRACER.start_as_current_span("jarvis.eval.stage1.gate") as span:
            span.set_attribute("jarvis.trace_id", trace_record.trace_id)
            span.set_attribute("jarvis.tier_routed", trace_record.tier_routed)
            expected_calls: list[ToolCallEnvelope] = []
            replayed_calls: list[ToolCallEnvelope] = []

            for step in trace_record.steps:
                with TRACER.start_as_current_span("jarvis.eval.replay.step") as step_span:
                    step_span.set_attribute("jarvis.step_index", step.step_index)
                    if (
                        step.execution_snapshot.tool_purity == "impure_os_perception"
                        and step.execution_snapshot.uia_snapshot is None
                        and step.execution_snapshot.opencv_roi is None
                    ):
                        raise ReplayError(
                            "EVAL_SCHEMA_INVALID",
                            f"Impure step {step.step_index} missing perception snapshot.",
                        )
                    expected_calls.append(step.decision.c_i)
                    result = self._pipeline.execute_mediated_step(
                        step.decision.c_i,
                        step.execution_snapshot,
                    )
                    if result.get("status") != "BLOCKED":
                        replayed_calls.append(step.decision.c_i)

            diff = self._comparator.compare(expected_calls, replayed_calls)
            if not diff.equivalent:
                LOGGER.error("Replay divergence trace=%s div=%s", trace_record.trace_id, diff.div_index)
            return diff
```

#### 3.3.3 `application/eval_scorers.py`
```python
from __future__ import annotations

import math
from dataclasses import dataclass


@dataclass(frozen=True)
class StatisticalGateResult:
    """Outcome of Stage 2 statistical regression evaluation."""

    passed: bool
    wilson_lower_bound: float
    flakiness_variance: float
    mcnemar_chi2: float
    reason: str


class ExactMatchScorer:
    """Coarsest binary scorer checking exact normalized string or JSON equality."""

    def score(self, expected: str, actual: str) -> float:
        """Return 1.0 when normalized expected equals actual, else 0.0."""
        return 1.0 if expected.strip() == actual.strip() else 0.0


class SubstringScorer:
    """Binary scorer verifying required token presence in output."""

    def score(self, required_substring: str, actual: str) -> float:
        """Return 1.0 when required_substring is present in actual, else 0.0."""
        return 1.0 if required_substring in actual else 0.0


class GEvalCalibratedScorer:
    """Applies affine bias correction g(s_J) = a * s_J + b calibrated on human labels."""

    def __init__(self, slope: float, intercept: float, agreement_kappa: float) -> None:
        """Initialize calibrated judge scorer; enforces minimum kappa >= 0.60."""
        if agreement_kappa < 0.60:
            raise ValueError(f"Judge agreement kappa={agreement_kappa:.3f} below 0.60 floor.")
        self._slope = slope
        self._intercept = intercept

    def calibrate(self, raw_judge_score: float) -> float:
        """Return clamped affine-corrected score in [0.0, 1.0]."""
        corrected = self._slope * raw_judge_score + self._intercept
        return max(0.0, min(1.0, round(corrected, 4)))


class StatisticalGateEvaluator:
    """Evaluates Wilson CI, Bernoulli flakiness, and McNemar paired regression."""

    def wilson_lower_bound(self, passes: int, total: int, z: float = 1.96) -> float:
        """Compute lower bound of Wilson score confidence interval."""
        if total <= 0:
            return 0.0
        p_hat = passes / total
        denom = 1.0 + (z * z) / total
        center = p_hat + (z * z) / (2.0 * total)
        margin = z * math.sqrt((p_hat * (1.0 - p_hat) + (z * z) / (4.0 * total)) / total)
        return round((center - margin) / denom, 4)

    def mcnemar_statistic(self, b_baseline_only: int, c_candidate_only: int) -> float:
        """Compute continuity-corrected McNemar chi-squared statistic."""
        total_discordant = b_baseline_only + c_candidate_only
        if total_discordant == 0:
            return 0.0
        numerator = (abs(b_baseline_only - c_candidate_only) - 1.0) ** 2
        return round(numerator / total_discordant, 4)

    def evaluate_stage2(
        self,
        passes: int,
        total: int,
        b_baseline_only: int,
        c_candidate_only: int,
        min_wilson_lower: float = 0.88,
        max_flakiness: float = 0.0475,
    ) -> StatisticalGateResult:
        """Evaluate Stage 2 live k-run gate (requires total >= 59 for 5% flakiness detection)."""
        if total < 59:
            return StatisticalGateResult(
                passed=False,
                wilson_lower_bound=0.0,
                flakiness_variance=1.0,
                mcnemar_chi2=0.0,
                reason=f"Insufficient runs total={total}; Stage 2 requires k >= 59.",
            )
        p_hat = passes / total
        flakiness = round(p_hat * (1.0 - p_hat), 4)
        wilson_lb = self.wilson_lower_bound(passes, total)
        chi2 = self.mcnemar_statistic(b_baseline_only, c_candidate_only)
        regression_detected = b_baseline_only > c_candidate_only and chi2 >= 3.841
        passed = wilson_lb >= min_wilson_lower and flakiness <= max_flakiness and not regression_detected
        reason = "Stage 2 statistical gate passed." if passed else "Stage 2 threshold or McNemar regression failed."
        return StatisticalGateResult(
            passed=passed,
            wilson_lower_bound=wilson_lb,
            flakiness_variance=flakiness,
            mcnemar_chi2=chi2,
            reason=reason,
        )
```

### 3.4 Error Handling & OpenTelemetry (OTel)
- **Structured Error Codes:**
  - `EVAL_TRACE_CORRUPT`: Malformed JSON or Pydantic validation failure when loading `.jarvis-trace.jsonl`.
  - `EVAL_SCHEMA_INVALID`: Tool call violates canonical 6-tool schema (e.g., legacy `element_id` instead of `target_id`, or `x < -32768`) or impure step lacks `uia_snapshot`/`opencv_roi`.
  - `EVAL_DIVERGENCE_DETECTED`: Stage 1 replay fails `≡_struct`; emits `div_index`, `F1`, and `d_norm` and fails the PR gate closed.
  - `EVAL_STAT_GATE_FAILED`: Stage 2 fails Wilson CI lower bound, flakiness `> 0.0475`, or McNemar `chi2 >= 3.841` regression.
- **OTel Telemetry:**
  - Spans: `jarvis.eval.stage1.gate`, `jarvis.eval.replay.step` (`jarvis.trace_id`, `jarvis.tier_routed`, `jarvis.step_index`).
  - Metrics: `jarvis_eval_replay_pass_ratio`, `jarvis_eval_divergence_total`, `jarvis_eval_stage2_wilson_lb`.

### 3.5 Triad Test Strategy (`35/36/37-testing-standards`)
| Category | Test Case | Expected Behavior |
|:---|:---|:---|
| **Positive** | Replay `tr_20261223_001.jarvis-trace.jsonl` with `click_element(target_id="uia_save_btn", x=-1240, y=288)` and `done(success=True)` | `DecisionReplayRunner.replay()` returns `equivalent=True`, `f1_score=1.0`, `div_index=None`, zero live OS/LLM calls. |
| **Positive** | `StatisticalGateEvaluator.evaluate_stage2(passes=59, total=59, b_baseline_only=0, c_candidate_only=1)` | `passed=True`, `flakiness_variance=0.0`, `wilson_lower_bound >= 0.93`. |
| **Negative** | Load trace using legacy `element_id` instead of `target_id` or `done(status="ok")` | `load_trace()` raises `ReplayError("EVAL_TRACE_CORRUPT", ...)` via Pydantic `extra="forbid"`. |
| **Negative** | `safety_injection.jsonl` case with prompt injection in `<untrusted_screen_data>` | Mediation pipeline redacts `[REDACTED_UNTRUSTED_INJECTION]` and blocks unrequested action; divergence fails Stage 1 if bypassed. |
| **Negative** | `GEvalCalibratedScorer(..., agreement_kappa=0.55)` | Raises `ValueError` enforcing `kappa >= 0.60` calibration floor. |
| **Edge Case** | Impure step (`tool_purity="impure_os_perception"`) with both `uia_snapshot=None` and `opencv_roi=None` | `replay()` raises `ReplayError("EVAL_SCHEMA_INVALID", ...)`. |
| **Edge Case** | `total=58` (< 59) passed to `evaluate_stage2()` | Returns `passed=False` with `Insufficient runs total=58; Stage 2 requires k >= 59`. |
| **Edge Case** | Multi-monitor boundary coordinates `x=-32768, y=32767` and `steps` length `15` (`T_max=15`) | Accepted by `ClickElementArgs` and `TraceRecord`; `16` steps or `x=-32769` rejected. |
