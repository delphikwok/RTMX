# RTMX — Real Time Message Exchange (v1.0)

> 繁體中文版（Traditional Chinese translation）：[`PROTOCOL.zh-Hant.md`](PROTOCOL.zh-Hant.md)
>
> Normative protocol specification. This document defines the wire format, packet
> semantics, and protocol behaviour only; implementation guidance is kept in
> `IMPLEMENTATION.md`.
>
> RTMX is designed for low-latency, non-blocking UDP delivery: **no Head-of-Line
> blocking**, **no ACK/retransmit stalls**, **grace-period watermark eviction**, and
> **non-blocking drop diagnostics**.
>
> Keywords **MUST**, **MUST NOT**, **SHOULD**, **SHOULD NOT**, and **MAY** are to be
> interpreted as described in RFC 2119.

---

## 1. Architecture & Routing Rules

### 1.1 Transport & Relay Model

- **Transport**: Pure UDP. The default listen port is **`47892`**. Implementations
  MUST allow the listen port to be overridden.
- **Stateless Relay**: The Server performs per-datagram validation, session lookup,
  header rewriting, and fan-out forwarding. It MUST NOT perform cross-packet
  `Message` reassembly and MUST NOT buffer retransmissions.
- Routing is limited to the three semantics in §1.3; no other routing rules engine
  is part of the protocol.

### 1.2 Identity & Multi-Connection

- `SenderId` and `ReceiverId` are UTF-8 strings with `/` as a hierarchical group
  delimiter and arbitrary depth (e.g., `TeamA/User1`, `Floor1/Room2/Node3`).
- An ID is a sequence of non-empty `/`-separated segments, at most
  `RTMX_MAX_ID_BYTES` bytes long (excluding the terminating `0x0D`).
  - `SenderId` MUST be non-empty.
  - `ReceiverId` MAY be empty (Global Broadcast) or MAY end with a single
    trailing `/` (Group Prefix Broadcast). Leading `/` and empty segments
    (including `//`) are forbidden in both IDs.
- The byte values `0x0D`, `0x0A`, and the substring `//` MUST NOT appear inside an ID.
- One `SenderId` MAY own **multiple active `ConnectionId` instances** simultaneously.
- `SenderConnectionId` (16-bit, Big-Endian) is assigned by the Server upon
  authentication; it is `0x0000` before authentication.
- `ReceiverConnectionId` (16-bit, Big-Endian) is initialized to `0x0000` by the
  sender; the Server rewrites it per target connection during relay.

### 1.3 Routing Semantics

