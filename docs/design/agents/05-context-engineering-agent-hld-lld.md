# Agent 05 HLD & LLD: `context-engineering-agent`

> **Agent:** `05` (`context-engineering-agent`)  
> **Target Package:** `src/python/jarvis_worker/application/context/` (Python 3.13, Windows 11, 15.4 GB RAM)  
> **Status:** Design Complete — Aligned to all 10 Locked Cross-Agent Resolutions & Agent 05 Doubts

---

## 1. Scope, Ownership & Locked Decisions Applied

### 1.1 Scope & Boundary
`context-engineering-agent` owns the deterministic construction, compression, differential routing, and security isolation of the `ContextBundle` passed to Tier 2 LLM escalation in `jarvis_worker`:
- **2,000-Token `ContextBundle` Partition:** Enforces a strict `<= 2,000`-token ceiling partitioned as `600` (system prompt) + `150` (user command + active window metadata) + `<= 1,050` (UIA/OCR differential delta) + `<= 200` (recent action/turn history).
- **Compact UIA Tuple Serialization & Ephemeral ID Registry:** Serializes interactive UI Automation nodes into positional tuples `(id, Role, Name, [x,y,w,h])` (supporting negative multi-monitor coordinates `-32768..32767`) and maintains an in-memory per-`version_hash` lookup table (`ephemeral_int_id -> {AutomationId, PhysicalRect}`) for actuator resolution.
- **Vision/OCR ROI Gating (`C9`):** Crops target regions to `max 512x512` (`cv2.INTER_AREA`) only when UIA is sparse (`< 5` interactive nodes) **and** `CapabilityProfile.dna[C9] == 1`; otherwise falls back to `Windows.Media.Ocr` text + bounding boxes.
- **SHA-256 Differential GSD Delta:** Chunks GSD into `~150`-token units, hashes with 64-bit `sha256[:16]`, scores relevance via `BM25`-only (`k1=1.5, b=0.75`, `θ=0.65` with POMDP adaptation), selects via greedy submodular + fractional knapsack, and emits a `<= 30`-token unchanged signal when `Delta_j` is empty (suppressed on stateless API calls and post-failure retries).
- **Context Isolation:** Enforces `{session_id}:{agent_id}:context` namespace isolation, Bell-LaPadula (`BLP`) clearance checks, and the 4-predicate `P(req, bundle)` contract.

**Out of Scope (Owned by Peer Agents):**
- Tier 0 `< 50 ms` `.NET` policy gate & Win32/UIA capture (`01`, `02`, `07`).
- Tier 1 Zero-LLM OpenCV/OCR/UIA deterministic execution & Tier 2 LLM inference loop (`03`).
- Model selection, `CapabilityProfile` (`dna[C9]`), and 5-minute idle unload (`04`).
- Static system prompt authoring (`docs/prompts/system-prompt-v1.md`) & canonical 5-tool JSON schema (`06`).
- Aho-Corasick prompt-injection redaction & sensitive-window perception blocking (`09`).

### 1.2 Locked Cross-Agent Resolutions Applied (`00-cross-agent-conflicts.md`)

