# WORKFLOWSTATES.md

YouTube Video Downloader - Blazor Server Edition

**Workflow State:** [`COMPLETED`]

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

## 📄 File: `wwwroot/docs/global/common/WORKFLOWSTATES.md`:

* **Artifact ID:** `yt-workflow-states`

* The workflow states used to keep track of the state of any/and all work items and tasks we need to achieve to create the YouTube Downloader Blazor project.

> ⚠️ 4 x open/close backtick fencing was used for this markdown code snippet to ensure all child code snippets are wrapped correctly.

````markdown


# YouTube Video Downloader - Blazor Server Edition

## Workflow States

The **Jason Silvestri Open Project EXperiences (JSopX™) JSopX™** Enterprise-Level Solution is a modular SaaS architecture designed to provide comprehensive health management services. We use `Workflow States` to managed the state of steps, processes, actions, entities, and more, throughout the JSopX™ eco system.

---

[`Home`](/README.md) » **[`Workflow States`](./WORKFLOWSTATES.md)** » [`Artifacts`](/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/ARTIFACTS-BRIDGE.md) » [`Check List`](/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/CHECKLIST.md)

---


### Table of Contents

1. [Created](#created)
2. [Queued](#queued)
3. [In Progress](#in-progress)
4. [Waiting](#waiting)
5. [Passed](#passed)
6. [Failed](#failed)
7. [Rejected](#rejected)
8. [Cancelled](#cancelled)
9. [Skipped](#skipped)
10. [Timeout](#timeout)
11. [Network Error](#network-error)
12. [Validation Error](#validation-error)
13. [Retrying](#retrying)
14. [Blocked](#blocked)
15. [Completed](#completed)
16. [To Do](#to-do)
17. [Started](#started)
18. [Pending](#pending)
19. [Expired](#expired)
20. [Approved](#approved)
21. [Sent](#sent)
22. [Received](#received)
23. [Under Review](#under-review)
24. [Soft Delete](#soft-delete)
25. [Hard Delete](#hard-delete)
26. [Unknown](#unknown)
27. [Null or Empty](#null-or-empty)
28. [Active](#active)

---

## Workflow States Table

| ID   | Workflow State       | Condensed Description                                                                  |
|:---- |:-------------------- |:-------------------------------------------------------------------------------------- |
| `1`  | [`CREATED`]          | A step, process, action or entity that has been created.                               |
| `2`  | [`QUEUED`]           | A step, process, action or entity that has begun.                                      |
| `3`  | [`IN PROGRESS`]      | A step, process, action or entity that is in progress.                                 |
| `4`  | [`WAITING`]          | A step, process, action or entity that has begun, but is waiting for a response.       |
| `5`  | [`PASSED`]           | A step, process, action or entity that has passed all tests.                           |
| `6`  | [`FAILED`]           | A step, process, action or entity that ended unsuccessfully.                           |
| `7`  | [`REJECTED`]         | A step, process, action or entity that was denied or not approved.                     |
| `8`  | [`CANCELLED`]        | A step, process, action or entity that was cancelled.                                  |
| `9`  | [`SKIPPED`]          | A step, process, action or entity that was bypassed.                                   |
| `10` | [`TIMEOUT`]          | A step, process, action or entity that ended unsuccessfully due to timeout.            |
| `11` | [`NETWORK ERROR`]    | A step, process, action or entity that ended unsuccessfully due to a network error.    |
| `12` | [`VALIDATION ERROR`] | A step, process, action or entity that ended unsuccessfully due to a validation error. |
| `13` | [`RETRYING`]         | A step, process, action or entity that ended unsuccessfully after retrying.            |
| `14` | [`BLOCKED`]          | A step, process, action or entity that was blocked.                                    |
| `15` | [`COMPLETED`]        | A step, process, action or entity that finished successfully.                          |
| `16` | [`TO DO`]            | A step, process, action or entity that has not been started yet.                       |
| `17` | [`STARTED`]          | A step, process, action or entity that has begun.                                      |
| `18` | [`PENDING`]          | A step, process, action or entity that is waiting for further action.                  |
| `19` | [`EXPIRED`]          | A step, process, action or entity that timed out before completion.                    |
| `20` | [`APPROVED`]         | A step, process, action or entity that received approval.                              |
| `21` | [`SENT`]             | A step, process, action or entity that was transmitted outward.                        |
| `22` | [`RECEIVED`]         | A step, process, action or entity that was accepted or delivered.                      |
| `23` | [`UNDER REVIEW`]     | A step, process, action or entity that is being evaluated.                             |
| `24` | [`SOFT DELETE`]      | A step, process, action or entity that was marked deleted, but retained historically.  |
| `25` | [`HARD DELETE`]      | A step, process, action or entity that marked deleted and can be removed permanently.  |
| `26` | [`UNKNOWN`]          | The outcome of a step, process or action that is undefined.                            |
| `27` | [`NULL OR EMPTY`]    | A step, process, action or entity that returned nothing or no result.                  |
| `28` | [`ACTIVE`]           | A step, process, action or entity that is currently active.                            |

> These Workflow States can change at anytime. 

[`⇧ Back to Top`]

---

### Created

This workflow state occurs when a process or action has been created.  

- **Developer Use:** Persisted in databases as an enum to indicate a task has been created; used in workflow logs to mark initial transaction entries.  
- **Business Use:** Indicates a request or action is in motion but not yet reviewed.  

**Usage Examples:**  

- Marking a customer order as `Started` once payment validation begins.  
- Recording a background job as `Started` in a task scheduler.  

[`⇧ Back to Top`]

---

### Queued

This state indicates that a step, process, or action has been submitted and is waiting for available resources to begin execution.

- **Developer Use:** Stored as an entry in a message queue (e.g., RabbitMQ, Kafka) or a task scheduler database, awaiting pickup by a worker process.
- **Business Use:** Provides visibility into the backlog of work and helps manage expectations regarding processing times; a key metric for service level agreements (SLAs).

**Usage Examples:**

- A video processing job added to a queue awaiting an available GPU server.
- An email campaign marked as `QUEUED` until the scheduled send time is reached.

[`⇧ Back to Top`]

---

### In Progress

This workflow state signifies that the process or action is actively executing and has not yet reached a final or waiting state.

- **Developer Use:** Used to lock records during processing to prevent concurrent updates; updated frequently in logs to show liveness of a long-running task.
- **Business Use:** Allows stakeholders to track which items are actively being worked on and monitor overall system throughput.

**Usage Examples:**

- A data migration script is currently `IN PROGRESS` in a server log.
- A user account status is set to `IN PROGRESS` during the multi-step onboarding flow.

[`⇧ Back to Top`]

---

### Waiting

This state occurs when an active process has paused its own execution and is waiting for an external response, input, or dependency to be met.

- **Developer Use:** Often implemented using asynchronous programming patterns, where the current thread yields until a callback or signal is received.
- **Business Use:** Helps identify external bottlenecks in a workflow, clarifying that the internal system is not at fault for delays.

**Usage Examples:**

- An API call is `WAITING` for a response from a third-party payment provider.
- A workflow step is `WAITING` for a user to upload a required document.

[`⇧ Back to Top`]

---

### Passed

This state indicates a specific check, test, or condition within a workflow has been met successfully.

- **Developer Use:** Commonly used in continuous integration/continuous deployment (CI/CD) pipelines to mark unit tests or security scans as successful, allowing the pipeline to proceed.
- **Business Use:** Provides confirmation that quality gates have been satisfied and that the process meets required standards.

**Usage Examples:**

- An automated credit check `PASSED` during a loan application process.
- All code quality tests `PASSED` in a nightly build report.

[`⇧ Back to Top`]

---

### Cancelled

This state occurs when a process or action is terminated prematurely by a user, system, or defined business rule.

- **Developer Use:** Triggers necessary cleanup operations or transaction rollbacks to return the system to a consistent state; requires robust error handling to manage mid-process termination.
- **Business Use:** Used to manage user requests for termination or to halt processes that are no longer valid, such as cancelling a fraudulent order.

**Usage Examples:**

- A customer `CANCELLED` an order before it was shipped.
- A background data sync job was `CANCELLED` by a system administrator.

[`⇧ Back to Top`]

---

### Timeout

This state signifies that a process ended unsuccessfully because it exceeded the maximum allowed time for execution or response.

- **Developer Use:** Essential for preventing indefinite resource consumption; often triggers an alert or a retry mechanism after failure.
- **Business Use:** Guarantees that system processes adhere to performance SLAs and fail gracefully rather than hanging indefinitely.

**Usage Examples:**

- An API request to an external service `TIMEOUT` after 30 seconds.
- A database query was terminated by the system because it hit a 60-second `TIMEOUT` limit.

[`⇧ Back to Top`]

---

### Network Error

This state captures a failure specifically caused by an inability to communicate over a network connection.

- **Developer Use:** Used to distinguish connectivity problems from application logic errors; often handled with specific retry logic that accounts for transient network issues.
- **Business Use:** Helps support teams diagnose issues related to connectivity or infrastructure rather than application bugs.

**Usage Examples:**

- An e-commerce checkout failed due to a `NETWORK ERROR` connecting to the payment gateway.
- A data synchronization job failed because the remote server was unreachable due to a `NETWORK ERROR`.

[`⇧ Back to Top`]

---

### Validation Error

This state occurs when data provided does not meet the required format, constraints, or business rules, preventing the process from continuing successfully.

- **Developer Use:** Returned to the client or user interface to prompt correction of input data; prevents bad data from corrupting the database or downstream systems.
- **Business Use:** Ensures data integrity and compliance with business rules; clearly defines why an input was unacceptable.

**Usage Examples:**

- A user registration form returned a `VALIDATION ERROR` because the email address format was invalid.
- An API payload failed to process because a required field was missing, resulting in a `VALIDATION ERROR`.

[`⇧ Back to Top`]

---

### Retrying

This is an intermediate state for processes that have failed transiently and are automatically attempting to run again.

- **Developer Use:** Part of a resilient system design pattern (e.g., exponential backoff) used to handle temporary failures without manual intervention.
- **Business Use:** Provides transparency that the system is actively working to resolve an intermittent issue without flagging a permanent `FAILED` status.

**Usage Examples:**

- A background job that temporarily lost a database connection is now `RETRYING`.
- An email dispatch service that failed the first attempt is currently `RETRYING` delivery.

[`⇧ Back to Top`]

---

### Blocked

This state indicates that the process cannot proceed due to an external dependency or constraint that must be resolved manually or by another system action.

- **Developer Use:** Often requires an administrator override or resolution of a dependency before the process can be manually transitioned to an active state.
- **Business Use:** Highlights items that require intervention from a human operator or resolution of a compliance issue before work can continue.

**Usage Examples:**

- A user account is `BLOCKED` pending identity verification documents.
- A software deployment pipeline is `BLOCKED` because a critical security vulnerability was detected.

[`⇧ Back to Top`]

---

### Started

This workflow state occurs when a process or action has been initiated.  

- **Developer Use:** Persisted in databases as an enum to indicate a task has begun; used in workflow logs to mark initial transaction entries.  
- **Business Use:** Indicates a request or action is in motion but not yet reviewed.  

**Usage Examples:**  

- Marking a customer order as `Started` once payment validation begins.  
- Recording a background job as `Started` in a task scheduler.  

[`⇧ Back to Top`]

---

### Skipped

A process was intentionally bypassed.  

- **Developer Use:** Logged to prevent duplicate actions in automation or short-circuit unnecessary pipeline steps.  
- **Business Use:** Documents efficiency when redundant tasks are avoided.  

**Usage Examples:**  

- Skipping a workflow step because a report is already generated.  
- Ignoring a batch job step when pre-conditions are unmet.  

[`⇧ Back to Top`]

---

### Pending

A process is waiting for external input or approval.  

- **Developer Use:** Stored as a queued job in APIs or message brokers.  
- **Business Use:** Clarifies that responsibility lies with another actor.  

**Usage Examples:**  

- Pending HR approval before onboarding a new employee.  
- API job pending completion of a third-party callback.  

[`⇧ Back to Top`]

---

### Expired

This state occurs when a process times out.  

- **Developer Use:** Captures session timeouts, SLA violations, or expired tokens.  
- **Business Use:** Highlights compliance deadlines that passed without resolution.  

**Usage Examples:**  

- A password reset link expiring after 24 hours.  
- Workflow approval request expiring after an SLA period.  

[`⇧ Back to Top`]

---

### Rejected

Indicates denial of a process after review.  

- **Developer Use:** Stored in approval engines or API response states.  
- **Business Use:** Enforces authority chains and provides audit history.  

**Usage Examples:**  

- Rejected loan application by underwriting.  
- Rejected code pull request in GitHub.  

[`⇧ Back to Top`]

---

### Failed

Captures unsuccessful process completion.  

- **Developer Use:** Logged for retries, alerts, or error escalation.  
- **Business Use:** Signals systemic or process issues to be addressed.  

**Usage Examples:**  

- Database transaction failure rolled back.  
- Payment gateway failure during checkout.  

[`⇧ Back to Top`]

---

### Approved

Marks process as validated and authorized.  

- **Developer Use:** Used in workflow gates requiring supervisory checks.  
- **Business Use:** Reflects governance and approval chains.  

**Usage Examples:**  

- Approved PTO request in HR system.  
- Approved budget allocation in finance workflows.  

[`⇧ Back to Top`]

---

### Completed

Represents successful execution.  

- **Developer Use:** Used to close workflow logs and trigger follow-ups.  
- **Business Use:** Signifies closure with no further action required.  

**Usage Examples:**  

- Order marked completed after shipment is delivered.  
- Automation pipeline marking a build completed.  

[`⇧ Back to Top`]

---

### To Do

Represents a step, process, action or entity that still needs to be started.  

- **Developer Use:** Used to keep track of what still needs to be done.  
- **Business Use:** Signifies status on items that are still required.  

**Usage Examples:**  

- Order marked to-do means someone hasn't even started yet.  
- Automation pipeline my bottleneck.  

[`⇧ Back to Top`]

---

### Sent

Signals outbound communication.  

- **Developer Use:** Stored to confirm dispatch of emails, messages, or API payloads.  
- **Business Use:** Provides proof of dispatch for compliance.  

**Usage Examples:**  

- Sent confirmation email for order processing.  
- Outbound webhook sent to a partner system.  

[`⇧ Back to Top`]

---

### Received

Captures confirmation of delivery.  

- **Developer Use:** Logged as final delivery status.  
- **Business Use:** Provides assurance of message receipt.  

**Usage Examples:**  

- Received webhook acknowledgment from partner.  
- Package delivery confirmation received in tracking system.  

[`⇧ Back to Top`]

---

### Under Review

A process is actively being evaluated.  

- **Developer Use:** Stored as intermediate state in workflows.  
- **Business Use:** Used in audits, legal checks, or staged approvals.  

**Usage Examples:**  

- Compliance review in progress for regulatory filing.  
- Pull request under review before merge.  

[`⇧ Back to Top`]

---

### Soft Delete

Marks an item deleted but not erased.  

- **Developer Use:** Record remains with `isDeleted=true` for recovery or audit.  
- **Business Use:** Meets record retention requirements while hiding from end users.  

**Usage Examples:**  

- Soft-deleted user account in SaaS app.  
- Archived invoice retained for compliance.  

[`⇧ Back to Top`]

---

### Hard Delete

Represents permanent deletion.  

- **Developer Use:** Ensures full removal from persistence layers.  
- **Business Use:** Fulfills GDPR or similar “right to be forgotten.”  

**Usage Examples:**  

- Customer data hard-deleted on account closure.  
- Test data permanently deleted after project closeout.  

[`⇧ Back to Top`]

---

### Unknown

Indicates undefined or indeterminate outcome.  

- **Developer Use:** Used for error handling or placeholder in APIs.  
- **Business Use:** Flags ambiguity until clarified.  

**Usage Examples:**  

- Unknown status returned by an unstable API.  
- Workflow state unknown due to incomplete logs.  

[`⇧ Back to Top`]

---

### Null or Empty

Represents no data result.  

- **Developer Use:** Used when queries return no records.  
- **Business Use:** Clarifies distinction between “no result” vs. “error.”  

**Usage Examples:**  

- Empty search result in database.  
- Null response from external system query.  

[`⇧ Back to Top`]

---

### Active

Represents a live or current process.  

- **Developer Use:** Tracks running sessions or jobs.  
- **Business Use:** Denotes customers, workflows, or records currently in effect.  

**Usage Examples:**  

- Active customer subscription.  
- Active job instance running in scheduler.  

---

[`Home`](/README.md) » **[`Workflow States`](./WORKFLOWSTATES.md)** » [`Artifacts`](/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/ARTIFACTS-BRIDGE.md) » [`Check List`](/YouTube-Downloader-Blazor/wwwroot/docs/global/solutions/YouTube-Downloader-Blazor/artifacts/CHECKLIST.md)

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)


###### Copyright © 2026 - All Rights Reserved by Jason Silvestri

[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

<!-- Short Form LocalWorkflow States Links of all JSopX™ Workflow States -->

[`CREATED`]: ./WORKFLOWSTATES.md#created

[`QUEUED`]: ./WORKFLOWSTATES.md#queued

[`IN PROGRESS`]: ./WORKFLOWSTATES.md#in-progress

[`WAITING`]: ./WORKFLOWSTATES.md#waiting

[`PASSED`]: ./WORKFLOWSTATES.md#passed

[`FAILED`]: ./WORKFLOWSTATES.md#failed

[`REJECTED`]: ./WORKFLOWSTATES.md#rejected

[`CANCELLED`]: ./WORKFLOWSTATES.md#cancelled

[`SKIPPED`]: ./WORKFLOWSTATES.md#skipped

[`TIMEOUT`]: ./WORKFLOWSTATES.md#timeout

[`NETWORK ERROR`]: ./WORKFLOWSTATES.md#network-error

[`VALIDATION ERROR`]: ./WORKFLOWSTATES.md#validation-error

[`RETRYING`]: ./WORKFLOWSTATES.md#retrying

[`BLOCKED`]: ./WORKFLOWSTATES.md#blocked

[`COMPLETED`]: ./WORKFLOWSTATES.md#completed

[`TO DO`]: ./WORKFLOWSTATES.md#to-do

[`STARTED`]: ./WORKFLOWSTATES.md#started

[`PENDING`]: ./WORKFLOWSTATES.md#pending

[`EXPIRED`]: ./WORKFLOWSTATES.md#expired

[`APPROVED`]: ./WORKFLOWSTATES.md#approved

[`SENT`]: ./WORKFLOWSTATES.md#sent

[`RECEIVED`]: ./WORKFLOWSTATES.md#received

[`UNDER REVIEW`]: ./WORKFLOWSTATES.md#under-review

[`SOFT DELETE`]: ./WORKFLOWSTATES.md#soft-delete

[`HARD DELETE`]: ./WORKFLOWSTATES.md#hard-delete

[`UNKNOWN`]: ./WORKFLOWSTATES.md#unknown

[`NULL OR EMPTY`]: ./WORKFLOWSTATES.md#null-or-empty

[`ACTIVE`]: ./WORKFLOWSTATES.md#active


````

---

[`Home`](/README.md) » **[`Artifacts`](../ARTIFACTS-BRIDGE.md)** » [`Check List`](../CHECKLIST.md)

---

##### [JSopX.com](https://www.jsopx.com/) | [Jason's Official Website](https://www.jsilvestri.com/) | [X](https://www.x.com/JasonSilvestri) | [LinkedIn](http://www.linkedin.com/in/JasonSilvestri) | [GitHub](https://github.com/JasonSilvestri) | [Gmail](mailto:therealjasonsilvestri@gmail.com) | [Phone : 508-851-9445](phoneto:508-851-9445)

###### Developed with assistance from [Claude AI](https://claude.ai) by [Anthropic](https://www.anthropic.com)


###### Copyright © 2026 - All Rights Reserved by Jason Silvestri


[`⇧ Back to Top`]: #table-of-contents "Primary document table of contents"

[`COMPLETED`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#completed
[`TO DO`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#to-do
[`PENDING`]: /YouTube-Downloader-Blazor/wwwroot/docs/global/common/WORKFLOWSTATES.md#pending
