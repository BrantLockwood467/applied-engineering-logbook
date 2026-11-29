# Fintech Metered Billing: Separating Usage Evidence from Credential Authority at Settlement

Short answer: meter an explicitly defined customer operation, store accepted usage as durable events, and freeze a separate usage snapshot before creating its invoice. For a fintech service charging per completed account verification, the collection credential should only submit events for its assigned customer. Give snapshot creation and invoice issuance separate authority. A leaked collector must not be able to rewrite the evidence used to bill everyone else.

This is a proposed implementation, with illustrative identifiers and quantities. It is not a production benchmark. The useful experiment is an authorization test: enumerate what one credential can read, append, revise, and settle. Then measure how much application glue the first accepted event actually needs.

## What can one stolen credential actually change?

Start with permissions.

OWASP's Secrets Management Cheat Sheet discusses fine-grained access control, least privilege, rotation, revocation, and auditing [1]. Apply those principles to the billing data path. A collector needs permission to report a customer operation; that does not imply permission to read other customers' usage or issue an invoice. The distinction matters even if all three operations run inside the same application.

For the proposed account-verification meter, define a billable event as one completed verification result made available to the customer. Record the customer identity, stable operation identifier, meter definition version, occurrence time, acceptance time, and integer quantity. An internal retry is still the same operation. A fresh customer request is a separate operation only if the billing agreement defines it that way. This definition is a contract decision; the storage layer cannot infer it from request counts.

Here is the constraint that changes the design: an exposed collector can fabricate plausible events inside its permitted scope. Customer isolation contains the affected population, but it does not prove that a verification happened. For this design, accept submissions only from the service that owns the completed operation, and reconcile its accepted events against that service's operation records before settlement. A credential supplied by the customer would need a different trust model.

Do not confuse scope with truth.

## Where should metered billing architecture store usage snapshots and invoices?

Use an event store for accepted usage, a snapshot store for finalized aggregates, and an invoice store for issued billing documents. These are logical boundaries; they can begin as separate tables with distinct database roles. Three physical databases would add operational work without establishing useful isolation if the same credential could write to all of them.

The collector role may append to the event store through a validating service. It has no update or delete permission. A settlement role reads eligible events and creates snapshots. An issuer reads finalized snapshots and creates invoice records. Grant corrections a separate, audited path that appends adjustment evidence rather than quietly changing an issued period. Verify these restrictions using the actual database roles as well as application checks.

A snapshot should identify its customer, half-open billing interval, meter version, included event membership, total units, and reconciliation state. Keep the pricing agreement version alongside the snapshot reference used by the invoice. Store the issued document and its line items in the invoice boundary; a live counter is not sufficient evidence for reproducing an old bill. Exact retention periods require the applicable agreement and legal requirements, which this design does not prescribe.

For an illustrative period, suppose customer `cust_042` has 120 accepted one-unit verification events. Its snapshot contains 120 units and the membership needed to explain that total. A later accepted event does not silently turn that snapshot into 121. Route it through the documented late-event or adjustment policy. The quantity is example data, not an observed workload.

This costs storage and some settlement work. It buys a stable explanation for the invoice after counters, credentials, or meter definitions change.

## The smallest ingestion seam worth keeping

The following TypeScript example isolates collection from settlement. Authentication happens upstream: the service constructs `Principal` from verified credentials and never accepts it from the request body. The example deliberately delegates durable storage to one small interface. Its implementation must enforce a unique key on customer, meter version, and operation identifier, and must compare duplicate payloads inside the same atomic operation.

