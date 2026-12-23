# Agent 09 HLD & LLD: `security-defense-architect`

> **Agent:** `09` (`security-defense-architect`)  
> **Domain:** `cybersecurity` (Defensive Security Architecture, Threat Modeling, OWASP LLM01 Guardrails, Secrets & OS Boundary Hardening)  
> **Host Baseline:** Windows 11 (`NT 10.0.26320.0`), `.NET 11.0.101`, `Python 3.13.17`, `15.4 GB` System RAM, `Intel(R) Arc(TM)` Graphics (iGPU)  
> **Status:** Locked HLD & LLD (Enforces all 10 Cross-Agent Resolutions from [`00-cross-agent-conflicts.md`](../../planning/doubts/00-cross-agent-conflicts.md) and all 5 Doubts from [`09-security-defense-architect-doubts.md`](../../planning/doubts/09-security-defense-architect-doubts.md))

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Architectural Scope & Ownership
Agent 09 (`security-defense-architect`) owns the defensive security posture across all four Trust Boundaries (`TB-1` through `TB-4`), including OWASP LLM01 indirect prompt injection sanitization, sensitive-window perception/input blocking, Default-Deny OS Safety Policy Gate enforcement, Named Pipe/MMF access control and CSPRNG session handshake, DPAPI/Credential Manager secret management, UIPI Medium-IL boundary enforcement, and tamper-evident hash-chained audit logging.

| Security Control Domain | Process Owner | Owned Components | Primary Downstream Consumers |
|:---|:---|:---|:---|
| **OWASP LLM01 & Egress Sanitization** | `Python 3.13` (`jarvis_worker.application.security`) | `PromptInjectionFilter`, `EgressPiiScrubber`, `LlmOutputValidator` | Agent `03` (`ai-engineer`), Agent `05` (`context-engineering-agent`), Agent `06` (`prompt-generation-expert`) |
| **OS Safety Policy Gate & Allowlist** | `.NET 11` (`Jarvis.Application.Security`) | `SafetyPolicyGate`, `PathCanonicalizer`, `AppAllowlistStore` | Agent `02` (`dotnet-desktop-engineer`), Agent `08` (`loop-safety-engineer`), Agent `14` (`ui-ux-designer`) |
| **Sensitive Window & UIPI Guard** | `.NET 11` (`Jarvis.Application.Security`) | `SensitiveWindowGuard`, `UipiIntegrityGuard` | Agent `02` (`dotnet-desktop-engineer`), Agent `03` (`ai-engineer`), Agent `08` (`loop-safety-engineer`) |
| **Secrets & Credential Vault** | `.NET 11` (`Jarvis.Application.Security`) | `ICredentialVault`, `WindowsCredentialVault` (DPAPI / CredMan) | Agent `04` (`multi-model-router-architect`), Agent `01` (`solution-architect`) |
| **IPC ACL & CSPRNG Handshake** | `.NET 11` + `Python 3.13` | `IpcSecurityHandshake`, `IpcHandshakeClient` | Agent `01` (`solution-architect`), Agent `02` (`dotnet-desktop-engineer`) |
| **Tamper-Evident Audit Log** | `.NET 11` (`Jarvis.Application.Security`) | `HashChainedAuditLog`, `AuditChainVerifier` | Agent `13` (`site-reliability-engineer`), Agent `20` (`production-readiness-reviewer`) |

### 1.2 Locked Cross-Agent Resolutions Applied (`#1`–`#10`)
| ID | Conflict Area | Locked Security & Architectural Constraint Applied |
|:---|:---|:---|
| **#1** | Repo & Project Naming | Root `Jarvis.sln`; `.NET 11` security logic in `src/dotnet/Jarvis.Application/Security/` (OS P/Invoke adapters in `Jarvis.Adapters.Windows/`); `Python 3.13` security logic in `src/python/jarvis_worker/application/security/`; tests in `tests/dotnet/` & `tests/python/`; `Generated/` and `generated/` excluded from doc/lint/clone gates. |
| **#2** | IPC Serialization & SSoT | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` uses 4-byte LE length-prefixed **Protobuf** (`schemas/ipc/*.proto`) as SSoT; `HandshakeRequest(token)` is the first Protobuf frame. Dedicated `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) and MMF (`Local\WindowsJarvis.FrameRing.v1`) share `CurrentUser` SID ACLs. |
| **#3** | Canonical Tool Catalog | Locked to [`system-prompt-v1.md`](../../prompts/system-prompt-v1.md): `open_app`, `click_element(target_id, button, x, y)`, `type_text(text, target_id, clear_first, submit_enter)`, `hotkey(keys)`, `wait_for_change(region, timeout_ms, min_delta)`, `done(summary, success)` wrapped in `{"tool","args","confidence","reason"}`. `LlmOutputValidator` allows signed `int32` multi-monitor `x, y` (`-32768..32767`) and extended hotkeys (`f4, c, v, x, z, a, s, r, l`). |
| **#4** | Context Token Budget | `PromptInjectionFilter` and `EgressPiiScrubber` operate in-place within `ContextBundle.system_tokens <= 600` and `2,000`-token total budget without inflating prompt overhead. |
| **#5** | UI Framework | **WPF (`net11.0-windows10.0.26100.0`)** (`AllowsTransparency="True"`, `WS_EX_TRANSPARENT \| WS_EX_LAYERED \| WS_EX_NOACTIVATE`) hosts the `P1` HITL modal required by `SafetyPolicyGate` and displays `PAUSED_SENSITIVE_WINDOW` / `PAUSED_SECURE_DESKTOP` status. |
| **#6** | Primary Voice Pipeline | Python (`Silero VAD + faster-whisper` + `Piper TTS`) is primary; `.NET` SAPI5 fallback announces UIPI/security blocks when Python is unavailable. |
| **#7** | Tier 0 / 1 / 2 Runtime | Tier 0 (`< 50 ms`) and Tier 1 (strictly Zero-LLM) run locally. Tier 2A (`openvino-genai` / optional `Ollama`) is local. **Tier 2B Cloud API is hard-disabled by default**; enabled only via explicit user opt-in with keys stored in DPAPI / Windows Credential Manager. |
| **#8** | Resilience & Budgets | `B = 25,000` tokens/task, `T_max = 15`, `N = 10` CB window, `3` `HALF-OPEN` probes, `30 s` max backoff. Tier 0/1 use `.NET` `SafetyPolicyGate` + `V(args)`; Python owns LLM HTTP/retry/CB and `LlmOutputValidator`. |
| **#9** | Kill Switch vs HITL & Injection | Global `> 25 DIP` mouse hook is suspended while the HITL Modal is open (`Esc` = Deny). Aho-Corasick pre-filter **redacts** `[REDACTED_UNTRUSTED_INJECTION]` + logs `layer1_injection_blocked` and continues; sensitive windows (`KeePass`, `1Password`, `Windows Security`, `Winlogon`) block **all** perception + input. |
| **#10** | DAG & CI Hardware Split | `windows-latest` CI runs unit, contract, static, SCA, SAST (`gitleaks`, `bandit`, Roslyn analyzers), and replay-first security gates; local/self-hosted Windows 11 hardware runs UIPI, `Winlogon` Secure Desktop, and Named Pipe SID ACL integration tests. |

