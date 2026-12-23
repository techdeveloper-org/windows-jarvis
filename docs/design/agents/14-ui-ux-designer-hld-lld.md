# Agent 14 HLD & LLD: `ui-ux-designer`

> **Agent:** `14` — `ui-ux-designer`  
> **Target Runtime:** `.NET 11` (`net11.0-windows10.0.26100.0`) WPF Host (`Jarvis.Host.Windows`)  
> **Upstream Inputs:** [`14-ui-ux-designer-plan.md`](../../planning/agents/14-ui-ux-designer-plan.md), [`14-ui-ux-designer-doubts.md`](../../planning/doubts/14-ui-ux-designer-doubts.md), [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md)  
> **Downstream Consumers:** Agent `02` (`dotnet-desktop-engineer`), Agent `08` (`loop-safety-engineer`), Agent `10` (`qa-testing-agent`), Agent `25` (`i18n-l10n-engineer`)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Domain Ownership
Agent `14` owns the visual architecture, interaction design, motion specification, accessibility compliance, and WPF theming/overlay contracts for Windows Jarvis:
- **2D Fluent Glassmorphic HUD (`OverlayHudWindow`)**: Click-through, non-activating 8pt-grid Floating Status Pill (`Idle`, `Listening`, `Thinking`, `Acting`, `Paused/Killed`), Virtual Cursor (`VirtualCursorControl`), and UIA Target Bounding-Box Highlight (`BoundingBoxHighlightControl`) across multi-monitor, mixed-DPI topologies.
- **HITL Confirmation Modal (`HitlApprovalWindow`)**: `448 DIP` non-focus-stealing confirmation dialog with `30s` countdown, safe-default focus on `Deny (Esc)`, dual-modality voice/click approval, and foreground `HWND` restoration.
- **Phase 5 Auxiliary Surfaces**: System Tray context menu (`TrayContextMenu.xaml`), Settings dialog (`SettingsWindow.xaml` for `openvino-genai` primary / Ollama adapter / opt-in DPAPI Cloud API key), and UIPI Elevation Warning Banner (`UipiWarningBanner.xaml`).
- **Design Token Pipeline**: Canonical OKLCH JSON tokens (`tokens/fluent-tokens.json`) compiled into WPF `ResourceDictionary` XAML files (`Themes/FluentTokens.Light.xaml`, `Themes/FluentTokens.Dark.xaml`, `Themes/MotionTokens.xaml`) with pre-converted sRGB `#AARRGGBB` values.

### 1.2 Locked Decisions & Cross-Agent Conflict Enforcement (`00-cross-agent-conflicts.md` #1–#10)
| Conflict / Doubt | Locked Resolution Enforced in This Design |
|---|---|
| **Conflict #1 (Naming & Layout)** | `Jarvis.sln` at root; all WPF UI, overlays, themes, and view models live under `src/dotnet/Jarvis.Host.Windows/` (`Overlay/`, `Themes/`, `Tray/`, `Settings/`, `ViewModels/`); tests under `tests/dotnet/Jarvis.Host.Windows.Tests/`. |
| **Conflict #2 (IPC & IDL)** | UI state transitions and HITL prompts are driven by `Jarvis.Application` (`TaskSaga`) via strongly typed domain events mapped from `schemas/ipc/*.proto` (Named Pipe `\\.\pipe\WindowsJarvis.Control.v1`). |
| **Conflict #3 (Tool Catalog & Negative Coords)** | Bounding-box highlights and virtual cursor glide accept signed multi-monitor coordinates (`-32768..32767`) for canonical tools (`open_app`, `click_element`, `type_text`, `hotkey`, `wait_for_change`, `done`). |
| **Conflict #4 (Token Budget)** | `modify(δ)` user corrections captured in `HitlApprovalWindow` are capped at `120` chars (`<= 40` tokens) so `ContextBundle` remains within `<= 2,000` tokens (`system_tokens <= 600`). |
| **Conflict #5 & Doubt #1 (WPF Framework)** | **WPF (`net11.0-windows10.0.26100.0`)** with `AllowsTransparency="True"`, `WindowStyle="None"`, `Topmost="True"`, `ShowInTaskbar="False"`, and Win32 `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE` (zero WebView2 / WindowsAppSDK runtime dependency). |
| **Conflict #6 (Voice Pipeline)** | Status Pill `Listening` transcript and HITL voice modality (`"approve"` / `"deny"` / `modify(δ)`) bind to Python `Silero VAD + faster-whisper` primary pipeline (Hinglish `hi-Latn`/`hi-IN`/`en-IN`) with `.NET` SAPI5 fallback. |
| **Conflict #7 (Tier 1/2 Runtime)** | Status Pill `Thinking` displays `"Routing (Tier 1)..."` (Zero-LLM) or `"Thinking (Tier 2A)..."` (`openvino-genai` / Ollama); `SettingsWindow` enforces Cloud Tier 2B **disabled by default** unless user explicitly opts in via DPAPI. |
| **Conflict #8 (Resilience Constants)** | HITL modal and Status Pill surface deterministic `T_max = 15` step counters and `B = 25,000` token budget warnings without triggering redundant compaction. |
| **Conflict #9 & Doubt #4 (Kill Switch vs HITL)** | Opening `HitlApprovalWindow` calls `ILowLevelHookService.SetHitlModalSuspended(true)` to suspend the global `> 25 DIP` (`100 ms` window) mouse kill switch so the user can click `"Approve Action"`. `Esc` inside the modal maps deterministically to `DENY`, closes the modal, restores the prior foreground `HWND`, and calls `SetHitlModalSuspended(false)`. |
| **Conflict #10 (CI & Hardware Split)** | XAML compilation, token contrast checks, ViewModel unit tests, and `ReduceMotion` logic run on `windows-latest`; live `WS_EX_TRANSPARENT` hit-testing, multi-DPI `GetDpiForMonitor`, and 60 fps `CompositionTarget.Rendering` frame-time checks run on self-hosted Windows 11 hardware. |
| **Doubt #2 (Token Delivery)** | Agent `14` specifies `tokens/fluent-tokens.json` and concrete WPF `ResourceDictionary` XAML (`Themes/*.xaml`); Agent `02` integrates and wires them in `Jarvis.Host.Windows`. |
| **Doubt #3 (Multi-Monitor & Mixed-DPI)** | Status Pill anchors to the **primary monitor** (`16 DIP` from bottom-center). `OverlayHudWindow` spans the virtual desktop (or per-monitor overlay canvases) and converts physical UIA `RECT`s to WPF DIPs via `GetDpiForMonitor(hMonitor, MDT_EFFECTIVE_DPI) / 96.0`. |
| **Doubt #5 (Phase 5 Scope)** | Includes `TrayContextMenu.xaml`, `SettingsWindow.xaml` (Ollama/OpenVINO + DPAPI Cloud key), and `UipiWarningBanner.xaml`. |

