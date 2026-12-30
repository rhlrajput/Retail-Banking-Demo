# Retail Banking System

## Purpose

The purpose of this project is to build a secure, auditable, and concurrency-safe core retail banking module that enables customers and bank staff to manage accounts, transactions, and consumer loans. Because multiple users and services may operate on the same financial records simultaneously, the project focuses on ensuring financial integrity, strict access control, transactional reliability, and safe multi-user concurrency.

## Goal

The purpose of this application is:

- Financial Correctness: Maintain accurate, reconciled balances and an immutable history of all financial movements, even under partial failures.

- Safe Multi-User Concurrency: Allow concurrent users and distributed services to operate safely without race conditions, data corruption, deadlocks, or stuck locks.

- Resilience & Safe Retries: Handle network drops, duplicate submissions, and process crashes gracefully without duplicating operations or leaving inconsistent state.

- Security & Trust: Protect sensitive customer data and restrict system actions strictly by role.

- Auditability & Observability: Provide full traceability of critical operations and concurrency events for compliance reviews and troubleshooting.

- Clear User Experience: Keep users informed during active or contended operations and prevent accidental conflicting actions.

## Scope

- Core retail banking module covering customer management, bank accounts, deposits/withdrawals, internal transfers, consumer loans, repayments, and statements.

- Role-based user experience supporting customers, tellers, loan officers, and administrators.

- Backend architecture designed for atomic transactions, multi-user concurrency/locking, idempotency, security, and auditing.

- Distributed deployment readiness across multiple service instances.

- Verification through acceptance testing focused on concurrency, failure recovery, and distributed coordination
