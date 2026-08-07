# Sync protocol tracing v1 (full-stack debug trace)

Status: normative for `nearbytes-sync` Impl. v0 and its debug consumers.

This spec governs **developer-facing, full-fidelity protocol tracing**: every
protocol message, in both directions, at every layer, with enough identity and
correlation metadata to reconstruct an association's entire life from the trace
alone.

It is deliberately distinct from `sync-observability-v1.md`:

| Concern | Spec | Consumer | Question answered |
|---|---|---|---|
| Operations telemetry | `sync-observability-v1.md` (OBS-xx) | operator, `nbf monitor`, daemon beacon | "is sync healthy, how fast, who is connected?" |
| Protocol tracing | **this spec** (TRACE-xx) | developer, debug cockpit | "what exactly was sent and received, and what did *not* arrive?" |

The OBS in-process event bus (OBS-30..33) is a **strict subset** of the trace
stream defined here: every `SyncEvent` MUST have a corresponding trace frame,
but most trace frames have no `SyncEvent` counterpart.

References: `sync-protocol-v1.md`, `sync-discovery-v1.md`, `sync-observability-v1.md`.

## 1. Activation, sinks, and module identity

| Rule | Requirement |
|------|-------------|
| TRACE-01 | Tracing MUST be off by default and MUST be activatable at runtime without restarting the sync engine. When off, emit sites MUST cost no more than a single boolean test — no string formatting, no object allocation. |
| TRACE-02 | Severity levels are exactly `error`, `warn`, `info`, `debug`, `trace` (most→least severe). Every frame MUST carry exactly one. |
| TRACE-03 | A consumer MUST be able to set a minimum level; frames below it MUST be suppressed at the emit site, before payload construction. |
| TRACE-04 | The trace sink MUST be installable **by reference** through the sync engine's start options, and MUST reach every layer via that reference. Implementations MUST NOT require a module-global singleton to be mutated in order to receive frames. |
| TRACE-05 | **Single-instance requirement.** All sync-engine code participating in one engine MUST resolve to exactly one instance of the tracing module. Implementations MUST expose a stable per-module-load identity (`moduleId`) on the sync handle. |
| TRACE-06 | A consumer that installs a sink MUST be able to verify TRACE-05 by comparing the `moduleId` of the module it configured against the `moduleId` reported by the live sync handle, and MUST fail loudly (throw) on mismatch rather than silently receiving no frames. |
| TRACE-07 | Enabling tracing MUST NOT alter protocol behaviour, message ordering, or timing beyond the cost of emission. A sink that throws MUST be caught and MUST NOT propagate into the wire path. |

> **Rationale (TRACE-04..06).** A module-global `enabled` flag combined with
> duplicated package copies produces a silent failure mode: lifecycle events
> delivered through live object references still arrive, while every
> global-gated wire frame is dropped, so the trace looks merely "quiet" rather
> than broken. Reference-passed sinks plus an asserted `moduleId` make this
> failure impossible to observe as silence.

## 2. Frame schema

| Rule | Requirement |
|------|-------------|
| TRACE-10 | Every emission MUST be a structured record. Implementations MUST NOT require consumers to parse human-readable strings to recover fields. |
| TRACE-11 | Every frame MUST carry: `at` (epoch ms), `layer`, `level`, `dir` (`out` \| `in` \| `local`), `msg`, and `data` (open key/value payload). |
| TRACE-12 | Every frame emitted after the remote identity is known MUST carry `remoteProfile` and `remoteInstance` (lower-case hex), and `localProfile` for the association's local side. Frames emitted before identity is established (discovery, dial) MUST carry whatever identity is known (e.g. the configured friend key being sought) and MUST NOT omit the field silently when it is available. |
| TRACE-13 | Every frame belonging to an association MUST carry a stable `assoc` id for that association, derived from the SYNC-06 triple `(local profile, remote profile, remote instance)`. |
| TRACE-14 | Frames MUST carry a monotonically increasing `seq` assigned at emission, so consumers can restore total order after transport or batching reordering. |
| TRACE-15 | `data` MUST carry the protocol-significant fields of the message it describes — counts, cursors, limits, object hashes, byte lengths, reason codes. Implementations MUST NOT summarise a message so far that the trace cannot distinguish two materially different messages of the same type. |
| TRACE-16 | `transport` MUST be present on transport, handshake, and session frames, using the label vocabulary of OBS-40..43. |

## 3. Layer coverage

