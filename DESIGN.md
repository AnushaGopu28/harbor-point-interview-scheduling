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

The system uses a layered architecture consisting of responsive client applications, a stateless Scheduling API, PostgreSQL, an optional Redis cache, a durable message queue, and independent background workers.

Synchronous booking operations are separated from asynchronous email and calendar operations. This prevents temporary external-provider failures from blocking interview bookings.

The editable diagram is available at `diagrams/architecture.mmd`, and the exported image is at `diagrams/architecture.svg`.

## 5.2 Client Applications

The system supports three user types:

- **Candidates:** Review proposed slots and select an interview time using mobile or web applications.
- **Recruiters:** Create interview requests, propose slots, manage interviews, and view dashboards.
- **Hiring managers:** Confirm interview selections and manage authorized scheduling changes.

The interface is responsive for mobile devices. All backend communication uses HTTPS.

## 5.3 CDN

A Content Delivery Network (CDN) serves static frontend assets such as JavaScript, CSS, and images. This reduces repeated requests to application servers and improves loading performance across geographic locations.

Dynamic booking and authenticated user data are not publicly cached.

## 5.4 Load Balancer and API Gateway

An HTTPS load balancer distributes requests across healthy Scheduling API instances. The API gateway provides a central entry point for authentication, rate limiting, request-size limits, and routing.

Health checks remove unhealthy instances from traffic. Multiple instances avoid dependence on a single application server.

## 5.5 Scheduling API

The stateless Scheduling API implements the main business logic:

- Create interview requests and up to five proposed slots.
- Process candidate selections and hiring manager confirmations.
- Validate permissions and scheduling conflicts.
- Reschedule and cancel interviews.
- Return interview information for recruiter dashboards.

The API keeps database transactions short and does not wait for external email or calendar providers before responding. Stateless instances can scale horizontally as traffic increases.

## 5.6 PostgreSQL Database

PostgreSQL is the system of record for interviews, proposed slots, participants, reminders, idempotency keys, audit events, calendar synchronization status, and outbox events.

It is selected for relational data, transactions, foreign keys, and strong consistency. A highly available primary with a standby replica in a separate availability zone supports availability. Automated backups and point-in-time recovery support disaster recovery.

Booking and conflict decisions always use the primary database. A read replica may be added later for reporting if read traffic grows.

## 5.7 Redis Cache

Redis is an optional cache for recruiter dashboard summaries and recently viewed interviews. It reduces repeated database reads.

Cached data is never authoritative for booking availability or conflict checks; PostgreSQL remains the source of truth. Short expiration times and invalidation after scheduling changes limit stale results. If Redis is unavailable, the application reads from PostgreSQL.

## 5.8 Transactional Outbox

The transactional outbox prevents database updates and message publication from becoming inconsistent.

When an interview changes, the Scheduling API writes both the database update and an outbox event in the same PostgreSQL transaction. A separate relay publishes unpublished events to the durable queue.

The relay retries after failures. Because an event may be published more than once, downstream workers must be idempotent.

## 5.9 Durable Message Queue

The durable queue holds asynchronous tasks for interview confirmations, rescheduling, cancellations, reminders, email notifications, and calendar synchronization.

It separates background processing from API requests. If a provider is unavailable, tasks remain available for retry. Repeatedly failing messages move to a dead-letter queue for investigation and controlled replay.

## 5.10 Background Workers

Three worker types process asynchronous tasks:

- **Reminder Scheduler:** Finds reminders approaching their due time and publishes delivery tasks.
- **Email Workers:** Send confirmations, reminders, rescheduling notices, and cancellation notifications. They use retries with exponential backoff and random jitter.
- **Calendar Workers:** Create, update, or cancel external calendar events and record synchronization status.

Workers scale independently based on queue depth and the age of the oldest pending message.

## 5.11 External Email and Calendar Providers

Separate provider adapters handle email and calendar integrations, keeping provider-specific logic outside the scheduling business logic.

Provider calls use timeouts, retries, and circuit breakers. If a provider is unavailable, the interview remains safely stored in PostgreSQL and the background task is retried.

The interface can show a status such as **"Interview confirmed — calendar invitation pending"** until synchronization succeeds.

