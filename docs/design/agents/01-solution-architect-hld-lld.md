# Agent 01 HLD & LLD: `solution-architect`

> **Agent:** `01` (`solution-architect`)  
> **Host Baseline:** Windows 11 (`NT 10.0.26320.0`), `.NET 11.0.101`, `Python 3.13.17`, `15.4 GB` System RAM, `Intel(R) Arc(TM)` Graphics (iGPU, shared system memory)  
> **Status:** Locked HLD & LLD (Enforces all 10 Cross-Agent Resolutions from [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md) and all 5 Doubts from [`01-solution-architect-doubts.md`](../../planning/doubts/01-solution-architect-doubts.md))

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Architectural Scope & Ownership
Agent 01 (`solution-architect`) owns the macro-architecture, Clean Architecture dependency boundaries, two-process split, dual-channel local IPC contracts, `schemas/ipc/*.proto` single source of truth, `Jarvis.sln` + `src/dotnet/` + `src/python/jarvis_worker/` module topology, NFR/SLO budgets, back-pressure/idempotency semantics, and cross-process OpenTelemetry trace propagation.

| Bounded Context | Process Owner | Owned State / Aggregates | Delegated Specialist Agents |
|:---|:---|:---|:---|
| **OS, Hooks & Actuation** | `.NET 11 OS Host` (`Jarvis.*`) | `DesktopSession`, `MonitorTopology`, `HookState`, `UipiBoundaryStatus` | `02` (`dotnet-desktop-engineer`), `08` (`loop-safety-engineer`), `14` (`ui-ux-designer`) |
| **Safety, Policy & Audit** | `.NET 11 OS Host` (`Jarvis.*`) | `SafetyPolicyGate`, `IdempotencyLedger`, `DeadLetterLog`, `AuditLog` | `09` (`security-defense-architect`), `08` (`loop-safety-engineer`) |
| **Perception & CV** | `Python 3.13 Worker` (`jarvis_worker`) | `FrameRingConsumer`, `TemplateCache`, `VadAudioBuffer` | `03` (`ai-engineer`), `25` (`i18n-l10n-engineer`) |
| **Routing & Reasoning** | `.NET 11` (Tier 0) + `Python 3.13` (Tier 2) | `TaskSaga`, `ActionHistory`, `CircuitBreakerState`, `ContextBundle` | `04` (`multi-model-router-architect`), `05` (`context-engineering-agent`), `06` (`prompt-generation-expert`), `07` (`harness-engineering-architect`) |

### 1.2 Locked Cross-Agent Resolutions Applied (`#1`–`#10`)
| ID | Conflict Area | Locked Architectural Constraint Applied in This Design |
|:---|:---|:---|
| **#1** | Repo & Project Naming | Root `Jarvis.sln`; `.NET 11` projects in `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); `Python 3.13` in `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); tests in `tests/dotnet/` & `tests/python/`; `Generated/` and `generated/` excluded from doc/lint/clone gates. |
| **#2** | IPC Serialization & SSoT | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` uses 4-byte LE length-prefixed **Protobuf** (`schemas/ipc/*.proto`) as SSoT for C#/Python DTOs and `ast_call_graph` IPC edge linking. Dedicated `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) signals MMF frame readiness. |
| **#3** | Canonical Tool Catalog | Locked to [`system-prompt-v1.md`](../../prompts/system-prompt-v1.md): `open_app`, `click_element(target_id, button, x, y)`, `type_text(text, target_id, clear_first, submit_enter)`, `hotkey(keys)`, `wait_for_change(region, timeout_ms, min_delta)`, `done(summary, success)` wrapped in `{"tool","args","confidence","reason"}`. Coordinates `x, y` are signed `int32` (`-32768..32767`) for multi-monitor negative offsets; hotkeys include `f4, c, v, x, z, a, s, r, l`. |
| **#4** | Context Token Budget | `ContextBundle.system_tokens <= 600` inside `2,000`-token total prompt budget. |
| **#5** | UI Framework | **WPF (`net11.0-windows10.0.26100.0`)** with `AllowsTransparency="True"` + `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE` (zero WindowsAppSDK runtime dependency for Portable ZIP). |
| **#6** | Primary Voice Pipeline | **Python (`Silero VAD + faster-whisper` INT8 multilingual `small`/`base` + `Piper TTS`)** primary for `hi-Latn`/`hi-IN`/`en-IN`; `.NET` SAPI5 `SpeechSynthesizer` fallback (`hi-IN -> en-IN -> en-US`). |
| **#7** | Tier 0 / 1 / 2 Runtime | Tier 0 (`< 50 ms`) runs in **`.NET 11` (`Jarvis.Application`)**; Tier 1 (`50–300 ms`) is **strictly Zero-LLM** (UIA + WinRT OCR + OpenCV); Tier 2A uses **`openvino-genai` (Intel Arc iGPU) primary** + optional **Ollama** adapter; Tier 2B Cloud API is **hard-disabled by default** (`CB[local] == OPEN -> human_fallback` unless user opts in via DPAPI/Credential Manager); `10%` Shadow SPRT disabled by default; Tier 2A idle-unloads after `5 min`. |
| **#8** | Resilience & Budgets | `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30 s` max backoff, `T_max = 15`; no quadratic history compaction. Tier 0/1 use `.NET` `SafetyPolicyGate` + `V(args)`; Python owns LLM HTTP/retry/CB. |
| **#9** | Kill Switch vs HITL & Injection | Mouse kill switch uses `LLMHF_INJECTED` + DPI-scaled `25 DIP` cumulative delta over `100 ms` and **pauses** `TaskSaga`; global `> 25 DIP` mouse hook is **suspended/scoped** while HITL Modal is open (`Esc` = Deny inside modal). Aho-Corasick match **redacts** `[REDACTED_UNTRUSTED_INJECTION]` + logs; sensitive windows (`KeePass`, `1Password`, `Winlogon`) block **all** perception + input. |
| **#10** | DAG & CI Hardware Split | `schemas/ipc/*.proto` is a sequential pre-gate before parallel `P2_BUILD` worktrees. `windows-latest` CI runs unit/contract/static/SCA/SAST/docs/replay-first gates (`Stryker.NET`/`mutmut` advisory if `.NET 11` unsupported); self-hosted Windows 11 hardware runs hook/DXGI/WGC/Intel Arc/`4–8 h` soak suites. |

