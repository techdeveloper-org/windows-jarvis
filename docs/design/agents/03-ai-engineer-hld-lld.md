# Agent 03 HLD & LLD: `ai-engineer`

> **Agent:** `03` (`ai-engineer`)  
> **Runtime:** Python 3.13 (`src/python/jarvis_worker/`), Windows 11, 15.4 GB RAM, Intel Arc iGPU (OpenVINO / ONNX Runtime)  
> **Upstream Inputs:** `03-ai-engineer-plan.md`, `03-ai-engineer-doubts.md`, `00-cross-agent-conflicts.md`, `docs/prompts/system-prompt-v1.md`  
> **Status:** Design Locked (All 10 Cross-Agent Conflicts & 5 Agent Doubts Enforced)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership Boundaries
Agent 03 (`ai-engineer`) owns the Python-side perception, voice I/O, structured action planning, loop detection, and Tier-1 `<1ms` safety/redaction pipelines inside `src/python/jarvis_worker/`:
1. **OpenCV Perception & Frame-Diff Verification:** Bounded multi-scale `cv2.matchTemplate` (`[0.9, 1.0, 1.1]`, `TM_CCOEFF_NORMED >= 0.85`) and post-action `cv2.absdiff` ROI verification with per-tool settle delays (`150 ms` for pointer/text/hotkey, `500–1000 ms` or `wait_for_change` for `open_app`) and `< 0.5%` no-op retry (`max_retries = 2`).
2. **Primary Voice Pipeline (Multilingual / Hinglish):** Streaming `Silero VAD` (`16 kHz`, `512`-sample frames) + `faster-whisper` (`small`/`base` `INT8` multilingual for `en`, `hi`, and Hinglish `hi-Latn`/`en-IN`) + `Piper TTS` primary output with `< 25 ms` barge-in cancellation (`.NET` SAPI5 `SpeechSynthesizer` is fallback only, owned by Agent 02).
3. **Canonical 6-Tool Action Schema & `Tier2Client`:** Strict Pydantic v2 validation aligned to `docs/prompts/system-prompt-v1.md` (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done` wrapped in `{"tool", "args", "confidence", "reason"}`), delegating HTTP transport/Full Jitter retries/Circuit Breaker (`N=10`) to `FrugalCascadeRouter` (Agent 04) and performing at most `1` semantic corrective retry.
4. **Stuck-Loop Detection & `<1ms` Guardrails:** 64-bit `SHA-256` state+action hash (`N_max = 15`, `M = 3` identical window, `>= 2` cycle revisit halt) and `<1ms` compiled PII redactor + Aho-Corasick prompt-injection pre-filter (`[REDACTED_UNTRUSTED_INJECTION]`).

**Explicitly Out of Scope:**
- Tier 0 (`< 50 ms`) fast-path execution and `.NET 11` WPF HUD/HITL overlay (owned by Agents 01, 02, 14).
- LLM transport HTTP calls, Full Jitter retries, `N=10` Circuit Breaker, and `openvino-genai` / Ollama model lifecycle (owned by Agent 04 `multi-model-router-architect`).
- Prompt token budgeting (`<= 600` system tokens inside `2,000`-token `ContextBundle`) and prompt text authoring (owned by Agents 05 and 06).

### 1.2 Locked Cross-Agent Resolutions Applied (`00-cross-agent-conflicts.md`)

| Conflict # | Locked Decision | How Agent 03 Enforces It |
|:---|:---|:---|
| **#1** | `Jarvis.sln`; `.NET` under `src/dotnet/`; Python under `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); tests under `tests/python/`; `generated/` excluded from lint/doc gates | All Python modules reside under `src/python/jarvis_worker/{domain,application,adapters,host}/`, Protobuf stubs under `src/python/jarvis_worker/generated/`. |
| **#2** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` + Protobuf (`schemas/ipc/*.proto`) + `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) for MMF | `IpcPipeClient` and `MmfFrameReader` consume generated Protobuf DTOs and wait on `Local\WindowsJarvis.FrameEvent.v1`. |
| **#3** | Canonical 6-tool schema from `system-prompt-v1.md` with signed `x, y` (`-32768..32767`) and 23-key `hotkey` enum | `ToolCallEnvelope` + discriminated `ToolArgs` union in `domain/action_models.py` match `system-prompt-v1.md` 1:1. |
| **#4** | `ContextBundle.system_tokens <= 600` inside `2,000`-token ceiling | `Tier2Client` sends pre-assembled `ContextBundle` from Agent 05 without mutating system prompt tokens. |
| **#5** | WPF (`net11.0-windows10.0.26100.0`) HUD & HITL modal | `Tier2Client` / `ActionExecutor` emits `confirmation_required` IPC events to `.NET` WPF HITL modal; never draws UI from Python. |
| **#6** | Python primary voice (`Silero VAD + faster-whisper` multilingual `INT8` + `Piper TTS`); `.NET` SAPI5 fallback | `VoicePipelineService` runs `small`/`base` multilingual `faster-whisper` (`language=None` / `en`/`hi` auto) + Piper ONNX (`hi_IN`/`en_IN`/`en_US`), falling back to `.NET` SAPI5 via IPC on Piper load failure. |
| **#7** | Tier 0 in `.NET`; Tier 1 Zero-LLM (UIA + WinRT OCR + OpenCV); Tier 2A `openvino-genai` primary + Ollama optional; Tier 2B off by default; `5 min` idle unload | Agent 03's OpenCV vision runs in Tier 1 (Zero-LLM) and post-action verification; Tier 2A calls route through Agent 04's `FrugalCascadeRouter`. |
| **#8** | `B = 25,000` tokens/task, `N = 10` CB, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15` | `LoopDetector` enforces `T_max = 15` (`N_max = 15`); `Tier2Client` performs `<= 1` semantic retry without tripping Agent 04's transport CB. |
| **#9** | Scoped mouse kill switch (`25 DIP / 100 ms` paused during HITL); Aho-Corasick redacts `[REDACTED_UNTRUSTED_INJECTION]`; sensitive windows block perception | `PromptSanitizer` replaces injection matches with `[REDACTED_UNTRUSTED_INJECTION]` + structured audit log; respects `FrameCaptureBlocked` flag from `.NET` sensitive-window guard. |
| **#10** | `windows-latest` CI runs unit/contract/static/SCA/SAST/replay gates; local Windows 11 runs Arc iGPU / audio hardware / soak tests | All perception/voice/LLM hardware adapters sit behind `Protocol` ports in `domain/ports.py` for deterministic mocking on `windows-latest`. |