---

## 2. High-Level Design (HLD)

### 2.1 HUD Overlay & HITL UX Architecture

```mermaid
flowchart TB
    subgraph App["Jarvis.Application & Adapters.Windows"]
        SAGA["TaskSaga / State Machine"]
        HOOK["ILowLevelHookService\n(WH_KEYBOARD_LL / WH_MOUSE_LL)"]
        UIA["UIA / Multi-Monitor DPI Mapper\n(GetDpiForMonitor / 96.0)"]
        VOICE["Voice Pipeline\n(faster-whisper + Piper / SAPI5)"]
    end

    subgraph Host["Jarvis.Host.Windows (WPF net11.0-windows10.0.26100.0)"]
        VM["OverlayStatusViewModel\n(5 HUD States + Motion + Theme)"]
        OVL["OverlayHudWindow\nAllowsTransparency=True\nWS_EX_TRANSPARENT | LAYERED | NOACTIVATE"]
        PILL["FloatingStatusPill\n(8pt Grid, 40 DIP h, Primary Monitor)"]
        CUR["VirtualCursorControl\n(Spring k=400, c=30, m=1)"]
        BOX["BoundingBoxHighlightControl\n(2 DIP Stroke, -2 DIP Inset)"]
        HITL["HitlApprovalWindow\n(448 DIP, 30s Timer, Default=Deny)"]
        TRAY["TrayContextMenu + SettingsWindow\n+ UipiWarningBanner"]
    end

    SAGA -->|"State / Step / Target RECT"| VM
    UIA -->|"Physical RECT -> DIPs"| VM
    VOICE -->|"Transcript / HITL Voice"| VM
    VM --> OVL
    OVL --> PILL
    OVL --> CUR
    OVL --> BOX
    SAGA -->|"P1/P3 Risky Action"| HITL
    HITL -->|"OnActivated: Suspend >25 DIP Mouse"| HOOK
    HITL -->|"Esc=Deny / Approve / modify(δ)"| SAGA
    HITL -->|"OnClosed: Restore HWND & Resume Hook"| HOOK
    VM --> TRAY
```

### 2.2 Visual Perception & Interaction Laws
1. **Non-Intrusive 8pt Grid Pill (`FloatingStatusPill`)**:
   - Dimensions: `Height = 40 DIP`, `MinWidth = 160 DIP`, `MaxWidth = 320 DIP`, `Padding = 16,8`, `CornerRadius = 20` (full pill).
   - Placement: Anchored `16 DIP` above the primary monitor work-area bottom-center (`SystemParameters.WorkArea`), never obscuring taskbar icons.
   - Click-Through Safety: `OverlayHudWindow` sets `WS_EX_TRANSPARENT | WS_EX_LAYERED | WS_EX_NOACTIVATE` via `SetWindowLongPtr`. Hit-testing is enabled **only** for the explicit `36×36 DIP` (`Pause` / `Mic` / `Resume`) button region via `WM_NCHITTEST` or a dedicated non-transparent hit-box window when interactive.
   - Hick's & Miller's Laws: Maximum `3` simultaneous interactive controls; state transitions enforce Weber-Fechner `>= 20%` luminance/accent shift paired with icon + text label.
2. **Five Explicit HUD States**:
   - `Idle`: Neutral dot (`#9499A3`), mic-off, `"Jarvis Ready · Ctrl+Space"`, `Mic (36×36 DIP)`.
   - `Listening`: Radial mic ring (`#3B82F6` / `oklch(0.62 0.19 250)`), `"Listening..."` + 1-line Hinglish/English transcript, `Stop (36×36 DIP)`.
   - `Thinking`: Shimmer sweep (`#8B5CF6` / `oklch(0.68 0.16 285)`), `"Routing (Tier 1)..."` or `"Thinking (Tier 2A)..."`, `Cancel / Esc (36×36 DIP)`.
   - `Acting`: Active emerald badge (`#10B981` / `oklch(0.68 0.17 155)`), `"Clicking Save"` + `Step n/15`, `Pause (40×32 DIP)`.
   - `PausedOrKilled`: High-visibility amber/red (`#EF4444` / `oklch(0.65 0.20 30)`), `"Paused by user"` / `"Killed via Esc"`, `Resume` + `Dismiss (36×36 DIP)`.
