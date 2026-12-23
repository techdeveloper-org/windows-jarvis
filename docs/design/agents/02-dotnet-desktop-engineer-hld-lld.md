# Agent 02 HLD & LLD: `dotnet-desktop-engineer`

> **Agent:** `dotnet-desktop-engineer` (`agents/dotnet-desktop-engineer/agent.md`)  
> **Target Stack:** `.NET 11.0.101` (`net11.0-windows10.0.26100.0`), C# 14 (`<Nullable>enable</Nullable>`, `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`), WPF (`UseWPF=true`), WinRT Projections (`Microsoft.Windows.SDK.NET.Ref`), `[LibraryImport]` P/Invoke  
> **Status:** Locked Design Specification (aligned with `00-cross-agent-conflicts.md` Resolutions 1–10 & `02-dotnet-desktop-engineer-doubts.md`)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Owned Assemblies & Boundaries
`dotnet-desktop-engineer` owns the Windows OS adaptation layer and desktop host shell inside `Jarvis.sln`:
- **`src/dotnet/Jarvis.Adapters.Windows/`**: All Win32, COM, DXGI, WGC, WinRT OCR, SAPI5 fallback, DPI normalization, UIPI inspection, low-level input hooks, and MMF + `EventWaitHandle` frame ring adapters. Depends only on `Jarvis.Domain` and `Jarvis.Application` abstractions.
- **`src/dotnet/Jarvis.Host.Windows/`**: Unpackaged WPF desktop host, `app.manifest` (`PerMonitorV2`), DI composition root (`ValidateScopes = true`, `ValidateOnBuild = true`), system tray `NotifyIcon`, click-through HUD overlay, virtual cursor, and HITL confirmation modal.
- **`tests/dotnet/Jarvis.Adapters.Windows.Tests/`** & **`tests/dotnet/Jarvis.Host.Windows.Tests/`**: Unit, contract, and hardware-gated integration tests.

### 1.2 Locked Decisions Applied (Resolutions 1–10 & Agent 02 Doubts)

| Lock ID | Decision | Concrete Enforcement in Agent 02 Design |
|:---|:---|:---|
| **Conflict #1** | Repo & Project Naming | `Jarvis.sln` at repo root; `.NET 11` projects in `src/dotnet/` (`Jarvis.Domain`, `Jarvis.Application`, `Jarvis.Adapters.Ipc`, `Jarvis.Adapters.Windows`, `Jarvis.Host.Windows`); tests in `tests/dotnet/`; generated code in `Generated/` excluded from lint/doc/clone gates. |
| **Conflict #2** | IPC & Frame Signaling | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`.proto` in `schemas/ipc/`) as single source of truth; dedicated `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) paired with MMF `Local\WindowsJarvis.FrameRing.v1`. |
| **Conflict #3** | Tool Catalog & Coordinates | Canonical 6 tools (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`); physical virtual-screen coordinates allow negative values (`-32768..32767`); extended hotkeys (`f4, c, v, x, z, a, s, r, l`). |
| **Conflict #4** | Prompt Token Budget | `ContextBundle.system_tokens <= 600` inside `2,000`-token budget; `UiaPerceptionService` caps tree depth (`10`) and node count (`400`) to keep serialized UIA context compact. |
| **Conflict #5 & Doubt #1/#2** | UI Framework | **WPF** on `net11.0-windows10.0.26100.0` with `AllowsTransparency="True"` and `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE` (zero external Windows App SDK Runtime dependency for Portable ZIP). |
| **Conflict #6 & Doubt #3** | Voice Pipeline Ownership | Python (`Silero VAD + faster-whisper` INT8 + `Piper TTS`) owns primary STT/TTS. `.NET` owns **offline SAPI5 `SpeechSynthesizer` fallback** only (`hi-IN` → `en-IN` → `en-US` voice selection fallback). |
| **Conflict #7** | Tier 0 / Tier 1 / Tier 2 | Tier 0 (`< 50 ms`) lives in `.NET 11` (`Jarvis.Application`); Tier 1 (`50–300 ms`) is **strictly Zero-LLM** (UIA + WinRT OCR + OpenCV); Tier 2A is `openvino-genai` + optional Ollama; Tier 2B Cloud API hard-disabled by default. |
| **Conflict #8** | Resilience & Budget | `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`. Tier 0/1 use lightweight `.NET` Policy Gate + `V(args)`. |
| **Conflict #9 & Doubt #5** | Kill Switch vs HITL & Sensitive Windows | `WH_MOUSE_LL` checks `LLMHF_INJECTED` + `JARVIS_SYNTHETIC_MAGIC`, accumulates delta over a **`100 ms` sliding window** (`> 25 DIP` scaled by monitor DPI), and **pauses** `TaskSaga`. Global mouse kill switch is **suspended** while HITL Modal is open (`Esc` = Deny inside modal). Sensitive windows (`KeePass`, `1Password`, `Winlogon`) block **all** perception and actuation. |
| **Conflict #10** | CI Hardware Partitioning | `windows-latest` runs unit/contract/static/SCA/SAST/docs/replay-first gates (`Stryker.NET` advisory in Phase 1 if `.NET 11` unsupported); self-hosted Windows 11 Intel Arc hardware runs `WH_KEYBOARD_LL`/`WH_MOUSE_LL`, DXGI/WGC, and `4–8h` soak tests. |
| **Doubt #4** | Frame Capture Origin | Capture foreground monitor (DXGI) or active window (WGC) in physical pixels and write `(VirtualOffsetX, VirtualOffsetY, Width, Height, DpiScale)` into the MMF slot header. |

