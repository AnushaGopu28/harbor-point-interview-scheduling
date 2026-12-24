# Harbor Point Interview Scheduling System
## System Design Document

**Project:** Harbor Point Jobs – Interview Scheduling  
**Document type:** System Design Proposal  
**Status:** Proposed  
**Purpose:** Evaluate the architecture, scalability, reliability, security, and operational requirements for adding interview scheduling to Harbor Point Jobs.

---

# 1. Executive Overview

Harbor Point Staffing plans to introduce interview scheduling into its Harbor Point Jobs platform. Recruiters will propose interview times, candidates will select a suitable slot, and client hiring managers will confirm the selection.

After confirmation, the system will coordinate calendar invitations and reminders for all three participants. Authorized users can also reschedule or cancel interviews, while recruiters can view their interviews through a centralized dashboard.

The proposed architecture uses a stateless Scheduling API, PostgreSQL as the primary source of truth, Redis for optional caching, and asynchronous workers for email, reminders, and calendar synchronization.

The most important design priorities are preventing double bookings and ensuring that external provider failures do not interrupt core booking operations. PostgreSQL enforces scheduling conflicts through database constraints rather than relying solely on application-level checks.

The design supports the supplied workload of 400,000 daily active users, 460 peak platform requests per second, 60,000 daily applications, and 8,000 weekly interviews.

A highly available PostgreSQL primary and standby provide the initial database architecture. Sharding is unnecessary for the estimated scheduling workload and can be reconsidered if measured capacity requires it.

# 2. Goals and Scope

## 2.1 Business Goals

The system aims to:

- Reduce manual coordination between recruiters, candidates, and hiring managers.
- Provide a straightforward desktop and mobile booking experience.
- Support participants across different time zones.
- Prevent overlapping active interviews.
- Deliver calendar invitations and reminders reliably.
- Provide recruiters with a centralized interview dashboard.
- Allow authorized users to reschedule and cancel interviews.

## 2.2 Functional Requirements

| ID | Requirement | Expected behavior |
|---|---|---|
| FR-01 | Propose slots | Recruiters propose up to five available slots. |
| FR-02 | Select slot | Candidates select one proposed slot. |
| FR-03 | Confirm interview | Hiring managers confirm the selected slot. |
| FR-04 | Invitations | Calendar invitations are sent after confirmation. |
| FR-05 | Reminders | Reminders are scheduled 24 hours and 1 hour before interviews. |
| FR-06 | Reschedule | Authorized users can request a new time. |
| FR-07 | Cancel | Authorized users can cancel interviews. |
| FR-08 | Dashboard | Recruiters view interviews associated with their jobs. |
| FR-09 | Time zones | Participants see times in their local time zones. |
| FR-10 | Conflict prevention | Overlapping active bookings are rejected. |
| FR-11 | Status tracking | Users can view proposed, awaiting confirmation, confirmed, cancelled, and completed statuses. |
| FR-12 | Audit history | The system records who creates, confirms, reschedules, or cancels interviews. |

## 2.3 Out of Scope

The initial release excludes:

- Video conferencing and meeting-room hosting.
- AI-based candidate ranking or recommendations.
- Automatic interviewer selection.
- Payroll, employment eligibility, and hiring decisions.
- Full calendar application functionality.
- Complex recurring interview schedules.
- Integration with every calendar provider.

The first release focuses on reliable scheduling and integration with selected email and calendar providers.

# 3. Non-Functional Requirements

The system must meet the following performance, availability, reliability, and security targets.

| Category | Target |
|---|---|
| Booking API latency | p95 ≤ 300 ms; p99 ≤ 700 ms |
| Recruiter dashboard latency | p95 ≤ 500 ms for 50 interviews |
| Booking availability | 99.9% monthly SLO |
| Scheduling correctness | Zero overlapping active bookings for the same candidate or hiring manager |
| Reminder timeliness | 99% submitted to the delivery queue within 5 minutes of the due time while the provider is healthy |
| Data durability | Committed bookings survive application-server failures |
| Recovery Point Objective | RPO ≤ 5 minutes |
| Recovery Time Objective | RTO ≤ 60 minutes |
| Security | HTTPS, encryption at rest, and role-based access control |
| Scalability | Support the supplied peak workload without synchronous external-provider dependencies |