3. **Virtual Cursor & Bounding-Box Motion (`60 fps` Compositor-Only)**:
   - Animate **only** `RenderTransform` (`TranslateTransform`, `ScaleTransform`) and `Opacity` so WPF's render thread (`MilCore`) executes zero measure/arrange layout passes.
   - **Virtual Cursor Glide**: Critically-underdamped spring (`stiffness k = 400`, `damping c = 30`, `mass m = 1`, `ζ = 0.75`) sampled per `CompositionTarget.Rendering` tick, or fallback `CubicBezier(0.16, 1.0, 0.3, 1.0)` with duration `clamp(120 + 6 * sqrt(D_dip), 120ms, 320ms)`. Click ripple: `80–120 ms` scale `0.6 -> 1.4` + opacity `0.85 -> 0.0`.
   - **Bounding-Box Highlight**: Enter `180 ms` (`CubicBezier(0.34, 1.56, 0.64, 1.0)`), Exit `135 ms` (`CubicBezier(0.4, 0.0, 1.0, 1.0)`), `2 DIP` accent stroke inset `2 DIP` outside target UIA bounds.
   - **Reduced Motion**: Query `SystemParameters.ClientAreaAnimation` (`SPI_GETCLIENTAREAANIMATION`) and `UISettings.AnimationsEnabled`. When disabled, snap cursor in `0 ms`, cap opacity fades to `<= 100 ms`, and disable shimmer/pulse loops.
4. **HITL Confirmation Modal (`HitlApprovalWindow`)**:
   - Dimensions: `Width = 448 DIP`, positioned at optical center (`+5%` vertical offset above geometric center of primary monitor).
   - Structure: Shield-alert header + `30s -> 0s` linear countdown bar (transitions to Danger Red in final `10s`) + plain-language action & target card + optional `modify(δ)` 1-line correction box (`MaxLength = 120`) + Safe-Default Footer (**initial keyboard focus on `Deny (Esc)`**, `Approve Action` separated by `16 DIP` gap).
   - Safety & Focus: Captures `GetForegroundWindow()` before showing; calls `ILowLevelHookService.SetHitlModalSuspended(true)` on `Activated`; binds `Esc` to `DENY`; restores prior `HWND` and calls `SetHitlModalSuspended(false)` on `Closed`.
5. **WCAG 2.2 AA & APCA Accessibility**:
   - Normal body text contrast `>= 4.5:1` (`APCA Lc >= 75`); large headings/icons/borders `>= 3.0:1` (`APCA Lc >= 60`).
   - Keyboard focus ring: `2 DIP` solid accent stroke with `3 DIP` outer offset (`FocusVisualStyle`).
   - UI Automation peers (`AutomationProperties.Name`, `AutomationProperties.LiveSetting="Polite"` on Status Pill, `AutomationControlType.Window` / AlertDialog semantics on HITL modal).

### 2.3 Upstream & Downstream Contracts
| Direction | Component | Contract |
|---|---|---|
| **Upstream** | `Jarvis.Application` (`TaskSaga`) | Pushes `HudStateSnapshot` (state enum, step index, transcript, tool name, physical UIA `RECT` + `hMonitor`) and `HitlPromptRequest` (action summary, risk tier `P1`/`P3`, timeout `30s`). |
| **Upstream** | `Jarvis.Adapters.Windows` | Provides `GetDpiForMonitor` scale factors and `ILowLevelHookService` suspension hook. |
| **Downstream** | `ILowLevelHookService` | `SetHitlModalSuspended(bool)` called strictly on `HitlApprovalWindow` lifecycle transitions. |
| **Downstream** | `TaskSaga` | Receives `HitlDecision(Approved \| Denied \| Modified(delta) \| TimedOut)` and Pill `Pause/Resume/Cancel` commands. |

### 2.4 NFRs & SLOs
| Metric | Target | Hard Ceiling | Verification |
|---|---|---|---|
| **Overlay Render Frame Time** | `< 2.0 ms` | `< 4.0 ms` (`< 16.67 ms` 60 fps) | `CompositionTarget.Rendering` + OTel histogram |
| **HUD State Transition Latency** | `< 16 ms` | `< 33 ms` | Dispatch-to-render timestamp |
| **HITL Modal Open-to-Focus** | `< 50 ms` | `< 100 ms` | `Deny (Esc)` receives focus immediately |
| **WPF Overlay RAM Footprint** | `< 35 MB` | `< 55 MB` | Part of `250–450 MB` `.NET 11` host budget |
| **Contrast Compliance** | `Lc >= 75` / `4.5:1` | `0` WCAG AA failures | Automated token contrast unit test |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact File Paths (`Jarvis.Host.Windows`)
```text
src/dotnet/Jarvis.Host.Windows/
├── Themes/
│   ├── tokens/
│   │   └── fluent-tokens.json
│   ├── FluentTokens.Light.xaml
│   ├── FluentTokens.Dark.xaml
│   └── MotionTokens.xaml
├── Overlay/
│   ├── NativeWindowStyles.cs
│   ├── DpiCoordinateMapper.cs
│   ├── OverlayHudWindow.xaml
│   ├── OverlayHudWindow.xaml.cs
│   ├── FloatingStatusPill.xaml
│   ├── FloatingStatusPill.xaml.cs
│   ├── VirtualCursorControl.xaml
│   ├── VirtualCursorControl.xaml.cs
│   ├── BoundingBoxHighlightControl.xaml
│   ├── BoundingBoxHighlightControl.xaml.cs
│   ├── HitlApprovalWindow.xaml
│   ├── HitlApprovalWindow.xaml.cs
│   └── UipiWarningBanner.xaml
├── Tray/
│   └── TrayContextMenu.xaml
├── Settings/
│   ├── SettingsWindow.xaml
│   └── SettingsWindow.xaml.cs
└── ViewModels/
    ├── OverlayStatusViewModel.cs
    ├── HitlApprovalViewModel.cs
    └── SettingsViewModel.cs
```

