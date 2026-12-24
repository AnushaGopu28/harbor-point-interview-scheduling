# Harbor Point Interview Scheduling System

## System Design Document

**Project:** Harbor Point Jobs – Interview Scheduling  
**Document type:** System Design Proposal  
**Status:** Proposed

---

# 1. Executive Overview

Harbor Point Staffing plans to add interview scheduling to its Harbor Point Jobs platform. Recruiters create interview requests and propose available times. Candidates select a suitable slot, and the hiring manager confirms it. After confirmation, the system coordinates calendar invitations and reminders for the candidate, recruiter, and hiring manager. Authorized users can reschedule or cancel interviews, and recruiters can manage bookings through a centralized dashboard.

The proposed solution uses a stateless Scheduling API, PostgreSQL as the authoritative data store, Redis for optional caching, a durable message queue, and background workers for notifications and calendar synchronization. The primary design priorities are preventing overlapping bookings, preserving confirmed interview records, and ensuring external-provider failures do not interrupt core booking operations.

The design supports the scenario workload of 400,000 daily active users, 460 peak platform requests per second, 60,000 daily applications, and 8,000 interviews per week. A highly available PostgreSQL primary and standby are sufficient for the estimated scheduling workload; database sharding is not required initially.

# 2. Goals, Scope, and Requirements

## 2.1 Business Goals

The system will reduce manual coordination, provide a simple desktop and mobile booking experience, support participants in different time zones, prevent overlapping active interviews, deliver invitations and reminders, and give recruiters a centralized view of interviews. Authorized users must be able to reschedule and cancel bookings.

## 2.2 Functional Requirements

| ID | Requirement | Expected behavior |
|---|---|---|
| FR-01 | Propose slots | Recruiters propose up to five available slots. |
| FR-02 | Select slot | Candidates select one proposed slot. |
| FR-03 | Confirm interview | Hiring managers confirm the selected slot. |
| FR-04 | Invitations | Calendar invitations are requested after confirmation. |
| FR-05 | Reminders | Reminders are scheduled 24 hours and 1 hour before the interview for all participants. |
| FR-06 | Reschedule | Authorized users can request a new time. |
| FR-07 | Cancel | Authorized users can cancel interviews. |
| FR-08 | Dashboard | Recruiters view interviews associated with their jobs. |
| FR-09 | Time zones | Participants see interview times in their local time zones. |
| FR-10 | Conflict prevention | Overlapping active bookings are rejected. |
| FR-11 | Status tracking | Users can view proposed, awaiting confirmation, confirmed, cancelled, and completed states. |
| FR-12 | Audit history | The system records who creates, confirms, reschedules, or cancels interviews. |

## 2.3 Out of Scope

The initial release excludes video-conferencing hosting, AI candidate ranking, automatic interviewer selection, payroll or hiring decisions, full calendar application functionality, complex recurring schedules, and integration with every calendar provider. The first release focuses on reliable scheduling and selected email and calendar integrations.

# 3. Non-Functional Requirements and Security

| Category | Target |
|---|---|
| Booking API latency | p95 ≤ 300 ms; p99 ≤ 700 ms |
| Recruiter dashboard latency | p95 ≤ 500 ms for 50 interviews |
| Booking availability | 99.9% monthly SLO |
| Scheduling correctness | Zero overlapping active bookings for the same candidate, hiring manager, or recruiter |
| Reminder timeliness | 99% submitted to the delivery queue within 5 minutes of due time while the provider is healthy |
| Data durability | Committed bookings survive application-server failures |
| Recovery Point Objective | RPO ≤ 5 minutes |
| Recovery Time Objective | RTO ≤ 60 minutes |
| Security | HTTPS, encryption at rest, and role-based access control |
| Scalability | Support peak workload without synchronous external-provider dependencies |

The availability objective applies to the core booking API. Email or calendar outages must not make booking unavailable when the database transaction succeeds.