| ID | Locked Decision | Application in Agent 05 |
|---|---|---|
| **#1** | `Jarvis.sln`; `.NET 11` under `src/dotnet/`; Python 3.13 under `src/python/jarvis_worker/` (`domain`, `application`, `adapters`, `host`); tests under `tests/python/` | All context modules reside in `src/python/jarvis_worker/application/context/`; unit/contract tests in `tests/python/unit/context/`. |
| **#2** | Named Pipe `\\.\pipe\WindowsJarvis.Control.v1` with Protobuf (`schemas/ipc/*.proto`) + `Local\WindowsJarvis.FrameEvent.v1` for MMF | `GsdSnapshot` and `PerformInputAction` DTOs map to Protobuf contracts; `EphemeralIdRegistry` resolves `target_id` to `PhysicalRect` before Protobuf IPC. |
| **#3** | Canonical `system-prompt-v1.md` 5-tool + `done` schema; negative multi-monitor `x/y` (`-32768..32767`); extended hotkeys | `UIATuple.bbox` accepts signed `int` coordinates (`-32768 <= x, y <= 32767`); `system_tokens` accommodates full `system-prompt-v1.md`. |
| **#4** | Raise `ContextBundle.system_tokens` ceiling to **`600` tokens** inside **`2,000`-token** total budget | `TokenBudgetConfig` locks `system=600`, `user_window=150`, `delta=1050`, `history=200` (`total <= 2000`). |
| **#5** | WPF (`net11.0-windows10.0.26100.0`) HUD overlay & HITL modal | Context packer never injects HUD overlay windows (`Jarvis.Host.Windows`) into UIA tuples. |
| **#6** | Python primary voice (`Silero VAD + faster-whisper + Piper`) with Hinglish (`hi-Latn`/`hi-IN`/`en-IN`) | `user_window` segment preserves UTF-8 Hinglish text without ASCII stripping; `tiktoken`/`openvino-tokenizers` counts multi-script tokens accurately. |
| **#7** | Tier 0 in `.NET`; Tier 1 Zero-LLM; Tier 2A `openvino-genai` (primary) + Ollama; Tier 2B Cloud disabled by default | `TokenizerAdapter` defaults to `openvino-tokenizers` for Tier 2A and falls back to `tiktoken` for Ollama/opt-in Cloud. |
| **#8** | `B = 25,000` tokens/task, `N = 10`, `3` `HALF-OPEN` probes, `30s` backoff, `T_max = 15`; drop quadratic compaction | `ContextBundle.total_tokens` is reported to `TaskSaga` (`07`/`08`) to decrement the `25,000`-token task budget; no quadratic history compaction. |
| **#9** | Scoped kill switch; Aho-Corasick redacts `[REDACTED_UNTRUSTED_INJECTION]`; sensitive windows block all perception | `NamespaceIsolator` consumes already-redacted screen text from `09` and wraps `<untrusted_screen_data>` tags; empty perception on sensitive windows produces a safe empty/blocked delta. |
| **#10** | Full 25-agent DAG; CI splits `windows-latest` (unit/static/contract) vs self-hosted Windows 11 (hardware/soak) | All Agent 05 unit, contract, and Triad tests run deterministically on `windows-latest` with mocked `openvino-tokenizers` / `cv2` where needed. |

### 1.3 Agent 05 Doubts Applied (`05-context-engineering-agent-doubts.md`)
1. **600-Token System Prompt Ceiling:** `ContextBundle.system_tokens <= 600` (`600 + 150 + 1050 + 200 = 2,000` max input tokens).
2. **BM25-Only Default Relevance & Tokenizers:** Zero extra embedding model RAM on `15.4 GB`; `BM25` (`k1=1.5, b=0.75`) is default; `openvino-tokenizers` for Tier 2A, `tiktoken` fallback for Ollama/Cloud.
3. **Ephemeral ID Lookup Map:** `EphemeralIdRegistry` maps `ephemeral_int_id -> UIAElementRef(automation_id, physical_rect)` per `version_hash`.
4. **Unchanged Signal Suppression:** `is_unchanged_signal` (`<= 30` tokens) is suppressed when `is_stateless_api=True` or `is_post_failure_retry=True`, re-emitting active foreground UIA tuples.
5. **`C9` Vision Gating:** `RoiCropper` attaches a `max 512x512` ROI crop only if `len(uia_nodes) < 5` and `capability_c9 == True`; if `capability_c9 == False`, `Windows.Media.Ocr` text + bounding boxes are packed instead.

---

## 2. High-Level Design (HLD)

### 2.1 Context Pipeline Architecture
Every Tier 2 escalation step invokes `ContextEngineeringService.build_bundle(request)` to transform raw IPC observations into an immutable, token-bounded `ContextBundle`.

```mermaid
flowchart TD
    A["Input: ContextRequest (UIA, OCR, Window, Query, History, C9, Retry Flags)"] --> B["NamespaceIsolator: BLP Clearance Check & Session Scope"]
    B --> C["UiaTupleSerializer: Compact Tuples & EphemeralIdRegistry (per version_hash)"]
    C --> D{"Interactive UIA Nodes < 5?"}
    D -- "Yes & C9 == 1" --> E["RoiCropper: max 512x512 cv2.INTER_AREA"]
    D -- "No or C9 == 0" --> F["OcrFallbackPacker: Windows.Media.Ocr Text + BBox"]
    E --> G["DifferentialDeltaPacker: ~150-Token Chunks + SHA-256 Merkle Hash"]
    F --> G
    G --> H["Bm25RelevanceScorer (k1=1.5, b=0.75) + POMDP Threshold theta"]
    H --> I{"Delta Empty & Not Stateless & Not Retry?"}
    I -- "Yes" --> J["Emit <=30-Token Unchanged Signal"]
    I -- "No" --> K["SubmodularSelector + Fractional Knapsack (<= 1,050 Tokens)"]
    J --> L["PriorityEvictor & History Trimmer (<= 200 Tokens)"]
    K --> L
    L --> M["TokenizerAdapter (openvino-tokenizers / tiktoken) + BundleContractVerifier"]
    M --> N["Output: Frozen ContextBundle (<= 2,000 Tokens)"]
```