### 3.2 Design Tokens (`fluent-tokens.json` & WPF `ResourceDictionary`)

#### 3.2.1 `Themes/tokens/fluent-tokens.json` (OKLCH Source of Truth)
```json
{
  "meta": { "version": "1.0.0", "colorSpace": "oklch", "target": "wpf-srgb-hex" },
  "zIndex": { "highlight": 1030, "cursor": 1040, "pill": 1050, "modalBg": 1060, "modal": 1070 },
  "typography": {
    "uiFamily": "Segoe UI Variable, Segoe UI",
    "monoFamily": "Cascadia Code, Consolas",
    "sizesDip": { "xs": 12, "sm": 14, "md": 16, "lg": 20 }
  },
  "themes": {
    "light": {
      "surfaceAcrylic": { "oklch": "oklch(0.98 0.005 240 / 0.78)", "wpf": "#C7F8F9FB" },
      "surfaceModal":   { "oklch": "oklch(0.99 0.003 240 / 0.94)", "wpf": "#F0FCFCFE" },
      "textPrimary":    { "oklch": "oklch(0.16 0.010 240)",        "wpf": "#FF111318" },
      "textSecondary":  { "oklch": "oklch(0.42 0.012 240)",        "wpf": "#FF4B5260" },
      "accent":         { "oklch": "oklch(0.54 0.190 250)",        "wpf": "#FF1D5FD6" },
      "success":        { "oklch": "oklch(0.55 0.160 155)",        "wpf": "#FF0E8A5D" },
      "warning":        { "oklch": "oklch(0.62 0.180 65)",         "wpf": "#FFB45309" },
      "danger":         { "oklch": "oklch(0.52 0.210 27)",         "wpf": "#FFC8232C" },
      "borderSubtle":   { "oklch": "oklch(0.16 0.010 240 / 0.14)", "wpf": "#24111318" }
    },
    "dark": {
      "surfaceAcrylic": { "oklch": "oklch(0.18 0.008 240 / 0.76)", "wpf": "#C2161920" },
      "surfaceModal":   { "oklch": "oklch(0.21 0.008 240 / 0.94)", "wpf": "#F01C2029" },
      "textPrimary":    { "oklch": "oklch(0.96 0.005 240)",        "wpf": "#FFF3F5F8" },
      "textSecondary":  { "oklch": "oklch(0.75 0.010 240)",        "wpf": "#FFB0B7C3" },
      "accent":         { "oklch": "oklch(0.78 0.160 250)",        "wpf": "#FF7CB3FF" },
      "success":        { "oklch": "oklch(0.74 0.150 155)",        "wpf": "#FF4ADE80" },
      "warning":        { "oklch": "oklch(0.78 0.160 70)",         "wpf": "#FFFBBF24" },
      "danger":         { "oklch": "oklch(0.72 0.180 27)",         "wpf": "#FFF87171" },
      "borderSubtle":   { "oklch": "oklch(0.96 0.005 240 / 0.16)", "wpf": "#29F3F5F8" }
    }
  }
}
```

#### 3.2.2 `Themes/FluentTokens.Dark.xaml` & `Themes/MotionTokens.xaml`
```xml
<!-- Themes/FluentTokens.Dark.xaml (Light variant mirrors identical keys) -->
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:sys="clr-namespace:System;assembly=System.Runtime">
    <Color x:Key="Color.Surface.Acrylic">#C2161920</Color>
    <Color x:Key="Color.Surface.Modal">#F01C2029</Color>
    <Color x:Key="Color.Text.Primary">#FFF3F5F8</Color>
    <Color x:Key="Color.Text.Secondary">#FFB0B7C3</Color>
    <Color x:Key="Color.Accent">#FF7CB3FF</Color>
    <Color x:Key="Color.Success">#FF4ADE80</Color>
    <Color x:Key="Color.Warning">#FFFBBF24</Color>
    <Color x:Key="Color.Danger">#FFF87171</Color>
    <Color x:Key="Color.Border.Subtle">#29F3F5F8</Color>

    <SolidColorBrush x:Key="Brush.Surface.Acrylic" Color="{StaticResource Color.Surface.Acrylic}" />
    <SolidColorBrush x:Key="Brush.Surface.Modal" Color="{StaticResource Color.Surface.Modal}" />
    <SolidColorBrush x:Key="Brush.Text.Primary" Color="{StaticResource Color.Text.Primary}" />
    <SolidColorBrush x:Key="Brush.Text.Secondary" Color="{StaticResource Color.Text.Secondary}" />
    <SolidColorBrush x:Key="Brush.Accent" Color="{StaticResource Color.Accent}" />
    <SolidColorBrush x:Key="Brush.Success" Color="{StaticResource Color.Success}" />
    <SolidColorBrush x:Key="Brush.Warning" Color="{StaticResource Color.Warning}" />
    <SolidColorBrush x:Key="Brush.Danger" Color="{StaticResource Color.Danger}" />
    <SolidColorBrush x:Key="Brush.Border.Subtle" Color="{StaticResource Color.Border.Subtle}" />

    <FontFamily x:Key="Font.Ui">Segoe UI Variable, Segoe UI</FontFamily>
    <FontFamily x:Key="Font.Mono">Cascadia Code, Consolas</FontFamily>
    <sys:Double x:Key="FontSize.Xs">12</sys:Double>
    <sys:Double x:Key="FontSize.Sm">14</sys:Double>
    <sys:Double x:Key="FontSize.Md">16</sys:Double>
    <sys:Double x:Key="FontSize.Lg">20</sys:Double>

    <Style x:Key="FocusVisual.Accessible" TargetType="Control">
        <Setter Property="Template">
            <Setter.Value>
                <ControlTemplate>
                    <Rectangle Margin="-3"
                               Stroke="{DynamicResource Brush.Accent}"
                               StrokeThickness="2"
                               RadiusX="6"
                               RadiusY="6"
                               SnapsToDevicePixels="True" />
                </ControlTemplate>
            </Setter.Value>
        </Setter>
    </Style>
</ResourceDictionary>
```

