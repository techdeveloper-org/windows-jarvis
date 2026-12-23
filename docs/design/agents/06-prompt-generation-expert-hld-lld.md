# Agent 06 HLD & LLD: `prompt-generation-expert`

> **Agent:** `06` — `prompt-generation-expert`  
> **Runtime Domain:** `Python 3.13` (`src/python/jarvis_worker/application/prompts/` & `docs/prompts/`)  
> **Tier Scope:** Tier 2A Local LLM Escalation (`openvino-genai` primary: `Qwen2.5-3B-Instruct-int4-ov` / `Phi-3.5-mini-instruct-int4-ov`; optional `Ollama` adapter)  
> **Status:** Design Locked (All 10 Cross-Agent Conflicts & 4 Agent 06 Doubts Enforced)

---

## 1. Scope, Ownership & Locked Decisions Applied

Agent 06 owns the **static system prompt lifecycle, canonical 6-tool JSON Schema & outer envelope, XML data-boundary sanitization, decoding hyperparameter specification, tokenizer budget enforcement, raw-JSON output validation/grammar compilation, semantic prompt versioning, and statistical evaluation/optimization gates**. Execution loops, IPC transport, tool actuation, and OS watchdogs are out of scope (owned by Agents 01, 02, 03, 07, 08, 09).

### 1.1 Locked Decisions Enforced

| Conflict / Doubt ID | Locked Decision | Enforcement in Agent 06 |
| :--- | :--- | :--- |
| **Conflict #1 & #2** | Repo layout `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`), tests in `tests/python/`; IPC via Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` + Protobuf SSoT in `schemas/ipc/`. | Prompt components reside strictly under `src/python/jarvis_worker/application/prompts/` and `docs/prompts/`, consuming DTOs mapped from Protobuf without duplicating IPC schemas. |
| **Conflict #3 & Doubt #1, #2** | [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md) is the **Single Source of Truth (SSoT)** for the 6-tool catalog and outer JSON envelope `{"tool", "args", "confidence", "reason"}`. Signed multi-monitor coordinates `x, y ∈ [-32768, 32767]` and 23-key `hotkey` enum are locked. | `PromptSchemaRegistry` compiles JSON Schemas and Pydantic v2 models (`extra="forbid"`, `additionalProperties: false`) directly matching `system-prompt-v1.md`. No `fallback_coords`, `element_id`, or `status` drift permitted. |
| **Conflict #4** | `ContextBundle.system_tokens` ceiling is **`<= 600 tokens`** inside Agent 05's **`2,000`-token** total `ContextBundle` budget. | `StaticPromptBuilder` and `SystemPromptBudgetValidator` assert `token_count <= 600` using the active target model's native BPE tokenizer before prompt registration or runtime dispatch. |
| **Conflict #6** | Primary voice pipeline is Python (`Silero VAD + faster-whisper` INT8 multilingual `small`/`base` + `Piper TTS`) with `hi-Latn`/`hi-IN`/`en-IN` Hinglish support. | `<user_command>` accepts UTF-8 Hinglish/English intent strings; system prompt instructs deterministic mapping to canonical English tool names and concise `reason`. |
| **Conflict #7 & Doubt #4** | Tier 0 (`< 50 ms`, `.NET 11`) and Tier 1 (`50–300 ms`, Zero-LLM UIA/OCR/OpenCV) do not invoke prompts. Tier 2A uses `openvino-genai` (`Qwen2.5-3B-Instruct-int4-ov` / `Phi-3.5-mini-instruct-int4-ov`) on Intel Arc iGPU via **raw JSON text output** (not native API `tools` function-calling). Tier 2B Cloud is hard-disabled by default. | `DecodingProfile` pins `temperature = 0.1` (range `[0.0, 0.2]`) applied **before** `top_p = 0.90` nucleus truncation (never `top_k` alone), reserving `25%` of context window for `max_output_tokens`, and emits a single raw JSON object matching `{"tool","args","confidence","reason"}`. |
| **Conflict #8** | Task budget `B = 25,000` tokens/task, `T_max = 15`, CB window `N = 10`, `3` `HALF-OPEN` probes, `30s` max backoff. | Prompt layer keeps static overhead `<= 600` tokens so 15-turn sagas stay comfortably within `B = 25,000` tokens. |
| **Conflict #9 & Doubt #3** | Canonical XML delimiter is **`<untrusted_screen_data>`** (with optional `source="uia_ocr" turn="{t}"` attributes) alongside `<user_command>`. Agent 09's Aho-Corasick pre-filter redacts matched patterns to `[REDACTED_UNTRUSTED_INJECTION]`. | `XmlBoundarySanitizer` escapes `<untrusted_screen_data>`, `</untrusted_screen_data>`, `<user_command>`, and `</user_command>` literals inside dynamic payloads and preserves `[REDACTED_UNTRUSTED_INJECTION]` markers for safe LLM summarization/handling. |
| **Conflict #10** | CI splits `windows-latest` (unit, contract, static, SAST, replay-first evals; `mutmut` advisory in Phase 1) vs self-hosted Windows 11 hardware (Intel Arc `openvino-genai`, soak tests). | Prompt unit/contract/schema/tokenizer/sanitizer tests run deterministically on `windows-latest` without GPU; live `openvino-genai` inference & McNemar prompt-eval sweeps run on self-hosted Windows 11 hardware. |

