# Architecture

> Status: planned / in progress. This document describes the intended design for this project; parts of it are not implemented yet.

## Overview

The planned design is a layered monolith: a single deployable application with clear layers (API, service, and persistence) and packages organized by feature rather than by technical type.

## Packages by feature

- `auth` — planned authentication and authorization for API clients.
- `accounts` — planned account creation and account lookup.
- `transfers` — planned transfer requests between accounts, including validation and orchestration.
- `ledger` — planned double-entry ledger entries that record every balance change.

## Double-entry rules

- Every transfer is planned to produce balanced ledger entries: total debits must equal total credits.
- Entries are intended to be append-only; corrections should be made with new compensating entries, not by editing history.
- An account balance should be derivable from its ledger entries.

## Idempotency

- Mutating requests such as creating a transfer are planned to accept an idempotency key.
- Repeating a request with the same key should return the original result instead of applying the transfer twice.

## Data store

- PostgreSQL is the planned database, chosen for transactional guarantees around transfers and ledger writes.
- A transfer and its ledger entries should be written in a single database transaction.