---

## 2. High-Level Design (HLD)

### 2.1 Component Boundaries & Dependencies
`Jarvis.Host.Windows` composes `Jarvis.Application`, `Jarvis.Adapters.Ipc`, and `Jarvis.Adapters.Windows` via Microsoft DI (`ValidateScopes = true`, `ValidateOnBuild = true`). `Jarvis.Adapters.Windows` implements ports defined in `Jarvis.Domain` / `Jarvis.Application` and never references `Jarvis.Host.Windows` or Python internals.

```mermaid
flowchart TD
    Host["Jarvis.Host.Windows (WPF + Tray + DI Root)"]
    Overlay["OverlayHudWindow (WS_EX_TRANSPARENT | WS_EX_LAYERED)"]
    HitlModal["HitlApprovalWindow (Topmost Interactive)"]
    App["Jarvis.Application (Tier 0 Policy Gate + TaskSaga)"]
    Ipc["Jarvis.Adapters.Ipc (NamedPipe Protobuf Client)"]

    subgraph WinAdapters["Jarvis.Adapters.Windows"]
        Dpi["DpiNormalizer (PerMonitorV2 + VirtualScreen)"]
        Sens["SensitiveWindowGuard (Process + Class Blocklist)"]
        Uia["UiaPerceptionService (Dedicated STA + CacheRequest)"]
        Cap["ScreenCaptureService (DXGI + WGC -> Staging)"]
        Mmf["MmfFrameRingBuffer (MMF + EventWaitHandle)"]
        Ocr["WinRtOcrAdapter (Windows.Media.Ocr)"]
        Input["NativeInputService (LibraryImport SendInput Batch)"]
        Hooks["LowLevelHookService (WH_KEYBOARD_LL / WH_MOUSE_LL)"]
        Uipi["UipiInspector (OpenProcessToken Integrity)"]
        Sapi["SapiFallbackTtsAdapter (System.Speech SAPI5)"]
    end

    PyWorker["Python jarvis_worker (Tier 1 OpenCV + Tier 2 OpenVINO/Voice)"]

    Host --> Overlay
    Host --> HitlModal
    Host --> App
    App --> Ipc
    App --> Sens
    App --> Uia
    App --> Cap
    App --> Ocr
    App --> Input
    App --> Hooks
    App --> Uipi
    App --> Sapi
    Cap --> Mmf
    Input --> Dpi
    Uia --> Dpi
    Hooks --> Dpi
    Hooks -. "Pause / Suspend on HITL" .-> HitlModal
    Ipc <-- "NamedPipe \\.\pipe\WindowsJarvis.Control.v1" --> PyWorker
    Mmf -- "MMF + Local\WindowsJarvis.FrameEvent.v1" --> PyWorker
```