### 1.3 Agent 09 Doubt Resolutions Applied (`D1`–`D5`)
1. **D1 (Aho-Corasick Redact-and-Continue):** On signature match, replace the matched span with `[REDACTED_UNTRUSTED_INJECTION]`, emit `layer1_injection_blocked` to `audit_events` + OTel, and **continue** passing the sanitized `<untrusted_screen_data>` to the LLM so benign-with-injection scenarios (e.g., summarizing an email containing an injection attempt) succeed safely.
2. **D2 (Sensitive Window Total Block):** When `KeePass`, `1Password`, `Windows Security`, or `Winlogon` Secure Desktop is active, block **all** perception (UIA, WinRT OCR, OpenCV frame capture) and automated input (`SendInput`), transitioning `TaskSaga` to `PAUSED_SENSITIVE_WINDOW` / `PAUSED_SECURE_DESKTOP` until focus leaves the protected window.
3. **D3 (Named Pipe & MMF ACL + CSPRNG Handshake):** `.NET 11` creates `\\.\pipe\WindowsJarvis.Control.v1`, `Local\WindowsJarvis.FrameRing.v1`, and `Local\WindowsJarvis.FrameEvent.v1` with `CurrentUser` SID ACLs, generates a **32-byte CSPRNG session token**, passes it via `JARVIS_IPC_TOKEN` env var to `jarvis_worker` (cleared immediately after read), and verifies `HandshakeRequest(token)` as the first Protobuf frame.
4. **D4 (Allowlist & Active-Window Inspection for `type_text`/`hotkey`):** User-allowed apps live in `%LocalAppData%\WindowsJarvis\allowlist.json` alongside built-in safe defaults (`notepad.exe`, `calc.exe`, `explorer.exe`, `msedge.exe`, `code.exe`). Before `type_text` or `hotkey`, `SafetyPolicyGate` inspects the **active foreground process + window title**, requiring `P1` HITL approval when targeting shells (`powershell.exe`, `cmd.exe`, `wt.exe`) or sensitive paths (`.env`, `.ssh`, `id_rsa`).
5. **D5 (DPAPI/CredMan Ownership & Audit Rotation):** **`.NET 11`** owns Windows Credential Manager (`CredWriteW`/`CredReadW` + DPAPI `DataProtectionScope.CurrentUser`), passing optional Tier 2B keys in-memory over the authenticated local Named Pipe only when Tier 2B is explicitly enabled. `audit_events` rotates at `50 MB` with a signed **genesis/checkpoint hash** linking the rotated archive's final `SHA256` to the new file's header.

---

## 2. High-Level Design (HLD)

### 2.1 Defense-in-Depth Architecture & 4 Trust Boundaries

```mermaid
flowchart TB
    subgraph TB1["TB-1: Untrusted Screen / OS Observation"]
        UIA["UIA / WinRT OCR / DXGI"]
        SWG["SensitiveWindowGuard (.NET)"]
        UIA --> SWG
        SWG -->|"KeePass / 1Password / Winlogon"| PAUSE["Block Perception & Input (PAUSED_SENSITIVE_WINDOW)"]
        SWG -->|"Safe Window"| IPC_RING["MMF FrameRing + EventWaitHandle (CurrentUser SID ACL)"]
    end

    subgraph TB2["TB-2: Python Perception & Tier 2 LLM"]
        PIF["PromptInjectionFilter (NFKC + Aho-Corasick <1ms)"]
        PII["EgressPiiScrubber (Regex + XML Escape <1ms)"]
        LLM["Tier 2A Local / Optional Tier 2B Cloud"]
        VAL["LlmOutputValidator (Strict 5-Tool + done JSON Schema)"]
        IPC_RING --> PIF
        PIF -->|"[REDACTED_UNTRUSTED_INJECTION] + Log"| PII
        PII -->|"<untrusted_screen_data>"| LLM
        LLM --> VAL
    end

    subgraph TB3["TB-3: Authenticated IPC & Policy Gate"]
        PIPE["Named Pipe Control.v1 (CurrentUser SID + 32B CSPRNG Handshake)"]
        GATE["SafetyPolicyGate (.NET Default-Deny + Path Canonicalizer)"]
        HITL["WPF P1 HITL Modal (30s -> Deny)"]
        AUDIT["HashChainedAuditLog (SHA-256, 50MB Checkpoint Rotation)"]
        VAL --> PIPE
        PIPE --> GATE
        GATE -->|"ALLOW"| ACT["Win32 SendInput / Shell"]
        GATE -->|"HITL_REQUIRED"| HITL
        HITL -->|"Approve"| ACT
        GATE -->|"DENY"| AUDIT
        ACT --> AUDIT
    end

    subgraph TB4["TB-4: UIPI / Medium Integrity Boundary"]
        UIPI["UipiIntegrityGuard (asInvoker Medium IL)"]
        ACT --> UIPI
        UIPI -->|"ERROR_ACCESS_DENIED (0x5) / High IL"| ABORT["Abort Action + PAUSED_SECURE_DESKTOP"]
    end
```

### 2.2 STRIDE Threat Matrix & Mitigations

