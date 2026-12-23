# Agent 25 HLD & LLD: `i18n-l10n-engineer`

> **System:** Windows Jarvis (`.NET 11` Host + `Python 3.13` Worker)  
> **Agent:** `i18n-l10n-engineer` (Agent 25)  
> **Status:** Design Locked (All 10 Cross-Agent Conflicts & 5 Agent Doubts Resolved)  
> **Sources:** [`25-i18n-l10n-engineer-plan.md`](../../planning/agents/25-i18n-l10n-engineer-plan.md), [`25-i18n-l10n-engineer-doubts.md`](../../planning/doubts/25-i18n-l10n-engineer-doubts.md), [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md)

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Owned Responsibilities
Agent 25 owns internationalization (`i18n`), localization (`l10n`), Unicode safety, and multilingual/Hinglish text & speech boundaries across both runtimes:
1. **Supported Locales & Fallback Chain:** `hi-Latn` -> `hi-IN` -> `en-IN` -> `en-US` (invariant fallback).
2. **Unicode Normalization (`NFC` / `NFKC`):**
   - `NFC` is mandatory on all interchange, IPC Protobuf payloads, STT transcripts, UIA/OCR text, resource strings, and `SendInput` payloads (`NFC(NFC(s)) = NFC(s)`).
   - `NFKC` is used exclusively as a normalized match key for Tier 0 deterministic/fuzzy command matching and Aho-Corasick pre-filtering, preserving `NFC` for display and injection.