The 99.9% availability objective applies to the core booking API. Email and calendar provider outages must not make booking unavailable when the database transaction succeeds.

## 3.1 Consistency Requirements

Interview booking requires strong consistency. Two candidates must never receive confirmed reservations for overlapping periods involving the same candidate or hiring manager.

PostgreSQL enforces these rules using exclusion constraints within transactions. Application-level availability checks alone are insufficient because concurrent requests may pass the same check.

Dashboard reads may use short-lived Redis caching, but all booking and conflict decisions must use the primary database.

## 3.2 Security and Data Protection

The system applies the following controls:

- HTTPS for application communication.
- Encryption at rest for database storage and backups.
- Role-based access control for candidates, recruiters, and hiring managers.
- Authorization checks before accessing interview information or performing scheduling actions.
- Secrets management for email and calendar credentials.
- Exclusion of passwords, tokens, and unnecessary personal information from logs.
- Audit records for important scheduling operations.
- Data retention and deletion according to organizational policies.

# 4. Workload Estimates

The estimates use the workload provided in the project scenario to determine the scheduling service's initial capacity requirements.

## 4.1 Given Workload

| Metric | Value |
|---|---:|
| Daily active users | 400,000 |
| Peak platform traffic | 460 requests/second |
| Applications per day | 60,000 |
| Interviews per week | 8,000 |
| Participants per interview | 3 |
| Reminders per participant | 2 |

The 460 requests per second represents total platform traffic, not scheduling API traffic.

## 4.2 Booking Request Rate

The system handles approximately 8,000 interviews per week.

Weekly duration = 604,800 seconds.

Average booking rate:

8,000 / 604,800 = 0.0132 bookings/second.

Assuming a five-times peak factor:

0.0132 × 5 = 0.066 bookings/second.

This estimate is below one booking per second. The five-times factor is a planning assumption and should be validated against production traffic.

## 4.3 Reminder Email Rate

Each interview has three participants, each receiving reminders 24 hours and 1 hour before the interview.

Reminders per interview:

3 × 2 = 6 emails.

Weekly reminder volume:

8,000 × 6 = 48,000 emails.

Average delivery rate:

48,000 / 604,800 = 0.0794 emails/second.

Estimated peak rate using the five-times factor:

0.0794 × 5 = 0.397 emails/second.

A small worker pool can initially handle this estimated workload. Workers can scale horizontally when queue depth or message age increases.

These figures exclude initial invitations, rescheduling notifications, cancellations, and other transactional messages.

## 4.4 Annual Data Storage

Assume approximately 20 KB of logical scheduling data per interview, including interview records, participant references, reminders, delivery status, and audit metadata.

Annual interview volume:

8,000 × 52 = 416,000 interviews.

Annual logical storage:

416,000 × 20 KB = 8.32 GB.

Allowing twice that amount for indexes, metadata, and database overhead:

8.32 × 2 = 16.64 GB.

The estimated annual database growth is approximately **17 GB**. This excludes backups, attachments, provider storage, and unrelated platform data. Actual usage should be monitored after launch.

## 4.5 Capacity and Scaling Decision

The estimated scheduling workload does not justify database sharding initially.

The system will start with:

- Multiple stateless Scheduling API instances.
- A highly available PostgreSQL primary and standby.
- A durable message queue.
- A small pool of asynchronous workers.
- Horizontal worker scaling based on queue depth and oldest-message age.

Initial database scaling will rely on indexing, query optimization, and connection pooling. Sharding can be reconsidered if measured database capacity becomes a bottleneck.

# 5. High-Level Architecture

## 5.1 Architecture Overview

The system uses a layered architecture with responsive client applications, a stateless Scheduling API, PostgreSQL, optional Redis caching, a durable message queue, and background workers.