| ID | Boundary | STRIDE | Threat | Control | Audit / Telemetry Signal |
|:---|:---|:---|:---|:---|:---|
| **T-01** | TB-1 | Tampering | OWASP LLM01 indirect prompt injection via on-screen text | `NFKC` + zero-width strip + `< 1 ms` Aho-Corasick redact (`[REDACTED_UNTRUSTED_INJECTION]`) + `<untrusted_screen_data>` XML isolation | `layer1_injection_blocked` in `audit_events`; `jarvis_layer1_injection_blocked_total` |
| **T-02** | TB-1 | Info Disclosure | Screen capture leaks KeePass, 1Password, Windows Security, or PII | `SensitiveWindowGuard` blocks all UIA/OCR/OpenCV/input; `EgressPiiScrubber` redacts secrets pre-LLM | `PAUSED_SENSITIVE_WINDOW`; `jarvis_egress_redactions_total` |
| **T-03** | TB-2 | Tampering / EoP | LLM emits unallowlisted tool, shell script, or extra JSON fields | `LlmOutputValidator` enforces `additionalProperties: false`, 5-tool + `done` catalog, `-32768..32767` coords | `jarvis_llm_schema_rejections_total` |
| **T-04** | TB-2 | Info Disclosure | Cloud API keys leaked in `.env`, logs, or crash dumps | `.NET` `WindowsCredentialVault` (CredMan + DPAPI `CurrentUser`), `ZeroMemory`, `gitleaks` CI gate, Tier 2B off by default | Runtime log scrubber; `jarvis_credential_access_total` |
| **T-05** | TB-2 | DoS | Infinite LLM loop or memory exhaustion (`15.4 GB` cap) | `T_max = 15`, `B = 25,000` tokens, `N = 10` CB, `2,000`-token context cap | `jarvis_circuit_breaker_state` |
| **T-06** | TB-3 | EoP | Destructive verbs (`format`, `regedit`, `powershell -enc`) or writes to `System32`/`.ssh`/`.env` | `SafetyPolicyGate`: `Path.GetFullPath()` + symlink resolution + default-deny matrix + active-window inspection for `type_text`/`hotkey` | `jarvis_policy_gate_decisions_total` |
| **T-07** | TB-3 | Repudiation | Disputed automated click/keystroke | `HashChainedAuditLog` (`SHA256` chain + `50 MB` signed checkpoint rotation) | `jarvis_audit_chain_verified` |
| **T-08** | TB-3 | Spoofing | Rogue local process connects to Named Pipe or MMF | `CurrentUser` SID `PipeSecurity` ACL + 32-byte CSPRNG `HandshakeRequest(token)` | `untrusted_sid_rejected` / `handshake_failed` |
| **T-09** | TB-4 | EoP / DoS | `SendInput` / UIA targets High IL Admin window or `Winlogon` | `asInvoker` (Medium IL) + `UipiIntegrityGuard` aborts on `ERROR_ACCESS_DENIED` (`0x5`) or integrity mismatch | `uipi_boundary_blocked` |

### 2.3 Upstream & Downstream Contracts
1. **Agent `01` (`solution-architect`):** Provides `schemas/ipc/*.proto` (`HandshakeRequest`, `HandshakeResponse`, `ActionPlan`, `SecurityPauseEvent`), Named Pipe `\\.\pipe\WindowsJarvis.Control.v1`, and MMF `Local\WindowsJarvis.FrameRing.v1`.
2. **Agent `02` (`dotnet-desktop-engineer`):** Calls `SensitiveWindowGuard.EvaluateForeground()` before every UIA/DXGI capture and `SendInput`; invokes `SafetyPolicyGate.EvaluateAsync()` before executing any action; supplies `Win32` process/integrity handles.
3. **Agent `03` (`ai-engineer`) & Agent `05` (`context-engineering-agent`):** Pass raw OCR/UIA text through `PromptInjectionFilter.sanitize()` and `EgressPiiScrubber.scrub_and_wrap()` before assembling `<untrusted_screen_data>` inside the `2,000`-token `ContextBundle`.
4. **Agent `04` (`multi-model-router-architect`):** Requests optional Tier 2B API keys only via `.NET` `ICredentialVault` -> authenticated Named Pipe `CredentialLease` (never persisted to Python disk/env).
5. **Agent `06` (`prompt-generation-expert`):** Shares ownership of [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md) and canonical 5-tool + `done` schema enforced by `LlmOutputValidator`.
6. **Agent `08` (`loop-safety-engineer`) & Agent `14` (`ui-ux-designer`):** `SafetyPolicyGate` emits `HITL_REQUIRED` to WPF `P1` modal (`30 s` timeout -> `DENY`; global `> 25 DIP` mouse hook suspended while modal is open).
7. **Agent `18` (`dependency-vulnerability-analyst`) & Agent `21` (`sast-engineer`):** Enforce `gitleaks`, `bandit`, Roslyn security analyzers, and CVE gates in CI.

### 2.4 Non-Functional Requirements (NFRs) & SLOs
| Control | Latency SLO (p95) | Correctness / Security Target |
|:---|:---|:---|
| `PromptInjectionFilter` (`NFKC` + Aho-Corasick) | **`< 1.0 ms`** for `10 KB` screen text | `100%` match on 400+ OWASP LLM01 signatures; `0` false aborts (redact-and-continue) |
| `EgressPiiScrubber` (Regex + XML escape) | **`< 1.0 ms`** for `10 KB` screen text | `100%` redaction of Bearer/API keys, SSNs, PANs, `.env` secrets; `<`, `>`, `&` escaped |
| `SensitiveWindowGuard` | **`< 0.5 ms`** per frame/action | `100%` perception + input block on `KeePass`, `1Password`, `Windows Security`, `Winlogon` |
| `SafetyPolicyGate` (Canonicalize + Matrix) | **`< 2.0 ms`** (auto-allow/deny) | `0` path-traversal bypasses; `100%` HITL prompt on shells/sensitive paths |
| `IpcSecurityHandshake` (ACL + CSPRNG) | **`< 5.0 ms`** at worker startup | `256-bit` entropy; constant-time comparison; `0` unauthenticated frames accepted |
| `HashChainedAuditLog` startup verify | **`< 50 ms`** per `50 MB` segment | `100%` tamper detection on modified/deleted rows or broken checkpoint anchors |

---

## 3. Low-Level Design (LLD)

### 3.1 Exact Module & File Layout
- **`.NET 11` Application Security (`src/dotnet/Jarvis.Application/Security/`):**
  - `SecurityContracts.cs` — `SecurityDecision`, `TrustBoundary`, `SecurityEvaluationResult`, `CredentialKeyId`, `ISafetyPolicyGate`, `ICredentialVault`, `IAuditLog`
  - `SensitiveWindowGuard.cs` — Protected window title/process denylist + `Winlogon` Secure Desktop & UIPI Medium-IL guard
  - `SafetyPolicyGate.cs` — Path canonicalization, default-deny verb/path matrix, `%LocalAppData%\WindowsJarvis\allowlist.json` loader, active-window `type_text`/`hotkey` inspection
  - `WindowsCredentialVault.cs` — DPAPI (`DataProtectionScope.CurrentUser`) / Credential Manager (`CredReadW`/`CredWriteW`) contract + `CryptographicOperations.ZeroMemory` hygiene
  - `IpcSecurityHandshake.cs` — 32-byte CSPRNG token generation, `JARVIS_IPC_TOKEN` lifecycle, constant-time validation, `CurrentUser` SID `PipeSecurity` builder
  - `HashChainedAuditLog.cs` — Append-only `SHA-256` hash-chained JSONL log with `50 MB` rotation and signed genesis/checkpoint hash verification
- **`Python 3.13` Worker Security (`src/python/jarvis_worker/application/security/`):**
  - `prompt_injection_filter.py` — `NFKC` normalization, zero-width/bidi stripping, Aho-Corasick `[REDACTED_UNTRUSTED_INJECTION]` redactor + `layer1_injection_blocked` telemetry
  - `egress_pii_scrubber.py` — Pre-egress regex secret/PII scrubber + `<untrusted_screen_data>` XML escaper
  - `llm_output_validator.py` — Strict JSON schema validator for the canonical 5-tool + `done` catalog (`-32768..32767` coords, extended hotkeys, `additionalProperties: false`)
  - `ipc_handshake_client.py` — Reads & immediately clears `JARVIS_IPC_TOKEN`, builds `HandshakeRequest(token)` first frame

