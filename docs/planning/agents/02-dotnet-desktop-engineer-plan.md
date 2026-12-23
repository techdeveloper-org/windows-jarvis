# 02 — .NET Desktop Engineer Implementation Plan: Windows Jarvis OS Layer

**Agent:** `dotnet-desktop-engineer` (`agents/dotnet-desktop-engineer/agent.md`)  
**Skills Cited:**
- `skills/windows-desktop-dotnet-core/SKILL.md` (v1.0.1) — Two-Pass Measure/Arrange Layout (M1), Data-Binding Fan-Out & `{x:Bind}` (M2), `WeakEventManager` Reference-Graph Proof (M3), P/Invoke & COM Marshaling Cost Model & Batching (M4), Dependency Property 7-Tier Precedence (M5), Visual vs Logical Tree (M6), STA COM Threading (§3.3)
- `skills/csharp-language-core/SKILL.md` — NRT Forward Dataflow Lattice & Async Widening (M4), Record Structural Equality & Shallow `with` (M5), Generic Variance, LINQ Deferred Execution
- `skills/csharp-design-patterns-core/SKILL.md` — Constructor Injection & Captive Dependency Avoidance (M3), `Result<T>` Explicit Failure, `IOptionsMonitor<T>`, `IPipelineBehavior`, `IObservable<T>`

**Target Stack:** `.NET 11.0.101` (`net11.0-windows10.0.26100.0`), C# 14/15 (`<Nullable>enable</Nullable>`, `<AllowUnsafeBlocks>true</AllowUnsafeBlocks>`), Windows App SDK / WinUI 3 (or WPF for unpackaged tray + transparent overlay), Windows 11 (`NT 10.0.26320.0`).

---

## 1. Framework Selection, App Manifest & DPI Normalization

### 1.1 UI Framework Decision (`windows-desktop-dotnet-core` §5.1)
- **Host Architecture:** Unpackaged `.NET 11` desktop host (`UseWPF` + `WinRT` projections via `Microsoft.Windows.SDK.NET.Ref`) OR **WinUI 3 unpackaged** (`WindowsAppSDK`).
- **Recommendation for Overlay + Tray:** **WinUI 3** for the modern Fluent status HUD/overlay (using Composition APIs and compiled `{x:Bind}` for high-frequency status updates per M2) paired with `NotifyIcon` Win32 P/Invoke for the system tray, OR **WPF** (`milcore`/DirectX) if `AllowsTransparency="True"` click-through (`WS_EX_TRANSPARENT | WS_EX_LAYERED`) per-pixel alpha overlay is required. Both patterns are supported with `{x:Bind}` (WinUI 3) and `WeakEventManager` (WPF).

### 1.2 Application Manifest (`app.manifest`) — `PerMonitorV2`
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
- **Why `PerMonitorV2`:** Ensures `GetDpiForMonitor`, `GetDpiForWindow`, `IUIAutomation` `BoundingRectangle`, and `WM_DPICHANGED` report true physical coordinates across mixed-DPI multi-monitor setups (including negative virtual-desktop X/Y coordinates).

### 1.3 Physical-Pixel Coordinate Normalization
- **Invariant:** Every coordinate leaving `Jarvis.Adapters.Windows` into `Jarvis.Domain` is in **physical virtual-screen pixels** (matching DXGI/WGC frame pixels and `IUIAutomation` physical rects).
- **Mouse `SendInput` Normalization (`MOUSEEVENTF_ABSOLUTE | MOUSEEVENTF_VIRTUALDESK`):**
  ```csharp
  int vLeft   = NativeMethods.GetSystemMetrics(SM_XVIRTUALSCREEN);  // can be negative
  int vTop    = NativeMethods.GetSystemMetrics(SM_YVIRTUALSCREEN);  // can be negative
  int vWidth  = NativeMethods.GetSystemMetrics(SM_CXVIRTUALSCREEN);
  int vHeight = NativeMethods.GetSystemMetrics(SM_CYVIRTUALSCREEN);

  int normX = (int)Math.Round(((px - vLeft) * 65535.0) / Math.Max(1, vWidth - 1));
  int normY = (int)Math.Round(((py - vTop)  * 65535.0) / Math.Max(1, vHeight - 1));
  ```

