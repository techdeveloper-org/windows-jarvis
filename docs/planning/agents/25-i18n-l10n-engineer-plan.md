# Internationalization (i18n) & Localization (l10n) Engineering Plan — Windows Jarvis

- **Agent:** `i18n-l10n-engineer`
- **Domain Scope:** Unicode Normalization (`NFC`/`NFKC`), Grapheme-Cluster-Safe Cursor & Length Semantics, Windows IME / `SendInput` `KEYEVENTF_UNICODE` Injection for Devanagari & Non-ASCII, Locale-Aware Formatting (`en-IN`, `en-US`, `hi-IN`, `hi-Latn`), and Externalized `.resx` / JSON Resource Bundles for HUD & TTS
- **Exact Skills Read & Cited:**
  - `agents/i18n-l10n-engineer/agent.md`
  - `skills/i18n-l10n-math-foundations-core/SKILL.md`
  - `skills/locale-aware-formatting-core/SKILL.md`

---

## 1. Per-Locale CLDR Specification

| Locale | Script / Register | Digit Grouping (`M1`) | Date (`M3`) | Currency (`M2`) | Timezone (`M4`) |
|---|---|---|---|---|---|
| **`en-IN`** | Latin (Indian English) | Indian 3-then-2 (`10,00,000.00`) | `d/M/yyyy` | `INR` (`₹1,00,000.00`) | `Asia/Kolkata` |
| **`en-US`** | Latin (US English) | Western 3-3-3 (`1,000,000.00`) | `M/d/yyyy` | `USD` (`$100,000.00`) | Named zone (tzdata/ICU) |
| **`hi-IN`** | Devanagari (`U+0900–U+097F`) | Indian 3-then-2 (`10,00,000.00`) | `d/M/yyyy` (Devanagari months) | `INR` (`₹1,00,000.00`) | `Asia/Kolkata` |
| **`hi-Latn`** | Latin (Hinglish code-switched) | Indian 3-then-2 (`10,00,000.00`) | `d/M/yyyy` | `INR` (`₹1,00,000.00`) | `Asia/Kolkata` |

- **Round-Trip Safety (`M6`):** IPC payloads, logs, and LLM tool arguments use ISO 8601 and invariant numeric formats; locale formatting applies only at HUD/TTS display boundaries.

---

## 2. Unicode Normalization (`NFC` & `NFKC`) & Grapheme Safety (`M1–M6`)

- **Interchange / Storage / IPC -> `NFC`:** Normalize all STT transcripts, UIA/OCR text, Named Pipe payloads, and `SendInput` strings to `NFC` (`NFC(NFC(s)) = NFC(s)`).
- **Tier 0/1 Match Key -> `NFKC`:** Fold fullwidth/ligatures/NBSP for deterministic & Levenshtein (`1 - d[m,n]/max(m,n)`) command matching while keeping `NFC` for display.
- **Devanagari Logical Order & Collation:** Operate on logical `NFC` order (matras after consonants); sort app/UIA lists with DUCET locale-tailored collation (`CultureInfo.CompareInfo`), never ordinal codepoint sort.
- **Grapheme-Cluster-Safe Truncation (`M4`):** Use UAX #29 Extended Grapheme Clusters (`StringInfo` in .NET, `regex \X` in Python) for HUD pill truncation (`<= 32` graphemes) and `Backspace` counts — never `Substring` / `s[:N]` which splits Devanagari conjuncts (`क्ष`) or surrogate pairs.

---

## 3. Windows IME & `SendInput` `KEYEVENTF_UNICODE` Pipeline (`.NET 11`)

1. Normalize input to `NFC`.
2. **IME Guard:** Query `ImmGetContext(hwnd)` -> `ImmGetOpenStatus(hImc)`; if an Indic/Hindi IME is composing, complete composition (`ImmNotifyIME(..., NI_COMPOSITIONSTR, CPS_COMPLETE, 0)`) before injection.
3. **UTF-16 Batch Emission:** Emit `KEYEVENTF_UNICODE (0x0004)` / `KEYEVENTF_KEYUP (0x0006)` pairs in a single `SendInput` batch (preserving surrogate pairs atomically for astral emoji/chars).
4. **Clipboard Fallback:** If UIA/frame-diff verification detects dropped characters in legacy terminals/Electron, fall back to `CF_UNICODETEXT` clipboard save -> `Ctrl+V` -> restore.

---

## 4. Externalized Resource Bundles & Hinglish TTS

- **`.NET 11` HUD (`src/Jarvis.Hud/Resources/`):** `Strings.resx` (`en-US` fallback), `Strings.en-IN.resx`, `Strings.hi-IN.resx`, `Strings.hi-Latn.resx`.
- **`Python 3.13` (`src/jarvis_core/locales/`):** `messages.json` with ICU MessageFormat plurals; fallback chain `hi-Latn -> hi-IN -> en-IN -> en-US`.
- **Hinglish TTS:** Query `SpeechSynthesizer.AllVoices` by BCP-47 tag and wrap English technical tokens in `<lang xml:lang="en-IN">` inside `<speak xml:lang="hi-IN">` SSML.
- **CI Gates:** Fail CI if any resource string is non-`NFC`, misses key/placeholder parity, or exceeds `32` grapheme clusters in pill labels.