## 5.12 Request Flow

A typical interview booking follows this sequence:

1. The recruiter creates an interview request and proposes available slots.
2. The candidate selects a slot.
3. The Scheduling API validates permissions and the request.
4. PostgreSQL checks conflicts and reserves the time within a transaction.
5. The same transaction records an outbox event.
6. The API returns the booking status without waiting for external providers.
7. The outbox relay publishes the event to the durable queue.
8. Email and calendar workers process their tasks.
9. The hiring manager confirms the interview when required.
10. The system schedules reminders for the candidate, recruiter, and hiring manager.

This design keeps the booking path short while allowing notifications and calendar synchronization to recover independently from temporary failures.# 6. Database Design

## 6.1 Database Selection

PostgreSQL will be the primary database and the system of record for the interview scheduling service.

A relational database is appropriate because the system contains related entities such as interviews, participants, proposed slots, reminders, and audit events.

PostgreSQL provides:

- ACID transactions.
- Foreign key relationships.
- Unique constraints.
- Indexes for frequently accessed records.
- Row-level locking.
- Range types and exclusion constraints for preventing overlapping bookings.

The system will initially use one primary PostgreSQL database with a highly available standby replica. Database sharding is unnecessary for the estimated initial workload.

## 6.2 Main Database Tables

### 1. interview_requests

Stores the original interview request created by a recruiter.

| Column | Type | Description |
|---|---|---|
| request_id | UUID | Primary key |
| job_id | UUID | Related job |
| recruiter_id | UUID | Recruiter who created the request |
| candidate_id | UUID | Candidate invited to interview |
| hiring_manager_id | UUID | Client hiring manager |
| status | VARCHAR | Proposed, selected, confirmed, cancelled, or expired |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

### 2. proposed_slots

Stores the available interview times proposed by a recruiter.

| Column | Type | Description |
|---|---|---|
| slot_id | UUID | Primary key |
| request_id | UUID | Related interview request |
| starts_at_utc | TIMESTAMPTZ | Proposed start time |
| ends_at_utc | TIMESTAMPTZ | Proposed end time |
| status | VARCHAR | Available, selected, or expired |
| created_at | TIMESTAMPTZ | Creation timestamp |

A request can have up to five proposed slots. The application validates this limit when creating the request.

### 3. interviews

Stores the selected and confirmed interview details.

| Column | Type | Description |
|---|---|---|
| interview_id | UUID | Primary key |
| request_id | UUID | Related interview request |
| selected_slot_id | UUID | Selected proposed slot |
| recruiter_id | UUID | Recruiter |
| candidate_id | UUID | Candidate |
| hiring_manager_id | UUID | Hiring manager |
| starts_at_utc | TIMESTAMPTZ | Interview start |
| ends_at_utc | TIMESTAMPTZ | Interview end |
| status | VARCHAR | Pending confirmation, confirmed, cancelled, completed |
| version | INTEGER | Version used to detect stale background tasks |
| created_at | TIMESTAMPTZ | Creation timestamp |
| updated_at | TIMESTAMPTZ | Last update timestamp |

The version number increases whenever an interview is rescheduled or its important state changes. Background workers can use it to avoid processing outdated tasks.

### 4. interview_participants

Stores participant details and their preferred time-zone information.

| Column | Type | Description |
|---|---|---|
| participant_id | UUID | Primary key |
| interview_id | UUID | Related interview |
| user_id | UUID | Platform user |
| role | VARCHAR | Candidate, recruiter, or hiring manager |
| timezone | VARCHAR | IANA time-zone identifier |
| created_at | TIMESTAMPTZ | Creation timestamp |

Examples of time-zone identifiers include `America/New_York` and `America/Los_Angeles`.

### 5. reminders

Stores scheduled reminder records.

| Column | Type | Description |
|---|---|---|
| reminder_id | UUID | Primary key |
| interview_id | UUID | Related interview |
| participant_id | UUID | Reminder recipient |
| reminder_type | VARCHAR | 24-hour or 1-hour |
| `interview_version` | INTEGER | Interview version for which this reminder was created. |
| due_at_utc | TIMESTAMPTZ | Reminder delivery time |
| status | VARCHAR | Pending, processing, sent, cancelled, or failed |
| idempotency_key | VARCHAR | Unique delivery key |
| created_at | TIMESTAMPTZ | Creation timestamp |