Synchronous booking operations are separated from asynchronous email and calendar operations. This ensures external-provider failures do not block core scheduling.

The architecture diagram is available at `diagrams/architecture.mmd`, with its exported image at `diagrams/architecture.svg`.

## 5.2 Client Applications

The responsive web and mobile interfaces support three user types:

- **Candidates:** Review proposed slots and select an interview time.
- **Recruiters:** Create interview requests, propose slots, and manage interviews through a dashboard.
- **Hiring managers:** Confirm selected interview times and perform authorized scheduling changes.

All backend communication uses HTTPS.

## 5.3 CDN

A Content Delivery Network (CDN) serves static frontend assets such as JavaScript, CSS, and images. This reduces application-server load and improves content delivery.

Authenticated user data and dynamic booking operations are not publicly cached.

## 5.4 Load Balancer and API Gateway

An HTTPS load balancer distributes requests across healthy Scheduling API instances.

The API gateway provides authentication, rate limiting, request-size limits, and request routing. Health checks prevent unhealthy application instances from receiving traffic.

## 5.5 Scheduling API

The stateless Scheduling API handles the core business operations:

- Create interview requests and propose up to five slots.
- Process candidate selections and hiring manager confirmations.
- Validate permissions and scheduling conflicts.
- Reschedule and cancel interviews.
- Provide interview information for recruiter dashboards.

Database transactions are kept short. The API does not wait for external email or calendar providers before responding. Multiple stateless instances can scale horizontally.

## 5.6 PostgreSQL Database

PostgreSQL is the system of record for interview requests, slots, interviews, participants, reminders, idempotency keys, audit events, calendar synchronization, and outbox events.

Transactions, foreign keys, and exclusion constraints enforce data integrity and prevent overlapping bookings.

A highly available primary and standby replica in separate availability zones support recovery. Automated backups and point-in-time recovery provide additional protection.

All booking and conflict decisions use the primary database. A read replica may be introduced later if reporting traffic increases.

## 5.7 Redis Cache

Redis optionally caches recruiter dashboard summaries and recently viewed interviews to reduce repeated database reads.

Cached information is never authoritative for booking availability or conflict checks. PostgreSQL remains the source of truth.

Short expiration periods and invalidation after scheduling changes limit stale data. If Redis becomes unavailable, the application reads directly from PostgreSQL.

## 5.8 Transactional Outbox

The transactional outbox keeps database changes and event publication consistent.

When an interview changes, the Scheduling API writes the business update and corresponding outbox event in the same PostgreSQL transaction.

A separate relay publishes unpublished events to the durable queue and retries after failures. Events may be delivered more than once, so downstream workers must be idempotent.

## 5.9 Durable Message Queue

The durable queue holds asynchronous tasks for confirmations, rescheduling, cancellations, reminders, email notifications, and calendar synchronization.

It separates background processing from API requests. Tasks remain available for retry during temporary provider failures.

Messages that repeatedly fail are moved to a dead-letter queue for investigation and controlled replay.

## 5.10 Background Workers

Three worker types handle asynchronous processing:

- **Reminder Scheduler:** Finds reminders approaching their due time and publishes delivery tasks.
- **Email Workers:** Send confirmations, reminders, rescheduling notices, and cancellation notifications using retries with exponential backoff and random jitter.
- **Calendar Workers:** Create, update, or cancel external calendar events and record synchronization status.

Workers scale independently based on queue depth and the age of the oldest pending message.

## 5.11 External Email and Calendar Providers

Provider adapters isolate email and calendar-specific integration logic from scheduling business logic.

Provider calls use timeouts, retries, and circuit breakers. If a provider is unavailable, interview data remains safely stored in PostgreSQL while background tasks are retried.

The interface can display a status such as **"Interview confirmed — calendar invitation pending"** until synchronization succeeds.

## 5.12 Request Flow

A typical interview booking follows this sequence:

1. The recruiter creates an interview request and proposes available slots.
2. The candidate selects one of the proposed slots.
3. The Scheduling API validates the request and participant permissions.
4. PostgreSQL checks scheduling conflicts and records the selected slot as awaiting confirmation within a transaction.
5. The hiring manager confirms the selected interview time.
6. PostgreSQL updates the interview status to confirmed and writes an outbox event in the same transaction.
7. The API returns the confirmed booking status without waiting for external providers.
8. The outbox relay publishes the event to the durable queue.
9. Email and calendar workers process invitations and calendar synchronization.
10. The system schedules reminders for the candidate, recruiter, and hiring manager.

This design keeps booking operations independent of external providers while allowing notifications and calendar synchronization to recover from temporary failures.

# 6. Database Design

## 6.1 Database Selection

PostgreSQL is the primary database and system of record for interview scheduling.

It supports ACID transactions, foreign keys, unique constraints, row-level locking, and exclusion constraints. These features are important for maintaining scheduling consistency and preventing overlapping interviews.

The initial deployment uses a highly available primary database and a standby replica. Sharding is unnecessary for the estimated workload.

## 6.2 Main Database Tables

The database uses nine main tables:

| Table | Purpose | Important fields |
|---|---|---|
| `interview_requests` | Stores recruiter-created requests. | `request_id`, `job_id`, `recruiter_id`, `candidate_id`, `hiring_manager_id`, `status`, timestamps |
| `proposed_slots` | Stores available times proposed by recruiters. | `slot_id`, `request_id`, `starts_at_utc`, `ends_at_utc`, `status` |
| `interviews` | Stores selected and confirmed interviews. | `interview_id`, `request_id`, `selected_slot_id`, participant IDs, start/end times, `status`, `version` |
| `interview_participants` | Stores participant roles and time zones. | `participant_id`, `interview_id`, `user_id`, `role`, `timezone` |
| `reminders` | Tracks scheduled reminder deliveries. | `reminder_id`, `interview_id`, `participant_id`, `reminder_type`, `interview_version`, `due_at_utc`, `status`, `idempotency_key` |
| `calendar_sync` | Tracks external calendar synchronization. | `sync_id`, `interview_id`, `provider`, `external_event_id`, `sync_status`, `last_attempt_at` |
| `outbox_events` | Stores events awaiting queue publication. | `event_id`, `aggregate_id`, `event_type`, `payload`, `created_at`, `published_at` |
| `idempotency_keys` | Prevents duplicate API operations. | `idempotency_key`, `actor_id`, `operation`, `request_hash`, `response_reference`, `created_at` |
| `audit_events` | Records important scheduling actions. | `audit_id`, `interview_id`, `actor_id`, `action`, `details`, `created_at` |

Primary keys use UUIDs, and timestamps use PostgreSQL `TIMESTAMPTZ`. Foreign keys maintain relationships between requests, interviews, participants, reminders, and related records.

The `interviews.version` field increases when important interview details change. Background workers use it to identify outdated tasks after rescheduling.

Important integrity rules include:

- Each request produces at most one interview.
- A proposed slot can be selected by at most one interview.
- Each interview has only one participant record per user.
- Each interview has at most one calendar synchronization record per provider.
- The actor, operation, and idempotency key combination must be unique.
- Reminder uniqueness is enforced by interview, participant, reminder type, and interview version.

The application limits each request to five proposed slots. Slot creation locks the parent request within a transaction so concurrent requests cannot exceed this limit.

## 6.3 Important Database Indexes

Indexes support the system's most frequent queries.

**Recruiter upcoming interviews:**

```sql
CREATE INDEX idx_interviews_recruiter_upcoming
ON interviews (recruiter_id, starts_at_utc)
WHERE status IN ('pending_confirmation', 'confirmed');
```

**Candidate upcoming interviews:**

```sql
CREATE INDEX idx_interviews_candidate_upcoming
ON interviews (candidate_id, starts_at_utc)
WHERE status IN ('pending_confirmation', 'confirmed');
```

**Due reminders:**

```sql
CREATE INDEX idx_reminders_due
ON reminders (due_at_utc)
WHERE status = 'pending';
```