## 3.1 Consistency

Interview booking requires strong consistency. Two concurrent requests must not create overlapping active reservations involving the same candidate, hiring manager, or recruiter. PostgreSQL transactions and exclusion constraints enforce these rules; application-level availability checks alone are insufficient because concurrent requests can pass the same check.

Redis may serve short-lived dashboard data, but all booking and conflict decisions use the PostgreSQL primary.

## 3.2 Security and Data Protection

All application communication uses HTTPS. Database storage and backups are encrypted at rest. Role-based access control distinguishes candidates, recruiters, and hiring managers, and every read or scheduling action is authorized against the relevant interview and job. Provider credentials are stored in a secrets manager rather than source code or logs.

Audit events record important scheduling actions. Logs exclude passwords, authentication tokens, private calendar contents, and unnecessary personal information. Data retention and deletion follow organizational policies. Rate limits, request-size limits, input validation, and secure session handling protect public API endpoints.

# 4. Workload Estimates and Capacity

The scenario provides 400,000 daily active users, 460 peak platform requests per second, 60,000 applications per day, and 8,000 interviews per week. The 460 requests per second represents total platform traffic, not scheduling API traffic.

## 4.1 Booking Rate

A week contains 604,800 seconds. The average booking rate is:

`8,000 / 604,800 = 0.0132 bookings/second`

Using a five-times peak planning factor:

`0.0132 × 5 = 0.066 bookings/second`

This is well below one booking per second. The peak factor is an assumption to validate against production traffic.

## 4.2 Reminder Volume

Each interview has three participants, and each participant receives two reminders:

`3 participants × 2 reminders = 6 emails per interview`

Weekly reminder volume is `8,000 × 6 = 48,000 emails`. The average delivery rate is `48,000 / 604,800 = 0.0794 emails/second`; the five-times peak estimate is approximately `0.397 emails/second`. A small worker pool can handle the initial volume and scale horizontally when queue depth or oldest-message age rises. This estimate excludes invitations, rescheduling notices, and cancellations.

## 4.3 Storage and Scaling Decision

Assuming 20 KB of logical scheduling data per interview, including interview, participant, reminder, delivery, and audit metadata:

- Annual interviews: `8,000 × 52 = 416,000`
- Logical annual storage: `416,000 × 20 KB = 8.32 GB`
- With approximately twice that amount for indexes and overhead: `16.64 GB`, or about 17 GB per year.

This excludes backups, attachments, and unrelated platform data. Actual growth must be monitored after launch.

The initial deployment uses multiple stateless API instances, a highly available PostgreSQL primary and standby, a durable queue, and a small asynchronous worker pool. Indexing, query optimization, and connection pooling are preferred before sharding. Worker capacity scales using queue depth and oldest-message age, while respecting provider rate limits.

# 5. High-Level Architecture

## 5.1 Components

The architecture separates synchronous booking operations from slower external operations. The architecture diagram source is `diagrams/architecture.mmd`, with the exported image at `diagrams/architecture.svg`.

1. **Client applications:** Responsive web and mobile interfaces for candidates, recruiters, and hiring managers.
2. **CDN:** Serves static JavaScript, CSS, and images. Authenticated data and dynamic booking operations are not publicly cached.
3. **Load balancer/API gateway:** Terminates HTTPS, routes traffic to healthy API instances, and provides authentication enforcement, rate limiting, request-size limits, and health checks.
4. **Scheduling API:** A stateless service that creates requests, proposes slots, processes selections and confirmations, validates permissions and conflicts, handles rescheduling and cancellation, and serves recruiter dashboards.
5. **PostgreSQL:** The source of truth for requests, slots, interviews, participants, reminders, idempotency keys, audit events, calendar synchronization, and outbox events.
6. **Redis:** An optional cache for dashboard summaries and recently viewed interviews. Cache data is never authoritative for booking decisions. If Redis fails, reads fall back to PostgreSQL.
7. **Transactional outbox:** Stores an event in the same database transaction as each business change. A relay later publishes unpublished events to the queue.
8. **Durable message queue:** Holds notification, reminder, and calendar tasks independently of API requests. Repeatedly failing messages move to a dead-letter queue.
9. **Background workers:** Reminder, email, and calendar workers process queued work independently and scale according to backlog.
10. **Provider adapters:** Isolate email and calendar APIs from scheduling logic and apply timeouts, retries, idempotency, and circuit breakers.