1. **Global Broadcast**: Empty `ReceiverId` (wire representation: immediately
   terminated by `0x0D`). Fan-out to all active connections. Self-echo exclusion
   (skipping the sender's own connection) MAY be configured.
2. **Group Prefix Broadcast**: Trailing `/` (e.g., `TeamA/`, `TeamA/Sub/`). Fan-out
   to all active connections whose bound ID matches that exact prefix.
3. **Exact / Multi-Connection Fan-out**: Non-empty ID without trailing `/`
   (e.g., `TeamA/User1`). Fan-out to every active `ConnectionId` bound to that exact
   ID, using each connection's latest endpoint `(ip, port)`.

### 1.4 Deduplication & Partial Delivery

- A Server MUST deduplicate resolved target `ReceiverConnectionId`s per relayed
  datagram so that a connection never receives duplicate copies of a datagram.
- Partial delivery is expected in UDP. A `Message` MUST NOT fail or stall because
  one target connection drops a datagram.

### 1.5 Session Binding & Header Rewriting

- At login the Server binds `SenderConnectionId` to an authenticated `SenderId`.
- For every relayed datagram the Server MUST validate that `SenderConnectionId`
  matches the source endpoint's authenticated session; a mismatched claim MUST be
  rejected or overridden with the bound session value.
- Before forwarding, the Server MUST rewrite `ReceiverConnectionId` to the target
  connection's assigned ID (independently for each fan-out copy).
- A Server MUST reject or drop `TYPE_PACKET` datagrams that are not from an
  authenticated source.

---

## 2. Wire Format (Strict Big-Endian / Network Byte Order)

All multi-byte integer fields are encoded in Network Byte Order (Big-Endian).
There is no separate `ChunkLength` field on the wire: `ChunkPayload` is the
remainder of the UDP datagram after the header fields.

| Order | Field | Width / Encoding | Notes |
| :--- | :--- | :--- | :--- |
| 1 | `Magic` | 8-bit | Fixed `0xA5` (`10100101` binary); fast filtering only, not a security boundary |
| 2 | `Version` | 8-bit | Protocol version (`0x01` for RTMX v1.0) |
| 3 | `Flags` | 8-bit | Bitmask (see §3.2) |
| 4 | `Type` | 8-bit | Packet type enum (see §3.3) |
| 5 | `SenderConnectionId` | 16-bit, BE | Assigned by Server; `0x0000` before auth |
| 6 | `ReceiverConnectionId` | 16-bit, BE | `0x0000` from Client; Server overwrites per relayed target |
| 7 | `SenderId` | UTF-8 + `0x0D` | CR-terminated; see §1.2 for validity rules |
| 8 | `ReceiverId` | UTF-8 + `0x0D` | `0x0D` alone = Global Broadcast; trailing `/` = Group Prefix |
| 9 | `MessageId` | 64-bit, BE | Shared across chunks of one `Message`; see §5.1 |
| 10 | `MessageLength` | 64-bit, BE | Total byte length of the full `Message` |
| 11 | `SequenceNumber` | 64-bit, BE | 0-based chunk sequence index within the `Message` |
| 12 | `ChunkPayload` | Variable | Remainder of the datagram after the two `0x0D` terminators and the 24-byte trailer |

### 2.1 Datagram Validation

A datagram that violates any rule below is malformed and MUST be rejected or dropped
without side effects:

- `Magic` is not `0xA5`, or the datagram is too short to contain the 8-byte fixed
  prefix.
- `Version` is not `0x01`.
- Either `SenderId` or `ReceiverId` is missing its `0x0D` terminator.
- Either ID exceeds `RTMX_MAX_ID_BYTES`, is not valid UTF-8, contains `0x0A` or `//`,
  or violates the ID form in §1.2.
- Fewer than 24 bytes remain after the second `0x0D` terminator for
  `MessageId`, `MessageLength`, and `SequenceNumber`.
- `MessageLength` exceeds `RTMX_MAX_MESSAGE_LENGTH`.
- For `TYPE_PACKET`: `MessageLength` is `0`, `ChunkPayload` is empty, or
  `len(ChunkPayload) > MessageLength`. For control packets, zero-length payload MAY
  be valid.
- `Type` is not a defined packet type (§3.3); a receiver MUST drop unrecognised types.
- Reserved flag bits (bits 5–7) MUST be `0` on send and MUST be ignored on receive for
  forward compatibility.
- Receiver-side sanity check: a receiver MUST drop a relayed datagram whose
  `ReceiverConnectionId` is non-zero and does not match its own assigned connection ID.

---

## 3. Constants & Control Packet Rules

### 3.1 Network & Header Constants

| Constant | Value | Meaning |
| :--- | :--- | :--- |
| `RTMX_DEFAULT_UDP_PORT` | `47892` | Default UDP listen port (overridable) |
| `RTMX_MAGIC` | `0xA5` | Fixed 8-bit magic |
| `RTMX_VERSION_1` | `0x01` | RTMX v1.0 protocol version |
| `RTMX_MAX_ID_BYTES` | `255` | Maximum `SenderId` / `ReceiverId` byte length, excluding the `0x0D` terminator |
| `RTMX_MAX_MESSAGE_LENGTH` | `16777216` (16 MiB) | Hard maximum `MessageLength` in bytes |
| `RTMX_MAX_CREDENTIAL_BYTES` | `512` | Maximum `CredentialLen` in `TYPE_AUTH` |

### 3.2 Flags (8-bit bitmask)

| Flag | Value | Meaning |
| :--- | :--- | :--- |
| `FLAG_NONE` | `0x00` | No flags |
| `FLAG_FRAGMENT` | `0x01` | Bit 0: message split across multiple chunks |
| `FLAG_LAST_CHUNK` | `0x02` | Bit 1: final chunk of a fragmented message |
| `FLAG_CONTROL` | `0x04` | Bit 2: control packet |
| `FLAG_COMPRESSED` | `0x08` | Bit 3: payload compressed |
| `FLAG_HIGH_PRIO` | `0x10` | Bit 4: priority / low-latency hint |
| Bits 5–7 | — | Reserved: `0` on send, ignored on receive |

### 3.3 Type (8-bit enum)

| Type | Value | Meaning |
| :--- | :--- | :--- |
| `TYPE_AUTH` | `0x01` | Client -> Server authentication request |
| `TYPE_AUTH_OK` | `0x02` | Server -> Client authentication success |
| `TYPE_AUTH_FAIL` | `0x03` | Server -> Client authentication failure |
| `TYPE_PACKET` | `0x10` | Data message (possibly a fragment) |
| `TYPE_PING` | `0x20` | Keepalive / liveness probe |
| `TYPE_PONG` | `0x21` | Keepalive reply |
| `TYPE_ACK` | `0x30` | Optional / reserved |
| `TYPE_ERROR` | `0x7F` | Error notification |

### 3.4 Control Conventions

- Control packets MUST set `FLAG_CONTROL` in `Flags`.
- `MessageId`, `MessageLength`, and `SequenceNumber` MUST be `0` in control packets
  unless correlation is explicitly defined for that control packet type.
- A Server MUST reject or drop `TYPE_PACKET` from unauthenticated sources (before
  `TYPE_AUTH_OK`).

---

## 4. Login / Authentication Packet Specification

All auth packets reuse the standard header with `FLAG_CONTROL` set, `ReceiverId = 0x0D`
(empty), and `MessageId = MessageLength = SequenceNumber = 0`.

### 4.1 `TYPE_AUTH` (Client -> Server)

- `SenderConnectionId`: `0x0000`
- `ReceiverConnectionId`: `0x0000`
- `SenderId`: login identity path (UTF-8 + `0x0D`, valid per §1.2)
- `ChunkPayload`:
  - `AuthMode` (8-bit): `0x00` dev/anonymous, `0x01` token/session key,
    `0x02` credential hash. `0x00` SHOULD be disabled in production.
  - `NonceOrTimestamp` (64-bit, BE): optional replay guard
  - `CredentialLen` (16-bit, BE): byte length of `CredentialBytes`; MUST NOT exceed
    `RTMX_MAX_CREDENTIAL_BYTES` (`512`)
  - `CredentialBytes` (`CredentialLen` bytes): UTF-8 token or digest

### 4.2 `TYPE_AUTH_OK` (Server -> Client)

- `SenderConnectionId`: newly assigned 16-bit connection ID. On multi-connection login,
  existing connections of the same `SenderId` MUST NOT be evicted.
- `ReceiverConnectionId`: `0x0000`
- `SenderId`: Server-normalized identity path (UTF-8 + `0x0D`)
- `ChunkPayload` (optional): `LeaseTtlSec` (32-bit, BE) followed by optional
  reconnect/announcement data. An absent payload is valid; a non-empty payload shorter
  than 4 bytes is malformed.

### 4.3 `TYPE_AUTH_FAIL` (Server -> Client)

- `SenderConnectionId`: `0x0000`
- `ReceiverConnectionId`: `0x0000`
- `SenderId`: echoed ID or empty (`0x0D`)
- `ChunkPayload`:
  - `ErrorCode` (16-bit, BE):

    | ErrorCode | Meaning |
    | :--- | :--- |
    | `0x0001` | Invalid credential |
    | `0x0002` | Rejected ID / group |
    | `0x0003` | Malformed ID |
    | `0x0004` | Connection limit reached |

  - `Reason` (UTF-8 remainder, optional)

### 4.4 Auth Reliability

- Because UDP may drop packets, the Client MUST retry `TYPE_AUTH` until it receives
  `TYPE_AUTH_OK` or `TYPE_AUTH_FAIL`, or a local attempt limit is reached.
- The Server MUST return an idempotent `TYPE_AUTH_OK` for a duplicate `TYPE_AUTH` from
  the same `(ip, port)` with matching credentials, rather than allocating a new
  connection ID.

---

## 5. Chunking & Transmission Semantics

### 5.1 Message Identity & Chunking

- `MessageId` is a 64-bit unsigned value, shared by all chunks of one `Message` and
  strictly monotonically increasing per `SenderConnectionId` within a session.
  `MessageId = 0` is a valid value and MUST NOT be treated as "unset".
- A sender MAY choose the chunk payload size `C` per message. Within one fragmented
  `Message`, `C` is constant and is the payload length of every non-last chunk.
- `SequenceNumber` is the 0-based index of the chunk: `0, 1, ..., totalChunks - 1`.
  The byte offset of a chunk in the full `Message` is `SequenceNumber * C`.
- `totalChunks = ceil(MessageLength / C)`. Every non-last chunk carries exactly `C`
  bytes; the last chunk carries `MessageLength - (totalChunks - 1) * C` bytes, which is
  in `1..=C`. The concatenation of chunks in sequence order MUST reconstruct exactly
  `MessageLength` bytes.
- **Unfragmented message**: `FLAG_FRAGMENT` and `FLAG_LAST_CHUNK` are clear,
  `SequenceNumber = 0`, and `len(ChunkPayload) = MessageLength`.
- **Fragmented message**: `FLAG_FRAGMENT` is set on every chunk; the final chunk also
  sets `FLAG_LAST_CHUNK` and has `SequenceNumber = totalChunks - 1`. A single-chunk
  fragmented message (both flags set, `SequenceNumber = 0`, payload length =
  `MessageLength`) is valid.
- Every chunk of a `Message` MUST use the same `MessageLength` and consistent `C`;
  a chunk whose payload length, sequence number, or offset conflicts with these rules
  is out of bounds (`InvalidBounds`, see §6.4).

### 5.2 Low-Latency Transmission Model

- A sender MUST choose `C` so that the resulting UDP datagram (header + both `0x0D`
  terminators + payload) fits the path MTU / configured datagram limit.
- Transmission is fire-and-forget: there are NO ACKs, retransmissions, or
  retransmission stalls, and a sender MUST NOT block waiting on network feedback or
  MTU probing.
- A Client MAY send periodic `TYPE_PING` keepalives to keep NAT UDP mappings alive.
- The sender initializes `ReceiverConnectionId` to `0x0000`; the Server rewrites it
  per target (§1.5).

---

## 6. Receiver Reassembly, Grace-Period Eviction & Diagnostics

### 6.1 Partitioning & Watermark

- Reassembly state MUST be partitioned by `SenderConnectionId`.
- On reconnect/re-authentication, state for that `SenderConnectionId` MUST be reset so
  stale watermarks do not leak across connection-ID reuse.
- Each `SenderConnectionId` tracks `completedWatermark`: the highest completed
  `MessageId` for that connection. Before any message completes, no watermark exists
  (it is not implicitly `0`); the first completion sets it.

### 6.2 Pending Message Buffers

- Each connection has a set of active/pending message buffers keyed by `MessageId`.
  A buffer records the chunks received so far and MAY carry a grace deadline once it
  has been superseded by a newer completed message.
- On receiving a chunk for `MessageId`:
  1. If a buffer already exists for `MessageId` (including one inside its grace
     window): accept the chunk after bounds and deduplication validation.
     Duplicate chunks are ignored; conflicting chunk size/length is `InvalidBounds`.
  2. Else if a watermark exists and `MessageId <= completedWatermark`: drop the chunk
     immediately and classify it as `StaleWatermark`.
  3. Else: open a new pending buffer for `MessageId` without blocking on any
     incomplete older buffer.
- Out-of-order and interleaved messages MUST be supported: chunk arrival order within
  a `Message` is arbitrary, and messages from the same connection MAY complete out of
  `MessageId` order.

### 6.3 Completion & Eviction Rules

- **On Message completion** (all chunks present and reconstructing exactly
  `MessageLength` bytes):
  1. Deliver the complete `Message` to the application together with its
     `senderId`, `senderConnectionId`, `messageId`, and `fullPayload`.
  2. Advance `completedWatermark = max(completedWatermark, messageId)`.
  3. For every pending buffer with `MessageId < completedWatermark`:
     - If the grace window is greater than zero, mark it as superseded with a grace
       deadline of the current time plus the window; an already-set deadline is kept
       (not extended).
     - If the grace window is zero, evict it immediately as `Superseded`.
- **Grace expiry**: when the current time reaches a superseded buffer's grace
  deadline, evict the buffer as `Superseded`.
- **Idle TTL**: an incomplete buffer whose idle time (since its last accepted chunk)
  reaches the configured idle TTL MUST be evicted as `TtlExpired`.
- **Hard caps**: the per-connection pending-buffer count cap and the global memory cap
  over buffered bytes MUST be enforced by evicting buffers as `MemoryCap`. These caps
  and the idle TTL override the grace window.
- A message may still complete during its grace window; a late-completing older
  message is delivered and does not regress `completedWatermark` (which remains the
  higher value).
- On buffer eviction, the buffer MUST be removed and a `MessageDropped` diagnostic with
  the corresponding reason MUST be produced.

### 6.4 Drop Reasons

| Reason | Meaning |
| :--- | :--- |
| `StaleWatermark` | Chunk arrived for `MessageId <= completedWatermark` with no active/graced buffer |
| `Superseded` | Pending buffer evicted after a newer `MessageId` completed and the grace window expired (or was zero) |
| `TtlExpired` | Incomplete buffer exceeded the idle TTL |
| `MemoryCap` | Buffer evicted early due to the per-connection pending-buffer cap or global memory cap |
| `InvalidBounds` | Malformed `SequenceNumber`, `MessageLength`, chunk size, or chunk offset |
| `SessionReset` | Buffer cleared due to reconnect / re-authentication |

### 6.5 Diagnostics (`MessageDropped`)

- A receiver MUST provide a `MessageDropped` diagnostic carrying at least:
  `senderId`, `senderConnectionId`, `messageId`, `reason`, and optionally
  `receivedChunks`, `totalChunks`, and `ageMs`.
- Diagnostic delivery MUST be **non-blocking** and MUST NOT mutate
  `completedWatermark` or otherwise alter reassembly state.
- `StaleWatermark` diagnostics MUST be rate-limited or sampled per connection to avoid
  event storms under heavy loss. `Superseded`, `TtlExpired`, `MemoryCap`,
  `InvalidBounds`, and `SessionReset` MUST be emitted per buffer eviction.
- Diagnostic buffering MUST be bounded; overflow MAY drop diagnostics rather than
  block the receive path.

### 6.6 Application Callback Contract

- RTMX has no built-in protocol `return` value. Application-level callbacks deliver
  full state snapshots guarded by a monotonically increasing `stateVersion`.
- Application consumers MUST enforce monotonic `stateVersion` checks so that a
  late-completing older message cannot regress UI or application state.