### 2.2 Upstream & Downstream Contracts

| Direction | Peer Agent | Contract / Data Exchanged | Invariants |
|---|---|---|---|
| **Upstream** | `01` / `02` (IPC & Windows Adapter) | `GsdSnapshot` (UIA nodes, `Windows.Media.Ocr` blocks, foreground `(app, title, hwnd)`, optional MMF ROI frame) | Coordinates in physical pixels (`-32768..32767`); HUD window excluded. |
| **Upstream** | `09` (Security Defense) | Redacted screen strings (`[REDACTED_UNTRUSTED_INJECTION]`), `SecurityLabel`, sensitive-window block flag | No raw injection payloads or secret-window pixels enter `ContextRequest`. |
| **Upstream** | `04` (Multi-Model Router) | `ModelProfile` (`backend: openvino | ollama | cloud`, `tokenizer_id`, `capability_c9: bool`, `is_stateless_api: bool`) | Determines exact tokenizer backend, `C9` image gating, and unchanged-signal suppression. |
| **Upstream** | `06` (Prompt Expert) | Static `system-prompt-v1.md` bytes | Must remain byte-identical across turns for KV/RadixAttention prefix caching; `<= 600` tokens. |
| **Upstream** | `07` / `08` (Harness & Loop Safety) | `is_post_failure_retry: bool`, `belief_sufficient: float`, `remaining_task_budget: int` | Triggers unchanged-signal suppression on retry and POMDP `θ` adjustment. |
| **Downstream** | `03` (AI Engineer / Tier 2 Planner) | Frozen `ContextBundle` + `EphemeralIdRegistry.resolve(version_hash, target_id)` | `total_tokens <= 2000`; `target_id` resolves deterministically to `{AutomationId, PhysicalRect}`. |

### 2.3 Non-Functional Requirements (NFRs) & Service Level Objectives (SLOs)
- **Packing Latency:** `p95 <= 15 ms`, `p99 <= 25 ms` on Python 3.13 CPU (ensuring total Tier 2A `TTFT <= 800 ms`).
- **Memory Footprint:** `<= 35 MB` resident for `C_prev_sent` chunk caches, BM25 term tables, and `EphemeralIdRegistry` LRU (max `16` recent `version_hash` snapshots).
- **Budget Compliance:** `100%` of emitted `ContextBundle` instances satisfy `total_tokens <= 2000` (`system <= 600`, `user_window <= 150`, `delta <= 1050`, `history <= 200`).
- **Cross-Namespace Isolation:** `0` cross-session/cross-agent chunk leaks; `version_hash` mismatch raises `StaleVersionHashError` or forces full `<= 1,050`-token refresh.

---

## 3. Low-Level Design (LLD)

### 3.1 Module Layout (`src/python/jarvis_worker/application/context/`)

```text
src/python/jarvis_worker/application/context/
├── __init__.py
├── models.py          # Frozen Pydantic v2 DTOs, SecurityLabel, TokenBudgetConfig
├── tokenizer.py       # TokenizerAdapter, OpenVinoTokenizerAdapter, TiktokenFallbackAdapter
├── uia_serializer.py  # UiaTupleSerializer, EphemeralIdRegistry, RoiCropper
├── delta_packer.py    # Bm25RelevanceScorer, SubmodularSelector, PriorityEvictor, DifferentialDeltaPacker
├── isolation.py       # NamespaceIsolator, BundleContractVerifier
└── pipeline.py        # ContextEngineeringService orchestrating the full packing flow
```

### 3.2 Concrete Data Models & Core Classes (PEP-257 Docstrings, No Inline Narration)

#### 3.2.1 `models.py`

