# IMPLEMENTATION.md — RTMX Implementation Guide

> Implementation guidance extracted from `PROTOCOL.md`.
> `PROTOCOL.md` remains the normative specification for wire format and protocol behaviour;
> this file describes how to build it (modules, data structures, APIs, defaults, and tests).

---

## 1. Module Breakdown

1. **Packet Codec (`rtmx-codec`)**: Serializer and cursor-based parser
   (`RTMX_MAGIC == 0xA5`, `0x0D` validation, `ChunkPayload` derivation from
   `datagramLength - headerBytesConsumed`), auth payload codec, constants, typed errors,
   and unit tests.
2. **Reassembler (`rtmx-reassembler`)**: `ChunkPool` partitioned by `SenderConnectionId`,
   out-of-order chunks, `evictionGraceMs` grace window, watermark eviction, reconnect reset,
   TTL/caps, non-blocking `MessageDropped` with `StaleWatermark` rate-limiting, and unit tests.
3. **Relay Server (`rtmx-relay`)**: Default UDP `47892` (overrideable), auth/idempotent retry
   handling, session registry, group/prefix index, `ReceiverConnectionId` rewrite, fan-out
   and broadcast.
4. **Client**: Configurable host/port and chunk size, `AUTH` retry loop, non-blocking send,
   `ReceiverConnectionId = 0x0000`, `PING` keepalive, and integration tests (auth, fan-out,
   broadcast, group prefix, grace-period completion, `MessageDropped` reasons, packet loss,
   bad magic, truncated packets).
5. **RTMX Admin (Tauri v2)**: System tray / menu bar, diagnostics fed by throttled snapshots
   from the relay core.

Keep `rtmx-codec` and `rtmx-reassembler` free of networking and UI dependencies so they stay
deterministically unit-testable (inject `nowMs` / `Tick(nowMs)`).

---

## 2. Codec Implementation Notes

- **Sequential cursor parse**: read the 8-byte fixed prefix, then read `SenderId` up to the
  first `0x0D`, then `ReceiverId` up to the next `0x0D`, then read the three 64-bit big-endian
  trailer fields. Derive `ChunkPayload` from `datagramLength - headerBytesConsumed`; there is
  no `ChunkLength` on the wire.
- Reject when `offset + 24 > datagramLength` after the two terminators, when either terminator
  is missing, when a field exceeds its protocol cap, or when an ID contains forbidden bytes
  (`0x0D`, `0x0A`, `//`, invalid UTF-8).
- Return explicit typed errors for codec/bounds failures. Never `panic!` or `unwrap()` on
  untrusted network bytes.
- For `TYPE_PACKET`, validate required non-empty payload and derive chunk bounds from
  `MessageLength` and the protocol chunking rules in `PROTOCOL.md` §5.

---

## 3. Relay & Client Implementation Notes

- Default listen port `47892` must stay configurable (CLI flag / environment variable /
  config file); never hardcode without override.
- Do not couple the UDP receive/relay loop with UI rendering, WebView IPC, string formatting,
  or disk I/O. Push throttled snapshots (e.g., every 250–500 ms) to the management UI.
- Deduplicate resolved target `ReceiverConnectionId`s per relayed datagram before fan-out.
- **Auth retry loop (Client)**: retry `TYPE_AUTH` on a short interval (e.g., 300–500 ms,
  capped attempts) to handle UDP loss.
- **Keepalive (Client)**: recommend periodic `PING` (e.g., every ~15 s) to keep NAT UDP
  mappings alive.
- **Chunk size (Client)**: expose a user-configurable chunk/fragment payload size, clamped
  with safe min/max bounds. Account for header + two `0x0D` terminators so datagrams stay
  within path MTU.
- `send()` must be non-blocking: no MTU probing stalls, no ACKs, no retries.

---

## 4. Reassembler Design

State is partitioned by `SenderConnectionId` and reset on auth/reconnect hooks to avoid stale
watermarks after connection-ID reuse.

- Per `SenderConnectionId`, track:
  - `completedWatermark`: highest completed `MessageId` (use `Option<u64>` or equivalent so
    `MessageId = 0` is accepted; no implicit zero sentinel)
  - `pools`: active/pending `ChunkPool` map keyed by `MessageId`, where each pool may carry an
    optional `graceDeadlineMs` once superseded
- Per `ChunkPool`: `messageLength`, chunk size, received chunks (deduplicated), buffered byte
  accounting, creation time, last activity time, `graceDeadlineMs`.

### 4.1 Tunable Parameters

