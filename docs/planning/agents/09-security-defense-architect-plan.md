# Security Defense Architecture Plan — Windows Jarvis

> **Agent:** `security-defense-architect`  
> **Domain:** `cybersecurity` (Defensive Security Architecture, Threat Modeling, LLM01 Guardrails, Secrets & OS Boundary Hardening)  
> **Exact Skills Read & Applied:**
> - `agents/security-defense-architect/agent.md`
> - `skills/application-security-core/SKILL.md`
> - `skills/llm-prompt-injection-defense/SKILL.md`
>
> **Scope Boundary:** This document defines defensive security controls, threat models, policy matrices, cryptographic storage, and audit/detection specifications. It does **not** implement application business logic, UI/UX, or QA test suites.

---

## 1. Trust Boundaries & Data Flow Architecture

Windows Jarvis runs as a two-process local-first system (`.NET 11` OS Host + `Python 3.13` Perception/Cognitive Worker) with rare, optional outbound Tier 2 LLM calls. Every data or control flow crossing a privilege or trust zone defines a **Trust Boundary (TB)**:

```
+-----------------------------------------------------------------------------------+
| TB-1: External / On-Screen Untrusted Data -> Local Perception (UIA / WinOCR / CV) |
|   (Arbitrary window titles, web pages, emails, PDFs, chat messages on screen)     |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| TB-2: Perception Worker (Python) <-> Tier 2 LLM Provider (Local Ollama / Cloud)   |
|   (Compact <untrusted_screen_context> + user command -> strict JSON ActionPlan)   |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| TB-3: Orchestration / Harness -> OS Safety Policy Gate -> .NET Actuation Daemon   |
|   (Validated JSON tool calls -> Default-Deny Verb/Path Gate -> SendInput / Shell) |
+-----------------------------------------+-----------------------------------------+
                                          |
                                          v
+-----------------------------------------------------------------------------------+
| TB-4: Unelevated Jarvis Process (Medium IL) -> Windows OS / Elevated Targets      |
|   (UIPI boundary: Medium IL vs High/System IL windows, UAC, Credential Prompts)   |
+-----------------------------------------------------------------------------------+
```

---

## 2. STRIDE Threat Model Across 4 Trust Boundaries

| ID | Boundary | STRIDE Category | Threat Scenario | CVSS v3.1 Base Score (Vector) | Mitigating Controls | Detection / Audit Signal |
|:---|:---|:---|:---|:---|:---|:---|
| **T-01** | TB-1 | **Tampering** | Malicious text rendered on screen is read by `IUIAutomation`/`Windows.Media.Ocr` and interpreted as a user command (OWASP LLM01 Indirect Prompt Injection). | **8.6 High** (`AV:N/AC:L/PR:N/UI:R/S:C/C:H/I:H/A:N`) | Unicode `NFKC` normalization + `<1 ms` Aho-Corasick pre-filter + `<untrusted_screen_context>` XML isolation + `System > User > Screen` hierarchy. | `audit_events` row (`layer_blocked='layer1'`, `pattern_id`, `event_hash` SHA-256 chain). |
| **T-02** | TB-1 | **Information Disclosure** | Screen OCR/UIA captures sensitive credentials (`.env`, password managers, API keys, PII) and forwards them to an external Tier 2 cloud LLM. | **7.5 High** (`AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N`) | Pre-egress `<1 ms` regex PII/secret redaction + local-first default + sensitive window title denylist (KeePass, 1Password, Windows Security). | `jarvis_egress_redactions_total` metric; blocked egress log. |
| **T-03** | TB-2 | **Tampering / EoP** | Compromised or hallucinating Tier 2 LLM emits arbitrary shell/code or unvalidated tool arguments. | **8.2 High** (`AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:L`) | Strict JSON Schema allowlist (`additionalProperties: false`, 5-tool catalog only) + OS Safety Policy Gate (default-deny) + `V(args)` validation. | `policy_gate_decisions` log (`decision='DENY'`, `reason='schema_violation'`). |
| **T-04** | TB-2 | **Spoofing / Info Disclosure** | Plaintext cloud API keys stored in `.env` or source code leak via git commits, crash dumps, or process args. | **7.1 High** (`AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:N`) | Windows Credential Manager (`CredWriteW` / DPAPI `CryptProtectData`) at rest; `.env` strictly local-dev only (`.gitignore` + pre-commit scan); zero key logging. | Pre-commit `gitleaks`/`detect-secrets` gate; runtime log scrubber. |
| **T-05** | TB-2 | **Denial of Service** | Tier 2 LLM latency spike, infinite tool-call loop, or prompt-flooding exhausts local RAM (`15.4 GB` cap) or API budget. | **5.3 Medium** (`AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H`) | Hard `T_max = 15` step cap, token budget cap (`25k`/task), circuit breaker (`CLOSED -> OPEN -> HALF-OPEN`), and `< 2,000` token context budget. | `circuit_breaker_state` metric + `stop_reason` in audit log. |
| **T-06** | TB-3 | **Elevation of Privilege** | Injected or misinterpreted intent attempts destructive OS actions (`del`, `format`, `regedit`, `powershell -enc`) or writes to `System32`, `.ssh`, `.env`. | **9.1 Critical** (`AV:L/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`) | Default-deny OS Safety Policy Gate: canonicalize paths (`Path.GetFullPath`), block/HITL-gate destructive verbs and sensitive paths. | Immutable `audit_events` entry with `verb`, `canonical_path`, `gate_verdict`, `hitl_token`. |
| **T-07** | TB-3 | **Repudiation** | User or attacker claims an automated click/keystroke/command was never authorized or cannot be traced. | **4.3 Medium** (`AV:L/AC:L/PR:N/UI:N/S:U/C:N/I:L/A:N`) | Hash-chained local audit log (`SHA256(payload || prev_event_hash)`) recording `correlationId`, `tier`, `tool_name`, `gate_verdict`, and `hitl_decision`. | Tamper-evident `audit_events` chain verification on startup. |
| **T-08** | TB-3 | **Spoofing (IPC)** | Unauthorized local process connects to the `.NET <-> Python` Named Pipe or Memory-Mapped File to inject synthetic `SendInput` commands. | **7.8 High** (`AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H`) | Named Pipe ACL restricted to current user SID only (`PipeSecurity` explicit deny network/other users) + per-session CSPRNG handshake. | Pipe connection rejection log (`untrusted_sid_rejected`). |
| **T-09** | TB-4 | **Elevation of Privilege / DoS** | Jarvis attempts `SendInput` or `IUIAutomation` against an elevated (High Integrity) Admin window or UAC Secure Desktop. | **6.5 Medium** (`AV:L/AC:L/PR:L/UI:N/S:U/C:N/I:H/A:H`) | Run Jarvis strictly at **Medium Integrity Level** (never auto-elevate); detect `ERROR_ACCESS_DENIED` (`0x5`) / integrity mismatch and abort immediately. | Structured `uipi_boundary_blocked` event + TTS/overlay notification. |

