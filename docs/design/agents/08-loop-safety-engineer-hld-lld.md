# Agent 08 HLD & LLD: `loop-safety-engineer`

> **System:** Windows Jarvis (Local-First Desktop Automation Agent)  
> **Agent:** `08` — `loop-safety-engineer` (Domain 51: Loop Termination Safety, Alarms & HITL Topology)  
> **Target Runtimes:** `.NET 11` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`) & `Python 3.13` (`jarvis_worker` OpenCV/Tier 2 verification telemetry)  
> **Status:** Design Complete — Aligned to All 10 Locked Cross-Agent Resolutions & Agent 08 Doubts

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Ownership & Boundaries
- **Owned by Agent 08 (`loop-safety-engineer`):**
  1. **Formal Termination & Exit Reachability:** Disjunctive exit predicate $X = X_{\text{goal}} \cup X_{\text{stagnation}} \cup X_{\text{kill}} \cup X_{\text{cap}}$ and monotone variant function $W_t = T_{\max} - t$ ($T_{\max} = 15$) proving unconditional termination.
  2. **Exogenous Hardware Kill Switch (`X_kill`):** Dedicated OS-thread Win32 `WH_KEYBOARD_LL` + `WH_MOUSE_LL` watchdog (`GlobalHookKillSwitchAdapter`), completely isolated from LLM reasoning and `TaskSaga` self-reported state.
  3. **Livelock & Oscillation Alarms:** ROI-scoped OpenCV stagnation detector (`X_stagnation`, $< 0.5\%$ visual delta for $k = 3$ consecutive **mutating** steps) and `(tool_name, target_id, ui_state_hash)` ping-pong oscillation detector ($\rho_{\text{alt}} > 0.7$ over $W = 4$).
  4. **HITL Confirmation Gates (`P1` & `P3`):** Graph edges $h = (G, \dashv, R)$ with `30s` deterministic `deny`/`abort` timeout, dual-modality confirmation (non-focus-stealing WPF HITL Modal + voice `"approve"` / `"deny"` / `modify(δ)`), and foreground focus restoration.
- **Handed Off / Integrated Boundaries:**
  - **Runtime Execution & Circuit Breakers (`Agent 07` — `harness-engineering-architect`):** Enforces `T_max = 15`, `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, and `stopWhen(s_t)` callbacks.
  - **WPF Overlay & Modal Rendering (`Agent 02` / `Agent 14`):** Renders click-through HUD and non-focus-stealing WPF HITL Modal (`net11.0-windows10.0.26100.0`, `AllowsTransparency="True"`).
  - **Sensitive Window & Injection Defense (`Agent 09`):** `ISafetyPolicyGate` blocks all perception + input on `KeePass`/`1Password`/`Winlogon`; Aho-Corasick redacts `[REDACTED_UNTRUSTED_INJECTION]` before Tier 2.