### 1.3 Agent 01 Doubt Resolutions Applied (`D1`–`D5`)
- **D1 (Wire Format):** Protobuf over `\\.\pipe\WindowsJarvis.Control.v1` (MessagePack rejected).
- **D2 (Frame Signaling):** Dedicated `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) isolates frame pacing from control RPCs.
- **D3 (Tier 0 Ownership):** `.NET 11` (`Jarvis.Application.ResolveIntentUseCase`) owns Tier 0 so it executes in `< 15 ms` p50 with zero IPC hop and remains 100% operational if the Python worker restarts.
- **D4 (> 4K Displays):** DXGI/WGC capture is scoped to the **foreground monitor or active window** (`<= 4K` / `33,554,432 B` slot cap) with virtual-screen `(offset_x, offset_y, dpi_scale)` in the MMF header; downscaled only if a single monitor exceeds 4K.
- **D5 (Cross-Process DTO Parity):** `schemas/ipc/*.proto` is the SSoT with signed `int32` coordinates; both `Jarvis.Domain` and `jarvis_worker.domain` map from generated Protobuf types at the IPC adapter boundary.

---

## 2. High-Level Design (HLD)

### 2.1 Clean Architecture Boundaries & The Dependency Rule
Windows Jarvis is a **Modular Monolith with Hexagonal (Ports & Adapters) boundaries** split across two cooperating local OS processes: the **.NET 11 OS Host** and the **Python 3.13 Perception/AI Worker**.

```text
┌──────────────────────────────────────────────────────────────────────────┐
│ Frameworks & Drivers (Outermost — Volatile)                              │
│ .NET 11: Win32 SendInput, IUIAutomation, WGC/DXGI, WinRT OCR, WPF HUD    │
│ Python 3.13: OpenCV, Silero VAD, faster-whisper, Piper, openvino-genai   │
├──────────────────────────────────────────────────────────────────────────┤
│ Interface Adapters (Anti-Corruption Layer)                               │
│ .NET: NamedPipeRpcServer, MmfFrameRingWriter, UiaTreeMapper, Protobuf    │
│ Python: NamedPipeRpcClient, MmfFrameRingReader, OpenCvTemplateAdapter    │
├──────────────────────────────────────────────────────────────────────────┤
│ Application Layer (Use Cases & Ports — V(G) <= 10 per Use Case)          │
│ .NET: ResolveIntentUseCase (Tier 0), ExecuteDesktopActionUseCase,        │
│       SafetyPolicyGate, IdempotencyLedger                                │
│ Python: VerifyActionEffectUseCase, EscalatePerceptionUseCase (Tier 2)    │
├──────────────────────────────────────────────────────────────────────────┤
│ Domain Layer (Entities, Value Objects, Domain Events — Zero Ext Deps)    │
│ ScreenPoint, PhysicalRect, ConfidenceScore, UiElementNode,               │
│ FrameDescriptor, DesktopSession, ActionExecution, TaskSaga               │
└──────────────────────────────────────────────────────────────────────────┘
         ▲ Dependency Rule: ALL source dependencies point INWARD ONLY ▲
```

1. **Domain Layer (`Jarvis.Domain`, `jarvis_worker.domain`)**: Zero imports of `System.Windows`, `WinRT`, `OpenCV`, `NamedPipe`, `Google.Protobuf`, or LLM SDKs. Enforces invariants (`PhysicalRect` non-negative dimensions, `ConfidenceScore` in `[0.0, 1.0]`, signed multi-monitor `ScreenPoint`).
2. **Application Layer (`Jarvis.Application`, `jarvis_worker.application`)**: Single-responsibility use cases (`V(G) <= 10`) depending only on Domain and narrow Port interfaces (`IPerceptionPort`, `IInputActuationPort`, `IReasoningPort`, `IEventBus`, `ISafetyPolicyGate`).
3. **Interface Adapters (`Jarvis.Adapters.*`, `jarvis_worker.adapters.*`)**: Anti-Corruption Layer (ACL) converting raw COM `IUIAutomationElement`, DXGI textures, and generated Protobuf messages into immutable Domain Value Objects.
4. **Frameworks & Drivers (`Jarvis.Host.Windows`, `jarvis_worker.host`)**: Composition root (`ServiceCollection`), WPF HUD overlay, process supervisor, Named Pipe & MMF lifecycle.

### 2.2 Two-Process Split & Dual-Channel IPC (ADR-001)
1. **Control & Event Plane (`\\.\pipe\WindowsJarvis.Control.v1`)**: Bidirectional Windows Named Pipe (`PipeOptions.Asynchronous`, ACL restricted to current user SID). Frames are `[4-byte LE uint32 length][Protobuf EventEnvelope]`.
2. **Bulk Frame Data Plane (`Local\WindowsJarvis.FrameRing.v1`)**: Lock-free **4-slot SPSC MMF Ring Buffer** (`4,096 B` cache-line aligned header + `4 × 33,554,432 B` slots ≈ `128.004 MB` fixed). `.NET` signals readiness via `Local\WindowsJarvis.FrameEvent.v1` (`EventWaitHandle`), eliminating head-of-line blocking on the Control pipe.

### 2.3 Tier 0 / Tier 1 / Tier 2 End-to-End Data Flow

```mermaid
flowchart LR
    IN["Voice (Python VAD/Whisper) / Text / Hotkey"] --> T0{"Tier 0: .NET Deterministic\n(< 15ms p50 / < 50ms p99, $0)"}
    T0 -->|"Match >= 0.95"| GATE["Safety Policy Gate\n(UIPI + Sensitive Win + Idempotency)"]
    T0 -->|"Miss"| T1{"Tier 1: Zero-LLM Perception\n(UIA + WinRT OCR + OpenCV)\n(< 120ms p50 / < 300ms p99)"}
    T1 -->|"Target >= 0.85"| GATE
    T1 -->|"Ambiguous / Multi-step"| T2{"Tier 2: Rare LLM Escalation\n(Tier 2A OpenVINO Arc / Ollama)\n(<= 1.2s p50 / <= 3.0s p99)"}
    T2 -->|"Schema-Valid 5-Tool JSON"| GATE
    T2 -->|"CB[local] OPEN"| HITL["WPF HITL Modal / Human Fallback\n(Suspends >25 DIP Mouse Hook)"]
    HITL -->|"User Approve"| GATE
    GATE -->|"ALLOW"| ACT["IInputActuationPort\n(Win32 SendInput / UIA)"]
    ACT --> VER["Post-Action Verifier\n(MMF Frame Diff + UIA)"]
    VER -->|"Delta < 0.5% (Retry <= 2)"| T1
    VER -->|"Verified / Done"| OUT["Piper TTS / SAPI5 + WPF HUD"]
```

- **Tier 0 (`< 15 ms` p50, `< 50 ms` p99, `.NET 11`)**: `ResolveIntentUseCase` matches normalized command against deterministic OS grammar (app launch, window snap, volume, lock). Dispatches `ActuationCommand` directly to `SafetyPolicyGate` -> `IInputActuationPort`. Zero LLM, zero screen capture, zero IPC hop; survives Python worker crashes.
- **Tier 1 (`< 120 ms` p50, `< 300 ms` p99, Zero-LLM)**: `IPerceptionPort.QueryForegroundUiTreeAsync()` checks foreground UIA tree. On UIA miss, `.NET` captures foreground monitor/window into `Local\WindowsJarvis.FrameRing.v1` and signals `Local\WindowsJarvis.FrameEvent.v1`; `WinRT OCR` and Python `OpenCV` (`matchTemplate`) resolve coordinates.
- **Tier 2 (`< 1.2 s` p50 / `< 3.0 s` p99 local)**: Escalates only on Tier 1 miss, multi-step goal, or `2×` verification failure. Python `ContextEngine` builds a `<= 2,000`-token `ContextBundle` (`system_tokens <= 600` using `system-prompt-v1.md`, Aho-Corasick redacting untrusted screen text to `[REDACTED_UNTRUSTED_INJECTION]`). Tier 2A invokes `openvino-genai` (Intel Arc iGPU, idle-unloaded after `5 min`) or optional `Ollama`. Tier 2B Cloud is hard-disabled by default; if `CB[local] == OPEN`, transitions to `human_fallback` / HITL Modal.

### 2.4 Upstream & Downstream Contracts
- **Upstream Inputs:**
  - *Audio*: Python `Silero VAD + faster-whisper` (INT8 multilingual `small`/`base`) emits `UserUtteranceRecognized` (`hi-Latn`/`hi-IN`/`en-IN`) over Named Pipe to `.NET` `ResolveIntentUseCase`.
  - *Hooks*: `.NET` `WH_KEYBOARD_LL` / `WH_MOUSE_LL` (checking `LLMHF_INJECTED` and DPI-scaled `25 DIP` / `100 ms` cumulative delta) emits preemptive `KillSwitchTriggered`.
- **Downstream Outputs:**
  - *OS Actuation*: `IInputActuationPort` executes `SendInput` / UIA `InvokePattern` only after `SafetyPolicyGate` clears UIPI (`IsWindowElevatedAsync`), sensitive window blocklist (`KeePass`, `1Password`, `Winlogon`), and `IdempotencyLedger`.
  - *Feedback*: WPF HUD (`net11.0-windows10.0.26100.0`) renders click-through status/virtual cursor and HITL Modal; `Piper TTS` (primary) or `.NET` SAPI5 (`hi-IN -> en-IN -> en-US` fallback) speaks confirmation.

### 2.5 NFRs, SLOs & Back-Pressure Capacity
| Metric / Policy | Locked Target | Mechanism |
|:---|:---|:---|
| **Tier 0 / 1 / 2 Latency** | `<15/50 ms` \| `<120/300 ms` \| `<1.2/3.0 s` | In-proc .NET Tier 0; MMF zero-copy Tier 1; OpenVINO INT4 Tier 2A |
| **Kill-Switch Abort** | `< 50 ms` hard ceiling | Out-of-band atomic flag + `CancellationTokenSource.Cancel()` |
| **Memory Budget (`15.4 GB` Host)** | `<= 6.5 GB` peak combined | `.NET` 120–220 MB; `MMF` 128 MB; `Python` 350–600 MB base / `<= 5.5 GB` Tier 2A peak |
| **Worker Recovery** | `< 2 s` restart, `99.9%` host uptime | `2 s` heartbeat ping, `3` misses -> kill & respawn Python worker |
| **Token & Loop Budgets** | `B = 25,000` tok/task, `T_max = 15` | Enforced in Python `TaskSaga` + `ContextBundle` (`<= 2,000` tok/turn) |
| **Hook & Frame Back-Pressure** | At-most-once, drop-oldest | Bounded `64`-slot `Channel<T>` / 4-slot MMF ring |
| **Actuation Back-Pressure** | Effectively-once | Bounded depth-`8` queue + `4,096`-key / `5 min` `IdempotencyLedger` |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Solution & Directory Layout
```text
windows-jarvis/
├── Jarvis.sln
├── schemas/
│   └── ipc/
│       ├── types.proto
│       ├── envelope.proto
│       └── commands.proto
├── src/
│   ├── dotnet/
│   │   ├── Jarvis.Domain/
│   │   │   ├── Entities/          # DesktopSession.cs, ActionExecution.cs, TaskSaga.cs
│   │   │   ├── ValueObjects/      # ScreenPoint.cs, PhysicalRect.cs, ConfidenceScore.cs, UiElementNode.cs, FrameDescriptor.cs
│   │   │   ├── Events/            # IDomainEvent.cs, IntentResolvedEvent.cs, KillSwitchTriggeredEvent.cs
│   │   │   └── Primitives/        # Result.cs, DomainError.cs
│   │   ├── Jarvis.Application/
│   │   │   ├── Ports/             # IPerceptionPort.cs, IInputActuationPort.cs, IReasoningPort.cs, IEventBus.cs, ISafetyPolicyGate.cs, IIdempotencyLedger.cs
│   │   │   └── UseCases/          # ResolveIntentUseCase.cs, ExecuteDesktopActionUseCase.cs
│   │   ├── Jarvis.Adapters.Ipc/
│   │   │   ├── Generated/         # protoc C# output (excluded from doc/lint/clone gates)
│   │   │   ├── NamedPipeRpcServer.cs
│   │   │   ├── MmfFrameRingWriter.cs
│   │   │   └── ProtobufDomainMapper.cs
│   │   ├── Jarvis.Adapters.Windows/
│   │   │   ├── UiaPerceptionAdapter.cs, WgcCaptureAdapter.cs, WinRtOcrAdapter.cs
│   │   │   ├── SendInputActuationAdapter.cs, GlobalHookKillSwitchAdapter.cs, Sapi5TtsFallbackAdapter.cs
│   │   └── Jarvis.Host.Windows/   # WPF net11.0-windows10.0.26100.0 Composition Root, HUD, Supervisor
│   └── python/
│       └── jarvis_worker/
│           ├── domain/            # models.py, errors.py
│           ├── application/       # verify_action_use_case.py, escalate_perception_use_case.py, ports.py
│           ├── adapters/
│           │   ├── generated/     # protoc Python output (excluded from doc/lint/clone gates)
│           │   ├── ipc/           # named_pipe_client.py, mmf_frame_reader.py, proto_mapper.py
│           │   ├── vision/        # opencv_verifier.py, template_matcher.py
│           │   ├── audio/         # silero_vad_adapter.py, faster_whisper_adapter.py, piper_tts_adapter.py
│           │   └── llm/           # openvino_genai_adapter.py, ollama_adapter.py, context_builder.py
│           └── host/              # main.py, circuit_breaker.py
└── tests/
    ├── dotnet/
    │   ├── Jarvis.Domain.Tests/
    │   ├── Jarvis.Application.Tests/
    │   └── Jarvis.Adapters.Tests/
    └── python/
        ├── unit/
        ├── contract/
        └── integration/
```

### 3.2 Concrete Protobuf Contracts (`schemas/ipc/`)

#### `schemas/ipc/types.proto`
```protobuf
syntax = "proto3";

package jarvis.ipc.v1;

option csharp_namespace = "Jarvis.Adapters.Ipc.Generated";

/// Physical screen coordinate supporting negative multi-monitor offsets (-32768..32767).
message ScreenPoint {
  int32 physical_x = 1;
  int32 physical_y = 2;
}

/// Physical screen bounding rectangle with non-negative width and height.
message PhysicalRect {
  int32 x = 1;
  int32 y = 2;
  int32 width = 3;
  int32 height = 4;
}

/// Normalized confidence score clamped to [0.0, 1.0].
message ConfidenceScore {
  double value = 1;
}

/// Immutable UI Automation node snapshot produced by .NET UIA adapter.
message UiElementNode {
  string element_id = 1;
  string control_type = 2;
  string name = 3;
  string automation_id = 4;
  PhysicalRect bounds = 5;
  bool is_enabled = 6;
  bool is_offscreen = 7;
  repeated string supported_patterns = 8;
  repeated UiElementNode children = 9;
}

/// Word-level OCR extraction result from WinRT OCR.
message OcrWord {
  string text = 1;
  PhysicalRect bounds = 2;
}

/// Metadata describing a captured frame written into the MMF ring buffer.
message FrameDescriptor {
  uint64 frame_sequence = 1;
  int32 slot_index = 2;
  int32 width = 3;
  int32 height = 4;
  int32 stride_bytes = 5;
  int64 timestamp_qpc_ticks = 6;
  PhysicalRect dirty_region = 7;
  int32 monitor_offset_x = 8;
  int32 monitor_offset_y = 9;
  double dpi_scale = 10;
}
```

#### `schemas/ipc/envelope.proto`
```protobuf
syntax = "proto3";

package jarvis.ipc.v1;

import "google/protobuf/any.proto";
import "google/protobuf/timestamp.proto";

option csharp_namespace = "Jarvis.Adapters.Ipc.Generated";

/// Discriminates command, event, query, and reply messages on the control pipe.
enum MessageKind {
  MESSAGE_KIND_UNSPECIFIED = 0;
  MESSAGE_KIND_COMMAND = 1;
  MESSAGE_KIND_EVENT = 2;
  MESSAGE_KIND_QUERY = 3;
  MESSAGE_KIND_REPLY = 4;
}

/// Structured error payload returned on failed IPC operations.
message ErrorDetail {
  string code = 1;
  string message = 2;
  bool retryable = 3;
}

/// Mandatory IPC envelope wrapping every message on \\.\pipe\WindowsJarvis.Control.v1.
message EventEnvelope {
  string event_id = 1;
  string event_type = 2;
  MessageKind message_kind = 3;
  google.protobuf.Timestamp timestamp_utc = 4;
  string correlation_id = 5;
  string causation_id = 6;
  string aggregate_id = 7;
  string aggregate_type = 8;
  uint32 schema_version = 9;
  string idempotency_key = 10;
  string traceparent = 11;
  google.protobuf.Any payload = 12;
  ErrorDetail error = 13;
}
```

#### `schemas/ipc/commands.proto`
```protobuf
syntax = "proto3";

package jarvis.ipc.v1;

import "types.proto";

option csharp_namespace = "Jarvis.Adapters.Ipc.Generated";

/// Canonical 5-tool + done identifiers locked to docs/prompts/system-prompt-v1.md.
enum ToolName {
  TOOL_NAME_UNSPECIFIED = 0;
  TOOL_NAME_OPEN_APP = 1;
  TOOL_NAME_CLICK_ELEMENT = 2;
  TOOL_NAME_TYPE_TEXT = 3;
  TOOL_NAME_HOTKEY = 4;
  TOOL_NAME_WAIT_FOR_CHANGE = 5;
  TOOL_NAME_DONE = 6;
}

/// Mouse button modes for click_element.
enum MouseButton {
  MOUSE_BUTTON_UNSPECIFIED = 0;
  MOUSE_BUTTON_LEFT = 1;
  MOUSE_BUTTON_RIGHT = 2;
  MOUSE_BUTTON_DOUBLE = 3;
}

/// Arguments for open_app tool.
message OpenAppArgs {
  string app_name = 1;
  repeated string args = 2;
  int32 wait_ms = 3;
}

/// Arguments for click_element tool supporting signed multi-monitor coordinates.
message ClickElementArgs {
  string target_id = 1;
  MouseButton button = 2;
  int32 x = 3;
  int32 y = 4;
}

/// Arguments for type_text tool.
message TypeTextArgs {
  string text = 1;
  string target_id = 2;
  bool clear_first = 3;
  bool submit_enter = 4;
}

/// Arguments for hotkey tool (1..4 keys from canonical allowlist).
message HotkeyArgs {
  repeated string keys = 1;
}

/// Arguments for wait_for_change tool.
message WaitForChangeArgs {
  string region = 1;
  int32 timeout_ms = 2;
  double min_delta = 3;
}

/// Arguments for done tool.
message DoneArgs {
  string summary = 1;
  bool success = 2;
}

/// Canonical tool call payload matching {"tool","args","confidence","reason"}.
message ToolCall {
  ToolName tool = 1;
  ConfidenceScore confidence = 2;
  string reason = 3;
  oneof args {
    OpenAppArgs open_app = 10;
    ClickElementArgs click_element = 11;
    TypeTextArgs type_text = 12;
    HotkeyArgs hotkey = 13;
    WaitForChangeArgs wait_for_change = 14;
    DoneArgs done = 15;
  }
}

/// Request sent from Python voice/reasoning to .NET actuation port.
message ActuationCommand {
  string command_id = 1;
  ToolCall tool_call = 2;
  bool requires_hitl_approval = 3;
}

/// Receipt returned by .NET actuation port after SafetyPolicyGate and SendInput.
message ActionReceipt {
  string command_id = 1;
  bool executed = 2;
  bool from_idempotency_cache = 3;
  uint64 post_action_frame_seq = 4;
  string block_reason = 5;
}

/// Request from .NET to Python Tier 2 reasoning worker on Tier 1 miss.
message EscalateReasoningRequest {
  string user_command = 1;
  UiElementNode foreground_tree = 2;
  repeated OcrWord ocr_words = 3;
  FrameDescriptor frame = 4;
  int32 remaining_task_tokens = 5;
  int32 step_index = 6;
}

/// Response from Python Tier 2 reasoning worker.
message EscalateReasoningResponse {
  ToolCall tool_call = 1;
  int32 tokens_consumed = 2;
  string provider_used = 3;
  bool escalated_to_human = 4;
}

/// Request from .NET to Python OpenCV verifier to check ROI pixel delta.
message VerifyPostActionRequest {
  uint64 pre_frame_seq = 1;
  uint64 post_frame_seq = 2;
  PhysicalRect roi = 3;
  double min_delta = 4;
}

/// Verification outcome returned by Python OpenCV verifier.
message VerifyPostActionResponse {
  bool changed = 1;
  double observed_delta = 2;
}

/// Speech utterance emitted by Python Silero VAD + faster-whisper pipeline.
message UserUtteranceEvent {
  string transcript = 1;
  string detected_language = 2;
  ConfidenceScore confidence = 3;
}

/// Preemptive kill-switch notification emitted by .NET hook adapter.
message KillSwitchSignal {
  string reason = 1;
  bool pause_only = 2;
  int64 qpc_ticks = 3;
}

/// Periodic liveness ping/pong between .NET supervisor and Python worker.
message HeartbeatPing {
  int64 sent_qpc_ticks = 1;
}

/// Liveness acknowledgement from Python worker.
message HeartbeatPong {
  int64 echoed_qpc_ticks = 1;
  uint64 working_set_bytes = 2;
  bool tier2_model_loaded = 3;
}
```

### 3.3 Concrete C# Domain & Port Contracts (`Jarvis.Domain` & `Jarvis.Application`)

```csharp
namespace Jarvis.Domain.ValueObjects;

/// <summary>
/// Represents a physical desktop coordinate supporting negative multi-monitor offsets.
/// </summary>
/// <param name="PhysicalX">Signed horizontal coordinate in physical pixels (-32768..32767).</param>
/// <param name="PhysicalY">Signed vertical coordinate in physical pixels (-32768..32767).</param>
public readonly record struct ScreenPoint(int PhysicalX, int PhysicalY);

/// <summary>
/// Represents a physical screen bounding box with validated non-negative dimensions.
/// </summary>
public readonly record struct PhysicalRect
{
    /// <summary>Gets the left coordinate in physical pixels.</summary>
    public int X { get; }

    /// <summary>Gets the top coordinate in physical pixels.</summary>
    public int Y { get; }

    /// <summary>Gets the rectangle width in physical pixels.</summary>
    public int Width { get; }

    /// <summary>Gets the rectangle height in physical pixels.</summary>
    public int Height { get; }

    /// <summary>
    /// Initializes a validated <see cref="PhysicalRect"/>.
    /// </summary>
    /// <param name="x">Left coordinate.</param>
    /// <param name="y">Top coordinate.</param>
    /// <param name="width">Non-negative width.</param>
    /// <param name="height">Non-negative height.</param>
    /// <exception cref="ArgumentOutOfRangeException">Thrown when width or height is negative.</exception>
    public PhysicalRect(int x, int y, int width, int height)
    {
        if (width < 0) throw new ArgumentOutOfRangeException(nameof(width));
        if (height < 0) throw new ArgumentOutOfRangeException(nameof(height));
        X = x;
        Y = y;
        Width = width;
        Height = height;
    }

    /// <summary>Gets the geometric center point of the rectangle.</summary>
    public ScreenPoint Center => new(X + Width / 2, Y + Height / 2);

    /// <summary>Gets a value indicating whether the rectangle has zero area.</summary>
    public bool IsEmpty => Width == 0 || Height == 0;
}

/// <summary>
/// Represents a normalized confidence value clamped to [0.0, 1.0].
/// </summary>
public readonly record struct ConfidenceScore
{
    /// <summary>Gets the validated confidence scalar.</summary>
    public double Value { get; }

    private ConfidenceScore(double value) => Value = value;

    /// <summary>
    /// Creates a <see cref="ConfidenceScore"/> if the input lies within [0.0, 1.0].
    /// </summary>
    /// <param name="value">Raw confidence score.</param>
    /// <returns>A validated <see cref="ConfidenceScore"/>.</returns>
    /// <exception cref="ArgumentOutOfRangeException">Thrown when value is outside [0.0, 1.0].</exception>
    public static ConfidenceScore Create(double value) =>
        value is >= 0.0 and <= 1.0
            ? new ConfidenceScore(value)
            : throw new ArgumentOutOfRangeException(nameof(value));
}

/// <summary>
/// Immutable snapshot of a Windows UI Automation element.
/// </summary>
/// <param name="ElementId">Stable runtime element identifier within the current snapshot.</param>
/// <param name="ControlType">UIA control type name.</param>
/// <param name="Name">Accessible element name.</param>
/// <param name="AutomationId">Developer-assigned AutomationId.</param>
/// <param name="Bounds">Physical screen bounding rectangle.</param>
/// <param name="IsEnabled">Whether the element is enabled for interaction.</param>
/// <param name="IsOffscreen">Whether the element is currently clipped or offscreen.</param>
/// <param name="SupportedPatterns">UIA patterns supported by the element.</param>
/// <param name="Children">Child UIA nodes.</param>
public sealed record UiElementNode(
    string ElementId,
    string ControlType,
    string Name,
    string AutomationId,
    PhysicalRect Bounds,
    bool IsEnabled,
    bool IsOffscreen,
    IReadOnlyList<string> SupportedPatterns,
    IReadOnlyList<UiElementNode> Children);

/// <summary>
/// Metadata describing a frame written into the shared memory ring buffer.
/// </summary>
/// <param name="FrameSequence">Monotonic frame sequence number.</param>
/// <param name="SlotIndex">Ring buffer slot index [0..3].</param>
/// <param name="Width">Frame width in pixels.</param>
/// <param name="Height">Frame height in pixels.</param>
/// <param name="StrideBytes">Row stride in bytes.</param>
/// <param name="TimestampQpcTicks">Capture timestamp in QPC ticks.</param>
/// <param name="DirtyRegion">Changed region relative to the captured surface.</param>
/// <param name="MonitorOffsetX">Virtual-screen X offset of the captured monitor/window.</param>
/// <param name="MonitorOffsetY">Virtual-screen Y offset of the captured monitor/window.</param>
/// <param name="DpiScale">Effective DPI scale factor.</param>
public sealed record FrameDescriptor(
    ulong FrameSequence,
    int SlotIndex,
    int Width,
    int Height,
    int StrideBytes,
    long TimestampQpcTicks,
    PhysicalRect DirtyRegion,
    int MonitorOffsetX,
    int MonitorOffsetY,
    double DpiScale);
```

```csharp
namespace Jarvis.Application.Ports;

/// <summary>
/// Driven port for native Windows desktop perception (DXGI/WGC, UIA, WinRT OCR).
/// </summary>
public interface IPerceptionPort
{
    /// <summary>
    /// Captures the foreground monitor or active window into the MMF ring buffer.
    /// </summary>
    /// <param name="targetHwnd">Optional window handle; null targets the foreground monitor.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>Frame metadata on success, or a domain error on capture failure.</returns>
    Task<Result<FrameDescriptor>> CaptureFrameAsync(nint? targetHwnd, CancellationToken ct);

    /// <summary>
    /// Queries the foreground window UI Automation tree up to the specified depth.
    /// </summary>
    /// <param name="maxDepth">Maximum tree traversal depth.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>Root <see cref="UiElementNode"/> or a domain error.</returns>
    Task<Result<UiElementNode>> QueryForegroundUiTreeAsync(int maxDepth, CancellationToken ct);

    /// <summary>
    /// Extracts OCR words from the specified physical region using WinRT OCR.
    /// </summary>
    /// <param name="region">Target physical screen region.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>Ordered list of recognized words.</returns>
    Task<Result<IReadOnlyList<OcrWord>>> ExtractOcrTextAsync(PhysicalRect region, CancellationToken ct);
}

/// <summary>
/// Driven port for OS input actuation after safety gate clearance.
/// </summary>
public interface IInputActuationPort
{
    /// <summary>
    /// Executes a validated actuation command via SendInput or UIA patterns.
    /// </summary>
    /// <param name="command">Actuation command with idempotency key.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>Execution receipt indicating whether actuation occurred or was deduplicated.</returns>
    Task<Result<ActionReceipt>> ExecuteAsync(ActuationCommand command, CancellationToken ct);

    /// <summary>
    /// Determines whether the target window runs at higher integrity (UIPI boundary).
    /// </summary>
    /// <param name="hwnd">Target window handle.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>True when the window is elevated above the host process.</returns>
    Task<bool> IsWindowElevatedAsync(nint hwnd, CancellationToken ct);
}

/// <summary>
/// Driven port bridging to the Python 3.13 Tier 2 reasoning and OpenCV verification worker.
/// </summary>
public interface IReasoningPort
{
    /// <summary>
    /// Escalates an unresolved Tier 1 observation to Tier 2 reasoning.
    /// </summary>
    /// <param name="request">Bounded observation and remaining token budget.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>Schema-validated tool plan or human-fallback directive.</returns>
    Task<Result<ActionPlan>> EscalateAsync(EscalateReasoningRequest request, CancellationToken ct);

    /// <summary>
    /// Verifies post-action visual change between two MMF frame sequences.
    /// </summary>
    /// <param name="preFrameSeq">Frame sequence captured prior to actuation.</param>
    /// <param name="postFrameSeq">Frame sequence captured after actuation.</param>
    /// <param name="roi">Region of interest to inspect.</param>
    /// <param name="minDelta">Minimum fractional pixel delta threshold.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>Verification outcome with observed delta.</returns>
    Task<Result<VerificationOutcome>> VerifyPostActionAsync(
        ulong preFrameSeq,
        ulong postFrameSeq,
        PhysicalRect roi,
        double minDelta,
        CancellationToken ct);
}

/// <summary>
/// Synchronous pre-actuation safety gate enforcing UIPI, sensitive-window blocklists, and HITL policy.
/// </summary>
public interface ISafetyPolicyGate
{
    /// <summary>
    /// Evaluates whether the proposed actuation command is permitted on the current foreground window.
    /// </summary>
    /// <param name="command">Proposed actuation command.</param>
    /// <param name="foregroundHwnd">Current foreground window handle.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>Policy decision indicating allow, require-HITL, or deny.</returns>
    Task<PolicyDecision> EvaluateAsync(ActuationCommand command, nint foregroundHwnd, CancellationToken ct);
}

/// <summary>
/// Bounded LRU/TTL ledger preventing duplicate SendInput execution on retried commands.
/// </summary>
public interface IIdempotencyLedger
{
    /// <summary>
    /// Attempts to retrieve a previously committed receipt for the given idempotency key.
    /// </summary>
    /// <param name="idempotencyKey">Unique key from the event envelope.</param>
    /// <param name="receipt">Cached receipt when found.</param>
    /// <returns>True if the key was already committed within the active TTL window.</returns>
    bool TryGet(string idempotencyKey, out ActionReceipt? receipt);

    /// <summary>
    /// Records a committed receipt under the given idempotency key.
    /// </summary>
    /// <param name="idempotencyKey">Unique key from the event envelope.</param>
    /// <param name="receipt">Executed actuation receipt.</param>
    void Record(string idempotencyKey, ActionReceipt receipt);
}

/// <summary>
/// In-process bounded event bus with back-pressure and correlation propagation.
/// </summary>
public interface IEventBus
{
    /// <summary>
    /// Publishes an enveloped domain event to registered subscribers.
    /// </summary>
    /// <typeparam name="TEvent">Domain event type.</typeparam>
    /// <param name="envelope">Metadata-wrapped domain event.</param>
    /// <param name="ct">Cancellation token.</param>
    ValueTask PublishAsync<TEvent>(EventEnvelope<TEvent> envelope, CancellationToken ct)
        where TEvent : IDomainEvent;

    /// <summary>
    /// Subscribes an asynchronous handler to a specific domain event type.
    /// </summary>
    /// <typeparam name="TEvent">Domain event type.</typeparam>
    /// <param name="handler">Callback invoked for each published envelope.</param>
    /// <returns>Subscription handle disposed on teardown.</returns>
    IDisposable Subscribe<TEvent>(Func<EventEnvelope<TEvent>, CancellationToken, ValueTask> handler)
        where TEvent : IDomainEvent;
}
```

### 3.4 Concrete Python Domain & Port Contracts (`src/python/jarvis_worker/`)

```python
from __future__ import annotations

from dataclasses import dataclass
from typing import Literal, Protocol


@dataclass(frozen=True, slots=True)
class ScreenPoint:
    """Physical screen coordinate supporting negative multi-monitor offsets."""

    physical_x: int
    physical_y: int

    def __post_init__(self) -> None:
        """Validate signed 16-bit desktop coordinate bounds."""
        if not (-32768 <= self.physical_x <= 32767):
            raise ValueError(f"physical_x out of range: {self.physical_x}")
        if not (-32768 <= self.physical_y <= 32767):
            raise ValueError(f"physical_y out of range: {self.physical_y}")


@dataclass(frozen=True, slots=True)
class PhysicalRect:
    """Immutable physical bounding rectangle with non-negative dimensions."""

    x: int
    y: int
    width: int
    height: int

    def __post_init__(self) -> None:
        """Enforce non-negative width and height invariants."""
        if self.width < 0 or self.height < 0:
            raise ValueError("PhysicalRect width and height must be non-negative")


@dataclass(frozen=True, slots=True)
class ToolCallDecision:
    """Validated canonical 5-tool or done decision emitted by Tier 2 reasoning."""

    tool: Literal["open_app", "click_element", "type_text", "hotkey", "wait_for_change", "done"]
    args: dict[str, object]
    confidence: float
    reason: str

    def __post_init__(self) -> None:
        """Enforce normalized confidence bounds."""
        if not (0.0 <= self.confidence <= 1.0):
            raise ValueError(f"confidence out of range: {self.confidence}")


@dataclass(frozen=True, slots=True)
class VerificationOutcome:
    """Result of OpenCV post-action frame-diff verification."""

    changed: bool
    observed_delta: float


class MmfFrameReaderPort(Protocol):
    """Driven port for zero-copy reading from Local\\WindowsJarvis.FrameRing.v1."""

    def read_slot_view(self, frame_sequence: int) -> memoryview | None:
        """Return a zero-copy BGRA memoryview if the sequence is still resident and untorn."""
        ...


class VerifierPort(Protocol):
    """Application port for Tier 1 OpenCV post-action verification."""

    async def verify_roi_change(
        self,
        pre_frame_seq: int,
        post_frame_seq: int,
        roi: PhysicalRect,
        min_delta: float,
    ) -> VerificationOutcome:
        """Compare pre and post frames within ROI and report whether delta >= min_delta."""
        ...


class ReasoningPort(Protocol):
    """Driven port for Tier 2A local (OpenVINO/Ollama) or opt-in Tier 2B reasoning."""

    async def plan_next_tool(
        self,
        user_command: str,
        sanitized_observation: str,
        remaining_tokens: int,
    ) -> ToolCallDecision:
        """Produce one schema-validated ToolCallDecision within the token budget."""
        ...
```

### 3.5 MMF Ring Buffer Binary Layout & Synchronization
```text
Shared Memory Name : Local\WindowsJarvis.FrameRing.v1
Readiness Event    : Local\WindowsJarvis.FrameEvent.v1 (auto-reset EventWaitHandle)
Total Size         : 4,096 B Header + (4 × 33,554,432 B Slots) = 134,221,824 B (~128.004 MB)

Header (4,096 bytes, 64-byte cache-line aligned):
  0x000  uint32  Magic (0x4A525653 "JRVS")
  0x004  uint32  SchemaVersion (1)
  0x008  uint32  SlotCount (4)
  0x00C  uint32  SlotCapacityBytes (33,554,432)
  0x040  uint64  WriteSequence (atomic Interlocked.Exchange by .NET after memcpy)
  0x080  uint64  ReadSequence  (atomic update by Python after ROI crop/read)
  0x0C0  SlotMeta[4] (64 B each: FrameSeq, Width, Height, Stride, QpcTicks, DirtyRect[4], OffsetX, OffsetY, DpiScale)
```
- **Torn-Read Guard:** Python reads `seq_before = WriteSequence`, maps `slot = seq_before % 4` via `np.frombuffer`, copies/crops the ROI, then re-reads `seq_after = WriteSequence`. If `seq_after != seq_before` and `seq_after - seq_before >= 4`, the slot was overwritten mid-read and Python discards the frame and reads the latest slot.

### 3.6 Sequence & State Flows

#### End-to-End Tier 1 -> Tier 2 -> Actuation -> Kill-Switch Sequence
```mermaid
sequenceDiagram
    autonumber
    participant PyAudio as Python VAD/Whisper
    participant DotNet as .NET 11 Host (Tier 0 + Gate)
    participant MMF as MMF Ring + FrameEvent
    participant PyAI as Python OpenCV / Tier 2A
    participant OS as Windows OS (UIA/SendInput)

    PyAudio->>DotNet: UserUtteranceEvent (Named Pipe Protobuf)
    DotNet->>DotNet: ResolveIntentUseCase (Tier 0 < 15ms)
    alt Tier 0 Miss
        DotNet->>OS: QueryForegroundUiTreeAsync (Tier 1)
        DotNet->>MMF: Write BGRA frame + Set FrameEvent
        DotNet->>PyAI: EscalateReasoningRequest (Named Pipe)
        PyAI->>PyAI: ContextBundle (<=2000 tok) + OpenVINO Arc
        PyAI-->>DotNet: EscalateReasoningResponse (ToolCall)
    end
    DotNet->>DotNet: SafetyPolicyGate + IdempotencyLedger
    opt High-Risk Action
        DotNet->>DotNet: Open WPF HITL Modal (Suspend >25 DIP Mouse Hook)
    end
    DotNet->>OS: SendInput / UIA Invoke
    DotNet->>MMF: Capture Post-Action Frame
    DotNet->>PyAI: VerifyPostActionRequest
    PyAI-->>DotNet: VerifyPostActionResponse (changed=true)
```

#### `TaskSaga` State Machine
```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> RoutingTier0: UserUtterance / Text
    RoutingTier0 --> SafetyGate: Tier 0 Match (>= 0.95)
    RoutingTier0 --> PerceivingTier1: Tier 0 Miss
    PerceivingTier1 --> SafetyGate: UIA/OCR Target Found
    PerceivingTier1 --> ReasoningTier2: Tier 1 Miss
    ReasoningTier2 --> SafetyGate: Valid ToolCall
    ReasoningTier2 --> AwaitingHitl: CB[local] OPEN / HumanFallback
    SafetyGate --> AwaitingHitl: Requires HITL Approval
    SafetyGate --> Actuating: Policy ALLOW
    SafetyGate --> Aborted: Sensitive Window / UIPI Block
    AwaitingHitl --> Actuating: User Approve
    AwaitingHitl --> Aborted: Esc / Deny
    Actuating --> Verifying: SendInput Complete
    Verifying --> PerceivingTier1: Delta < 0.5% (Retry <= 2)
    Verifying --> Completed: Verified / Tool=done
    RoutingTier0 --> PausedByKillSwitch: Esc / >25 DIP Mouse
    PerceivingTier1 --> PausedByKillSwitch: Esc / >25 DIP Mouse
    Actuating --> PausedByKillSwitch: Esc / >25 DIP Mouse
    PausedByKillSwitch --> Idle: User Resume / Reset
    Completed --> [*]
    Aborted --> [*]
```

### 3.7 Error Handling, Resilience & OpenTelemetry (OTel) Spans
- **Retry & DLQ:** Transient Named Pipe RPC failures retry `k = 3` times (`100 ms, 200 ms, 400 ms` + jitter, capped at `30 s`). Non-retryable schema errors or exhausted commands are written to `%LocalAppData%\WindowsJarvis\dlq\` with `event_id`, `correlation_id`, `error.code`, and serialized payload.
- **Circuit Breaker (`Python` Tier 2A):** Sliding window `N = 10`, opens at `50%` failure, `3` `HALF-OPEN` probes. When `CB[local] == OPEN` and Tier 2B Cloud is disabled (default), `EscalateReasoningResponse.escalated_to_human = true` triggers the WPF HITL / human fallback path.
- **Security Gates (`.NET` & `Python`):**
  - `.NET` `SafetyPolicyGate` blocks **all** perception and actuation when foreground window matches `KeePass`, `1Password`, or `Winlogon`, or when `IsWindowElevatedAsync` detects UIPI mismatch.
  - `Python` Aho-Corasick pre-filter replaces detected prompt-injection substrings in `<untrusted_screen_data>` with `[REDACTED_UNTRUSTED_INJECTION]` and logs a structured security event.
- **OTel Trace Propagation:** `EventEnvelope.traceparent` carries W3C Trace Context across `\\.\pipe\WindowsJarvis.Control.v1`.
  - **Mandatory Spans:** `jarvis.command.pipeline` (root) -> `jarvis.tier0.match`, `jarvis.tier1.perceive`, `jarvis.tier2.reason`, `jarvis.safety.gate`, `jarvis.actuation.execute`, `jarvis.verify.diff`, `jarvis.ipc.pipe.rpc`.
  - **Mandatory Span Attributes:** `jarvis.correlation_id`, `jarvis.causation_id`, `jarvis.tier` (`0|1|2`), `jarvis.tool`, `jarvis.idempotency_hit`, `jarvis.latency_ms`, `jarvis.outcome`.

### 3.8 Triad Test Strategy (Positive, Negative, Edge-Case)
| Suite / Layer | Positive Tests | Negative Tests | Edge-Case Tests | Execution Environment |
|:---|:---|:---|:---|:---|
| **`Jarvis.Domain.Tests`** | Valid `PhysicalRect`, `ConfidenceScore`, negative multi-monitor `ScreenPoint` (`-1920, 0`) | Negative `Width`/`Height` throws `ArgumentOutOfRangeException`; `ConfidenceScore(1.2)` throws | Zero-area `PhysicalRect(0,0,0,0)` `IsEmpty == true`; boundary `ScreenPoint(-32768, 32767)` | `windows-latest` CI |
| **`Jarvis.Application.Tests`** | Tier 0 `ResolveIntentUseCase` resolves app launch `< 15 ms`; `IdempotencyLedger` returns cached receipt | UIPI elevated window or `KeePass` foreground returns `Deny`; expired TTL re-executes | Kill-switch `CancellationToken` aborts in-flight `ExecuteDesktopActionUseCase` `< 50 ms`; `T_max = 15` halt | `windows-latest` CI |
| **`Jarvis.Adapters.Tests` & `tests/python/contract/`** | Protobuf round-trip C# <-> Python for all 6 canonical tools + `EventEnvelope` | Malformed length prefix or unknown `ToolName` routed to DLQ without crash | MMF `WriteSequence` wrap-around & torn-read detection (`seq_after - seq_before >= 4`); `> 4K` monitor downscale | `windows-latest` CI (Protobuf) + Self-Hosted Win11 (MMF/DXGI/Hooks) |