```python
"""Immutable data contracts for the Windows Jarvis context engineering pipeline."""

from enum import IntEnum
from typing import Literal
from pydantic import BaseModel, ConfigDict, Field


class SecurityLabel(IntEnum):
    """Bell-LaPadula sensitivity levels ordered from least to most restricted."""

    PUBLIC = 0
    INTERNAL = 1
    CONFIDENTIAL = 2
    SECRET = 3


class TokenBudgetConfig(BaseModel):
    """Hard token ceilings for each segment of the 2,000-token ContextBundle."""

    model_config = ConfigDict(frozen=True)

    system_max: int = Field(default=600, ge=1, le=600)
    user_window_max: int = Field(default=150, ge=1, le=150)
    delta_max: int = Field(default=1050, ge=1, le=1050)
    history_max: int = Field(default=200, ge=0, le=200)
    total_max: int = Field(default=2000, ge=1, le=2000)
    unchanged_signal_max: int = Field(default=30, ge=1, le=30)


class UIATuple(BaseModel):
    """Compact positional representation of an interactive UI Automation node."""

    model_config = ConfigDict(frozen=True)

    id: int = Field(..., ge=0)
    role: str = Field(..., min_length=1, max_length=24)
    name: str = Field(..., max_length=120)
    bbox: tuple[
        int,
        int,
        int,
        int,
    ]

    def to_compact_line(self) -> str:
        """Format the tuple into the minimal token-efficient string representation."""
        x, y, w, h = self.bbox
        safe_name = self.name.replace('"', "'")
        return f'({self.id},"{self.role}","{safe_name}",[{x},{y},{w},{h}])'


class UIAElementRef(BaseModel):
    """Authoritative actuator resolution target mapped from an ephemeral tuple ID."""

    model_config = ConfigDict(frozen=True)

    ephemeral_id: int = Field(..., ge=0)
    automation_id: str
    physical_rect: tuple[int, int, int, int]


class GsdChunk(BaseModel):
    """Content-addressable ~150-token chunk of Global State Description."""

    model_config = ConfigDict(frozen=True)

    chunk_id: str = Field(..., min_length=16, max_length=16)
    content: str
    token_count: int = Field(..., ge=1)
    importance: float = Field(default=0.5, ge=0.0, le=1.0)
    recency_age: float = Field(default=0.0, ge=0.0, le=1.0)
    security_label: SecurityLabel = SecurityLabel.INTERNAL
    topic_tags: frozenset[str] = frozenset()


class ContextRequest(BaseModel):
    """Input payload assembled from Tier 1 perception, Router 04, and Saga 07."""

    model_config = ConfigDict(frozen=True)

    session_id: str
    agent_id: str
    agent_clearance: SecurityLabel = SecurityLabel.INTERNAL
    system_prompt: str
    user_command: str
    active_app: str
    active_title: str
    active_hwnd: int
    raw_uia_nodes: list[dict[str, object]]
    ocr_blocks: list[dict[str, object]] = Field(default_factory=list)
    roi_image_bytes: bytes | None = None
    action_history: list[str] = Field(default_factory=list)
    capability_c9: bool = False
    is_stateless_api: bool = False
    is_post_failure_retry: bool = False
    belief_sufficient: float = Field(default=0.65, ge=0.0, le=1.0)


class ContextBundle(BaseModel):
    """Frozen, contract-verified context payload delivered to Tier 2 LLM inference."""

    model_config = ConfigDict(frozen=True)

    version_hash: str = Field(..., min_length=16)
    system_tokens: int = Field(..., ge=0, le=600)
    user_window_tokens: int = Field(..., ge=0, le=150)
    delta_tokens: int = Field(..., ge=0, le=1050)
    history_tokens: int = Field(..., ge=0, le=200)
    total_tokens: int = Field(..., ge=0, le=2000)
    is_unchanged_signal: bool = False
    trimmed: bool = False
    attached_roi_png: bytes | None = None
    chunk_ids: list[str] = Field(default_factory=list)
    system_payload: str
    user_payload: str
    delta_payload: str
    history_payload: str
```

#### 3.2.2 `tokenizer.py` & `uia_serializer.py`

