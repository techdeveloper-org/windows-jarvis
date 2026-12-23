# Agent 01 Doubts: `solution-architect`

> **Plan File:** [`01-solution-architect-plan.md`](../agents/01-solution-architect-plan.md)  
> **Status:** Resolved

1. **Question:** Which single wire serialization format should be locked for the Named Pipe (`\\.\pipe\WindowsJarvis.Control.v1`) — **Protobuf** (`.proto` codegen) or **MessagePack**?
   - *Context / Why it matters:* `01-solution-architect-plan.md` (§4.1, §8 Step 4) leaves both open (`MessagePack (or Protobuf via .proto contract)`). `Jarvis.Adapters.Ipc` (.NET 11) and `jarvis_worker/adapters/ipc/` (Python 3.13) must share one contract before Step 4 can start; Protobuf enforces `reserved` field numbers for schema evolution, while MessagePack requires manual C#/Python DTO parity.
   - **Resolution:** **Resolved.** Lock **Protobuf** (`.proto` in `schemas/ipc/`) as the single wire contract over `\\.\pipe\WindowsJarvis.Control.v1`, generating both C# (`Google.Protobuf` / `Grpc.Tools`) and Python (`protobuf`) DTOs.

2. **Question:** Should MMF frame-readiness notifications use a dedicated named `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) or `ScreenFrameReady` messages over the Named Pipe?
   - *Context / Why it matters:* §4.2 lists both as `or`. Sending high-frequency frame-ready signals over the same Named Pipe as control RPCs (`PerformInputAction`, `QueryUiTree`) risks head-of-line blocking, whereas `EventWaitHandle` isolates frame pacing from command/event traffic.
   - **Resolution:** **Resolved.** Use a dedicated named `EventWaitHandle` (`Local\WindowsJarvis.FrameEvent.v1`) for MMF frame-readiness notifications to eliminate head-of-line blocking on the control Named Pipe.

3. **Question:** Which process owns **Tier 0** deterministic command matching (`ResolveIntentUseCase`) — `.NET 11` (`Jarvis.Application`) or `Python 3.13` (`jarvis_worker/application/`)?
   - *Context / Why it matters:* §2.2 places `Routing & Reasoning Context` in `Python 3.13 Worker`, and §3.3 puts `Tier 0/1/2 routing` in `jarvis_worker/application/`. Yet §7 claims that if the Python worker crashes, *"Tier 0 remains 100% operational"*, and §3.3 also puts `ResolveIntentUseCase` in `Jarvis.Application` (.NET). If Tier 0 lives in Python, a Python crash breaks Tier 0 and adds IPC overhead to the `< 15 ms` p50 target.
   - **Resolution:** **Resolved.** **`.NET 11` (`Jarvis.Application`)** owns Tier 0 (`ResolveIntentUseCase` deterministic fast path) so Tier 0 runs in `< 15 ms` with zero IPC hop and stays 100% operational if Python restarts.

4. **Question:** How should `Local\WindowsJarvis.FrameRing.v1` handle monitors or virtual desktops larger than 4K (`3840 × 2160 × 4 B`)?
   - *Context / Why it matters:* §1.2 and §4.2 hardcode 4 slots capped at `33,554,432` bytes (`4K BGRA max`, `~128–132.7 MB`). If a user runs a 5K/ultrawide monitor or full virtual-desktop DXGI capture across multiple monitors, a single frame will exceed `SlotCapacityBytes` unless capture is scoped per-monitor/per-window or downscaled before writing to the ring.
   - **Resolution:** **Resolved.** Scope DXGI/WGC capture to the **foreground monitor or active window** (`<= 4K` / `33.5 MB` slot cap) and include virtual-screen `(offset_x, offset_y, dpi_scale)` metadata in the MMF header; downscale only if a single monitor exceeds 4K.

5. **Question:** How are `Jarvis.Domain` (C#) and `jarvis_worker/domain/` (Python) kept in sync without cross-process DTO drift?
   - *Context / Why it matters:* `01` §3.1 defines `ScreenPoint(int PhysicalX, int PhysicalY)` in C# (allowing negative multi-monitor coordinates), while `03-ai-engineer-plan.md` §4 defines `ActionStep` in Python with `ge=0, le=7680` (rejecting negative coordinates). A single source-of-truth schema (e.g., `.proto` or JSON Schema) is needed before both sides write domain models.
   - **Resolution:** **Resolved.** `schemas/ipc/*.proto` is the single source of truth for cross-process DTOs (with signed `int32` coordinates for multi-monitor negative `x/y`). `Jarvis.Domain` and `jarvis_worker/domain` map from generated Protobuf types at the IPC adapter boundary.