| Rule | Requirement |
|------|-------------|
| TRACE-20 | Implementations MUST emit frames for **all** of the layers below. A layer with no emissions is a defect, not an implementation choice. |
| TRACE-21 | For every protocol message defined in `sync-protocol-v1.md`, implementations MUST emit one frame when it is **sent** (`dir: out`) and one when it is **received** (`dir: in`). Emitting only one side is non-conformant. |
| TRACE-22 | Rejections, timeouts, suppressions, and dedup decisions MUST be emitted with a machine-readable `reason` in `data` — a silently dropped message is non-conformant. |

Required layers and their minimum frame vocabulary:

| Layer | Frames (minimum) | Typical level |
|---|---|---|
| `config` | `friend-configured` (once per configured key, at start and on `reloadSync`), `profile-served` | info |
| `discovery` | `topic-join` (with topic hash), `topic-leave`, `mdns-announce`, `mdns-sighting`, `dht-lookup`, `dht-peer` | info / debug |
| `transport` | `dial-start`, `dial-ok`, `dial-fail` (+`reason`), `accept-inbound`, `close` | info / warn |
| `handshake` | `hello` (`out`/`in`), `hello-accepted`, `hello-rejected` (+`code` per SYNC-04/05, DISC-27) , `hello-timeout` | info / warn |
| `session` | `session-register`, `session-reject` (+`reason`), `session-replace`, `session-stall` (+`reason`), `session-close` | info / debug / warn |
| `anti-entropy` | `subscribe`, `delta` (+`cursor`,`limit`,`mode`), `have` (+`objects`,`more`,`nextCursor`,`fromCursor`,`hashes`), `want` (+`blocks`,`events`,`hashes`), `data` | debug |
| `block` | `block-stream-begin`, `block-sent`, `block-received`, `event-received`, `want-armed`, `want-satisfied`, `want-timeout` | debug / warn |

| Rule | Requirement |
|------|-------------|
| TRACE-23 | `discovery` frames MUST be emitted for configured friends that are never contacted, so a consumer can distinguish "no transport was ever attempted" from "attempted and failed". Absence of evidence MUST NOT be the only evidence of absence. |
| TRACE-24 | Object hashes carried in `have`/`want`/`data` frames MUST be included in `data` (full or consistently truncated with the truncation documented), so `want`↔`data` correlation (§4) is possible. |

## 4. Correlation

| Rule | Requirement |
|------|-------------|
| TRACE-30 | Frames that participate in a request/response pair MUST carry `corrId` and `corrKind` so consumers can pair them without heuristics. |
| TRACE-31 | Correlation keys are: `nonce` for `hello`; `cursor` for `delta`↔`have` (resume pages, per SYNC-21); `hash` for `want`↔`data` and for `have`-announced objects. |
| TRACE-32 | A consumer MUST be able to compute, from the frame stream alone, the set of **unmatched** requests — sent with no correlated response within a stated window. Implementations of debug UIs MUST surface this set as a first-class view. |
| TRACE-33 | When a response is matched, consumers SHOULD record elapsed time; implementations MAY populate `rttMs` at emission when the pairing is known in-engine. |

> **Rationale.** In anti-entropy the defect is almost always the message that
> never arrived. A flat chronological log makes the absent frame invisible;
> only explicit pairing surfaces it.

## 5. Invariant oracle

| Rule | Requirement |
|------|-------------|
| TRACE-40 | The trace stream MUST carry sufficient information to check the following normative rules at runtime, from frames alone, without engine introspection. |
| TRACE-41 | A conforming debug consumer SHOULD evaluate these continuously and flag violations inline, at `error` level, against the offending frames. |

Trace-checkable invariants (non-exhaustive):

| Rule checked | Violation condition observable in trace |
|---|---|
| SYNC-04 | `hello-accepted` whose `remoteProfile` ∉ (friends ∪ served) |
| SYNC-05 | two `hello` frames on one `assoc` with equal `sessionNonce` |
| SYNC-06 | two concurrently live `session-register` for one `(local, remote, remoteInstance)` triple without an intervening `session-close` |
| SYNC-14 | two `want-armed` for the same hash in flight simultaneously across associations sharing a log |
| SYNC-18 | `block-stream-begin` for a hash the sender never reported holding |
| SYNC-18a | a `want` for a hash the peer announced in a `have`, with no `data`/block arrival within a stated window |
| SYNC-18b | a locally-announced `have` hash later reported as missing when the peer wants it |