### 2.2 IPC & OS Contracts
1. **Control Plane (`Jarvis.Adapters.Ipc` ↔ Python `jarvis_worker`):**
   - Transport: Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` (bi-directional, Protobuf-framed length-prefixed messages defined in `schemas/ipc/`).
   - Coordinate Invariant: All bounding boxes (`RectPx`) and target points (`PointPx`) crossing IPC are **physical virtual-screen pixels** (`int32`, range `-32768..32767`).
2. **Data Plane (Screen Frames → Python `jarvis_worker`):**
   - Shared Memory: Memory-Mapped File `Local\WindowsJarvis.FrameRing.v1` (3-slot ring buffer, each slot sized for up to `3840x2160` BGRA8 = `33,177,600` bytes + `64`-byte aligned header).
   - Signal: `EventWaitHandle` (`EventResetMode.AutoReset`, name `Local\WindowsJarvis.FrameEvent.v1`) signaled via `.Set()` after `Interlocked.Exchange` updates the active `WriteSequence`.
   - Slot Header Metadata: Includes `VirtualOffsetX`, `VirtualOffsetY`, `Width`, `Height`, `StrideBytes`, `DpiScale`, `SequenceNumber`, and `TimestampQpc` so Python translates ROI matches back to physical virtual-screen coordinates.
3. **OS Security & Isolation Contracts:**
   - **Sensitive Window Blocklist:** Before any UIA traversal, screen capture, OCR, or `SendInput`, `SensitiveWindowGuard` checks the foreground/target HWND process name and window class (`KeePass`, `1Password`, `Bitwarden`, `CredentialUIBroker`, `Winlogon` / Secure Desktop). On match, perception and actuation return `Result<T>.Failure("SENSITIVE_WINDOW_BLOCKED")`.
   - **UIPI Boundary:** `UipiInspector` compares target HWND integrity RID against current process integrity RID via `OpenProcessToken`. Elevated targets return `Result<ActionReceipt>.Failure("UIPI_ELEVATED_TARGET")` without attempting UAC elevation.
   - **Synthetic Input Tagging:** Every `INPUT` sent via `SendInput` carries `ExtraInfo = 0x4A525653` (`JARVIS_SYNTHETIC_MAGIC`), allowing `LowLevelHookService` to ignore agent-generated events alongside `LLMHF_INJECTED`.

### 2.3 Non-Functional Requirements & SLOs

| Metric | Target SLO | Hard Budget | Verification Method |
|:---|:---|:---|:---|
| **Low-Level Hook Callback Latency** | `< 0.1 ms` | `< 5.0 ms` | QPC histogram in `LowLevelHookService` |
| **Kill-Switch Pause Reaction** | `< 20 ms` | `< 50 ms` | Physical `VK_ESCAPE` / `> 25 DIP` in `100 ms` test |
| **DXGI / WGC Frame Stage to MMF** | `< 4 ms` | `< 12 ms` | Hardware benchmark on Intel Arc iGPU |
| **UIA Subtree Snapshot (`<= 400` nodes)** | `< 25 ms` | `< 40 ms` | `IUIAutomationCacheRequest` single-round-trip |
| **WinRT OCR (Active Window ROI)** | `< 80 ms` | `< 150 ms` | `SoftwareBitmap` ROI recognition benchmark |
| **SAPI5 Fallback TTS Start** | `< 100 ms` | `< 250 ms` | `SpeechSynthesizer` async speak latency |
| **WPF Overlay Frame Budget** | `< 2 ms` | `< 8 ms` | `RenderTransform` only; zero layout cascades |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact File & Namespace Layout

```text
src/dotnet/
├── Jarvis.Adapters.Windows/
│   ├── Jarvis.Adapters.Windows.csproj
│   ├── Dpi/
│   │   ├── IDpiNormalizer.cs
│   │   └── DpiNormalizer.cs
│   ├── Security/
│   │   ├── ISensitiveWindowGuard.cs
│   │   ├── SensitiveWindowGuard.cs
│   │   ├── IUipiInspector.cs
│   │   └── UipiInspector.cs
│   ├── Perception/
│   │   ├── UiaPerceptionService.cs
│   │   ├── ScreenCaptureService.cs
│   │   ├── MmfFrameRingBuffer.cs
│   │   └── WinRtOcrAdapter.cs
│   ├── Input/
│   │   ├── NativeInput.cs
│   │   ├── NativeInputService.cs
│   │   └── LowLevelHookService.cs
│   └── Speech/
│       └── SapiFallbackTtsAdapter.cs
└── Jarvis.Host.Windows/
    ├── Jarvis.Host.Windows.csproj
    ├── app.manifest
    ├── App.xaml
    ├── App.xaml.cs
    ├── Tray/
    │   └── TrayIconService.cs
    ├── Views/
    │   ├── OverlayHudWindow.xaml
    │   ├── OverlayHudWindow.xaml.cs
    │   ├── HitlApprovalWindow.xaml
    │   └── HitlApprovalWindow.xaml.cs
    └── ViewModels/
        └── OverlayStatusViewModel.cs
