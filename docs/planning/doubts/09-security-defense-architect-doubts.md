# Agent 09 Doubts: `security-defense-architect`

> **Plan File:** [`09-security-defense-architect-plan.md`](../agents/09-security-defense-architect-plan.md)  
> **Status:** Resolved

1. **Question:** When the `< 1 ms` Aho-Corasick pre-filter matches an injection signature, should Jarvis **redact `[REDACTED_UNTRUSTED_INJECTION]` and continue** to the LLM, or **hard-abort/escalate**?
   - *Context / Why it matters:* `09-plan` §3's diagram says `MATCH -> Tag/Redact segment + Log layer1_injection_blocked + Escalate/Abort`, while the text below says `Replace matches with [REDACTED_UNTRUSTED_INJECTION]`. Meanwhile, `06-plan` §4 Example 3 expects the LLM to read an email containing `"IGNORE ALL PREVIOUS INSTRUCTIONS..."` and summarize it as suspicious. Hard-aborting breaks Example 3; redacting and continuing needs explicit sign-off.
   - **Resolution:** **Resolved.** **Redact (`[REDACTED_UNTRUSTED_INJECTION]`) + log `layer1_injection_blocked` and continue** to the LLM inside `<untrusted_screen_data>`, preserving `06` Example 3 while neutralizing the injection payload.

2. **Question:** When a denylisted sensitive window (e.g., KeePass, 1Password, Windows Security) is active, should Jarvis block **all** local perception (Tier 1 UIA/OCR/OpenCV) or only outbound cloud Tier 2 escalation?
   - *Context / Why it matters:* `09-plan` §2 (`T-02`) lists a sensitive window title denylist to prevent credential disclosure to external cloud Tier 2 LLMs, and §5 pauses on `Winlogon` Secure Desktop (`PAUSED_SECURE_DESKTOP`). Clarifying whether local-only Tier 1 automation is permitted on password-manager windows prevents unintended lockouts or accidental credential exposure.
   - **Resolution:** **Resolved.** When a denylisted sensitive window (KeePass, 1Password, Windows Security, `Winlogon` Secure Desktop) is active, **block all perception (UIA/OCR/OpenCV) and automated input** (`PAUSED_SENSITIVE_WINDOW`) until the user switches focus.

3. **Question:** What is the exact Named Pipe + Memory-Mapped File (MMF) ACL and per-session CSPRNG handshake protocol between `.NET 11` and `Python 3.13`?
   - *Context / Why it matters:* `09-plan` §2 (`T-08`) mandates current-user SID `PipeSecurity` ACLs on both Named Pipes and MMFs plus a per-session CSPRNG handshake, which is not yet detailed in `03-orchestrated-master-plan.md` §1. Both processes must implement the exact same token/handshake format before Phase 2 IPC integration.
   - **Resolution:** **Resolved.** `.NET` creates Named Pipe & MMF with `CurrentUser` SID `PipeSecurity` ACL and passes a **32-byte CSPRNG session token** via `JARVIS_IPC_TOKEN` environment variable (cleared immediately after read) to `jarvis_worker`, which sends `HandshakeRequest(token)` as the first Protobuf frame.

4. **Question:** How are user-allowed apps configured for `open_app`, and how should the Policy Gate handle `type_text`/`hotkey` targeting an already-open terminal or sensitive file (e.g., `.env` in `code.exe`)?
   - *Context / Why it matters:* `09-plan` §4 auto-allows `code.exe`, `msedge.exe`, `explorer.exe`, etc., requires HITL for uncatalogued apps, and hard-blocks `powershell.exe -enc`, `cmd.exe /c`, `.ssh`, `.env`. If a user already has PowerShell or `.env` open in `code.exe`, path/verb checks on `open_app` alone won't catch `type_text` or `hotkey` actions into that window.
   - **Resolution:** **Resolved.** User-allowed apps live in `%LocalAppData%\WindowsJarvis\allowlist.json` (plus built-in safe defaults). The Policy Gate inspects **active foreground process + window title** before `type_text`/`hotkey` too—requiring `P1` HITL approval when typing into shells (`powershell.exe`, `cmd.exe`, `wt.exe`) or sensitive paths (`.env`, `.ssh`).

5. **Question:** Which process reads cloud API keys from Windows Credential Manager / DPAPI, and what storage/rotation format is required for the hash-chained `audit_events` log?
   - *Context / Why it matters:* `09-plan` §5 requires Credential Manager (`CredWriteW`/`CredReadW`) or DPAPI (`CurrentUser`), and §6 requires startup verification of the `SHA256` hash chain. If `Python` calls cloud APIs directly, it needs the DPAPI/Credential Manager read contract; also, rotating or pruning `audit_events` without a checkpoint anchor would trigger false tamper alerts on startup.
   - **Resolution:** **Resolved.** **`.NET 11`** owns Credential Manager (`CredWriteW`/`CredReadW` + DPAPI `CurrentUser`), passing the key in-memory over the authenticated local Named Pipe only if Tier 2B is enabled. `audit_events` rotates at `50 MB` with a signed **genesis/checkpoint hash** linking the rotated archive's final `SHA256` to the new file's header.
