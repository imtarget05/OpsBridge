# Interview guide: supplier invoice reconciliation under contention

## One-minute explanation

I keep supplier invoice reconciliation in the OpsBridge bounded context,
separate from FlashSale order state. The matcher compares purchase order,
goods-receipt, and invoice facts after explicit SKU/UOM normalization and
tolerance checks. A clean match allocates receipt quantity with a
conditional database update inside a transaction. If two invoices race for
the same received stock, only the one that can claim the quantity is matched;
the other remains a discrepancy for an authorized human reviewer.

## Likely questions

1. **Why three-way matching?**  
   PO/invoice agreement alone does not establish that goods arrived. Goods
   receipts provide the third, independently recorded quantity fact.

2. **How do partial receipts work?**  
   The matcher sums available quantities across receipt lines and allocates
   cumulatively. A 100-PCS invoice with 90 received becomes a 10-PCS
   quantity discrepancy; after a final 10-PCS receipt, rerun can match.

3. **What happens when concurrent invoices compete?**  
   Planned allocations are conditional updates within a transaction. The
   Testcontainers scenario races two 70-PCS invoices against 100 PCS and
   asserts one 70-PCS allocation, one discrepancy, and 30 PCS available.

4. **Why not automatically approve a small price variance?**  
   A tolerance is a policy boundary, not proof of approval authority. Variance
   cases remain reviewable and decisions are role-gated and audited.

5. **What was verified in this checkpoint?**  
   20 focused matching unit tests and one PostgreSQL/RabbitMQ Testcontainers
   concurrency integration test. NuGet reported a high-severity advisory for
   a transitive package; the dependency warning is not fixed here.

## Contribution boundary

The matching engine and integration scenario predate this checkpoint. The
fresh test execution and documentation are AI-assisted; this does not claim
authorship of the supplier workflow.