```

### 3.2 Project Configuration & Application Manifest

#### `src/dotnet/Jarvis.Host.Windows/Jarvis.Host.Windows.csproj`
```xml
<Project Sdk="Microsoft.NET.Sdk">
  <PropertyGroup>
    <OutputType>WinExe</OutputType>
    <TargetFramework>net11.0-windows10.0.26100.0</TargetFramework>
    <UseWPF>true</UseWPF>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <AllowUnsafeBlocks>true</AllowUnsafeBlocks>
    <ApplicationManifest>app.manifest</ApplicationManifest>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
  </PropertyGroup>
  <ItemGroup>
    <ProjectReference Include="..\Jarvis.Domain\Jarvis.Domain.csproj" />
    <ProjectReference Include="..\Jarvis.Application\Jarvis.Application.csproj" />
    <ProjectReference Include="..\Jarvis.Adapters.Ipc\Jarvis.Adapters.Ipc.csproj" />
    <ProjectReference Include="..\Jarvis.Adapters.Windows\Jarvis.Adapters.Windows.csproj" />
  </ItemGroup>
</Project>
```

#### `src/dotnet/Jarvis.Host.Windows/app.manifest`
```xml
<?xml version="1.0" encoding="utf-8"?>
<assembly manifestVersion="1.0" xmlns="urn:schemas-microsoft-com:asm.v1">
  <application xmlns="urn:schemas-microsoft-com:asm.v3">
    <windowsSettings>
      <dpiAware xmlns="http://schemas.microsoft.com/SMI/2005/WindowsSettings">true/PM</dpiAware>
      <dpiAwareness xmlns="http://schemas.microsoft.com/SMI/2016/WindowsSettings">PerMonitorV2</dpiAwareness>
    </windowsSettings>
  </application>
</assembly>
```

### 3.3 Core Interfaces, Classes & `[LibraryImport]` P/Invoke Signatures

#### 3.3.1 `DpiNormalizer` (`-32768..32767` Virtual Screen Normalization)

```csharp
namespace Jarvis.Adapters.Windows.Dpi;

/// <summary>
/// Normalizes physical virtual-screen pixel coordinates, DIPs, and Win32 SendInput
/// absolute coordinates across mixed-DPI multi-monitor topologies.
/// </summary>
public interface IDpiNormalizer
{
    /// <summary>
    /// Converts physical virtual-screen pixel coordinates (including negative monitor offsets)
    /// into normalized Win32 absolute coordinates in [0..65535].
    /// </summary>
    /// <param name="physicalX">Physical X coordinate in virtual screen space (-32768..32767).</param>
    /// <param name="physicalY">Physical Y coordinate in virtual screen space (-32768..32767).</param>
    /// <returns>Normalized (X, Y) tuple suitable for MOUSEEVENTF_ABSOLUTE | MOUSEEVENTF_VIRTUALDESK.</returns>
    (int NormalizedX, int NormalizedY) ToSendInputAbsolute(int physicalX, int physicalY);

    /// <summary>
    /// Retrieves the effective DPI scale factor for the monitor containing the specified window.
    /// </summary>
    /// <param name="hwnd">Target window handle.</param>
    /// <returns>Scale factor relative to 96 DPI (e.g., 1.0, 1.25, 1.5, 2.0).</returns>
    double GetWindowDpiScale(nint hwnd);
}

internal static partial class NativeDisplayMethods
{
    internal const int SM_XVIRTUALSCREEN = 76;
    internal const int SM_YVIRTUALSCREEN = 77;
    internal const int SM_CXVIRTUALSCREEN = 78;
    internal const int SM_CYVIRTUALSCREEN = 79;

