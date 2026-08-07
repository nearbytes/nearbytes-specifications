# Identity distribution and visibility v1

Status: normative for `nearbytes-chat`, `nearbytes-engine`, `nearbytes-cli`, and
`nearbytes-app`.

This document specifies **who can read a profile's display name, and how it
gets there**. It governs the distribution and visibility of
`nb.identity.record.v1` and `nb.identity.snapshot.v1`; it does not redefine
their canonical JSON shapes (see `registry/protocol-registry.md`).

References: `sync-protocol-v1.md` (profile vs identity), `application/chat-v1.md`
(hub-scoped records).

## 0. Terms

A **profile** is a keypair. An **identity** is the social/display record signed
*by* a profile. A **hub** (a.k.a. volume) is a channel whose secret is shared by
its members.

> **The central fact.** Event payloads are encrypted with a symmetric key
> derived from the **channel** keypair, not the author's. Readability is
> therefore scoped to *whoever holds that channel's secret* — not to the author,
> and not to the world. A record in a profile's own channel is readable only by
> holders of that profile's secret (its own devices); the same record carried
> into a hub is readable by every member of that hub.

## 1. Visibility model

| Rule | Requirement |
|------|-------------|
| IDENT-01 | An identity record is **public within the channel that carries it** and opaque outside it. Implementations MUST NOT describe identity records as globally public, nor as private to the author. |
| IDENT-02 | A profile's own channel is the **canonical home** of its identity record. Implementations MUST write the record there when publishing. |
| IDENT-03 | Because friends do not hold a peer's profile secret, the canonical record alone is **not** readable by friends. Any feature that needs a name visible to non-siblings MUST distribute a snapshot per §2. |
| IDENT-04 | Distribution is **opt-in by channel membership**: publishing into a hub discloses the display name (and bio, if set) to every current and future member of that hub, including members who join later and replay history. Implementations MUST NOT present hub publication as private. |
| IDENT-05 | Identity records carry no confidentiality of their own. Implementations MUST NOT place secrets in `displayName` or `bio`. |

## 2. Distribution

| Rule | Requirement |
|------|-------------|
| IDENT-10 | On joining a hub, an implementation SHOULD publish the active profile's latest identity record into that hub as an `nb.identity.snapshot.v1` app record, so members can resolve the name without a separate publish step. |
| IDENT-11 | On publishing an identity, an implementation SHOULD refresh the snapshot in every hub the profile belongs to, so members are not left with a stale name. |
| IDENT-12 | A snapshot MUST carry `ref = { channel, eventHash }` pointing at the canonical event in the profile's **own** channel, and `ref.channel` MUST equal the record's `k`. |
| IDENT-13 | The snapshot and the record inside it MUST be signed by the **profile** keypair, never by the carrying channel's keypair. |
| IDENT-14 | Distribution MUST be best-effort with respect to the hub operation that triggered it: failing to announce an identity MUST NOT fail the join, the hub edit, or the canonical publish. |
| IDENT-16 | An implementation SHOULD publish an identity automatically when a profile joins a hub and has no published record yet, using the profile's local name as the display name. Being unnameable in a hub one has joined is a worse default than being named by the label the user already chose. |
| IDENT-16a | An auto-published record MUST use only a name the user supplied for that profile. An implementation MUST NOT derive a display name from the public key, the device, the account, or any other ambient source. |
| IDENT-16b | An explicit publication MUST override an auto-published record and MUST NOT be silently re-overwritten by one. Auto-publication applies only while no record exists for that profile. |
| IDENT-17 | Every shell MUST apply IDENT-10/11 over **the same set of hubs it actually joins**. Where a shell keeps its own registry of joined hubs separate from the parsed configuration, announcement MUST iterate the union of both; iterating only one silently announces to a subset, or to none, while reporting success. |
| IDENT-18 | Announcement MUST be reported honestly: an implementation MUST state which hubs received the snapshot, and MUST NOT report a bare success when the set was empty. |

> **Rationale (IDENT-17).** The two shells reach hubs differently: the desktop
> app joins through the engine, whose configuration is the single list, while
> the CLI registers volumes in a session store that is *not* the parsed config
> volume list. An implementation that publishes over the config list alone
> therefore works in one shell and silently reaches nobody in the other, with
> identical console output in both cases — the canonical record is written, so
> nothing appears to fail.

## 3. Verification (mandatory)

| Rule | Requirement |
|------|-------------|
| IDENT-20 | Every member of a hub holds that hub's secret, so a hub envelope proves only that *some member* wrote the event. The envelope signature and `payload.authorPublicKey` MUST be treated as **unauthenticated claims**. |
| IDENT-21 | A reader MUST verify the record's own profile-key signature (`verifyIdentityRecord`, or `verifyIdentitySnapshot`, which subsumes it) before attributing a display name to a profile. Structural parsing alone is NOT sufficient. |
| IDENT-22 | A record failing verification MUST NOT contribute a display name to any user-visible surface. Implementations SHOULD surface the rejection rather than silently discarding it. |
| IDENT-23 | Name resolution MUST key on the verified record's `k`, never on `payload.authorPublicKey`. |
| IDENT-24 | Where several verified records exist for one profile, the record with the greatest `ts` wins. |

> **Rationale (IDENT-20..23).** Without IDENT-21 any hub member can mint an
> event carrying somebody else's `authorPublicKey` and a display name of their
> choosing, and a reader that only parses will render it. Signature
> verification, keyed on `k`, is the sole barrier to name spoofing inside a
> hub; nothing about channel encryption provides it.

## 4. Non-goals

- No global identity directory, and no discovery of names outside channels the
  reader already belongs to.
- No key distribution: peers still exchange profile public keys out of band.
  An identity record names a key; it does not introduce one.
- No revocation. Superseding an identity means publishing a newer record
  (IDENT-24); readers holding channel history can still replay older names.