3. **Grapheme-Cluster Safety (UAX #29):**
   - Extended Grapheme Cluster (`StringInfo` in `.NET 11`, `regex` `\X` in `Python 3.13`) cursoring, `Backspace` counting, and HUD pill truncation (`<= 32` graphemes). Never slice UTF-16 code units (`Substring`) or Python codepoints (`s[:N]`) on user-visible or Devanagari strings (e.g., conjuncts like `क्ष` or astral emoji).
4. **Windows `KEYEVENTF_UNICODE` Input Pipeline:**
   - Pre-injection `NFC` normalization, `ImmGetContext` / `ImmNotifyIME(CPS_COMPLETE)` IME composition guard, atomic UTF-16 surrogate-pair `SendInput` batch emission (`KEYEVENTF_UNICODE = 0x0004`, `KEYEVENTF_KEYUP = 0x0002`), and opt-in `CF_UNICODETEXT` clipboard fallback (disabled by default on sensitive/password contexts).
5. **Externalized Resource Bundles:**
   - `.NET 11` WPF HUD `.resx` bundles in `src/dotnet/Jarvis.Host.Windows/Resources/`.
   - `Python 3.13` ICU MessageFormat JSON bundles in `src/python/jarvis_worker/locales/`.
6. **Multilingual STT & Hinglish TTS Routing:**
   - Primary voice pipeline in Python: `Silero VAD` + `faster-whisper` (INT8 multilingual `small`/`base`) + `Piper TTS` (primary for English/`hi-Latn`).
   - `.NET 11` Windows SAPI5 `SpeechSynthesizer` fallback with BCP-47 voice resolution (`hi-IN` -> `en-IN` -> `en-US`) and mixed-language SSML (`<speak xml:lang="hi-IN">` + `<lang xml:lang="en-IN">`) when `hi-IN`/`en-IN` voice packs are installed.

### 1.2 Locked Cross-Agent & Doubt Resolutions Enforced

| Resolution ID | Locked Decision | How Agent 25 Enforces It |
|---|---|---|
| **Conflict #1** | `Jarvis.sln`; `.NET 11` under `src/dotnet/Jarvis.*`; `Python 3.13` under `src/python/jarvis_worker/`; tests under `tests/dotnet/` & `tests/python/`. | `.resx` placed in `src/dotnet/Jarvis.Host.Windows/Resources/`; input adapters in `src/dotnet/Jarvis.Adapters.Windows/Input/`; Python i18n in `src/python/jarvis_worker/adapters/i18n/` and `locales/`. |
| **Conflict #2** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`schemas/ipc/`) as single source of truth; `Local\WindowsJarvis.FrameEvent.v1` for MMF. | All Protobuf `string` fields (transcripts, UIA text, `type_text.text`, HUD status) are normalized to `NFC` before serialization and validated as `NFC` on ingress; wire dates/numbers remain ISO 8601 / invariant. |
| **Conflict #3** | Canonical `system-prompt-v1.md` tool catalog (`open_app`, `click_element`, `type_text(text, clear_first, submit_enter)`, `hotkey`, `wait_for_change`, `done(success)`), negative multi-monitor `x/y` (`-32768..32767`). | `UnicodeTextInjector` implements `type_text` (`NFC` + `KEYEVENTF_UNICODE` + optional `clear_first` grapheme-safe selection + `submit_enter`). |
| **Conflict #4** | `ContextBundle.system_tokens <= 600` inside `2,000`-token budget. | Locale-specific hints or Hinglish normalization metadata never inflate `system_tokens`; all locale formatting happens outside the LLM prompt. |
| **Conflict #5** | WPF (`net11.0-windows10.0.26100.0`) with `AllowsTransparency="True"` + `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE`. | HUD pill enforces `<= 32` grapheme clusters, `TextTrimming="CharacterEllipsis"`, and `MaxWidth="320"` DIP in WPF XAML/code-behind. |
| **Conflict #6** | Python (`Silero VAD + faster-whisper` INT8 multilingual + `Piper TTS`) primary; `.NET` SAPI5 fallback (`hi-IN -> en-IN -> en-US`). | `HinglishTtsRouter` routes `en-*`/`hi-Latn` to `Piper TTS` first and emits fallback requests over Named Pipe to `.NET` SAPI5 when Piper fails or `hi-IN` Devanagari voice is required and available. |
| **Conflict #7** | Tier 0 (`< 50 ms`) in `.NET 11` (`Jarvis.Application`); Tier 1 Zero-LLM; Tier 2A `openvino-genai` / Ollama; Tier 2B off by default. | Tier 0 `NFKC` command matcher lives in `.NET 11`. Phase 1 is English-only (`en-US`/`en-IN`); `hi-Latn` Hinglish Tier 0 patterns activate in Phase 3/5 (`g(q) >= 0.95`, Levenshtein `>= 0.88`, `len >= 5`). |
| **Conflict #8** | `B = 25,000` tokens/task, `N = 10` CB window, `3` `HALF-OPEN` probes, `30s` max backoff, `T_max = 15`. | i18n formatting & TTS fallback errors never retry unboundedly; TTS fallback is a single deterministic hop (`Piper` -> `SAPI5` -> silent HUD text). |
| **Conflict #9** | Kill switch `25 DIP / 100 ms` paused during HITL Modal; Aho-Corasick redacts `[REDACTED_UNTRUSTED_INJECTION]`; sensitive windows block all perception + input. | `UnicodeTextInjector` & `ClipboardFallbackService` abort immediately if target HWND matches Agent 09 sensitive-window denylist; `CF_UNICODETEXT` fallback is disabled by default on sensitive/password contexts. |
| **Conflict #10** | Agents `12–25` integrated in Phase 1–5 DAG; `windows-latest` CI runs unit/contract/static/docs/replay-first gates; self-hosted Win11 runs hook/DXGI/live input/TTS hardware tests. | `.resx` parity, `NFC` validation, and `<= 32`-grapheme CI gates run on `windows-latest`; live `SendInput` / `ImmNotifyIME` / SAPI5 voice tests run on self-hosted Win11. |

---

## 2. High-Level Design (HLD)

### 2.1 Localization, Hinglish Speech & Unicode Input Architecture

```mermaid
flowchart TD
    Mic["User Speech (hi-Latn / hi-IN / en-IN / en-US)"] --> VAD["Python: Silero VAD + faster-whisper (INT8 Multilingual)"]
    VAD -->|"Raw Transcript"| PyNorm["Python: UnicodeNormalizer (NFC + NFKC match key)"]
    PyNorm -->|"Protobuf IPC (NFC UTF-8)"| Pipe["Named Pipe: WindowsJarvis.Control.v1"]

    Pipe --> Tier0[".NET 11 Tier 0 Matcher (NFKC Key, Phase 1 en-*, Phase 3/5 hi-Latn)"]
    Tier0 -->|"Action: type_text"| ImeGuard[".NET 11: ImeCompositionGuard (ImmGetContext / CPS_COMPLETE)"]
    ImeGuard -->|"Not Sensitive HWND"| SendInput[".NET 11: UnicodeTextInjector (KEYEVENTF_UNICODE Batch)"]
    SendInput -->|"Dropped Chars & Opt-In Enabled"| ClipFallback[".NET 11: ClipboardFallbackService (CF_UNICODETEXT -> Ctrl+V)"]

    Tier0 -->|"HUD Status / Prompt"| Resx[".NET 11: Jarvis.Host.Windows/Resources/Strings.*.resx"]
    Resx -->|"<= 32 Graphemes, MaxWidth 320 DIP"| WpfHud["WPF HUD Pill (CharacterEllipsis, Locale-Formatted)"]

    PyNorm -->|"Python Agent Response (ICU MessageFormat)"| Locales["Python: jarvis_worker/locales/*/messages.json"]
    Locales --> TtsRouter["Python: HinglishTtsRouter"]
    TtsRouter -->|"Primary (en-* / hi-Latn)"| Piper["Piper TTS (Local)"]
    TtsRouter -->|"Fallback / hi-IN Devanagari"| SapiFallback[".NET 11: SAPI5 SpeechSynthesizer (hi-IN -> en-IN -> en-US)"]
```

### 2.2 Per-Locale CLDR & Formatting Contract

| Locale | Script / Register | Digit Grouping | Date Format | Currency | Timezone |
|---|---|---|---|---|---|
| `en-IN` | Latin (Indian English) | Indian 3-then-2 (`10,00,000.00`) | `d/M/yyyy` | `INR` (`₹1,00,000.00`) | `Asia/Kolkata` |
| `en-US` | Latin (US English) | Western 3-3-3 (`1,000,000.00`) | `M/d/yyyy` | `USD` (`$100,000.00`) | Named IANA/ICU zone |
| `hi-IN` | Devanagari (`U+0900–U+097F`) | Indian 3-then-2 (`10,00,000.00`) | `d/M/yyyy` | `INR` (`₹1,00,000.00`) | `Asia/Kolkata` |
| `hi-Latn` | Latin (Hinglish code-switched) | Indian 3-then-2 (`10,00,000.00`) | `d/M/yyyy` | `INR` (`₹1,00,000.00`) | `Asia/Kolkata` |

- **Round-Trip Safety:** All Protobuf IPC payloads, OTel logs, and LLM tool arguments use ISO 8601 timestamps and invariant numeric strings. Locale-specific CLDR formatting is applied strictly at the WPF HUD and TTS display boundaries.
- **Collation:** App lists and UIA element sorting use locale-tailored DUCET collation (`CultureInfo.CompareInfo.Compare`), never ordinal codepoint sorting.

### 2.3 Upstream & Downstream Contracts

| Peer Agent | Direction | Contract |
|---|---|---|
| **Agent 01 (`solution-architect`)** | Upstream | Protobuf `.proto` schemas in `schemas/ipc/` define `LocaleCode` (`en-US`, `en-IN`, `hi-IN`, `hi-Latn`), `TypeTextCommand`, and `TtsSpeakRequest` over `\\.\pipe\WindowsJarvis.Control.v1`. |
| **Agent 02 (`dotnet-desktop-engineer`)** | Peer | `Jarvis.Adapters.Windows` hosts `UnicodeTextInjector` and SAPI5 `SpeechSynthesizer` fallback; `Jarvis.Host.Windows` hosts `.resx` bundles. |
| **Agent 03 (`ai-engineer`)** | Peer | `faster-whisper` multilingual STT emits raw text normalized to `NFC` before IPC; `Piper TTS` acts as primary synthesizer. |
| **Agent 04 (`multi-model-router-architect`)** | Downstream | Tier 0 in `.NET 11` (`< 50 ms`) consumes `NFKC`-folded match keys. Phase 1: `en-US`/`en-IN` only; Phase 3/5: `hi-Latn` (`g(q) >= 0.95`, Levenshtein `>= 0.88`, `len >= 5`). |
| **Agent 09 (`security-defense-architect`)** | Upstream | Sensitive-window denylist blocks `UnicodeTextInjector` and `ClipboardFallbackService`; Aho-Corasick pre-filter operates on `NFKC`-folded text so fullwidth/homoglyph bypasses are caught. |
| **Agent 14 (`ui-ux-designer`)** | Downstream | WPF HUD pill binds to `LocalizationService` strings capped at `32` Extended Grapheme Clusters with `MaxWidth="320"` DIP and `TextTrimming="CharacterEllipsis"`. |
| **Agents 16, 21, 23 (`static-analysis`, `sast`, `arch-conformance`)** | Governance | `NetArchTest` and `import-linter` enforce layer boundaries; CI gates validate `NFC` normalization, `.resx`/`messages.json` key parity, and `<= 32`-grapheme pill limits. |

### 2.4 Non-Functional Requirements (NFRs) & SLOs

| Metric | Target SLO | Measurement |
|---|---|---|
| `NFC` / `NFKC` Normalization Latency | `< 1 ms` (p99) for payloads `<= 4 KB` | Microbenchmark (`BenchmarkDotNet` / `pytest-benchmark`) |
| Tier 0 `NFKC` Command Match | `< 5 ms` (p99) inside `< 50 ms` Tier 0 budget | OTel span `jarvis.i18n.tier0_match` |
| `KEYEVENTF_UNICODE` Batch Injection | `< 10 ms` per `<= 256` UTF-16 code units | OTel span `jarvis.input.unicode_inject` |
| HUD Pill Truncation Compliance | `100%` of pill resource strings `<= 32` graphemes | CI static gate on `Strings.*.resx` & `messages.json` |
| Resource Bundle Key Parity | `100%` key & `{placeholder}` parity across all 4 locales | CI static gate (`windows-latest`) |
| TTS Fallback Switchover | `< 150 ms` from `Piper` failure to `SAPI5` start | OTel span `jarvis.tts.fallback` |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact File & Directory Layout

```text
src/
├── dotnet/
│   ├── Jarvis.Host.Windows/
│   │   └── Resources/
│   │       ├── Strings.resx                 # en-US invariant fallback
│   │       ├── Strings.en-IN.resx
│   │       ├── Strings.hi-IN.resx
│   │       ├── Strings.hi-Latn.resx
│   │       └── HudTextFormatter.cs          # Grapheme-safe <= 32 truncation & CLDR formatting
│   └── Jarvis.Adapters.Windows/
│       ├── Input/
│       │   ├── ImeCompositionGuard.cs       # ImmGetContext / ImmNotifyIME(CPS_COMPLETE)
│       │   ├── UnicodeTextInjector.cs       # NFC + KEYEVENTF_UNICODE atomic UTF-16 SendInput
│       │   └── ClipboardFallbackService.cs  # Opt-in CF_UNICODETEXT fallback (blocked on sensitive HWNDs)
│       └── Speech/
│           └── SapiFallbackSynthesizer.cs   # SAPI5 fallback (hi-IN -> en-IN -> en-US) + SSML
└── python/
    └── jarvis_worker/
        ├── adapters/
        │   └── i18n/
        │       ├── __init__.py
        │       ├── unicode_normalizer.py    # NFC/NFKC + regex \X grapheme helpers
        │       ├── locale_bundle.py         # messages.json loader with hi-Latn->hi-IN->en-IN->en-US fallback
        │       └── hinglish_tts_router.py   # Piper primary + IPC SAPI5 fallback routing
        └── locales/
            ├── en-US/messages.json
            ├── en-IN/messages.json
            ├── hi-IN/messages.json
            └── hi-Latn/messages.json
```

### 3.2 `.NET 11` Resource Formatting & Grapheme Safety (`Jarvis.Host.Windows/Resources/`)

```csharp
using System.Globalization;
using System.Text;

namespace Jarvis.Host.Windows.Resources;

/// <summary>
/// Provides locale-aware CLDR formatting and UAX #29 Extended Grapheme Cluster
/// truncation for WPF HUD pill labels and status messages.
/// </summary>
public sealed class HudTextFormatter
{
    public const int MaxPillGraphemes = 32;

    private static readonly string[] FallbackChain =
    [
        "hi-Latn",
        "hi-IN",
        "en-IN",
        "en-US"
    ];

    /// <summary>
    /// Resolves a CultureInfo for the requested BCP-47 tag, falling back
    /// through the locked Windows Jarvis locale chain.
    /// </summary>
    public CultureInfo ResolveCulture(string? localeTag)
    {
        if (!string.IsNullOrWhiteSpace(localeTag))
        {
            try
            {
                return CultureInfo.GetCultureInfo(localeTag);
            }
            catch (CultureNotFoundException)
            {
            }
        }

        foreach (string candidate in FallbackChain)
        {
            try
            {
                return CultureInfo.GetCultureInfo(candidate);
            }
            catch (CultureNotFoundException)
            {
            }
        }

        return CultureInfo.InvariantCulture;
    }

    /// <summary>
    /// Normalizes text to Unicode NFC and truncates at Extended Grapheme Cluster
    /// boundaries so Devanagari conjuncts and surrogate pairs are never split.
    /// </summary>
    public string FormatPillLabel(string rawText, int maxGraphemes = MaxPillGraphemes)
    {
        if (string.IsNullOrEmpty(rawText) || maxGraphemes <= 0)
        {
            return string.Empty;
        }

        string nfc = rawText.Normalize(NormalizationForm.FormC);
        var info = new StringInfo(nfc);
        if (info.LengthInTextElements <= maxGraphemes)
        {
            return nfc;
        }

        if (maxGraphemes == 1)
        {
            return "\u2026";
        }

        return string.Concat(info.SubstringByTextElements(0, maxGraphemes - 1), "\u2026");
    }

    /// <summary>
    /// Formats a currency amount using Indian 3-then-2 grouping for IN/Latn locales
    /// or Western 3-3-3 grouping for en-US at the HUD display boundary.
    /// </summary>
    public string FormatCurrency(decimal amount, string localeTag)
    {
        CultureInfo culture = ResolveCulture(localeTag);
        return amount.ToString("C", culture);
    }
}
```

### 3.3 `.NET 11` Windows IME Guard & `KEYEVENTF_UNICODE` Injector (`Jarvis.Adapters.Windows/Input/`)

```csharp
using System.Runtime.InteropServices;
using System.Text;

namespace Jarvis.Adapters.Windows.Input;

/// <summary>
/// Completes any active Windows IME composition on the target window handle
/// before synthetic KEYEVENTF_UNICODE keystrokes are injected.
/// </summary>
public sealed partial class ImeCompositionGuard
{
    private const int NiCompositionStr = 0x0015;
    private const int CpsComplete = 0x0001;

    /// <summary>
    /// Checks whether an IME is actively open on <paramref name="hwnd"/> and
    /// commits pending composition characters cleanly.
    /// </summary>
    public bool TryCompleteComposition(nint hwnd)
    {
        if (hwnd == 0)
        {
            return false;
        }

        nint hImc = ImmGetContext(hwnd);
        if (hImc == 0)
        {
            return false;
        }

        try
        {
            if (!ImmGetOpenStatus(hImc))
            {
                return false;
            }

            return ImmNotifyIME(hImc, NiCompositionStr, CpsComplete, 0);
        }
        finally
        {
            _ = ImmReleaseContext(hwnd, hImc);
        }
    }

    [LibraryImport("imm32.dll")]
    private static partial nint ImmGetContext(nint hWnd);

    [LibraryImport("imm32.dll")]
    [return: MarshalAs(UnmanagedType.Bool)]
    private static partial bool ImmGetOpenStatus(nint hIMC);

    [LibraryImport("imm32.dll")]
    [return: MarshalAs(UnmanagedType.Bool)]
    private static partial bool ImmNotifyIME(nint hIMC, int dwAction, int dwIndex, int dwValue);

    [LibraryImport("imm32.dll")]
    [return: MarshalAs(UnmanagedType.Bool)]
    private static partial bool ImmReleaseContext(nint hWnd, nint hIMC);
}

/// <summary>
/// Injects Unicode text into the foreground window using atomic UTF-16
/// KEYEVENTF_UNICODE SendInput batches after NFC normalization and IME guarding.
/// </summary>
public sealed partial class UnicodeTextInjector
{
    private const uint InputKeyboard = 1;
    private const uint KeyEventFKeyUp = 0x0002;
    private const uint KeyEventFUnicode = 0x0004;

    private readonly ImeCompositionGuard _imeGuard;
    private readonly Func<nint, bool> _isSensitiveWindow;

    /// <summary>
    /// Initializes a new instance of <see cref="UnicodeTextInjector"/>.
    /// </summary>
    public UnicodeTextInjector(
        ImeCompositionGuard imeGuard,
        Func<nint, bool> isSensitiveWindow)
    {
        _imeGuard = imeGuard;
        _isSensitiveWindow = isSensitiveWindow;
    }

    /// <summary>
    /// Normalizes <paramref name="text"/> to NFC and emits a single SendInput
    /// batch of KEYEVENTF_UNICODE down/up events, aborting on sensitive HWNDs.
    /// </summary>
    public InjectionResult InjectText(nint targetHwnd, string text)
    {
        if (targetHwnd == 0 || string.IsNullOrEmpty(text))
        {
            return InjectionResult.SkippedEmpty;
        }

        if (_isSensitiveWindow(targetHwnd))
        {
            return InjectionResult.BlockedSensitiveWindow;
        }

        _ = _imeGuard.TryCompleteComposition(targetHwnd);

        string nfc = text.Normalize(NormalizationForm.FormC);
        var inputs = new InputRecord[nfc.Length * 2];
        int index = 0;

        foreach (char utf16Unit in nfc)
        {
            inputs[index++] = CreateUnicodeKeyEvent(utf16Unit, isKeyUp: false);
            inputs[index++] = CreateUnicodeKeyEvent(utf16Unit, isKeyUp: true);
        }

        uint sent = SendInput((uint)inputs.Length, inputs, Marshal.SizeOf<InputRecord>());
        return sent == (uint)inputs.Length
            ? InjectionResult.Succeeded
            : InjectionResult.PartialDrop;
    }

    private static InputRecord CreateUnicodeKeyEvent(char utf16Unit, bool isKeyUp)
    {
        return new InputRecord
        {
            Type = InputKeyboard,
            Union = new InputUnion
            {
                Keyboard = new KeyboardInput
                {
                    VirtualKey = 0,
                    ScanCode = utf16Unit,
                    Flags = isKeyUp ? (KeyEventFUnicode | KeyEventFKeyUp) : KeyEventFUnicode,
                    Time = 0,
                    ExtraInfo = 0
                }
            }
        };
    }

    [LibraryImport("user32.dll", SetLastError = true)]
    private static partial uint SendInput(uint cInputs, [In] InputRecord[] pInputs, int cbSize);

    [StructLayout(LayoutKind.Sequential)]
    private struct InputRecord
    {
        public uint Type;
        public InputUnion Union;
    }

    [StructLayout(LayoutKind.Explicit)]
    private struct InputUnion
    {
        [FieldOffset(0)]
        public KeyboardInput Keyboard;
    }

    [StructLayout(LayoutKind.Sequential)]
    private struct KeyboardInput
    {
        public ushort VirtualKey;
        public ushort ScanCode;
        public uint Flags;
        public uint Time;
        public nint ExtraInfo;
    }
}

/// <summary>
/// Outcome of a Unicode text injection attempt.
/// </summary>
public enum InjectionResult
{
    Succeeded = 0,
    SkippedEmpty = 1,
    BlockedSensitiveWindow = 2,
    PartialDrop = 3
}
```

> **Clipboard Fallback Contract (`ClipboardFallbackService.cs`):** When `InjectionResult.PartialDrop` is observed on an explicit user-opted-in legacy terminal or Electron window, `ClipboardFallbackService` saves existing `CF_UNICODETEXT`, writes `NFC` text, sends `Ctrl+V`, and restores the prior clipboard payload in a `finally` block. It is unconditionally disabled (`BlockedSensitiveWindow`) when `isSensitiveWindow(hwnd)` is true or when the opt-in configuration flag is `false`.

### 3.4 `Python 3.13` Unicode Normalizer, Locale Bundle & Hinglish TTS Router (`src/python/jarvis_worker/adapters/i18n/`)

```python
"""Unicode normalization and UAX #29 grapheme utilities for jarvis_worker."""

from __future__ import annotations

import unicodedata
import regex


class UnicodeNormalizer:
    """Provides idempotent NFC/NFKC normalization and grapheme-safe slicing."""

    _GRAPHEME_PATTERN = regex.compile(r"\X", regex.UNICODE)

    @staticmethod
    def to_nfc(text: str) -> str:
        """Normalize text to Unicode NFC for IPC, storage, and display."""
        return unicodedata.normalize("NFC", text)

    @staticmethod
    def to_nfkc_match_key(text: str) -> str:
        """Normalize and casefold text to NFKC for Tier 0 command matching."""
        return unicodedata.normalize("NFKC", text).casefold().strip()

    @classmethod
    def grapheme_count(cls, text: str) -> int:
        """Count UAX #29 Extended Grapheme Clusters in NFC-normalized text."""
        nfc = cls.to_nfc(text)
        return len(cls._GRAPHEME_PATTERN.findall(nfc))

    @classmethod
    def truncate_graphemes(cls, text: str, max_graphemes: int = 32) -> str:
        """Truncate text at Extended Grapheme Cluster boundaries with ellipsis."""
        if max_graphemes <= 0 or not text:
            return ""
        nfc = cls.to_nfc(text)
        clusters = cls._GRAPHEME_PATTERN.findall(nfc)
        if len(clusters) <= max_graphemes:
            return nfc
        if max_graphemes == 1:
            return "\u2026"
        return "".join(clusters[: max_graphemes - 1]) + "\u2026"
```

```python
"""Externalized locale bundle loader with locked fallback chain."""

from __future__ import annotations

import json
from pathlib import Path
from typing import Any

from .unicode_normalizer import UnicodeNormalizer

LOCALE_FALLBACK_CHAIN: tuple[str, ...] = ("hi-Latn", "hi-IN", "en-IN", "en-US")


class LocaleBundle:
    """Loads ICU-style messages.json bundles and resolves keys via fallback."""

    def __init__(self, locales_dir: Path, default_locale: str = "en-US") -> None:
        """Initialize the bundle registry from the locales directory."""
        self._locales_dir = locales_dir
        self._default_locale = default_locale
        self._bundles: dict[str, dict[str, str]] = {}
        self._load_all()

    def _load_all(self) -> None:
        """Load and NFC-normalize all available locale message catalogs."""
        for locale_tag in LOCALE_FALLBACK_CHAIN:
            bundle_path = self._locales_dir / locale_tag / "messages.json"
            if not bundle_path.exists():
                continue
            raw_data: dict[str, Any] = json.loads(bundle_path.read_text(encoding="utf-8"))
            self._bundles[locale_tag] = {
                key: UnicodeNormalizer.to_nfc(str(val))
                for key, val in raw_data.items()
            }

    def get(self, key: str, locale_tag: str | None = None, **kwargs: Any) -> str:
        """Resolve a localized message key using the locked locale fallback chain."""
        search_order = self._build_search_order(locale_tag)
        for candidate in search_order:
            catalog = self._bundles.get(candidate)
            if catalog and key in catalog:
                template = catalog[key]
                return UnicodeNormalizer.to_nfc(template.format(**kwargs))
        return key

    def _build_search_order(self, locale_tag: str | None) -> list[str]:
        """Build an ordered deduplicated list of locales to probe."""
        order: list[str] = []
        if locale_tag:
            order.append(locale_tag)
        for fallback in LOCALE_FALLBACK_CHAIN:
            if fallback not in order:
                order.append(fallback)
        if self._default_locale not in order:
            order.append(self._default_locale)
        return order
```

```python
"""TTS routing for Piper primary synthesis and .NET SAPI5 fallback."""

from __future__ import annotations

from dataclasses import dataclass
from typing import Protocol

from .unicode_normalizer import UnicodeNormalizer


class PiperSynthesizerPort(Protocol):
    """Port for local Piper TTS audio synthesis."""

    def synthesize(self, text_nfc: str, voice_id: str) -> bool:
        """Synthesize NFC text using the specified Piper voice model."""


class SapiFallbackPort(Protocol):
    """Port for requesting .NET SAPI5 fallback synthesis over Named Pipe IPC."""

    def speak_fallback(self, text_nfc: str, preferred_locales: tuple[str, ...]) -> bool:
        """Invoke .NET SAPI5 SpeechSynthesizer using the hi-IN -> en-IN -> en-US chain."""


@dataclass(frozen=True)
class TtsRouteResult:
    """Result metadata from a TTS synthesis attempt."""

    engine_used: str
    locale_tag: str
    succeeded: bool


class HinglishTtsRouter:
    """Routes speech output to Piper TTS primary with .NET SAPI5 fallback."""

    _SAPI_FALLBACK_CHAIN: tuple[str, ...] = ("hi-IN", "en-IN", "en-US")

    def __init__(
        self,
        piper: PiperSynthesizerPort,
        sapi_fallback: SapiFallbackPort,
    ) -> None:
        """Initialize the router with Piper primary and SAPI5 fallback ports."""
        self._piper = piper
        self._sapi_fallback = sapi_fallback

    def speak(self, raw_text: str, locale_tag: str) -> TtsRouteResult:
        """Normalize text to NFC and synthesize via Piper or SAPI5 fallback."""
        text_nfc = UnicodeNormalizer.to_nfc(raw_text)
        if not text_nfc.strip():
            return TtsRouteResult(engine_used="none", locale_tag=locale_tag, succeeded=True)

        if locale_tag in ("en-US", "en-IN", "hi-Latn"):
            piper_voice = "en_IN-pratham-medium" if locale_tag in ("en-IN", "hi-Latn") else "en_US-lessac-medium"
            if self._piper.synthesize(text_nfc, piper_voice):
                return TtsRouteResult(engine_used="piper", locale_tag=locale_tag, succeeded=True)

        fallback_ok = self._sapi_fallback.speak_fallback(text_nfc, self._SAPI_FALLBACK_CHAIN)
        return TtsRouteResult(
            engine_used="sapi5" if fallback_ok else "none",
            locale_tag="en-US" if fallback_ok else locale_tag,
            succeeded=fallback_ok,
        )
```

### 3.5 Error Handling & OpenTelemetry (OTel)

- **OTel Spans & Attributes:**
  - `jarvis.i18n.normalize`: attributes `locale.tag`, `text.grapheme_count`, `normalization.form` (`NFC` | `NFKC`).
  - `jarvis.input.unicode_inject`: attributes `injection.result` (`Succeeded` | `BlockedSensitiveWindow` | `PartialDrop`), `ime.was_composing`, `clipboard_fallback.used`.
  - `jarvis.tts.route`: attributes `tts.engine` (`piper` | `sapi5` | `none`), `tts.locale`, `tts.fallback_triggered`.
- **Fail-Safe Degradation:**
  - Missing locale key -> falls back cleanly through `hi-Latn -> hi-IN -> en-IN -> en-US` without throwing.
  - Sensitive HWND detected -> `UnicodeTextInjector` & `ClipboardFallbackService` immediately return `BlockedSensitiveWindow` and log a security audit event.
  - Piper & SAPI5 both unavailable -> `HinglishTtsRouter` returns `succeeded=False` and the WPF HUD displays the `<= 32`-grapheme localized text silently.

### 3.6 Triad Test Strategy (`tests/dotnet/` & `tests/python/`)

| Test Category | CI Runner | Test Cases |
|---|---|---|
| **Positive** | `windows-latest` | 1. `NFC` idempotency (`NFC(NFC(s)) == NFC(s)`) on Devanagari + Hinglish.<br>2. `HudTextFormatter.FormatPillLabel` keeps `<= 32` graphemes.<br>3. `LocaleBundle.get` resolves `hi-Latn -> hi-IN -> en-IN -> en-US`.<br>4. `Strings.*.resx` & `messages.json` 100% key/placeholder parity & NFC compliance. |
| **Negative** | `windows-latest` | 1. `UnicodeTextInjector` returns `BlockedSensitiveWindow` on KeePass/1Password/Winlogon HWNDs.<br>2. `ClipboardFallbackService` rejects sensitive HWNDs and disabled opt-in.<br>3. Unknown `localeTag` safely falls back to `en-US` / `InvariantCulture` without exception. |
| **Edge-Case** | `windows-latest` + Self-Hosted Win11 | 1. Devanagari conjuncts (`क्ष`, `त्र`, `ज्ञ`) and astral emoji (`🚀`) never split at index `32`.<br>2. Fullwidth Latin / zero-width joiner inputs fold via `NFKC` for Tier 0 & Aho-Corasick while preserving `NFC` output.<br>3. *(Self-Hosted Win11)* Live `ImmNotifyIME(CPS_COMPLETE)` + `SendInput(KEYEVENTF_UNICODE)` + SAPI5 `hi-IN -> en-IN -> en-US` fallback. |
