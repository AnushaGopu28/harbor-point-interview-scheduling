# Harbor Point Interview Scheduling System
## System Design Document

**Project:** Harbor Point Jobs – Interview Scheduling  
**Document type:** System Design Proposal  
**Status:** Proposed  
**Purpose:** Evaluate the architecture, scalability, reliability, security, and operational requirements for adding interview scheduling to Harbor Point Jobs.

---

# 1. Executive Overview

Harbor Point Staffing wants to introduce an interview scheduling feature into its existing Harbor Point Jobs platform. The feature will allow recruiters to propose interview times, candidates to select a suitable time, and client hiring managers to confirm the selection.

After confirmation, the system will coordinate calendar invitations and reminders for the recruiter, candidate, and hiring manager. Users with the correct permissions must also be able to reschedule or cancel interviews. Recruiters need a central page where they can view interviews associated with their jobs.

This design proposes a reliable, scalable scheduling system using a stateless application service, PostgreSQL as the primary source of truth, and asynchronous background workers for reminders, email, and calendar synchronization.

The most important design priority is **preventing double bookings**. The database—not just application code—will enforce scheduling conflicts. The second priority is ensuring that slow or unavailable external email and calendar providers do not prevent users from booking interviews.

The proposal is designed around the supplied workload:

- 400,000 daily active users.
- Peak platform traffic of 460 requests per second on Mondays.
- 60,000 applications per day.
- 8,000 interviews per week.

The system will initially use a single primary relational database with high availability rather than introducing unnecessary database sharding. This keeps the architecture understandable and operationally manageable while supporting the expected scheduling workload.

# 2. Goals and Scope

## 2.1 Business Goals

The system should:

1. Reduce manual coordination between recruiters, candidates, and hiring managers.
2. Make interview booking straightforward on desktop and mobile devices.
3. Support participants who work in different time zones.
4. Prevent two active interviews from using the same candidate's or hiring manager's time.
5. Send calendar invitations and reminders reliably.
6. Give recruiters a consolidated view of interviews for their jobs.
7. Allow authorized users to reschedule and cancel interviews.

## 2.2 Functional Requirements

| ID | Requirement | Expected behavior |
|---|---|---|
| FR-01 | Propose interview slots | Recruiters can propose up to five available time slots. |
| FR-02 | Select a slot | Candidates can select one proposed slot. |
| FR-03 | Confirm interview | The client hiring manager must confirm the selected slot. |
| FR-04 | Send invitations | The system sends calendar invitations to all three participants after confirmation. |
| FR-05 | Send reminders | The system schedules reminders 24 hours and 1 hour before the interview. |
| FR-06 | Reschedule | Authorized users can request a new interview time. |
| FR-07 | Cancel | Authorized users can cancel an interview. |
| FR-08 | Recruiter dashboard | Recruiters can view interviews associated with their jobs on one page. |
| FR-09 | Time-zone display | Each participant sees interview times in their own time zone. |
| FR-10 | Prevent conflicts | The system prevents overlapping active interviews for the same candidate or hiring manager. |
| FR-11 | Track status | Users can see whether an interview is proposed, awaiting confirmation, confirmed, cancelled, or completed. |
| FR-12 | Audit changes | The system records who created, confirmed, rescheduled, or cancelled an interview. |

## 2.3 Out of Scope

The initial release will not include:

- Video conferencing or meeting-room hosting.
- AI-based candidate ranking or interview recommendations.
- Automatic interviewer selection.
- Payroll, employment eligibility, or hiring decisions.
- Full calendar application functionality.
- Complex recurring interview schedules.
- Integration with every calendar provider.

The first version will focus on reliable scheduling and integration with selected email and calendar providers.

# 3. Non-Functional Requirements

Non-functional requirements describe how well the system must work.

| Category | Target | Reason |
|---|---|---|
| Booking API latency | p95 ≤ 300 ms; p99 ≤ 700 ms | Booking should feel responsive. |
| Recruiter dashboard latency | p95 ≤ 500 ms for a page of 50 interviews | Recruiters need quick access to schedules. |
| Booking availability | 99.9% monthly SLO | Scheduling should remain available during normal operating conditions. |
| Scheduling correctness | Zero overlapping active bookings for the same candidate or hiring manager | Prevents conflicting interviews. |
| Reminder timeliness | 99% of reminders submitted to the delivery queue within 5 minutes of their due time while the provider is healthy | Keeps reminders close to their intended time. |
| Data durability | Committed bookings must survive an application-server failure | Prevents lost interviews. |
| Recovery point objective | RPO ≤ 5 minutes | Limits possible data loss during disaster recovery. |
| Recovery time objective | RTO ≤ 60 minutes | Restores the service within a reasonable period. |
| Security | TLS in transit, encryption at rest, role-based access control | Protects participant and interview information. |
| Scalability | Support the supplied peak platform workload without relying on synchronous external provider calls | Keeps booking responsive as traffic grows. |

