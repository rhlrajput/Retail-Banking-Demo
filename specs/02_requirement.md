# Requirement

## R-1: CRUD Operations on Account

Customers, Bank Accounts, Transactions, Loans, Repayments, Account Statements.

## R-2: Role Based Authentication and Authorization

Strong login (username/password), optional MFA, session/JWT tokens. Customer, teller, loan_officer, admin roles with role-based access control.

## R-3: Loans

Loan disbursement must atomically create the loan record and credit the customer account. Enforce loan eligibility rules (income, credit score placeholder).

## R-4: Transactional Support & Atomicity

Transfers and withdrawals must be ACID: debit one account and credit another within the same database transaction, and roll back both sides on failure. Support distributed transaction patterns (such as Sagas or two-phase commit alternatives) when microservices are used.

## R-5: Validation & Business Rules

Prevent negative balances for non-overdraft accounts. Enforce minimum balance, maximum daily transfer limits, and KYC validations for account opening.

## R-6: Security & Data Protection

Encrypt sensitive data (PII) at rest and in transit, mask account numbers in the UI, and apply rate limiting on login and transfer APIs.

## R-7: Idempotency & Concurrency

Implement an idempotent transfer API using client-generated idempotency keys, and use optimistic locking on balance updates to avoid race conditions.

## R-8: Audit & Logging

Maintain an immutable transaction ledger, change history for critical operations, admin audit views, and exportable account statements.

## R-9: Database Locking for Multi-User Operations

Isolate critical database operations (such as balance updates, loan disbursements, and large batch settlements) using row-level or resource-level locks (account_id, loan_id) rather than whole-database locks. Support pessimistic row-level locks, optimistic locking with version numbers, and distributed locks (e.g., Redis Redlock, ZooKeeper) for multi-node deployments. Enforce lock TTL with safe release on success/failure and orphaned lock cleanup on crash, detect and handle deadlocks with clear error messages and safe retry strategies, ensure compatibility with idempotent retries, record lock acquisition/release events (user ID, timestamp, operation ID), and surface "resource in use" indicators in the UI to prevent conflicting operations.

## R-10: Acceptance Tests

Verify that concurrent transfer attempts on the same account serialize correctly with consistent final balances, orphaned locks expire or are cleaned up after a simulated crash, and distributed locks function reliably across multiple service instances.