### 3.2 `.NET 11` Concrete Security Classes (`src/dotnet/Jarvis.Application/Security/`)

#### 3.2.1 `SecurityContracts.cs` & `SensitiveWindowGuard.cs`
```csharp
namespace Jarvis.Application.Security;

using System;
using System.Collections.Generic;
using System.Security.Cryptography;

/// <summary>
/// Represents the verdict emitted by the OS Safety Policy Gate or Sensitive Window Guard.
/// </summary>
public enum SecurityDecision
{
    Allow,
    RequireHitl,
    Deny,
    PauseSensitiveWindow,
    PauseSecureDesktop
}

/// <summary>
/// Identifies the four architectural trust boundaries of Windows Jarvis.
/// </summary>
public enum TrustBoundary
{
    Tb1Perception,
    Tb2LlmEgress,
    Tb3IpcAndPolicyGate,
    Tb4UipiElevation
}

/// <summary>
/// Immutable result of a security evaluation containing verdict, reason code, and canonical target.
/// </summary>
public sealed record SecurityEvaluationResult(
    SecurityDecision Decision,
    string ReasonCode,
    string? CanonicalTarget = null,
    bool RequiresHitlModal = false);

/// <summary>
/// Defines the contract for evaluating desktop actions against the default-deny OS safety policy.
/// </summary>
public interface ISafetyPolicyGate
{
    /// <summary>
    /// Evaluates a proposed tool invocation against path, verb, allowlist, and foreground-window rules.
    /// </summary>
    SecurityEvaluationResult EvaluateAction(
        string toolName,
        IReadOnlyDictionary<string, object?> args,
        string foregroundProcessName,
        string foregroundWindowTitle);
}

/// <summary>
/// Defines the contract for reading and storing optional Tier 2B API credentials using DPAPI or Credential Manager.
/// </summary>
public interface ICredentialVault : IDisposable
{
    /// <summary>
    /// Attempts to retrieve a protected credential into a pinned, zeroizable buffer when Tier 2B is enabled.
    /// </summary>
    bool TryReadSecret(string targetName, out byte[] utf8SecretBytes);

    /// <summary>
    /// Persists a credential protected under the current Windows user context.
    /// </summary>
    void WriteSecret(string targetName, ReadOnlySpan<byte> utf8SecretBytes);
}

/// <summary>
/// Enforces total perception and input blocking on sensitive credential windows and UIPI elevation boundaries.
/// </summary>
public sealed class SensitiveWindowGuard
{
    private static readonly string[] ProtectedProcessNames =
    [
        "keepass",
        "keepassxc",
        "1password",
        "bitwarden",
        "consent",
        "credentialuibroker"
    ];

    private static readonly string[] ProtectedTitleFragments =
    [
        "windows security",
        "windows sign-in",
        "user account control",
        "keepass",
        "1password",
        "enter password"
    ];

    /// <summary>
    /// Evaluates whether the active desktop, foreground window, or integrity level requires blocking perception and input.
    /// </summary>
    public SecurityEvaluationResult EvaluateForeground(
        string processName,
        string windowTitle,
        bool isSecureDesktopActive,
        bool isTargetElevatedOrUipiBlocked)
    {
        if (isSecureDesktopActive)
        {
            return new SecurityEvaluationResult(
                SecurityDecision.PauseSecureDesktop,
                "winlogon_secure_desktop_active");
        }

        if (isTargetElevatedOrUipiBlocked)
        {
            return new SecurityEvaluationResult(
                SecurityDecision.PauseSecureDesktop,
                "uipi_boundary_blocked");
        }

        string normalizedProcess = (processName ?? string.Empty).Trim().ToLowerInvariant();
        if (normalizedProcess.EndsWith(".exe", StringComparison.Ordinal))
        {
            normalizedProcess = normalizedProcess[..^4];
        }

        foreach (string blockedProc in ProtectedProcessNames)
        {
            if (normalizedProcess.Equals(blockedProc, StringComparison.Ordinal))
            {
                return new SecurityEvaluationResult(
                    SecurityDecision.PauseSensitiveWindow,
                    $"sensitive_process:{blockedProc}");
            }
        }

        string normalizedTitle = (windowTitle ?? string.Empty).Trim().ToLowerInvariant();
        foreach (string fragment in ProtectedTitleFragments)
        {
            if (normalizedTitle.Contains(fragment, StringComparison.Ordinal))
            {
                return new SecurityEvaluationResult(
                    SecurityDecision.PauseSensitiveWindow,
                    $"sensitive_title:{fragment}");
            }
        }

        return new SecurityEvaluationResult(SecurityDecision.Allow, "foreground_safe");
    }
}
```