| Parameter | Meaning | Suggested Default |
| :--- | :--- | :--- |
| `evictionGraceMs` | Grace window after a newer `MessageId` completes; `0` = immediate eviction | `100` (recommended range `50–200`) |
| `poolIdleTtlMs` | Idle timeout for incomplete pools (since last chunk activity) | `5000` |
| `maxPoolsPerConn` | Max pending pools per `SenderConnectionId` | `64` |
| `globalMemoryCapBytes` | Global cap over buffered chunk bytes across all connections | e.g. `8 MiB` |
| `maxMessageLength` | Hard bound matching protocol `RTMX_MAX_MESSAGE_LENGTH` | `16 MiB` |
| `staleWatermarkIntervalMs` | Per-connection rate-limit interval for `StaleWatermark` events; `0` = unlimited | `100` |
| `maxPendingEvents` | Bounded event queue capacity | `1024` |

Hard caps (`maxPoolsPerConn`, `globalMemoryCapBytes`) and `poolIdleTtlMs` **override**
`evictionGraceMs`.

### 4.2 On Receiving a Chunk

1. Validate bounds: `MessageLength` in `(0, maxMessageLength]`, chunk shape/offset, no overlap.
   On failure evict any existing pool for that `MessageId` and emit
   `MessageDropped(InvalidBounds)`.
2. If `pools` contains an active `ChunkPool` for `MessageId` (including one inside its grace
   deadline): allow insertion after bounds/dedup validation. Duplicate sequence numbers are
   ignored; conflicting chunk size/length is `InvalidBounds`.
3. Else if `MessageId <= completedWatermark` (when a watermark exists): drop immediately and
   emit `StaleWatermark` (rate-limited/sampled per connection).
4. Else: open a new `ChunkPool` for `MessageId` without blocking on incomplete older pools.
   Before opening, enforce `maxPoolsPerConn` and `globalMemoryCapBytes` by evicting the oldest
   pools and emitting `MemoryCap`.

Deriving chunk bounds: the first non-last chunk gives `chunkSize = payload.len()`; a last chunk
with `SequenceNumber = k > 0` determines `chunkSize = (MessageLength - payload.len()) / k`
(valid only if divisible and `chunkSize >= payload.len()`). `totalChunks = ceil(MessageLength / chunkSize)`.
An unfragmented single packet (`SequenceNumber = 0`, no fragment/last flags, payload length =
`MessageLength`) completes directly without pooling.

### 4.3 On Message Completion

1. Emit `OnReceived(senderId, senderConnectionId, messageId, fullPayload)`.
2. Advance `completedWatermark = max(completedWatermark, messageId)`.
3. For any pending `ChunkPool` with `MessageId < completedWatermark`:
   - If `evictionGraceMs > 0`, set/keep `graceDeadlineMs = min(existingOrNow + evictionGraceMs, ...)`
     so slightly delayed chunks can still finish (existing deadline is not extended).
   - If `evictionGraceMs == 0`, evict immediately and emit `MessageDropped(Superseded)`.

### 4.4 On Grace Expiry / TTL / Cap Eviction

- `tick(nowMs)` scans pools: TTL expiry takes precedence (`nowMs - lastActivityMs >= poolIdleTtlMs`
  → `TtlExpired`), then grace expiry (`nowMs >= graceDeadlineMs` → `Superseded`).
- Remove the pool, release its buffered bytes, and emit `MessageDropped` with the reason.
- `resetConnection(senderConnectionId, nowMs)` removes all pools for the connection, emits
  `SessionReset` per evicted pool, and clears `completedWatermark` and rate-limit state.

### 4.5 Diagnostics API

- Event signature (conceptual):
  `OnMessageDropped(senderId, senderConnectionId, messageId, reason, receivedChunks?, totalChunks?, ageMs?)`
- `DropReason` enum: `StaleWatermark`, `Superseded`, `TtlExpired`, `MemoryCap`, `InvalidBounds`,
  `SessionReset`.
- Must be **non-blocking**: enqueue to a bounded ring buffer / dispatch off the UDP receive loop;
  never mutate `completedWatermark` inside event callbacks.
- Rate-limit or sample `StaleWatermark` events; emit the other reasons per pool eviction. If the
  event queue is full, drop events and increment a suppressed/overflow counter rather than
  blocking.
- Application consumers of full-state callbacks must still enforce monotonic `stateVersion`
  checks so a late-completing older message cannot regress UI state.

---

## 5. Verification Checklist

- **Codec**: bad magic, missing `0x0D`, invalid ID chars (`0x0A`, `//`), invalid UTF-8,
  overlong IDs, truncated header, message-length cap, big-endian round-trip, auth payload
  codecs and malformed auth payloads.
- **Reassembler**: out-of-order completion, grace-period completion vs. expiry,
  `evictionGraceMs = 0`, TTL expiry, pool-count and memory caps, reconnect reset,
  `StaleWatermark` rate-limiting, invalid bounds, per-connection partitioning, bounded event
  queue.
- **Relay / Client integration**: auth retry, chunking, keepalive `PING`, fan-out, broadcast,
  group prefix, duplicate target suppression, packet loss and grace recovery, bad magic,
  truncated packets.
