# Project Scope

## Project direction

The initial product direction is a responsive web application centered on a virtual jar of pending tasks. Users add tasks, choose one at random, and complete it to build momentum. Guest access and optional user accounts are planned, as are free and Premium functionality and PWA support.

## Goals

- Make it easy to add pending tasks and select one to work on.
- Use a random draw as the primary way to help users decide what to do next.
- Keep the experience focused, intuitive, and visually polished.
- Plan for guest use as well as optional accounts.
- Establish a clear foundation for future free and Premium offerings.
- Keep the project secure, maintainable, and scalable as implementation decisions are made.

## Initial scope

This repository initialization covers the documentation foundation:

- A project README with an overview, planned features, development status, and documentation links.
- Product, scope, and technical-decision documents for future contributors.

The product direction includes the capabilities listed above, but this documentation does not implement or finalize their detailed behavior.

## Out of scope for this initial task

- Application source code or a working user interface.
- Selecting a frontend or backend framework.
- Selecting a database, API design, hosting provider, or other infrastructure.
- Defining detailed account, authentication, payment, or subscription behavior.
- Defining final free-versus-Premium entitlements or pricing.
- Promising specific offline, installation, or synchronization behavior for PWA support.
- Defining a development, build, or deployment process.

These items require future product and technical decisions and remain **TBD**.

## Open product questions

- What task attributes and task-management actions are needed?
- Can a user redraw, skip, or defer a selected task, and under what rules?
- How should task state persist for guests and signed-in users?
- What should happen when a guest chooses to create an account?
- Which capabilities belong in the free and Premium offerings?
- What does PWA support need to include?
- What accessibility and localization requirements should guide the experience?

## Future contributor guidance

Keep changes aligned with the product principles in the [product overview](product-overview.md). Before implementation, resolve relevant open questions and record consequential technical choices in the [technical decisions](technical-decisions.md). Do not treat undecided items as requirements or existing implementation.
