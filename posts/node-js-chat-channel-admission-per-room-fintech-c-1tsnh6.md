# Node.js Chat Channel Admission per Room (Fintech Cursor Fan-Out Guarantees)

| Decision | One channel per room | One channel with filtering |
| --- | --- | --- |
| Recipient admission | Check room membership before joining and sending | Check room membership for each recipient before sending |
| Cursor pressure policy | Define a bounded queue for each recipient | Bound recipient queues after filtering |
| Choose this design when | Editor access follows room membership | One session needs several independently authorized room views |

Room channels make recipient admission easier to inspect; a shared channel puts more responsibility into the dispatch filter. **TL;DR: choose one channel per room for this fintech editor's team chat and collaborative cursors, with server authorization before fan-out.** Use a shared channel only when its server-side filter can enforce the same recipient checks. Neither channel naming nor a filter in the browser establishes permission.

The deciding question is what an admitted recipient may receive when cursor traffic outruns delivery. This note proposes a delivery contract and a small implementation sketch. Its numbers are test inputs, not benchmark results.

## What does one channel per room guarantee for chat?

Start with two separate promises: who is allowed to receive an update, and what happens to that update after admission. Mixing them produces a dangerously vague requirement like "reliable presence." For a fintech editor, define a room as an access scope around one shared document and its team discussion. A cursor event should disclose only the position and identity that the recipient is entitled to see in that document.

Permission comes first.

In the proposed room-channel design, the server checks membership when a session joins. It also checks current permission before dispatch. That second check matters when someone loses access while their connection stays open. A remembered subscription is useful routing state; treating it as permanent authorization would defeat revocation. A shared-channel implementation needs the same checks, with its recipient filter running before any restricted payload leaves the server. Hiding unauthorized events after receipt cannot satisfy this contract.

For this design, the admission decision and enqueue operation must have an explicit ordering relative to revocation. If an update was already admitted before removal, define whether it may drain from the queue. A stricter policy needs pending entries invalidated as well. Do not promise that removing a participant retracts bytes already delivered. Test the boundary you can actually enforce.

This is an application contract. The W3C WebRTC specification provides data-channel controls for ordering and retransmission; those controls do not define this editor's room membership rules. A transport setting cannot fill in an absent access policy.

## Decide freshness before promising delivery

For the cursor path, choose latest-position delivery: under pressure, replace a pending position from the same sender instead of replaying every intermediate movement. The trade-off is explicit. A recipient may miss positions, but it should not spend its recovery time watching an obsolete trail. Team chat needs a separate decision about persistence, acknowledgment, and replay; do not make a typed message disposable merely because it shares a room with cursor updates.

Keep those contracts separate.

For a WebRTC data channel, ordered delivery is the default. The specification exposes `ordered`, `maxPacketLifeTime`, and `maxRetransmits`; the two retransmission limits cannot both be supplied. These are transport controls, not receipts proving that an application rendered a cursor. If the implementation uses another transport, document its actual contract before borrowing these terms. The room-versus-filtering decision still belongs at the application layer.

A queue cap also needs a unit. In this proposal, a recipient may hold at most one pending position per admitted sender, with a separate byte budget enforced by the eventual transport adapter. The position count prevents a single sender from building a movement history. The byte budget addresses payload size. Neither one makes a disconnected client current; recovery should fetch an authorized current view and establish a fresh connection epoch before accepting new cursor sequences.

A concrete test can use 12 participants, each publishing 20 positions per second. Excluding self-delivery, that produces 2,640 proposed recipient deliveries per second before coalescing: 12 × 20 × 11. These are chosen workload inputs. They say nothing about achievable throughput. Run both channel designs against the same recipients and payloads, then compare the oldest pending position, queue bytes, and admission failures. Publish the environment with any results.

## Keep the admission path small enough to inspect

The following TypeScript sketch models one connection epoch. The server supplies authenticated sender identity and validated numeric positions. All membership changes and admissions run synchronously through this instance; introducing asynchronous permission lookups would require a new ordering design. The channel name is deliberately absent from the permission test. Either routing layout can call this code.

