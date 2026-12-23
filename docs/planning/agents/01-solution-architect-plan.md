# 01 — Solution Architect Implementation Plan: Windows Jarvis

**Agent:** `solution-architect` (`agents/solution-architect/agent.md`)  
**Skills Cited:**
- `skills/clean-architecture/SKILL.md` (v2.0.1) — Dependency Rule, Bounded Contexts, Aggregates, Value Objects, Hexagonal Ports & Adapters, Package-by-Feature, M1–M6
- `skills/system-design/SKILL.md` — Capacity Estimation, Modular Monolith + Two-Process Split, Back-of-Envelope Math, Circuit Breakers, Bulkhead Isolation, Failure Mode Analysis, M1–M9
- `skills/event-driven-architecture/SKILL.md` (v2.0.0) — Domain vs Integration Events, Commands vs Events, Event Metadata Envelope, Idempotency, Back-Pressure, Dead-Letter Queues, Schema Evolution, M1–M7

**Target Host Baseline:** Windows 11 (`NT 10.0.26320.0`), `.NET 11.0.101`, `Python 3.13.17`, `15.4 GB` System RAM, `Intel(R) Arc(TM)` Graphics (iGPU, shared system memory).

---

## 1. Non-Functional Requirements & Capacity Estimation

### 1.1 Explicit NFR Targets
| Metric | Target | Rationale |
|:---|:---|:---|
| **Tier 0 Latency (p50 / p99)** | `< 15 ms` / `< 50 ms` | Deterministic OS hotkeys, app launch, window snap; zero LLM, zero screen capture |
| **Tier 1 Latency (p50 / p99)** | `< 120 ms` / `< 300 ms` | UIA tree query + WinRT OCR + OpenCV template/frame-diff verification |
| **Tier 2 Latency (p50 / p99)** | `< 1.2 s` / `< 3.0 s` (local) / `< 6.0 s` (cloud) | Rare escalation (`<= 15–30%` of commands) via local 3B–7B model or optional cloud API |
| **Kill-Switch Abort Latency** | `< 50 ms` hard ceiling | Exogenous `Esc` / physical mouse move > 25 px must halt actuation immediately |
| **Memory Budget (15.4 GB RAM)** | `<= 6.5 GB` peak combined | Leaves `>= 8.9 GB` for Windows 11 OS + user applications + Intel Arc shared VRAM |
| **Availability / Stability** | `99.9%` local session uptime | Supervisor auto-restarts crashed Python worker in `< 2 s` without losing .NET OS Host |

### 1.2 Memory & Bandwidth Capacity Estimation (`system-design` M5)
- **Raw Frame Ring Buffer (MMF):**
  - 1080p BGRA (`1920 × 1080 × 4 B`) = `8.29 MB` per frame; 4K (`3840 × 2160 × 4 B`) = `33.18 MB` per frame.
  - 4-slot ring buffer (1 write, 1 read, 2 spare): `4 × 33.18 MB = 132.7 MB` fixed virtual/physical commitment (zero heap churn).
  - At `30 FPS` peak capture: `30 × 33.18 MB/s = 995 MB/s` memory-copy bandwidth — trivial for RAM (`~50 GB/s`), impossible over JSON/HTTP, and `~10×` faster via MMF zero-copy than Named Pipe serialization.