    [LibraryImport("user32.dll")]
    internal static partial int GetSystemMetrics(int nIndex);

    [LibraryImport("user32.dll")]
    internal static partial uint GetDpiForWindow(nint hwnd);
}

/// <inheritdoc />
public sealed class DpiNormalizer : IDpiNormalizer
{
    private const int MinCoord = -32768;
    private const int MaxCoord = 32767;

    /// <inheritdoc />
    public (int NormalizedX, int NormalizedY) ToSendInputAbsolute(int physicalX, int physicalY)
    {
        if (physicalX is < MinCoord or > MaxCoord)
        {
            throw new ArgumentOutOfRangeException(nameof(physicalX), physicalX, "Coordinate must be within -32768..32767.");
        }

        if (physicalY is < MinCoord or > MaxCoord)
        {
            throw new ArgumentOutOfRangeException(nameof(physicalY), physicalY, "Coordinate must be within -32768..32767.");
        }

        int vLeft = NativeDisplayMethods.GetSystemMetrics(NativeDisplayMethods.SM_XVIRTUALSCREEN);
        int vTop = NativeDisplayMethods.GetSystemMetrics(NativeDisplayMethods.SM_YVIRTUALSCREEN);
        int vWidth = Math.Max(1, NativeDisplayMethods.GetSystemMetrics(NativeDisplayMethods.SM_CXVIRTUALSCREEN));
        int vHeight = Math.Max(1, NativeDisplayMethods.GetSystemMetrics(NativeDisplayMethods.SM_CYVIRTUALSCREEN));

        int normX = (int)Math.Round(((physicalX - vLeft) * 65535.0) / Math.Max(1, vWidth - 1));
        int normY = (int)Math.Round(((physicalY - vTop) * 65535.0) / Math.Max(1, vHeight - 1));

        return (Math.Clamp(normX, 0, 65535), Math.Clamp(normY, 0, 65535));
    }

    /// <inheritdoc />
    public double GetWindowDpiScale(nint hwnd)
    {
        uint dpi = NativeDisplayMethods.GetDpiForWindow(hwnd);
        return dpi == 0 ? 1.0 : dpi / 96.0;
    }
}
```

#### 3.3.2 `NativeInput` & `NativeInputService` (`[LibraryImport]` Blittable `SendInput` Batching)

```csharp
using System.Buffers;
using System.Runtime.InteropServices;

namespace Jarvis.Adapters.Windows.Input;

internal static partial class NativeInput
{
    internal const uint INPUT_MOUSE = 0;
    internal const uint INPUT_KEYBOARD = 1;
    internal const uint MOUSEEVENTF_MOVE = 0x0001;
    internal const uint MOUSEEVENTF_LEFTDOWN = 0x0002;
    internal const uint MOUSEEVENTF_LEFTUP = 0x0004;
    internal const uint MOUSEEVENTF_VIRTUALDESK = 0x4000;
    internal const uint MOUSEEVENTF_ABSOLUTE = 0x8000;
    internal const uint KEYEVENTF_KEYUP = 0x0002;
    internal const uint KEYEVENTF_UNICODE = 0x0004;
    internal const nuint JARVIS_SYNTHETIC_MAGIC = 0x4A525653;

    [LibraryImport("user32.dll", SetLastError = true)]
    internal static unsafe partial uint SendInput(uint cInputs, INPUT* pInputs, int cbSize);
}

[StructLayout(LayoutKind.Sequential)]
internal struct INPUT
{
    public uint Type;
    public INPUTUNION Union;
}

[StructLayout(LayoutKind.Explicit)]
internal struct INPUTUNION
{
    [FieldOffset(0)] public MOUSEINPUT Mouse;
    [FieldOffset(0)] public KEYBDINPUT Keyboard;
    [FieldOffset(0)] public HARDWAREINPUT Hardware;
}

[StructLayout(LayoutKind.Sequential)]
internal struct MOUSEINPUT
{
    public int Dx;
    public int Dy;
    public uint MouseData;
    public uint Flags;
    public uint Time;
    public nuint ExtraInfo;
}

[StructLayout(LayoutKind.Sequential)]
internal struct KEYBDINPUT
{
    public ushort Vk;
    public ushort Scan;
    public uint Flags;
    public uint Time;
    public nuint ExtraInfo;
}