Additional indexes support foreign-key lookups and other frequent queries. The team will use PostgreSQL `EXPLAIN ANALYZE` with representative workloads to evaluate query performance.

Indexes improve reads but add storage and write overhead, so unnecessary indexes should be avoided.

## 6.4 Preventing Double Booking

Application-level availability checks are insufficient because concurrent requests may both see the same time as available.

PostgreSQL therefore enforces scheduling conflicts through exclusion constraints.

First, enable the `btree_gist` extension and create a generated time-range column:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE interviews
ADD COLUMN interview_period tstzrange
GENERATED ALWAYS AS (
    tstzrange(starts_at_utc, ends_at_utc, '[)')
) STORED;
```

The `[)` range includes the start but excludes the end, allowing back-to-back interviews without treating them as overlapping.

The database then prevents overlapping active interviews for candidates, hiring managers, and recruiters:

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

The `&&` operator detects overlapping time ranges. The constraints apply to pending-confirmation and confirmed interviews, preventing conflicts throughout the booking process.

Additional constraints validate required fields and interview duration:

```sql
ALTER TABLE interviews
ALTER COLUMN candidate_id SET NOT NULL,
ALTER COLUMN hiring_manager_id SET NOT NULL,
ALTER COLUMN recruiter_id SET NOT NULL,
ALTER COLUMN starts_at_utc SET NOT NULL,
ALTER COLUMN ends_at_utc SET NOT NULL;

