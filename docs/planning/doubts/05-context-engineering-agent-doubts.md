# Agent 05 Doubts: `context-engineering-agent`

> **Plan File:** [`05-context-engineering-agent-plan.md`](../agents/05-context-engineering-agent-plan.md)  
> **Status:** Resolved

1. **Question:** How should the **System Prompt token budget conflict** between `05-context-engineering-agent-plan.md` (`350 tokens` max) and `03-orchestrated-master-plan.md` §6 (`< 1,200 tokens` for `docs/prompts/system-prompt-v1.md`) be reconciled?
   - *Context / Why it matters:* `05` §6 enforces `system_tokens: int = Field(..., le=350)` inside a `1,800`-token ceiling. If `system-prompt-v1.md` plus the 5-tool JSON catalog exceeds `350` tokens (likely `600–1,100` tokens), `ContextBundle` validation will fail on every single Tier 2 request. We need to either raise `system_tokens` (e.g., to `800–1,200` and adjust `delta_tokens` / `2,000`-token cap) or compress `system-prompt-v1.md` to `<= 350` tokens.
   - **Resolution:** **Resolved.** Raise `ContextBundle.system_tokens` ceiling to **`600 tokens`** (matching `system-prompt-v1.md`'s ~450 tokens) inside the **`2,000`-token** total budget (`600` system + `150` user/meta + `1,050` delta UIA/OCR + `200` history).

2. **Question:** Which lightweight local embedder and tokenizer should `05` use for `cos(embed(c), t_j)` and exact token counting without blowing the `15.4 GB` RAM or `< 800 ms` TTFT budget?
   - *Context / Why it matters:* `05` §1 requires *"measured with the target model's actual tokenizer"*, and §3.2 requires dense embeddings `embed(c)`. If Tier 2B uses a Cloud API (no local tokenizer) or Ollama (no raw tokenizer exposed), or if loading an embedding model adds RAM/latency, `05` needs an approved fallback (e.g., `tiktoken`/HF tokenizer approximation + `BM25`-only in Phase 4).
   - **Resolution:** **Resolved.** Use **`BM25`-only relevance scoring** by default (zero extra embedding model RAM on `15.4 GB`), and use `openvino-tokenizers` (installed on host) for Tier 2A or `tiktoken` approximation for Ollama/Cloud APIs.

3. **Question:** How does an ephemeral integer `UIATuple.id` (e.g., `(14,"Btn","Save",[820,410,72,28])` in `05` §2.1) map back to a live UIA element or `click_element(target_id)` in `.NET` (`02`)?
   - *Context / Why it matters:* `01` §3.1 defines `UiElementNode.ElementId` as `string`, `05` §2.1 uses an integer `id: int` in tuples to save tokens, and `03-orchestrated-master-plan.md` §6 uses `click_element(target_id, ...)`. Without an explicit per-`version_hash` lookup table (`ephemeral_id -> PhysicalRect / AutomationId`) shared with the actuator, `target_id` returned by the LLM cannot be clicked.
   - **Resolution:** **Resolved.** Maintain an in-memory per-`version_hash` map (`ephemeral_int_id -> {AutomationId, PhysicalRect}`) in `jarvis_worker`, resolving `target_id` to `PhysicalRect` before sending `PerformInputAction` over Protobuf IPC to `.NET`.

4. **Question:** Should the `30`-token `"UI state unchanged"` signal (`05` §3.3) be suppressed on **stateless API calls** and **post-failure retries**?
   - *Context / Why it matters:* When an action fails verification (`absdiff < 0.5%`), the UI state *is* unchanged (`Delta_j == empty`). If the LLM call is stateless (e.g., fresh request per step or cloud API without persistent KV cache) and receives only `{"gsd_status":"unchanged"}` without the active UIA tuples, it will have no element IDs or coordinates to retry with.
   - **Resolution:** **Resolved.** Suppress the `30`-token `"UI state unchanged"` shorthand on **stateless API calls** and **post-failure retries**; re-emit the active foreground UIA tuples so the planner has valid `target_id`/coords.

5. **Question:** How should `05` §2.2 handle the `max 512x512` ROI image crop when the active Tier 2 model selected by `04` is **text-only** (`CapabilityProfile.dna[C9] == 0`)?
   - *Context / Why it matters:* `05` §2.2 attaches a `512×512` ROI image whenever the UIA tree has `< 5` interactive nodes. Many local 3B–7B `INT4` models are text-only and will reject image payloads unless `05` checks `C9` capability from `04` and falls back to `Windows.Media.Ocr` text + coordinates.
   - **Resolution:** **Resolved.** Check `CapabilityProfile.dna[C9]` from Agent 04 before attaching any `512×512` ROI crop; if `C9 == 0` (text-only), omit the image and attach `Windows.Media.Ocr` text + bounding boxes instead.
