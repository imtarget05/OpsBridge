# Reconciling Supplier Invoices without Rewriting History

## Problem

Procurement has three authoritative-looking but independently recorded facts:
what was ordered, what receiving accepted, and what the supplier invoiced.
Matching only the purchase order and invoice can approve undelivered goods;
blindly allocating from stale receipt quantities can over-allocate stock when
two invoices reconcile concurrently.

OpsBridge owns supplier ingestion, reconciliation results, discrepancy review,
and their audit trail. It is a separate bounded context from FlashSale and
does not write FlashSale order state.

## Architecture and decision

```mermaid
flowchart LR
    PO[Purchase order] --> Match[ThreeWayMatchingEngine]
    GR[One or more goods receipts] --> Match
    Invoice[Supplier invoice] --> Match
    Rules[SKU alias / UOM rules] --> Match
    Tolerance[Explicit price and quantity tolerance] --> Match
    Match --> Result[Match or discrepancy result]
    Result --> Tx[PostgreSQL transaction]
    Tx --> Allocation[Conditional receipt quantity allocation]
    Tx --> InvoiceState[Invoice state]
    Tx --> Audit[Audit event]
    Variance[Discrepancy] --> Review[Role-gated human review]
    Review --> Tx
```

The engine normalizes supplier SKU aliases and units of measure, checks
currency/supplier identity, compares invoice price and quantity to purchase
orders and cumulative receipts, and plans allocations across receipt lines.
Only a clean match attempts atomic receipt-quantity allocation. The use case
persists allocation, invoice status, result, and audit in one transaction. If a
conditional allocation loses a race, the result becomes a quantity discrepancy
and does not claim success. Discrepancy review is role-gated and auditable.

An exact-match-only flow was too strict for explicit approved tolerances; an
automatic fuzzy reconciliation was rejected because it can conceal financial
differences. Configured tolerance and human review separate those concerns.

## Experiment and invariant

The existing Testcontainers integration test races two synthetic invoices of
70 PCS each against one 100 PCS receipt:

```text
E2E_ConcurrentReconciliations_CompeteForReceiptStock_PreventsOverAllocation
Passed [14 s]
Test Run Successful.
```

Actual persisted outcome asserted by the test: exactly one invoice is matched,
the other reports a quantity discrepancy, and the receipt has 70 PCS allocated
with 30 PCS still available, never 140 PCS allocated. It uses disposable
PostgreSQL 15 and RabbitMQ containers and synthetic VND fixtures.

The focused unit suite also passes **20/20** tests. It covers perfect and
partial receipts, cumulative receipts, multiple invoices, price/quantity
tolerances, duplicate invoice detection, missing PO/receipt, unknown SKU,
UOM conversion, and supplier/currency mismatch.

The integration test predates this documentation checkpoint; it was executed
fresh at base SHA `7d33d155eda12c3b173cf9422722a5ffd1c5a0a2`. It is an
invariant test, not a throughput benchmark. The test did not use any actual
supplier data or post a real payment.

## Source-to-proof

- `src/OpsBridge.Application/UseCases/ThreeWayMatchingEngine.cs`:
  tolerance, SKU/UOM normalization, discrepancy classification, and planned
  receipt-line allocations.
- `src/OpsBridge.Application/UseCases/ReconcileInvoiceUseCase.cs`:
  single transaction for invoice, result, conditional allocation, and audit.
- `src/OpsBridge.Application/UseCases/ReviewDiscrepancyUseCase.cs`:
  role gate, human disposition, allocation commit/release, and audit.
- `src/OpsBridge.Infrastructure/Persistence/ReconciliationRepositories.cs`:
  conditional receipt quantity update.
- `tests/OpsBridge.UnitTests/ReconciliationMatchingTests.cs`:
  20 focused unit tests.
- `tests/OpsBridge.IntegrationTests/ReconciliationIntegrationTests.cs`:
  PostgreSQL contention and reconciliation assertions.

## Attribution, limitations, and next step

The reconciliation implementation and tests existed at the base revision.
This checkpoint adds case-study/interview/handoff evidence and fresh test
execution; the documentation was AI-assisted. No third-party code or package
was added.

The run reported NuGet warning `NU1903` for
`Microsoft.Bcl.Cryptography 10.0.2` (GHSA-jhxf-6qff-p2jg); this case does not
remediate that dependency. Hosted CI and OpsBridge deployment are not verified.
The branch already has repository-level issue #1 / PR #2 covering evidence/CI;
avoid opening a duplicate PR for that work. Next, run the full OpsBridge
integration suite on the same review SHA and track the dependency warning
through its existing review flow.