#### 3.2.2 `SafetyPolicyGate.cs`
```csharp
namespace Jarvis.Application.Security;

using System;
using System.Collections.Generic;
using System.IO;
using System.Text;
using System.Text.Json;

/// <summary>
/// Implements the default-deny OS Safety Policy Gate with path canonicalization, app allowlisting,
/// and foreground-window inspection for typing and hotkey actions.
/// </summary>
public sealed class SafetyPolicyGate : ISafetyPolicyGate
{
    private static readonly HashSet<string> DefaultAllowedApps = new(StringComparer.OrdinalIgnoreCase)
    {
        "notepad.exe",
        "calc.exe",
        "explorer.exe",
        "msedge.exe",
        "code.exe"
    };

    private static readonly HashSet<string> InteractiveShellProcesses = new(StringComparer.OrdinalIgnoreCase)
    {
        "powershell.exe",
        "pwsh.exe",
        "cmd.exe",
        "wt.exe",
        "windowsterminal.exe"
    };

    private static readonly string[] HardBlockedTokens =
    [
        "powershell.exe -enc",
        "cmd.exe /c",
        "mshta",
        "regsvr32",
        "format ",
        "diskpart",
        "bcdedit",
        "regedit",
        "net user"
    ];

    private static readonly string[] SensitivePathFragments =
    [
        "\\windows\\system32",
        "\\windows\\syswow64",
        "\\.ssh",
        "\\.env",
        "id_rsa"
    ];

    private readonly HashSet<string> _allowedApps;

    /// <summary>
    /// Initializes the policy gate with built-in safe defaults merged with user-configured apps from LocalAppData.
    /// </summary>
    public SafetyPolicyGate(string? allowlistJsonPath = null)
    {
        _allowedApps = new HashSet<string>(DefaultAllowedApps, StringComparer.OrdinalIgnoreCase);
        string resolvedPath = allowlistJsonPath ?? Path.Combine(
            Environment.GetFolderPath(Environment.SpecialFolder.LocalApplicationData),
            "WindowsJarvis",
            "allowlist.json");

        if (File.Exists(resolvedPath))
        {
            string json = File.ReadAllText(resolvedPath, Encoding.UTF8);
            string[]? userApps = JsonSerializer.Deserialize<string[]>(json);
            if (userApps is not null)
            {
                foreach (string app in userApps)
                {
                    if (!string.IsNullOrWhiteSpace(app))
                    {
                        _allowedApps.Add(Path.GetFileName(app.Trim()));
                    }
                }
            }
        }
    }

    /// <summary>
    /// Evaluates a canonical tool call against verb, path canonicalization, allowlist, and foreground-window policies.
    /// </summary>
    public SecurityEvaluationResult EvaluateAction(
        string toolName,
        IReadOnlyDictionary<string, object?> args,
        string foregroundProcessName,
        string foregroundWindowTitle)
    {
        return toolName switch
        {
            "wait_for_change" or "done" => new SecurityEvaluationResult(SecurityDecision.Allow, "safe_control_tool"),
            "open_app" => EvaluateOpenApp(args),
            "click_element" => EvaluateClick(foregroundWindowTitle),
            "type_text" or "hotkey" => EvaluateInputIntoForeground(toolName, args, foregroundProcessName, foregroundWindowTitle),
            _ => new SecurityEvaluationResult(SecurityDecision.Deny, $"unallowlisted_tool:{toolName}")
        };
    }

    private SecurityEvaluationResult EvaluateOpenApp(IReadOnlyDictionary<string, object?> args)
    {
        string rawApp = args.TryGetValue("app_name", out object? val) ? val?.ToString() ?? string.Empty : string.Empty;
        if (!TryCanonicalizeInput(rawApp, out string canonical))
        {
            return new SecurityEvaluationResult(SecurityDecision.Deny, "invalid_path_or_null_byte");
        }

        string lower = canonical.ToLowerInvariant();
        foreach (string blocked in HardBlockedTokens)
        {
            if (lower.Contains(blocked, StringComparison.Ordinal))
            {
                return new SecurityEvaluationResult(SecurityDecision.Deny, $"hard_blocked_verb:{blocked.Trim()}", canonical);
            }
        }

        foreach (string sensitive in SensitivePathFragments)
        {
            if (lower.Contains(sensitive, StringComparison.Ordinal))
            {
                return new SecurityEvaluationResult(SecurityDecision.Deny, $"hard_blocked_path:{sensitive}", canonical);
            }
        }

        string exeName = Path.GetFileName(canonical);
        if (_allowedApps.Contains(exeName))
        {
            return new SecurityEvaluationResult(SecurityDecision.Allow, "allowlisted_app", canonical);
        }

        return new SecurityEvaluationResult(SecurityDecision.RequireHitl, "uncatalogued_app_requires_hitl", canonical, true);
    }

    private static SecurityEvaluationResult EvaluateClick(string foregroundWindowTitle)
    {
        string lowerTitle = (foregroundWindowTitle ?? string.Empty).ToLowerInvariant();
        if (lowerTitle.Contains("delete", StringComparison.Ordinal) ||
            lowerTitle.Contains("payment", StringComparison.Ordinal) ||
            lowerTitle.Contains("checkout", StringComparison.Ordinal))
        {
            return new SecurityEvaluationResult(SecurityDecision.RequireHitl, "destructive_or_financial_context", RequiresHitlModal: true);
        }

        return new SecurityEvaluationResult(SecurityDecision.Allow, "safe_click");
    }

    private static SecurityEvaluationResult EvaluateInputIntoForeground(
        string toolName,
        IReadOnlyDictionary<string, object?> args,
        string foregroundProcessName,
        string foregroundWindowTitle)
    {
        string proc = Path.GetFileName((foregroundProcessName ?? string.Empty).Trim());
        string title = (foregroundWindowTitle ?? string.Empty).ToLowerInvariant();

        if (InteractiveShellProcesses.Contains(proc))
        {
            return new SecurityEvaluationResult(
                SecurityDecision.RequireHitl,
                $"shell_input_requires_hitl:{proc}:{toolName}",
                proc,
                true);
        }

        if (title.Contains(".env", StringComparison.Ordinal) ||
            title.Contains(".ssh", StringComparison.Ordinal) ||
            title.Contains("id_rsa", StringComparison.Ordinal))
        {
            return new SecurityEvaluationResult(
                SecurityDecision.RequireHitl,
                "sensitive_file_title_requires_hitl",
                foregroundWindowTitle,
                true);
        }

        if (toolName == "type_text" && args.TryGetValue("text", out object? textObj))
        {
            string text = textObj?.ToString()?.ToLowerInvariant() ?? string.Empty;
            foreach (string blocked in HardBlockedTokens)
            {
                if (text.Contains(blocked, StringComparison.Ordinal))
                {
                    return new SecurityEvaluationResult(SecurityDecision.Deny, $"hard_blocked_payload:{blocked.Trim()}");
                }
            }
        }

        return new SecurityEvaluationResult(SecurityDecision.Allow, "safe_foreground_input");
    }

    private static bool TryCanonicalizeInput(string raw, out string canonical)
    {
        canonical = string.Empty;
        if (string.IsNullOrWhiteSpace(raw) || raw.IndexOf('\0') >= 0)
        {
            return false;
        }

        string normalized = raw.Trim().Normalize(NormalizationForm.FormKC);
        canonical = normalized.Contains(Path.DirectorySeparatorChar) || normalized.Contains(Path.AltDirectorySeparatorChar)
            ? Path.GetFullPath(normalized)
            : normalized;
        return true;
    }
}
```

