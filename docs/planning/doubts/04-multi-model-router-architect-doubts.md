# Agent 04 Doubts: `multi-model-router-architect`

> **Plan File:** [`04-multi-model-router-architect-plan.md`](../agents/04-multi-model-router-architect-plan.md)  
> **Status:** Resolved

1. **Question:** Should **Tier 1** in `FrugalCascadeRouter` (`04` §1) be strictly **Zero-LLM** (UIA + WinRT OCR + OpenCV confidence), or an actual `0.5B–1.5B INT4` small language model?
   - *Context / Why it matters:* `README.md`, `01`, and `03-orchestrated-master-plan.md` explicitly define Tier 1 as `50–300 ms, Zero LLM` (`IUIAutomation + Windows.Media.Ocr + OpenCV`), but `04` §1 defines Tier 1 as `[Tier 1: Lightweight Local Router / Small Model] (e.g., 0.5B–1.5B INT4 or classifier)`. Loading a `0.5B–1.5B` LLM in Tier 1 breaks the zero-LLM promise and eats into the `15.4 GB` RAM budget alongside `faster-whisper` and the Tier 2 3B–7B model.
   - **Resolution:** **Resolved.** Tier 1 is **strictly Zero-LLM** (UIA + WinRT OCR + OpenCV confidence). Do not load a `0.5B–1.5B` LLM in Tier 1.

2. **Question:** Which exact local inference runtime (**Ollama** HTTP server vs **in-process `openvino-genai`**) and default 3B–7B `INT4` model ID should be targeted for **Tier 2A** on Intel Arc iGPU?
   - *Context / Why it matters:* `04` §1 mentions `INT4/OpenVINO on Intel Arc iGPU` while `README.md` mentions `local Ollama`. Ollama runs as a separate daemon with its own memory footprint and REST API, whereas `openvino-genai` runs inside Python. Both `03` (`Tier2Client`) and `05` (exact tokenizer counting) depend on this choice.
   - **Resolution:** **Resolved.** Use **`openvino-genai` (`2026.5.0`, verified installed on host) on Intel Arc iGPU** as the primary Tier 2A runtime (with `Qwen2.5-3B-Instruct-int4-ov` or `Phi-3.5-mini-instruct-int4-ov` default), and support **Ollama (`0.40.25`, installed on host)** as an optional local HTTP adapter.

3. **Question:** Should **Tier 2B (Cloud API)** remain **hard-disabled by default** even when `CB[local] == OPEN` or Intel Arc iGPU memory exceeds `85%`, unless the user explicitly enables cloud fallback?
   - *Context / Why it matters:* `04` §4 and §7 state that when `CB[local] == OPEN` or shared iGPU memory `> 85%`, the router *"route[s] to optional Cloud API (if authorized)"*. To uphold `README.md`'s privacy-first guarantee (*"stay on your Windows machine by default"*), we must confirm that `CB[local] == OPEN` falls back to `human_fallback` whenever cloud opt-in is false, rather than silently sending screen context to the cloud.
   - **Resolution:** **Resolved.** Yes—Tier 2B Cloud API is **hard-disabled by default**. When `CB[local] == OPEN` or iGPU memory `> 85%`, route to `human_fallback` unless the user has explicitly opted in and stored an API key in Windows Credential Manager.

4. **Question:** What static fallback value should `τ*` use at cold-start (before held-out desktop traces exist), and should **10% Shadow-Mode SPRT** (`04` §5) be disabled by default on `15.4 GB` laptops?
   - *Context / Why it matters:* `04` §3 computes `τ*` via bisection over historical traces, and §5 mirrors `10%` of requests to a shadow model `M_B`. On Day 1 there are no calibration traces, and running a shadow 3B–7B model on `15.4 GB` RAM risks OOM/thrashing.
   - **Resolution:** **Resolved.** Use static cold-start threshold **`τ* = 0.70`** (until `>= 50` held-out traces exist), and **disable 10% Shadow-Mode SPRT by default** on `15.4 GB` laptops (opt-in flag for eval benchmarking only).

5. **Question:** What is the memory-unload / lifecycle policy for the local Tier 2A 3B–7B model (`~4.5–5.5 GB`) when the user hasn't triggered Tier 2 for several minutes?
   - *Context / Why it matters:* `01` §1.2 notes that loading the Tier 2 model spikes Python memory to `~4.5–5.5 GB`. On a `15.4 GB` Windows 11 laptop, keeping a 5 GB model pinned indefinitely will starve the user's browser/IDE, whereas unloading it after idle time impacts `TTFT <= 800 ms` on the next rare Tier 2 call.
   - **Resolution:** **Resolved.** Auto-unload the Tier 2A model after **`5 minutes` of inactivity** (or immediately if free system RAM `< 2.0 GB` per Agent 13 hysteresis), accepting a one-time cold-load on the next rare Tier 2 call.
