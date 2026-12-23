# Windows Jarvis — AI Engineer Implementation Plan (`03-ai-engineer-plan.md`)

**Agent:** `ai-engineer`
**Skills Read & Cited:**
- `agents/ai-engineer/agent.md`
- `skills/ai-agents-core/SKILL.md`
- `skills/guardrails-core/SKILL.md`
- `skills/llm-safety-core/SKILL.md`

**Target Environment:** Windows 11, Python 3.13, .NET 11 host bridge, 15.4 GB RAM, Intel Arc iGPU (OpenVINO / ONNX Runtime).
**Scope Boundary:** Perception/vision matching (`cv2`), voice I/O (Silero VAD + `faster-whisper` + Piper/SAPI5 barge-in), async `Tier2Client` with Pydantic v2 `ActionPlan`, agent stuck-loop detection, and `<1ms` PII redaction + input/output guardrails. (Model routing/cascade policies and context-token budgeting are out of scope and owned by `04` and `05`.)

---

## 1. Architecture Overview

```
[Mic 16kHz PCM] ─▶ Silero VAD ─▶ faster-whisper (INT8/OpenVINO) ─▶ Tier-1 Guardrails (<1ms PII + Injection)
                                                                            │
[Screen Capture] ─▶ cv2.matchTemplate (0.9x/1.0x/1.1x, >=0.85)              ▼
                         │                                      Async Tier2Client ─▶ ActionPlan (Pydantic v2)
                         ▼                                                          │
[Post-Action 150ms] ─▶ cv2.absdiff ROI (<0.5% => no-op retry, max=2) ◀── Stuck-Loop Hash Check
                                                                                    │
                                                        Output Guardrails ──▶ Piper / SAPI5 TTS (Barge-In)
```

---

## 2. Vision Grounding & Post-Action Verification

### 2.1 Bounded Multi-Scale `cv2.matchTemplate`
- **Algorithm:**
  1. Convert captured screen/ROI and template `T` to `GRAY` (`cv2.cvtColor(..., cv2.COLOR_BGR2GRAY)`).
  2. Evaluate bounded scale factors `S = [0.9, 1.0, 1.1]` (handles Windows DPI fractional scaling 100%–125% without unbounded pyramid cost).
  3. For each `s in S`, resize `T` to `(int(w*s), int(h*s))` using `cv2.INTER_AREA` (downscale) or `cv2.INTER_LINEAR` (upscale). Skip if scaled template exceeds ROI dimensions.
  4. Run `res = cv2.matchTemplate(roi_gray, t_scaled, cv2.TM_CCOEFF_NORMED)`.
  5. Extract `(min_val, max_val, min_loc, max_loc) = cv2.minMaxLoc(res)`.
  6. Select `best = argmax_{s in S} max_val_s`.
- **Threshold & Acceptance:** Accept match iff `best.max_val >= 0.85`. Return center `(x + tw//2, y + th//2)` in screen coordinates. If `< 0.85`, return `MatchResult(found=False, confidence=best.max_val)` and escalate to UIA/VLM fallback.

### 2.2 `cv2.absdiff` ROI Verification (`150ms` Settle, `<0.5%` No-Op Retry)
- **Algorithm:**
  1. Capture `before_roi` (grayscale) around target bounding box `(x, y, w, h)` padded by `16px` before dispatching `.NET` UI input.
  2. Execute action, then `await asyncio.sleep(0.150)` (`150ms` post-action UI settle).
  3. Capture `after_roi` over identical coordinates.
  4. Compute `diff = cv2.absdiff(before_roi, after_roi)`.
  5. Threshold pixel noise: `_, mask = cv2.threshold(diff, 15, 255, cv2.THRESH_BINARY)`.
  6. Compute `changed_ratio = cv2.countNonZero(mask) / (mask.shape[0] * mask.shape[1])`.
- **Decision Rule:**
  - If `changed_ratio < 0.005` (`< 0.5%`): classify as **NO-OP** (click missed, window unfocused, or UI lagged).
  - Retry up to `max_retries = 2` (total 3 attempts). On retry 1: re-focus window + re-run `matchTemplate`. On retry 2: offset click by `+2px` / fallback coordinate. If still `< 0.005`, emit `ActionVerificationError(reason="noop_after_max_retries")`.

