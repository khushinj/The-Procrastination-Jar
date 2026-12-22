# System Design

## Goals
Build a premium responsive experience with a fast core interaction, secure data ownership, reliable task state transitions and maintainable boundaries.

## Logical architecture
```text
Browser / PWA
  ├── Presentation: Home, Jars, Picked Task, Paused, Overdue,
  │                 Recurring, Progress, History, Settings
  ├── Client application: forms, jar interactions, timer UI,
  │                       local cache and offline operation queue
  └── API boundary
       ├── Authentication and session handling
       ├── Jar and task operations
       ├── Pick / complete / return / pause / resume
       ├── Recurrence and deadline operations
       ├── Progress and history queries
       └── Domain services
            ├── Selection rules
            ├── Task lifecycle rules
            ├── Return-window enforcement
            ├── Premium entitlement checks
            └── Recurrence scheduling
                 └── Persistence layer
```
This is a logical design, not a final framework or vendor selection.

## Domain entities
- **User/session:** registered account or guest owner identity.
- **Jar:** belongs to a guest or registered user.
- **Task:** title, optional details, priority, estimate, deadline, jar association and lifecycle state.
- **Task occurrence:** individual instance of a recurring task.
- **Task event:** picked, returned, paused, resumed, completed, missed or skipped event.
- **Entitlement:** Free or Premium access, enforced by trusted server-side logic.

## Lifecycle
```text
In Jar -> Active -> Completed
              |
              +-> Returned -> In Jar
              |
              +-> Paused -> Active (only if no other active task)

In Jar -> Overdue -> updated future due date -> In Jar
```
A paused task may become overdue. Preserve both facts rather than silently losing paused state.

## Invariants
- At most one active picked task per user across all jars.
- A picked task remains associated with its source jar.
- Picked tasks cannot be edited or deleted.
- Free random selection gives eligible tasks equal probability.
- Premium weighted selection is random and priority-weighted.
- Time-based selection only considers tasks that fit the available time.
- Overdue tasks are excluded from normal selection.
- Return limits are enforced using a rolling three-hour window.
- Completion creates a durable history record.
- Guest migration must not duplicate or lose jars, tasks, active state or history.
- Premium entitlements and ownership are checked server-side.

## Offline and synchronization
The PWA may cache the application shell and locally available task data. Offline mutations should use stable operation identifiers and synchronize when connectivity returns. Define conflict handling for concurrent edits, completion, returns and guest migration before enabling multi-device sync. Do not assume last-write-wins is safe for every lifecycle transition.

## Security
Validate ownership on every operation. Enforce the active-task invariant transactionally. Enforce return limits and Premium entitlements on the server. Never trust client-supplied user IDs or entitlement flags. Keep secrets out of source control. Apply input validation, rate limiting and safe error handling.

## Deployment
Hosting topology is TBD until the application stack is selected. Keep environment-specific configuration and secrets outside source control.