A unique constraint on the interview, participant, reminder type, and interview version prevents duplicate logical reminders for the same version.

### 6. calendar_sync

Tracks external calendar synchronization.

| Column | Type | Description |
|---|---|---|
| sync_id | UUID | Primary key |
| interview_id | UUID | Related interview |
| provider | VARCHAR | Calendar provider |
| external_event_id | VARCHAR | Event identifier returned by provider |
| sync_status | VARCHAR | Pending, synced, failed, or cancelled |
| last_attempt_at | TIMESTAMPTZ | Last synchronization attempt |
| updated_at | TIMESTAMPTZ | Last update timestamp |

### 7. outbox_events

Stores events that must be published to the message queue.

| Column | Type | Description |
|---|---|---|
| event_id | UUID | Primary key |
| aggregate_id | UUID | Related interview or request |
| event_type | VARCHAR | Event name |
| payload | JSONB | Event details |
| created_at | TIMESTAMPTZ | Event creation time |
| published_at | TIMESTAMPTZ | Publication time, nullable |

### 8. idempotency_keys

Prevents repeated requests from creating duplicate operations.

| Column | Type | Description |
|---|---|---|
| idempotency_key | VARCHAR | Unique request key |
| actor_id | UUID | User who made the request |
| operation | VARCHAR | Booking, confirmation, reschedule, or cancellation |
| request_hash | VARCHAR | Hash of the request payload |
| response_reference | UUID | Reference to the original result |
| created_at | TIMESTAMPTZ | Creation timestamp |

The combination of actor, operation, and idempotency key must be unique.

If a client retries a request using the same key and the same request body, the API returns the original result. If the same key is reused with a different request body, the API returns a conflict response.

### 9. audit_events

Records important scheduling actions.

| Column | Type | Description |
|---|---|---|
| audit_id | UUID | Primary key |
| interview_id | UUID | Related interview |
| actor_id | UUID | User who performed the action |
| action | VARCHAR | Created, selected, confirmed, rescheduled, or cancelled |
| details | JSONB | Relevant change details |
| created_at | TIMESTAMPTZ | Event timestamp |

Audit records support troubleshooting, accountability, and investigation of scheduling changes.

### Relationship and Data Integrity Constraints

PostgreSQL foreign keys enforce relationships between interview requests, proposed slots, interviews, participants, reminders, calendar synchronization records, and audit events.

Additional database constraints protect data integrity:

- Each interview request can produce at most one interview.
- A proposed slot can be selected by at most one interview.
- Each interview can have only one participant record for a given user.
- Each interview can have only one calendar synchronization record per provider.
- The combination of actor ID, operation, and idempotency key must be unique.
- Reminder uniqueness is enforced using the interview ID, participant ID, reminder type, and interview version.

The application validates that a request contains no more than five proposed slots. Slot creation is performed transactionally while locking the parent interview request, preventing concurrent requests from exceeding the limit.

## 6.3 Important Database Indexes

Indexes improve query performance by reducing the number of rows PostgreSQL must scan.

The three most important queries are:

**Query 1: Recruiter upcoming interviews**

Recruiters need to retrieve upcoming interviews assigned to them.

```sql
CREATE INDEX idx_interviews_recruiter_upcoming
ON interviews (recruiter_id, starts_at_utc)
WHERE status IN ('pending_confirmation', 'confirmed');
```

The recruiter ID is the leading column because the query filters by recruiter. The start time supports sorting and filtering upcoming interviews. The partial condition excludes inactive interviews.

**Query 2: Candidate upcoming interviews**

Candidates need to retrieve their upcoming interviews.

```sql
CREATE INDEX idx_interviews_candidate_upcoming
ON interviews (candidate_id, starts_at_utc)
WHERE status IN ('pending_confirmation', 'confirmed');
```

This index supports candidate-specific lookups and upcoming interview ordering.

**Query 3: Due reminders**

Background workers need to find pending reminders whose delivery time has arrived.

```sql
CREATE INDEX idx_reminders_due
ON reminders (due_at_utc)
WHERE status = 'pending';
```