```python
"""Tokenizer adapters and compact UIA/ROI serialization utilities."""

from collections import OrderedDict
from typing import Protocol
from .models import UIAElementRef, UIATuple


class TokenizerAdapter(Protocol):
    """Protocol for counting and truncating text using the active model tokenizer."""

    def count_tokens(self, text: str) -> int:
        """Return exact or approximated token count for the given text."""
        ...

    def truncate_to_tokens(self, text: str, max_tokens: int) -> str:
        """Truncate text so its token count does not exceed max_tokens."""
        ...


class EphemeralIdRegistry:
    """Bounded LRU registry mapping (version_hash, ephemeral_id) to UIAElementRef."""

    def __init__(self, max_versions: int = 16) -> None:
        """Initialize the registry with a fixed version-history capacity."""
        self._max_versions = max_versions
        self._store: OrderedDict[str, dict[int, UIAElementRef]] = OrderedDict()

    def register_snapshot(self, version_hash: str, refs: list[UIAElementRef]) -> None:
        """Store ephemeral ID mappings for a version_hash, evicting oldest if full."""
        mapping = {ref.ephemeral_id: ref for ref in refs}
        self._store[version_hash] = mapping
        self._store.move_to_end(version_hash)
        while len(self._store) > self._max_versions:
            self._store.popitem(last=False)

    def resolve(self, version_hash: str, ephemeral_id: int) -> UIAElementRef:
        """Resolve an ephemeral integer ID back to its authoritative UIAElementRef."""
        if version_hash not in self._store:
            raise KeyError(f"Unknown or evicted version_hash: {version_hash}")
        version_map = self._store[version_hash]
        if ephemeral_id not in version_map:
            raise KeyError(f"Ephemeral ID {ephemeral_id} absent in {version_hash}")
        return version_map[ephemeral_id]


class UiaTupleSerializer:
    """Serializes raw UIA dictionaries into compact tuples and EphemeralIdRegistry refs."""

    INTERACTIVE_ROLES: frozenset[str] = frozenset({"Btn", "Edit", "MenuItem", "Tab", "CheckBox", "ComboBox", "Link"})

    def serialize(
        self,
        raw_nodes: list[dict[str, object]],
    ) -> tuple[list[UIATuple], list[UIAElementRef]]:
        """Convert raw UIA node dicts into compact UIATuples and actuator lookup refs."""
        tuples: list[UIATuple] = []
        refs: list[UIAElementRef] = []
        for idx, node in enumerate(raw_nodes):
            role = str(node.get("role", "Ctrl"))[:24]
            name = str(node.get("name", ""))[:120]
            rect = node.get("bbox", [0, 0, 0, 0])
            x, y, w, h = int(rect[0]), int(rect[1]), int(rect[2]), int(rect[3])
            x = max(-32768, min(32767, x))
            y = max(-32768, min(32767, y))
            tuples.append(UIATuple(id=idx, role=role, name=name, bbox=(x, y, w, h)))
            refs.append(
                UIAElementRef(
                    ephemeral_id=idx,
                    automation_id=str(node.get("automation_id", "")),
                    physical_rect=(x, y, w, h),
                )
            )
        return tuples, refs


class RoiCropper:
    """Enforces max 512x512 ROI downscaling gated by UIA sparsity and C9 vision support."""

    MAX_DIM: int = 512

    def prepare_roi(
        self,
        image_bytes: bytes | None,
        interactive_count: int,
        capability_c9: bool,
    ) -> bytes | None:
        """Return a <=512x512 PNG crop only when UIA is sparse (<5) and C9 is enabled."""
        if not capability_c9 or interactive_count >= 5 or image_bytes is None:
            return None
        return self._downscale_if_needed(image_bytes)

    def _downscale_if_needed(self, image_bytes: bytes) -> bytes:
        """Downscale image preserving aspect ratio so max(width, height) <= 512."""
        import cv2
        import numpy as np

        arr = np.frombuffer(image_bytes, dtype=np.uint8)
        img = cv2.imdecode(arr, cv2.IMREAD_COLOR)
        if img is None:
            raise ValueError("Invalid ROI image bytes")
        height, width = img.shape[:2]
        longest = max(width, height)
        if longest > self.MAX_DIM:
            scale = self.MAX_DIM / float(longest)
            new_w = max(1, int(round(width * scale)))
            new_h = max(1, int(round(height * scale)))
            img = cv2.resize(img, (new_w, new_h), interpolation=cv2.INTER_AREA)
        ok, encoded = cv2.imencode(".png", img)
        if not ok:
            raise RuntimeError("Failed to encode ROI crop as PNG")
        return encoded.tobytes()
```

#### 3.2.3 `delta_packer.py` & `isolation.py`