PostgreSQL uses a primary and standby in separate availability zones, automated backups, and point-in-time recovery. A read replica may be added later if reporting traffic requires it.

## 5.2 Booking Request Flow

1. A recruiter creates an interview request and proposes up to five slots.
2. The candidate selects one proposed slot.
3. The API authenticates the user and validates permissions and request state.
4. PostgreSQL checks conflicts and records the selected slot as awaiting confirmation within a transaction.
5. The hiring manager confirms the selected time.
6. PostgreSQL marks the interview confirmed and inserts an outbox event in the same transaction.
7. The API returns the committed booking status without waiting for email or calendar providers.
8. The outbox relay publishes the event to the durable queue.
9. Email and calendar workers process invitations and synchronization.
10. The system schedules reminders for all three participants.

The interface can show “Interview confirmed — calendar invitation pending” while synchronization is incomplete. A booking is never displayed as confirmed unless its database transaction commits.

# 6. Database Design and Booking Consistency

## 6.1 Database Choice and Tables

PostgreSQL is selected for ACID transactions, foreign keys, row-level locking, unique constraints, and exclusion constraints. The principal tables are:

| Table | Purpose and key fields |
|---|---|
| `interview_requests` | Recruiter requests: request, job, recruiter, candidate, manager IDs, status, timestamps. |
| `proposed_slots` | Proposed times: slot, request IDs, UTC start/end, status. |
| `interviews` | Selected/confirmed booking: interview, request, selected slot, participant IDs, UTC times, status, version. |
| `interview_participants` | Participant role and IANA time-zone identifier. |
| `reminders` | Participant, reminder type, interview version, UTC due time, status, idempotency key. |
| `calendar_sync` | Provider, external event ID, synchronization status, last attempt. |
| `outbox_events` | Aggregate ID, event type, payload, creation and publication timestamps. |
| `idempotency_keys` | Actor, operation, request hash, response reference, creation time. |
| `audit_events` | Interview, actor, action, details, timestamp. |

UUIDs are used for primary keys and timestamps use `TIMESTAMPTZ`. Foreign keys preserve relationships. The interview `version` increases when booking details change so workers can identify obsolete tasks.

Important integrity rules include one interview per request, one interview per selected slot, one participant row per user per interview, and unique reminder identity by interview, participant, reminder type, and interview version. Each request may contain at most five proposed slots; slot creation locks the parent request within a transaction to enforce that limit.

## 6.2 Indexes

Indexes support recruiter and candidate upcoming-interview views and due-reminder processing:

```sql
CREATE INDEX idx_interviews_recruiter_upcoming
ON interviews (recruiter_id, starts_at_utc)
WHERE status IN ('pending_confirmation', 'confirmed');

CREATE INDEX idx_interviews_candidate_upcoming
ON interviews (candidate_id, starts_at_utc)
WHERE status IN ('pending_confirmation', 'confirmed');

CREATE INDEX idx_reminders_due
ON reminders (due_at_utc)
WHERE status = 'pending';
```

Additional indexes support foreign-key lookups and measured query patterns. `EXPLAIN ANALYZE` with representative workloads is used to assess query performance. Indexes are added selectively because they increase storage and write overhead.

## 6.3 Preventing Double Booking

