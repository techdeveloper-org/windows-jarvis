# Agent 06 Doubts: `prompt-generation-expert`

> **Plan File:** [`06-prompt-generation-expert-plan.md`](../agents/06-prompt-generation-expert-plan.md)  
> **Status:** Resolved

1. **Question:** Which tool schema and JSON envelope is the single source of truth—[`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md) or `06-prompt-generation-expert-plan.md` §3?
   - *Context / Why it matters:* Breaking schema mismatches exist between the two files:
     - `open_app`: `args` + `wait_ms` (`system-prompt-v1.md`) vs `launch_args` (`06-plan`).
     - `click_element`: `target_id`, `button` (`"left"|"right"|"double"`), `x`, `y` (`system-prompt-v1.md`) vs `element_id`, `button` (`"left"|"right"|"middle"`), `click_type` (`"single"|"double"`), `fallback_coords: {x, y}` (`06-plan`).
     - `type_text`: `target_id`, `clear_first`, `submit_enter` (`system-prompt-v1.md`) vs `element_id`, `clear_existing`, `press_enter` (`06-plan`).
     - `hotkey`: 13 keys (`system-prompt-v1.md`) vs 23 keys adding `f4, c, v, x, z, a, s, r, l` (`06-plan`).
     - `wait_for_change`: `region`, `timeout_ms` (`500..15000`), `min_delta` (`system-prompt-v1.md`) vs `timeout_ms` (`200..10000`), `expected_condition` (`06-plan`).
     - `done`: `summary`, `success: bool` (`system-prompt-v1.md`) vs `status: "success"|"failed"|"needs_clarification"`, `summary` (`06-plan`).
     - Outer envelope: `{"tool", "args", "confidence", "reason"}` (`system-prompt-v1.md`) vs `reasoning` inside tool arguments/scratchpad (`06-plan`). Because `additionalProperties: false` is enforced, Agent 07's `V(args)` validator and Agent 02's actuator will reject calls if these aren't unified.
   - **Resolution:** **Resolved.** [`docs/prompts/system-prompt-v1.md`](../../prompts/system-prompt-v1.md) is the **single source of truth** (`open_app`, `click_element(target_id, button, x, y)`, `type_text(text, target_id, clear_first, submit_enter)`, `hotkey`, `wait_for_change`, `done(summary, success)`, outer `{"tool","args","confidence","reason"}`), with the extended 23-key `hotkey` enum merged in.

2. **Question:** Should `click_element.fallback_coords` allow negative `x` and `y` coordinates for multi-monitor setups?
   - *Context / Why it matters:* `06-plan` §3 sets `"minimum": 0` on both `x` and `y` (`0..15360`, `0..8640`). However, `03-orchestrated-master-plan.md` §2 normalizes to Windows physical screen pixels and `10-qa-testing-agent-plan.md` §3 explicitly tests negative monitor coordinates (`x = -1920`). A `minimum: 0` bound will cause Agent 07's schema validator to reject valid clicks on secondary monitors positioned left of or above the primary display.
   - **Resolution:** **Resolved.** Allow signed coordinates `x, y ∈ [-32768, 32767]` in `system-prompt-v1.md` (updated) and `06-plan`.

3. **Question:** What is the canonical XML tag name for untrusted screen observations: `<untrusted_screen_data>` or `<untrusted_screen_context>`?
   - *Context / Why it matters:* `system-prompt-v1.md` and `06-plan` §2 use `<untrusted_screen_data>` (with `turn="{t}"` in `06-plan`), while `03-orchestrated-master-plan.md` §9 and `09-security-defense-architect-plan.md` §3 use `<untrusted_screen_context source="uia_ocr" trust="untrusted">`. If Agent 05/09 inject one tag name while the system prompt warns against the other, delimiter isolation and injection tests will misalign.
   - **Resolution:** **Resolved.** Lock **`<untrusted_screen_data>`** (matching `system-prompt-v1.md`, with optional `source="uia_ocr" turn="{t}"` attributes) as the canonical XML tag across Agents 05, 06, and 09.

4. **Question:** Which exact local `3B–7B` model(s) are targeted for Tier 2, and should Tier 2 invoke tools via raw JSON text output or native API `tools` function-calling?
   - *Context / Why it matters:* `06-plan` §1.1 requires counting the `< 1,200`-token static prompt using the target model's native BPE tokenizer and reserving 25% of its context window, while `system-prompt-v1.md` asks for raw JSON text (`"Return strictly one JSON object"`) rather than native function-calling. Local Ollama/OpenVINO models vs optional cloud APIs handle structured JSON vs native tool-calling differently, which also affects where `reasoning` (`<= 30 words`) can live without violating `additionalProperties: false`.
   - **Resolution:** **Resolved.** Target **`openvino-genai` (`Qwen2.5-3B-Instruct-int4-ov` / `Phi-3.5-mini-instruct-int4-ov`)** using raw JSON text output matching the outer `{"tool","args","confidence","reason"}` envelope (`reason` replaces separate `reasoning` inside `args` so `additionalProperties: false` holds cleanly).