The partial index reduces the number of reminder records workers must examine.

Additional indexes will support foreign-key lookups and other common operations. Indexes will be reviewed using PostgreSQL `EXPLAIN ANALYZE` with representative query workloads. Indexes improve read performance but add storage and write overhead, so unnecessary indexes will be avoided.

### 6.4 Preventing Double Booking

Preventing overlapping interviews is a critical correctness requirement. Two booking requests may arrive at nearly the same time, so checking availability only in application code is not sufficient. Both requests could see the same slot as available and attempt to reserve it.

PostgreSQL will enforce this rule using an exclusion constraint. The database will reject a booking if it overlaps another active interview for the same candidate or hiring manager.

First, enable the `btree_gist` extension and create a generated time-range column:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

ALTER TABLE interviews
ADD COLUMN interview_period tstzrange
GENERATED ALWAYS AS (
    tstzrange(starts_at_utc, ends_at_utc, '[)')
) STORED;
```

The `interview_period` column is automatically calculated from the interview start and end times. The `[)` range includes the start time but excludes the end time, allowing two interviews to happen back-to-back without being considered overlapping.

Next, add exclusion constraints:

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
```

The first constraint prevents a candidate from having overlapping active interviews. The second prevents a hiring manager from being scheduled for overlapping active interviews.

If two requests attempt to reserve conflicting times simultaneously, PostgreSQL enforces the constraints and rejects one of them. The scheduling API catches the database conflict and returns HTTP `409 Conflict`, asking the user to select another time.

This makes the database, rather than an application-level availability check, the final authority for preventing double booking. The team must also verify that the managed PostgreSQL service supports the `btree_gist` extension before deployment.

Also enforce valid scheduling data with `NOT NULL` and `CHECK` constraints:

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

To prevent recruiters from being assigned overlapping interviews, add a third exclusion constraint:

```sql
ALTER TABLE interviews
ADD CONSTRAINT no_recruiter_overlap
EXCLUDE USING gist (
    recruiter_id WITH =,
    interview_period WITH &&
)
WHERE (status IN ('pending_confirmation', 'confirmed'));
```

Together, these constraints protect candidate, hiring manager, and recruiter schedules at the database level.

## 6.5 Booking Transaction

The booking transaction ensures that an interview reservation, its status changes, and its corresponding events are saved consistently.

The Scheduling API performs the following operations:

1. Authenticate the user and validate their permissions.
2. Check the idempotency key. If the same key and request payload were already processed, return the original result. If the key is reused with a different payload, return HTTP `409 Conflict`.
3. Begin a PostgreSQL transaction.
4. Lock the interview request and selected proposed slot using `SELECT ... FOR UPDATE` to prevent concurrent changes.
5. Verify that the proposed slot belongs to the request and is still available.
6. Create or update the interview reservation.
7. Let PostgreSQL exclusion constraints enforce candidate, hiring manager, and recruiter scheduling rules.
8. Mark the selected slot as selected and update the interview request status.
9. Insert the outbox event and audit event within the same transaction.
10. Store the idempotency result and commit the transaction.

If any required database operation fails, the transaction rolls back. The API maps scheduling conflicts to HTTP `409 Conflict` and returns the original result for valid duplicate retries.

The transactional outbox ensures that the interview change and the event to be published cannot become inconsistent. A separate relay publishes committed events to the durable message queue after the transaction completes.

External email and calendar calls are not made inside the database transaction. This keeps transactions short and prevents slow external providers from delaying booking operations.

# 7. Time Zones, Reminders, and Calendar Synchronization

## 7.1 Handling Multiple Time Zones

Harbor Point Staffing has recruiters, candidates, and hiring managers in different time zones.

The system must store interview times consistently while displaying them in each participant's local time.

The database will store interview start and end times as UTC timestamps using PostgreSQL `TIMESTAMPTZ`.

Each participant's preferred time zone will be stored using an IANA time-zone identifier.

Examples:

- `America/New_York`
- `America/Chicago`
- `America/Los_Angeles`
- `Europe/London`

When a candidate selects an interview time, the frontend displays the proposed time in the candidate's local time zone. The backend converts the selected instant to UTC before storing it.

