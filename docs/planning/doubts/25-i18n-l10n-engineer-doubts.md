# Agent 25 Doubts: `i18n-l10n-engineer`

> **Plan File:** [`25-i18n-l10n-engineer-plan.md`](../agents/25-i18n-l10n-engineer-plan.md)  
> **Status:** Resolved

1. **Question:** Where should `.resx` resource bundles and Python `messages.json` bundles actually live (`src/Jarvis.Hud/Resources/` and `src/jarvis_core/locales/` vs. `Jarvis.Host.Windows` and `jarvis_worker`)?
   - *Context / Why it matters:* Agent 25's paths (`Jarvis.Hud`, `jarvis_core`) conflict with Agent 21 (`src/dotnet/Jarvis.*`, `src/python/jarvis_worker/`) and Agent 23 (`Jarvis.Host.Windows`, `jarvis_worker`). If placed in the wrong project, `NetArchTest`, `import-linter`, and resource loading will break.
   - **Resolution:** **Resolved.** Place `.resx` bundles in **`src/dotnet/Jarvis.Host.Windows/Resources/`** and Python `messages.json` bundles in **`src/python/jarvis_worker/locales/`**.

2. **Question:** Which TTS engine is primary for Hinglish (`hi-Latn`) — Windows SAPI5 `SpeechSynthesizer` (which supports `<speak xml:lang="hi-IN">` / `<lang xml:lang="en-IN">` SSML) or local Piper TTS (mentioned in `03-orchestrated-master-plan.md` §3)?
   - *Context / Why it matters:* Piper TTS does not support mixed-language SSML `<lang>` tags. Additionally, on Windows 11 machines without the optional `hi-IN` Windows Speech voice pack installed, `SpeechSynthesizer.AllVoices` will not find a `hi-IN` voice — what should the exact fallback behavior be (`en-IN` voice vs. phonetic transliteration vs. Piper)?
   - **Resolution:** **Resolved.** **Piper TTS** is primary for English/Hinglish (`hi-Latn`); SAPI5 `SpeechSynthesizer` is fallback (`hi-IN` → `en-IN` → `en-US` when `hi-IN`/`en-IN` SAPI5 voice packs are absent, as verified on this Windows 11 host).

3. **Question:** Should `hi-Latn` Hinglish voice/text commands (e.g., `"Notepad kholo"`) be supported in Phase 1 Tier 0 deterministic grammar, and what minimum Levenshtein similarity threshold (`1 - d[m,n]/max(m,n)`) is safe?
   - *Context / Why it matters:* Agent 4 (`multi-model-router-architect`) requires Tier 0 (`< 5 ms`) to accept only at `g(q) >= 0.95`. Using fuzzy Levenshtein matching in Tier 0 without a strict threshold could misroute short commands into unintended OS actions.
   - **Resolution:** **Resolved.** **Phase 1 stays English-only** (`en-US`/`en-IN`); add `hi-Latn` Hinglish Tier 0 patterns in **Phase 3/5** (`g(q) >= 0.95`, fuzzy Levenshtein `>= 0.88` with `>= 5` char command length).

4. **Question:** Is the `32`-grapheme-cluster CI limit on HUD pill labels aligned with Agent 14 (`ui-ux-designer`)'s HUD pill width and Devanagari font metrics?
   - *Context / Why it matters:* Devanagari conjuncts and wide glyphs can visually overflow a fixed-width HUD pill even at `< 32` grapheme clusters (`StringInfo` / `\X`), whereas Latin `hi-Latn` or `en-US` fits easily. Agent 14 and Agent 25 need a shared pill sizing / truncation contract.
   - **Resolution:** **Resolved.** Lock a **`32`-grapheme-cluster** limit with `TextTrimming="CharacterEllipsis"` and `MaxWidth="320"` DIP on the WPF HUD pill so Devanagari conjuncts never overflow.

5. **Question:** Under what conditions is the `CF_UNICODETEXT` clipboard save -> `Ctrl+V` -> restore fallback allowed when `KEYEVENTF_UNICODE` drops characters in legacy terminals/Electron?
   - *Context / Why it matters:* Writing to the Windows clipboard (even briefly before restoring) can expose text to Windows Clipboard History (`Win+V`) or third-party clipboard managers, and `Ctrl+V` fails in terminals that require `Ctrl+Shift+V` or right-click paste. Security/privacy rules (Agent 9) may require disabling clipboard fallback for sensitive/password contexts or making it configurable.
   - **Resolution:** **Resolved.** Disable `CF_UNICODETEXT` clipboard fallback **by default on sensitive/password contexts** (Agent 09 denylist) and make it an explicit opt-in setting for legacy terminal/Electron `KEYEVENTF_UNICODE` drops.