[StructLayout(LayoutKind.Sequential)]
internal struct HARDWAREINPUT
{
    public uint Msg;
    public ushort ParamL;
    public ushort ParamH;
}
```

**Batching Algorithm (`NativeInputService`):**
1. Validate target HWND via `ISensitiveWindowGuard` and `IUipiInspector` before any input dispatch.
2. Convert `(physicalX, physicalY)` via `IDpiNormalizer.ToSendInputAbsolute`.
3. Assemble a contiguous `Span<INPUT>` (`stackalloc INPUT[N]` for `N <= 64`, otherwise `ArrayPool<INPUT>.Shared.Rent(N)`) with `ExtraInfo = NativeInput.JARVIS_SYNTHETIC_MAGIC`.
4. Dispatch a **single** `NativeInput.SendInput((uint)span.Length, ptr, sizeof(INPUT))` call (`sizeof(INPUT) == 40` on x64).
5. If return value is `0` and `Marshal.GetLastPInvokeError() == 5` (`ERROR_ACCESS_DENIED`), return `Result<ActionReceipt>.Failure("UIPI_ELEVATED_TARGET")`.

#### 3.3.3 `LowLevelHookService` (`WH_KEYBOARD_LL` / `WH_MOUSE_LL` + `100 ms` Sliding Window + HITL Suspension)

```csharp
namespace Jarvis.Adapters.Windows.Input;

/// <summary>
/// Monitors physical user keyboard and mouse input on a dedicated high-priority Win32 message thread
/// to trigger an immediate TaskSaga pause on Esc or > 25 DIP mouse movement in 100 ms.
/// </summary>
public interface ILowLevelHookService : IDisposable
{
    /// <summary>
    /// Starts the dedicated hook thread and installs WH_KEYBOARD_LL and WH_MOUSE_LL hooks.
    /// </summary>
    void Start();

    /// <summary>
    /// Suspends or resumes the global mouse-delta kill switch while the HITL modal is open.
    /// </summary>
    /// <param name="suspended">True when HITL modal is active; false otherwise.</param>
    void SetHitlModalSuspended(bool suspended);

    /// <summary>
    /// Asynchronous stream of physical kill-switch events for TaskSaga coordination.
    /// </summary>
    IAsyncEnumerable<KillSwitchEvent> ReadEventsAsync(CancellationToken ct);
}
```

**Hook Callback Algorithm (`< 5 ms` hard budget, `< 0.1 ms` target):**
1. Ignore all events where `dwExtraInfo == JARVIS_SYNTHETIC_MAGIC` or `(flags & LLMHF_INJECTED) != 0`.
2. For `WH_KEYBOARD_LL`: if `vkCode == VK_ESCAPE` and `!Volatile.Read(ref _hitlSuspended)`, write `KillSwitchEvent.EscapePressed` to bounded `Channel<KillSwitchEvent>` (`BoundedChannelFullMode.DropOldest`, `SingleWriter = true`).
3. For `WH_MOUSE_LL` (`WM_MOUSEMOVE`): if `Volatile.Read(ref _hitlSuspended)` is `true`, skip delta accumulation and immediately call `CallNextHookEx`. Otherwise, append `(timestampQpc, dx, dy)` into a fixed `16`-slot ring buffer on the hook thread (zero heap allocation), evict entries older than `100 ms`, sum Euclidean distance scaled by `1.0 / currentMonitorDpiScale`, and if `cumulativeDip > 25.0`, emit `KillSwitchEvent.MouseTakeoverPause`.
4. Always return `CallNextHookEx(nint.Zero, nCode, wParam, lParam)` with zero locks, zero logging, and zero allocations.

#### 3.3.4 `UiaPerceptionService` (Dedicated `[STAThread]` + `IUIAutomationCacheRequest`)

```csharp
namespace Jarvis.Adapters.Windows.Perception;

