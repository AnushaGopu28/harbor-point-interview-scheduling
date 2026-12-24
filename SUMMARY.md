# Harbor Point Interview Scheduling
## Leadership Summary

**Proposal:** Build an interview scheduling feature inside Harbor Point Jobs.

**Recommendation:** Proceed with the proposed architecture and implement an initial release.

## 1. Business Problem

Recruiters currently need to coordinate interview times between candidates and client hiring managers. This manual process creates scheduling delays, time-zone confusion, missed reminders, and unnecessary communication.

The proposed feature allows recruiters to propose up to five interview slots, candidates to select a time, and hiring managers to confirm the interview.

All three participants receive calendar invitations and reminders. Authorized users can reschedule or cancel interviews, while recruiters can view all interviews associated with their jobs on one dashboard.

## 2. Expected Workload

| Metric | Expected volume |
|---|---:|
| Daily active users | 400,000 |
| Monday peak platform traffic | 460 requests/second |
| Applications per day | 60,000 |
| Interviews per week | 8,000 |
| Average booking rate | 0.0132 bookings/second |
| Estimated peak booking rate | 0.066 bookings/second |
| Reminder emails per week | 48,000 |
| Estimated annual scheduling data growth | Approximately 17 GB |

The booking workload is modest compared with overall platform traffic. The proposed architecture does not require database sharding at launch.

## 3. Proposed Solution

The design uses:

- **Stateless Scheduling API:** Handles interview creation, selection, confirmation, rescheduling, and cancellation.
- **PostgreSQL:** Stores interview records and enforces scheduling consistency.
- **Redis:** Optionally accelerates recruiter dashboard reads.
- **Transactional Outbox:** Ensures database changes and events are recorded together.
- **Durable Message Queue:** Separates booking operations from background processing.
- **Background Workers:** Handle reminders, emails, and calendar synchronization.
- **External Providers:** Deliver email notifications and calendar invitations.

The core booking operation does not wait for external email or calendar services.

## 4. Reliability and Data Protection

The most important correctness control is a PostgreSQL exclusion constraint that prevents overlapping active interviews for the same candidate or hiring manager.

Additional protections include:

- Idempotency keys to prevent duplicate booking operations.
- Version checks to prevent stale reminder and calendar tasks.
- Retries with exponential backoff and random jitter.
- Circuit breakers for unavailable external providers.
- Dead-letter queues for tasks requiring investigation.
- UTC timestamps and IANA time zones for accurate scheduling.
- Role-based access control, encryption, and audit records.
- Database backups and tested failover procedures.

## 5. Proposed Quality Targets

| Measure | Target |
|---|---|
| Booking API availability | 99.9% monthly |
| Booking API latency | p95 ≤ 300 ms |
| Recruiter dashboard latency | p95 ≤ 500 ms for 50 interviews |
| Reminder timeliness | 99% submitted to delivery queue within 5 minutes of due time while provider is healthy |
| Scheduling correctness | Zero overlapping active bookings |

## 6. Main Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Double booking | Database-enforced exclusion constraints |
| Email provider outage | Durable tasks and retry processing |
| Calendar provider outage | Asynchronous synchronization and reconciliation |
| Duplicate notifications | Idempotency keys and delivery tracking |
| Time-zone mistakes | UTC storage and IANA time-zone conversion |
| Worker failure | Recoverable tasks, leases, and monitoring |

Exactly-once delivery cannot be guaranteed with every external email provider. The design uses provider idempotency where supported and documents the possibility of rare duplicate deliveries otherwise.

## 7. Recommendation

Proceed with implementation in stages:

1. Build interview requests, proposed slots, and candidate selection.
2. Add database-enforced conflict prevention and hiring manager confirmation.
3. Introduce asynchronous email and calendar integrations.
4. Add reminders, rescheduling, and cancellation.
5. Complete monitoring, security testing, and failure-recovery testing.
6. Run a controlled pilot before wider release.

This approach delivers the core scheduling capability first while keeping external integrations independent and recoverable.

**Final recommendation:** The proposed system is technically feasible for the supplied workload and provides a reasonable foundation for a reliable first release. Proceed to detailed implementation planning, subject to validation of provider integrations, security requirements, and operational recovery targets.

