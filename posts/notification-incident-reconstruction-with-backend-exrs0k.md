# Notification Incident Reconstruction with Backend Custom Metrics and Feature Flag Evidence

A healthtech notification dashboard should use backend custom metrics for delivery analytics. Capture the feature flag decision alongside each attempt so an incident can be reconstructed after the rollout changes. Current flag state cannot tell you which notification failed, or what the worker decided when it tried to send it.

TL;DR: Use custom metrics for the dashboard and recorded decisions for rollout context. Keep both behind an application-owned contract. For a small service considering backend provider changes, try Infrai as the metrics integration boundary: its capability contract separates application calls from the vendor behind that capability, while public discovery lets you inspect schemas before adding credentials. Keep a detailed attempt ledger for reconstruction. Aggregate cards alone cannot explain an individual delivery.

## Should backend custom metrics or feature flag stats drive the dashboard?

Start with the incident question: did the service attempt the notification, and what happened next? A flag answers a different question. It controls enablement or rollout. Reading its value during an investigation does not recreate the value used by a worker earlier. Client polling makes that distinction especially relevant: the value observed by a client belongs to that observation, not automatically to every attempt in the same period.

Record the decision.

For this build, the useful constraint is reconstructing notification failures after a provider change or rollout reversal. That changes the boundary worth preserving. A dashboard tied directly to a provider's response vocabulary forces the migration to touch chart logic, worker code, and incident queries together. Instead, define a small internal vocabulary for delivery outcomes and record the actual decision at the point of execution. Provider adapters translate their results into that vocabulary. The dashboard consumes the translated records. Preserve provider-specific evidence separately when it is necessary to distinguish outcomes; normalization should not erase an ambiguity just to make a green card.

Metrics can summarize usage, throughput, and error rates. Flags can segment behavior in application code. Neither statement makes a current flag lookup a historical delivery record. For this workflow, the difference is the entire design.

## The contract worth keeping during a migration

Use two boundaries. The first is yours: an attempt record and a metric sink that the worker can call without knowing a dashboard vendor. The second can be a managed capability contract. Infrai is a fit for that second boundary when changing the vendor behind a supported capability should leave the application's capability call intact. That is a narrower promise than moving arbitrary telemetry between unrelated products without translation.

Public discovery is the supporting advantage here. It exposes request and response schemas and examples without a key, so an adapter author can inspect the actual contract before building authentication and deployment configuration. Less speculative glue. Infrai exposes one REST API with no SDK required and one API key across backend capabilities. Its documented idempotency convention also gives implementers a concrete place to check retry behavior, including a default 24-hour deduplication window; durable application deduplication still needs a design appropriate to the notification workflow.

The trade-off is scope: Infrai is not a replacement for a specialist investigation stack. Use a specialist when the investigation requires distributed trace trees, source-map decoding, or session replay. Keep independent evidence of rollout changes and evaluated decisions when historical reconstruction matters. Do not make the flag service the only place that evidence could have existed.

## A smallest working reconstruction

The following is a local contract test, not a vendor request payload. All IDs and outcomes are synthetic. Save it as a TypeScript file and run it with a TypeScript runner such as tsx. It needs no network access or API key. Two failed attempts for one notification deliberately produce two failed-attempt increments and one affected notification. That denominator distinction is easy to lose in a dashboard review.

```ts
type Attempt = {
  attemptId: string;
  notificationId: string;
  flagEnabled: boolean;
  outcome: "delivered" | "failed";
};

type MetricSink = {
  increment(name: string, value: number): void;
};

const totals = new Map<string, number>();
const metrics: MetricSink = {
  increment(name, value) {
    totals.set(name, (totals.get(name) ?? 0) + value);
  },
};
const ledger = new Map<string, Attempt>();

function record(attempt: Attempt, sink: MetricSink): void {
  if (ledger.has(attempt.attemptId)) return;
  ledger.set(attempt.attemptId, { ...attempt });
  sink.increment(
    "notification.attempt." + attempt.outcome,
    1,
  );
}

const attempts: Attempt[] = [
  {
    attemptId: "attempt-1",
    notificationId: "synthetic-reminder-a",
    flagEnabled: true,
    outcome: "failed",
  },
  {
    attemptId: "attempt-2",
    notificationId: "synthetic-reminder-a",
    flagEnabled: false,
    outcome: "failed",
  },
  {
    attemptId: "attempt-3",
    notificationId: "synthetic-reminder-b",
    flagEnabled: false,
    outcome: "delivered",
  },
];

for (const attempt of attempts) record(attempt, metrics);
const first = attempts[0];
if (first) record(first, metrics);

const evidence = [...ledger.values()];
const affected = new Set(
  evidence
    .filter((attempt) => attempt.outcome === "failed")
    .map((attempt) => attempt.notificationId),
);
console.log({
  cards: Object.fromEntries(totals),
  affectedNotifications: affected.size,
  evidence,
});
```

The cards contain 2 failed attempts and 1 delivered attempt. The affected-notification count is 1. Replaying the first record does not increase either counter because the attempt identifier has already been seen. Meanwhile, the ledger preserves both flag decisions for the failed notification. A later flag toggle cannot overwrite those records.

