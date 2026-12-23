# UI / UX & Motion Design Plan — Windows Jarvis

- **Agent:** `ui-ux-designer`
- **Domain Scope:** Desktop HUD UX, Virtual Cursor & Bounding-Box Motion Curves, Windows 11 Fluent OKLCH Design Tokens, HITL Confirmation Modal UX, and WCAG 2.2 AA / APCA Accessibility
- **Exact Skills Read & Cited:**
  - `agents/ui-ux-designer/agent.md`
  - `skills/ui-ux-core/SKILL.md`
  - `skills/design-tokens-core/SKILL.md`
  - `skills/animations-core/SKILL.md`

---

## 1. Architectural Decision: 2D Fluent Glassmorphic HUD
- **Decision:** 2D Windows 11 Fluent Acrylic/Mica Overlay (Zero WebGL/3D) — respects the `15.4 GB` RAM / Intel Arc iGPU budget and keeps focus on the user's primary workspace.

---

## 2. Skydive-Style Non-Intrusive Desktop HUD UX

### 2.1 Spatial Layout & Perception Laws
- **8pt Grid Pill:** `height = 40 px`, `min-width = 160 px`, `max-width = 320 px`, padding `8 px / 16 px`, `border-radius = 9999 px`, anchored `16 px` from bottom-center (or user-dragged edge).
- **Click-Through Safety:** `WS_EX_TRANSPARENT | WS_EX_TOPMOST | WS_EX_NOACTIVATE` everywhere except over the explicit `Pause / Kill` hit-box (`36×36 px`), preventing focus stealing.
- **Hick's & Miller's Laws:** Max `3` simultaneous interactive controls; Weber-Fechner state shifts (`>= 20%` luminance/accent shift + icon + text label).

### 2.2 Floating Status Pill: 5 Explicit States
| State | Visual Indicator | Copy | Interactive Controls |
|---|---|---|---|
| **`Idle`** | Neutral dot (`oklch(0.65 0.02 240)`), mic-off | `"Jarvis Ready · Ctrl+Space"` | Mic (`36×36px`) |
| **`Listening`** | Radial mic ring (`oklch(0.62 0.19 250)`), mic-on | `"Listening..."` + 1-line transcript | Stop/Mute (`36×36px`) |
| **`Thinking`** | Shimmer sweep (`oklch(0.68 0.16 285)`), spark icon | `"Routing (Tier 1)..."` | Cancel / `Esc` (`36×36px`) |
| **`Acting`** | Active tool badge (`oklch(0.68 0.17 155)`) | `"Clicking Save"` + `Pause (Esc)` | `Pause` (`40×32px`) |
| **`Paused/Killed`** | High-visibility amber/red (`oklch(0.65 0.20 30)`) | `"Paused by user"` / `"Killed via Esc"` | `Resume` + `Dismiss` (`36×36px`) |

---

## 3. Virtual Cursor & Target Bounding-Box Motion Curves (60 fps)

- **Compositor-Only Rule:** Animate **only** `transform` (`TranslateTransform`, `ScaleTransform`) and `opacity` (`< 4 ms/frame` within `16.67 ms` budget).
- **Virtual Cursor Glide:** Damped spring (`stiffness k = 400`, `damping c = 30`, `mass m = 1`, `ζ = 0.75`) or `cubic-bezier(0.16, 1, 0.3, 1)`, duration `clamp(120 + 6*sqrt(D_px), 120ms, 320ms)`, click ripple `80–120 ms`.
- **Bounding-Box Highlight:** Enter `180 ms` `cubic-bezier(0.34, 1.56, 0.64, 1)`, Exit `135 ms` `cubic-bezier(0.4, 0, 1, 1)`, `2 px` accent stroke inset `2 px` outside target UIA bounds.
- **`prefers-reduced-motion`:** Query `SPI_GETCLIENTAREAANIMATION` / `UISettings.AnimationsEnabled` — snap cursor (`0 ms` glide) + `<= 100 ms` opacity fade, disable shimmer/pulse loops.

---

## 4. Windows 11 Fluent OKLCH Design Tokens (Light & Dark)

```css
:root {
  --oklch-brand-500: oklch(0.62 0.19 250);
  --oklch-brand-600: oklch(0.54 0.19 250);
  --oklch-brand-300: oklch(0.78 0.16 250);
  --oklch-danger-500: oklch(0.60 0.21 27);
}
[data-theme="light"] {
  --color-surface-acrylic: oklch(0.98 0.005 240 / 0.78);
  --color-surface-modal:   oklch(0.99 0.003 240 / 0.94);
  --color-text-primary:    oklch(0.16 0.010 240);
  --color-accent:          var(--oklch-brand-600);
  --color-danger:          oklch(0.52 0.21 27);
}
[data-theme="dark"] {
  --color-surface-acrylic: oklch(0.18 0.008 240 / 0.76);
  --color-surface-modal:   oklch(0.21 0.008 240 / 0.94);
  --color-text-primary:    oklch(0.96 0.005 240);
  --color-accent:          var(--oklch-brand-300);
  --color-danger:          oklch(0.72 0.18 27);
}
```
- **Typography:** `'Segoe UI Variable', 'Segoe UI'` + `'Cascadia Code'` for paths/args (`12 / 14 / 16 / 20 px`).
- **Z-Index Scale:** `--z-highlight: 1030`, `--z-cursor: 1040`, `--z-pill: 1050`, `--z-modal-bg: 1060`, `--z-modal: 1070`.

---

## 5. HITL Confirmation Modal & WCAG 2.2 AA Accessibility

- **HITL Modal (`448 px` width, optical center `+5%` top):** Shield-alert header + live countdown (`30s -> 0s` linear bar turning `--color-danger` in final `10s`) + plain-language target card + Safe-Default Footer (**initial focus on `"Deny (Esc)"`**, `"Approve Action"` separated by `16 px` gap).
- **WCAG 2.2 AA / APCA:** Body text `>= 4.5:1` (`Lc >= 75`), headings/icons `>= 3.0:1` (`Lc >= 60`), `:focus-visible` `2 px` ring with `3 px` offset, `role="alertdialog"` focus trap (`Esc` -> immediate `DENY`), `aria-live="polite"` pill announcements.
