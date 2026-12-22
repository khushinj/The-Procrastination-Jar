# Technical Decisions

All items below are intentionally TBD until explicitly selected.

| Area | Status | Notes |
|---|---|---|
| Frontend framework | TBD | Choose for responsive UI and maintainability. |
| Language | TBD | TypeScript is a candidate. |
| Styling/component system | TBD | Must support the approved design and accessibility. |
| Animation | TBD | Prefer lightweight motion and reduced-motion support. |
| Backend runtime/framework | TBD | Must enforce domain rules and authorization. |
| Database | TBD | Must support ownership, lifecycle and reliable transactions. |
| Authentication | TBD | Must support guest use and safe account migration. |
| API design | TBD | Define contracts after domain boundaries. |
| Hosting | TBD | Choose after stack and deployment needs are known. |
| PWA/offline sync | TBD | Define caching, queue and conflict resolution. |
| Notifications | TBD | In-app reminders first; external provider TBD. |
| Payments | TBD | Pricing and provider TBD. |
| Testing | TBD | Select unit, integration and end-to-end tooling. |
| CI/CD | TBD | Add automated checks after the app scaffold. |

## Decision principles
1. Prefer the simplest architecture that meets confirmed requirements.
2. Keep business rules out of presentation components.
3. Enforce security-sensitive rules on the server.
4. Document alternatives, rationale, consequences and migration costs.

## Decision record template
Record the date, decision, context, alternatives, rationale and consequences for each significant technical choice.