Application checks cannot prevent all races between concurrent requests. PostgreSQL exclusion constraints enforce non-overlap for active interviews. Enable `btree_gist` and create a half-open time range:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE interviews
ADD COLUMN interview_period tstzrange
GENERATED ALWAYS AS (
    tstzrange(starts_at_utc, ends_at_utc, '[)')
) STORED;
```

The `[)` range includes the start and excludes the end, so back-to-back interviews are allowed. Apply constraints to candidates, hiring managers, and recruiters:

```sql
ALTER TABLE interviews
ADD CONSTRAINT no_candidate_overlap
EXCLUDE USING gist (
    candidate_id WITH =,
    interview_period WITH &&
)
WHERE (status IN ('pending_confirmation', 'confirmed'));

ALTER TABLE interviews
ADD CONSTRAINT no_manager_overlap
EXCLUDE USING gist (
    hiring_manager_id WITH =,
    interview_period WITH &&
)
WHERE (status IN ('pending_confirmation', 'confirmed'));

ALTER TABLE interviews
ADD CONSTRAINT no_recruiter_overlap
EXCLUDE USING gist (
    recruiter_id WITH =,
    interview_period WITH &&
)
WHERE (status IN ('pending_confirmation', 'confirmed'));
```

The `&&` operator detects overlapping ranges. Required participant and time fields are `NOT NULL`, and a check constraint enforces `ends_at_utc > starts_at_utc`. The managed PostgreSQL service must support `btree_gist`, which must be verified before deployment. When a concurrent request violates a constraint, the API returns HTTP `409 Conflict` and asks the user to choose another time.

## 6.4 Booking Transaction and Idempotency

The API authenticates the actor, checks permissions, and validates the idempotency key. A matching retry returns the original result; reusing the same key with a different request payload returns HTTP `409 Conflict`.

Within a short PostgreSQL transaction, the API locks the request and selected slot using `SELECT ... FOR UPDATE`, verifies that the slot belongs to the request and remains available, creates or updates the reservation, and relies on exclusion constraints for conflict enforcement. It updates request and slot status, inserts audit and outbox events, stores the idempotency result, and commits. If any required operation fails, the transaction rolls back.

External email and calendar calls never run inside the booking transaction. The outbox relay publishes events after commit. Since publication and delivery can be repeated, consumers must be idempotent.

# 7. Time Zones, Reminders, and Calendar Synchronization

## 7.1 Time Zones and Daylight Saving Time

Interview start and end times are stored in UTC using `TIMESTAMPTZ`. Each participant's preferred time zone is stored as an IANA identifier, such as `America/New_York` or `Europe/London`. The frontend renders the same UTC instant in each participant's local time zone.

The application uses a time-zone-aware library and IANA time-zone database. During spring-forward transitions, some local times do not exist; during fall-back transitions, some occur twice. Nonexistent times are rejected. For ambiguous times, the interface presents both valid choices and their UTC offsets. The resolved UTC instant is authoritative.

## 7.2 Reminders and Duplicate Prevention

Each confirmed interview creates six logical reminders: 24 hours and 1 hour before the interview for the candidate, recruiter, and hiring manager. Due times are calculated from the interview's UTC start. In this design, 24 hours means exactly 24 elapsed hours, not the same local clock time on the previous calendar day.

A stable reminder identity uses interview ID, participant ID, reminder type, and interview version. A unique database constraint prevents duplicate logical reminder records. Email workers use stable idempotency keys and store provider message IDs and delivery status.

Workers claim due reminders with row locking, for example `FOR UPDATE SKIP LOCKED`. They mark a reminder as processing, commit the claim, submit the email, then record the provider response and mark it sent or schedule a retry. Each claim has a `lease_expires_at` value. A recovery process reclaims expired leases after worker crashes.

Exactly-once email delivery cannot be guaranteed across all providers. Provider idempotency or message lookup is used where available. Otherwise processing is at least once, and a rare duplicate email may occur if a worker crashes after provider acceptance but before recording success.

## 7.3 Rescheduling and Cancellation

Rescheduling is performed in one transaction. The API authorizes the actor, checks the new time, reserves the new time before releasing the old one, updates interview timestamps, increments the version, cancels old-version reminders, creates new reminders, and inserts audit and outbox events. If the new time conflicts, the transaction fails and the existing booking remains unchanged.

Workers compare a task's interview version and status with the current database record. Obsolete reminder and calendar tasks are ignored or marked obsolete. Cancellation updates the interview status, cancels pending reminders, and writes audit and outbox events in one transaction. Workers then notify participants and request cancellation of the external calendar event. Cancelled interviews are excluded from active conflict checks.

## 7.4 Calendar Synchronization

Dedicated calendar workers create events after confirmation, update existing events after rescheduling, and cancel events after cancellation. External event identifiers and synchronization status are stored in `calendar_sync`.

Each task carries the interview ID and version. Before applying it, a worker checks the current interview state so an old task cannot overwrite a newer change. Stable idempotency keys based on interview ID, operation, and version help prevent duplicate events. Provider idempotency or existing-event lookup is used when supported.

Calendar calls use timeouts, exponential retries, jitter, circuit breakers, dead-letter handling, and periodic reconciliation. A provider outage never reverses a valid PostgreSQL booking. The dashboard shows the interview as confirmed while synchronization is pending or failed. When the provider recovers, workers retry and reconcile external events against current interview records.

# 8. Failure Handling and Recovery

The system protects confirmed bookings and recovers from failures using transactions, durable queues, idempotency, bounded retries, timeouts, and monitoring.

| Failure | Behavior and recovery |
|---|---|
| Email provider outage | Booking continues; queued notifications retry with backoff and jitter. |
| Calendar provider outage | Interviews remain confirmed; synchronization retries and reconciles after recovery. |
| Worker crash | Expired processing leases are reclaimed and unfinished tasks retried. |
| Outbox relay crash | Unpublished events remain in PostgreSQL and are republished after restart; consumers handle duplicates idempotently. |
| Crash after email submission | Delivery may be uncertain; provider lookup/idempotency is used where available, otherwise rare duplicates are possible. |
| PostgreSQL primary failure | Booking may pause during failover; standby promotion occurs only after safety checks. |
| Duplicate booking request | Idempotency returns the original result for matching retries. |
| Concurrent overlapping booking | Exclusion constraints reject the conflicting transaction. |
| Rescheduling conflict | Update is rejected and existing booking remains unchanged. |
| Outdated reminder | Worker checks current interview version and status before sending. |
| Redis failure | Dashboard reads fall back to PostgreSQL. |
| Queue backlog | Worker capacity increases within provider rate limits. |

## 8.1 Retries and Circuit Breakers

Email and calendar calls have explicit timeouts. Temporary failures use exponential backoff with random jitter; an example sequence is 1, 2, 4, and 8 seconds, subject to configured maximum delay and retry limits. Jitter prevents synchronized retry bursts. Permanent errors, such as invalid recipient addresses, are not retried indefinitely. Messages exceeding the retry limit move to a dead-letter queue for investigation and controlled replay.

Circuit breakers have three states: **closed** allows normal requests; **open** temporarily stops calls after failures exceed a threshold; **half-open** permits limited test calls to determine whether the provider recovered. A failing calendar integration therefore does not block booking.

## 8.2 Database and Queue Recovery

PostgreSQL uses a primary and standby in separate availability zones. During primary failure, monitoring detects the outage, the failover process checks replication state, and the old primary is isolated or fenced to prevent split-brain writes. The standby is promoted, the application reconnects through the database service endpoint, and health checks verify booking transactions before traffic returns. The recovered old primary is resynchronized before rejoining as a standby.

The proposed RPO is no more than 5 minutes of potential data loss and the proposed RTO is 60 minutes. These are design targets, not guarantees; actual recovery depends on configuration, replication state, and failure type. Regular failover exercises validate them.

Queue monitoring tracks depth, oldest-message age, processing rate, retry rate, and dead-letter count. Additional workers can reduce backlog, but scaling must respect provider rate limits. If Redis fails, reads fall back to PostgreSQL. If email or calendar services fail, confirmed bookings remain available while background work is retried. The system never reports a booking as confirmed before its database transaction commits.

# 9. Observability and Monitoring

Observability combines metrics, structured logs, distributed traces, dashboards, synthetic checks, and automated alerts.

## 9.1 Indicators and Objectives

| Indicator | Measurement and purpose |
|---|---|
| Booking success | Successful bookings divided by valid attempts; measures reliability. |
| API latency | p50, p95, and p99 response times; identifies slow requests. |
| Dashboard latency | p95 response time; measures recruiter experience. |
| Reminder timeliness | Percentage submitted within 5 minutes of due time. |
| Calendar synchronization delay | Time from booking change to successful synchronization. |
| Queue age | Age of oldest unprocessed message. |
| Retry/dead-letter rate | Detects worker and provider failures. |
| Booking conflicts | Rejected overlaps; helps monitor scheduling correctness. |

The proposed SLOs are 99.9% monthly booking API availability, booking API p95 at or below 300 ms, dashboard p95 at or below 500 ms for 50 interviews, 99% of reminders submitted to the delivery queue within 5 minutes of due time while the provider is healthy, and zero overlapping active interviews for the same candidate or hiring manager. Email and calendar provider outages are measured separately from booking API availability when the database transaction succeeds.

## 9.2 Alerts and Synthetic Checks

| Alert | Trigger | Severity |
|---|---|---|
| Booking API errors | More than 1% of valid requests fail for 5 minutes, or sustained high error-budget burn | Critical |
| Reminder delay | Oldest due reminder is more than 10 minutes overdue | High |
| Calendar synchronization | Oldest pending task exceeds 15 minutes, or provider failures exceed 20% for 10 minutes | High |

A 99.9% monthly availability SLO allows approximately 43.8 minutes of unavailability in a 30.4-day month. A 14.4x error-budget burn rate sustained across both a 5-minute and 1-hour window triggers a critical alert. Slower burn rates are reviewed for gradual degradation.

A synthetic scheduling workflow runs every 5 minutes in a dedicated test tenant or environment. It creates a test request, selects a slot, verifies the booking in PostgreSQL, checks outbox creation and background processing, tests email and calendar sandbox integrations, and cancels the test interview. Two consecutive failures trigger an alert. Sandbox providers and test data prevent real participants from receiving test invitations.

## 9.3 Logs, Traces, and Dashboards

Structured logs include request, interview, and event IDs; worker ID and operation; processing status; error category; and provider response category. A correlation ID follows work through the API, outbox relay, queue, and workers. Distributed traces identify slow database queries, queue delays, and external-provider latency. Logs must not contain passwords, authentication tokens, private calendar contents, or unnecessary candidate data.

The engineering dashboard displays booking volume and success/failure rates, API p95 and p99 latency, PostgreSQL connection usage and query latency, queue depth and oldest-message age, worker throughput, reminder timeliness, calendar synchronization status, retry and dead-letter counts, and Redis availability/cache hit rate. These views help locate whether an incident originates in the application, database, queue, workers, or an external provider.

## 9.4 Incident Response

When a critical alert fires, the on-call engineer acknowledges it, identifies the affected service, and reviews dashboards, logs, and traces. The engineer determines whether booking correctness or background delivery is affected, stops unsafe retries or disables a failing integration when necessary, and restores service through rollback, failover, or controlled worker recovery. The team verifies booking, reminder, and calendar consistency, communicates impact and recovery status, and completes a blameless post-incident review with preventive actions.

The primary operational objective is to protect interview booking correctness while restoring normal service.