---

## 3. Voice Pipeline: Silero VAD + `faster-whisper` + Barge-In TTS

### 3.1 Silero VAD (Streaming Capture)
- **Config:** `16,000 Hz` mono `int16` PCM, `512`-sample frames (`32 ms`).
- **Parameters:** `speech_prob_threshold = 0.50`, `min_speech_ms = 160`, `min_silence_ms = 480`, `pre_roll_ms = 250` (ring buffer).
- **Barge-In Trigger:** While TTS is speaking, Silero VAD runs continuously on mic input. If `speech_prob >= 0.65` for `2` consecutive frames (`64 ms`), immediately set `barge_in_event.set()` to cancel active TTS audio stream and flush buffer.

### 3.2 `faster-whisper` (Intel Arc iGPU / `INT8` / OpenVINO)
- **Model:** `distil-small.en` or `small` quantized to `INT8` (fits comfortably in 15.4 GB shared RAM; OpenVINO/CTranslate2 CPU/iGPU backend).
- **Inference Config:** `beam_size=1`, `best_of=1`, `temperature=0.0`, `vad_filter=False` (already gated by Silero VAD), `condition_on_previous_text=False`.
- **Execution:** Run inside `asyncio.to_thread` with a bounded single-worker `ThreadPoolExecutor` so the event loop never blocks.

### 3.3 Piper TTS + SAPI5 Fallback with Barge-In
- **Primary:** Local Piper ONNX voice (`en_US-lessac-medium.onnx`, ~150 MB RAM), streaming PCM chunks to `sounddevice`/`winsound` in `20 ms` frames. Check `barge_in_event.is_set()` before every frame write; abort cleanly in `< 25 ms`.
- **Fallback:** Windows SAPI5 (`pyttsx3` / WinRT `SpeechSynthesizer` via .NET 11 bridge) if Piper ONNX fails to load; supports `SpeakAsyncCancelAll()` on `barge_in_event`.

---

## 4. Pydantic v2 `ActionPlan` & Async `Tier2Client`

```python
from typing import Literal, Optional
from pydantic import BaseModel, ConfigDict, Field, field_validator
import httpx

class ActionStep(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True)

    step_id: str = Field(..., min_length=1, max_length=64)
    tool: Literal["click", "double_click", "type_text", "hotkey", "scroll", "wait", "abort"]
    x: Optional[int] = Field(default=None, ge=0, le=7680)
    y: Optional[int] = Field(default=None, ge=0, le=4320)
    text: Optional[str] = Field(default=None, max_length=2000)
    keys: Optional[list[str]] = Field(default=None, max_length=5)
    roi_bbox: Optional[tuple[int, int, int, int]] = None
    idempotency_key: str = Field(..., min_length=8, max_length=64)
    requires_confirmation: bool = False

    @field_validator("x", "y")
    @classmethod
    def validate_coords_for_pointer(cls, v, info):
        if info.data.get("tool") in {"click", "double_click"} and v is None:
            raise ValueError("Pointer action requires x and y coordinates")
        return v

class ActionPlan(BaseModel):
    model_config = ConfigDict(extra="forbid")

    plan_id: str
    intent_summary: str = Field(..., max_length=256)
    confidence: float = Field(..., ge=0.0, le=1.0)
    steps: list[ActionStep] = Field(..., min_length=1, max_length=8)
    is_destructive: bool = False
```

- **Async `Tier2Client`:**
  - Uses `httpx.AsyncClient(timeout=httpx.Timeout(connect=0.5, read=3.0, write=0.5, pool=0.5))`.
  - Validates response against `ActionPlan.model_validate_json(raw)`.
  - On `ValidationError`: corrective retry (`max=2`) appending the exact Pydantic error message.
  - Uses `asyncio.Semaphore(1)` on local iGPU inference to prevent OOM/thrashing on 15.4 GB RAM.

---

## 5. Stuck-Loop Hash Check (`ai-agents-core` M3)