---

## 2. Dedicated `[STAThread]` `IUIAutomation` Pipeline

### 2.1 STA Thread & Message Pump (`windows-desktop-dotnet-core` §3.3)
- `UiaPerceptionService` owns a dedicated, long-lived `[STAThread]` (`ApartmentState.STA`) with a Win32 message loop (`GetMessage` / `MsgWaitForMultipleObjects`) so COM callbacks and `IUIAutomation` calls execute natively on the owning STA thread with zero cross-thread proxy hops.

### 2.2 `IUIAutomationCacheRequest` Single-Round-Trip Prefetch (`windows-desktop-dotnet-core` M4)
Fetching properties one-by-one pays `FixedTransitionCost` per property per node (`N × P` COM calls). Using `IUIAutomationCacheRequest` collapses an entire subtree fetch into **1 COM call**:
- **Cached Properties:** `UIA_NamePropertyId`, `UIA_ControlTypePropertyId`, `UIA_AutomationIdPropertyId`, `UIA_BoundingRectanglePropertyId`, `UIA_IsEnabledPropertyId`, `UIA_IsOffscreenPropertyId`, `UIA_ProcessIdPropertyId`.
- **Cached Patterns:** `InvokePattern`, `ValuePattern`, `TogglePattern`, `SelectionItemPattern`, `ExpandCollapsePattern`.
- **TreeScope & Filter:** `TreeScope.TreeScope_Subtree` with `PropertyCondition(IsOffscreen == false)` and `maxDepth = 10` (hard node cap `maxNodes = 400` to bound traversal to `< 40 ms`).
- **Savings (`M4`):** For `200` elements × `7` properties = `1,400` individual COM calls reduced to `1` `FindAllBuildCache` call -> saves `1,399 × FixedTransitionCost`.

---

## 3. Screen Capture (WGC + DXGI Desktop Duplication) & MMF Staging

### 3.1 Capture Strategy
1. **Primary (Full Desktop / Multi-Monitor):** **DXGI Desktop Duplication (`IDXGIOutputDuplication`)** on `ID3D11Device` (Intel Arc iGPU). Captures dirty rects + pointer metadata with `< 2 ms` GPU copy.
2. **Per-Window / Occluded Target:** **Windows.Graphics.Capture (`GraphicsCaptureItem` + `Direct3D11CaptureFramePool`)** via `IGraphicsCaptureItemInterop.CreateForWindow(hwnd)`. Captures specific window even when partially occluded, without capturing overlaid Jarvis HUD.

### 3.2 Zero-Copy Staging to MMF Ring Buffer
```
[WGC / DXGI GPU Texture (BGRA8)]
        │  ID3D11DeviceContext.CopyResource (GPU -> Staging Texture, D3D11_USAGE_STAGING, CPU_ACCESS_READ)
        ▼
[D3D11 Staging Texture]
        │  Map(D3D11_MAP_READ) -> Buffer.MemoryCopy row-by-row (handling RowPitch != Width*4)
        ▼
[MMF Slot: Local\WindowsJarvis.FrameRing.v1]
        │  Interlocked.Exchange(ref Header.WriteSequence, nextSeq)
        ▼
[EventWaitHandle.Set() / NamedPipe FrameReady]
```
- **Edge Case (`DXGI_ERROR_ACCESS_LOST`):** Catch `DXGI_ERROR_ACCESS_LOST`, dispose `IDXGIOutputDuplication`, and recreate on next frame request.
- **RowPitch Alignment:** Always copy `min(RowPitch, Width * 4)` per scanline when `MappedSubresource.RowPitch != Width * 4` (common on Intel Arc iGPU 64/256-byte surface alignment).

---

## 4. `Windows.Media.Ocr` on `SoftwareBitmap`