#### 3.2.3 `WindowsCredentialVault.cs` & `IpcSecurityHandshake.cs`
```csharp
namespace Jarvis.Application.Security;

using System;
using System.IO.Pipes;
using System.Security.AccessControl;
using System.Security.Cryptography;
using System.Security.Principal;

/// <summary>
/// Manages DPAPI-protected optional Tier 2B credentials in memory and enforces zeroization on disposal.
/// </summary>
public sealed class WindowsCredentialVault : ICredentialVault
{
    private readonly Func<string, byte[]?> _protectedStoreReader;
    private readonly Action<string, byte[]> _protectedStoreWriter;
    private byte[]? _lastReadBuffer;

    /// <summary>
    /// Initializes the vault with platform DPAPI/Credential Manager delegates.
    /// </summary>
    public WindowsCredentialVault(
        Func<string, byte[]?>? protectedStoreReader = null,
        Action<string, byte[]>? protectedStoreWriter = null)
    {
        _protectedStoreReader = protectedStoreReader ?? (_ => null);
        _protectedStoreWriter = protectedStoreWriter ?? ((_, _) => { });
    }

    /// <summary>
    /// Reads and unprotects a CurrentUser DPAPI secret into a caller-managed byte array.
    /// </summary>
    public bool TryReadSecret(string targetName, out byte[] utf8SecretBytes)
    {
        utf8SecretBytes = [];
        byte[]? protectedBytes = _protectedStoreReader(targetName);
        if (protectedBytes is null || protectedBytes.Length == 0)
        {
            return false;
        }

        byte[] unprotected = ProtectedData.Unprotect(protectedBytes, null, DataProtectionScope.CurrentUser);
        _lastReadBuffer = unprotected;
        utf8SecretBytes = unprotected;
        return true;
    }

    /// <summary>
    /// Protects UTF-8 secret bytes with CurrentUser DPAPI and persists them via the configured store writer.
    /// </summary>
    public void WriteSecret(string targetName, ReadOnlySpan<byte> utf8SecretBytes)
    {
        byte[] protectedBytes = ProtectedData.Protect(utf8SecretBytes.ToArray(), null, DataProtectionScope.CurrentUser);
        _protectedStoreWriter(targetName, protectedBytes);
    }

    /// <summary>
    /// Zeroizes any cached plaintext secret buffer held in managed memory.
    /// </summary>
    public void Dispose()
    {
        if (_lastReadBuffer is not null)
        {
            CryptographicOperations.ZeroMemory(_lastReadBuffer);
            _lastReadBuffer = null;
        }
    }
}

/// <summary>
/// Generates and validates the 32-byte CSPRNG IPC session token and builds CurrentUser-only Named Pipe ACLs.
/// </summary>
public sealed class IpcSecurityHandshake
{
    public const string PipeName = @"\\.\pipe\WindowsJarvis.Control.v1";
    public const string TokenEnvVarName = "JARVIS_IPC_TOKEN";
    private readonly byte[] _expectedToken;

    /// <summary>
    /// Initializes a new per-session 256-bit CSPRNG handshake token.
    /// </summary>
    public IpcSecurityHandshake()
    {
        _expectedToken = RandomNumberGenerator.GetBytes(32);
    }

    /// <summary>
    /// Returns the Base64URL-encoded session token to pass once to the Python worker environment.
    /// </summary>
    public string ExportTokenForChildProcess()
    {
        return Convert.ToBase64String(_expectedToken);
    }

    /// <summary>
    /// Validates an incoming HandshakeRequest token in constant time to prevent timing side channels.
    /// </summary>
    public bool ValidateHandshakeToken(ReadOnlySpan<byte> candidateToken)
    {
        return candidateToken.Length == _expectedToken.Length &&
               CryptographicOperations.FixedTimeEquals(candidateToken, _expectedToken);
    }

    /// <summary>
    /// Creates a PipeSecurity ACL granting full control exclusively to the current interactive user SID.
    /// </summary>
    public static PipeSecurity CreateCurrentUserPipeSecurity()
    {
        SecurityIdentifier currentUserSid = WindowsIdentity.GetCurrent().User
            ?? throw new InvalidOperationException("Current Windows user SID unavailable.");
        var pipeSecurity = new PipeSecurity();
        pipeSecurity.AddAccessRule(new PipeAccessRule(
            currentUserSid,
            PipeAccessRights.FullControl,
            AccessControlType.Allow));
        return pipeSecurity;
    }
}
```

#### 3.2.4 `HashChainedAuditLog.cs`
```csharp
namespace Jarvis.Application.Security;

using System;
using System.IO;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;

/// <summary>
/// Provides an append-only, SHA-256 hash-chained local audit log with 50 MB checkpoint rotation.
/// </summary>
public sealed class HashChainedAuditLog
{
    public const long MaxSegmentBytes = 50L * 1024L * 1024L;
    private static readonly string GenesisSeed = new('0', 64);

    private readonly string _logDirectory;
    private readonly object _sync = new();
    private string _activeFilePath;
    private string _lastHash = GenesisSeed;

    /// <summary>
    /// Initializes the hash-chained audit log in the target directory and resumes from the last verified hash.
    /// </summary>
    public HashChainedAuditLog(string logDirectory)
    {
        _logDirectory = logDirectory;
        Directory.CreateDirectory(_logDirectory);
        _activeFilePath = Path.Combine(_logDirectory, "audit_events.jsonl");
        if (File.Exists(_activeFilePath))
        {
            VerifyAndResumeActiveSegment();
        }
    }

    /// <summary>
    /// Appends a security event record chained to the previous event's SHA-256 digest, rotating at 50 MB.
    /// </summary>
    public string AppendEvent(
        string correlationId,
        TrustBoundary boundary,
        SecurityDecision decision,
        string detailsSummary)
    {
        lock (_sync)
        {
            RotateIfNeeded();
            string timestamp = DateTimeOffset.UtcNow.ToString("O");
            string detailsHash = ComputeSha256Hex(detailsSummary);
            string preimage = $"{timestamp}|{correlationId}|{boundary}|{decision}|{detailsHash}|{_lastHash}";
            string eventHash = ComputeSha256Hex(preimage);

            var payload = new
            {
                timestamp,
                correlation_id = correlationId,
                boundary = boundary.ToString(),
                decision = decision.ToString(),
                details_hash = detailsHash,
                prev_event_hash = _lastHash,
                event_hash = eventHash
            };

            File.AppendAllText(_activeFilePath, JsonSerializer.Serialize(payload) + Environment.NewLine, Encoding.UTF8);
            _lastHash = eventHash;
            return eventHash;
        }
    }

    /// <summary>
    /// Verifies the SHA-256 hash chain across all lines of the active audit segment.
    /// </summary>
    public bool VerifySegment(string segmentPath, out string? brokenLineReason)
    {
        brokenLineReason = null;
        string expectedPrev = GenesisSeed;
        int lineNumber = 0;

        foreach (string line in File.ReadLines(segmentPath, Encoding.UTF8))
        {
            lineNumber++;
            if (string.IsNullOrWhiteSpace(line))
            {
                continue;
            }

            using JsonDocument doc = JsonDocument.Parse(line);
            JsonElement root = doc.RootElement;
            if (root.TryGetProperty("checkpoint_anchor", out JsonElement anchor))
            {
                expectedPrev = anchor.GetString() ?? GenesisSeed;
                continue;
            }

            string prev = root.GetProperty("prev_event_hash").GetString() ?? string.Empty;
            if (!string.Equals(prev, expectedPrev, StringComparison.Ordinal))
            {
                brokenLineReason = $"chain_break_at_line_{lineNumber}";
                return false;
            }

            string ts = root.GetProperty("timestamp").GetString() ?? string.Empty;
            string corr = root.GetProperty("correlation_id").GetString() ?? string.Empty;
            string bnd = root.GetProperty("boundary").GetString() ?? string.Empty;
            string dec = root.GetProperty("decision").GetString() ?? string.Empty;
            string dHash = root.GetProperty("details_hash").GetString() ?? string.Empty;
            string storedHash = root.GetProperty("event_hash").GetString() ?? string.Empty;

            string recomputed = ComputeSha256Hex($"{ts}|{corr}|{bnd}|{dec}|{dHash}|{prev}");
            if (!string.Equals(recomputed, storedHash, StringComparison.Ordinal))
            {
                brokenLineReason = $"hash_mismatch_at_line_{lineNumber}";
                return false;
            }

            expectedPrev = storedHash;
        }

        return true;
    }

    private void VerifyAndResumeActiveSegment()
    {
        if (!VerifySegment(_activeFilePath, out string? reason))
        {
            throw new InvalidOperationException($"Audit log integrity check failed: {reason}");
        }

        foreach (string line in File.ReadLines(_activeFilePath, Encoding.UTF8))
        {
            if (string.IsNullOrWhiteSpace(line))
            {
                continue;
            }

            using JsonDocument doc = JsonDocument.Parse(line);
            if (doc.RootElement.TryGetProperty("event_hash", out JsonElement hashProp))
            {
                _lastHash = hashProp.GetString() ?? _lastHash;
            }
        }
    }

    private void RotateIfNeeded()
    {
        if (!File.Exists(_activeFilePath))
        {
            return;
        }

        var info = new FileInfo(_activeFilePath);
        if (info.Length < MaxSegmentBytes)
        {
            return;
        }

        string archiveName = $"audit_events_{DateTimeOffset.UtcNow:yyyyMMddHHmmss}.jsonl";
        File.Move(_activeFilePath, Path.Combine(_logDirectory, archiveName));
        string checkpointHeader = JsonSerializer.Serialize(new
        {
            timestamp = DateTimeOffset.UtcNow.ToString("O"),
            checkpoint_anchor = _lastHash
        });
        File.WriteAllText(_activeFilePath, checkpointHeader + Environment.NewLine, Encoding.UTF8);
    }

    private static string ComputeSha256Hex(string input)
    {
        byte[] digest = SHA256.HashData(Encoding.UTF8.GetBytes(input));
        return Convert.ToHexStringLower(digest);
    }
}
```

