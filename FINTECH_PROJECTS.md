# FinTech Backend Engineering Problem Statements (System Design & Implementation Specs)

A collection of 6 production-grade FinTech engineering specifications designed for **Java, Spring Boot, Apache Kafka, Redis, and MySQL** architectures. Each project targets real-world payment correctness, concurrency, fault tolerance, and auditability challenges.

---

## Project 1: Multi-Bank Payment Gateway & Orchestrator

### Problem Statement
Build a fault-tolerant **Payment Orchestration Service** capable of processing merchant checkout requests across multiple upstream acquiring banks (e.g., HDFC, ICICI, Axis). Because upstream bank APIs frequently experience latency spikes, partial outages, and delayed callbacks, the system must intelligently route transactions based on real-time bank health while guaranteeing zero duplicate charges.

### Core Functional Requirements
- Expose `POST /v1/payments` accepting an `Idempotency-Key` header and merchant order payload.
- Enforce a strict payment state machine (`INITIATED` → `PENDING` → `SUCCESS` / `FAILED` / `REFUNDED`) preventing illegal state transitions.
- Dynamically route traffic across simulated bank adapters based on configurable weights and circuit-breaker health metrics.
- Process asynchronous bank webhook callbacks (`POST /v1/webhooks/bank`) with HMAC signature verification and forward signed webhooks to merchants with exponential retry backoff.

### Non-Functional & Failure Constraints
- Concurrent retries with the same `Idempotency-Key` must return the exact original payment response without re-invoking the bank.
- Transactions stuck in `PENDING` for >30 seconds must be picked up by a background reconciliation poller.

### Tech Stack & Deliverables
- **Stack:** Java 17+, Spring Boot, Resilience4j (Circuit Breaker), MySQL, Redis, Apache Kafka, Docker Compose
- **Deliverables:** OpenAPI/Swagger documentation, Payment State Transition Diagram, Docker Compose setup

---

## Project 2: ACID Double-Entry Digital Wallet & Ledger Engine

### Problem Statement
Design and implement an **Immutable Double-Entry Accounting Ledger** powering peer-to-peer wallet top-ups, transfers, and merchant payments. In financial systems, updating a single `balance` column risks silent data corruption and race conditions; every financial movement must be recorded as balanced, append-only `DEBIT` and `CREDIT` journal entries.

### Core Functional Requirements
- Support wallet creation, load money, P2P transfer, and paginated transaction statements (`GET /v1/wallets/{id}/statement`).
- Record every transaction as at least two immutable rows in `ledger_entries` (`DEBIT` from source, `CREDIT` to destination) where `SUM(amount) == 0` per transaction ID.
- Prevent overdrafts / negative balances even when 50+ concurrent withdrawal requests hit the same wallet simultaneously.
- Maintain a fast-read `account_balances` materialized projection synchronized with the ledger.

### Non-Functional & Failure Constraints
- Zero lost updates or race conditions under high concurrency (benchmark using JMeter/k6 with 100 concurrent threads).
- Complete auditability: rows in `ledger_entries` can never be `UPDATE`d or `DELETE`d—reversals must create offsetting entries.

### Tech Stack & Deliverables
- **Stack:** Java 17+, Spring Boot, MySQL (`REPEATABLE READ` + Pessimistic/Optimistic Locking), Redis, JUnit 5
- **Deliverables:** Concurrency stress test suite, Entity-Relationship (ER) Schema Diagram, SQL migration scripts

---

## Project 3: Event-Driven Merchant Onboarding & KYC Workflow Engine

### Problem Statement
Build an asynchronous **Merchant Onboarding & KYC Verification Pipeline** that validates business documents (PAN, GSTIN, Bank Account Penny-Drop) before activating a merchant for live payments. Third-party government and banking verification APIs are slow and unreliable, requiring a resilient, state-driven workflow engine.

### Core Functional Requirements
- Provide APIs for merchants to submit business details and track real-time onboarding progress (`SUBMITTED` → `DOC_VERIFIED` → `BANK_VERIFIED` → `APPROVED` / `MANUAL_REVIEW`).
- Decouple verification steps using **Kafka** topics (`kyc.pan.requested`, `kyc.gst.requested`, `kyc.bank.requested`) so independent workers verify documents in parallel.
- Implement mock third-party verifiers that randomly inject HTTP 504 timeouts and rate limits.
- Automatically generate and activate merchant API credentials once all independent verification events succeed.

### Non-Functional & Failure Constraints
- Implement the **Transactional Outbox Pattern** so database updates and Kafka event publications never go out of sync.
- Route poison messages or permanently failing verifications to a Dead-Letter Queue (`kyc.dlq`) for operations review.