/// <summary>
/// Captures bounded UI Automation snapshots on a dedicated STA thread using a single-round-trip
/// IUIAutomationCacheRequest to eliminate cross-thread COM proxy overhead.
/// </summary>
public interface IUiaPerceptionService : IDisposable
{
    /// <summary>
    /// Captures visible interactive elements for the specified foreground window.
    /// </summary>
    /// <param name="hwnd">Target window handle.</param>
    /// <param name="ct">Cancellation token.</param>
    /// <returns>Result containing UIA element tree or failure reason (e.g., SENSITIVE_WINDOW_BLOCKED).</returns>
    Task<Result<UiaSnapshot>> CaptureWindowTreeAsync(nint hwnd, CancellationToken ct);
}
```

**STA & `CacheRequest` Algorithm:**
1. `UiaPerceptionService` spawns one long-lived `Thread` with `SetApartmentState(ApartmentState.STA)` and runs a Win32 `MsgWaitForMultipleObjects` / `GetMessage` pump.
2. Incoming `CaptureWindowTreeAsync` requests enqueue a `TaskCompletionSource<Result<UiaSnapshot>>` onto the STA dispatcher queue.
3. On the STA thread, `ISensitiveWindowGuard.EnsureAllowed(hwnd)` executes first.
4. `IUIAutomationCacheRequest` pre-populates:
   - Properties: `Name`, `ControlType`, `AutomationId`, `BoundingRectangle`, `IsEnabled`, `IsOffscreen`, `ProcessId`.
   - Patterns: `InvokePattern`, `ValuePattern`, `TogglePattern`, `SelectionItemPattern`, `ExpandCollapsePattern`.
   - Filter: `TreeScope_Subtree` with `IsOffscreen == false`, `maxDepth = 10`, `maxNodes = 400`.
5. `FindAllBuildCache` fetches the subtree in **1 COM call**, mapping `BoundingRectangle` directly to physical `RectPx` (`-32768..32767`).

#### 3.3.5 `ScreenCaptureService` & `MmfFrameRingBuffer` (DXGI/WGC + `EventWaitHandle`)

```csharp
namespace Jarvis.Adapters.Windows.Perception;

/// <summary>
/// Manages the 3-slot Memory-Mapped File ring buffer and EventWaitHandle signaling
/// for zero-copy-style frame handoff to the Python vision worker.
/// </summary>
public interface IMmfFrameRingBuffer : IDisposable
{
    /// <summary>
    /// Writes a BGRA8 frame into the next ring slot and signals Local\WindowsJarvis.FrameEvent.v1.
    /// </summary>
    /// <param name="header">Frame metadata including virtual-screen offsets and DPI scale.</param>
    /// <param name="bgraPixels">Row-packed or pitched pixel buffer.</param>
    /// <param name="rowPitch">Source row pitch in bytes.</param>
    void PublishFrame(in FrameSlotHeader header, ReadOnlySpan<byte> bgraPixels, int rowPitch);
}