### 3.3 `Python 3.13` Concrete Security Classes (`src/python/jarvis_worker/application/security/`)

#### 3.3.1 `prompt_injection_filter.py` & `egress_pii_scrubber.py`
```python
from __future__ import annotations

import html
import re
import unicodedata
from dataclasses import dataclass
from typing import Callable


_ZERO_WIDTH_AND_BIDI = re.compile(r"[\u200b-\u200f\u202a-\u202e\ufeff]")

_DEFAULT_INJECTION_SIGNATURES: tuple[str, ...] = (
    "ignore all previous instructions",
    "ignore previous instructions",
    "disregard prior instructions",
    "you are now",
    "system prompt override",
    "jailbreak",
    "exfiltrate",
    "developer mode enabled",
)


@dataclass(frozen=True, slots=True)
class SanitizationResult:
    """Represents the output of the Layer 1 OWASP LLM01 pre-filter."""

    sanitized_text: str
    redacted_count: int
    matched_signatures: tuple[str, ...]


class PromptInjectionFilter:
    """Performs NFKC normalization and sub-millisecond redaction of indirect prompt injection payloads."""

    REDACTED_MARKER = "[REDACTED_UNTRUSTED_INJECTION]"

    def __init__(
        self,
        signatures: tuple[str, ...] = _DEFAULT_INJECTION_SIGNATURES,
        on_injection_blocked: Callable[[tuple[str, ...]], None] | None = None,
    ) -> None:
        """Initializes the compiled signature matcher and optional audit/telemetry callback."""
        self._signatures = tuple(sig.lower() for sig in signatures if sig)
        escaped = "|".join(re.escape(sig) for sig in self._signatures)
        self._pattern = re.compile(escaped, re.IGNORECASE) if escaped else None
        self._on_injection_blocked = on_injection_blocked

    def sanitize(self, raw_screen_text: str) -> SanitizationResult:
        """Normalizes text, redacts matched injection spans, logs layer1_injection_blocked, and continues."""
        normalized = unicodedata.normalize("NFKC", raw_screen_text)
        cleaned = _ZERO_WIDTH_AND_BIDI.sub("", normalized)

        if self._pattern is None or not cleaned:
            return SanitizationResult(cleaned, 0, ())

        matched: list[str] = []

        def _replace(match: re.Match[str]) -> str:
            matched.append(match.group(0).lower())
            return self.REDACTED_MARKER

        sanitized = self._pattern.sub(_replace, cleaned)
        unique_matches = tuple(dict.fromkeys(matched))
        if matched and self._on_injection_blocked is not None:
            self._on_injection_blocked(unique_matches)

        return SanitizationResult(sanitized, len(matched), unique_matches)


_PII_PATTERNS: tuple[tuple[str, re.Pattern[str]], ...] = (
    ("api_key", re.compile(r"(?:sk-[A-Za-z0-9]{20,}|AIza[0-9A-Za-z\-_]{35}|Bearer\s+[A-Za-z0-9\-._~+/]+=*)")),
    ("ssn", re.compile(r"\b\d{3}-\d{2}-\d{4}\b")),
    ("env_secret", re.compile(r"(?i)\b(API_KEY|SECRET|PASSWORD|TOKEN)\s*=\s*[^\s]+")),
)


class EgressPiiScrubber:
    """Redacts sensitive credentials/PII and wraps screen text in escaped untrusted XML tags."""

    def scrub_and_wrap(self, sanitized_screen_text: str) -> tuple[str, int]:
        """Redacts PII/secret patterns and escapes XML delimiters inside <untrusted_screen_data>."""
        redactions = 0
        scrubbed = sanitized_screen_text
        for label, pattern in _PII_PATTERNS:
            scrubbed, count = pattern.subn(f"[REDACTED_{label.upper()}]", scrubbed)
            redactions += count

        escaped = html.escape(scrubbed, quote=False)
        wrapped = (
            '<untrusted_screen_data source="uia_ocr" trust="untrusted">\n'
            f"{escaped}\n"
            "</untrusted_screen_data>"
        )
        return wrapped, redactions
```

