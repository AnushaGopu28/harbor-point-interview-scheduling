# Harbor Point Interview Scheduling System

A system design proposal for adding interview scheduling to the Harbor Point Jobs platform.

## Project Overview

Harbor Point Staffing wants to simplify interview coordination between recruiters, candidates, and client hiring managers.

This proposal designs a scheduling system that allows:

- Recruiters to propose up to five interview slots.
- Candidates to select a suitable time.
- Hiring managers to confirm the selected interview.
- All three participants to receive calendar invitations and reminders.
- Authorized users to reschedule or cancel interviews.
- Recruiters to view interviews associated with their jobs on one dashboard.

The design focuses on scheduling correctness, reliability, scalability, time-zone handling, and secure data management.

## Business Workload

The proposed system is designed around the supplied workload:

- 400,000 daily active users.
- 460 requests per second of Monday peak platform traffic.
- 60,000 applications per day.
- 8,000 interviews per week.

## Architecture

The proposed architecture uses:

- Stateless application services.
- PostgreSQL as the primary source of truth.
- Redis for optional dashboard caching.
- A transactional outbox.
- A durable message queue.
- Background workers for reminders, email, and calendar synchronization.

The booking process is kept separate from external email and calendar operations so provider failures do not prevent valid bookings.

## Repository Structure

```text
harbor-point-interview-scheduling/
│
├── README.md
├── DESIGN.md
├── SUMMARY.md
│
└── diagrams/
    └── architecture.mmd
```

## Project Documents

| File | Description |
|---|---|
| [DESIGN.md](DESIGN.md) | Detailed system design, requirements, estimates, architecture, database design, reliability, and monitoring. |
| [SUMMARY.md](SUMMARY.md) | One-page leadership proposal and recommendation. |
| [Architecture diagram](diagrams/architecture.mmd) | Editable Mermaid architecture diagram source. |

## Key Design Decisions

1. PostgreSQL enforces scheduling conflict prevention using database constraints.
2. Interview timestamps are stored in UTC, with IANA time zones for participant display.
3. A transactional outbox prevents database updates and event publication from becoming inconsistent.
4. Background workers handle reminders, email, and calendar operations.
5. Idempotency keys protect booking operations against duplicate requests.
6. Retries, timeouts, circuit breakers, and dead-letter queues support failure recovery.
7. Database sharding is deferred because the estimated initial workload does not justify its complexity.

## Reliability Targets

- Booking API availability: 99.9% monthly.
- Booking API latency: p95 at or below 300 ms.
- Recruiter dashboard latency: p95 at or below 500 ms for 50 interviews.
- Reminder timeliness: 99% submitted to the delivery queue within 5 minutes of their due time while the provider is healthy.
- Scheduling correctness: zero overlapping active interviews for the same candidate or hiring manager.

## Scope and Limitations

This is a system design proposal, not a production implementation.

The design assumes selected email and calendar providers will be integrated through asynchronous workers. Provider-specific API behavior, rate limits, idempotency support, and operational recovery targets must be validated before production deployment.

Exactly-once external email delivery cannot be guaranteed across all providers. The design uses idempotency where supported and documents the remaining delivery uncertainty.

## AI Use Disclosure

AI assistance was used to help organize the system design, explain architecture concepts, develop workload estimates, and review reliability considerations. The project design and final decisions should be reviewed and understood by the author.

## Project Status

The system design proposal includes:

- Functional and non-functional requirements.
- Workload and storage estimates.
- High-level architecture.
- Database tables, indexes, and conflict prevention.
- Time-zone and reminder handling.
- Calendar synchronization.
- Failure handling and recovery.
- Observability, monitoring, and alerting.
- Leadership summary.


