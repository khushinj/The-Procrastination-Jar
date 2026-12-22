# Project Scope

## Confirmed product scope
- Responsive web application.
- Guest mode and optional accounts.
- Hidden-title task chits in jars.
- Quick-add with optional task details.
- Free random selection.
- Premium priority-weighted and time-based selection.
- One globally active picked task.
- Complete and return actions.
- Optional Five-Minute Start.
- Deadline reminders and separate Overdue section.
- Completed history and basic progress.
- Premium multiple jars, pause and recurring tasks.
- Planned PWA support.

## Product constraints
- Cloud sync for signed-in users is free.
- Free users have one jar; Premium users may have multiple named jars.
- Priority and duration do not influence Free random selection.
- Deadlines do not influence normal random selection.
- Only one task may be actively picked across all jars.
- Paused tasks release the active slot; maximum three paused tasks for Premium.
- Picked tasks cannot be edited or deleted until completed or returned.
- Maximum three returns in a rolling three-hour window.
- Avoid guilt-based language for returns, missed deadlines and skipped occurrences.

## Initial delivery milestone
Focus first on a polished responsive frontend and the core jar interaction. Add authentication, payments, notifications, backend scheduling and cross-device synchronization in later increments with appropriate tests.

## Not in the initial milestone
- Production payment processing.
- Production push notification delivery.
- Full recurring-task scheduler.
- Multi-device conflict resolution.
- Advanced analytics.
- Voice-based task creation.
- Native iOS or Android applications.

## Open implementation decisions
Frontend framework, backend runtime, database, authentication provider, API contracts, hosting, PWA/offline strategy, notification provider, payment provider, testing framework and CI/CD remain to be selected. See [Technical Decisions](technical-decisions.md).