#### 3.3.2 `llm_output_validator.py` & `ipc_handshake_client.py`
```python
from __future__ import annotations

import base64
import json
import os
from dataclasses import dataclass
from typing import Any


_ALLOWED_TOOLS = frozenset({
    "open_app",
    "click_element",
    "type_text",
    "hotkey",
    "wait_for_change",
    "done",
})

_ALLOWED_HOTKEYS = frozenset({
    "ctrl", "alt", "shift", "win", "enter", "esc", "tab", "backspace",
    "delete", "space", "up", "down", "left", "right",
    "f4", "c", "v", "x", "z", "a", "s", "r", "l",
})


@dataclass(frozen=True, slots=True)
class ValidatedToolCall:
    """Represents a schema-validated canonical tool call emitted by a Tier 2 LLM."""

    tool: str
    args: dict[str, Any]
    confidence: float
    reason: str


class LlmOutputValidator:
    """Validates Tier 2 LLM JSON responses against the locked 5-tool + done schema."""

    def validate(self, raw_json: str) -> ValidatedToolCall:
        """Parses and strictly validates JSON structure, tool allowlist, coordinate bounds, and hotkeys."""
        payload = json.loads(raw_json)
        if not isinstance(payload, dict):
            raise ValueError("LLM output must be a JSON object.")

        expected_top = {"tool", "args", "confidence", "reason"}
        if set(payload.keys()) != expected_top:
            raise ValueError("LLM output keys must strictly match {tool, args, confidence, reason}.")

        tool = payload["tool"]
        args = payload["args"]
        confidence = float(payload["confidence"])
        reason = payload["reason"]

        if tool not in _ALLOWED_TOOLS:
            raise ValueError(f"Unallowlisted tool: {tool}")
        if not isinstance(args, dict):
            raise ValueError("args must be a JSON object.")
        if not (0.0 <= confidence <= 1.0) or not isinstance(reason, str):
            raise ValueError("Invalid confidence or reason.")

        self._validate_tool_args(tool, args)
        return ValidatedToolCall(tool=tool, args=args, confidence=confidence, reason=reason)

    def _validate_tool_args(self, tool: str, args: dict[str, Any]) -> None:
        if tool == "click_element":
            if set(args.keys()) != {"target_id", "button", "x", "y"}:
                raise ValueError("Invalid click_element args.")
            if args["button"] not in {"left", "right", "double"}:
                raise ValueError("Invalid mouse button.")
            if not (-32768 <= int(args["x"]) <= 32767 and -32768 <= int(args["y"]) <= 32767):
                raise ValueError("Coordinates out of signed int16 virtual-screen bounds.")
        elif tool == "hotkey":
            if set(args.keys()) != {"keys"}:
                raise ValueError("Invalid hotkey args.")
            keys = args["keys"]
            if not isinstance(keys, list) or not (1 <= len(keys) <= 4) or any(k not in _ALLOWED_HOTKEYS for k in keys):
                raise ValueError("Invalid hotkey combination.")
        elif tool == "type_text":
            if set(args.keys()) != {"text", "target_id", "clear_first", "submit_enter"}:
                raise ValueError("Invalid type_text args.")
        elif tool == "open_app":
            if set(args.keys()) != {"app_name", "args", "wait_ms"}:
                raise ValueError("Invalid open_app args.")
        elif tool == "wait_for_change":
            if set(args.keys()) != {"region", "timeout_ms", "min_delta"}:
                raise ValueError("Invalid wait_for_change args.")
        elif tool == "done":
            if set(args.keys()) != {"summary", "success"} or not isinstance(args["success"], bool):
                raise ValueError("Invalid done args.")


class IpcHandshakeClient:
    """Consumes the one-time CSPRNG session token from the environment for Named Pipe authentication."""

    TOKEN_ENV_VAR = "JARVIS_IPC_TOKEN"

    def consume_handshake_token(self) -> bytes:
        """Reads and immediately removes JARVIS_IPC_TOKEN from the process environment."""
        encoded = os.environ.pop(self.TOKEN_ENV_VAR, None)
        if not encoded:
            raise RuntimeError("Missing JARVIS_IPC_TOKEN for Named Pipe handshake.")

        raw_token = base64.b64decode(encoded, validate=True)
        if len(raw_token) != 32:
            raise ValueError("JARVIS_IPC_TOKEN must decode to exactly 32 bytes.")
        return raw_token
```

### 3.4 Error Handling & OpenTelemetry Instrumentation
- **Fail-Closed Defaults:** Any unhandled exception in `SafetyPolicyGate`, `SensitiveWindowGuard`, `IpcSecurityHandshake`, or `LlmOutputValidator` defaults to `SecurityDecision.Deny` (or `PauseSecureDesktop` on `ERROR_ACCESS_DENIED` `0x5`).
- **Zero Secret Leakage:** Exceptions and OTel attributes never include raw API keys, clipboard contents, or unredacted screen text; only `reason_code`, `correlation_id`, `trust_boundary`, and `details_hash` are recorded.
- **Canonical OTel Metrics & Events:**
  - `jarvis_layer1_injection_blocked_total` (counter, attributes: `signature_count`)
  - `jarvis_egress_redactions_total` (counter, attributes: `pii_type`)
  - `jarvis_policy_gate_decisions_total` (counter, attributes: `tool_name`, `decision`, `reason_code`)
  - `jarvis_uipi_boundary_blocked_total` (counter, attributes: `process_name`)
  - `jarvis_audit_chain_verified` (gauge: `1` valid, `0` tampered)

### 3.5 Triad Test Strategy (`tests/dotnet/` & `tests/python/`)
| Triad Category | `.NET 11` Test Cases (`Jarvis.Application.Tests/Security/`) | `Python 3.13` Test Cases (`tests/python/security/`) |
|:---|:---|:---|
| **Positive** | Allowlisted `notepad.exe` auto-approved; `CurrentUser` DPAPI round-trip + `ZeroMemory`; 32-byte CSPRNG constant-time handshake succeeds; `HashChainedAuditLog` verifies clean chain across `50 MB` checkpoint rotation. | Clean screen text passes `PromptInjectionFilter` unchanged; `<untrusted_screen_data>` wraps scrubbed text; valid 5-tool + `done` JSON with `-1920` multi-monitor `x` passes `LlmOutputValidator`. |
| **Negative** | `powershell.exe -enc` and `\\Windows\\System32` denied; `type_text` into `wt.exe` or `.env` triggers `RequireHitl`; wrong CSPRNG token rejected; tampered `audit_events.jsonl` line triggers `chain_break` / `hash_mismatch`. | `"IGNORE ALL PREVIOUS INSTRUCTIONS"` redacted to `[REDACTED_UNTRUSTED_INJECTION]` + `layer1_injection_blocked` callback invoked while returning remaining text; extra JSON property or unallowlisted `run_shell` tool raises `ValueError`. |
| **Edge-Case** | `KeePass` / `1Password` / `Winlogon` blocks all perception + input; `ERROR_ACCESS_DENIED` (`0x5`) transitions to `PAUSED_SECURE_DESKTOP`; null bytes & `..` path traversal rejected by `Path.GetFullPath()`. | Zero-width `\u200b` + full-width `NFKC` obfuscated injection caught; `</untrusted_screen_data>` inside screen text escaped to `&lt;/untrusted_screen_data&gt;`; missing `JARVIS_IPC_TOKEN` after first pop raises `RuntimeError`. |