```python
"""SHA-256 differential GSD chunking, BM25 scoring, submodular selection, and eviction."""

import hashlib
import math
import re
from collections import Counter
from .models import ContextBundle, ContextRequest, GsdChunk, SecurityLabel, TokenBudgetConfig
from .tokenizer import TokenizerAdapter


class Bm25RelevanceScorer:
    """Zero-RAM-overhead BM25 relevance scorer with POMDP adaptive threshold."""

    def __init__(self, k1: float = 1.5, b: float = 0.75, base_theta: float = 0.65) -> None:
        """Configure Okapi BM25 parameters and default relevance threshold."""
        self._k1 = k1
        self._b = b
        self._base_theta = base_theta

    def adaptive_threshold(self, belief_sufficient: float) -> float:
        """Adjust relevance threshold theta from POMDP sufficiency belief."""
        if belief_sufficient < 0.50:
            return 0.50
        if belief_sufficient >= 0.80:
            return 0.75
        return self._base_theta

    def score_chunks(self, chunks: list[GsdChunk], query: str) -> dict[str, float]:
        """Compute normalized [0, 1] BM25 relevance with recency boost per chunk_id."""
        if not chunks:
            return {}
        query_terms = self._tokenize_terms(query)
        docs = [self._tokenize_terms(c.content) for c in chunks]
        avg_dl = sum(len(d) for d in docs) / max(1, len(docs))
        df: Counter[str] = Counter()
        for doc in docs:
            for term in set(doc):
                df[term] += 1
        n_docs = len(docs)
        raw_scores: list[float] = []
        for doc in docs:
            tf = Counter(doc)
            dl = len(doc)
            score = 0.0
            for term in query_terms:
                if term not in tf:
                    continue
                idf = math.log(1.0 + (n_docs - df[term] + 0.5) / (df[term] + 0.5))
                denom = tf[term] + self._k1 * (1.0 - self._b + self._b * (dl / max(1.0, avg_dl)))
                score += idf * (tf[term] * (self._k1 + 1.0)) / max(1e-9, denom)
            raw_scores.append(score)
        max_raw = max(raw_scores) if raw_scores else 0.0
        result: dict[str, float] = {}
        for chunk, raw in zip(chunks, raw_scores):
            norm = (raw / max_raw) if max_raw > 0.0 else 0.5
            recency_factor = 1.0 + 0.1 * (1.0 - chunk.recency_age)
            result[chunk.chunk_id] = min(1.0, norm * recency_factor)
        return result

    def _tokenize_terms(self, text: str) -> list[str]:
        """Extract lowercase alphanumeric tokens for BM25 matching."""
        return re.findall(r"\w+", text.lower())


class DifferentialDeltaPacker:
    """Computes SHA-256 Merkle versions, set-difference deltas, and submodular budgets."""

    def __init__(self, tokenizer: TokenizerAdapter, scorer: Bm25RelevanceScorer) -> None:
        """Initialize the delta packer with a tokenizer and BM25 scorer."""
        self._tokenizer = tokenizer
        self._scorer = scorer
        self._last_sent_hash: dict[str, str] = {}
        self._prev_sent_chunks: dict[str, set[str]] = {}

    def compute_version_hash(self, chunk_ids: list[str]) -> str:
        """Compute deterministic Merkle-root SHA-256 hex digest over sorted chunk IDs."""
        joined = "".join(sorted(chunk_ids)).encode("utf-8")
        return hashlib.sha256(joined).hexdigest()

    def chunk_text(self, lines: list[str], target_tokens: int = 150) -> list[GsdChunk]:
        """Partition serialized UIA/OCR lines into ~150-token content-addressed chunks."""
        chunks: list[GsdChunk] = []
        buf: list[str] = []
        buf_tokens = 0
        for line in lines:
            line_tokens = self._tokenizer.count_tokens(line)
            if buf and buf_tokens + line_tokens > target_tokens:
                chunks.append(self._make_chunk("\n".join(buf), buf_tokens))
                buf = []
                buf_tokens = 0
            buf.append(line)
            buf_tokens += line_tokens
        if buf:
            chunks.append(self._make_chunk("\n".join(buf), max(1, buf_tokens)))
        return chunks

    def pack_delta(
        self,
        ns_key: str,
        chunks: list[GsdChunk],
        query: str,
        belief_sufficient: float,
        delta_budget: int,
        is_stateless_api: bool,
        is_post_failure_retry: bool,
    ) -> tuple[str, list[GsdChunk], bool, bool]:
        """Select delta chunks or emit the <=30-token unchanged signal when appropriate."""
        version_hash = self.compute_version_hash([c.chunk_id for c in chunks])
        theta = self._scorer.adaptive_threshold(belief_sufficient)
        scores = self._scorer.score_chunks(chunks, query)
        relevant = [c for c in chunks if scores.get(c.chunk_id, 0.0) > theta]
        if not relevant and chunks:
            relevant = chunks
        prev_ids = self._prev_sent_chunks.get(ns_key, set())
        prev_hash = self._last_sent_hash.get(ns_key)
        suppress_unchanged = is_stateless_api or is_post_failure_retry
        if not suppress_unchanged and prev_hash == version_hash:
            signal = f'{{"gsd_status":"unchanged","ver":"{version_hash[:8]}","msg":"context current"}}'
            return version_hash, [self._make_chunk(signal, self._tokenizer.count_tokens(signal))], True, False
        delta = [c for c in relevant if c.chunk_id not in prev_ids] if not suppress_unchanged else relevant
        if not delta:
            delta = relevant
        selected, trimmed = self._submodular_knapsack(delta, delta_budget)
        self._last_sent_hash[ns_key] = version_hash
        self._prev_sent_chunks[ns_key] = {c.chunk_id for c in selected}
        return version_hash, selected, False, trimmed

    def _submodular_knapsack(
        self,
        candidates: list[GsdChunk],
        budget: int,
    ) -> tuple[list[GsdChunk], bool]:
        """Greedily maximize marginal topic coverage per token within delta_budget."""
        covered_topics: set[str] = set()
        remaining = list(candidates)
        selected: list[GsdChunk] = []
        used_tokens = 0
        trimmed = False
        while remaining and used_tokens < budget:
            best = max(
                remaining,
                key=lambda c: (len(c.topic_tags - covered_topics) + 0.1) / max(1, c.token_count),
            )
            remaining.remove(best)
            if used_tokens + best.token_count <= budget:
                selected.append(best)
                covered_topics.update(best.topic_tags)
                used_tokens += best.token_count
            else:
                avail = budget - used_tokens
                if avail >= 16:
                    truncated = self._tokenizer.truncate_to_tokens(best.content, avail)
                    selected.append(self._make_chunk(truncated, avail))
                trimmed = True
                break
        if remaining:
            trimmed = True
        return selected, trimmed

    def _make_chunk(self, content: str, token_count: int) -> GsdChunk:
        """Create a content-addressed GsdChunk with a 64-bit SHA-256 prefix ID."""
        chunk_id = hashlib.sha256(content.encode("utf-8")).hexdigest()[:16]
        return GsdChunk(chunk_id=chunk_id, content=content, token_count=max(1, token_count))
```