---

## 2. High-Level Design (HLD)

### 2.1 Component Boundaries & Data Flow

```mermaid
flowchart LR
    subgraph DotNetHost[".NET 11 Host (Jarvis.Host.Windows)"]
        MMF["DXGI/WGC Shared MMF + FrameEvent.v1"]
        PipeServer["Named Pipe Server (WindowsJarvis.Control.v1)"]
        SAPI5["SAPI5 Fallback & WPF HITL Modal"]
    end

    subgraph PythonWorker["Python 3.13 Worker (src/python/jarvis_worker/)"]
        subgraph Adapters["adapters/"]
            MmfReader["MmfFrameReader (OpenCV)"]
            PipeClient["ProtobufPipeClient"]
            VoiceIn["SileroVAD + FasterWhisperAdapter"]
            VoiceOut["PiperTtsAdapter"]
            Guard["RegexPiiRedactor + AhoCorasickFilter"]
        end

        subgraph Application["application/"]
            VisionSvc["VisionPerceptionService"]
            VoiceSvc["VoicePipelineService"]
            Tier2Cli["Tier2Client (1 Semantic Retry)"]
            LoopDet["LoopDetector (SHA-256)"]
        end

        subgraph Domain["domain/"]
            Models["ToolCallEnvelope / ActionModels (Pydantic v2)"]
            Ports["Protocol Ports (Router, Vision, Voice, Pipe)"]
        end
    end

    Router04["Agent 04: FrugalCascadeRouter (OpenVINO / Ollama)"]

    MMF -->|"EventWaitHandle + BGRx"| MmfReader
    MmfReader --> VisionSvc
    VoiceIn -->|"16kHz PCM -> Transcript"| Guard
    Guard -->|"[REDACTED]"| VoiceSvc
    VoiceSvc -->|"User Goal + Observation"| Tier2Cli
    VisionSvc -->|"MatchResult / RoiDiffResult"| Tier2Cli
    Tier2Cli -->|"ContextBundle"| Router04
    Router04 -->|"Raw JSON"| Tier2Cli
    Tier2Cli -->|"Validated ToolCallEnvelope"| LoopDet
    LoopDet -->|"ActionStep / Confirmation"| PipeClient
    PipeClient <-->|"Protobuf Frames"| PipeServer
    VoiceSvc -->|"TTS Chunks (20ms)"| VoiceOut
    VoiceOut -.->|"Fallback IPC"| SAPI5
```