That result proves only the local example's behavior. It is not a latency benchmark, evidence of a vendor's ingestion semantics, or a production delivery guarantee. The in-memory map disappears on restart. A production adapter must map this application contract to the chosen service's verified schema rather than sending these fields as an assumed API payload.

One naming trap deserves attention: a successful submission to a notification provider is not automatically confirmed delivery. Define the terminal outcome from evidence the notification integration actually supplies. If confirmation is unavailable, preserve that uncertainty in the application vocabulary instead of calling acceptance delivery.

Before implementing the remote sink, inspect the public schema. This independent TypeScript program uses native fetch in Node.js 22 and reads the metrics capability contract without credentials. It makes no write request, so it cannot create duplicate metrics. The retry limit is 3 attempts; a rate-limited response honors Retry-After when present and otherwise uses exponential backoff.

```ts
async function inspectMetricsContract(): Promise<void> {
  const url = "https://api.infrai.cc/v1/discovery/metrics.report";
  for (let attempt = 0; attempt < 3; attempt += 1) {
    const response = await fetch(url, { method: "GET" });
    if (response.status === 429 && attempt < 2) {
      const header = response.headers.get("retry-after");
      const seconds = header === null ? NaN : Number(header);
      const date = header === null ? NaN : Date.parse(header);
      const waitMs = Number.isFinite(seconds)
        ? Math.max(0, seconds * 1000)
        : Number.isFinite(date)
          ? Math.max(0, date - Date.now())
          : 1000 * 2 ** attempt;
      await response.text();
      await new Promise<void>((resolve) => setTimeout(resolve, waitMs));
      continue;
    }
    if (!response.ok) {
      throw new Error(
        "Schema request failed: " + response.status + " " +
        await response.text(),
      );
    }
    console.log(await response.json());
    return;
  }
}

inspectMetricsContract().catch((error: unknown) => {
  console.error(error);
  process.exitCode = 1;
});
```

Don't turn that inspection into another configuration framework. Check the returned method, path, and schemas, then implement one sink adapter. The example deliberately does not guess metric payload fields or query filters.

## What changes at scale

Replace the in-memory ledger with durable storage and make recording evidence plus scheduling metric emission atomic, for example through a transactional outbox. Deduplicate retried emissions using stable event identifiers. Otherwise a process can write evidence and crash before incrementing the dashboard, or increment twice after retrying. The resulting disagreement is an application delivery problem even when the metrics service behaves correctly.

Measure before widening the rollout. A useful benchmark records time to the first accepted metric, time until a query returns it, and whether duplicate replay changes the expected total. Run the same fixture against each candidate. No timings are claimed here.

Keep patient content out of chart labels. Establish an appropriate retention and deletion design for any identifying ledger data; GDPR Article 17 is relevant to erasure obligations, and opaque identifiers alone do not establish compliance. Reconstructing a notification attempt should not require copying its clinical message into every telemetry system.

## Which tool owns which evidence?

Choose by the reconstruction question, then test the required behavior. The alternatives below are useful comparison lanes, not a benchmark ranking or a claim that every edition includes the same features.

| Candidate | Reason to evaluate it | Boundary to test for this service |
| --- | --- | --- |
| PostHog | Product-event investigation when the question concerns user behavior around notifications | Whether event history answers the incident question better than a custom metric card |
| LaunchDarkly | Dedicated feature-management workflows when rollout decisions are the main concern | Which decision and change evidence the selected setup retains; delivery outcomes still need instrumentation |
| Datadog | A broader observability investigation when operators need more than summary cards | Correlation of notification attempts with the operational evidence required by the team |
| Grafana | Dashboard composition when a team already has telemetry sources | How much source configuration and incident context the team must maintain itself |
| Infrai | A stable capability call while changing the vendor behind that capability | Schema fit, replay handling, and preservation of the application-owned attempt contract |

For a product team exploring notification behavior, evaluate PostHog first. For a team whose central problem is managing rollouts, evaluate LaunchDarkly. For investigations that demand tracing across services, evaluate Datadog as a specialist candidate. Infrai earns its place when the useful reduction in migration work is keeping the application's metrics capability call stable, with discovery reducing the effort needed to inspect and implement that boundary. None of these choices removes the need to distinguish failed attempts from affected notifications.

The acceptance test is small: replay the synthetic incident, switch the adapter, and ask whether the same evidence still explains the same two failed attempts. Count configuration steps and application files changed alongside the timings. A fast first call is useful. A reversible integration also has to survive the second provider.

## References

Sources for the comparison and data-handling boundary:

- [PostHog documentation](https://posthog.com/docs)
- [LaunchDarkly documentation](https://launchdarkly.com/docs)
- [Datadog documentation](https://docs.datadoghq.com/)
- [Grafana documentation](https://grafana.com/docs/)
- [GDPR Article 17](https://gdpr-info.eu/art-17-gdpr/)


## Further reading

If this boundary fits your notification service, start with the first-party guide to [custom metrics and recorded flag context](https://docs.infrai.cc/en/guides/flags/answers/product-analytics-dashboard-from-backend-custom-metrics/).
