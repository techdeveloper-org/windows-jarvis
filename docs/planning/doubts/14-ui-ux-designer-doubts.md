# Agent 14 Doubts: `ui-ux-designer`

> **Plan File:** [`14-ui-ux-designer-plan.md`](../agents/14-ui-ux-designer-plan.md)  
> **Status:** Resolved

1. **Question:** Which exact `.NET 11` UI technology will render the HUD overlay, virtual cursor, bounding-box highlight, and HITL modal (WinUI 3, WPF, or direct Win32/DirectComposition/WebView2)?
   - *Context / Why it matters:* `14-ui-ux-designer-plan.md` §3–4 uses CSS syntax (`:root`, `oklch(...)`, `:focus-visible`, `role="alertdialog"`) alongside Win32 flags (`WS_EX_TRANSPARENT | WS_EX_TOPMOST | WS_EX_NOACTIVATE`) and XAML-like transforms (`TranslateTransform`, `ScaleTransform`). Each stack has major trade-offs: WPF lacks native CSS `oklch()`/`backdrop-filter`, WebView2 adds RAM against the `250–450 MB` `.NET 11` host budget (`13-site-reliability-engineer-plan.md` §3), and WinUI 3 has specific transparent/click-through windowing constraints.
   - **Resolution:** **Resolved.** Lock **WPF (`net11.0-windows10.0.26100.0`)** with `AllowsTransparency="True"` and `WS_EX_TRANSPARENT | WS_EX_LAYERED | WS_EX_NOACTIVATE` (low RAM, native click-through, zero WebView2/WinAppSDK overhead).

2. **Question:** In what format should design tokens be delivered (`CSS` vs. `JSON` + `XAML ResourceDictionary`), and who writes the `.NET` view/animation code?
   - *Context / Why it matters:* `14-ui-ux-designer-plan.md` §4 defines tokens in CSS, while `03-orchestrated-master-plan.md` §1–2 puts all Windows UI inside the `.NET 11` host (`dotnet-desktop-engineer` / `loop-safety-engineer`). Confirming the token pipeline prevents manual translation errors in OKLCH-to-sRGB/Color conversion and animation spring curves (`k=400, c=30, m=1`).
   - **Resolution:** **Resolved.** Agent 14 delivers **JSON design tokens** + generated **WPF `ResourceDictionary.xaml`** (with pre-converted sRGB hex/Alpha values), and `02` (`dotnet-desktop-engineer`) implements the WPF views/animations.

3. **Question:** How should the Status Pill (`16 px` from bottom-center) and Virtual Cursor behave across multi-monitor, mixed-DPI, and negative-coordinate setups?
   - *Context / Why it matters:* `03-orchestrated-master-plan.md` §2 & §10 require Per-Monitor V2 DPI awareness and multi-monitor negative-coordinate support, while `14-ui-ux-designer-plan.md` §2.1 & §3 specifies pill anchoring and `2 px` UIA bounding-box highlights without stating which monitor hosts the pill (primary vs. active-window vs. cursor monitor) or how physical-pixel UIA bounds map to overlay DIPs across DPI boundaries.
   - **Resolution:** **Resolved.** Anchor the Status Pill to the **primary monitor** (`16 DIP` from bottom-center), and span/position the virtual cursor & `2 DIP` highlight overlay per-monitor by converting physical UIA `RECT`s to DIPs using `GetDpiForMonitor / 96.0`.

4. **Question:** How does the global `WH_KEYBOARD_LL` / `WH_MOUSE_LL` Kill Switch (`Esc` or `> 25px` physical mouse move) interact with the HITL Confirmation Modal?
   - *Context / Why it matters:* `14-ui-ux-designer-plan.md` §5 uses `Esc` to `DENY` the modal and expects the user to click `"Approve Action"` (which is separated by `16 px` from `"Deny (Esc)"`), whereas `03-orchestrated-master-plan.md` §8 (`loop-safety-engineer`) triggers a global `X_kill` halt on any `Esc` or physical mouse move `> 25px`. If the global mouse hook isn't paused/scoped while the HITL modal is open, moving the mouse to click `"Approve Action"` will immediately kill the session.
   - **Resolution:** **Resolved.** While the HITL Modal is open, **suspend the `> 25 DIP` global mouse-move kill switch** (so the user can click `"Approve Action"`), and bind `Esc` inside the modal to `DENY` (returning control to `TaskSaga` as aborted).

5. **Question:** Are the System Tray menu, Cloud API key / Ollama settings UI, and UIPI elevation warning part of `ui-ux-designer`'s scope in Phase 5?
   - *Context / Why it matters:* `03-orchestrated-master-plan.md` §1, §2, and §9 require a tray UI, optional API key / model configuration (DPAPI-backed), and clear user notification on UIPI `ERROR_ACCESS_DENIED`, none of which are currently designed in `14-ui-ux-designer-plan.md`.
   - **Resolution:** **Resolved.** Include **System Tray context menu**, **Settings dialog** (Ollama/OpenVINO + opt-in DPAPI Cloud API key), and **UIPI elevation warning banner** in `14`'s Phase 5 deliverables.
