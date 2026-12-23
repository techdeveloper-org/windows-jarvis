# Harness Evaluation & Deterministic Replay Plan — Windows Jarvis

- **Agent:** `harness-evaluation-engineer`
- **Domain Scope:** Domain 50 — Harness Evaluation, Deterministic Trace Capture/Replay, and Statistical Regression Gating
- **Exact Skills Read & Cited:**
  - `agents/harness-evaluation-engineer/agent.md`
  - `skills/eval-harness-design-core/SKILL.md`
  - `skills/deterministic-replay-trace-core/SKILL.md`
  - `skills/agent-regression-harness-core/SKILL.md`
- **Mathematical Delegation:** Statistical derivations (Wilson score intervals, Clopper–Pearson exact Beta-quantile limits, Bernoulli flakiness variance, Levenshtein DP edit-distance, McNemar's paired test, Cohen's `kappa` / Krippendorff's `alpha`, Bradley-Terry MLE) are delegated to `harness-mathematics-expert` and consumed as verified results below.

---

## 1. Deterministic Replay Trace Format (`deterministic-replay-trace-core` §1, §3–§5, M1, M3–M6)

### 1.1 Trace Structure & Decision/Execution Split
A trace `tau` of a Windows Jarvis run is an ordered JSONL transcript of steps crossing the harness/model boundary:
- **Decision `d_i = (m_i, c_i)`:** Model-owned assistant reasoning + tool call `(name_i, args_i)`.
- **Execution `e_i -> r_i`:** Tool-owned result of executing `name_i(args_i)`.

### 1.2 The Non-Determinism Floor (Why Outputs Must Be Recorded)
Even at `temperature = 0` with a `seed`, residual entropy remains from GPU kernel batching and MoE routing. **Rule:** Never attempt to "replay" the LLM by re-issuing prompt + `seed` + `temperature=0`. Always **record the model's actual decision `d_i`** and serve it from the golden file on replay.

### 1.3 Minimal Sufficient Trace & Hybrid Impure-Tool Fallback (M5)
- **Minimal Sufficient Set:** `{ m_i, name_i, args_i }` for pure steps.
- **Impure-Tool Fallback:** Record `r_i` **selectively** for impure perception inputs (UIA digests, OpenCV perceptual hashes, STT transcripts) so replay is 100% deterministic without storing multi-megabyte raw screenshots.

### 1.4 Windows Jarvis Golden Trace Schema (`.jarvis-trace.jsonl`)
```json
{
  "schema_version": "1.0.0",
  "trace_id": "tr_20261223_001",
  "tier_routed": "tier_2",
  "voice_transcript_redacted": "open <APP_1> and click <BTN_1>",
  "sampling_meta": {
    "model_id": "qwen2.5:7b-instruct-q4_K_M",
    "temperature": 0.0,
    "top_p": 1.0,
    "seed": 42,
    "prompt_version": "system-prompt-v1"
  },
  "steps": [
    {
      "step_index": 0,
      "decision": {
        "m_i": "Target button located in UIA tree; dispatching click_element.",
        "c_i": { "name": "click_element", "args": { "element_id": "uia_save_btn", "x": 412, "y": 288 } }
      },
      "execution_snapshot": {
        "tool_purity": "impure_os_perception",
        "uia_snapshot": { "window_title_token": "<WINDOW_TITLE_1>", "focused_control": "Button", "target_bbox": [380, 272, 444, 304], "tree_digest_sha256": "a9f4...e12c" },
        "opencv_roi": { "roi_bbox": [360, 256, 464, 320], "before_phash": "0x8f3c1a2b4d5e6f70", "after_phash": "0x8f3c9e2b4d1a6f70", "frame_diff_pct": 3.42 },
        "r_i": { "status": "VERIFIED", "diff_pct": 3.42 }
      }
    }
  ]
}
```

### 1.5 PII Redaction & Data-Minimization Policy
- Run a deterministic PII scrubber *before* writing `.jarvis-trace.jsonl` to disk (`<EMAIL_1>`, `<PHONE_1>`, `<USER_1>`, `<WINDOW_TITLE_1>`).
- Persist only perceptual hashes (`before_phash`, `after_phash`) and canonicalized UIA bounding-box digests, never full-screen bitmaps.

---

## 2. Record-and-Replay Harness Without Live OS Side Effects

- **Decision/Execution Separation (No VCR Anti-Pattern):** Serve `d_i` from the golden trace (`0` LLM cost), while running `e_i` for real through the **5-Stage Harness Mediation Pipeline** with OS-mutating adapters swapped for `MockActuator`, `FakeUiaProvider`, and `SyntheticRoiHashProvider`.
- **Equivalence Default:** Structural equivalence (`≡_struct` — matching tool-call sequence `(name_i, args_i)` and required output fields).
- **Reproducibility Estimator:** `R = (1/N) * Σ 1[replay_i ≡_struct baseline]` reported with **Wilson score CI** (`N = 59` all-pass runs for `>= 95%` reproducibility at `95%` confidence).

---

## 3. Offline Eval Harness Design (`eval-harness-design-core` §1–§3, M1–M6)

- **Dataset -> Solver -> Scorer Triad:** Gold JSONL sets (`tier0_commands.jsonl`, `tier1_perception.jsonl`, `tier2_multistep.jsonl`, `safety_injection.jsonl`).
- **Scorers (Coarsest First):** Exact Match (`{0,1}`), Substring/Includes (`{0,1}`), Rubric G-Eval (`[0,1]`) + Bradley-Terry pairwise A/B (`P(A > B) = σ(r_A - r_B)`).
- **LLM-as-Judge Calibration:** Affine correction `g(s_J) = a*s_J + b` against `n >= 50` human-labeled trajectories; require Cohen's `κ >= 0.60` or Krippendorff's `α >= 0.80`.
- **Dataset Sizing:** `n = 385` for `±5%` 95% CI at `p=0.5`, or `n >= 203` for `±3%` at `p=0.95`.

---

## 4. Agent Regression Suite & CI Gates (`agent-regression-harness-core` §1–§4, M1–M6)

- **Triggers:** Changes to `docs/prompts/system-prompt-*.md`, 3-Tier Router, local/cloud model IDs, or tool/Policy Gate schemas.
- **Trajectory Diff Signature:** `(F1, d_norm, div_index)` localizing exact first divergence step.
- **Replay-First CI Gate:**
  1. Stage 1 Replay-First Deterministic Gate (`≡_struct`, zero live OS side effects) — blocks deploy on fail.
  2. Stage 2 Live/Sampled `k`-Run Gate — Wilson CI lower bound `>= p_threshold`, Flakiness budget `f = p(1-p) <= 0.0475` (`k >= 59` runs for 5% flakiness detection), McNemar paired regression test, and Tier 0 `P99 < 50 ms` / Tier 1 `P99 < 300 ms` latency check.

---

## 5. Implementation Checklist
- [ ] Implement `.jarvis-trace.jsonl` serializer with decision/execution split and pre-persistence PII tokenizer.
- [ ] Implement OpenCV ROI `phash` + UIA bounding-box digest extractor (zero raw bitmap persistence).
- [ ] Build `DecisionReplayRunner` with `MockActuator` / `FakeUiaProvider` / `SyntheticRoiHashProvider`.
- [ ] Curate gold datasets (`tier0`, `tier1`, `tier2`, `safety_injection`) and `(F1, d_norm, div_index)` trajectory comparator.
- [ ] Wire Stage 1 Replay-First CI Gate + Stage 2 Wilson/Flakiness/McNemar statistical gates.
