# Product Overview

## Summary
The Procrastination Jar helps people move from indecision to action. Users add pending tasks as virtual chits, pick one without seeing its title beforehand, and focus on that task.

## Product principles
- Reduce decision friction.
- Encourage momentum without guilt or pressure.
- Keep the experience premium, minimal and intuitive.
- Keep task titles hidden inside the jar.
- Protect user data and make it recoverable.
- Use accessible, lightweight motion.

## Task creation
A task requires a title. Optional fields: description, priority (High/Medium/Low), estimated duration (presets or custom), due date and optional due time. Quick-add should be the primary path, with optional details available when needed.

## Jar visibility and editing
Task titles remain hidden while chits are inside the jar. Jar name and task count may be visible. When editing, the jar opens into an editing view; chits temporarily share a consistent appearance so the user can select one. After editing, the jar closes and the chit returns to its assigned visual colour.

## Selection
- Free: completely random selection among eligible tasks.
- Premium priority mode: weighted random, not highest-priority-first.
- Premium time mode: randomly select only from tasks whose estimated duration fits the available time.
- If no task fits, show a clear empty state.
- Deadlines do not secretly influence random selection.
- Overdue tasks are excluded from normal jar selection.

## Active task and completion
Only one task can be actively picked at a time across all jars. A picked task stays associated with its original jar and cannot be edited or deleted until completed or returned. Completion records timestamp, original estimate, due date and whether it was late. Late completion still counts fully.

## Five-Minute Start
Available to Free and Premium users. It is optional and encourages starting for five minutes; it does not automatically complete the task.

## Returns
A picked task can be returned once during that pick. Maximum three returns in any rolling three-hour window, for both tiers. If the limit is reached, the task remains visible and can still be completed. Communicate limits neutrally.

## Free and Premium
**Free:** one jar, random selection, task management, one active picked task, Five-Minute Start, due dates, basic history and progress, guest access, optional account and free cloud sync for signed-in users.

**Premium:** multiple named jars, priority-weighted random selection, time-based selection, pause and recurring tasks. Advanced analytics may be considered later. Pricing and final entitlement limits remain TBD. Cloud sync is not paywalled.

## Paused tasks
Premium users can pause only the currently picked task. It moves to Paused Tasks and releases the active slot. Maximum three paused tasks simultaneously. Details and deadline are preserved. Resuming is blocked while another task is active. One reminder is planned after three days, subject to notification preferences. If its deadline passes while paused, it becomes overdue while retaining its paused state.

## Recurring tasks
Premium schedules: daily, weekly, monthly and custom selected days. Each occurrence is tracked separately. Completion generates the next scheduled occurrence. Missed occurrences are recorded and not carried forward. Intentional skips are recorded separately. Recurrence can be paused or disabled. Resuming a paused recurring task follows the next scheduled date, not an immediate duplicate.

## Deadlines
Due dates are available to everyone. Planned reminders are 24 hours and five hours before the deadline when those times are still in the future. Notifications are opt-in. Overdue tasks move to a separate section, remain editable and are excluded from normal selection. Updating a due date to a future date returns the task to the eligible jar pool.

## Navigation
Core app navigation: Home, Jars, Progress and History. Recurring tasks, paused tasks, completed history and progress have dedicated icon-led entry points and focused screens or overlays. A Stories page is not part of the confirmed core app navigation.

## Empty states
A never-used jar invites the user to add a first task. A jar emptied through completion may show a restrained celebration and compact progress summary.

## Platform
Responsive web application with planned PWA support. Offline caching, installability and safe synchronization need a defined technical design before implementation.
