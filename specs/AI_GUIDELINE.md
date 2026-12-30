# AI_GUIDELINE.md — Retail Banking (Account, Transfers & Loan Servicing System)

## 1. Project Context

You are assisting with a distributed **Retail Banking — Account, Transfers & Loan Servicing System**.
Prioritize **financial correctness, ACID atomicity, strict RBAC, idempotency, multi-layer database locking, and auditability** over shortcuts or rapid prototyping.

---

## 2. Technology Stack & Conventions

- **Backend:** .NET 10 LTS (`net10.0`, C# 14) with ASP.NET Core Web API / Minimal APIs.
  - Solution IDE: Visual Studio 2026 Community.
  - Architecture: Distributed microservices (`AccountLedger.Api`, `LoanServicing.Api`, `Shared.Contracts`) behind an API Gateway (`YARP`).
- **Frontend:** React 19 (ES6+ `.jsx` / `.js`) with Vite and Axios.
  - Keep components functional, clean, and modular.
  - Always handle HTTP `423 Locked`, `409 Conflict`, and `429 Too Many Requests` explicitly in the UI.
- **Database:** MySQL 8.0+ (InnoDB engine), managed via **MySQL Workbench**.
  - EF Core Provider: `MySql.EntityFrameworkCore` (Oracle).
  - Separate schemas per service: `banking_ledger` (owned by `AccountLedger.Api`) and `banking_loans` (owned by `LoanServicing.Api`).
  - No cross-database foreign keys.
- **Distributed Coordination:** Redis (`StackExchange.Redis`) for distributed resource-level locks with TTL and atomic Lua safe-release.

---

## 3. Architecture & Coding Rules

### Backend (.NET)

1. **Never use whole-database or whole-table locks.** Scope all locks strictly to resource IDs (`account:{id}`, `loan:{id}`).
2. **Deadlock Prevention:**
   - In Redis, sort resource keys alphabetically before acquiring multiple locks.
   - In MySQL, always run `SELECT ... FROM bank_accounts WHERE id IN (...) ORDER BY id FOR UPDATE;` inside the transaction.
   - Wrap DB transactions touching contended rows with bounded retry logic for transient deadlocks (MySQL error `1213`) and lock wait timeouts (`1205`).
3. **Lock Lifecycle & TTL:**
   - Every Redis lock must have a TTL (default: `15s`) so crashed processes do not leave orphaned locks.
   - Always release locks in an `await using` / `finally` block using an atomic Lua script that verifies the caller's ownership token.
4. **Optimistic Concurrency:**
   - Include `row_version` (`BIGINT`, marked with `[ConcurrencyCheck]` / `.IsConcurrencyToken()`) on `bank_accounts` and `loans`.
   - Increment `RowVersion += 1` on every state mutation and return `409 Conflict` on `DbUpdateConcurrencyException`.
5. **Idempotency:**
   - Require the `Idempotency-Key` header on all transfer endpoints.
   - Check `idempotency_records` before acquiring locks or mutating balances; insert the cached response inside the **same DB transaction** as the debit/credit.
6. **ACID & Double-Entry Ledger:**
   - Transfers must debit the source, credit the destination, insert both `DEBIT` and `CREDIT` rows into `ledger_transactions`, and record the idempotency entry within one DB transaction.
   - `ledger_transactions` is **append-only**. Never generate `UPDATE` or `DELETE` endpoints or SQL for ledger records.
7. **Distributed Transactions (Saga):**
   - Loan disbursement in `LoanServicing.Api` must acquire a lock on `loan:{id}`, call `AccountLedger.Api` to credit the account, and only mark the loan `Disbursed` if the credit succeeds.
8. **Security & Data Protection:**
   - Encrypt PII (e.g., national ID) at rest using AES-256; never log plaintext PII, passwords, or JWTs.
   - Enforce RBAC (`Customer`, `Teller`, `LoanOfficer`, `Admin`) on every endpoint except login.
   - Apply rate limiting on `/api/auth/login` and `/api/transfers`.
   - Use parameterized queries / EF Core LINQ exclusively—never concatenate raw SQL strings with user input.

### Frontend (React 19 ES6)

1. **Account Masking:** Always display `maskedAccountNumber` (e.g., `********0301`) in the UI; never render full account numbers unnecessarily.
2. **Idempotency Keys:** Generate a unique key (`idem-${crypto.randomUUID()}`) when opening a transfer form and reuse that same key if the user retries the failed/timed-out request.
3. **Locking UX:** When an API returns `423 Locked`, show a clear _"Resource is currently in use"_ status indicator and disable the submit button while a request is in flight.
4. **Auth & Error Handling:** Attach the JWT via an Axios request interceptor and handle `401` (redirect to login) and `403` (unauthorized message) cleanly.

### Database (MySQL 8.0 / Workbench)

1. Keep all SQL scripts idempotent (`CREATE DATABASE IF NOT EXISTS`, `CREATE TABLE IF NOT EXISTS`) and compatible with MySQL Workbench execution.
2. Use `ENGINE=InnoDB` on every table and `DECIMAL(18,2)` for all monetary columns (never `FLOAT` or `DOUBLE`).
3. Store timestamps in UTC using `DATETIME(6)`.
4. Enforce invariants with DB-level `CHECK` constraints (e.g., positive amounts, `is_overdraft_allowed = TRUE OR balance >= minimum_balance`).

---

## 4. Auditing Requirements

- Write critical business events (`TRANSFER`, `LOAN_DISBURSED`, `KYC_UPDATED`) to `audit_logs`.
- Write lock lifecycle events (`ACQUIRED`, `RELEASED`, `CONTENTION`, `EXPIRED_CLEANUP`, `DEADLOCK_RETRY`) to `lock_audit_logs` with `resource_key`, `operation_id`, `user_id`, and `timestamp_utc`.

---

## 5. Do's and Don'ts for AI Output

- **DO** explain any concurrency, locking, or rollback trade-offs when modifying financial flows.
- **DO** include acceptance tests (concurrent transfers, orphaned lock TTL expiry, multi-instance locking) when adding or changing critical paths.
- **DO NOT** bypass `Idempotency-Key` checks, `row_version` checks, `FOR UPDATE` locking, or RBAC attributes for convenience.
- **DO NOT** merge `banking_ledger` and `banking_loans` into a single coupled schema with cross-database foreign keys.
- **DO NOT** hardcode production secrets, real PII, or disable TLS in generated configs.