### 2.2 IPC & MMF Contracts (Single Source of Truth)
- **Control Channel:** Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` carrying length-prefixed Protobuf messages defined in `schemas/ipc/jarvis_control.proto` (generated into `src/python/jarvis_worker/generated/`):
  - `WorkerCommand` (`.NET` → `Python`): `AnalyzeFrame`, `PlanAction`, `SynthesizeSpeech`, `CancelBargeIn`, `Shutdown`.
  - `WorkerEvent` (`Python` → `.NET`): `TranscriptReady`, `ToolCallProposed` (serialized canonical `ToolCallEnvelope`), `ActionVerified`, `LoopHalted`, `FallbackTtsRequested`, `WorkerHealth`.
- **Frame Channel:** Memory-Mapped File (`Local\WindowsJarvis.FrameBuffer.v1`) synchronized by `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`). Header contains `(width, height, stride, dpi_scale, monitor_origin_x, monitor_origin_y, blocked_sensitive_window: bool)`. When `blocked_sensitive_window` is `True`, `MmfFrameReader` returns `None` immediately without reading pixels.

### 2.3 Non-Functional Requirements & SLOs

| Metric | Target SLO | Enforcement Mechanism |
|:---|:---|:---|
| Tier-1 PII Redaction + Injection Scan | `< 1.0 ms` p99 (2,000 tokens) | Pre-compiled regex DFA + `pyahocorasick` automaton |
| `cv2.matchTemplate` (3 scales `[0.9, 1.0, 1.1]`) | `< 25 ms` p95 on 1080p ROI | Grayscale ROI crop + bounded 3-scale loop |
| `cv2.absdiff` Post-Action Verification | `< 10 ms` compute (+ tool settle) | `16px`-padded ROI grayscale diff (`threshold=15`) |
| Voice Barge-In Cancellation Latency | `< 25 ms` from VAD trigger | `asyncio.Event` checked before every `20 ms` PCM frame |
| `faster-whisper` Transcription (`small` INT8) | `< 450 ms` p95 for 3s utterance | Single-worker `ThreadPoolExecutor`, `beam_size=1`, `vad_filter=False` |
| Python Worker Idle RSS Memory | `<= 1.2 GB` (Piper + Whisper INT8) | Shared `INT8` weights; Tier 2A LLM unloaded by Agent 04 after `5 min` |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Package Layout (`src/python/jarvis_worker/`)

```text
src/python/jarvis_worker/
├── __init__.py
├── domain/
│   ├── __init__.py
│   ├── action_models.py        # Canonical 6-tool Pydantic v2 models (system-prompt-v1.md)
│   ├── perception_models.py    # MatchResult, RoiDiffResult, FrameEnvelope
│   ├── voice_models.py         # VadConfig, TranscriptResult, TtsRequest
│   ├── safety_models.py        # RedactionResult, LoopCheckResult, GuardrailDecision
│   ├── errors.py               # Typed domain exceptions (ActionVerificationError, StuckLoopError, etc.)
│   └── ports.py                # Typing Protocols (LlmRouterPort, ControlPipePort, FrameSourcePort)
├── application/
│   ├── __init__.py
│   ├── vision_service.py       # Bounded multi-scale cv2.matchTemplate + cv2.absdiff verifier
│   ├── voice_service.py        # Silero VAD -> faster-whisper -> Piper TTS + barge-in orchestration
│   ├── tier2_client.py         # ActionPlan JSON validation + max 1 semantic corrective retry
│   ├── loop_detector.py        # SHA-256 64-bit state+action hash (N_max=15, M=3, cycles>=2)
│   └── model_bootstrap.py      # First-run model download with SHA-256 digest verification
├── adapters/
│   ├── __init__.py
│   ├── opencv_matcher.py       # Concrete OpenCV perception primitives
│   ├── silero_vad_adapter.py   # 16kHz 512-sample streaming VAD + pre-roll ring buffer
│   ├── whisper_adapter.py      # Multilingual faster-whisper INT8 adapter (en/hi/Hinglish)
│   ├── piper_tts_adapter.py    # Piper ONNX streaming PCM adapter + SAPI5 fallback trigger
│   ├── guardrails_adapter.py   # <1ms compiled RegexPiiRedactor + AhoCorasickInjectionFilter
│   ├── mmf_frame_reader.py     # Windows MMF + EventWaitHandle frame reader
│   └── protobuf_pipe_client.py # Named Pipe client for \\.\pipe\WindowsJarvis.Control.v1
├── host/
│   ├── __init__.py
│   ├── telemetry.py            # OpenTelemetry tracer, metrics & PII-free structured logger
│   └── worker_main.py          # Asyncio entrypoint, signal handling, DI wiring
└── generated/                  # Protobuf Python stubs (excluded from lint/doc/clone gates)
```

---

### 3.2 Domain Models & Contracts (`domain/action_models.py` & `domain/perception_models.py`)

All models enforce `ConfigDict(extra="forbid", frozen=True)` and align 1:1 with `docs/prompts/system-prompt-v1.md` and Conflict #3.

```python
"""Canonical Pydantic v2 action models aligned to system-prompt-v1.md."""

from __future__ import annotations

from typing import Annotated, Literal, Optional, Union
from pydantic import BaseModel, ConfigDict, Field, model_validator

HotkeyName = Literal[
    "ctrl", "alt", "shift", "win", "enter", "esc", "tab", "backspace",
    "delete", "space", "up", "down", "left", "right",
    "f4", "c", "v", "x", "z", "a", "s", "r", "l",
]


class OpenAppArgs(BaseModel):
    """Arguments for launching or focusing a desktop application."""

    model_config = ConfigDict(extra="forbid", frozen=True)

    app_name: str = Field(..., min_length=1, max_length=128)
    args: list[str] = Field(default_factory=list, max_length=16)
    wait_ms: int = Field(default=500, ge=0, le=10000)