ALTER TABLE interviews
ADD CONSTRAINT valid_interview_duration
CHECK (ends_at_utc > starts_at_utc);
```

If concurrent requests attempt conflicting bookings, PostgreSQL rejects one of them. The API catches the database conflict and returns HTTP `409 Conflict`, asking the user to choose another time.

The managed PostgreSQL service must support `btree_gist`, and this extension must be verified before deployment.

## 6.5 Booking Transaction

The booking transaction ensures that interview changes, status updates, audit records, and events are saved consistently.

The Scheduling API follows this process:

1. Authenticate the user and validate permissions.
2. Check the idempotency key. Return the original result for a matching retry; reject reuse with a different payload using HTTP `409 Conflict`.
3. Begin a PostgreSQL transaction.
4. Lock the interview request and selected proposed slot using `SELECT ... FOR UPDATE`.
5. Verify that the slot belongs to the request and remains available.
6. Create or update the interview reservation.
7. Let PostgreSQL exclusion constraints enforce candidate, hiring manager, and recruiter conflict rules.
8. Update the selected slot and interview request status.
9. Insert the outbox event and audit event in the same transaction.
10. Store the idempotency result and commit.

If a required database operation fails, the transaction rolls back. Scheduling conflicts are returned as HTTP `409 Conflict`.

The transactional outbox ensures that committed interview changes have corresponding events ready for publication. A separate relay publishes those events to the durable queue after the transaction completes.

External email and calendar calls never occur inside the booking transaction. This keeps database transactions short and prevents slow external services from delaying scheduling operations.

# 7. Time Zones, Reminders, and Calendar Synchronization

## 7.1 Handling Multiple Time Zones

Interview start and end times are stored in PostgreSQL as UTC timestamps using `TIMESTAMPTZ`. Each participant's preferred time zone is stored as an IANA identifier, such as `America/New_York`, `America/Los_Angeles`, or `Europe/London`.

The frontend displays interview times in each participant's local time zone. The backend converts selected times into UTC before storing them. UTC remains the authoritative interview time.

## 7.2 Daylight Saving Time

The application uses a time-zone-aware library and IANA time-zone database rather than manually applying fixed UTC offsets.

Some local times do not exist during the spring-forward transition, while others occur twice during the fall-back transition.

For ambiguous times, the application presents both valid choices with their UTC offsets and asks the user to select one. Nonexistent times are rejected, and the user must choose another valid time.

The resolved UTC instant is stored as the authoritative interview time.

## 7.3 Reminder Scheduling

Each confirmed interview creates six logical reminders:

- Candidate: 24 hours and 1 hour before.
- Recruiter: 24 hours and 1 hour before.
- Hiring manager: 24 hours and 1 hour before.

Reminder due times are calculated from the interview's UTC start time. In this design, 24 hours means exactly 24 elapsed hours, not the same local clock time on the previous calendar day.

The reminder service submits due notifications to the delivery queue. Delivery is handled asynchronously by email workers.

## 7.4 Preventing Duplicate Reminders

Workers may retry tasks after failures, including when a worker crashes after a provider accepts an email but before success is recorded.

Each reminder has a stable logical identity based on the interview ID, participant ID, reminder type, and interview version.

A unique database constraint prevents duplicate logical reminder records:

`UNIQUE (interview_id, participant_id, reminder_type, interview_version)`

Email workers use stable idempotency keys and record provider message identifiers and delivery status.

Exactly-once email delivery cannot be guaranteed across every external provider. Where provider idempotency or delivery lookup is unavailable, the system provides at-least-once processing and accepts that a rare duplicate email may occur.

## 7.5 Worker Processing and Recovery

Workers claim due reminders using PostgreSQL row locking, such as `FOR UPDATE SKIP LOCKED`.

The processing flow is:

1. Find due pending reminders.
2. Claim a reminder and mark it as processing.
3. Commit the claim before contacting the provider.
4. Submit the email using its stable idempotency key.
5. Record the provider response and message identifier.
6. Mark the reminder as sent or schedule a retry.

Each claim has a `lease_expires_at` timestamp. A recovery process identifies processing records with expired leases and returns eligible records to pending status.

This prevents reminders from remaining stuck after worker crashes. Temporary failures use exponential backoff with random jitter; repeated failures move to a dead-letter queue for investigation.

## 7.6 Rescheduling an Interview

Rescheduling updates the interview, reminders, and related events consistently.

Within a PostgreSQL transaction, the API:

1. Validates the user's authorization.
2. Checks the requested new time for conflicts.
3. Reserves the new time before releasing the old time.
4. Updates the interview timestamps and increments its version.
5. Cancels reminders from the previous version.
6. Creates new reminders for the updated time.
7. Inserts audit and outbox events.
8. Commits the transaction.

If the new time conflicts, PostgreSQL rejects the update and the existing booking remains unchanged.

Background workers compare each task's interview version with the current database version. Outdated reminder and calendar tasks are ignored or marked obsolete.

## 7.7 Cancellation

When an authorized user cancels an interview, the API updates its status, cancels pending reminders, records an audit event, and inserts an outbox event in the same transaction.

Background workers notify participants and request cancellation of the external calendar event.

Cancelled interviews are excluded from active scheduling conflict checks.

## 7.8 Calendar Synchronization

Calendar synchronization runs asynchronously through dedicated calendar workers.

After confirmation, a worker creates calendar events and stores external provider event identifiers in the `calendar_sync` table.

For rescheduling, the worker updates the existing event. For cancellation, it requests deletion or cancellation through the provider API.

Each task includes the interview ID and version. Workers verify the current interview state before applying a task, preventing outdated events from overwriting newer changes.

Stable idempotency keys based on interview ID, operation type, and version help prevent duplicate calendar events. Where supported, provider idempotency or existing-event lookup is used during retries.

## 7.9 Calendar Provider Outages

Calendar integrations use request timeouts, exponential retries, random jitter, circuit breakers, dead-letter handling, and periodic reconciliation.

A provider outage never reverses a valid booking in PostgreSQL. The recruiter dashboard continues to show the interview as confirmed while displaying calendar synchronization as pending or failed.

When the provider recovers, workers retry outstanding tasks and reconcile external calendar events with the current interview records.

# 8. Failure Handling and Recovery

The scheduling system must protect confirmed bookings and recover from failures without depending on external email or calendar providers.

It uses database transactions, durable queues, idempotency, retries, timeouts, and monitoring.

## 8.1 Failure Scenarios

| Failure scenario | System behavior and recovery |
|---|---|
| Email provider outage | Bookings continue. Pending emails are retried with exponential backoff and jitter. |
| Calendar provider outage | Interviews remain confirmed in PostgreSQL. Calendar tasks are retried and reconciled after recovery. |
| Background worker crash | Expired processing leases are reclaimed and unfinished tasks are retried. |
| Outbox relay crash | Unpublished events remain in PostgreSQL. The relay retries publication after restarting; duplicate events are handled through consumer idempotency. |
| Worker crash after email submission | Delivery may be uncertain. Provider idempotency or message lookup is used where supported; rare duplicates remain possible otherwise. |
| PostgreSQL primary failure | Booking operations may be temporarily unavailable during failover. The standby is promoted when safe and application traffic is restored after verification. |
| Duplicate booking request | Idempotency keys return the original result for matching retries and prevent duplicate operations. |
| Overlapping booking attempts | PostgreSQL exclusion constraints reject conflicting transactions. |
| Rescheduling conflict | The update is rejected, leaving the existing booking unchanged. |
| Outdated reminder | Workers check interview version and status before sending. |
| Redis failure | Dashboard reads fall back to PostgreSQL. |
| Queue backlog | Workers scale based on queue depth and oldest-message age, while respecting provider rate limits. |

## 8.2 Timeout and Retry Strategy

External email and calendar calls use explicit timeouts so slow providers cannot hold workers indefinitely.

Temporary failures use exponential backoff with random jitter. Example retry delays are 1, 2, 4, and 8 seconds, subject to configured maximum delays and retry limits.

Jitter prevents many workers from retrying simultaneously after an outage.

Permanent failures, such as invalid recipient addresses, are not retried indefinitely. Messages exceeding the retry limit move to a dead-letter queue for investigation and controlled replay.

## 8.3 Circuit Breakers

Circuit breakers protect the system when an external provider repeatedly fails.

They have three states:

- **Closed:** Requests are allowed while the provider responds normally.
- **Open:** Requests are temporarily stopped after failures exceed a configured threshold.
- **Half-open:** A limited number of test requests determine whether the provider has recovered.

For example, repeated calendar-provider timeouts open the calendar circuit breaker. Booking continues normally while calendar tasks remain pending for later processing.

## 8.4 Database Failure Recovery

PostgreSQL uses a primary database and a standby replica in a separate availability zone.

When the primary becomes unavailable:

1. Health monitoring detects the failure.
2. The failover process verifies that promoting the standby is safe.
3. The old primary is isolated or fenced to prevent both databases from accepting writes and creating split-brain conditions.
4. The standby is promoted.
5. The application reconnects through the database service endpoint.
6. Health checks verify successful booking transactions before traffic is restored.
7. The recovered old primary is resynchronized before rejoining as a standby.

The proposed recovery targets are:

- **Recovery Point Objective (RPO):** No more than 5 minutes of potential data loss.
- **Recovery Time Objective (RTO):** Service recovery within 60 minutes.

These are design targets, not guaranteed outcomes. Actual recovery depends on database configuration, replication state, and failure type. Regular failover tests must validate the targets.

## 8.5 Queue Backlog Recovery

The system monitors queue depth, oldest-message age, processing rate, retry rate, and dead-letter queue size.

When a backlog grows, additional workers can be started to increase processing capacity.

Worker scaling must respect external provider rate limits so recovery traffic does not overwhelm an already struggling provider.

## 8.6 Graceful Degradation

Core scheduling is separated from optional and external capabilities:

- If Redis fails, dashboard reads fall back to PostgreSQL.
- If email delivery fails, bookings remain available and notifications are retried.
- If calendar synchronization fails, confirmed bookings remain stored while the interface displays pending or failed synchronization.
- If the queue is delayed, notifications may arrive late, but confirmed interview records remain available.

The system must never display an interview as confirmed unless the database transaction successfully commits.

# 9. Observability and Monitoring

Observability helps engineers understand system health, detect failures, and investigate problems.

The system uses metrics, structured logs, distributed traces, dashboards, synthetic checks, and automated alerts.

## 9.1 Service-Level Indicators

Service-Level Indicators (SLIs) measure system performance and reliability.

| SLI | Measurement | Purpose |
|---|---|---|
| Booking success rate | Successful bookings divided by valid attempts | Measures booking reliability. |
| Booking API latency | p50, p95, and p99 response times | Identifies slow requests. |
| Dashboard latency | p95 response time | Measures recruiter experience. |
| Reminder timeliness | Percentage submitted within 5 minutes of due time | Detects reminder delays. |
| Calendar synchronization delay | Time from booking change to successful synchronization | Detects integration problems. |
| Queue age | Age of oldest unprocessed message | Identifies processing delays. |
| Retry and dead-letter rate | Retried and permanently failed messages | Detects worker and provider failures. |
| Booking conflicts | Rejected overlapping booking attempts | Monitors scheduling correctness. |

## 9.2 Service-Level Objectives

The proposed SLOs are:

- Booking API availability: 99.9% per calendar month.
- Booking API latency: p95 at or below 300 milliseconds.
- Recruiter dashboard latency: p95 at or below 500 milliseconds for 50 interviews.
- Reminder timeliness: 99% submitted to the delivery queue within 5 minutes of their due time while the provider is healthy.
- Scheduling correctness: zero overlapping active interviews for the same candidate or hiring manager.

External email and calendar provider outages are measured separately from booking API availability when the booking transaction succeeds.

## 9.3 Paging Alerts

Automated alerts identify production problems.

| Alert | Condition | Severity |
|---|---|---|
| Booking API errors | More than 1% of valid requests fail for 5 consecutive minutes, or a sustained high error-budget burn rate | Critical |
| Reminder delay | Oldest due reminder is more than 10 minutes overdue | High |
| Calendar synchronization | Oldest pending task exceeds 15 minutes, or provider failures exceed 20% for 10 minutes | High |

A 99.9% monthly availability SLO permits approximately 43.8 minutes of unavailability in a 30.4-day month.

The team monitors error-budget burn rate. A 14.4x burn rate sustained over both a 5-minute and 1-hour window triggers a critical alert. Slower burn rates are also reviewed to detect gradual reliability degradation.

## 9.4 Heartbeat Monitoring

A synthetic scheduling workflow runs every 5 minutes in a dedicated test environment or tenant.

The workflow:

1. Creates a test interview request.
2. Selects a test slot.
3. Verifies the booking in PostgreSQL.
4. Verifies creation of an outbox event.
5. Checks background event processing.
6. Checks email and calendar sandbox integrations.
7. Cancels the test interview.

Two consecutive failures trigger an alert. Synthetic tests use test data and sandbox providers so real candidates and recruiters never receive test invitations.

## 9.5 Logging and Distributed Tracing

Structured logs include:

- Request, interview, and event IDs.
- Worker ID and operation name.
- Processing status and error category.
- Provider response category.

A correlation ID follows each operation through the API, outbox relay, message queue, and background workers.

Distributed traces help identify slow database queries, queue delays, and external provider latency.

Logs must exclude passwords, authentication tokens, private calendar contents, and unnecessary candidate information.

## 9.6 Dashboards

The engineering dashboard displays:

- Booking volume, success rate, and failure rate.
- API p95 and p99 latency.
- PostgreSQL connection usage and query latency.
- Queue depth and oldest-message age.
- Worker throughput.
- Reminder delivery timeliness.
- Calendar synchronization status.
- Retry and dead-letter counts.
- Redis availability and cache hit rate.

These metrics help engineers identify whether a problem originates in the application, database, queue, workers, or an external provider.

## 9.7 Incident Response

When a critical alert fires, the on-call engineer will:

1. Acknowledge the alert and identify the affected service.
2. Review dashboards, logs, and traces.
3. Determine whether booking correctness or background delivery is affected.
4. Stop unsafe retries or disable a failing integration when necessary.
5. Restore service through rollback, failover, or controlled worker recovery.
6. Verify booking, reminder, and calendar consistency.
7. Communicate impact and recovery status to stakeholders.
8. Complete a blameless post-incident review and document preventive actions.

The primary objective is to protect interview booking correctness while restoring normal service.