```xml
<!-- Themes/MotionTokens.xaml -->
<ResourceDictionary xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
                    xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
                    xmlns:sys="clr-namespace:System;assembly=System.Runtime">
    <sys:Double x:Key="Motion.Spring.Stiffness">400</sys:Double>
    <sys:Double x:Key="Motion.Spring.Damping">30</sys:Double>
    <sys:Double x:Key="Motion.Spring.Mass">1</sys:Double>
    <Duration x:Key="Motion.Highlight.Enter">0:0:0.180</Duration>
    <Duration x:Key="Motion.Highlight.Exit">0:0:0.135</Duration>
    <Duration x:Key="Motion.ClickRipple">0:0:0.100</Duration>
    <Duration x:Key="Motion.ReducedMotion.Fade">0:0:0.090</Duration>
    <CubicEase x:Key="Ease.Enter" EasingMode="EaseOut" />
    <QuadraticEase x:Key="Ease.Exit" EasingMode="EaseIn" />
</ResourceDictionary>
```

### 3.3 Core Overlay, DPI Mapping, Motion & HITL Implementations

#### 3.3.1 `Overlay/NativeWindowStyles.cs` & `Overlay/DpiCoordinateMapper.cs`
```csharp
using System.Runtime.InteropServices;
using System.Windows;
using System.Windows.Interop;

namespace Jarvis.Host.Windows.Overlay;

/// <summary>
/// Applies Win32 extended window styles for click-through, non-activating HUD overlays
/// and captures or restores foreground window focus around HITL modal interactions.
/// </summary>
public static partial class NativeWindowStyles
{
    private const int GwlExStyle = -20;
    private const nint WsExTransparent = 0x00000020;
    private const nint WsExLayered = 0x00080000;
    private const nint WsExNoActivate = 0x08000000;
    private const nint WsExToolWindow = 0x00000080;

    /// <summary>
    /// Marks a WPF <see cref="Window"/> as layered, transparent to hit-testing, and non-activating.
    /// </summary>
    /// <param name="window">The initialized WPF overlay window.</param>
    public static void ApplyClickThroughOverlay(Window window)
    {
        var hwnd = new WindowInteropHelper(window).Handle;
        if (hwnd == nint.Zero)
        {
            return;
        }

        var currentStyle = GetWindowLongPtr(hwnd, GwlExStyle);
        var updatedStyle = currentStyle | WsExTransparent | WsExLayered | WsExNoActivate | WsExToolWindow;
        _ = SetWindowLongPtr(hwnd, GwlExStyle, updatedStyle);
    }

    /// <summary>
    /// Captures the handle of the currently active foreground window.
    /// </summary>
    /// <returns>The foreground <c>HWND</c>, or <see cref="nint.Zero"/> if none.</returns>
    public static nint CaptureForegroundWindow() => GetForegroundWindow();

    /// <summary>
    /// Restores focus to a previously captured foreground window handle.
    /// </summary>
    /// <param name="hwnd">The target window handle to restore.</param>
    public static void RestoreForegroundWindow(nint hwnd)
    {
        if (hwnd != nint.Zero)
        {
            _ = SetForegroundWindow(hwnd);
        }
    }

    [LibraryImport("user32.dll", EntryPoint = "GetWindowLongPtrW")]
    private static partial nint GetWindowLongPtr(nint hWnd, int nIndex);

    [LibraryImport("user32.dll", EntryPoint = "SetWindowLongPtrW")]
    private static partial nint SetWindowLongPtr(nint hWnd, int nIndex, nint dwNewLong);

    [LibraryImport("user32.dll")]
    private static partial nint GetForegroundWindow();

    [LibraryImport("user32.dll")]
    [return: MarshalAs(UnmanagedType.Bool)]
    private static partial bool SetForegroundWindow(nint hWnd);
}
```