### Tech Stack & Deliverables
- **Stack:** Java 17+, Spring Boot, Apache Kafka, MySQL, Outbox Poller / Debezium, Docker Compose
- **Deliverables:** Event-Driven Architecture Flow Diagram, Outbox & DLQ retry demonstration

---

## Project 4: High-Throughput P2P Instant Transfer Engine (UPI-Style)

### Problem Statement
Build a low-latency **Instant Peer-to-Peer Money Transfer Service** coordinating fund movement between a Remitter Bank and a Beneficiary Bank. In real-time payment networks, network partitions often leave the system unsure whether the receiving bank credited the funds ("Deemed Approved" scenario), requiring strict timeout handling and automated recovery.

### Core Functional Requirements
- Execute `POST /v1/transfers` transferring funds from sender VPA (`userA@fin`) to receiver VPA (`userB@fin`) within strict latency budgets.
- Acquire a short-lived distributed lock on the sender's account in **Redis** to serialize rapid consecutive transfers.
- Implement a 2-phase Saga workflow: `DEBIT_REMITTER` → `CREDIT_BENEFICIARY`, with automatic compensating refund (`REVERSE_DEBIT`) if the beneficiary bank explicitly rejects the credit.
- Flag timed-out beneficiary calls as `DEEMED_APPROVED` and push them to a high-priority status-check queue.

### Non-Functional & Failure Constraints
- Target `<150ms` p95 API latency (excluding external bank mock latency).
- Graceful degradation if Redis becomes unavailable (fallback to database-level locking).

### Tech Stack & Deliverables
- **Stack:** Java 17+, Spring Boot, Redis (Distributed Locks), Apache Kafka, MySQL, k6
- **Deliverables:** Saga Sequence Diagram, k6 load-testing script, Failure mode test cases

---

## Project 5: Automated T+1 Payment Settlement & Reconciliation Pipeline

### Problem Statement
Build a batch-and-stream **Settlement & Reconciliation Engine** that calculates net merchant payouts (gross sales minus MDR fees and GST) and reconciles internal transaction records against external bank settlement CSV/JSON files to catch missing funds or duplicate settlements.

### Core Functional Requirements
- Ingest daily external bank settlement reports (CSV/JSON files with 100k+ rows) via an upload API or scheduled batch job.
- Perform a 3-way match comparing `(transaction_id, amount, status)` across Internal Gateway Logs, Bank Settlement Files, and Payout Ledger.
- Classify every record into `MATCHED`, `AMOUNT_MISMATCH`, `MISSING_IN_BANK`, or `MISSING_IN_INTERNAL` and expose a discrepancy dashboard API.
- Generate net T+1 payout instructions for matched transactions after deducting configurable merchant fee tiers.

### Non-Functional & Failure Constraints
- Stream-process large settlement files in chunks (Spring Batch) with constant memory footprint (`<512 MB` RAM for 500k records).
- Re-running a settlement batch for the same date must be strictly idempotent (zero duplicate payouts).

### Tech Stack & Deliverables
- **Stack:** Java 17+, Spring Boot, Spring Batch, MySQL (partitioned tables & composite indexes), Docker
- **Deliverables:** Sample 100k-row settlement CSV generator script, Reconciliation discrepancy report API

---

## Project 6: Real-Time API Rate Limiter & FinTech Fraud Velocity Engine

### Problem Statement
Build a low-latency **Edge Protection & Fraud Velocity Service** that protects payment endpoints from DDoS/credential stuffing while evaluating real-time transaction risk rules (e.g., card testing attacks, impossible travel, or rapid high-value bursts) in under 10 milliseconds.

### Core Functional Requirements
- Implement an atomic **Sliding-Window Log / Token Bucket Rate Limiter** using **Redis + Lua scripts** enforcing per-merchant and per-IP quotas.
- Build a real-time rule evaluation endpoint (`POST /v1/risk/evaluate`) scoring transactions (`ALLOW`, `CHALLENGE_OTP`, `BLOCK`) before payment execution.
- Track sliding-window velocity metrics in Redis (e.g., *">5 failed card attempts in 2 minutes"* or *"total spend > ₹1,00,000 in 10 minutes"*).
- Stream all blocked and flagged fraud decisions asynchronously to **Kafka** for audit logging and rule tuning.

### Non-Functional & Failure Constraints
- Risk evaluation latency must stay **`<10ms` at p99**.
- Configurable fail-open vs. fail-closed behavior if Redis experiences a network blip.

### Tech Stack & Deliverables
- **Stack:** Java 17+ (or Go), Spring Boot, Redis (custom Lua scripts), Apache Kafka, Prometheus/Grafana
- **Deliverables:** Custom Redis Lua scripts, Latency benchmark report (`p50`/`p95`/`p99`), Grafana dashboard JSON