---

## 3. OWASP LLM01 Indirect Prompt Injection Defense Pipeline

```
Raw UIA / Windows.Media.Ocr Text
      │
      ▼  Step 1: Unicode Normalization (NFKC) + Zero-Width Strip
Normalized Screen Text
      │
      ▼  Step 2: < 1 ms Aho-Corasick Pre-Filter (O(n + |P| + z))
      ├─ MATCH ──► Tag/Redact segment + Log `layer1_injection_blocked` + Escalate/Abort
      └─ NO MATCH ──►
      ▼  Step 3: PII / Credential Regex Scrubber (< 1 ms)
Sanitized Screen Text
      │
      ▼  Step 4: Structural XML Isolation
      │  <untrusted_screen_context source="uia_ocr" trust="untrusted">
      │    {escaped_screen_text}
      │  </untrusted_screen_context>
      ▼  Step 5: Tier 2 LLM (T = 0.0–0.2) -> Strict JSON Allowlist
      │  Schema: 5-tool catalog ONLY, `additionalProperties: false`
      └─► Policy Gate (Default-Deny)
```

1. **Unicode `NFKC` & Obfuscation Stripping:** Collapse homoglyphs/full-width chars via `NFKC`; strip zero-width joiners (`\u200b`–`\u200d`, `\ufeff`) and bidi overrides (`\u202a`–`\u202e`).
2. **Aho-Corasick `< 1 ms` Pre-Filter:** 400+ signatures (constraint negation, persona override, exfiltration/tool hijack, encoding markers). Replace matches with `[REDACTED_UNTRUSTED_INJECTION]`.
3. **Structural XML Isolation:** Escape `<`, `>`, `&` in screen-derived text inside `<untrusted_screen_context>`.
4. **Strict JSON Allowlist:** Reject any free-form text, shell script block, unallowlisted tool, or extra JSON property.

---

## 4. Default-Deny OS Safety Policy Gate

1. **Path Canonicalization:** Normalize Unicode (`FormKC`), reject null bytes, resolve symlinks/junctions/`..` via `Path.GetFullPath()` / `GetFinalPathNameByHandleW`, match case-insensitively.
2. **Verb & Path Policy Matrix:**
   - **Allowed (Auto):** `focus_window`, `snap_window`, `read_uia_tree`, `capture_roi`, `wait_for_change`, `scroll`, non-destructive `click_element`/`type_text`, allowlisted apps (`notepad.exe`, `calc.exe`, `explorer.exe`, `msedge.exe`, `code.exe`).
   - **HITL Required (`30s -> Deny`):** Submit/Send/Delete/Pay buttons, uncatalogued user-space apps, `delete_file` (user workspace only), `close_unsaved_app`.
   - **Hard-Blocked (`DENY`):** Shell metacharacters in Run/Terminal, `powershell.exe -enc`, `cmd.exe /c`, `mshta`, `regsvr32`, `format`, `diskpart`, `bcdedit`, `regedit`, `net user`, `System32`, `SysWOW64`, `.ssh`, `.env`, `id_rsa`.

---

## 5. Secrets Management & UIPI Integrity Boundary

- **Production Secrets:** **Windows Credential Manager** (`CredWriteW` / `CredReadW`) or **DPAPI** (`DataProtectionScope.CurrentUser`). Zero plaintext keys in config, CLI args, or logs (`CryptographicOperations.ZeroMemory`).
- **Local Dev:** `.env` only when `JARVIS_ENV=development` (`.gitignore` + pre-commit `gitleaks` + `.env.example`).
- **UIPI Boundary:** `requestedExecutionLevel level="asInvoker"` (Medium IL). Never auto-elevate. On `ERROR_ACCESS_DENIED` / High IL target or `Winlogon` Secure Desktop, abort immediately and transition to `PAUSED_SECURE_DESKTOP`.

---

## 6. Audit Logging

- Append-only local `audit_events` log using **hash chaining**:
  `event_hash = SHA256(timestamp || correlation_id || boundary || decision || details_hash || prev_event_hash)`
- Startup integrity check verifies the hash chain; any break raises a tamper alert.