```csharp
using System.Runtime.InteropServices;
using System.Windows;

namespace Jarvis.Host.Windows.Overlay;

/// <summary>
/// Converts physical Win32/UIA screen coordinates (including negative multi-monitor coordinates)
/// into WPF device-independent pixels (DIPs) using per-monitor DPI awareness.
/// </summary>
public static partial class DpiCoordinateMapper
{
    private const uint MonitorDefaultToNearest = 2;
    private const int MdtEffectiveDpi = 0;

    /// <summary>
    /// Converts a physical pixel rectangle into WPF DIPs for the monitor hosting the rectangle.
    /// </summary>
    /// <param name="leftPx">Signed physical left coordinate.</param>
    /// <param name="topPx">Signed physical top coordinate.</param>
    /// <param name="widthPx">Physical width in pixels.</param>
    /// <param name="heightPx">Physical height in pixels.</param>
    /// <param name="virtualOriginDipX">Overlay window virtual-screen left origin in DIPs.</param>
    /// <param name="virtualOriginDipY">Overlay window virtual-screen top origin in DIPs.</param>
    /// <returns>A <see cref="Rect"/> positioned in overlay-local DIP coordinates.</returns>
    public static Rect PhysicalToOverlayDip(
        int leftPx,
        int topPx,
        int widthPx,
        int heightPx,
        double virtualOriginDipX,
        double virtualOriginDipY)
    {
        var point = new NativePoint(leftPx + (widthPx / 2), topPx + (heightPx / 2));
        var hMonitor = MonitorFromPoint(point, MonitorDefaultToNearest);
        var scale = 1.0;

        if (hMonitor != nint.Zero && GetDpiForMonitor(hMonitor, MdtEffectiveDpi, out var dpiX, out _) == 0 && dpiX > 0)
        {
            scale = dpiX / 96.0;
        }

        var dipX = (leftPx / scale) - virtualOriginDipX;
        var dipY = (topPx / scale) - virtualOriginDipY;
        return new Rect(dipX, dipY, Math.Max(1.0, widthPx / scale), Math.Max(1.0, heightPx / scale));
    }

    [StructLayout(LayoutKind.Sequential)]
    private readonly record struct NativePoint(int X, int Y);

    [LibraryImport("user32.dll")]
    private static partial nint MonitorFromPoint(NativePoint pt, uint dwFlags);

    [LibraryImport("shcore.dll")]
    private static partial int GetDpiForMonitor(nint hmonitor, int dpiType, out uint dpiX, out uint dpiY);
}
```

#### 3.3.2 `ViewModels/OverlayStatusViewModel.cs` & `Overlay/VirtualCursorControl.xaml.cs`
```csharp
using System.ComponentModel;
using System.Runtime.CompilerServices;
using System.Windows;

namespace Jarvis.Host.Windows.ViewModels;

/// <summary>
/// Represents the five canonical HUD states of the Floating Status Pill.
/// </summary>
public enum HudActivityState
{
    Idle,
    Listening,
    Thinking,
    Acting,
    PausedOrKilled
}

/// <summary>
/// Observable state model driving the Floating Status Pill, Virtual Cursor,
/// Bounding-Box Highlight, and reduced-motion accessibility flags.
/// </summary>
public sealed class OverlayStatusViewModel : INotifyPropertyChanged
{
    private HudActivityState _state = HudActivityState.Idle;
    private string _statusText = "Jarvis Ready · Ctrl+Space";
    private string _transcriptLine = string.Empty;
    private Rect _highlightBoundsDip = Rect.Empty;
    private Point _cursorTargetDip = new(-100, -100);
    private bool _isHighlightVisible;
    private bool _isCursorVisible;
    private bool _reducedMotion;

    /// <summary>Occurs when a property value changes.</summary>
    public event PropertyChangedEventHandler? PropertyChanged;

    /// <summary>Gets or sets the current HUD activity state.</summary>
    public HudActivityState State
    {
        get => _state;
        set => SetField(ref _state, value);
    }

    /// <summary>Gets or sets the primary status label displayed in the pill.</summary>
    public string StatusText
    {
        get => _statusText;
        set => SetField(ref _statusText, value);
    }

    /// <summary>Gets or sets the single-line live transcript shown during listening.</summary>
    public string TranscriptLine
    {
        get => _transcriptLine;
        set => SetField(ref _transcriptLine, value);
    }

    /// <summary>Gets or sets the UIA target highlight rectangle in overlay-local DIPs.</summary>
    public Rect HighlightBoundsDip
    {
        get => _highlightBoundsDip;
        set => SetField(ref _highlightBoundsDip, value);
    }

    /// <summary>Gets or sets the virtual cursor target position in overlay-local DIPs.</summary>
    public Point CursorTargetDip
    {
        get => _cursorTargetDip;
        set => SetField(ref _cursorTargetDip, value);
    }

    /// <summary>Gets or sets whether the target bounding-box highlight is visible.</summary>
    public bool IsHighlightVisible
    {
        get => _isHighlightVisible;
        set => SetField(ref _isHighlightVisible, value);
    }

    /// <summary>Gets or sets whether the virtual cursor is visible.</summary>
    public bool IsCursorVisible
    {
        get => _isCursorVisible;
        set => SetField(ref _isCursorVisible, value);
    }

    /// <summary>Gets or sets whether OS reduced-motion preference is active.</summary>
    public bool ReducedMotion
    {
        get => _reducedMotion;
        set => SetField(ref _reducedMotion, value);
    }

    private void SetField<T>(ref T field, T value, [CallerMemberName] string? propertyName = null)
    {
        if (EqualityComparer<T>.Default.Equals(field, value))
        {
            return;
        }

        field = value;
        PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
    }
}
```

