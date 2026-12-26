# JK (`JK-OmarAI`)

**Automation & Systems Architect | Workflow Reliability & Backend Engineering**

Applied software engineer specializing in resilient webhook pipelines, workflow automation (n8n), backend microservices (Node.js, Docker), and defense-in-depth API security.

🌐 **[Official Website — BLACKWALL](https://blackwall-hub.blackwall-nexus.workers.dev/)**

---

## 🚀 Featured Engineering Portfolio Projects

### 1. [Intelligent Lead-to-CRM Automation System](https://github.com/JK-OmarAI/ai-agent-workflow-demo)

> **Classification:** *Independent Reference Implementation (Synthetic Data & Local Mock CRM)*

A fault-tolerant B2B inbound lead qualification and triage pipeline built with n8n, Node.js, and persistent SQLite in WAL mode:

- **Fail-Closed Intake:** Webhook endpoint enforces shared token authentication and 256 KB streaming request body bounds.
- **Cryptographic Deduplication:** Deterministic SHA-256 fingerprinting prevents duplicate CRM entries and redundant sales outreach.
- **Priority Scoring & SLA Deadlines:** Dynamic triage (Tier P1/P2/P3) with millisecond UTC response deadlines and automated escalation monitoring.
- **Resilience & Quarantine:** Exponential retry recovery for downstream outages and a persistent Dead Letter Queue (DLQ) for malformed submissions.
- **Verified Testing:** 9 automated QA test suites covering unit, integration, negative security, and live containerized Docker + n8n HTTP execution.

**Tech Stack:** n8n • Node.js 22 LTS • SQLite (WAL) • Docker Compose • REST APIs • SHA-256

👉 **[View Lead-to-CRM Repository →](https://github.com/JK-OmarAI/ai-agent-workflow-demo)**

---

### 2. [Intelligent AP Invoice Audit & Fraud Prevention Pipeline](https://github.com/JK-OmarAI/smart-invoice-audit-pipeline)

> **Classification:** *Independent Reference Implementation (Synthetic Data & Local Mock ERP)*

An automated Accounts Payable (AP) invoice screening and fraud detection engine built with n8n, Node.js 24 LTS, and an isolated Mock ERP service:

- **Mathematical Integrity Engine:** Reconciles line-item quantities, prices, subtotals, and sales taxes within $0.01 precision.
- **Two-Way PO Matching:** Reconciles incoming invoices against ERP purchase orders with configurable ±1% tolerance thresholds.
- **BEC Fraud & Bank Verification:** Validates invoice remittance bank routing against the verified vendor master record, escalating account tampering to fraud review.
- **Cryptographic Idempotency:** SHA-256 material-content vectors identify exact replays and reject conflicting resubmissions with HTTP 409.
- **Automated Triage:** Routes invoices into `AUTO_APPROVED` (simulation), `MANUAL_AUDIT_REQUIRED`, or `REJECTED_FRAUD_ALERT`.
- **Verified Testing:** 8 automated test suites passing 100%, including 11 live containerized Docker + n8n HTTP scenarios.

**Tech Stack:** n8n (17-node graph) • Node.js 24 LTS • Docker Compose • Isolated Mock ERP • API Security

👉 **[View Invoice Audit Repository →](https://github.com/JK-OmarAI/smart-invoice-audit-pipeline)**

---

## 🛠️ Technical Competencies

- **Automation & Workflow Systems:** n8n Workflow Architecture, Webhook Intake Design, Idempotent Processing, Outbox Patterns, Retry & Backoff Logic, Dead Letter Queues (DLQ).
- **Backend & APIs:** Node.js (v22/v24 LTS), REST API Design, Express, Stream-Level Request Limiting, Fail-Closed Authentication.
- **Security & Data Integrity:** Cryptographic Hashing (SHA-256), STRIDE Threat Modeling, Negative Security Testing, Input Sanitization, Secret Segregation.
- **Databases & Storage:** SQLite (WAL mode), Data Normalization, Relational Schema Design, Transient vs. Durable Store Architecture.
- **Infrastructure & Testing:** Docker, Docker Compose, Linux / WSL2, Git Version Control, Automated QA Test Harnesses.

---

## 🎓 Courses & Certificates of Completion

- **AI Engineering Masterclass** — Udemy · 75 hours · completed November 3, 2026. Instructor: Dr. Mahmoud Abdellahi.