- **Initialization:** `OcrEngine.TryCreateFromUserProfileLanguages()` (cached singleton; falls back to `en-US`).
- **Scoped ROI Cropping:** Crop captured frame (active window or dirty rect) into `SoftwareBitmap(Bgra8, width, height, Premultiplied)` wrapped in `using`.
- **Execution:** `await _ocrEngine.RecognizeAsync(bitmap)` -> mapped to `IReadOnlyList<OcrWord>` with physical screen coordinates.

---

## 5. `[LibraryImport]` Source-Generated Blittable `SendInput` Batching

### 5.1 Blittable Structs & `[LibraryImport]` (`windows-desktop-dotnet-core` §3.1, M4)
```csharp
internal static partial class NativeInput
{
    [LibraryImport("user32.dll", SetLastError = true)]
    internal static unsafe partial uint SendInput(
        uint cInputs,
        INPUT* pInputs,
        int cbSize);
}

[StructLayout(LayoutKind.Sequential)]
internal struct INPUT
{
    public uint Type; // 0 = MOUSE, 1 = KEYBOARD
    public INPUTUNION Union;
}

[StructLayout(LayoutKind.Explicit)]
internal struct INPUTUNION
{
    [FieldOffset(0)] public MOUSEINPUT Mouse;
    [FieldOffset(0)] public KEYBDINPUT Keyboard;
    [FieldOffset(0)] public HARDWAREINPUT Hardware; // Ensures 32-byte union size on x64
}

[StructLayout(LayoutKind.Sequential)]
internal struct KEYBDINPUT
{
    public ushort Vk;
    public ushort Scan;
    public uint Flags;
    public uint Time;
    public nuint ExtraInfo; // Tagged with JARVIS_SYNTHETIC_MAGIC (0x4A525653)
}

[StructLayout(LayoutKind.Sequential)]
internal struct MOUSEINPUT
{
    public int Dx;
    public int Dy;
    public uint MouseData;
    public uint Flags;
    public uint Time;
    public nuint ExtraInfo; // Tagged with JARVIS_SYNTHETIC_MAGIC (0x4A525653)
}
```

### 5.2 Batching Savings (`windows-desktop-dotnet-core` M4)
- **Rule:** Never call `SendInput` inside a `foreach` loop per keystroke or chord.
- **Batching:** Build `Span<INPUT>` on stack (`stackalloc INPUT[N]` for `N <= 64`, or `ArrayPool<INPUT>`) and invoke `SendInput` **once** for hotkeys, `KEYEVENTF_UNICODE` text strings, and move+click sequences (`Savings = (N - 1) × FixedTransitionCost`).
- **`dwExtraInfo` Tagging:** Every synthetic `INPUT` sets `ExtraInfo = JARVIS_SYNTHETIC_MAGIC` so the low-level hook distinguishes agent input from physical user input.

---

## 6. Isolated `Windows.Media.SpeechRecognition` & `SpeechSynthesizer`

- **Isolation:** Run `SpeechRecognizer` and `SpeechSynthesizer` on a dedicated async worker service (`ISpeechAdapter`), never on the UI thread or STA UIA thread.
- **Barge-In Cancellation:** Wrap playback in a `CancellationTokenSource`; on VAD or `WH_KEYBOARD_LL` interrupt, call `cts.Cancel()` and `mediaPlayer.Pause()` within `< 20 ms`.
- **Fallback:** If Windows Speech privacy permission is disabled (`0x80045509` / `UnauthorizedAccessException`), return `Result<SpeechState>.Failure("SpeechPermissionDenied")` and route audio capture to Python `faster-whisper`.

---

## 7. `< 5 ms` Low-Level Hooks (`WH_KEYBOARD_LL` / `WH_MOUSE_LL`)