The recruiter and hiring manager see the same interview instant converted to their respective local time zones.

This prevents misunderstandings when participants are located in different regions.

## 7.2 Daylight Saving Time

Daylight Saving Time creates two special situations:

- Some local clock times do not exist when clocks move forward.
- Some local clock times occur twice when clocks move backward.

The application must use a time-zone-aware library and IANA time-zone database rather than manually adding or subtracting fixed UTC offsets.

When a user enters an ambiguous or nonexistent local time, the application must ask for clarification or apply a clearly documented selection rule.

The stored UTC instant remains the authoritative interview time.

For an ambiguous local time during the daylight saving time fall-back transition, the application presents both valid time choices with their UTC offsets and asks the user to select one. For a nonexistent local time during the spring-forward transition, the application rejects the time and asks the user to choose another valid time. Once selected, the resolved UTC instant is stored as the authoritative interview time.

## 7.3 Reminder Scheduling

Each confirmed interview creates six logical reminder records:

- Candidate: 24-hour reminder.
- Candidate: 1-hour reminder.
- Recruiter: 24-hour reminder.
- Recruiter: 1-hour reminder.
- Hiring manager: 24-hour reminder.
- Hiring manager: 1-hour reminder.

The reminder due times are calculated from the interview's UTC start time.

For this design, "24 hours before" means exactly 24 elapsed hours before the scheduled UTC instant. It does not mean the same local clock time on the previous calendar day.

For example, if an interview begins at 15:00 UTC, the 24-hour reminder is due at 15:00 UTC on the previous day, and the 1-hour reminder is due at 14:00 UTC on the interview day.

The reminder is then displayed and delivered using the recipient's preferred time-zone settings.

## 7.4 Preventing Duplicate Reminders

Distributed systems can retry tasks when workers fail. A worker may also crash after sending an email but before recording that the provider accepted it.

This creates a risk of duplicate reminders.

The system uses idempotency to reduce this risk.

Each reminder has a stable logical identity based on:

- Interview ID.
- Participant ID.
- Reminder type.
- Interview version.

A unique database constraint prevents the creation of duplicate logical reminder records.

The email worker uses a stable idempotency key when calling a provider that supports idempotent message submission.

If the same operation is retried with the same key, a provider with suitable idempotency support can avoid creating another delivery.

The worker records the provider's message identifier and delivery status.

**Exactly-once delivery limitation:** It is not possible to guarantee exactly-once email delivery across every external provider. If a provider accepts an email and the worker crashes before recording success, the system may not know whether the email was delivered.

Where provider idempotency or delivery lookup is unavailable, the system provides at-least-once processing and accepts that a rare duplicate email may occur. This limitation is monitored and documented rather than promising impossible guarantees.

The database enforces this using `UNIQUE (interview_id, participant_id, reminder_type, interview_version)`, ensuring that each participant receives only one logical reminder of each type for a particular interview version.

## 7.5 Worker Processing and Recovery

Workers process due reminders using short database transactions.

A worker claims eligible reminder records using PostgreSQL row locking, such as `FOR UPDATE SKIP LOCKED`.

The worker should not hold a database transaction open while waiting for an external email provider.

A typical flow is:

1. Find due pending reminders.
2. Claim a reminder and mark it as processing.
3. Commit the claim.
4. Submit the email using the stable idempotency key.
5. Record the provider response and message identifier.
6. Mark the reminder as sent or schedule a retry.

If a worker crashes, a recovery process identifies processing records whose claim or lease has expired.

Those records can be safely retried according to the provider's idempotency capabilities.

Temporary failures use exponential backoff with random jitter. Repeated failures move to a dead-letter queue for investigation.

Each claimed reminder has a `lease_expires_at` timestamp. Workers set this timestamp when claiming a reminder and renew it when necessary. A recovery process periodically finds reminders still marked as processing whose lease has expired and returns eligible records to pending status for retry. This prevents reminders from remaining stuck indefinitely after a worker crash.

## 7.6 Rescheduling an Interview

Rescheduling must update the interview and its reminders consistently.

The process is:

1. Authenticate the user and validate rescheduling permission.
2. Check the requested new time for conflicts.
3. Reserve the new time before releasing the old time.
4. Update the interview start and end timestamps.
5. Increase the interview version number.
6. Cancel reminders associated with the previous version.
7. Create new reminder records for the updated interview time.
8. Insert outbox events for email and calendar updates.
9. Commit the transaction.

If the new time conflicts with another active interview, PostgreSQL rejects the update and the existing booking remains unchanged.

Background workers compare the event's interview version with the current database version. Old reminder and calendar tasks are ignored or marked obsolete.

## 7.7 Cancellation

When an authorized user cancels an interview:

1. The API validates the user's permissions.
2. PostgreSQL updates the interview status to cancelled.
3. Pending reminders are marked as cancelled.
4. An audit event records who cancelled the interview.
5. An outbox event is inserted in the same transaction.
6. Background workers notify participants and request cancellation of the external calendar event.

A cancelled interview is no longer considered an active reservation for future scheduling conflict checks.

## 7.8 Calendar Synchronization

Calendar synchronization is handled asynchronously by calendar workers.

After an interview is confirmed, the worker creates a calendar event for the participants.

The system stores the external provider event identifier in the `calendar_sync` table.

When an interview is rescheduled, the worker updates the existing calendar event rather than creating an unrelated duplicate event.

When an interview is cancelled, the worker requests cancellation or deletion of the external event according to the provider's API.

Each calendar task includes the interview ID and version number.

Before applying a task, the worker checks that the event is still relevant to the current interview state.

This prevents an older rescheduling task from overwriting a newer interview time.

Calendar operations use a stable idempotency key based on the interview ID, operation type, and interview version. Where supported, the provider's idempotency mechanism or an existing-event lookup prevents retries from creating duplicate calendar events. The worker records the external event ID after successful creation and uses it for later updates or cancellation.

## 7.9 Calendar Provider Outages

Calendar providers are external dependencies and may become temporarily unavailable.

The system uses:

- Request timeouts.
- Exponential retry delays.
- Random jitter.
- Circuit breakers.
- Dead-letter handling.
- Periodic reconciliation.

A calendar provider outage must not undo a valid booking in PostgreSQL.

The recruiter dashboard displays the interview as confirmed while separately showing calendar synchronization as pending or failed.

When the provider recovers, workers retry outstanding tasks and reconcile the external event state with the current interview record.

# 8. Failure Handling and Recovery

A reliable scheduling system must continue protecting confirmed bookings even when individual services fail.

The design uses database transactions, durable queues, retries, idempotency, timeouts, and monitoring to recover from failures.

## 8.1 Failure Scenarios

| Failure scenario | System behavior | Recovery approach |
|---|---|---|
| Email provider outage | Bookings continue to work. Emails remain pending. | Retry delivery with exponential backoff and jitter. |
| Calendar provider outage | Interview remains confirmed in PostgreSQL. Calendar status shows pending or failed. | Retry synchronization and reconcile external events after recovery. |
| Background worker crashes | Unfinished tasks remain recoverable through queue or database state. | Expired processing leases are reclaimed and tasks are retried. |
| Outbox relay crashes before publishing an event | The event remains stored in PostgreSQL with no publication timestamp. | The relay restarts, finds unpublished outbox events, and retries publication. Duplicate publications are handled through consumer idempotency. |
| Worker crashes after email submission | Delivery outcome may be uncertain. | Use provider idempotency or message lookup where supported; otherwise accept possible rare duplicates. |
| PostgreSQL primary failure | New booking operations may temporarily become unavailable during failover. | Promote the standby database, verify recovery, and restore application traffic. |
| Duplicate booking request | The same operation must not create multiple interviews. | Use idempotency keys and return the original result for a matching retry. |
| Two users book overlapping times | Only one valid active reservation can succeed. | PostgreSQL exclusion constraints reject the conflicting transaction. |
| Reschedule conflicts with another interview | The requested change is rejected. Existing booking remains unchanged. | Return a conflict response and ask the user to select another time. |
| Old reminder arrives after rescheduling | The obsolete reminder must not be sent. | Check interview version and current status before sending. |
| Redis becomes unavailable | Dashboard reads fall back to PostgreSQL. | Restore Redis and repopulate the cache gradually. |
| Message queue backlog increases | Background notifications become delayed, but booking remains available. | Scale workers, investigate provider latency, and monitor oldest-message age. |

