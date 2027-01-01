# Supplier reconciliation test output excerpt — 2027-01-01

Focused unit command:

```text
$ dotnet test tests/OpsBridge.UnitTests/OpsBridge.UnitTests.csproj --no-restore --filter FullyQualifiedName~ReconciliationMatchingTests --verbosity minimal
Passed!  - Failed: 0, Passed: 20, Skipped: 0, Total: 20, Duration: 117 ms
```

Disposable PostgreSQL/RabbitMQ concurrency command:

```text
$ dotnet test tests/OpsBridge.IntegrationTests/OpsBridge.IntegrationTests.csproj --filter FullyQualifiedName~E2E_ConcurrentReconciliations_CompeteForReceiptStock_PreventsOverAllocation --logger "console;verbosity=normal"
Passed OpsBridge.IntegrationTests.ReconciliationIntegrationTests.E2E_ConcurrentReconciliations_CompeteForReceiptStock_PreventsOverAllocation [14 s]
Test Run Successful.
```

The integration test asserts one 70-PCS invoice match, one discrepancy, and
70 PCS allocated / 30 PCS still available from a 100-PCS synthetic receipt.
The test restore emitted NU1903 for `Microsoft.Bcl.Cryptography 10.0.2`
(GHSA-jhxf-6qff-p2jg). It is recorded, not remediated, in this case.
