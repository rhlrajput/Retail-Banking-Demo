# Acceptance Criteria

## AC-01: CRUD Operations (R-1)

Customers, bank accounts, transactions, loans, repayments, and account statements can be created, read, updated (where permitted), and queried via the API.

Account statements return accurate chronological DEBIT, CREDIT, DISBURSEMENT, and REPAYMENT entries matching the account's running balance (balance_after).

Statements can be exported in a downloadable format (e.g., CSV or PDF).

## AC-02: Role-Based Authentication & Authorization (R-2, BR-09)

Users can log in with valid credentials and receive a signed JWT/session token; invalid credentials return 401 Unauthorized.

Optional MFA verification flow is supported when enabled on a user account.

Access is strictly enforced by role (403 Forbidden on unauthorized attempts):

Customer: accesses only their own accounts, statements, loans, and outgoing transfers.

Teller: can perform deposits, withdrawals, and customer-assisted inquiries.

LoanOfficer: can review, approve, and disburse loans.

Admin: can access user management, system configuration, and business/lock audit logs.

## AC-03: Loan Eligibility & Atomic Disbursement (R-3, BR-06, BR-07, BR-08)

Loan approval/disbursement is rejected if the customer fails KYC verification, minimum annual income, or minimum credit score checks.

Disbursing an Approved loan atomically updates the loan status to Disbursed and credits the designated bank account.

If the account credit fails (or times out across distributed services), the loan status remains Approved and no partial state is persisted.

Repayments must be strictly positive (> 0) and cannot exceed remaining_balance; paying the full remaining balance transitions the loan to Repaid.

## AC-04: ACID Transfers & Rollback (R-4, BR-04)

An internal transfer debits the source account, credits the destination account, and inserts both DEBIT and CREDIT ledger entries inside the same database transaction.

If any step or validation fails mid-transfer, both sides roll back completely so account balances and the ledger remain unchanged.

Transfers with amount <= 0 or identical source and destination accounts are rejected (400 Bad Request).

## AC-05: Balance, Limit & KYC Validations (R-5, BR-01, BR-02, BR-03, BR-05)

Withdrawals or transfers that would leave a non-overdraft account below zero or below its minimum_balance are rejected at both the API and database constraint levels.

Outgoing transfers exceeding the account's cumulative daily_transfer_limit are rejected.

Attempting to open a bank account for a customer with kyc_verified = false is rejected.

## AC-06: Security, Data Protection & Rate Limiting (R-6)

Sensitive PII (e.g., national ID) is stored encrypted at rest (AES-256) and all client/service traffic uses TLS in transit.

Account numbers are masked in the UI (e.g., **\*\*\*\***0301).

Login and transfer endpoints enforce rate limits and return 429 Too Many Requests when thresholds are exceeded.

## AC-07: Idempotency & Optimistic Concurrency (R-7, BR-10)

Transfer requests without an Idempotency-Key header are rejected (400 Bad Request).

Replaying the exact same Idempotency-Key and payload returns the cached original response (same status code and reference_id) without debiting or crediting the accounts a second time.

Concurrent updates against a stale row_version fail with 409 Conflict rather than overwriting balances.

## AC-08: Audit Trail & Immutable Ledger (R-8, BR-11)

ledger_transactions entries are append-only; no endpoint permits updating or deleting historical ledger rows.

Critical business operations (TRANSFER, LOAN_DISBURSED, KYC_UPDATED) are recorded in audit_logs and viewable by Admin.

Lock lifecycle events (ACQUIRED, RELEASED, CONTENTION, EXPIRED_CLEANUP, DEADLOCK_RETRY) are recorded in lock_audit_logs with user_id, timestamp_utc, resource_key, and operation_id.

## AC-09: Database Locking & Multi-User Isolation (R-9, BR-12)

Locks are scoped strictly to the resource (account_id, loan_id); no whole-database locks are used during transfers or disbursements.

Opposite simultaneous transfers (A → B and B → A) acquire locks in canonical sorted order to prevent circular-wait deadlocks.

Conflicting concurrent requests fail fast with 423 Locked (or retry safely on transient DB deadlocks) and return a clear error message.

When an operation is locked, the UI displays a "resource in use" / progress indicator and prevents submitting conflicting actions.

Every distributed lock has a configured TTL and is released atomically via owner-token verification on success or failure.

## AC-10: Concurrency, Crash Recovery & Distributed Tests (R-10)

Concurrent Transfers Test: Sending multiple simultaneous transfer requests against the same account serializes correctly; the final balance equals initial_balance - sum(successful_debits) with no negative balance (on non-overdraft accounts) and no lost updates.

Orphaned Lock Cleanup Test: Simulating a crashed holder (creating a Redis lock key with a short TTL and no release) blocks requests with 423 Locked until the TTL expires, after which subsequent requests succeed normally and log the cleanup.

Distributed Multi-Instance Test: Running at least two instances of AccountLedger.Api against shared MySQL and Redis ensures locks coordinate across instances, preventing double-spends and recording lock events from both nodes.