```ts
type Cursor = Readonly<{
  room: string;
  sender: string;
  seq: number;
  x: number;
  y: number;
}>;

class CursorAdmission {
  private members = new Map<string, Set<string>>();
  private pending = new Map<string, Map<string, Cursor>>();
  private lastSeq = new Map<string, Map<string, number>>();

  constructor(private readonly room: string) {}

  join(session: string, authenticatedUser: string): void {
    // Call only after the room access check succeeds.
    const sessions = this.members.get(authenticatedUser) ?? new Set<string>();
    sessions.add(session);
    this.members.set(authenticatedUser, sessions);
    if (!this.pending.has(session)) this.pending.set(session, new Map());
  }

  revoke(user: string): void {
    for (const session of this.members.get(user) ?? []) {
      this.pending.delete(session);
    }
    this.members.delete(user);
    for (const queue of this.pending.values()) queue.delete(user);
    // Keep sequence history until this connection epoch ends.
  }

  admit(event: Cursor): boolean {
    if (event.room !== this.room || !this.members.has(event.sender)) {
      return false;
    }
    const sequences = this.lastSeq.get(event.room) ?? new Map<string, number>();
    if (event.seq <= (sequences.get(event.sender) ?? -1)) return false;
    sequences.set(event.sender, event.seq);
    this.lastSeq.set(event.room, sequences);

    for (const [user, sessions] of this.members) {
      if (user === event.sender) continue;
      for (const session of sessions) {
        this.pending.get(session)?.set(event.sender, { ...event });
      }
    }
    return true;
  }

  take(session: string): Cursor[] {
    const queue = this.pending.get(session);
    if (!queue) return [];
    const events = [...queue.values()];
    queue.clear();
    return events;
  }
}
```

An accepted event here means positions entered eligible recipient queues. It does not mean delivery succeeded. The adapter still needs validated size limits, disconnect cleanup, a bounded send buffer, and a policy for values already taken from the queue when access changes. Do not add an `await` between the final access decision and transport admission without revisiting that race.

Sequence numbers have a boundary too. This sketch retains a sender's sequence history across revocation inside one epoch, so an old event cannot become fresh merely because the sender rejoins. A new connection epoch needs a new instance or an explicit epoch key. Sharing sequence state across unrelated connections without specifying that rule can suppress legitimate updates or accept delayed ones.

There is little configuration here on purpose. Keep room membership, cursor coalescing, and chat replay as explicit contracts before adding knobs for every queue behavior. A small interface helps only if its caller obligations are visible.

## When does the filtered stream earn its extra machinery?

The runner-up is useful when a single editor session displays several rooms at once and the application wants one subscription lifecycle for that combined view. In that proposed design, a server filter selects recipients using current permissions, then applies the same per-recipient pressure policy. Filtering by a room field supplied by an untrusted client is insufficient; bind both sender identity and allowed room scope at the server.

Demand evidence before choosing it. Benchmark time to the first authorized cursor, the latency distribution under fan-out, and recovery after a slow recipient reconnects. Include authorization checks and serialization in the measurement boundary. A filter that looks fast when every participant can see every room has not exercised the access pattern that makes this choice difficult.

Use a test matrix with two rooms, an unauthorized participant, a revoked participant, and one deliberately slow receiver. Assert that unauthorized recipients receive zero restricted events. Then assert the chosen queue bound and verify that a newer position replaces an older pending position from the same sender. Test chat separately against its own delivery contract. Those are proposed acceptance criteria, not reported test results.

Deployment deserves the same precision. If membership state spans processes, specify when a revocation becomes effective at every dispatch point and how stale instances are prevented from admitting events. A local permission map alone cannot establish that cross-process property. Log denied admissions and queue pressure using identifiers suitable for operational review; cursor coordinates and chat text do not belong in routine performance logs for this design.

Choose room channels when room membership is the natural access boundary. Choose a filtered stream when the combined view justifies the extra dispatch logic and the same tests pass. In either case, make revocation ordering and freshness under fan-out reviewable before debating connection counts.

## Sources

References:

- W3C, WebRTC 1.0, particularly data-channel creation and `RTCDataChannelInit`: https://www.w3.org/TR/webrtc/
