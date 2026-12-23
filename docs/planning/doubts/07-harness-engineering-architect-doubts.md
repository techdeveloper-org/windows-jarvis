# Agent 07 Doubts: `harness-engineering-architect`

> **Plan File:** [`07-harness-engineering-architect-plan.md`](../agents/07-harness-engineering-architect-plan.md)  
> **Status:** Resolved

1. **Question:** Which resilience and budget constants are canonical: `07-plan` or `03-orchestrated-master-plan.md` / `09-plan` / `10-plan`?
   - *Context / Why it matters:* Four core numbers diverge across the plans:
     - Stock budget `B`: `60,000` tokens/run (`07-plan` §4.1) vs `25k` tokens/task (`03-master-plan.md` §7, `09-plan` §2 `T-05`).
     - Circuit breaker rolling window `N`: `N = 20` (`07-plan` §5.2) vs `N = 10` (`03-master-plan.md` §7, `10-plan` §6).
     - Circuit breaker `HALF-OPEN` probe count: `1` probe call (`07-plan` §5.2) vs `3` probe successes (`10-plan` §6).
     - Retry backoff cap: `16.0s` (`07-plan` §5.1) vs `30s` (`03-master-plan.md` §7, `10-plan` §6).
     Agent 07's implementation and Agent 10's test assertions will fail against each other unless one set is locked.
   - **Resolution:** **Resolved.** Lock **`B = 25,000`** tokens/task, **`N = 10`** CB rolling window, **`3`** `HALF-OPEN` probe successes, and **`30s`** max backoff cap (matching `03-master-plan.md` §7, `09`, `10`).

2. **Question:** Do Tier 0 (`< 50 ms`) and Tier 1 (`50–300 ms`) actions pass through the 5-stage mediation pipeline, or only Tier 2 LLM tool calls?
   - *Context / Why it matters:* `README.md` shows Tier 0, Tier 1, and Tier 2 all converging into `"Safety Policy Gate & Schema Validator"`, whereas `07-plan` §2 models the 5-stage loop exclusively around LLM `model (π)` proposals (`H_t`, token budgets, `T_max = 15`). Routing Tier 0 through LLM loop bookkeeping could threaten the `< 50 ms` fast-path budget, while bypassing Stage 2 (Permission Gate) & Stage 3 (`V(args)`) would violate the safety boundary.
   - **Resolution:** **Resolved.** Tier 0 and Tier 1 pass through a **lightweight synchronous `.NET` Stage 2 (Permission Gate) + Stage 3 (`V(args)`)** without LLM loop/token bookkeeping (`< 1 ms` overhead), while full 5-stage LLM mediation runs for Tier 2.

3. **Question:** Is quadratic history compaction (`C_s = 3,000`, `θ_tok ≈ 18,000`) actually needed if Agent 05 (`context-engineering-agent`) already caps Tier 2 context at `< 2,000` tokens?
   - *Context / Why it matters:* `07-plan` §4.2 assumes `c ≈ 2,000` tokens/turn of growing replay history `H_t`, whereas `03-master-plan.md` §5 packs only differential UIA/OCR deltas (`≤ 1,100` tokens) and the last 3 compressed steps (`≤ 200` tokens). Also, `07-plan` does not specify which model/component performs the `C_s = 3,000` summarization—on a `15.4 GB` laptop, an extra LLM summarization call could add unwanted latency and RAM pressure.
   - **Resolution:** **Resolved.** **Drop quadratic history compaction** (`C_s = 3,000`); Agent 05's sliding window of the last 3 compressed steps (`<= 200` tokens) + differential UIA/OCR (`<= 1,050` tokens) keeps every turn `< 2,000` tokens with zero extra summarization calls.

4. **Question:** Which process (`.NET 11` OS Host or `Python 3.13` Cognitive Worker) owns the runtime harness loop, and what are the concrete Token-Bucket `(C, r)` rate-limit values?
   - *Context / Why it matters:* `07-plan` §4.1 leaves `(C, r)` and concurrency `W` as symbolic variables and §6 delegates parameter re-derivation to `harness-mathematics-expert` (an agent not in the 25-agent roster in `02-selected-agents-and-skills.md`). Additionally, `stopWhen(s_t)` comes from `.NET` low-level hooks (`< 50 ms` abort SLA) while `ILLMClient` lives in `Python`, so loop ownership directly dictates the IPC control flow.
   - **Resolution:** **Resolved.** **`.NET 11` (`Jarvis.Application`)** owns the outer `TaskSaga` state machine (`stopWhen(s_t)` kill switch, Tier 0, Policy Gate, `IActuator`), while **`Python 3.13` (`jarvis_worker`)** owns the Tier 2 LLM call loop + Token-Bucket `(C=5, r=1/s, W=1)` (`asyncio.Semaphore(1)`). Remove references to non-roster `harness-mathematics-expert`.