- **Process Memory Partitioning (15.4 GB Host):**
  - `.NET 11 OS Host`: `120–220 MB` working set (UIA, WGC/DXGI, WinRT OCR, SendInput, Tray/Overlay).
  - `Python 3.13 Perception/AI Worker`: `350–600 MB` baseline (OpenCV + Silero VAD + `faster-whisper` INT8); spikes to `~4.5–5.5 GB` only when Tier 2 local 3B–7B INT4 model is loaded on Intel Arc iGPU.
  - **Concurrency / Pool Sizing (`system-design` M2 Little's Law):**
    - Active command pipeline concurrency `L = 1` (single foreground desktop focus), burst event rate `λ ≈ 60 events/s` (hooks + frame notifications), avg event handler `W ≈ 5 ms` -> `L_events = 60 × 0.005 = 0.3` in-flight. Bounded `64`-slot event channel absorbs `10×` burst without allocation.

---

## 2. Clean Architecture Layers & The Dependency Rule

Windows Jarvis is structured as a **Modular Monolith with Hexagonal (Ports & Adapters) boundaries** split across two cooperating local OS processes: the **.NET 11 OS Host** (Control + Native Windows I/O) and the **Python 3.13 Perception/AI Worker** (Computer Vision + Audio + LLM Escalation).

```
┌─────────────────────────────────────────────────────────────────────────┐
│  Frameworks & Drivers (Outermost — Volatile)                            │
│  .NET: Win32 SendInput, IUIAutomation, WGC/DXGI, WinRT OCR, WinUI/WPF   │
│  Python: OpenCV, faster-whisper, OpenVINO/Ollama, NamedPipe/MMF Client  │
├─────────────────────────────────────────────────────────────────────────┤
│  Interface Adapters (Anti-Corruption Layer)                             │
│  NamedPipeRpcServer/Client, MmfFrameRingAdapter, UiaTreeMapper,         │
│  Protobuf/MessagePackSerializer, ActionResultPresenter                  │
├─────────────────────────────────────────────────────────────────────────┤
│  Application Layer (Use Cases — Orchestration)                          │
│  ResolveIntentUseCase, ExecuteDesktopActionUseCase,                     │
│  VerifyActionEffectUseCase, EscalatePerceptionUseCase                   │
│  Owns Ports: IPerceptionPort, IInputActuationPort, IReasoningPort,      │
│              IEventBus                                                  │
├─────────────────────────────────────────────────────────────────────────┤
│  Domain Layer (Entities & Value Objects — Innermost, Zero Deps)         │
│  Entities: DesktopSession, ActionExecution, TaskSaga                    │
│  Value Objects: ScreenPoint, PhysicalRect, UiElementNode,               │
│                 ActionIntent, ConfidenceScore, CorrelationId            │
│  Domain Events: IntentResolved, ActionExecuted, KillSwitchTriggered     │
└─────────────────────────────────────────────────────────────────────────┘
         ▲ Dependency Rule: ALL source dependencies point INWARD ONLY ▲
```

### 2.1 Dependency Rule Enforcement
1. **Domain Layer (`Jarvis.Domain`)**: Pure C# (and mirrored Pydantic/dataclass value schemas in Python). Zero imports of `System.Windows`, `WinRT`, `OpenCV`, `NamedPipe`, or LLM SDKs. Enforces invariants (e.g., `PhysicalRect` non-negative width/height; `ConfidenceScore` clamped `[0.0, 1.0]`; destructive `ActionIntent` requires `ApprovalToken`).
2. **Application Layer (`Jarvis.Application`)**: Single-responsibility Use Cases (`V(G) <= 10` per `clean-architecture` M2). Depends *only* on `Jarvis.Domain` and narrow Port interfaces (`IPerceptionPort`, `IInputActuationPort`, `IReasoningPort`, `IEventBus`).
3. **Interface Adapters (`Jarvis.Adapters.*`)**: Translates external OS/IPC shapes into Domain Value Objects via an **Anti-Corruption Layer (ACL)** (e.g., raw COM `IUIAutomationElement` -> immutable `UiElementNode`).
4. **Frameworks & Drivers (`Jarvis.Host.Windows`, `jarvis_worker`)**: Composition root (`ServiceCollection`), Named Pipe server/client, MMF lifecycle, and native APIs.

### 2.2 Bounded Contexts & Data Ownership Map
| Bounded Context | Process Owner | Owned State / Aggregates | Cross-Context Contract |
|:---|:---|:---|:---|
| **OS & Actuation Context** | `.NET 11 OS Host` | `DesktopSession`, `MonitorTopology`, `HookState`, `UipiBoundaryStatus` | Emits `KillSwitchTriggered`, `UiTreeCaptured`; executes `PerformInputAction` |
| **Perception & CV Context** | `Python 3.13 Worker` | `FrameRingConsumer`, `TemplateCache`, `VadAudioBuffer` | Reads MMF frames; emits `VisualTargetLocated`, `FrameDiffVerified` |
| **Routing & Reasoning Context** | `Python 3.13 Worker` | `TaskSaga`, `ActionHistory`, `CircuitBreakerState` | Consumes `UserCommandReceived`; emits `ActionIntentCommand` |
| **Safety & Audit Context** | `.NET 11 OS Host` | `PolicyGate`, `IdempotencyLedger`, `AuditLog` | Final synchronous gate before `SendInput` |

---

## 3. Hexagonal Ports & Adapters (Exact Interface Contracts)

All ports follow ISP (`clean-architecture` §21 — narrow, client-specific interfaces) and return explicit `Result<T>` / domain outcomes.

### 3.1 Core Value Objects
```csharp
namespace Jarvis.Domain.ValueObjects;

public readonly record struct ScreenPoint(int PhysicalX, int PhysicalY);

public readonly record struct PhysicalRect(int X, int Y, int Width, int Height)
{
    public ScreenPoint Center => new(X + Width / 2, Y + Height / 2);
    public bool IsEmpty => Width <= 0 || Height <= 0;
}

public readonly record struct ConfidenceScore(double Value)
{
    public static ConfidenceScore Create(double v) =>
        v is >= 0.0 and <= 1.0 ? new(v) : throw new ArgumentOutOfRangeException(nameof(v));
}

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

public sealed record FrameDescriptor(
    ulong FrameSequence,
    int SlotIndex,
    int Width,
    int Height,
    int StrideBytes,
    long TimestampQpcTicks,
    PhysicalRect DirtyRegion);
```

### 3.2 Driving & Driven Port Interfaces
```csharp
namespace Jarvis.Application.Ports;

public interface IPerceptionPort
{
    Task<Result<FrameDescriptor>> CaptureFrameAsync(
        nint? targetHwnd,
        CancellationToken ct);

    Task<Result<UiElementNode>> QueryForegroundUiTreeAsync(
        int maxDepth,
        CancellationToken ct);

    Task<Result<IReadOnlyList<OcrWord>>> ExtractOcrTextAsync(
        PhysicalRect region,
        CancellationToken ct);
}

public interface IInputActuationPort
{
    Task<Result<ActionReceipt>> ExecuteAsync(
        ActuationCommand command,
        CancellationToken ct);

    Task<bool> IsWindowElevatedAsync(nint hwnd, CancellationToken ct);
}

public interface IReasoningPort
{
    Task<Result<ActionPlan>> ResolveIntentAsync(
        IntentRequest request,
        CancellationToken ct);

    Task<Result<VerificationOutcome>> VerifyPostActionAsync(
        ulong preFrameSeq,
        ulong postFrameSeq,
        PhysicalRect roi,
        CancellationToken ct);
}

public interface IEventBus
{
    ValueTask PublishAsync<TEvent>(EventEnvelope<TEvent> envelope, CancellationToken ct)
        where TEvent : IDomainEvent;

    IDisposable Subscribe<TEvent>(Func<EventEnvelope<TEvent>, CancellationToken, ValueTask> handler)
        where TEvent : IDomainEvent;
}
```

### 3.3 Module / Solution Layout
```text
windows-jarvis/
├── src/
│   ├── Jarvis.Domain/                  # Entities, Value Objects, Domain Events (0 external deps)
│   ├── Jarvis.Application/             # Use Cases, Ports (IPerceptionPort, etc.), Policy Gates
│   ├── Jarvis.Adapters.Ipc/            # NamedPipe transport, Protobuf/MsgPack codecs, MMF ring
│   ├── Jarvis.Adapters.Windows/        # UIA, WGC/DXGI, WinRT OCR, SendInput, Hooks, Speech
│   ├── Jarvis.Host.Windows/            # .NET 11 Composition Root, Tray/Overlay UI, Supervisor
│   └── jarvis_worker/                  # Python 3.13 Perception & Cognitive Worker
│       ├── domain/                     # Mirrored immutable schemas & invariants
│       ├── application/                # Tier 0/1/2 routing, verification use cases
│       ├── adapters/
│       │   ├── ipc/                    # NamedPipe client + mmap zero-copy reader
│       │   ├── vision/                 # OpenCV template matching & absdiff verifier
│       │   ├── audio/                  # Silero VAD + faster-whisper
│       │   └── llm/                    # OpenVINO / Ollama / optional cloud adapter
│       └── main.py                     # Worker composition root
└── tests/
    ├── Jarvis.Domain.Tests/
    ├── Jarvis.Application.Tests/
    ├── Jarvis.Adapters.Tests/
    └── python/
```

---

## 4. Two-Process IPC Architecture (.NET 11 OS Host <-> Python 3.13 Worker)

### 4.1 Architecture Decision Record (ADR-001): Two-Process Split & Dual-Channel IPC
- **Context:** `.NET 11` excels at STA COM (`IUIAutomation`), WinRT (`Windows.Media.Ocr`, WGC), and zero-overhead `[LibraryImport]` Win32 `SendInput`. `Python 3.13` excels at OpenCV, Silero VAD, `faster-whisper`, and OpenVINO/LLM orchestration. Hosting Python in-process via Python.NET creates GIL/STA deadlocks; running everything in Python incurs COM marshaling overhead and fragile Win32 hook latency.
- **Decision:** Split into two processes communicating over a **Dual-Channel Local IPC**:
  1. **Control & Event Plane:** Bidirectional Windows **Named Pipes** (`\\.\pipe\WindowsJarvis.Control.v1`, `PipeOptions.Asynchronous`) framed with `[4-byte little-endian uint32 length][payload]` using **MessagePack** (or **Protobuf** via `.proto` contract for strict schema evolution).
  2. **Bulk Frame Data Plane:** **Memory-Mapped File (MMF)** (`Local\WindowsJarvis.FrameRing.v1`) acting as a lock-free **4-slot SPSC (Single-Producer, Single-Consumer) Ring Buffer** for zero-copy raw BGRA frames.
- **Consequences:**
  - (+) Zero-copy frame handoff (`< 0.1 ms` signaling vs `~15–40 ms` pipe serialization for 4K frames).
  - (+) Crash isolation: if Python OOMs or segfaults in native CV/ONNX, `.NET` OS Host keeps the Kill Switch alive and restarts the worker.
  - (-) Requires explicit MMF slot synchronization and ACL hardening (`Local\` + current user SID only).
- **Alternatives Rejected:** Local HTTP/REST (`~5–15 ms` JSON overhead, frame base64 bloat); gRPC over TCP (unnecessary loopback network stack & firewall prompts); single-process Python (`ctypes`/`comtypes` STA fragility).

### 4.2 MMF Zero-Copy Frame Ring Buffer Layout
```text
Shared Memory Name: Local\WindowsJarvis.FrameRing.v1
Total Size: 4 KB Header + (4 slots × 33,554,432 bytes [4K BGRA max]) ≈ 128.004 MB

[Header: 4096 bytes, 64-byte cache-line aligned]
  Offset 0x00: uint32  Magic (0x4A525653 "JRVS")
  Offset 0x04: uint32  SchemaVersion (1)
  Offset 0x08: uint32  SlotCount (4)
  Offset 0x0C: uint32  SlotCapacityBytes (33,554,432)
  Offset 0x40: uint64  WriteSequence (atomic, updated by .NET producer after memcpy)
  Offset 0x80: uint64  ReadSequence  (atomic, updated by Python consumer after OpenCV read)
  Offset 0xC0: SlotMeta[4] (each 64 bytes: FrameSeq, Width, Height, Stride, QpcTicks, DirtyRect[4])

[Slot 0 .. Slot 3]: Raw BGRA pixels written directly from DXGI/WGC staging texture.
```
- **Synchronization:** `.NET` writes to `slot = WriteSequence % 4`, issues `MemoryBarrier` / `Interlocked.Exchange`, and emits a lightweight `ScreenFrameReady` control notification over the Named Pipe (or named `EventWaitHandle` `Local\WindowsJarvis.FrameEvent.v1`). Python reads `slot = latestSeq % 4` without copying into Python heap until ROI crop (`np.frombuffer(mm, dtype=np.uint8, count=..., offset=...)` zero-copy view).

---

## 5. Event Envelope Schema, Back-Pressure & Idempotency

### 5.1 Standard Event Envelope (`event-driven-architecture` §4)
Every command and event crossing `IEventBus` or the Named Pipe carries this mandatory envelope:
```json
{
  "eventId": "0193a8b2-7c4d-7000-8a1f-3e9c1b2d4f00",
  "eventType": "jarvis.perception.ScreenStateCaptured",
  "messageKind": "EVENT",
  "timestampUtc": "2026-12-23T11:48:20.123456Z",
  "correlationId": "corr-9921a4",
  "causationId": "cmd-8810b1",
  "aggregateId": "session-01",
  "aggregateType": "DesktopSession",
  "schemaVersion": 1,
  "idempotencyKey": "act-9921a4-step-02",
  "payload": {}
}
```
- **Schema Evolution Rule (`event-driven-architecture` M6):** `FULL` compatibility via Protobuf/MessagePack field numbers/optional defaults. Never reuse removed field numbers; mark removed fields `reserved`.

### 5.2 Back-Pressure & Delivery Semantics (`event-driven-architecture` M2)
| Stream / Message Class | Delivery Guarantee | Back-Pressure Policy | Rationale |
|:---|:---|:---|:---|
| **Live Hook & Frame Signals** (`ScreenFrameReady`, `MouseMoved`) | **At-most-once** | **Drop-oldest** in bounded `64`-slot `Channel<T>` / ring buffer | Stale frames or old cursor positions have zero value; unbounded queues cause memory exhaustion and lag |
| **Input Actuation Commands** (`PerformClick`, `TypeText`, `Hotkey`) | **At-least-once + Idempotent Consumer** (Effectively-once) | **Bounded queue (depth 8)** + reject new tasks when busy | Duplicate `SendInput` would double-click or double-type; must deduplicate |
| **Kill-Switch Events** (`KillSwitchTriggered`) | **Preemptive Priority** | **Out-of-band atomic flag + `CancellationTokenSource.Cancel()`** | Must bypass normal queues (`< 50 ms` SLA) |

### 5.3 Idempotency & Dead-Letter Handling
- **Idempotency Ledger:** `.NET` Safety Gate maintains an in-memory LRU + ring buffer (`capacity = 4,096` keys, `TTL = 5 min`) of executed `idempotencyKey` values. Re-delivered `PerformInputAction` commands with an already-committed key return the cached `ActionReceipt` without re-invoking `SendInput`.
- **Dead-Letter Queue (DLQ) & Retry:** Failed IPC commands that exhaust `k = 3` retries (exponential backoff `100ms, 200ms, 400ms` + jitter) or fail schema validation are routed to an in-memory/file-backed `DeadLetterLog` (`%LocalAppData%\WindowsJarvis\dlq\`) with `eventId`, `correlationId`, `errorCode`, and `rawPayload` for deterministic post-mortem inspection.

---

## 6. Tier 0 / Tier 1 / Tier 2 End-to-End Data Flow

```mermaid
flowchart LR
    IN["Voice / Text / Hotkey"] --> T0{"Tier 0: Deterministic\n(< 50ms, $0)"}
    T0 -->|"Match >= 0.95"| GATE["Safety Policy Gate\n& Idempotency Check"]
    T0 -->|"Miss"| T1{"Tier 1: Native Perception\n(UIA + WinOCR + OpenCV)\n(50-300ms, $0)"}
    T1 -->|"Target Found >= 0.85"| GATE
    T1 -->|"Ambiguous / Multi-step"| T2{"Tier 2: Rare LLM\n(Local Arc / Cloud)\n(0.8-6.0s)"}
    T2 -->|"Schema-Valid ActionPlan"| GATE
    GATE -->|"ALLOW"| ACT["IInputActuationPort\n(SendInput / UIA)"]
    ACT --> VER["Post-Action Verifier\n(MMF Frame Diff + UIA)"]
    VER -->|"Delta < 0.5% (Retry <= 2)"| T1
    VER -->|"Success / Complete"| DONE["TTS / Overlay Feedback"]
```

1. **Tier 0 (`< 50 ms`, 0 LLM, 0 Screen Capture):** `ResolveIntentUseCase` matches normalized utterance against deterministic OS command grammar (launch app, volume, lock, snap window). Dispatches `ActuationCommand` directly to `SafetyPolicyGate` -> `IInputActuationPort`.
2. **Tier 1 (`50–300 ms`, 0 LLM):** `IPerceptionPort.QueryForegroundUiTreeAsync()` fetches cached UIA tree. If target element is found, `IInputActuationPort` executes; otherwise `IPerceptionPort.CaptureFrameAsync()` writes to MMF and `Windows.Media.Ocr` / Python OpenCV `matchTemplate` locates coordinates. `VerifyPostActionAsync` checks `absdiff` ROI delta (`>= 0.5%`).
3. **Tier 2 (Rare Escalation):** Triggered only on Tier 1 miss, multi-step goal, or `2×` verification failure. `EscalatePerceptionUseCase` packs minimal differential UIA/OCR context (`< 2,000` tokens) and invokes `IReasoningPort`, which returns a schema-validated `ActionPlan` routed back through `SafetyPolicyGate`.

---

## 7. Failure Mode Analysis & Mitigations
| Dependency / Component | Failure Mode | Blast Radius | Graceful Degradation & Recovery |
|:---|:---|:---|:---|
| **Python 3.13 Worker** | Crash / OOM / Hang | Tier 1 OpenCV & Tier 2 LLM unavailable | `.NET` Host heartbeat (`2 s` ping, `3` misses) kills & restarts worker; Tier 0 remains 100% operational |
| **Named Pipe IPC** | Broken pipe / Desync | Cross-process commands stall | Exponential reconnect (`100ms -> 2s`); pending non-idempotent commands aborted safely |
| **MMF Ring Buffer** | Producer faster than consumer | Frame tearing if unsynchronized | Atomic `WriteSequence` + 4-slot ring ensures reader checks `seq_after == seq_before`; drops stale frames |
| **Tier 2 LLM Provider** | Timeout / 429 / 5xx | Complex multi-step tasks fail | Circuit breaker opens at `50%` failure over `60 s` (`30 s` cooldown); falls back to Tier 1 prompt/user ask |
| **UIPI / Elevated Window** | `ERROR_ACCESS_DENIED` | Cannot inspect or click Admin UI | Detect integrity mismatch via `IsWindowElevatedAsync`, abort action, notify user via TTS/Overlay |

---

## 8. Step-by-Step Implementation Checklist
- [ ] **Step 1:** Create solution `WindowsJarvis.sln` with `Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`, and Python package `jarvis_worker`.
- [ ] **Step 2:** Implement `Jarvis.Domain` immutable value objects (`ScreenPoint`, `PhysicalRect`, `UiElementNode`, `ConfidenceScore`) and domain events with zero external dependencies.
- [ ] **Step 3:** Define `IPerceptionPort`, `IInputActuationPort`, `IReasoningPort`, `IEventBus`, and `EventEnvelope<T>` in `Jarvis.Application`.
- [ ] **Step 4:** Define `.proto` / MessagePack schemas for all commands/events and generate C# + Python codecs.
- [ ] **Step 5:** Implement `MmfFrameRingBuffer` (4-slot SPSC, `Local\WindowsJarvis.FrameRing.v1`) in `Jarvis.Adapters.Ipc` and `jarvis_worker/adapters/ipc/`.
- [ ] **Step 6:** Implement Named Pipe server (`.NET`) + async client (`Python`) with length-prefixed framing, heartbeat, and process supervisor.
- [ ] **Step 7:** Implement `IdempotencyLedger` and `DeadLetterLog` in `Jarvis.Application` / `Jarvis.Adapters.Ipc`.
- [ ] **Step 8:** Wire `ResolveIntentUseCase`, `ExecuteDesktopActionUseCase`, and `VerifyActionEffectUseCase` with unit tests using in-memory port fakes (`clean-architecture` §27).