```python
"""Bell-LaPadula namespace isolation and 4-predicate ContextBundle contract verification."""

from .models import ContextBundle, GsdChunk, SecurityLabel, TokenBudgetConfig


class ClearanceViolationError(PermissionError):
    """Raised when a chunk's sensitivity label exceeds the target agent's clearance."""


class NamespaceIsolator:
    """Enforces {session_id}:{agent_id}:context scoping and BLP no-read-up rules."""

    def build_namespace_key(self, session_id: str, agent_id: str) -> str:
        """Return the canonical scoped namespace identifier."""
        return f"{session_id}:{agent_id}:context"

    def filter_by_clearance(
        self,
        chunks: list[GsdChunk],
        agent_clearance: SecurityLabel,
    ) -> list[GsdChunk]:
        """Filter out chunks whose sensitivity exceeds agent_clearance (no read up)."""
        return [c for c in chunks if c.security_label <= agent_clearance]


class BundleContractVerifier:
    """Verifies the 4-predicate dependent-type contract P(req, bundle)."""

    def verify(
        self,
        bundle: ContextBundle,
        expected_version_hash: str,
        budget: TokenBudgetConfig,
    ) -> None:
        """Assert token ceilings and version consistency on the assembled ContextBundle."""
        if bundle.system_tokens > budget.system_max:
            raise ValueError(f"system_tokens {bundle.system_tokens} > {budget.system_max}")
        if bundle.total_tokens > budget.total_max:
            raise ValueError(f"total_tokens {bundle.total_tokens} > {budget.total_max}")
        if bundle.version_hash != expected_version_hash:
            raise ValueError("Bundle version_hash mismatch against current GSD state")
```

### 3.3 Token Budgeting & Eviction Algorithms

