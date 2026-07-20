# Transactional P2P Payment Gateway

A containerized backend payment engine designed to handle concurrent peer-to-peer money transfers safely. Built with Python (FastAPI), PostgreSQL, and Docker, the primary focus of this project is data integrity—ensuring that simultaneous API requests never result in race conditions, deadlocks, or double-spending.

## Why This Architecture Matters

Handling financial transactions in a distributed cloud environment introduces severe concurrency challenges. If two requests attempt to deduct funds from the same account at the exact same millisecond, a standard database update will cause race conditions and corrupt the ledger. 

This project solves those challenges through strict database-level controls:

* Atomic Transactions & Automated Rollbacks: Balance deductions, additions, and audit logging are wrapped inside a single PostgreSQL transaction block. If any step fails—whether due to insufficient funds, network glitches, or constraint violations—the entire operation rolls back immediately. No partial states are ever saved.
* Row-Level Locking (SELECT FOR UPDATE): When a transfer is initiated, the database temporarily locks the specific account rows involved. Other concurrent requests targeting those same accounts must wait until the current transaction clears.
* Deterministic Deadlock Prevention: If User A sends money to User B while User B sends money to User A simultaneously, random row locking will cause a deadlock. This system prevents deadlocks by always locking account IDs in deterministic ascending order (min(id) first, then max(id)), ensuring thread synchronization across the database.
* Empirical Stress Testing: Instead of relying on theoretical correctness, the API includes a native multi-threaded attack simulation endpoint (/test-double-spend-attack) to prove isolation integrity under heavy load.

## Tech Stack

* Language: Python 3.11
* API Framework: FastAPI / Uvicorn
* Database: PostgreSQL 16 (via psycopg2-binary)
* Data Validation: Pydantic v2
* Infrastructure: Docker & Docker Compose (multi-container orchestration with automated health checks)

## Getting Started

You do not need Python or PostgreSQL installed locally to run this project—only Docker.

1. Clone the repository and launch the containers:
   git clone https://github.com/matei1608/p2p-wallet-gateway.git
   cd p2p-wallet-gateway
   docker compose up --build

2. Access the API Dashboard:
   Once the terminal shows that the database is healthy and the server has started, open your browser and navigate to the interactive Swagger UI:
   http://localhost:8000/docs

## Verifying Concurrency Protection

The application automatically seeds two test accounts on startup: Alice (100 RON) and Bob (50 RON). You can verify the double-spending protection directly from the browser:

1. In the /docs UI, locate the POST /test-double-spend-attack endpoint and click Try it out.
2. Leave the default JSON payload as is. This configuration launches 10 simultaneous multi-threaded requests, each attempting to transfer Alice's entire 100 RON balance to Bob at the exact same millisecond.
3. Click Execute and check the JSON response.
4. The Result: The system processes the burst cleanly. Exactly 1 request succeeds, transferring the funds, while the other 9 requests are instantly intercepted and rolled back by PostgreSQL isolation locks with an "Insufficient funds" error. 
5. Check GET /wallets to confirm the final ledger state: Alice has 0 RON and Bob has 150 RON. No money was duplicated or lost.