> **Rationale (SYNC-18a/b).** SYNC-18 lets a sender stay silent about a block
> it does not hold — absence is normal for a partial replica. It does **not**
> license silence about a block the sender *advertised*: `have(H)` is a
> promise, and an unanswered `want(H)` against that promise is a fault. A
> consumer that cannot tell the two apart either flags correct behaviour
> (every want to a partial replica ages into a warning) or hides the real one
> among them. Implementations MUST therefore make the announcing peer
> identifiable per hash, and SHOULD report the unanswered-promise case
> distinctly from the licensed-silence case.
| SYNC-21a | a `delta` request with no terminal `have` (`more: false`, matching `fromCursor`) |
| SYNC-21g | resume-walk pagination advancing on a push-hint `have` (no `fromCursor`) |
| DISC-27 | `hello` where `remoteProfile == localProfile` **and** `remoteInstance == localInstance` not rejected as loopback |

## 6. Trace artifact

| Rule | Requirement |
|------|-------------|
| TRACE-50 | Implementations MUST support exporting a captured trace as JSON Lines, one frame per line, using the field names of §2 verbatim. |
| TRACE-51 | An exported trace MUST be re-importable into the same consumer and MUST render identically to the live session that produced it (replay determinism). |
| TRACE-52 | Field names and level/layer vocabularies MUST be stable within a major spec version, so traces captured by one build remain readable by another. |
| TRACE-53 | Two traces captured on opposite sides of one association MUST be diffable by `corrId`, so a message present in one side's `out` frames and absent from the other side's `in` frames is mechanically identifiable. |

> **Rationale (TRACE-53).** A single process observes only its own side. The
> only way to attribute a lost message to sender, transport, or receiver is to
> compare both sides' traces; the schema must make that a join, not an
> investigation.

## 7. Buffering and cost

| Rule | Requirement |
|------|-------------|
| TRACE-60 | Emission MUST NOT block the wire path. Delivery to a remote consumer (IPC, socket) MUST be batched off the critical path. |
| TRACE-61 | In-process retention MUST be a bounded ring buffer; the bound MUST be stated by the implementation. Overflow MUST drop oldest frames and MUST make the drop observable (e.g. a `frames-dropped` counter), never silently truncate. |
| TRACE-62 | Consumers MAY coalesce bursts of like frames for display, but a coalesced row MUST retain the occurrence count and MUST NOT discard correlation-relevant payload (`corrId`, hashes) of the frames it represents. |

## 7a. Stated parameters for Impl. v0

Several rules above require the implementation to *state* a choice rather than
mandating one. For `nearbytes-sync` Impl. v0 and the `nearbytes-app` cockpit
those choices are:

| Rule | Parameter | Value |
|---|---|---|
| TRACE-13 | `assoc` id derivation | The SYNC-06 triple joined by `:` with each component truncated to its first 12 hex characters (`<local>:<remote>:<remoteInstance>`). Chosen over an opaque counter so an id read in one trace is recognisable in the other side's trace without a lookup table. |
| TRACE-24 | hash truncation in `data` | **None.** `have`/`want` frames carry full object hashes in `data.hashes`, and block frames the full hash in `data.hash`. Truncation is a *display* concern only; consumers MUST NOT rely on the rendered form. |
| TRACE-61 | in-process ring buffer bound | 2000 frames, oldest-dropped. The count of dropped frames is retained and surfaced in the UI; it is reset only by an explicit clear. |
| TRACE-62 | coalescing key | `layer + msg + dir + assoc`, within a 1 s window and only above a 5-frame threshold. Peer identity is part of the key so frames differing only by peer are never merged, and `config` frames are never coalesced at all. |

> **Rationale (TRACE-62 key).** An earlier implementation keyed coalescing on
> `layer + msg + dir` alone. The one-per-friend `friend-configured` frames all
> share that key and are emitted in the same millisecond, so three of four
> configured friends silently vanished from the friend table — the precise
> class of defect TRACE-23 exists to prevent. Identity must be part of any
> coalescing key.

## 8. Reference debug UI (non-normative)

A conforming cockpit is expected to provide, at minimum:

- **Friend status table** — per configured key: topic joined, mDNS sightings, DHT peers, dial attempts, session state, stall count. Directly answers "is this friend being contacted at all?" (TRACE-23).
- **Unmatched view** — outstanding requests with no response (TRACE-32).
- **Object inspector** — per object hash: announced-by, wanted-at, in-flight, arrived/timed-out, bytes, source.
- **Peer lane view** — two-column, time-proportional swimlanes so silent gaps are visually apparent.
- **Association state strip** — `discovering → dialing → handshaking → attached → resuming → live → stalled`, with time-in-state.
- **Journal progress** — local fetch cursor against remote max sequence, per direction (SYNC-19/22).
- **Invariant panel** — live violations per §5.
- **Export / import** — JSONL per §6, including two-sided diff.

Filtering, sorting, per-phase column sets, and saved views are expected but not
constrained by this spec.