## 8.2 Timeout and Retry Strategy

External email and calendar requests must have explicit timeouts.

A slow provider should not hold a worker indefinitely.

Temporary failures use exponential backoff with random jitter.

For example, retry delays might begin at 1 second, then 2 seconds, 4 seconds, and 8 seconds, with a maximum delay and retry limit.

Random jitter prevents many workers from retrying at exactly the same moment after a provider outage.

Permanent failures, such as invalid recipient addresses, should not be retried indefinitely.

After the configured retry limit, the message is moved to a dead-letter queue for investigation.

## 8.3 Circuit Breakers

A circuit breaker protects the system when an external provider repeatedly fails.

It has three states:

- **Closed:** Requests are allowed because the provider is responding normally.
- **Open:** Requests are temporarily stopped because failures have exceeded the configured threshold.
- **Half-open:** A small number of test requests are allowed to determine whether the provider has recovered.

For example, if the calendar provider repeatedly times out, the calendar circuit breaker opens. Booking continues normally, while calendar tasks remain pending for later processing.

## 8.4 Database Failure Recovery

PostgreSQL is deployed with a primary database and a standby replica in a separate availability zone.

If the primary database becomes unavailable:

1. Database health monitoring detects the failure.
2. The database failover process promotes the standby when safe.
Before promoting the standby, the failover process must ensure that the old primary is isolated or fenced so that both databases cannot accept writes simultaneously. This prevents split-brain conditions and conflicting database histories. After failover, the recovered old primary must be resynchronized before it can rejoin as a standby.
3. The application reconnects using the database service endpoint.
4. Health checks verify that booking transactions work.
5. Traffic is restored gradually.
6. The incident is monitored for replication and data consistency problems.

The proposed recovery targets are:

- Recovery Point Objective (RPO): no more than 5 minutes of potential data loss.
- Recovery Time Objective (RTO): service recovery within 60 minutes.

These are design targets and must be validated through failover testing. Actual recovery depends on the managed database configuration and failure type.

## 8.5 Queue Backlog Recovery

A queue backlog can occur when incoming events arrive faster than workers can process them.

The system monitors:

- Queue depth.
- Age of the oldest message.
- Message processing rate.
- Retry rate.
- Dead-letter queue size.

If the backlog grows, additional workers can be started.

Worker scaling must respect external provider rate limits so that recovery traffic does not overwhelm an already struggling provider.

## 8.6 Graceful Degradation

The system separates core scheduling from optional and external capabilities.

If Redis fails, recruiter dashboard requests can use PostgreSQL.

If email delivery fails, the interview booking remains available and email tasks are retried.

If calendar synchronization fails, the booking remains confirmed in the scheduling database, and the interface shows the synchronization status.

If the queue is delayed, users may experience delayed notifications, but confirmed interview records remain available.

The system must never display a booking as confirmed unless the database transaction successfully commits.

# 9. Observability and Monitoring

Observability helps the engineering team understand system health, detect problems, and investigate failures.

The scheduling service will use metrics, structured logs, distributed traces, dashboards, and automated alerts.

## 9.1 Service-Level Indicators

A Service-Level Indicator (SLI) is a measurement of how well a service performs.

The following SLIs will be monitored:

| SLI | Measurement | Purpose |
|---|---|---|
| Booking success rate | Successful booking requests divided by valid booking attempts | Measures booking reliability. |
| Booking API latency | p50, p95, and p99 response times | Identifies slow booking requests. |
| Dashboard latency | p95 recruiter dashboard response time | Measures recruiter experience. |
| Reminder timeliness | Percentage of reminders submitted within 5 minutes of their due time | Detects delayed reminders. |
| Calendar synchronization delay | Time between a booking change and successful provider synchronization | Detects calendar integration problems. |
| Queue age | Age of the oldest unprocessed message | Identifies background processing delays. |
| Retry and dead-letter rate | Number of retried and permanently failed messages | Detects dependency or worker failures. |
| Booking conflicts | Number of rejected overlapping booking attempts | Helps monitor scheduling contention and correctness. |

