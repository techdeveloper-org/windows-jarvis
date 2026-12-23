# Windows Jarvis — Context Engineering Agent Plan (`05-context-engineering-agent-plan.md`)

**Agent:** `context-engineering-agent`
**Skills Read & Cited:**
- `agents/context-engineering-agent/agent.md`
- `skills/context-window-optimization-core/SKILL.md`
- `skills/differential-context-routing-core/SKILL.md`
- `skills/multi-agent-context-isolation-core/SKILL.md`

**Target Environment:** Windows 11, Python 3.13, local 3B–7B `INT4`/OpenVINO models on 15.4 GB RAM.
**Scope Boundary:** `< 2,000`-token context partition, compact UIA tuple serialization, SHA-256 Differential GSD delta (`~150`-token chunks, hybrid `0.6*cos + 0.4*BM25`, `θ=0.65`, `30`-token unchanged signal), greedy submodular selection + priority eviction, `max 512x512` ROI crop rules, and namespace isolation. (Vision matching, guardrails, and model routing are out of scope and owned by `03` and `04`.)

---

## 1. Exact `< 2,000` Token Partition (`context-window-optimization-core` §1, M1)

To eliminate "lost in the middle" degradation and keep local 3B–7B OpenVINO `TTFT <= 800 ms` (linear KV-cache scaling `M_kv = 2 * n_layers * n_kv_heads * d_head * seq_len * batch * bytes`), hard-cap total input context at **`1,800` tokens** (`< 2,000` budget, reserving `200+` tokens for `ActionPlan` generation). All counts are measured with the target model's actual tokenizer.

| Segment | Hard Token Cap | Evictable | Policy |
|---|---|---|---|
| System Prompt | `350` tokens | **NEVER** | Protected anchor; byte-identical prefix for KV/RadixAttention cache hits |
| User Query + Active Window Meta | `150` tokens | **NEVER** | Protected anchor; current voice intent + foreground `(app, title, hwnd)` |
| Differential GSD Delta | `<= 1,100` tokens | Yes | SHA-256 delta chunks + compact UIA tuples; submodular + fractional knapsack |
| Recent Action/Turn History | `<= 200` tokens | Yes | Sliding window of last `3` steps (LRU); compressed `(step_id, tool, outcome)` |
| **Total Input Ceiling** | **`1,800` tokens** | — | Strictly `< 2,000` tokens (`200+` generation reserve) |

---

## 2. Compact UIA Tuple Serialization & `max 512x512` ROI Crop Rules

### 2.1 Compact UIA Tuple Format
Serialize each visible/interactive UI Automation node as a positional tuple:
```
(id, Role, Name, [x,y,w,h])
```
Example: `(14,"Btn","Save",[820,410,72,28])` (~12 tokens/element -> **3.75x** token reduction vs JSON dicts, fitting ~80 UIA nodes inside `1,100` tokens).

### 2.2 `max 512x512` ROI Crop Rules
1. Crop strictly to the active window or target ROI bounding box.
2. If `max(width, height) > 512`, downscale preserving aspect ratio so `max(new_w, new_h) == 512` using `cv2.INTER_AREA`.
3. Reject full-desktop raw screenshots from entering the LLM context bundle; attach ROI crop only when UIA tree is sparse (`< 5` interactive nodes).

---

## 3. SHA-256 Differential GSD Delta (`differential-context-routing-core` §1–§4, M5)

### 3.1 Chunking & Merkle-DAG Versioning (`multi-agent-context-isolation-core` §5, M5)
1. Partition GSD (UIA tree + app state + clipboard/doc snippets) into `~150`-token chunks `C_new`.
2. Compute content-addressable ID: `chunk_id = hashlib.sha256(canonical_bytes).hexdigest()[:16]` (64 bits).
3. Compute global state hash: `version_hash = sha256("".join(sorted(chunk_ids)))`.
4. Track `last_sent_hash[agent_id]` and `C_prev_sent[agent_id]`.

### 3.2 Hybrid Relevance Scoring & Threshold `θ = 0.65`
`rel_hybrid(c, t_j) = 0.6 * cos(embed(c), t_j) + 0.4 * BM25_norm(c, t_j)` (`k_1 = 1.5, b = 0.75`), with recency boost `rel = rel_hybrid * (1 + 0.1 * recency)`.
- **Default Relevance Threshold:** `θ = 0.65`.
- **POMDP Adaptive Adjustment (`differential-context-routing-core` M2):** If belief `b(sufficient) < 0.50` -> lower `θ` to `0.50`; if `>= 0.80` -> raise `θ` to `0.75`.

