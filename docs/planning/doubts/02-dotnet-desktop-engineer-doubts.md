# Agent 02 Doubts: `dotnet-desktop-engineer`

> **Plan File:** [`02-dotnet-desktop-engineer-plan.md`](../agents/02-dotnet-desktop-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** Which UI framework should `Jarvis.Host.Windows` use for the Skydive-style transparent click-through HUD overlay and tray icon — **WinUI 3 (WindowsAppSDK unpackaged)** or **WPF**?
   - *Context / Why it matters:* §1.1 leaves this undecided (`WinUI 3 ... OR WPF if AllowsTransparency="True" click-through (WS_EX_TRANSPARENT | WS_EX_LAYERED) per-pixel alpha overlay is required`). WinUI 3 unpackaged and WPF have completely different `.csproj` SDKs, `{x:Bind}` vs `WeakEventManager` patterns, and transparency interop. This decision blocks Step 1 (`Jarvis.Host.Windows.csproj`) and Step 9 (Overlay HUD).
   - **Resolution:** **Resolved.** Lock **WPF (`net11.0-windows10.0.26100.0`)** with `AllowsTransparency="True"` and `WS_EX_TRANSPARENT | WS_EX_LAYERED | WS_EX_NOACTIVATE` for the click-through HUD overlay and tray host (zero external Windows App SDK Runtime dependency).

2. **Question:** Is `.NET 11.0.101` (`net11.0-windows10.0.26100.0`) verified to be compatible with the chosen UI framework (`WindowsAppSDK` / WPF) and `Microsoft.Windows.SDK.NET.Ref` on this machine?
   - *Context / Why it matters:* Both `03-orchestrated-master-plan.md` and `02` target `.NET 11.0.101` (`net11.0-windows10.0.26100.0`). If `WindowsAppSDK` or WinRT projection packages do not yet target `net11.0-windows10.0.26100.0` cleanly, Step 1 will fail to restore/build.
   - **Resolution:** **Resolved.** Verified `.NET 11.0.101` is installed locally (`C:\Program Files\dotnet\sdk`), and choosing **WPF** avoids `WindowsAppSDK` preview/runtime issues on `net11.0-windows10.0.26100.0`.

3. **Question:** Which process owns the **primary** STT/TTS voice pipeline — `.NET` (`Windows.Media.SpeechRecognition` / `SpeechSynthesizer` in `02` §6) or `Python` (`Silero VAD` + `faster-whisper` + `Piper TTS` in `03` §3)?
   - *Context / Why it matters:* `02` §6 treats WinRT `SpeechRecognizer`/`SpeechSynthesizer` as primary and falls back to Python `faster-whisper` on permission failure, whereas `03` §3 treats Python `Silero VAD + faster-whisper + Piper` as primary and SAPI5/`SpeechSynthesizer` as fallback. Implementing both as primary will cause duplicate mic capture, conflicting barge-in cancellation, and wasted work.
   - **Resolution:** **Resolved.** **Python (`Silero VAD + faster-whisper + Piper TTS`)** owns the primary voice pipeline; `.NET` (`SpeechSynthesizer`) is used only as offline SAPI5 TTS fallback.

4. **Question:** What is the exact coordinate origin and scope of frames written into `Local\WindowsJarvis.FrameRing.v1` (foreground monitor only, active window via WGC, or full virtual desktop)?
   - *Context / Why it matters:* `02` §3.1 uses both `IDXGIOutputDuplication` (which is per-monitor output) and `GraphicsCaptureItem` (per-window or per-monitor). Python's `TemplateMatcher` and `RoiVerifier` (`03` §2) assume frame coordinates map directly to physical screen coordinates; if `.NET` writes a window-cropped or secondary-monitor frame without communicating its virtual-screen `(offset_x, offset_y)`, clicks will miss their targets.
   - **Resolution:** **Resolved.** Capture the **foreground monitor** (or active window via WGC) in physical pixels and write `(virtual_offset_x, virtual_offset_y, width, height, dpi_scale)` into the MMF frame header so Python translates ROI matches back to physical virtual-screen coordinates.

5. **Question:** Should the `WH_MOUSE_LL` physical mouse-move kill switch (`> 25 px` in `02` §7) be measured per raw hook event or cumulatively over a short time window (e.g., `100 ms`), and should it **pause** or **abort** the active `TaskSaga`?
   - *Context / Why it matters:* High-polling-rate mice or tiny desk bumps can trigger/miss a per-event `25 px` check, and `README.md` says *"immediately pauses/aborts agent control"* while `02` §7 sets a boolean `_killSwitchTripped`. Clarifying pause-vs-abort determines whether the current `TaskSaga` can be resumed or must be torn down.
   - **Resolution:** **Resolved.** Measure mouse delta cumulatively over a **`100 ms` sliding window** (`> 25 DIP` scaled by monitor DPI) excluding `LLMHF_INJECTED` synthetic events, and **pause** the active `TaskSaga` (allowing user resume or explicit abort).