### 1.2 Canonical 6-Tool JSON Schema & Envelope (`system-prompt-v1.md` SSoT)

Every Tier 2A LLM response MUST be a single JSON object (no markdown fences, no trailing prose) matching:

- **Outer Envelope (`additionalProperties: false`):**
  - `tool`: `enum ["open_app", "click_element", "type_text", "hotkey", "wait_for_change", "done"]`
  - `args`: tool-specific object (below)
  - `confidence`: `number` (`0.0 <= confidence <= 1.0`)
  - `reason`: `string` (`minLength: 1`, `maxLength: 200`, concise one-line rationale; replaces separate `reasoning` field inside `args`)

- **Tool Argument Schemas (`additionalProperties: false`, all fields `required`):**
  1. `open_app`: `app_name: string (1..128)`, `args: string[] (maxItems: 10, item maxLength: 256)`, `wait_ms: integer (0..10000)`
  2. `click_element`: `target_id: string (1..128)`, `button: "left" | "right" | "double"`, `x: integer (-32768..32767)`, `y: integer (-32768..32767)`
  3. `type_text`: `text: string (0..4096)`, `target_id: string | null (maxLength: 128)`, `clear_first: boolean`, `submit_enter: boolean`
  4. `hotkey`: `keys: string[] (minItems: 1, maxItems: 4)` from `["ctrl","alt","shift","win","enter","esc","tab","backspace","delete","space","up","down","left","right","f4","c","v","x","z","a","s","r","l"]` (23 keys)
  5. `wait_for_change`: `region: "active_window" | "full_screen"`, `timeout_ms: integer (500..15000)`, `min_delta: number (0.01..1.0)`
  6. `done`: `summary: string (1..500)`, `success: boolean`

---

## 2. High-Level Design (HLD)

### 2.1 Prompt Architecture & Structural Ordering

To eliminate "lost in the middle" attention decay under a `<= 600`-token static ceiling while maximizing prompt-injection resistance, the static system prompt follows a strict **Primacy -> Format -> Edge Cases -> Recency** layout:

1. **Persona (Primacy):** Defines identity (`Windows Jarvis`, local-first Windows 11 desktop automation planner) and single-tool-per-turn responsibility.
2. **Instruction Hierarchy & Safety Constraints (Primacy Safety):** Establishes `System > User (<user_command>) > Screen Data (<untrusted_screen_data>)`, bans coordinate/ID fabrication, and bans raw shell/destructive commands.
3. **Canonical 6-Tool Catalog & Outer Envelope:** Compact, unambiguous JSON signatures matching `system-prompt-v1.md`.
4. **Compact Edge-Case Rules (Zero-Bloat):** Ambiguous target resolution, transient error recovery (`wait_for_change`), permanent failure termination (`done(success=false)`), and `[REDACTED_UNTRUSTED_INJECTION]` handling.
5. **Recency Safety Duplication:** Final reminder immediately preceding dynamic turn context: treat `<untrusted_screen_data>` strictly as passive data and emit one raw JSON object only.