## 9.2 Service-Level Objectives

The proposed Service-Level Objectives (SLOs) are:

- Booking API availability: 99.9% per calendar month.
- Booking API latency: p95 at or below 300 milliseconds.
- Recruiter dashboard latency: p95 at or below 500 milliseconds for 50 interviews.
- Reminder timeliness: 99% of reminders submitted to the delivery queue within 5 minutes of their due time while the provider is healthy.
- Scheduling correctness: zero overlapping active interviews for the same candidate or hiring manager.

Availability is measured separately from external email and calendar provider availability. Provider failures should not count as booking API failures when the booking transaction itself succeeds.

## 9.3 Paging Alerts

The system will use automated alerts for important production problems.

| Alert | Condition | Severity | Response |
|---|---|---|---|
| Booking API error rate | More than 1% of valid booking requests fail for 5 consecutive minutes, or a sustained high error-budget burn rate | Critical | Investigate API health, database errors, and recent deployments. |
| Reminder processing delay | Oldest due reminder is more than 10 minutes overdue | High | Check worker health, queue backlog, and email provider status. |
| Calendar synchronization delay | Oldest pending calendar task is more than 15 minutes old, or provider failures exceed 20% for 10 minutes | High | Check provider health, worker retries, and circuit-breaker state. |

The booking availability SLO is 99.9%, which permits approximately 43.8 minutes of unavailability in a 30.4-day month.

The team will also monitor error-budget burn rate. A burn rate of 14.4 times the normal budget consumption rate, sustained over the configured alert window, indicates a serious reliability problem and should trigger urgent investigation.

The booking availability alert will use a multi-window burn-rate policy. For example, a 14.4x burn rate sustained over both a 5-minute and a 1-hour window triggers a critical page. This helps detect rapid reliability degradation while reducing alerts caused by brief traffic spikes. The team will also review slower burn rates to identify gradual consumption of the monthly error budget.

## 9.4 Heartbeat Monitoring

A heartbeat is a periodic synthetic test that checks whether important parts of the system are working.

The system will run a synthetic scheduling workflow every 5 minutes in a dedicated test environment or test tenant.

The heartbeat will:

1. Create a test interview request.
2. Select a test slot.
3. Verify that the booking is stored in PostgreSQL.
4. Verify that an outbox event is created.
5. Verify that background workers process the event.
6. Verify that the email and calendar sandbox integrations respond.
7. Verify that the test interview can be cancelled.

If two consecutive heartbeat checks fail, the monitoring system raises an alert.

Synthetic tests must use test data and sandbox providers so that real candidates and recruiters never receive test invitations.

## 9.5 Logging and Distributed Tracing

The application will use structured logs with fields such as:

- Request ID.
- Interview ID.
- Event ID.
- Worker ID.
- Operation name.
- Processing status.
- Error category.
- Provider response category.

A correlation ID will follow an operation from the API through the outbox relay, message queue, and background worker.

Distributed tracing will help engineers identify slow database queries, queue delays, and external provider latency.

Logs must not contain passwords, authentication tokens, private calendar contents, or unnecessary candidate personal information.

## 9.6 Dashboards

The engineering dashboard will display:

- Booking request volume.
- Booking success and failure rates.
- API p95 and p99 latency.
- PostgreSQL connection usage and query latency.
- Queue depth and oldest-message age.
- Worker throughput.
- Reminder delivery timeliness.
- Calendar synchronization status.
- Retry and dead-letter queue counts.
- Redis availability and cache hit rate.

The dashboard should help engineers identify whether a problem originates in the application, database, queue, worker, or external provider.

## 9.7 Incident Response

When a critical alert fires, the on-call engineer will:

1. Acknowledge the alert and identify the affected service.
2. Check dashboards, logs, and traces.
3. Determine whether booking correctness or only background delivery is affected.
4. Stop unsafe retries or disable a failing integration if necessary.
5. Restore service using rollback, failover, or controlled worker recovery.
6. Verify that bookings, reminders, and calendar records are consistent.
7. Communicate impact and recovery status to stakeholders.
8. Complete a blameless post-incident review and record preventive actions.

The primary objective is to protect interview booking correctness while restoring normal service.