### 1.2 Locked Decisions Applied (10 Cross-Agent Conflicts + 5 Agent Doubts)
1. **Kill Switch Mouse Filtering & DPI Scaling (Conflict #9, Doubt #1):** `WH_MOUSE_LL` filters synthetic agent moves via Win32 `LLMHF_INJECTED` (`MSLLHOOKSTRUCT.flags & 0x01`). Non-injected physical mouse movement accumulates Euclidean displacement in **device-independent pixels (DIPs)** scaled by the active monitor's `DPI / 96.0`. Crossing **`25 DIP`** cumulative delta within a **`100 ms`** sliding window triggers `X_kill` and **pauses** `TaskSaga`.
2. **Kill Switch `Esc` Scoping & Swallow Semantics (Conflict #9, Doubt #2):** `WH_KEYBOARD_LL` treats `VK_ESCAPE` as global `X_kill` **only while a `TaskSaga` is active**. When `TaskSaga` is `Idle`, `Esc` passes through untouched (`CallNextHookEx`). On active abort, `Esc` is **swallowed** (`return (nint)1`) so it does not dismiss the user's underlying application dialog.
3. **HITL Modal Hook Suspension & Scoping (Conflict #9):** Opening the WPF HITL Modal (`P1` or `P3`) transitions the kill-switch scope to `HitlModalOpen`: the global `> 25 DIP` mouse hook is **suspended** (allowing the user to move the mouse to click `Approve` / `Deny` / `Take Over`), and `Esc` inside the modal maps deterministically to **`Deny`** (not global abort-with-swallow). Closing the modal restores the prior foreground `HWND` before `TaskSaga` resumes.
4. **ROI-Scoped Stagnation on Mutating Steps Only (Doubt #3):** `X_stagnation` evaluates `< 0.5%` (`0.005`) perceptual pixel/SSIM delta over the **active-window / target ROI** (never full desktop) across `k = 3` consecutive **mutating** tools (`click_element`, `type_text`, `hotkey`, `open_app`). Non-mutating `wait_for_change` and `done` turns are excluded from the `k = 3` counter.
5. **Ping-Pong Oscillation Tuple (Doubt #4):** Computed over `(tool_name, target_id, ui_state_hash)` transitions across a sliding window of $W = 4$ steps. Triggering $\rho_{\text{alt}} > 0.7$ (exact 2-step cycle repeating $\ge 2$ times): 1st occurrence injects a damping / monotone-progress constraint; 2nd occurrence in the same `TaskSaga` escalates to `P3`. (All references to non-roster `loop-mathematics-expert` removed.)
6. **Dual-Modality HITL & `modify(δ)` Format (Doubt #5, Conflict #5 & #6):** `P1` and `P3` present the non-focus-stealing WPF HITL Modal **and** listen for voice commands (`"approve"` / `"deny"` / correction phrase via Python `Silero VAD + faster-whisper` primary or `.NET` SAPI5 fallback). `modify(δ)` injects a short text/voice correction into the next Tier 2 `ContextBundle` (`<= 2,000` tokens, `system_tokens <= 600`).
7. **Canonical Tool Catalog & Multi-Monitor Coordinates (Conflict #3):** All `P1` irreversible-action classifiers and `X_stagnation` filters target the locked `system-prompt-v1.md` catalog (`open_app`, `click_element(target_id)`, `type_text(clear_first, submit_enter)`, `hotkey`, `wait_for_change`, `done(success: bool)`) with multi-monitor coordinates `[-32768..32767]`.
8. **Project Layout & IPC (Conflicts #1, #2, #7, #8):** `.NET 11` classes live under `src/dotnet/Jarvis.Application/` and `src/dotnet/Jarvis.Adapters.Windows/` in `Jarvis.sln`; IPC uses Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` (Protobuf `.proto` in `schemas/ipc/`) and `Local\WindowsJarvis.FrameEvent.v1`. Tier 0 (`< 50 ms`) and Tier 1 (`50–300 ms`, Zero-LLM) run in `.NET`; Tier 2A (`openvino-genai` / `Ollama`) runs in Python with Tier 2B Cloud disabled by default (`CB[local] == OPEN` escalates to `P3` `human_fallback`).
9. **CI Hardware Partitioning (Conflict #10):** `windows-latest` runs unit, contract, static, and replay-first tests with mocked `IInputHookSource` / `IForegroundWindowProvider`; self-hosted Windows 11 hardware runs live `WH_KEYBOARD_LL`/`WH_MOUSE_LL`, multi-DPI (`150%`/`200%`), and `4–8h` soak tests.

---

## 2. High-Level Design (HLD)

### 2.1 Formal Termination & Safety Architecture
Every `TaskSaga` executes within the bounded tuple $(S, T, E, X)$ with monotone variant function:
$$W_t = T_{\max} - t, \quad T_{\max} = 15, \quad t_0 = 0$$
Because every step increments $t \leftarrow t + 1$ unconditionally, $W_{t+1} = W_t - 1 < W_t$ on $\mathbb{N}$, guaranteeing that $X = X_{\text{goal}} \cup X_{\text{stagnation}} \cup X_{\text{kill}} \cup X_{\text{cap}}$ is reached in at most $15$ steps.

```mermaid
flowchart TD
    subgraph OSThread["Dedicated Win32 Hook Thread (Exogenous Watchdog)"]
        WH_K["WH_KEYBOARD_LL\n(VK_ESCAPE)"]
        WH_M["WH_MOUSE_LL\n(!LLMHF_INJECTED & >25 DIP / 100ms)"]
        SCOPE{"Hook Scope"}
        WH_K --> SCOPE
        WH_M --> SCOPE
        SCOPE -->|"Idle"| PASS["Pass Through (CallNextHookEx)"]
        SCOPE -->|"ActiveSaga"| KILL["Emit KillSwitchTriggered\n(Swallow Esc, Pause TaskSaga)"]
        SCOPE -->|"HitlModalOpen"| MODAL_KEY["Suspend >25 DIP Mouse\nEsc = Modal Deny"]
    end

    subgraph AppCore["Jarvis.Application (Tier 0 / Loop Safety)"]
        SAGA["TaskSaga (W_t = 15 - t)"]
        STAG["StagnationDetector\n(ROI delta < 0.5% x 3 mutating)"]
        PING["PingPongDetector\n((tool, target, ui_hash) rho_alt > 0.7, W=4)"]
        P1["P1 Gate: Irreversible Action\n(30s -> Deny)"]
        P3["P3 Gate: Exhaustion / CB Open\n(30s -> Abort)"]
    end

    subgraph Modal["WPF HITL Modal + Voice (Dual Modality)"]
        UI["Non-Focus-Stealing WPF Modal\n+ Piper/SAPI5 + Whisper/VAD"]
    end

    KILL -->|"X_kill"| SAGA
    SAGA -->|"Mutating Step"| STAG
    SAGA -->|"Every Step"| PING
    STAG -->|"X_stagnation"| P3
    PING -->|"1st Hit: Damp"| SAGA
    PING -->|"2nd Hit"| P3
    SAGA -->|"Irreversible Tool"| P1
    P1 -->|"Set HitlModalOpen"| SCOPE
    P3 -->|"Set HitlModalOpen"| SCOPE
    P1 <-->|"Approve / Deny / Modify / 30s"| UI
    P3 <-->|"TakeOver / RetryHint / 30s"| UI
    UI -->|"Restore Foreground HWND\nReset Scope -> ActiveSaga"| SAGA
```

### 2.2 Upstream & Downstream Contracts
| Direction | Component | Contract / Signal | Purpose |
|---|---|---|---|
| **Upstream** | `Win32` (`user32.dll`) | `WH_KEYBOARD_LL`, `WH_MOUSE_LL`, `GetDpiForMonitor` | Exogenous hardware interrupt signals independent of LLM/UI loop. |
| **Upstream** | `Jarvis.Adapters.Ipc` (`NamedPipeRpcServer`) | `VerificationOutcome` (ROI pixel/SSIM delta, `ui_state_hash`) | Feeds `StagnationDetector` and `PingPongDetector` after each mutating action. |
| **Upstream** | `Jarvis.Host.Windows` (Voice Adapter) | `HitlVoiceCommand` (`Approve`, `Deny`, `Modify(delta)`, `TakeOver`) | Hands-free confirmation/denial for `P1` and `P3` gates. |
| **Downstream** | `TaskSaga` (`Jarvis.Domain.Entities`) | `KillSwitchTriggeredEvent`, `LoopSafetyDecision` | Pauses/aborts saga, enforces $W_t$, or transitions to `AwaitingHitl`. |
| **Downstream** | `ISafetyPolicyGate` (`Jarvis.Application.Ports`) | `PolicyDecision` (`Allow`, `RequireHitl`, `Deny`) | Blocks irreversible actions (`P1`) until dual-modality approval or `30s` timeout. |
| **Downstream** | `Jarvis.Host.Windows` (WPF HITL Modal) | `HitlPromptRequest` / `HitlModalScopeToken` | Opens non-focus-stealing modal, suspends `> 25 DIP` mouse hook, restores focus. |

### 2.3 Non-Functional Requirements (NFRs) & SLOs
| Metric | Target SLO | Enforcement Mechanism |
|---|---|---|
| **Kill Switch Latency (`X_kill`)** | `< 15 ms` p99 (hook callback to `CancellationTokenSource.Cancel()`) | Dedicated high-priority STA/message-pump OS thread; zero allocations or blocking I/O in `LowLevelHookProc`. |
| **Hook Callback Overhead** | `< 100 µs` per mouse/keyboard event | O(1) ring buffer for `100 ms` mouse delta; immediate `CallNextHookEx` when `Idle`. |
| **HITL Modal Timeout Determinism** | `30,000 ms ± 50 ms` | Monotonic `TimeProvider` / `PeriodicTimer` in `HitlGateCoordinator`; deterministic `Deny` (`P1`) or `Abort` (`P3`). |
| **Focus Preservation** | `100%` foreground `HWND` restoration on modal close | `WS_EX_NOACTIVATE` on WPF window + `GetForegroundWindow()` / `SetForegroundWindow()` guard. |
| **False-Positive Kill Rate** | `0%` on synthetic `SendInput` or `HitlModalOpen` | Strict `LLMHF_INJECTED` bitmask check + explicit `HitlScopeGuard` disposal. |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact File Paths (`Jarvis.Application` & `Jarvis.Adapters.Windows`)
```text
src/dotnet/
├── Jarvis.Application/
│   ├── Safety/
│   │   ├── LoopSafetyModels.cs          # LoopSafetyScope, KillSwitchReason, HitlGateType, HitlOutcome, StagnationState
│   │   ├── StagnationDetector.cs        # ROI-scoped <0.5% delta x 3 mutating steps (excludes wait_for_change)
│   │   ├── PingPongDetector.cs          # (tool_name, target_id, ui_state_hash) rho_alt > 0.7 over W=4
│   │   └── HitlGateCoordinator.cs       # P1 & P3 orchestration, 30s timeout, dual-modality & scope suspension
│   └── Ports/
│       └── IKillSwitchService.cs        # Port for scope transitions (Idle / ActiveSaga / HitlModalOpen) & X_kill events
└── Jarvis.Adapters.Windows/
    └── Safety/
        ├── NativeHookInterop.cs         # P/Invoke SetWindowsHookEx, CallNextHookEx, GetDpiForMonitor, LLMHF_INJECTED
        └── GlobalHookKillSwitchAdapter.cs # Dedicated OS thread WH_KEYBOARD_LL + WH_MOUSE_LL (25 DIP / 100 ms)
```

### 3.2 Concrete C# Implementations

#### 3.2.1 `src/dotnet/Jarvis.Application/Safety/LoopSafetyModels.cs` & `IKillSwitchService.cs`
```csharp
namespace Jarvis.Application.Safety;

/// <summary>
/// Defines the active operational scope controlling how global hardware hooks behave.
/// </summary>
public enum LoopSafetyScope
{
    Idle = 0,
    ActiveSaga = 1,
    HitlModalOpen = 2
}

/// <summary>
/// Identifies the hardware signal that triggered an exogenous kill switch interrupt.
/// </summary>
public enum KillSwitchReason
{
    EscapeKey = 0,
    PhysicalMouseDeltaExceeded = 1
}

/// <summary>
/// Identifies the HITL gate topology edge being evaluated.
/// </summary>
public enum HitlGateType
{
    P1ApproveIrreversible = 0,
    P3EscalateExhaustion = 1
}

/// <summary>
/// Represents the resolved human decision or deterministic timeout outcome for a HITL gate.
/// </summary>
public enum HitlDecisionKind
{
    Approve = 0,
    Deny = 1,
    Modify = 2,
    TakeOver = 3,
    RetryWithHint = 4,
    TimedOut = 5
}

/// <summary>
/// Immutable result returned by <see cref="HitlGateCoordinator"/> after modal/voice resolution.
/// </summary>
/// <param name="Decision">The resolved decision kind.</param>
/// <param name="ModificationText">Optional user correction text when <see cref="Decision"/> is Modify or RetryWithHint.</param>
public sealed record HitlGateResult(HitlDecisionKind Decision, string? ModificationText = null);

/// <summary>
/// Represents a single step observation used by <see cref="PingPongDetector"/>.
/// </summary>
/// <param name="ToolName">Canonical tool name from system-prompt-v1.</param>
/// <param name="TargetId">Target element identifier or coordinate key.</param>
/// <param name="UiStateHash">Perceptual or UIA tree hash observed after execution.</param>
public sealed record LoopStepSignature(string ToolName, string TargetId, string UiStateHash);
```

```csharp
using Jarvis.Application.Safety;

namespace Jarvis.Application.Ports;

/// <summary>
/// Controls the exogenous Win32 hardware kill-switch watchdog and its operational scope.
/// </summary>
public interface IKillSwitchService : IAsyncDisposable
{
    /// <summary>
    /// Occurs on the watchdog thread pool dispatcher when an active <see cref="LoopSafetyScope.ActiveSaga"/> is interrupted.
    /// </summary>
    event EventHandler<KillSwitchReason>? KillSwitchTriggered;

    /// <summary>
    /// Occurs when the user presses Escape while <see cref="LoopSafetyScope.HitlModalOpen"/> is active.
    /// </summary>
    event EventHandler? HitlModalEscapePressed;

    /// <summary>
    /// Gets the current hook enforcement scope.
    /// </summary>
    LoopSafetyScope CurrentScope { get; }

    /// <summary>
    /// Starts the dedicated OS hook thread and installs low-level keyboard and mouse hooks.
    /// </summary>
    /// <param name="ct">Cancellation token for startup.</param>
    Task StartAsync(CancellationToken ct);

    /// <summary>
    /// Atomically updates the active hook scope.
    /// </summary>
    /// <param name="scope">Target operational scope.</param>
    void SetScope(LoopSafetyScope scope);
}
```

#### 3.2.2 `src/dotnet/Jarvis.Adapters.Windows/Safety/NativeHookInterop.cs` & `GlobalHookKillSwitchAdapter.cs`
```csharp
using System.Runtime.InteropServices;

namespace Jarvis.Adapters.Windows.Safety;

/// <summary>
/// Win32 P/Invoke declarations for low-level input hooks, DPI queries, and foreground window restoration.
/// </summary>
internal static partial class NativeHookInterop
{
    internal const int WhKeyboardLl = 13;
    internal const int WhMouseLl = 14;
    internal const int WmKeyDown = 0x0100;
    internal const int WmSysKeyDown = 0x0104;
    internal const int WmMouseMove = 0x0200;
    internal const uint VkEscape = 0x1B;
    internal const uint LlmhfInjected = 0x00000001;
    internal const uint LlmhfLowerIlInjected = 0x00000002;
    internal const uint MonitorDefaultToNearest = 0x00000002;
    internal const int MdtEffectiveDpi = 0;

    internal delegate nint LowLevelHookProc(int nCode, nint wParam, nint lParam);

    [StructLayout(LayoutKind.Sequential)]
    internal struct Point
    {
        public int X;
        public int Y;
    }

    [StructLayout(LayoutKind.Sequential)]
    internal struct KbdLlHookStruct
    {
        public uint VkCode;
        public uint ScanCode;
        public uint Flags;
        public uint Time;
        public nuint DwExtraInfo;
    }

    [StructLayout(LayoutKind.Sequential)]
    internal struct MsLlHookStruct
    {
        public Point Pt;
        public uint MouseData;
        public uint Flags;
        public uint Time;
        public nuint DwExtraInfo;
    }

    [LibraryImport("user32.dll", SetLastError = true)]
    internal static partial nint SetWindowsHookExW(int idHook, LowLevelHookProc lpfn, nint hMod, uint dwThreadId);

    [LibraryImport("user32.dll", SetLastError = true)]
    [return: MarshalAs(UnmanagedType.Bool)]
    internal static partial bool UnhookWindowsHookEx(nint hhk);

    [LibraryImport("user32.dll")]
    internal static partial nint CallNextHookEx(nint hhk, int nCode, nint wParam, nint lParam);

    [LibraryImport("user32.dll")]
    internal static partial nint MonitorFromPoint(Point pt, uint dwFlags);

    [LibraryImport("shcore.dll")]
    internal static partial int GetDpiForMonitor(nint hmonitor, int dpiType, out uint dpiX, out uint dpiY);

    [LibraryImport("user32.dll")]
    internal static partial nint GetForegroundWindow();

    [LibraryImport("user32.dll")]
    [return: MarshalAs(UnmanagedType.Bool)]
    internal static partial bool SetForegroundWindow(nint hWnd);

    [LibraryImport("user32.dll")]
    [return: MarshalAs(UnmanagedType.Bool)]
    internal static partial bool GetMessageW(out Msg lpMsg, nint hWnd, uint wMsgFilterMin, uint wMsgFilterMax);

    [LibraryImport("user32.dll")]
    [return: MarshalAs(UnmanagedType.Bool)]
    internal static partial bool PostThreadMessageW(uint idThread, uint msg, nuint wParam, nint lParam);

    [LibraryImport("kernel32.dll")]
    internal static partial uint GetCurrentThreadId();

    [StructLayout(LayoutKind.Sequential)]
    internal struct Msg
    {
        public nint Hwnd;
        public uint Message;
        public nuint WParam;
        public nint LParam;
        public uint Time;
        public Point Pt;
    }
}
```

```csharp
using System.Diagnostics;
using System.Runtime.InteropServices;
using Jarvis.Application.Ports;
using Jarvis.Application.Safety;
using Microsoft.Extensions.Logging;

namespace Jarvis.Adapters.Windows.Safety;

/// <summary>
/// Exogenous hardware kill-switch adapter running Win32 low-level keyboard and mouse hooks on a dedicated OS thread.
/// </summary>
public sealed class GlobalHookKillSwitchAdapter : IKillSwitchService
{
    private const double MouseKillThresholdDip = 25.0;
    private const long MouseWindowMs = 100;
    private const uint WmQuit = 0x0012;
    private const int RingCapacity = 32;

    private readonly TimeProvider _timeProvider;
    private readonly ILogger<GlobalHookKillSwitchAdapter> _logger;
    private readonly (long TimestampMs, double DeltaDip)[] _mouseRing = new (long, double)[RingCapacity];

    private Thread? _hookThread;
    private uint _hookThreadId;
    private nint _keyboardHookHandle;
    private nint _mouseHookHandle;
    private NativeHookInterop.LowLevelHookProc? _keyboardProc;
    private NativeHookInterop.LowLevelHookProc? _mouseProc;
    private int _scope = (int)LoopSafetyScope.Idle;
    private int _ringHead;
    private bool _hasLastPoint;
    private NativeHookInterop.Point _lastPoint;

    /// <summary>
    /// Initializes a new instance of <see cref="GlobalHookKillSwitchAdapter"/>.
    /// </summary>
    /// <param name="timeProvider">Monotonic time provider for 100 ms mouse delta windowing.</param>
    /// <param name="logger">Structured logger.</param>
    public GlobalHookKillSwitchAdapter(TimeProvider timeProvider, ILogger<GlobalHookKillSwitchAdapter> logger)
    {
        _timeProvider = timeProvider;
        _logger = logger;
    }

    /// <inheritdoc />
    public event EventHandler<KillSwitchReason>? KillSwitchTriggered;

    /// <inheritdoc />
    public event EventHandler? HitlModalEscapePressed;

    /// <inheritdoc />
    public LoopSafetyScope CurrentScope => (LoopSafetyScope)Volatile.Read(ref _scope);

    /// <inheritdoc />
    public Task StartAsync(CancellationToken ct)
    {
        if (_hookThread is not null)
        {
            return Task.CompletedTask;
        }

        var ready = new TaskCompletionSource(TaskCreationOptions.RunContinuationsAsynchronously);
        _hookThread = new Thread(() => RunHookLoop(ready))
        {
            IsBackground = true,
            Name = "Jarvis.ExogenousKillSwitchHook",
            Priority = ThreadPriority.Highest
        };
        _hookThread.Start();
        return ready.Task.WaitAsync(ct);
    }

    /// <inheritdoc />
    public void SetScope(LoopSafetyScope scope)
    {
        Volatile.Write(ref _scope, (int)scope);
        _hasLastPoint = false;
        Array.Clear(_mouseRing);
    }

    /// <inheritdoc />
    public ValueTask DisposeAsync()
    {
        if (_hookThreadId != 0)
        {
            NativeHookInterop.PostThreadMessageW(_hookThreadId, WmQuit, 0, 0);
        }

        _hookThread?.Join(TimeSpan.FromSeconds(2));
        return ValueTask.CompletedTask;
    }

    private void RunHookLoop(TaskCompletionSource ready)
    {
        _hookThreadId = NativeHookInterop.GetCurrentThreadId();
        _keyboardProc = KeyboardHookCallback;
        _mouseProc = MouseHookCallback;

        using var process = Process.GetCurrentProcess();
        nint moduleHandle = process.MainModule?.BaseAddress ?? nint.Zero;

        _keyboardHookHandle = NativeHookInterop.SetWindowsHookExW(NativeHookInterop.WhKeyboardLl, _keyboardProc, moduleHandle, 0);
        _mouseHookHandle = NativeHookInterop.SetWindowsHookExW(NativeHookInterop.WhMouseLl, _mouseProc, moduleHandle, 0);

        if (_keyboardHookHandle == nint.Zero || _mouseHookHandle == nint.Zero)
        {
            int err = Marshal.GetLastWin32Error();
            CleanupHooks();
            ready.TrySetException(new InvalidOperationException($"Failed to install Win32 low-level hooks. Win32Error={err}"));
            return;
        }

        ready.TrySetResult();

        while (NativeHookInterop.GetMessageW(out _, nint.Zero, 0, 0))
        {
        }

        CleanupHooks();
    }

    private nint KeyboardHookCallback(int nCode, nint wParam, nint lParam)
    {
        if (nCode < 0)
        {
            return NativeHookInterop.CallNextHookEx(_keyboardHookHandle, nCode, wParam, lParam);
        }

        int msg = (int)wParam;
        if (msg != NativeHookInterop.WmKeyDown && msg != NativeHookInterop.WmSysKeyDown)
        {
            return NativeHookInterop.CallNextHookEx(_keyboardHookHandle, nCode, wParam, lParam);
        }

        var kbd = Marshal.PtrToStructure<NativeHookInterop.KbdLlHookStruct>(lParam);
        if (kbd.VkCode != NativeHookInterop.VkEscape)
        {
            return NativeHookInterop.CallNextHookEx(_keyboardHookHandle, nCode, wParam, lParam);
        }

        LoopSafetyScope scope = CurrentScope;
        if (scope == LoopSafetyScope.Idle)
        {
            return NativeHookInterop.CallNextHookEx(_keyboardHookHandle, nCode, wParam, lParam);
        }

        if (scope == LoopSafetyScope.HitlModalOpen)
        {
            ThreadPool.QueueUserWorkItem(static state => ((GlobalHookKillSwitchAdapter)state!).HitlModalEscapePressed?.Invoke(state, EventArgs.Empty), this);
            return (nint)1;
        }

        _logger.LogWarning("Exogenous kill switch triggered via Escape key.");
        ThreadPool.QueueUserWorkItem(static state => ((GlobalHookKillSwitchAdapter)state!).KillSwitchTriggered?.Invoke(state, KillSwitchReason.EscapeKey), this);
        return (nint)1;
    }

    private nint MouseHookCallback(int nCode, nint wParam, nint lParam)
    {
        if (nCode < 0 || (int)wParam != NativeHookInterop.WmMouseMove)
        {
            return NativeHookInterop.CallNextHookEx(_mouseHookHandle, nCode, wParam, lParam);
        }

        if (CurrentScope != LoopSafetyScope.ActiveSaga)
        {
            return NativeHookInterop.CallNextHookEx(_mouseHookHandle, nCode, wParam, lParam);
        }

        var mouse = Marshal.PtrToStructure<NativeHookInterop.MsLlHookStruct>(lParam);
        if ((mouse.Flags & (NativeHookInterop.LlmhfInjected | NativeHookInterop.LlmhfLowerIlInjected)) != 0)
        {
            return NativeHookInterop.CallNextHookEx(_mouseHookHandle, nCode, wParam, lParam);
        }

        if (!_hasLastPoint)
        {
            _lastPoint = mouse.Pt;
            _hasLastPoint = true;
            return NativeHookInterop.CallNextHookEx(_mouseHookHandle, nCode, wParam, lParam);
        }

        double dx = mouse.Pt.X - _lastPoint.X;
        double dy = mouse.Pt.Y - _lastPoint.Y;
        _lastPoint = mouse.Pt;

        double scale = GetMonitorDpiScale(mouse.Pt);
        double deltaDip = Math.Sqrt((dx * dx) + (dy * dy)) / scale;
        long nowMs = _timeProvider.GetTimestamp() * 1000 / _timeProvider.TimestampFrequency;

        _mouseRing[_ringHead] = (nowMs, deltaDip);
        _ringHead = (_ringHead + 1) % RingCapacity;

        double cumulativeDip = 0.0;
        for (int i = 0; i < RingCapacity; i++)
        {
            if (nowMs - _mouseRing[i].TimestampMs <= MouseWindowMs)
            {
                cumulativeDip += _mouseRing[i].DeltaDip;
            }
        }

        if (cumulativeDip > MouseKillThresholdDip)
        {
            SetScope(LoopSafetyScope.Idle);
            _logger.LogWarning("Exogenous kill switch triggered via physical mouse delta {DeltaDip:F1} DIP.", cumulativeDip);
            ThreadPool.QueueUserWorkItem(static state => ((GlobalHookKillSwitchAdapter)state!).KillSwitchTriggered?.Invoke(state, KillSwitchReason.PhysicalMouseDeltaExceeded), this);
        }

        return NativeHookInterop.CallNextHookEx(_mouseHookHandle, nCode, wParam, lParam);
    }

    private static double GetMonitorDpiScale(NativeHookInterop.Point pt)
    {
        nint monitor = NativeHookInterop.MonitorFromPoint(pt, NativeHookInterop.MonitorDefaultToNearest);
        if (monitor == nint.Zero)
        {
            return 1.0;
        }

        int hr = NativeHookInterop.GetDpiForMonitor(monitor, NativeHookInterop.MdtEffectiveDpi, out uint dpiX, out _);
        return hr == 0 && dpiX >= 96 ? dpiX / 96.0 : 1.0;
    }

    private void CleanupHooks()
    {
        if (_keyboardHookHandle != nint.Zero)
        {
            NativeHookInterop.UnhookWindowsHookEx(_keyboardHookHandle);
            _keyboardHookHandle = nint.Zero;
        }

        if (_mouseHookHandle != nint.Zero)
        {
            NativeHookInterop.UnhookWindowsHookEx(_mouseHookHandle);
            _mouseHookHandle = nint.Zero;
        }
    }
}
```

#### 3.2.3 `src/dotnet/Jarvis.Application/Safety/StagnationDetector.cs` & `PingPongDetector.cs`
```csharp
namespace Jarvis.Application.Safety;

/// <summary>
/// Detects execution livelock when active-window ROI visual delta remains below 0.5% across 3 consecutive mutating steps.
/// </summary>
public sealed class StagnationDetector
{
    private const double MinVisualDelta = 0.005;
    private const int StagnationStreakThreshold = 3;

    private static readonly HashSet<string> MutatingTools = new(StringComparer.Ordinal)
    {
        "click_element",
        "type_text",
        "hotkey",
        "open_app"
    };

    private int _consecutiveStagnantMutatingSteps;

    /// <summary>
    /// Gets the current count of consecutive stagnant mutating steps.
    /// </summary>
    public int ConsecutiveStagnantSteps => _consecutiveStagnantMutatingSteps;

    /// <summary>
    /// Records the post-action ROI visual delta for a tool invocation and evaluates <c>X_stagnation</c>.
    /// </summary>
    /// <param name="toolName">Canonical tool name executed.</param>
    /// <param name="roiVisualDelta">Normalized pixel/SSIM delta in [0.0, 1.0] over the active-window or target ROI.</param>
    /// <returns><c>true</c> when <c>X_stagnation</c> is triggered; otherwise <c>false</c>.</returns>
    public bool RecordStep(string toolName, double roiVisualDelta)
    {
        if (!MutatingTools.Contains(toolName))
        {
            return false;
        }

        if (roiVisualDelta < MinVisualDelta)
        {
            _consecutiveStagnantMutatingSteps++;
        }
        else
        {
            _consecutiveStagnantMutatingSteps = 0;
        }

        return _consecutiveStagnantMutatingSteps >= StagnationStreakThreshold;
    }

    /// <summary>
    /// Resets the stagnation counter after a P3 <c>RetryWithHint</c> intervention.
    /// </summary>
    public void Reset() => _consecutiveStagnantMutatingSteps = 0;
}
```

```csharp
namespace Jarvis.Application.Safety;

/// <summary>
/// Detects ping-pong oscillation over <c>(tool_name, target_id, ui_state_hash)</c> transitions across a 4-step window.
/// </summary>
public sealed class PingPongDetector
{
    private const int WindowSize = 4;
    private const double AlternationThreshold = 0.7;

    private readonly Queue<LoopStepSignature> _window = new(WindowSize);
    private int _oscillationHits;

    /// <summary>
    /// Evaluates whether the latest step produces a ping-pong oscillation (<c>rho_alt &gt; 0.7</c>).
    /// </summary>
    /// <param name="signature">The latest step signature.</param>
    /// <returns>
    /// <c>0</c> for normal progress, <c>1</c> for first oscillation (damp/constrain), or <c>2+</c> for P3 escalation.
    /// </returns>
    public int RecordAndEvaluate(LoopStepSignature signature)
    {
        if (_window.Count == WindowSize)
        {
            _window.Dequeue();
        }

        _window.Enqueue(signature);
        if (_window.Count < WindowSize)
        {
            return 0;
        }

        var items = _window.ToArray();
        int alternatingPairs = 0;
        for (int i = 2; i < items.Length; i++)
        {
            if (items[i] == items[i - 2] && items[i] != items[i - 1])
            {
                alternatingPairs++;
            }
        }

        double rhoAlt = (double)(alternatingPairs + (items[0] == items[2] && items[1] == items[3] && items[0] != items[1] ? 1 : 0)) / (WindowSize - 1);
        if (rhoAlt <= AlternationThreshold)
        {
            return 0;
        }

        _oscillationHits++;
        return _oscillationHits;
    }

    /// <summary>
    /// Clears window state when starting or resetting a saga.
    /// </summary>
    public void Reset()
    {
        _window.Clear();
        _oscillationHits = 0;
    }
}
```

#### 3.2.4 `src/dotnet/Jarvis.Application/Safety/HitlGateCoordinator.cs`
```csharp
using System.Diagnostics;
using Jarvis.Application.Ports;
using Microsoft.Extensions.Logging;

namespace Jarvis.Application.Safety;

/// <summary>
/// Port implemented by the WPF host to display the non-focus-stealing HITL modal and capture foreground HWND.
/// </summary>
public interface IHitlModalPresenter
{
    /// <summary>
    /// Displays the P1 or P3 HITL modal without stealing focus and waits for a UI or voice decision.
    /// </summary>
    /// <param name="gateType">Gate type (P1 irreversible or P3 exhaustion).</param>
    /// <param name="summary">Human-readable action or failure summary.</param>
    /// <param name="ct">Cancellation token (cancelled on 30s timeout or Esc).</param>
    /// <returns>The user's chosen <see cref="HitlGateResult"/>.</returns>
    Task<HitlGateResult> ShowAsync(HitlGateType gateType, string summary, CancellationToken ct);

    /// <summary>
    /// Restores focus to the previously active foreground window handle before resuming actuation.
    /// </summary>
    /// <param name="previousHwnd">Window handle captured prior to opening the modal.</param>
    void RestoreForegroundWindow(nint previousHwnd);

    /// <summary>
    /// Captures the current foreground window handle.
    /// </summary>
    nint CaptureForegroundWindow();
}

/// <summary>
/// Coordinates P1 and P3 HITL confirmation gates with hook-scope suspension, 30s deterministic timeout, and focus restoration.
/// </summary>
public sealed class HitlGateCoordinator
{
    private static readonly TimeSpan GateTimeout = TimeSpan.FromSeconds(30);

    private readonly IKillSwitchService _killSwitch;
    private readonly IHitlModalPresenter _presenter;
    private readonly TimeProvider _timeProvider;
    private readonly ILogger<HitlGateCoordinator> _logger;

    /// <summary>
    /// Initializes a new instance of <see cref="HitlGateCoordinator"/>.
    /// </summary>
    /// <param name="killSwitch">Global hook kill-switch service.</param>
    /// <param name="presenter">WPF + voice HITL modal presenter.</param>
    /// <param name="timeProvider">Monotonic time provider for 30s timeout enforcement.</param>
    /// <param name="logger">Structured logger.</param>
    public HitlGateCoordinator(
        IKillSwitchService killSwitch,
        IHitlModalPresenter presenter,
        TimeProvider timeProvider,
        ILogger<HitlGateCoordinator> logger)
    {
        _killSwitch = killSwitch;
        _presenter = presenter;
        _timeProvider = timeProvider;
        _logger = logger;
    }

    /// <summary>
    /// Evaluates a P1 or P3 HITL gate, suspending the global mouse kill switch while open and restoring focus on exit.
    /// </summary>
    /// <param name="gateType">Gate edge (<see cref="HitlGateType.P1ApproveIrreversible"/> or <see cref="HitlGateType.P3EscalateExhaustion"/>).</param>
    /// <param name="summary">Action or exhaustion summary surfaced to the user.</param>
    /// <param name="ct">Outer saga cancellation token.</param>
    /// <returns>Resolved <see cref="HitlGateResult"/>; returns <see cref="HitlDecisionKind.Deny"/> (P1) or <see cref="HitlDecisionKind.TimedOut"/> (P3) after 30s.</returns>
    public async Task<HitlGateResult> RequestConfirmationAsync(HitlGateType gateType, string summary, CancellationToken ct)
    {
        nint previousHwnd = _presenter.CaptureForegroundWindow();
        using var timeoutCts = CancellationTokenSource.CreateLinkedTokenSource(ct);
        using var modalEscCts = CancellationTokenSource.CreateLinkedTokenSource(timeoutCts.Token);

        void OnModalEscape(object? sender, EventArgs args) => modalEscCts.Cancel();

        _killSwitch.HitlModalEscapePressed += OnModalEscape;
        _killSwitch.SetScope(LoopSafetyScope.HitlModalOpen);

        try
        {
            using var timer = _timeProvider.CreateTimer(static s => ((CancellationTokenSource)s!).Cancel(), timeoutCts, GateTimeout, Timeout.InfiniteTimeSpan);
            return await _presenter.ShowAsync(gateType, summary, modalEscCts.Token);
        }
        catch (OperationCanceledException) when (!ct.IsCancellationRequested)
        {
            HitlDecisionKind fallback = gateType == HitlGateType.P1ApproveIrreversible
                ? HitlDecisionKind.Deny
                : HitlDecisionKind.TimedOut;
            _logger.LogWarning("HITL gate {GateType} resolved deterministically as {Decision} (Esc or 30s timeout).", gateType, fallback);
            return new HitlGateResult(fallback);
        }
        finally
        {
            _killSwitch.HitlModalEscapePressed -= OnModalEscape;
            _killSwitch.SetScope(LoopSafetyScope.ActiveSaga);
            _presenter.RestoreForegroundWindow(previousHwnd);
        }
    }
}
```

### 3.3 Error Handling & OpenTelemetry Instrumentation
- **Fail-Closed Hook Startup:** If `SetWindowsHookExW` returns `nint.Zero`, `GlobalHookKillSwitchAdapter.StartAsync` throws `InvalidOperationException` with `Win32Error`, preventing `TaskSaga` from running without an exogenous safety net.
- **Deterministic Modal Exit:** `finally` block in `HitlGateCoordinator.RequestConfirmationAsync` guarantees `SetScope(LoopSafetyScope.ActiveSaga)` and `RestoreForegroundWindow(previousHwnd)` execute even on timeout, `Esc`, or exception.
- **OTel Spans & Counters (`Jarvis.Safety` ActivitySource/Meter):**
  - `jarvis.safety.kill_switch.triggered` (Counter, tags: `reason=EscapeKey|PhysicalMouseDeltaExceeded`, `latency_ms`)
  - `jarvis.safety.stagnation.triggered` (Counter, tags: `streak=3`, `last_tool`)
  - `jarvis.safety.ping_pong.detected` (Counter, tags: `hit_count=1|2`, `rho_alt`)
  - `jarvis.safety.hitl.gate` (Histogram duration ms, tags: `gate_type=P1|P3`, `decision=Approve|Deny|Modify|TakeOver|RetryWithHint|TimedOut`)

### 3.4 Triad Test Strategy (`tests/dotnet/Jarvis.Application.Tests` & `Jarvis.Adapters.Tests`)
1. **Positive Tests:**
   - `GlobalHookKillSwitchAdapter`: Non-injected `WM_MOUSEMOVE` totaling `26 DIP` in `80 ms` at `150%` DPI (`144 DPI`, `39 physical px`) fires `KillSwitchTriggered(PhysicalMouseDeltaExceeded)` when `ActiveSaga`.
   - `StagnationDetector`: 3 consecutive `click_element` calls with `< 0.005` ROI delta return `true`.
   - `PingPongDetector`: Alternating `(click_element, btn_a, h1)` / `(click_element, btn_b, h2)` over 4 steps returns `1` on first hit and `2` on second hit.
   - `HitlGateCoordinator`: Suspends scope to `HitlModalOpen`, returns `Approve`, restores `ActiveSaga` and `previousHwnd`.
2. **Negative Tests:**
   - `LLMHF_INJECTED` (`0x01`) mouse moves of `500 px` do **not** trigger `X_kill`.
   - `VK_ESCAPE` in `LoopSafetyScope.Idle` passes through `CallNextHookEx` without firing `KillSwitchTriggered`.
   - `VK_ESCAPE` in `HitlModalOpen` triggers `HitlModalEscapePressed` (`Deny`) and does **not** fire global `KillSwitchTriggered`.
   - `wait_for_change` with `0.0` ROI delta does **not** increment `StagnationDetector`.
3. **Edge-Case Tests:**
   - `HitlGateCoordinator` `30s` `FakeTimeProvider` expiry resolves deterministically to `Deny` (`P1`) or `TimedOut` (`P3`) and still restores `previousHwnd` and `ActiveSaga`.
   - Mouse delta of `26 DIP` spread over `120 ms` (`> 100 ms` window) evicts stale ring entries and does **not** trip `X_kill`.
   - Multi-monitor negative coordinates (`x = -1920, y = -100`) resolve nearest monitor DPI via `MonitorFromPoint` without overflow.
   - **CI Partitioning (Conflict #10):** `StagnationDetector`, `PingPongDetector`, `HitlGateCoordinator`, and hook math run on `windows-latest`; live `SetWindowsHookExW` + `150%/200%` DPI tests run on self-hosted Windows 11 hardware.