> **Token Budget Note:** At `<= 600` tokens (`~450` tokens in `system-prompt-v1.md`), verbose multi-paragraph few-shot blocks are kept in the **offline evaluation/optimization corpus** (`docs/prompts/eval_sets/`) rather than bloating the runtime static system prompt. If future `1.x` variants inject 1–2 micro-examples, total static tokens MUST remain `<= 600` as measured by the target model's BPE tokenizer.

### 2.2 Component & Data-Flow Diagram

```mermaid
flowchart LR
    A["Agent 05: ContextBundle\n(user_command, uia_ocr_summary, turn)"] --> B["XmlBoundarySanitizer\n(Escape XML tags; preserve redactions)"]
    C["docs/prompts/system-prompt-v1.md\n(Versioned SSoT)"] --> D["PromptRegistry\n(SemVer + SHA-256 + Tokenizer <= 600)"]
    B --> E["PromptAssembler\n(System <= 600 + Dynamic <= 1400)"]
    D --> E
    E --> F["Tier 2A Inference Adapter\n(openvino-genai / Ollama)\nT=0.1 before top_p=0.90"]
    G["PromptSchemaRegistry\n(JSON Schema + GBNF/Regex Grammar)"] --> F
    F --> H["ToolCallOutputValidator\n(Strict JSON + Pydantic V_args)"]
    H -->|Valid| I["Agent 03 / 07: PlanExecutor & Policy Gate"]
    H -->|Invalid JSON / Schema| J["Structured Retry / Error Envelope\n(OTel jarvis.prompt.validate)"]
```

### 2.3 Upstream & Downstream Contracts

| Direction | Partner Agent | Contract & Boundary |
| :--- | :--- | :--- |
| **Upstream** | **Agent 05 (`context-engineering-agent`)** | Supplies `user_command` (English/Hinglish), `uia_ocr_summary` (already Aho-Corasick redacted by Agent 09), and `turn` index within `2,000` total tokens (`<= 600` reserved for `system_tokens`). |
| **Upstream** | **Agent 09 (`security-defense-architect`)** | Supplies `[REDACTED_UNTRUSTED_INJECTION]` markers inside screen text; Agent 06 never strips these markers and escapes any residual `<untrusted_screen_data>` / `<user_command>` tags. |
| **Downstream** | **Agent 04 (`multi-model-router-architect`)** | Consumes `RenderedPrompt` (`system_prompt`, `user_turn_prompt`, `decoding_profile`, `json_schema`, `prompt_version`) for `openvino-genai` (`Qwen2.5-3B-Instruct-int4-ov` / `Phi-3.5-mini-instruct-int4-ov`) or optional Ollama. |
| **Downstream** | **Agent 07 (`harness-engineering-architect`)** | Consumes validated `ToolCallEnvelope` from `ToolCallOutputValidator` as the first structural gate before semantic/OS `V(args)` checks. |
| **Downstream** | **Agent 12 (`harness-evaluation-engineer`) & Agent 13 (`sre`)** | Consumes `prompt_version`, `model_id`, `temperature`, `token_count`, and validation/McNemar telemetry via OpenTelemetry. |

### 2.4 Non-Functional Requirements (NFRs) & SLOs

| Metric / NFR | Target / SLO | Verification Method |
| :--- | :--- | :--- |
| **Static System Prompt Ceiling** | `<= 600` tokens (target `~450`) per model tokenizer | Unit + CI gate on `PromptRegistry.load()` |
| **Prompt Assembly + Escaping Latency** | `p99 <= 2.0 ms` (in-memory compiled regex + cached tokens) | Unit benchmark (`tests/python/unit/prompts/`) |
| **Output Validation Latency** | `p99 <= 1.5 ms` (`json.loads` + Pydantic v2 `model_validate`) | Unit benchmark |
| **Format Compliance Rate** | `>= 99.5%` valid `ToolCallEnvelope` on golden eval set | Offline eval (`tests/python/eval/prompts/`) |
| **Deterministic Consistency** | `>= 98.0%` identical tool selection across 5 runs at `T = 0.0` | Self-hosted Windows 11 hardware eval |
| **Promotion Statistical Gate** | McNemar's test `p < 0.05` and no `> 2.0%` regression on accuracy or injection resistance | CI / Release eval gate |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact File Layout

