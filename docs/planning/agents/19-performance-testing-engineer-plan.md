# Performance Testing & Benchmarking Plan — Windows Jarvis

- **Agent:** `performance-testing-engineer`
- **Domain Scope:** Domain 42 — Quality Engineering & Software Testing (Load, Stress, Spike, Capacity & Soak Testing, Queueing-Theory Verification, Latency Percentiles, Statistical Regression Gating)
- **Target Host:** Windows 11 (`NT 10.0.26320.0`), `.NET 11.0.101`, `Python 3.13.17`, `15.4 GB` RAM, Intel(R) Arc(TM) Graphics (iGPU)
- **Exact Skills Read & Cited:**
  - `agents/performance-testing-engineer/agent.md`
  - `skills/performance-testing-core/SKILL.md`

---

## 1. Pre-Release Latency Benchmarking & Percentile Gate

Mean latency is banned as an SLA metric. Every benchmark records **P50, P90, P95, P99, and P99.9** via **HDR Histogram** (`s = 3`, max relative error `<= 0.1%`):

| Execution Path | Scope | Hard Gate | Statistical Regression Gate | Error Rate Gate |
|---|---|---|---|---|
| **Tier 0 Fast Path** | Deterministic grammar -> Named Pipe -> `SendInput` | **P99 < 50 ms** | `P95 <= baseline × 1.05` & Cohen's `d < 0.8` | `<= 0.1%` |
| **Tier 1 Native Perception** | `IUIAutomation` / `Windows.Media.Ocr` / OpenCV | **P99 < 300 ms** | `P95 <= baseline × 1.05` & Cohen's `d < 0.8` | `<= 0.1%` |
| **Global Kill Switch** | `WH_KEYBOARD_LL` (`Esc`) / `WH_MOUSE_LL` (`>25 px`) | **P99.9 < 50 ms** | `P95 <= baseline × 1.05` & Cohen's `d < 0.8` | `0.0%` (hard zero) |

- **Protocol:** Exclude `120 s` (`200` invocations) warm-up, run `>= 3` iterations (`n >= 1,000` samples; `n >= 2,000` for Kill Switch), run **Welch's t-test** + **Cohen's `d`** (`d >= 0.8` blocks release), and require **Apdex >= 0.94** (`T = 50 ms` Tier 0/Kill Switch; `T = 300 ms` Tier 1). Synthetic test data only.

---

## 2. MMF Ring-Buffer Throughput & IPC Serialization Overhead Tests

- **Control Channel (Named Pipe + MessagePack/Protobuf):** Round-trip `P99 < 2.0 ms` for payloads `<= 16 KB`.
- **Data Plane (MMF Zero-Copy Ring Buffer, `64–128 MB`, `200 MB` cap):** `1920×1080` frame handoff `P99 < 3.0 ms`, drop-oldest back-pressure under saturation, zero lock-free slot contention.
- **Little's Law VU Sizing (`VU = TPS × (R + t_think + t_pacing)`):** Derive `VU` and pipe pool sizes (`2–3×` burst headroom) analytically; detect saturation knee (`ΔR_k / ΔN_k > 2 × ΔR_{k-1} / ΔN_{k-1}`).

---

## 3. 15.4 GB RAM / Intel Arc iGPU Soak Test

- **Operating Point:** `ρ ≈ 0.70` for `30 min` (PR gate) and `4–8 hours` (Pre-Phase-5 release soak) covering Tier 0, Tier 1, MMF cycling, and periodic Tier 2 iGPU inference (`N* = 2`).
- **Linear Regression Leak Test (`M(t) = a + b·t`):** Sample every `30 s` post-warmup. Both `Python 3.13` (`< 1.2 GB` ceiling) and `.NET 11` (`< 700 MB` ceiling) must show slope **`b < 5 MB/hr`** (`< 1%` max heap/hr).
- **.NET 11 Gen2 GC Pause Gate:** `P99 < 15 ms` via ETW/`EventCounters`.

---

## 4. Queueing-Theory Load & Stress Verification (`ρ <= 0.80`)

- **M/M/1 (STA UIA Thread, Kill-Switch Hook) & M/M/c Erlang-C (Python/iGPU Pool `c = 2`):** Verify `ρ = λ / (c · μ) <= 0.80` and `SL(T_SLA) = 1 - C(c, A) * exp(-(cμ - λ)T_SLA) >= p_target`.
- **Stress & Spike Recovery:** Ramp `λ` past `ρ = 1.0` to verify graceful degradation (no OOM, Kill Switch stays `< 50 ms` P99.9); inject `2–5×` `5-min` spike and verify `P99` recovers within `<= 30 s`.

---

## 5. Deliverables (`tests/performance/reports/<build_id>/`)
1. HDR Histogram Percentile Table (`P50..P99.9`)
2. Throughput vs. Latency Curve with knee point
3. Apdex Score Summary (`>= 0.94`)
4. Statistical Regression Report (Welch's `t`, `p`, Cohen's `d`)
5. Soak Memory Regression Chart (`.NET 11` & `Python 3.13` slopes + Gen2 GC)
6. Little's Law & Erlang-C Worksheet (`ρ <= 0.80`)
7. Signed SLA Compliance Statement for PRR (`production-readiness-reviewer`).