class ClickElementArgs(BaseModel):
    """Arguments for clicking a UI element using signed virtual-screen coordinates."""

    model_config = ConfigDict(extra="forbid", frozen=True)

    target_id: str = Field(..., min_length=1, max_length=128)
    button: Literal["left", "right", "double"] = "left"
    x: int = Field(..., ge=-32768, le=32767)
    y: int = Field(..., ge=-32768, le=32767)


class TypeTextArgs(BaseModel):
    """Arguments for typing text into an optional target element."""

    model_config = ConfigDict(extra="forbid", frozen=True)

    text: str = Field(..., max_length=2000)
    target_id: Optional[str] = Field(default=None, max_length=128)
    clear_first: bool = False
    submit_enter: bool = False


class HotkeyArgs(BaseModel):
    """Arguments for pressing a bounded keyboard shortcut chord."""

    model_config = ConfigDict(extra="forbid", frozen=True)

    keys: list[HotkeyName] = Field(..., min_length=1, max_length=4)


class WaitForChangeArgs(BaseModel):
    """Arguments for waiting on a visual pixel delta in a screen region."""

    model_config = ConfigDict(extra="forbid", frozen=True)

    region: Literal["active_window", "full_screen"] = "active_window"
    timeout_ms: int = Field(default=2000, ge=500, le=15000)
    min_delta: float = Field(default=0.05, ge=0.01, le=1.0)


class DoneArgs(BaseModel):
    """Arguments signaling task completion or failure."""

    model_config = ConfigDict(extra="forbid", frozen=True)

    summary: str = Field(..., min_length=1, max_length=512)
    success: bool


ToolArgs = Union[
    OpenAppArgs,
    ClickElementArgs,
    TypeTextArgs,
    HotkeyArgs,
    WaitForChangeArgs,
    DoneArgs,
]


class ToolCallEnvelope(BaseModel):
    """Canonical outer JSON envelope emitted by Tier 2 LLM planners."""

    model_config = ConfigDict(extra="forbid", frozen=True)

    tool: Literal[
        "open_app",
        "click_element",
        "type_text",
        "hotkey",
        "wait_for_change",
        "done",
    ]
    args: dict[str, object]
    confidence: float = Field(..., ge=0.0, le=1.0)
    reason: str = Field(..., min_length=1, max_length=256)
    requires_confirmation: bool = False

    @model_validator(mode="after")
    def validate_tool_args_contract(self) -> ToolCallEnvelope:
        """Validate that the untyped args dictionary satisfies the named tool schema.

        Returns:
            The validated ToolCallEnvelope instance.

        Raises:
            ValueError: If args fail schema validation for the specified tool.
        """
        schema_map: dict[str, type[BaseModel]] = {
            "open_app": OpenAppArgs,
            "click_element": ClickElementArgs,
            "type_text": TypeTextArgs,
            "hotkey": HotkeyArgs,
            "wait_for_change": WaitForChangeArgs,
            "done": DoneArgs,
        }
        schema_cls = schema_map[self.tool]
        schema_cls.model_validate(self.args)
        return self

    def parse_typed_args(self) -> ToolArgs:
        """Parse and return the strongly-typed Pydantic args model for this tool call.

        Returns:
            The concrete ToolArgs model instance matching self.tool.
        """
        schema_map: dict[str, type[BaseModel]] = {
            "open_app": OpenAppArgs,
            "click_element": ClickElementArgs,
            "type_text": TypeTextArgs,
            "hotkey": HotkeyArgs,
            "wait_for_change": WaitForChangeArgs,
            "done": DoneArgs,
        }
        return schema_map[self.tool].model_validate(self.args)  # type: ignore[return-value]
```

```python
"""Perception domain models for template matching and ROI frame-diff verification."""

from __future__ import annotations

from dataclasses import dataclass
from typing import Optional


@dataclass(frozen=True, slots=True)
class MatchResult:
    """Result of bounded multi-scale OpenCV template matching."""

    found: bool
    confidence: float
    center_x: Optional[int]
    center_y: Optional[int]
    matched_scale: float


@dataclass(frozen=True, slots=True)
class RoiDiffResult:
    """Result of post-action cv2.absdiff ROI pixel change verification."""

    changed_ratio: float
    is_noop: bool
    attempts: int
    settle_ms: int
```

---

### 3.3 Vision Perception & Verification (`application/vision_service.py`)

- **Multi-scale `matchTemplate`:** Converts ROI and template to grayscale, evaluates `S = (0.9, 1.0, 1.1)` using `cv2.INTER_AREA` (`s < 1.0`) or `cv2.INTER_LINEAR` (`s >= 1.0`), runs `cv2.TM_CCOEFF_NORMED`, and accepts iff `max_val >= 0.85`.
- **Signed Multi-Monitor Coordinates:** Translates ROI-local `(cx, cy)` by adding `(roi_origin_x, roi_origin_y)` which may be negative on secondary monitors left/above primary.
- **Configurable Post-Action Settle Delay:** `150 ms` for `click_element`, `type_text`, `hotkey`; `500–1000 ms` (or `OpenAppArgs.wait_ms`) for `open_app`.
- **No-Op Retry:** If `changed_ratio < 0.005` (`0.5%` thresholded at pixel delta `> 15`), retries up to `max_retries = 2` (re-focus + re-match on retry 1, `+2px` offset on retry 2) before raising `ActionVerificationError`.

```python
"""OpenCV multi-scale template matching and post-action ROI diff verification."""

