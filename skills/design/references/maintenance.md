# Refactors and migrations

## Refactor

Identify the concrete maintenance problem and the behavior to preserve. Read the current paths and tests, then trace the same inputs before and after the proposed change. Cover results, errors, ordering, and important side effects across the affected callers. Identify which cases can be checked with existing tests and which need new coverage to verify behavior preservation. Resolve surprising current behavior with the owner before treating it as part of the contract.

## Migration

Identify the versions that must coexist and which combinations must read and write each data format or use each interface. When both versions can write, trace an older client updating data already written by a newer client. Walk through representative older data and a failure partway through the transition. Agree on how to verify compatibility and data integrity, when to stop or roll back, what the previous version can still use after rollback, and how to recover any changes made during the transition.
