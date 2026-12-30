# Business Rules

## BR-01: Non-Negative Balance Enforcement

Accounts without overdraft protection enabled cannot have a balance below zero (or below their configured minimum balance). Any withdrawal or transfer that would violate this rule must be rejected.

## BR-02: Minimum Balance Requirement

Standard non-overdraft accounts must maintain the configured minimum balance threshold after every debit transaction (withdrawal, transfer, or loan repayment).

## BR-03: Daily Transfer Limit

Each bank account has a maximum cumulative daily transfer limit. Outgoing transfers are rejected if the sum of completed outgoing transfers for the current day plus the requested amount exceeds that limit.

## BR-04: Positive Transaction Amounts

Deposits, withdrawals, transfers, loan principals, and loan repayments must have strictly positive amounts (> 0). Source and destination accounts for an internal transfer must be different.

## BR-05: KYC Validation for Account Opening

A bank account can only be opened for a customer whose KYC verification status is approved/verified.

## BR-06: Loan Eligibility Criteria

A loan application can only be approved or disbursed if the customer meets the minimum eligibility rules: verified KYC status, minimum annual income threshold, and minimum credit score (placeholder check).

## BR-07: Loan Disbursement State Rule

Only loans in an Approved state can be disbursed. Disbursement must atomically transition the loan to Disbursed and credit the customer's designated bank account; if the credit fails, the loan status must not change.

## BR-08: Loan Repayment Bounds

Repayment amounts must be positive and cannot exceed the loan's remaining balance. When the remaining balance reaches zero, the loan status transitions to Repaid.

## BR-09: Role-Based Operation Restrictions

Customer: Can view only their own accounts, statements, and loans, and initiate transfers from their own accounts.

Teller: Can perform account deposits, withdrawals, and customer-assisted inquiries.

Loan Officer: Can review, approve, and disburse consumer loans.

Admin: Has full access to user management, system configuration, and business/lock audit views.

## BR-10: Idempotent Mutation Requests

Every transfer request must include a unique client-generated Idempotency-Key. Retrying with the same key and payload returns the original result without executing a second debit or credit.

## BR-11: Immutable Transaction Ledger

Ledger entries (DEBIT, CREDIT, DISBURSEMENT, REPAYMENT) are append-only and cannot be updated or deleted. Corrections must be recorded as new offsetting reversal entries.

## BR-12: Resource-Level Locking & Conflict Handling

Critical write operations (transfers, loan disbursements, batch settlements) must acquire resource-level locks (account_id, loan_id) with a TTL. Conflicting concurrent operations must serialize, retry safely on deadlock, or fail fast with a 423 Locked response while preserving consistent final balances.
