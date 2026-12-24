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
| Scheduling correctness | Zero overlapping active bookings for the same candidate or hiring manager |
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
7. **Transactional outbox:** Stores an