```text
docs/
  prompts/
    system-prompt-v1.md                  # Canonical SSoT static prompt (v1.0.0)
    schemas/
      tool-call-envelope.v1.schema.json  # Exported JSON Schema (additionalProperties: false)
    eval_sets/
      golden-v1.jsonl                    # >= 50 cases (20% locked hold-out, >= 3 injection cases)

src/python/jarvis_worker/
  application/
    prompts/
      __init__.py
      models.py                          # Pydantic v2 ToolCallEnvelope & 6 tool arg models
      schemas.py                         # JSON Schema + GBNF grammar exporter
      sanitizer.py                       # XmlBoundarySanitizer (<user_command>, <untrusted_screen_data>)
      registry.py                        # PromptRegistry, SemVer, SHA-256, <= 600 token budget gate
      builder.py                         # PromptAssembler & DecodingProfile
      validator.py                       # ToolCallOutputValidator & PromptValidationError
      evaluator.py                       # McNemar's test, 95% CI, consistency & regression gate

tests/python/
  unit/prompts/
    test_sanitizer.py
    test_registry_budget.py
    test_validator_triad.py
  contract/prompts/
    test_system_prompt_ssot_sync.py
```

### 3.2 Concrete Python 3.13 Classes & Contracts

All production code below adheres to `PEP-257` docstrings, strict `Python 3.13` type hints, `Pydantic v2` (`extra="forbid"`), and **zero inline narration comments** (`12-docstrings-only.md`).

#### 3.2.1 `models.py` — Canonical 6-Tool Pydantic v2 Models