- **Hook Thread:** Dedicated high-priority thread running a Win32 `GetMessage` loop.
- **Hook Callback Contract (`< 5 ms` hard budget, target `< 0.1 ms`):**
  1. Read `KBDLLHOOKSTRUCT*` / `MSLLHOOKSTRUCT*`.
  2. Ignore synthetic events where `dwExtraInfo == JARVIS_SYNTHETIC_MAGIC`.
  3. If physical `VK_ESCAPE` pressed OR physical mouse delta `> 25 px` while agent is active -> set `Volatile.Write(ref _killSwitchTripped, true)` and post to lock-free `Channel<HookEvent>.Writer.TryWrite(...)` (`DropOldest`).
  4. Immediately `return CallNextHookEx(nint.Zero, nCode, wParam, lParam);` — zero allocations, zero locks, zero logging inside the hook.

---

## 8. UIPI Detection (`OpenProcessToken`)

- **Pre-Actuation Check:**
  1. `GetWindowThreadProcessId(hwnd, out uint pid)` -> `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION, false, pid)` -> `OpenProcessToken(hProcess, TOKEN_QUERY, out hToken)`.
  2. `GetTokenInformation(hToken, TokenIntegrityLevel, ...)` -> compare target RID against current process integrity RID.
  3. Inspect `SendInput` return value (`0` with `ERROR_ACCESS_DENIED (5)`).
- **Behavior:** Never auto-elevate. Return `Result<ActionReceipt>.Failure("UIPI_ELEVATED_TARGET")` and notify user.

---

## 9. Overlay UI Hygiene & C#/.NET Patterns

- **`WeakEventManager` / Weak Listeners (`windows-desktop-dotnet-core` M3):** Never use direct `+=` from Singleton `OverlayStatusViewModel` to transient Views/Popups; use `WeakEventManager` (WPF) or `WeakReference<T>` dispatch (WinUI 3).
- **Compiled `{x:Bind}` & Layout Cascade Avoidance (`M1`, `M2`):** Use `{x:Bind}` on high-frequency status indicators; position bounding-box highlights via `RenderTransform` (`TranslateTransform` / `CompositeTransform`), never `Width`/`Height`/`Margin` per frame.
- **DI Composition Root (`csharp-design-patterns-core` M3):** Enable `ValidateScopes = true; ValidateOnBuild = true;`; use `IOptionsMonitor<JarvisOptions>` in Singletons.
- **NRT Flow-Analysis (`csharp-language-core` M4):** Re-narrow nullable references across `await` boundaries.

---

## 10. Step-by-Step Implementation Checklist
- [ ] **Step 1:** Configure `Jarvis.Host.Windows.csproj` (`net11.0-windows10.0.26100.0`, `AllowUnsafeBlocks`, `Nullable=enable`) and `app.manifest` (`PerMonitorV2`).
- [ ] **Step 2:** Implement `DpiNormalizer` (virtual screen bounds, `GetDpiForMonitor`, physical <-> `SendInput` `[0..65535]` conversion).
- [ ] **Step 3:** Implement `[LibraryImport]` `NativeInput` with blittable `INPUT`/`MOUSEINPUT`/`KEYBDINPUT` structs, `JARVIS_SYNTHETIC_MAGIC`, and batched `SendInput(Span<INPUT>)`.
- [ ] **Step 4:** Implement `LowLevelHookService` (`WH_KEYBOARD_LL` + `WH_MOUSE_LL`) on dedicated thread with `< 5 ms` lock-free `Channel<HookEvent>`.
- [ ] **Step 5:** Implement `UipiInspector` (`OpenProcessToken` + `TokenIntegrityLevel`).
- [ ] **Step 6:** Implement `UiaPerceptionService` on dedicated `[STAThread]` with `IUIAutomationCacheRequest`.
- [ ] **Step 7:** Implement `ScreenCaptureService` (DXGI + WGC) staging D3D11 textures into `MmfFrameRingBuffer`.
- [ ] **Step 8:** Implement `WinRtOcrAdapter` and `SpeechAdapter` with barge-in.
- [ ] **Step 9:** Build lightweight Overlay HUD using `{x:Bind}`, `RenderTransform`, `WeakEventManager`, and `ValidateScopes = true`.
- [ ] **Step 10:** Verify with unit tests (`sizeof(INPUT) == 40`, negative monitor coords, UIPI `Result.Failure`, `< 50 ms` `Esc` kill-switch abort).