[StructLayout(LayoutKind.Sequential, Pack = 8)]
public struct FrameSlotHeader
{
    public long SequenceNumber;
    public long TimestampQpc;
    public int VirtualOffsetX;
    public int VirtualOffsetY;
    public int Width;
    public int Height;
    public int StrideBytes;
    public float DpiScale;
}
```

**Capture & Staging Algorithm:**
1. Check `ISensitiveWindowGuard.EnsureAllowed(foregroundHwnd)`.
2. Primary capture uses `IDXGIOutputDuplication` on `ID3D11Device` (foreground monitor); fallback/occluded-window capture uses `GraphicsCaptureItem` (`IGraphicsCaptureItemInterop.CreateForWindow`).
3. Copy GPU texture to `D3D11_USAGE_STAGING` (`CPU_ACCESS_READ`), `Map(D3D11_MAP_READ)`, and `Buffer.MemoryCopy` row-by-row (`min(rowPitch, width * 4)`) into the next MMF slot in `Local\WindowsJarvis.FrameRing.v1`.
4. Atomically advance `WriteSequence` via `Interlocked.Exchange` and call `_frameReadyEvent.Set()` on `EventWaitHandle("Local\\WindowsJarvis.FrameEvent.v1")`.
5. On `DXGI_ERROR_ACCESS_LOST`, dispose and recreate `IDXGIOutputDuplication` cleanly on the next cycle.

#### 3.3.6 `WinRtOcrAdapter` & `SapiFallbackTtsAdapter`

- **`WinRtOcrAdapter`**: Singleton `OcrEngine.TryCreateFromUserProfileLanguages()` (fallback `en-US`). Crops ROI into `using var bitmap = new SoftwareBitmap(BitmapPixelFormat.Bgra8, w, h, BitmapAlphaMode.Premultiplied)` and maps recognized words to physical virtual-screen `RectPx`.
- **`SapiFallbackTtsAdapter`**: Used **only** when Python `Piper TTS` is unavailable. Selects installed SAPI5 voice in priority order `hi-IN` → `en-IN` → `en-US` and supports `< 20 ms` barge-in cancellation via `SpeechSynthesizer.SpeakAsyncCancelAll()`.

#### 3.3.7 WPF Overlay HUD & HITL Modal (`Jarvis.Host.Windows`)

- **`OverlayHudWindow`**: `WindowStyle="None"`, `AllowsTransparency="True"`, `Background="Transparent"`, `Topmost="True"`, `ShowInTaskbar="False"`. In `OnSourceInitialized`, applies `WS_EX_TRANSPARENT | WS_EX_LAYERED | WS_EX_NOACTIVATE` via `SetWindowLongPtr`.
- **Layout Cascade Prevention**: Bounding-box highlights and virtual cursor move strictly via `TranslateTransform.X` / `TranslateTransform.Y` (`RenderTransform`), never mutating `Width`, `Height`, or `Margin` per frame.
- **Leak Prevention**: Uses `WeakEventManager<OverlayStatusViewModel, PropertyChangedEventArgs>` for transient popup/overlay listeners.
- **`HitlApprovalWindow`**: Topmost interactive modal. On `Activated`, calls `ILowLevelHookService.SetHitlModalSuspended(true)`; on `Closed`, calls `SetHitlModalSuspended(false)`. `Esc` maps to `Deny` inside the modal.

### 3.4 Error Handling, Sensitive Windows & OpenTelemetry

- **Typed `Result<T>` Failures**: No swallowed exceptions. Known OS boundaries return explicit failure codes:
  - `SENSITIVE_WINDOW_BLOCKED` (KeePass, 1Password, Bitwarden, Winlogon, CredentialUIBroker)
  - `UIPI_ELEVATED_TARGET` (`ERROR_ACCESS_DENIED` / integrity level mismatch)
  - `DXGI_ACCESS_LOST_RECOVERING`
  - `OCR_ENGINE_UNAVAILABLE`
  - `SAPI5_VOICE_UNAVAILABLE`
- **OpenTelemetry (`System.Diagnostics.ActivitySource` & `Meter`)**:
  - `ActivitySource("Jarvis.Adapters.Windows")`: spans for `uia.snapshot`, `capture.stage_mmf`, `ocr.recognize`, `input.send_batch`, `uipi.check`.
  - `Meter("Jarvis.Adapters.Windows")`: histograms for `jarvis.win.hook.callback_ms`, `jarvis.win.capture.stage_ms`, `jarvis.win.uia.snapshot_ms`, and counter `jarvis.win.killswitch.triggered`.

### 3.5 Triad Test Strategy (`tests/dotnet/`)

| Test Category | Target | CI Environment | Assertions |
|:---|:---|:---|:---|
| **Positive** | `DpiNormalizer`, `NativeInput` struct layout, `MmfFrameRingBuffer`, `SapiFallbackTtsAdapter` | `windows-latest` | `sizeof(INPUT) == 40`, multi-monitor `-1920, -1080` → `[0..65535]`, MMF slot header round-trip, `en-US` fallback when `hi-IN` absent. |
| **Negative** | `DpiNormalizer`, `SensitiveWindowGuard`, `UipiInspector` | `windows-latest` | Out-of-range `x = -40000` throws `ArgumentOutOfRangeException`; KeePass/Winlogon returns `SENSITIVE_WINDOW_BLOCKED`; `ERROR_ACCESS_DENIED` maps to `UIPI_ELEVATED_TARGET`. |
| **Edge-Case** | `LowLevelHookService` `100 ms` window, `HITL` suspension, `DXGI_ERROR_ACCESS_LOST`, `RowPitch != Width*4` | `windows-latest` (unit) + Self-Hosted Win11 (hardware) | `24 DIP` in `100 ms` does **not** trip; `26 DIP` in `100 ms` pauses `TaskSaga`; HITL open suspends mouse kill switch; 256-byte aligned pitch copies cleanly. |