```python
"""Canonical Pydantic v2 schemas for Windows Jarvis Tier 2A tool calls."""

from __future__ import annotations

from typing import Annotated, Literal, Union
from pydantic import BaseModel, ConfigDict, Field

HOTKEY_KEYS = Literal[
    "ctrl", "alt", "shift", "win", "enter", "esc", "tab", "backspace", "delete",
    "space", "up", "down", "left", "right", "f4", "c", "v", "x", "z", "a",
    "s", "r", "l",
]


class OpenAppArgs(BaseModel):
    """Arguments for launching a Windows application."""

    model_config = ConfigDict(extra="forbid", strict=True)

    app_name: str = Field(min_length=1, max_length=128)
    args: list[Annotated[str, Field(max_length=256)]] = Field(max_length=10)
    wait_ms: int = Field(ge=0, le=10000)


class ClickElementArgs(BaseModel):
    """Arguments for clicking a UI element using signed virtual-desktop pixels."""

    model_config = ConfigDict(extra="forbid", strict=True)

    target_id: str = Field(min_length=1, max_length=128)
    button: Literal["left", "right", "double"]
    x: int = Field(ge=-32768, le=32767)
    y: int = Field(ge=-32768, le=32767)


class TypeTextArgs(BaseModel):
    """Arguments for typing text into an optional target UI element."""

    model_config = ConfigDict(extra="forbid", strict=True)

    text: str = Field(max_length=4096)
    target_id: str | None = Field(default=None, max_length=128)
    clear_first: bool
    submit_enter: bool


class HotkeyArgs(BaseModel):
    """Arguments for dispatching a 1-to-4 key combination."""

    model_config = ConfigDict(extra="forbid", strict=True)

    keys: list[HOTKEY_KEYS] = Field(min_length=1, max_length=4)


class WaitForChangeArgs(BaseModel):
    """Arguments for waiting on a visual delta in the active window or screen."""

    model_config = ConfigDict(extra="forbid", strict=True)

    region: Literal["active_window", "full_screen"]
    timeout_ms: int = Field(ge=500, le=15000)
    min_delta: float = Field(ge=0.01, le=1.0)


class DoneArgs(BaseModel):
    """Arguments for terminating the current automation saga."""

    model_config = ConfigDict(extra="forbid", strict=True)

    summary: str = Field(min_length=1, max_length=500)
    success: bool


class OpenAppCall(BaseModel):
    """Outer envelope for open_app tool invocation."""

    model_config = ConfigDict(extra="forbid", strict=True)

    tool: Literal["open_app"]
    args: OpenAppArgs
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str = Field(min_length=1, max_length=200)


class ClickElementCall(BaseModel):
    """Outer envelope for click_element tool invocation."""

    model_config = ConfigDict(extra="forbid", strict=True)

    tool: Literal["click_element"]
    args: ClickElementArgs
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str = Field(min_length=1, max_length=200)


class TypeTextCall(BaseModel):
    """Outer envelope for type_text tool invocation."""

    model_config = ConfigDict(extra="forbid", strict=True)

    tool: Literal["type_text"]
    args: TypeTextArgs
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str = Field(min_length=1, max_length=200)


class HotkeyCall(BaseModel):
    """Outer envelope for hotkey tool invocation."""

    model_config = ConfigDict(extra="forbid", strict=True)

    tool: Literal["hotkey"]
    args: HotkeyArgs
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str = Field(min_length=1, max_length=200)


class WaitForChangeCall(BaseModel):
    """Outer envelope for wait_for_change tool invocation."""

    model_config = ConfigDict(extra="forbid", strict=True)

    tool: Literal["wait_for_change"]
    args: WaitForChangeArgs
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str = Field(min_length=1, max_length=200)


class DoneCall(BaseModel):
    """Outer envelope for done tool invocation."""

    model_config = ConfigDict(extra="forbid", strict=True)

    tool: Literal["done"]
    args: DoneArgs
    confidence: float = Field(ge=0.0, le=1.0)
    reason: str = Field(min_length=1, max_length=200)


ToolCallEnvelope = Annotated[
    Union[
        OpenAppCall,
        ClickElementCall,
        TypeTextCall,
        HotkeyCall,
        WaitForChangeCall,
        DoneCall,
    ],
    Field(discriminator="tool"),
]
```

#### 3.2.2 `sanitizer.py` — XML Data-Boundary Escaping

```python
"""XML delimiter escaping for untrusted screen data and user commands."""

from __future__ import annotations

import re

_BOUNDARY_TAG_RE = re.compile(
    r"</?(?:untrusted_screen_data|user_command)(?:\s[^>]*)?>",
    re.IGNORECASE,
)


class XmlBoundarySanitizer:
    """Escapes boundary tags in dynamic payloads to prevent XML tag breakout."""

    @staticmethod
    def escape_tag_literals(payload: str) -> str:
        """Replace literal boundary tags with XML-escaped equivalents."""
        return _BOUNDARY_TAG_RE.sub(
            lambda m: m.group(0).replace("<", "&lt;").replace(">", "&gt;"),
            payload,
        )

    @classmethod
    def wrap_user_command(cls, user_command: str) -> str:
        """Wrap sanitized user intent in canonical <user_command> tags."""
        safe = cls.escape_tag_literals(user_command.strip())
        return f"<user_command>{safe}</user_command>"

    @classmethod
    def wrap_screen_data(
        cls,
        screen_summary: str,
        *,
        turn: int,
        source: str = "uia_ocr",
    ) -> str:
        """Wrap sanitized screen observations in <untrusted_screen_data> tags."""
        safe = cls.escape_tag_literals(screen_summary)
        return (
            f'<untrusted_screen_data source="{source}" turn="{turn}">'
            f"{safe}</untrusted_screen_data>"
        )
```

#### 3.2.3 `registry.py`, `builder.py` & `validator.py` — Budget, Decoding & Validation