- **State+Action Hash:**
  `h_t = hashlib.sha256(f"{roi_phash}:{step.tool}:{step.x}:{step.y}:{step.text}".encode()).hexdigest()[:16]` (64-bit space `|H| = 2^64`).
  By birthday paradox (`P(collision) = 1 - e^{-n^2/(2|H|)}`), collision probability over `n = 10^4` steps is `< 10^{-11}`.
- **Termination & Cycle Rules:**
  1. **Hard iteration cap:** `N_max = 15` steps per user goal.
  2. **Identical action window:** If last `M = 3` steps share identical `(step.tool, step.x, step.y, step.text)` -> break immediately.
  3. **Cyclic state revisit:** Maintain `visited_hashes: set[str]` for current task. If `h_t in visited_hashes` for `>= 2` consecutive cycles -> halt and escalate to user.
  4. **Destructive action gate:** If `step.requires_confirmation` or `plan.is_destructive` -> pause loop and require explicit voice/UI confirmation.

---

## 6. `<1ms` PII Redaction & Multi-Layer Guardrails

### 6.1 Tier-1 `<1ms` Input Redaction & Injection Filter (`guardrails-core` M6)
- **Compiled Regex / DFA Engine (< 0.5 ms on 2,000-token input):**
  - PII patterns: Email, Phone (`+91`/US), SSN, Aadhaar (`\b\d{4}\s?\d{4}\s?\d{4}\b`), PAN (`[A-Z]{5}\d{4}[A-Z]`), Credit Card (Luhn-checked), Bearer/API keys (`sk-`, `ghp_`, `AIza`), Windows user profile paths (`C:\\Users\\[^\\]+`).
  - Redaction: Replace in-place with typed placeholders (`[EMAIL]`, `[PHONE]`, `[AADHAAR]`, `[USER_PATH]`).
  - Audit rule (`llm-safety-core`): Log `{timestamp, session_id, pii_type, field}` — **NEVER** log raw PII.
- **Prompt Injection Pre-Filter (< 0.3 ms):**
  - Compiled Aho-Corasick / regex scan for instruction overrides in both voice transcripts and untrusted UIA/OCR text.

### 6.2 Calibration, Multi-Label Bonferroni & Asymmetric Thresholds (`guardrails-core` M1–M5, `llm-safety-core` M1–M4)
- **Recall-Weighted Tuning:** Use `F2` (`β = 2`) for safety/injection classifiers subject to `FPR(θ) <= 0.01`.
- **Bonferroni Correction:** For `K = 6` local safety categories, set per-category target `α_i = α / K = 0.05 / 6 = 0.0083` to prevent `1 - (1-0.05)^6 = 26.5%` compounded false-block rate.
- **Confidence Calibration:** Apply Platt scaling `σ(a * logit + b)`; track `ECE = Σ_m (|B_m|/n)|acc(B_m) - conf(B_m)|` weekly.

---

## 7. Edge Cases & Implementation Checklist

- **Edge Cases:**
  - Multi-monitor negative coordinates (`x < 0` on secondary display left of primary): normalize to monitor-relative coords.
  - High-contrast / Dark Mode UI shift: maintain dual templates or edge-map (`cv2.Canny`) fallback.
  - Whisper hallucination on silence: enforce Silero VAD energy + `no_speech_prob < 0.6` gate.
- **Checklist:**
  - [ ] Implement `TemplateMatcher` (`TM_CCOEFF_NORMED >= 0.85`, scales `[0.9, 1.0, 1.1]`).
  - [ ] Implement `RoiVerifier` (`150ms` sleep, `absdiff`, `<0.5%` no-op retry `max=2`).
  - [ ] Wire `SileroVAD` (`16kHz`, `512` samples) + `faster-whisper` (`INT8`/OpenVINO) + `PiperTTS`/`SAPI5` with `barge_in_event`.
  - [ ] Implement `ActionPlan` / `ActionStep` Pydantic v2 schemas + async `Tier2Client` with corrective retry (`max=2`).
  - [ ] Implement `LoopDetector` (`SHA-256` 64-bit state+action hash, `M=3` identical limit, `N_max=15`).
  - [ ] Implement `<1ms` compiled `PIIRedactor` + Tier-1 injection scanner + output `ActionPlan` safety gate.