**Important clarification:** The 99.9% availability target applies to the core booking API. Email and calendar providers are external dependencies. Their temporary failure must not make the booking API unavailable.

## 3.1 Consistency Requirements

Interview scheduling requires strong consistency for booking decisions.

For example, if two candidates attempt to book the same hiring manager's available time, the system must not confirm both bookings.

PostgreSQL will enforce this rule through database constraints inside a transaction. Application-level availability checks alone are not sufficient because two requests can pass the same check at nearly the same time.

The recruiter dashboard may use a short-lived cache for display purposes, but the booking operation must always validate against the primary database.

## 3.2 Security and Data Protection

The system will apply the following controls:

All application communication uses HTTPS.

Database storage and backups use encryption at rest.

Role-based access control limits actions to authorized recruiters, candidates, and hiring managers.

Candidate and participant information is visible only to authorized users.

Calendar and email credentials are stored in a secrets manager.

Sensitive information and access tokens are excluded from application logs.

Important scheduling actions are recorded in an audit table.

Data retention and deletion follow the organization's approved policies.

# 4. Workload Estimates

Workload estimates help determine whether the proposed architecture can handle normal and peak traffic. The calculations below use the workload supplied in the project scenario.

## 4.1 Given Workload

| Metric | Value |
|---|---:|
| Daily active users | 400,000 |
| Monday peak platform traffic | 460 requests/second |
| Applications per day | 60,000 |
| Interviews per week | 8,000 |
| Participants per interview | 3 |
| Reminders per participant | 2 |
| Reminder times | 24 hours and 1 hour before the interview |

The interview scheduling service handles only a portion of the platform's total requests. Therefore, the 460 requests per second should not be treated as 460 booking requests per second.

## 4.2 Booking Request Rate

There are 8,000 interviews per week.

There are 604,800 seconds in one week.

**Average booking rate:**

8,000 / 604,800 = 0.0132 bookings per second.

This is approximately one booking every 76 seconds.

For planning purposes, assume the busiest period is five times the weekly average.

**Estimated peak booking rate:**

0.0132 × 5 = 0.066 bookings per second.

This is still less than one booking per second.

The five-times peak factor is a planning assumption, not a measured traffic pattern. Actual production traffic should be monitored and the estimate updated.

## 4.3 Reminder Email Rate

Each confirmed interview has three participants:

1. Candidate.
2. Recruiter.
3. Client hiring manager.

Each participant receives two reminders:

- One reminder 24 hours before the interview.
- One reminder 1 hour before the interview.

Therefore:

3 participants × 2 reminders = 6 reminder emails per interview.

**Weekly reminder volume:**

8,000 interviews × 6 emails = 48,000 reminder emails per week.

**Average reminder email rate:**

48,000 / 604,800 = 0.0794 emails per second.

**Estimated peak reminder email rate:**

0.0794 × 5 = 0.397 emails per second.

The reminder service can comfortably handle this estimated workload with a small worker pool. Workers can be scaled horizontally if queue depth increases.

These estimates count reminder messages only. Initial calendar invitations, rescheduling notifications, cancellations, and other transactional emails create additional traffic.

## 4.4 Yearly Data Storage Estimate

Assume the system creates approximately 20 KB of logical scheduling data per interview. This includes:

- Interview record.
- Participant references.
- Reminder records.
- Delivery status information.
- Audit metadata.

**Annual interview volume:**

8,000 × 52 = 416,000 interviews per year.

**Logical storage:**

416,000 × 20 KB = 8,320,000 KB.

Approximately 8.32 GB of logical data per year using decimal units.

Allowing approximately twice that amount for indexes, metadata, and database overhead:

8.32 GB × 2 = 16.64 GB.

The estimated annual database storage growth is therefore approximately **17 GB per year**.

This estimate excludes email bodies, calendar-provider storage, attachments, database backups, and unrelated Harbor Point Jobs data. Actual storage should be measured after launch.

## 4.5 Capacity and Scaling Decision

The calculated booking and reminder rates are relatively low compared with the overall platform traffic.

The initial design will therefore use:

- A stateless scheduling API that can run on multiple application instances.
- One highly available PostgreSQL primary database with a standby replica.
- A durable queue for asynchronous work.
- A small pool of background workers.
- Horizontal scaling of workers when queue age or queue depth increases.

Database sharding is not justified for the initial workload. It would introduce additional operational complexity, including cross-shard queries and more difficult consistency management.

The system should first scale through appropriate indexes, query optimization, connection pooling, and additional stateless application instances. Sharding can be reconsidered if measured database capacity becomes a bottleneck.