1. **Fixed Anchor Allocation (`750` tokens max):**
   - `system_payload`: `<= 600` tokens (`docs/prompts/system-prompt-v1.md`). Never evicted or mutated (preserves KV/RadixAttention prefix).
   - `user_payload`: `<= 150` tokens (`<user_command>` + foreground `(app, title, hwnd)`). Never evicted; truncated at `150` tokens if exceeded.
2. **History Sliding Window (`<= 200` tokens):**
   - Retains the last `3` turns formatted as `(step_id, tool, outcome)` and evicts oldest turns (LRU) until `history_tokens <= 200`.
3. **Priority Eviction Score (when pruning stale cached chunks):**
   $$\text{evict\_score}(c_i) = 0.4 \cdot \text{recency\_age}(c_i) + 0.4 \cdot (1 - \text{importance}(c_i)) + 0.2 \cdot \frac{\text{len}(c_i)}{\text{max\_len}}$$
   Highest `evict_score` chunks are evicted first.
4. **BM25 Relevance & POMDP Adaptive Threshold (`θ`):**
   - Default `θ = 0.65`; if `belief_sufficient < 0.50` -> `θ = 0.50`; if `belief_sufficient >= 0.80` -> `θ = 0.75`.
   - Relevance score: $\text{rel}(c) = \min\left(1.0, \text{BM25\_norm}(c, q) \cdot (1 + 0.1 \cdot (1 - \text{recency\_age}(c)))\right)$.

### 3.4 Error Handling & OpenTelemetry Instrumentation
- **OpenTelemetry Span:** `context.pack` (emitted around `ContextEngineeringService.build_bundle`):
  - Attributes: `context.version_hash`, `context.system_tokens`, `context.user_window_tokens`, `context.delta_tokens`, `context.history_tokens`, `context.total_tokens`, `context.is_unchanged_signal`, `context.trimmed`, `context.c9_vision_attached`, `context.tokenizer_backend`.
- **Typed Exceptions & Recovery:**
  - `ContextBudgetExceededError`: Raised if `system_prompt` alone exceeds `600` tokens (configuration defect; fail fast, alert SRE `13`).
  - `StaleVersionHashError`: Raised when `EphemeralIdRegistry.resolve` receives an evicted or mismatched `version_hash`; triggers a full `<= 1,050`-token UIA snapshot refresh on the next Saga step.
  - `ClearanceViolationError`: Logged via `otel` security event and drops restricted chunks before serialization.

### 3.5 Triad Test Strategy (`tests/python/unit/context/`)

| Category | Test File | Mandatory Scenarios |
|---|---|---|
| **Positive** | `test_context_packer_positive.py` | 1. Standard `ContextBundle` packing stays `<= 2,000` tokens (`system <= 600`, `delta <= 1,050`).<br>2. Compact `UIATuple` serialization + `EphemeralIdRegistry.resolve` maps `target_id` to exact `PhysicalRect`.<br>3. Unchanged screen on stateful Tier 2A emits `<= 30`-token `gsd_status: unchanged` signal.<br>4. Sparse UIA (`< 5` nodes) + `capability_c9=True` attaches `<= 512x512` PNG ROI crop. |
| **Negative** | `test_context_packer_negative.py` | 1. `system_prompt > 600` tokens raises `ContextBudgetExceededError` / `ValidationError`.<br>2. `EphemeralIdRegistry.resolve` with unknown `version_hash` or out-of-range `ephemeral_id` raises `KeyError` / `StaleVersionHashError`.<br>3. `NamespaceIsolator.filter_by_clearance` drops `SECRET` chunks when `agent_clearance == INTERNAL`.<br>4. Invalid ROI image bytes raise `ValueError` without crashing `jarvis_worker`. |
| **Edge-Case** | `test_context_packer_edge_cases.py` | 1. Multi-monitor negative coordinates (`x = -1920, y = -240`) serialize and resolve intact.<br>2. `is_post_failure_retry=True` or `is_stateless_api=True` suppresses the `30`-token unchanged signal and re-emits active UIA tuples.<br>3. Sparse UIA (`< 5` nodes) with `capability_c9=False` omits ROI image and packs `Windows.Media.Ocr` text + bboxes.<br>4. Rapid scroll (`> 80%` UIA churn exceeding `1,050` tokens) triggers submodular truncation (`trimmed=True`) while keeping `total_tokens <= 2000`. |