### 3.3 Hash Set Difference & `30`-Token Unchanged Signal
1. `C_relevant = {c in C_new : rel(c) > θ}` (`O(|C_new| * d)`).
2. `Delta_j = C_relevant \ C_prev_sent[agent_j]` (`O(|C_relevant| + |C_prev|)`).
3. **Empty Delta Handling:** If `Delta_j == empty` (and `version_hash == last_sent_hash[agent_j]`), emit a **`<= 30`-token unchanged signal**:
   `{"gsd_status":"unchanged","ver":"<version_hash[:8]>","msg":"context current"}`

---

## 4. Greedy Submodular Selection & Priority Eviction

- **Submodular Coverage (`(1 - 1/e)` bound) + Fractional Knapsack (`O(n log n)`):** When `Delta_j > 1,100` tokens, greedily select chunks maximizing marginal topic coverage per token `[F(S U {c}) - F(S)] / len(c)`, truncating the boundary chunk to remaining budget.
- **Priority Eviction:** `evict_score(c_i) = 0.4 * recency_age + 0.4 * (1 - importance) + 0.2 * (len / max_len)`. Deduplicate chunks with `cos(c_a, c_b) > 0.95`.

---

## 5. Namespace Isolation & Interface Contracts (`multi-agent-context-isolation-core` §1–§4, M1–M2)

- **Scoped Namespaces:** `{session_id}:{agent_id}:context` with immutable frozen snapshots.
- **Bell-LaPadula Lattice:** `public <= internal <= confidential <= secret` with tranquility (no read up, no write down).
- **Dependent-Type Contract `P(req, bundle)`:** Assert `total_tokens <= 1800`, `rel > θ`, `version_hash == current_gsd_hash()`, and `class(c) <= clear(agent_type)`. On violation, trim and set `trimmed = True`.
- **Leakage Prevention:** Namespace key scoping, `cos > 0.85` cross-namespace scan, and session-start purge.

---

## 6. Pydantic/Python Interfaces

```python
from pydantic import BaseModel, ConfigDict, Field

class UIATuple(BaseModel):
    model_config = ConfigDict(frozen=True)
    id: int
    role: str
    name: str
    bbox: tuple[int, int, int, int]  # [x, y, w, h]

class ContextBundle(BaseModel):
    model_config = ConfigDict(frozen=True)
    version_hash: str
    system_tokens: int = Field(..., le=350)
    user_window_tokens: int = Field(..., le=150)
    delta_tokens: int = Field(..., le=1100)
    history_tokens: int = Field(..., le=200)
    total_tokens: int = Field(..., lt=2000)
    is_unchanged_signal: bool = False
    trimmed: bool = False
    chunk_ids: list[str]
    payload: str
```

---

## 7. Edge Cases & Implementation Checklist

- **Edge Cases:**
  - Rapid UI scroll changing >80% of UIA `id`s: submodular selector prioritizes interactive/focused controls (`Btn`, `Edit`, `MenuItem`) over static `Text` labels.
  - Unchanged screen + new voice command: `Delta_j` emits the `30`-token unchanged signal while `user_window_tokens` carries the new `150`-token command.
  - Stale delta mismatch (`delta.old_version != agent.local_version_hash`): trigger full `<= 1,100`-token snapshot refresh.
- **Checklist:**
  - [ ] Implement exact tokenizer-backed `< 2,000` partition (`350 + 150 + <=1100 + <=200 = <=1800`).
  - [ ] Implement `UIATuple` compact serializer `(id, Role, Name, [x,y,w,h])` + `max 512x512` ROI cropper.
  - [ ] Implement `SHA-256` `~150`-token chunker + Merkle-DAG `version_hash` + `30`-token unchanged signal.
  - [ ] Implement hybrid scorer (`0.6*cos + 0.4*BM25`, `θ=0.65`) + POMDP belief updater.
  - [ ] Implement greedy submodular selector + fractional knapsack + priority eviction.
  - [ ] Implement `NamespaceIsolator` (BLP, `P(req, bundle)` 4-predicate check, `0.85` Type-2 scan, session purge).