```csharp
using System.Diagnostics;
using System.Windows;
using System.Windows.Controls;
using System.Windows.Media;

namespace Jarvis.Host.Windows.Overlay;

/// <summary>
/// Renders the compositor-only virtual cursor using a critically-underdamped spring
/// (<c>k=400, c=30, m=1</c>) over <see cref="TranslateTransform"/> with zero layout passes.
/// </summary>
public partial class VirtualCursorControl : UserControl
{
    private const double Stiffness = 400.0;
    private const double Damping = 30.0;
    private const double Mass = 1.0;

    private readonly TranslateTransform _translate = new();
    private Point _position;
    private Point _target;
    private Vector _velocity;
    private long _lastTimestamp;
    private bool _isAnimating;

    /// <summary>Initializes a new instance of <see cref="VirtualCursorControl"/>.</summary>
    public VirtualCursorControl()
    {
        RenderTransform = _translate;
    }

    /// <summary>
    /// Moves the virtual cursor to <paramref name="targetDip"/> using spring physics or instant snap.
    /// </summary>
    /// <param name="targetDip">Target coordinates in overlay-local DIPs.</param>
    /// <param name="reducedMotion">If true, snaps immediately with zero glide.</param>
    public void MoveTo(Point targetDip, bool reducedMotion)
    {
        _target = targetDip;
        if (reducedMotion)
        {
            _position = targetDip;
            _velocity = default;
            _translate.X = targetDip.X;
            _translate.Y = targetDip.Y;
            StopLoop();
            return;
        }

        if (!_isAnimating)
        {
            _lastTimestamp = Stopwatch.GetTimestamp();
            _isAnimating = true;
            CompositionTarget.Rendering += OnCompositionRendering;
        }
    }

    private void OnCompositionRendering(object? sender, EventArgs e)
    {
        var now = Stopwatch.GetTimestamp();
        var dt = Math.Min(0.033, (now - _lastTimestamp) / (double)Stopwatch.Frequency);
        _lastTimestamp = now;

        var displacement = _position - _target;
        var force = (-Stiffness * displacement) - (Damping * _velocity);
        _velocity += (force / Mass) * dt;
        _position += _velocity * dt;

        _translate.X = _position.X;
        _translate.Y = _position.Y;

        if (displacement.Length < 0.25 && _velocity.Length < 0.5)
        {
            _position = _target;
            _translate.X = _target.X;
            _translate.Y = _target.Y;
            StopLoop();
        }
    }

    private void StopLoop()
    {
        if (!_isAnimating)
        {
            return;
        }

        CompositionTarget.Rendering -= OnCompositionRendering;
        _isAnimating = false;
    }
}
```

#### 3.3.3 `Overlay/HitlApprovalWindow.xaml` & `HitlApprovalWindow.xaml.cs`
```xml
<!-- Overlay/HitlApprovalWindow.xaml -->
<Window x:Class="Jarvis.Host.Windows.Overlay.HitlApprovalWindow"
        xmlns="http://schemas.microsoft.com/winfx/2006/xaml/presentation"
        xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
        Width="448"
        SizeToContent="Height"
        WindowStyle="None"
        AllowsTransparency="True"
        Background="Transparent"
        Topmost="True"
        ShowInTaskbar="False"
        ResizeMode="NoResize"
        AutomationProperties.Name="Human-in-the-Loop Action Confirmation">
    <Border Background="{DynamicResource Brush.Surface.Modal}"
            BorderBrush="{DynamicResource Brush.Border.Subtle}"
            BorderThickness="1"
            CornerRadius="12"
            Padding="20">
        <StackPanel>
            <DockPanel LastChildFill="True">
                <TextBlock Text="Confirm Action"
                           FontFamily="{DynamicResource Font.Ui}"
                           FontSize="{DynamicResource FontSize.Lg}"
                           FontWeight="SemiBold"
                           Foreground="{DynamicResource Brush.Text.Primary}" />
                <TextBlock DockPanel.Dock="Right"
                           HorizontalAlignment="Right"
                           Text="{Binding CountdownLabel}"
                           FontFamily="{DynamicResource Font.Mono}"
                           FontSize="{DynamicResource FontSize.Sm}"
                           Foreground="{Binding CountdownBrush}" />
            </DockPanel>

            <ProgressBar Height="4"
                         Margin="0,12,0,12"
                         Minimum="0"
                         Maximum="30"
                         Value="{Binding RemainingSeconds}"
                         Foreground="{Binding CountdownBrush}" />

            <TextBlock Text="{Binding PlainLanguageSummary}"
                       TextWrapping="Wrap"
                       FontFamily="{DynamicResource Font.Ui}"
                       FontSize="{DynamicResource FontSize.Sm}"
                       Foreground="{DynamicResource Brush.Text.Primary}" />

            <TextBox Margin="0,12,0,16"
                     MaxLength="120"
                     Text="{Binding ModifyDeltaText, UpdateSourceTrigger=PropertyChanged}"
                     FontFamily="{DynamicResource Font.Ui}"
                     FontSize="{DynamicResource FontSize.Sm}"
                     AutomationProperties.Name="Optional correction instruction" />

            <StackPanel Orientation="Horizontal" HorizontalAlignment="Right">
                <Button x:Name="DenyButton"
                        Content="Deny (Esc)"
                        IsCancel="True"
                        MinWidth="112"
                        Height="36"
                        FocusVisualStyle="{DynamicResource FocusVisual.Accessible}"
                        Click="OnDenyClick" />
                <Button x:Name="ApproveButton"
                        Content="Approve Action"
                        Margin="16,0,0,0"
                        MinWidth="128"
                        Height="36"
                        Background="{DynamicResource Brush.Accent}"
                        FocusVisualStyle="{DynamicResource FocusVisual.Accessible}"
                        Click="OnApproveClick" />
            </StackPanel>
        </StackPanel>
    </Border>
</Window>
```