from __future__ import annotations

import asyncio
from typing import Awaitable, Callable
import cv2
import numpy as np

from jarvis_worker.domain.errors import ActionVerificationError
from jarvis_worker.domain.perception_models import MatchResult, RoiDiffResult

SETTLE_MS_BY_TOOL: dict[str, int] = {
    "click_element": 150,
    "type_text": 150,
    "hotkey": 150,
    "open_app": 750,
}


class VisionPerceptionService:
    """Provides bounded multi-scale template matching and post-action ROI verification."""

    SCALES: tuple[float, ...] = (0.9, 1.0, 1.1)
    MATCH_THRESHOLD: float = 0.85
    DIFF_PIXEL_THRESHOLD: int = 15
    MIN_CHANGED_RATIO: float = 0.005
    ROI_PADDING_PX: int = 16
    MAX_RETRIES: int = 2

    def match_template(
        self,
        roi_bgr: np.ndarray,
        template_bgr: np.ndarray,
        roi_origin_x: int = 0,
        roi_origin_y: int = 0,
    ) -> MatchResult:
        """Locate template inside roi_bgr across bounded DPI scale factors.

        Args:
            roi_bgr: Captured BGR image region from the shared MMF buffer.
            template_bgr: Target BGR template image.
            roi_origin_x: Signed virtual-screen X origin of roi_bgr.
            roi_origin_y: Signed virtual-screen Y origin of roi_bgr.

        Returns:
            MatchResult indicating whether confidence >= 0.85 and virtual-screen center.
        """
        roi_gray = cv2.cvtColor(roi_bgr, cv2.COLOR_BGR2GRAY)
        tpl_gray = cv2.cvtColor(template_bgr, cv2.COLOR_BGR2GRAY)
        tpl_h, tpl_w = tpl_gray.shape[:2]
        roi_h, roi_w = roi_gray.shape[:2]

        best_val = -1.0
        best_loc = (0, 0)
        best_size = (tpl_w, tpl_h)
        best_scale = 1.0

        for scale in self.SCALES:
            scaled_w = max(1, int(tpl_w * scale))
            scaled_h = max(1, int(tpl_h * scale))
            if scaled_w > roi_w or scaled_h > roi_h:
                continue
            interp = cv2.INTER_AREA if scale < 1.0 else cv2.INTER_LINEAR
            tpl_scaled = cv2.resize(tpl_gray, (scaled_w, scaled_h), interpolation=interp)
            res = cv2.matchTemplate(roi_gray, tpl_scaled, cv2.TM_CCOEFF_NORMED)
            _, max_val, _, max_loc = cv2.minMaxLoc(res)
            if max_val > best_val:
                best_val = float(max_val)
                best_loc = max_loc
                best_size = (scaled_w, scaled_h)
                best_scale = scale

        if best_val < self.MATCH_THRESHOLD:
            return MatchResult(
                found=False,
                confidence=max(0.0, best_val),
                center_x=None,
                center_y=None,
                matched_scale=best_scale,
            )

        center_x = roi_origin_x + best_loc[0] + (best_size[0] // 2)
        center_y = roi_origin_y + best_loc[1] + (best_size[1] // 2)
        return MatchResult(
            found=True,
            confidence=best_val,
            center_x=center_x,
            center_y=center_y,
            matched_scale=best_scale,
        )

    async def verify_post_action(
        self,
        tool_name: str,
        capture_roi_fn: Callable[[], np.ndarray],
        dispatch_fn: Callable[[int], Awaitable[None]],
        custom_settle_ms: int | None = None,
    ) -> RoiDiffResult:
        """Verify UI state change after action execution using cv2.absdiff.

        Args:
            tool_name: Canonical tool name determining default settle delay.
            capture_roi_fn: Synchronous callable returning padded BGR ROI.
            dispatch_fn: Async callable executing the UI action for attempt index (0..2).
            custom_settle_ms: Optional override for post-action settle duration.

        Returns:
            RoiDiffResult with measured pixel change ratio and attempt count.

        Raises:
            ActionVerificationError: If changed_ratio remains < 0.005 after MAX_RETRIES.
        """
        settle_ms = custom_settle_ms if custom_settle_ms is not None else SETTLE_MS_BY_TOOL.get(tool_name, 150)

        for attempt in range(self.MAX_RETRIES + 1):
            before_gray = cv2.cvtColor(capture_roi_fn(), cv2.COLOR_BGR2GRAY)
            await dispatch_fn(attempt)
            await asyncio.sleep(settle_ms / 1000.0)
            after_gray = cv2.cvtColor(capture_roi_fn(), cv2.COLOR_BGR2GRAY)

            diff = cv2.absdiff(before_gray, after_gray)
            _, mask = cv2.threshold(diff, self.DIFF_PIXEL_THRESHOLD, 255, cv2.THRESH_BINARY)
            total_pixels = mask.shape[0] * mask.shape[1]
            changed_ratio = float(cv2.countNonZero(mask)) / float(max(1, total_pixels))

            if changed_ratio >= self.MIN_CHANGED_RATIO:
                return RoiDiffResult(
                    changed_ratio=changed_ratio,
                    is_noop=False,
                    attempts=attempt + 1,
                    settle_ms=settle_ms,
                )

        raise ActionVerificationError(
            f"NO-OP detected for tool '{tool_name}' after {self.MAX_RETRIES + 1} attempts."
        )
```

---

### 3.4 Multilingual Voice Pipeline & Barge-In (`application/voice_service.py` & Adapters)

- **Silero VAD (`adapters/silero_vad_adapter.py`):** `16,000 Hz` mono `int16` PCM, `512`-sample frames (`32 ms`), `speech_prob_threshold = 0.50`, `min_speech_ms = 160`, `min_silence_ms = 480`, `250 ms` pre-roll ring buffer. While TTS is active, `speech_prob >= 0.65` for `2` consecutive frames (`64 ms`) triggers `barge_in_event.set()`.
- **`faster-whisper` (`adapters/whisper_adapter.py`):** Multilingual `small` (or `base` on constrained RAM) `INT8` quantized model (never `.en`-only), supporting English, Hindi (`hi`), and Hinglish (`hi-Latn`/`en-IN`). Runs in a bounded single-worker `ThreadPoolExecutor` via `asyncio.to_thread` with `beam_size=1, best_of=1, temperature=0.0, vad_filter=False, condition_on_previous_text=False`. Gates hallucinations with `no_speech_prob < 0.60`.
- **Piper TTS + `.NET` SAPI5 Fallback (`adapters/piper_tts_adapter.py`):** Streams `20 ms` PCM chunks from local Piper ONNX (`en_IN`/`hi_IN`/`en_US`), checking `barge_in_event.is_set()` before every frame write (`< 25 ms` abort). If Piper ONNX fails to initialize, emits `FallbackTtsRequested` over Named Pipe to `.NET 11` SAPI5 (`hi-IN` → `en-IN` → `en-US`).
- **First-Run Model Bootstrap (`application/model_bootstrap.py`):** Downloads missing Silero VAD, `faster-whisper`, and Piper ONNX artifacts on first run and verifies SHA-256 checksums before loading.

```python
"""Async voice pipeline orchestrating Silero VAD, faster-whisper, Piper TTS, and barge-in."""

from __future__ import annotations

import asyncio
from concurrent.futures import ThreadPoolExecutor
from typing import AsyncIterator

from jarvis_worker.domain.ports import (
    ControlPipePort,
    GuardrailPort,
    PiperTtsPort,
    SileroVadPort,
    WhisperSttPort,
)
from jarvis_worker.domain.voice_models import TranscriptResult


class VoicePipelineService:
    """Coordinates streaming speech capture, multilingual transcription, and barge-in TTS."""

    def __init__(
        self,
        vad: SileroVadPort,
        stt: WhisperSttPort,
        tts: PiperTtsPort,
        guardrails: GuardrailPort,
        pipe: ControlPipePort,
    ) -> None:
        """Initialize VoicePipelineService with injected hardware and IPC ports."""
        self._vad = vad
        self._stt = stt
        self._tts = tts
        self._guardrails = guardrails
        self._pipe = pipe
        self._barge_in_event = asyncio.Event()
        self._stt_executor = ThreadPoolExecutor(max_workers=1, thread_name_prefix="whisper-stt")

    async def stream_transcripts(self, pcm_frames: AsyncIterator[bytes]) -> AsyncIterator[TranscriptResult]:
        """Consume 32ms 16kHz PCM frames, trigger barge-in on speech, and yield sanitized transcripts.

        Args:
            pcm_frames: Async iterator of 512-sample int16 mono PCM frames.

        Yields:
            Sanitized TranscriptResult objects gated by Silero VAD and no_speech_prob < 0.60.
        """
        async for frame in pcm_frames:
            prob = self._vad.compute_speech_prob(frame)
            if self._tts.is_speaking() and self._vad.check_barge_in(prob):
                self._barge_in_event.set()
                await self._tts.cancel()

            utterance_pcm = self._vad.push_frame(frame, prob)
            if utterance_pcm is None:
                continue

            loop = asyncio.get_running_loop()
            raw_result = await loop.run_in_executor(
                self._stt_executor,
                self._stt.transcribe,
                utterance_pcm,
            )
            if raw_result.no_speech_prob >= 0.60 or not raw_result.text.strip():
                continue

            redacted = self._guardrails.redact_pii(raw_result.text, source="voice")
            sanitized = self._guardrails.filter_injection(redacted.sanitized_text)
            yield TranscriptResult(
                text=sanitized,
                language=raw_result.language,
                no_speech_prob=raw_result.no_speech_prob,
            )

    async def speak(self, text: str, locale: str = "en-IN") -> None:
        """Synthesize speech via Piper TTS with <25ms barge-in, falling back to .NET SAPI5.

        Args:
            text: Safe output text to speak.
            locale: BCP-47 locale tag (en-IN, hi-IN, en-US).
        """
        self._barge_in_event.clear()
        try:
            await self._tts.speak_streamed(text, locale, self._barge_in_event)
        except RuntimeError:
            await self._pipe.request_sapi5_fallback(text=text, locale=locale)

    def close(self) -> None:
        """Release the bounded STT thread pool executor."""
        self._stt_executor.shutdown(wait=False)
```

---

### 3.5 `Tier2Client` & Stuck-Loop Detector (`application/tier2_client.py` & `application/loop_detector.py`)

- **`Tier2Client` Boundary (Conflict #8 & Doubt #3):** Never opens `httpx.AsyncClient` or manages circuit breakers directly. Calls Agent 04's `LlmRouterPort.complete(context_bundle)` and validates the returned JSON against `ToolCallEnvelope.model_validate_json()`. On `ValidationError`, issues at most `1` semantic corrective re-prompt containing the Pydantic error summary; if it fails again, raises `SchemaValidationError` without counting as a transport failure.
- **`LoopDetector`:** Computes 64-bit `SHA-256` prefix over `(roi_phash, tool, canonical_args_json)`. Enforces `N_max = 15`, `M = 3` identical consecutive actions, and `>= 2` consecutive revisits to `visited_hashes`.

```python
"""Tier-2 structured action client delegating transport/CB to Agent 04 FrugalCascadeRouter."""

from __future__ import annotations

from pydantic import ValidationError

from jarvis_worker.domain.action_models import ToolCallEnvelope
from jarvis_worker.domain.errors import SchemaValidationError
from jarvis_worker.domain.ports import LlmRouterPort


class Tier2Client:
    """Validates Tier-2 LLM outputs against ToolCallEnvelope with at most 1 corrective retry."""

    MAX_SEMANTIC_RETRIES: int = 1

    def __init__(self, router: LlmRouterPort) -> None:
        """Initialize Tier2Client with Agent 04's FrugalCascadeRouter port."""
        self._router = router

    async def plan_next_action(self, context_bundle_json: str) -> ToolCallEnvelope:
        """Request a single structured tool decision and validate against system-prompt-v1 schema.

        Args:
            context_bundle_json: Token-budgeted ContextBundle JSON from Agent 05.

        Returns:
            Validated ToolCallEnvelope matching the 6-tool catalog.

        Raises:
            SchemaValidationError: If validation fails after MAX_SEMANTIC_RETRIES.
        """
        raw_response = await self._router.generate(context_bundle_json)
        try:
            return ToolCallEnvelope.model_validate_json(raw_response)
        except ValidationError as exc:
            if self.MAX_SEMANTIC_RETRIES < 1:
                raise SchemaValidationError(str(exc)) from exc
            corrective_payload = (
                f"{context_bundle_json}\n"
                f"<schema_correction_error>{exc.errors(include_url=False)}</schema_correction_error>"
            )
            retry_response = await self._router.generate(corrective_payload)
            try:
                return ToolCallEnvelope.model_validate_json(retry_response)
            except ValidationError as retry_exc:
                raise SchemaValidationError(
                    f"Tier2 output failed schema validation after corrective retry: {retry_exc}"
                ) from retry_exc
```

```python
"""Deterministic 64-bit state+action loop detector enforcing T_max=15 and M=3."""

from __future__ import annotations

from collections import deque
import hashlib
import json

from jarvis_worker.domain.action_models import ToolCallEnvelope
from jarvis_worker.domain.errors import StuckLoopError


class LoopDetector:
    """Detects repetitive or cyclic desktop automation loops using 64-bit state+action hashes."""

    MAX_STEPS: int = 15
    IDENTICAL_WINDOW: int = 3
    MAX_CYCLE_REVISITS: int = 2

    def __init__(self) -> None:
        """Initialize per-task step counters and visited hash state."""
        self._step_count: int = 0
        self._recent_actions: deque[str] = deque(maxlen=self.IDENTICAL_WINDOW)
        self._visited_hashes: set[str] = set()
        self._consecutive_revisits: int = 0

    def record_and_check(self, roi_phash: str, envelope: ToolCallEnvelope) -> str:
        """Record the proposed step and raise StuckLoopError if any termination rule triggers.

        Args:
            roi_phash: Perceptual hash string of the current target ROI.
            envelope: Validated ToolCallEnvelope about to be dispatched.

        Returns:
            The 16-hex-character (64-bit) state+action hash.

        Raises:
            StuckLoopError: If MAX_STEPS, IDENTICAL_WINDOW, or MAX_CYCLE_REVISITS is exceeded.
        """
        self._step_count += 1
        if self._step_count > self.MAX_STEPS:
            raise StuckLoopError(f"Exceeded hard step cap N_max={self.MAX_STEPS}.")

        canonical_args = json.dumps(envelope.args, sort_keys=True, separators=(",", ":"))
        action_sig = f"{envelope.tool}:{canonical_args}"
        self._recent_actions.append(action_sig)
        if (
            len(self._recent_actions) == self.IDENTICAL_WINDOW
            and len(set(self._recent_actions)) == 1
        ):
            raise StuckLoopError(
                f"Identical action repeated {self.IDENTICAL_WINDOW} consecutive times: {envelope.tool}."
            )

        state_action_hash = hashlib.sha256(f"{roi_phash}:{action_sig}".encode("utf-8")).hexdigest()[:16]
        if state_action_hash in self._visited_hashes:
            self._consecutive_revisits += 1
            if self._consecutive_revisits >= self.MAX_CYCLE_REVISITS:
                raise StuckLoopError(
                    f"Cyclic state revisit detected ({self._consecutive_revisits} consecutive cycles)."
                )
        else:
            self._visited_hashes.add(state_action_hash)
            self._consecutive_revisits = 0

        return state_action_hash
```

---

### 3.6 `<1ms` Guardrails, Error Handling & OpenTelemetry

- **`adapters/guardrails_adapter.py`:**
  - `RegexPiiRedactor`: Pre-compiled regexes for Email, `+91`/US Phone, Aadhaar (`\b\d{4}\s?\d{4}\s?\d{4}\b`), PAN (`[A-Z]{5}\d{4}[A-Z]`), Credit Card (Luhn-verified), API tokens (`sk-`, `ghp_`, `AIza`), and Windows user paths (`C:\\Users\\[^\\]+`), replacing in-place with typed placeholders (`[EMAIL]`, `[AADHAAR]`, etc.). Emits only `{timestamp, session_id, pii_type, source}` to OTel — **never** raw PII.
  - `AhoCorasickInjectionFilter`: Built via `pyahocorasick.Automaton` at startup; replaces matched instruction-override phrases in untrusted OCR/UIA or voice strings with `[REDACTED_UNTRUSTED_INJECTION]` (Conflict #9) and logs an OTel security event.
- **Error Handling & OTel (`host/telemetry.py`):**
  - OpenTelemetry spans: `jarvis.voice.vad_stt`, `jarvis.vision.match_template`, `jarvis.vision.verify_roi`, `jarvis.tier2.validate`, `jarvis.safety.loop_check`.
  - Metrics: `jarvis_pii_redaction_duration_ms` (histogram), `jarvis_vision_noop_retries_total` (counter), `jarvis_voice_barge_in_latency_ms` (histogram), `jarvis_tier2_schema_retries_total` (counter).
  - Typed exceptions (`ActionVerificationError`, `SchemaValidationError`, `StuckLoopError`, `SensitiveWindowBlockedError`) map cleanly to Protobuf `WorkerEvent.error_code` so `.NET 11` `TaskSaga` transitions deterministically without crashing the worker process.

---

### 3.7 Triad Test Strategy (`tests/python/`)

All tests run on `windows-latest` CI using mocked `Protocol` ports (Conflict #10), while hardware-dependent tests (`SileroVAD` live mic, `Intel Arc` OpenVINO, `MMF` DXGI) are tagged `@pytest.mark.hardware` for local Windows 11 execution.

| Category | Target Module | Test Cases |
|:---|:---|:---|
| **Positive** | `action_models.py` | Valid JSON for all 6 canonical tools (`open_app`, `click_element` with negative multi-monitor `x=-1920`, `type_text`, `hotkey` with `f4`/`c`/`v`, `wait_for_change`, `done`). |
| **Positive** | `vision_service.py` | Synthetic BGR image scaled at `0.9x`, `1.0x`, `1.1x` matches with `confidence >= 0.85`; `absdiff` detects `>= 0.5%` pixel change in 1 attempt. |
| **Positive** | `guardrails_adapter.py` | Redacts Email/Aadhaar/PAN/UserPath in `< 1.0 ms` on 2,000-token input; replaces injection phrase with `[REDACTED_UNTRUSTED_INJECTION]`. |
| **Negative** | `action_models.py` & `tier2_client.py` | Rejects legacy `click`/`double_click`/`scroll`/`abort` tools, `extra` fields, out-of-range `x < -32768`, and raises `SchemaValidationError` after 1 failed corrective retry. |
| **Negative** | `vision_service.py` | Raises `ActionVerificationError` after `MAX_RETRIES = 2` when `before_roi == after_roi` (`changed_ratio == 0.0`). |
| **Negative** | `loop_detector.py` | Raises `StuckLoopError` on step `16` (`N_max = 15`), on `3` identical consecutive actions (`M = 3`), and on `2` consecutive cycle revisits. |
| **Edge-Case** | `voice_service.py` | Triggers `barge_in_event` within `< 25 ms` during active TTS; drops Whisper outputs with `no_speech_prob >= 0.60`; routes to `.NET` SAPI5 fallback when Piper raises `RuntimeError`. |
| **Edge-Case** | `vision_service.py` | Skips scale `1.1` gracefully when scaled template exceeds ROI dimensions; honors `blocked_sensitive_window=True` by returning `None` from `MmfFrameReader`. |
