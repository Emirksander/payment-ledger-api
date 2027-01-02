# Testing strategy

This document outlines the planned testing strategy for the payment ledger API. The items below describe tests that are planned or intended to be expanded, rather than a claim that every case is already implemented.

## Unit tests for ledger rules

- Plan unit tests for the core ledger rules, including balanced double-entry postings, valid and invalid transfer amounts, and insufficient-balance handling.
- Cover account and transfer validation in isolation, without a database, so failures point directly to the rule that broke.

## Integration tests with Testcontainers PostgreSQL

- Plan integration tests that run against a real PostgreSQL instance provided by Testcontainers.
- Use them to verify persistence, migrations, transaction boundaries, and database constraints end to end.

## Concurrency and idempotency tests

- Plan tests for concurrent transfers to check that balances stay consistent under parallel requests.
- Plan idempotency tests that replay the same request and verify it does not create duplicate ledger entries.

## Continuous integration

- Plan to run the test suite in CI on every push, so regressions are caught before changes are merged.