```csharp
using System.Windows;
using System.Windows.Input;

namespace Jarvis.Host.Windows.Overlay;

/// <summary>
/// Non-focus-stealing-safe HITL confirmation modal that suspends the global
/// 25 DIP mouse kill switch while open, binds <c>Esc</c> to Deny, and restores
/// the prior foreground window on close.
/// </summary>
public partial class HitlApprovalWindow : Window
{
    private readonly Action<bool> _setMouseKillSwitchSuspended;
    private readonly nint _priorForegroundHwnd;

    /// <summary>
    /// Initializes a new instance of <see cref="HitlApprovalWindow"/>.
    /// </summary>
    /// <param name="setMouseKillSwitchSuspended">Callback to suspend/resume the global mouse kill switch.</param>
    public HitlApprovalWindow(Action<bool> setMouseKillSwitchSuspended)
    {
        _setMouseKillSwitchSuspended = setMouseKillSwitchSuspended;
        _priorForegroundHwnd = NativeWindowStyles.CaptureForegroundWindow();
        InitializeComponent();
        Loaded += OnWindowLoaded;
        Activated += OnWindowActivated;
        Closed += OnWindowClosed;
        PreviewKeyDown += OnWindowPreviewKeyDown;
    }

    private void OnWindowLoaded(object sender, RoutedEventArgs e)
    {
        var workArea = SystemParameters.WorkArea;
        Left = workArea.Left + ((workArea.Width - Width) / 2.0);
        Top = workArea.Top + ((workArea.Height - ActualHeight) * 0.45);
        DenyButton.Focus();
    }

    private void OnWindowActivated(object? sender, EventArgs e)
    {
        _setMouseKillSwitchSuspended(true);
    }

    private void OnWindowClosed(object? sender, EventArgs e)
    {
        _setMouseKillSwitchSuspended(false);
        NativeWindowStyles.RestoreForegroundWindow(_priorForegroundHwnd);
    }

    private void OnWindowPreviewKeyDown(object sender, KeyEventArgs e)
    {
        if (e.Key == Key.Escape)
        {
            e.Handled = true;
            DialogResult = false;
            Close();
        }
    }

    private void OnDenyClick(object sender, RoutedEventArgs e)
    {
        DialogResult = false;
        Close();
    }

    private void OnApproveClick(object sender, RoutedEventArgs e)
    {
        DialogResult = true;
        Close();
    }
}
```

### 3.4 Phase 5 Auxiliary Surfaces (`Tray/`, `Settings/`, `UipiWarningBanner.xaml`)
- **`Tray/TrayContextMenu.xaml`**: Provides `Pause / Resume Jarvis`, `Open Settings`, `Theme: Auto / Light / Dark`, `View Recent Audit Log`, and `Exit Jarvis` with keyboard mnemonics and `36 DIP` row height.
- **`Settings/SettingsWindow.xaml`**: Configures `Tier 2A` runtime (`openvino-genai` Intel Arc iGPU primary vs Ollama adapter, `5 min` idle unload toggle), `Voice` language (`Hinglish / English`), and opt-in `Cloud Tier 2B` toggle (disabled by default; API key stored exclusively via Windows DPAPI / Credential Manager, never in plaintext config).
- **`Overlay/UipiWarningBanner.xaml`**: High-contrast amber warning banner (`448 DIP` max width, auto-dismiss or explicit `Dismiss`) surfaced when `ERROR_ACCESS_DENIED` occurs on an elevated target window, explaining that Jarvis intentionally operates non-elevated and offering manual user takeover.

### 3.5 Error Handling & OpenTelemetry Instrumentation
- **Error Handling**:
  - `GetDpiForMonitor` failure: safely falls back to `1.0` scale (`96 DPI`) without throwing on the UI thread.
  - Transient popup / `CompositionTarget.Rendering` listeners: unsubscribed deterministically in `StopLoop()` and via `WeakEventManager<OverlayStatusViewModel, PropertyChangedEventArgs>` to prevent memory leaks over `4–8h` soak runs.
  - HITL `30s` timer expiry: deterministically sets `DialogResult = false` (`DENY`), invokes `SetHitlModalSuspended(false)`, and restores `_priorForegroundHwnd`.
- **OpenTelemetry (`Meter("Jarvis.Host.Windows.Ui")`)**:
  - `jarvis.ui.overlay.frame_ms` (Histogram, `ms`): measures `CompositionTarget.Rendering` tick cost.
  - `jarvis.ui.hitl.decision_total` (Counter, tags: `outcome=approved|denied|modified|timeout`).
  - `jarvis.ui.dpi.fallback_total` (Counter): increments if `GetDpiForMonitor` falls back to `96 DPI`.

### 3.6 Triad Test Strategy (`tests/dotnet/Jarvis.Host.Windows.Tests/`)
| Category | Target & Environment | Assertions |
|---|---|---|
| **Positive** | `OverlayStatusViewModel`, `fluent-tokens.json`, `DpiCoordinateMapper` (`windows-latest`) | All 5 HUD states update labels/properties; all Light/Dark token pairs pass WCAG AA `>= 4.5:1` (text) and `>= 3.0:1` (accent/border); `150%` DPI maps physical `RECT` to exact DIPs. |
| **Negative** | `HitlApprovalWindow`, `SettingsViewModel` (`windows-latest` + Self-Hosted Win11) | `Esc` always returns `DENY` (`DialogResult == false`); `30s` timeout auto-denies; Cloud Tier 2B stays disabled when DPAPI key is absent; `modify(δ)` rejects `> 120` chars. |
| **Edge-Case** | Multi-monitor negative coords, `ReducedMotion`, HITL hook suspension (Self-Hosted Win11) | Negative `x = -1920` on secondary `125%` DPI monitor maps cleanly; `ReducedMotion = true` snaps cursor in `0 ms`; `HitlApprovalWindow` calls `SetHitlModalSuspended(true)` on `Activated` and `(false)` + restores `HWND` on `Closed`. |