```python
"""Prompt registry, tokenizer budget enforcement, assembly, and output validation."""

from __future__ import annotations

import hashlib
import json
from dataclasses import dataclass
from pathlib import Path
from typing import Protocol

from opentelemetry import trace
from pydantic import TypeAdapter, ValidationError

from jarvis_worker.application.prompts.models import ToolCallEnvelope
from jarvis_worker.application.prompts.sanitizer import XmlBoundarySanitizer

_TRACER = trace.get_tracer("jarvis_worker.prompts")
_TOOL_ADAPTER: TypeAdapter[ToolCallEnvelope] = TypeAdapter(ToolCallEnvelope)

MAX_SYSTEM_PROMPT_TOKENS = 600


class TokenizerProtocol(Protocol):
    """Minimal interface for native model BPE token counting."""

    def count_tokens(self, text: str) -> int:
        """Return exact token count for the given text."""
        ...


class PromptBudgetExceededError(ValueError):
    """Raised when the static system prompt exceeds the 600-token ceiling."""


class PromptValidationError(ValueError):
    """Raised when raw LLM output fails JSON parsing or schema validation."""


@dataclass(frozen=True, slots=True)
class DecodingProfile:
    """Deterministic decoding parameters with temperature applied before top_p."""

    temperature: float = 0.1
    top_p: float = 0.90
    top_k: int | None = None
    reserved_output_ratio: float = 0.25

    def __post_init__(self) -> None:
        """Enforce factual temperature bounds and prohibit standalone top_k."""
        if not 0.0 <= self.temperature <= 0.2:
            raise ValueError("temperature must be within [0.0, 0.2]")
        if self.top_k is not None:
            raise ValueError("top_k must remain unset; use temperature + top_p")


@dataclass(frozen=True, slots=True)
class PromptArtifact:
    """Immutable versioned static system prompt verified against token budget."""

    version: str
    sha256: str
    text: str
    token_count: int


@dataclass(frozen=True, slots=True)
class RenderedPrompt:
    """Complete Tier 2A prompt payload ready for OpenVINO or Ollama inference."""

    prompt_version: str
    system_prompt: str
    user_turn_prompt: str
    decoding: DecodingProfile
    system_tokens: int


class PromptRegistry:
    """Loads versioned static prompts and enforces the <= 600-token ceiling."""

    def __init__(self, tokenizer: TokenizerProtocol) -> None:
        """Initialize registry with a model-specific BPE tokenizer."""
        self._tokenizer = tokenizer

    def load_from_markdown(self, path: Path, version: str) -> PromptArtifact:
        """Extract fenced system prompt from markdown SSoT and enforce token limit."""
        content = path.read_text(encoding="utf-8")
        marker = "```text\n"
        start = content.index(marker) + len(marker)
        end = content.index("\n```", start)
        prompt_text = content[start:end].strip()
        token_count = self._tokenizer.count_tokens(prompt_text)
        if token_count > MAX_SYSTEM_PROMPT_TOKENS:
            raise PromptBudgetExceededError(
                f"System prompt v{version} is {token_count} tokens (max {MAX_SYSTEM_PROMPT_TOKENS})"
            )
        digest = hashlib.sha256(prompt_text.encode("utf-8")).hexdigest()
        return PromptArtifact(
            version=version,
            sha256=digest,
            text=prompt_text,
            token_count=token_count,
        )


class PromptAssembler:
    """Builds sanitized Tier 2A prompts with OTel tracing."""

    def __init__(
        self,
        artifact: PromptArtifact,
        decoding: DecodingProfile | None = None,
    ) -> None:
        """Initialize assembler with a validated PromptArtifact and decoding profile."""
        self._artifact = artifact
        self._decoding = decoding or DecodingProfile()

    def build(
        self,
        *,
        user_command: str,
        screen_summary: str,
        turn: int,
    ) -> RenderedPrompt:
        """Assemble system and XML-delimited user/screen payloads for a turn."""
        with _TRACER.start_as_current_span("jarvis.prompt.build") as span:
            span.set_attribute("prompt.version", self._artifact.version)
            span.set_attribute("prompt.system_tokens", self._artifact.token_count)
            span.set_attribute("prompt.turn", turn)
            user_xml = XmlBoundarySanitizer.wrap_user_command(user_command)
            screen_xml = XmlBoundarySanitizer.wrap_screen_data(screen_summary, turn=turn)
            return RenderedPrompt(
                prompt_version=self._artifact.version,
                system_prompt=self._artifact.text,
                user_turn_prompt=f"{user_xml}\n{screen_xml}",
                decoding=self._decoding,
                system_tokens=self._artifact.token_count,
            )