```ts
type Principal = Readonly<{ customerId: string }>;

type UsageEvent = Readonly<{
  customerId: string;
  operationId: string;
  meterVersion: "account-verification-v1";
  occurredAt: string;
  units: 1;
}>;

interface UsageStore {
  // Atomically insert, or compare the complete immutable payload.
  // Include the customer in the uniqueness boundary.
  appendOnce(event: UsageEvent): Promise<
    "accepted" | "duplicate" | "conflict"
  >;
}

async function acceptUsage(
  principal: Principal,
  body: unknown,
  store: UsageStore,
): Promise<"accepted" | "duplicate"> {
  if (typeof body !== "object" || body === null) {
    throw new Error("Invalid usage payload");
  }
  const input = body as Record<string, unknown>;
  if (
    typeof input.operationId !== "string" ||
    input.operationId.trim().length === 0 ||
    typeof input.occurredAt !== "string" ||
    !Number.isFinite(Date.parse(input.occurredAt))
  ) {
    throw new Error("Invalid operation or occurrence time");
  }

  const result = await store.appendOnce({
    customerId: principal.customerId,
    operationId: input.operationId,
    meterVersion: "account-verification-v1",
    occurredAt: new Date(input.occurredAt).toISOString(),
    units: 1,
  });
  if (result === "conflict") {
    throw new Error("Operation already exists with different evidence");
  }
  return result;
}
```

Notice the missing customer field in the accepted input contract. Identity comes from verified authority. The function also fixes the meter and quantity instead of letting a caller name an arbitrary billing category or submit negative usage. Production validation should additionally enforce the service's operation identifier format, allowed timestamp window, payload limits, and completed-operation evidence. A parseable date alone does not establish eligibility.

Keep the storage contract honest. Two simultaneous submissions must not both count. An identical retry should return the existing outcome; a changed timestamp under the same operation identifier should surface a conflict for investigation. After a timeout, retry with the original operation identifier because the caller may not know whether the first write committed. Avoid a fresh identifier per network attempt.

A small interface helps developer experience only if its semantics are explicit. Hiding deduplication behind a generic `save` method merely moves the hard part out of sight.

## Close the period with a testable cut

Occurrence time answers which period an operation belongs to. Acceptance time records when the billing system learned about it. Preserve both. At close, choose a durable acceptance watermark and include only reconciled events inside the occurrence interval and at or before that watermark. Persist the membership and watermark with the snapshot so that a rerun has a defined input set.

The watermark needs storage semantics. One possible implementation is a transactionally consistent read whose selected event identifiers are persisted with the aggregate. A timestamp sampled before an unconstrained query is not an equivalent guarantee: concurrent commits can change which events the query sees. Make finalization atomic, and give the customer-period snapshot a stable identity so competing close attempts cannot create two authoritative versions.

Test the boundary.

The acceptance suite should cover an identical retry, a conflicting duplicate, an event at the period's exclusive end, and an event accepted after the close watermark. Add a denied cross-customer submission and attempts by the collector to mutate a snapshot or issue an invoice. Expected results must include the stored evidence and unchanged totals, not just an error response. For issuance, persist a stable issuance key and reconcile uncertain downstream outcomes before trying again.

Benchmark separately: time to first durable accepted event, duplicate submission latency, and period-close duration at a declared event count. Record the runtime version, concurrency, storage configuration, and input distribution beside the results. No measurements are supplied here, so there is no latency promise. Keep setup friction measurable too: count required credentials and configuration fields before adding another abstraction.

## What to change at scale

Start with the permission boundaries and transactional guarantees intact. Add customer partitioning, asynchronous reconciliation, or precomputed aggregates when measured ingestion or close duration warrants them. Any aggregate used for settlement still needs a path back to its accepted events. Faster counters do not remove the evidence requirement.

During deployment, version the event contract before changing what counts as a completed verification. Keep old versions readable through settlement and correction. Track accepted events, duplicate attempts, payload conflicts, reconciliation gaps, and close duration by customer and meter version. Audit credential lifecycle actions without placing credential values in logs. Rotation and revocation should be exercised against the same scoped paths used in production, consistent with OWASP's lifecycle guidance [1].

There is a trade-off here: separate authority means more service identities and more permission tests. Keep configuration small by defining roles around collection, settlement, and issuance, then deriving customer scope from verified identity. For this fintech workflow, the decision rule is concrete: choose the design in which a collector can report its customer's operations while the evidence for finalized invoices remains under separate write authority.

## References

[1] OWASP Secrets Management Cheat Sheet. Source for the access-control, secret-lifecycle, and auditing principles. The event schema, storage boundaries, and test cases above are proposed engineering choices applying those principles.

## Further reading

- https://cheatsheetseries.owasp.org/cheatsheets/Secrets_Management_Cheat_Sheet.html