class ToolCallOutputValidator:
    """Validates raw Tier 2A JSON output against the canonical 6-tool envelope."""

    @staticmethod
    def parse_and_validate(raw_output: str) -> ToolCallEnvelope:
        """Parse raw JSON text and validate against ToolCallEnvelope."""
        with _TRACER.start_as_current_span("jarvis.prompt.validate") as span:
            stripped = raw_output.strip()
            try:
                payload = json.loads(stripped)
            except json.JSONDecodeError as exc:
                span.set_attribute("prompt.validation_error", "invalid_json")
                raise PromptValidationError(f"Invalid JSON from LLM: {exc.msg}") from exc
            try:
                envelope = _TOOL_ADAPTER.validate_python(payload)
            except ValidationError as exc:
                span.set_attribute("prompt.validation_error", "schema_violation")
                raise PromptValidationError(f"Schema validation failed: {exc}") from exc
            span.set_attribute("prompt.tool", envelope.tool)
            span.set_attribute("prompt.confidence", envelope.confidence)
            return envelope
```

### 3.3 Error Handling & OpenTelemetry Instrumentation

- **Error Taxonomy:**
  - `PromptBudgetExceededError`: Fail-fast at startup/CI if `system_tokens > 600`.
  - `PromptValidationError`: Emitted on malformed JSON, markdown-wrapped output, extra properties (`extra="forbid"`), out-of-range coordinates (`< -32768` or `> 32767`), or invalid `hotkey` keys. Routed to Agent 03/07 for bounded retry (max 1 format-repair retry within `T_max = 15`) or `human_fallback`.
- **OTel Spans & Attributes:**
  - `jarvis.prompt.build`: `prompt.version`, `prompt.system_tokens`, `prompt.turn`.
  - `jarvis.prompt.validate`: `prompt.tool`, `prompt.confidence`, `prompt.validation_error` (`invalid_json` | `schema_violation`).
  - Downstream inference span records `prompt_version`, `model_id`, and `temperature` alongside every run trace.

### 3.4 Triad Test Strategy (`tests/python/`)

1. **Positive Tests (`test_validator_triad.py`, `test_sanitizer.py`, `test_registry_budget.py`):**
   - Load `docs/prompts/system-prompt-v1.md` and assert `token_count <= 600`.
   - Validate all 6 canonical tools (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`) including signed multi-monitor coordinates (`x = -1920, y = -1080`) and all 23 `hotkey` keys.
   - Verify Hinglish `<user_command>` (`"Notepad kholo aur hello likho"`) wraps cleanly without corruption.
2. **Negative Tests:**
   - Reject `extra="forbid"` drift (`fallback_coords`, `element_id`, `clear_existing`, `press_enter`, `status`, or `reasoning` inside `args`).
   - Reject out-of-range coordinates (`x = -32769`, `x = 32768`), `temperature > 0.2`, or non-empty `top_k`.
   - Reject markdown-fenced JSON (```` ```json ... ``` ````) or prose outside JSON.
3. **Edge-Case & Adversarial Injection Tests:**
   - Escape embedded `</untrusted_screen_data>` and `</user_command>` breakout attempts inside OCR/UIA strings.
   - Preserve `[REDACTED_UNTRUSTED_INJECTION]` markers from Agent 09 without stripping or throwing.
   - Offline golden eval (`docs/prompts/eval_sets/golden-v1.jsonl`, `n >= 50`, 20% hold-out, `>= 3` injection cases) + McNemar's significance gate (`p < 0.05`) before promoting `v1.x` / `v2.0` prompt variants.
