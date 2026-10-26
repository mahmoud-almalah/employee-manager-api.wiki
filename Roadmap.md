# Roadmap

Work is tracked on the [project board](https://github.com/users/mahmoud-almalah/projects/5) with one milestone per sprint. Each sprint ends with a release (`develop`, then `staging`, then `master`), a tag, and a review and retrospective in [docs/agile](https://github.com/mahmoud-almalah/employee-manager-api/tree/develop/docs/agile).

| Sprint | Theme | Scope | State |
| --- | --- | --- | --- |
| 1 | Foundation | Repo governance and CI, architecture fixes, error handling, Passport authentication, roles and permissions, the User module | Delivered as [v0.1.0](https://github.com/mahmoud-almalah/employee-manager-api/releases/tag/v0.1.0) |
| 2 | Organization | Countries, cities, positions, work areas, shifts, supervisors, wiring them into the user | Delivered as [v0.2.0](https://github.com/mahmoud-almalah/employee-manager-api/releases/tag/v0.2.0) (see the [Sprint 2 review](https://github.com/mahmoud-almalah/employee-manager-api/blob/master/docs/agile/sprint-2.md)) |
| 3 | Attendance and payroll | Holidays, attendance calculator, check in and out, leave, monthly report, salary increments, payments, payroll generation, expenses, authorization policies | Planned |
| 4 | Engagement and lifecycle | Meetings with clash detection, attendees and requests, notifications and the scheduler, insurance, the termination workflow, API docs, release 1.0 | Planned |
| 5 | Production readiness | Deployment and CI/CD, MySQL in CI, monitoring and backups, password reset and invitations, 2FA, audit log, encryption at rest, architecture tests, API versioning | Planned |
| Later | Product backlog | Client apps, multi-tenancy and billing, leave management, payroll localization, integrations, go-to-market | Candidates |

## How a task moves
Backlog, Todo, In Progress, In Review, Done. A task is picked from the current sprint, gets a `feature/<issue>-<slug>` branch, and ends as a squash-merged pull request once CI is green. See [CONTRIBUTING](https://github.com/mahmoud-almalah/employee-manager-api/blob/develop/CONTRIBUTING.md) for the Definition of Ready and Done.

## Ideas
Have a suggestion for a later sprint? Open an Idea in [Discussions](https://github.com/mahmoud-almalah/employee-manager-api/discussions/categories/ideas).

## Beyond Sprint 4: what a product still needs

Sprint 4 completes the API. Turning it into a product needs three more layers of work, all on the board.

**Sprint 5, production readiness** (milestone "Sprint 5 - Production readiness"): the things needed before real users.
- Deployment: containers, CI/CD to staging, MySQL in CI, queue worker and scheduler, error tracking and health checks, backups
- Account security: password reset and email verification, invitations instead of HR-chosen passwords, lockout, session management, two-factor authentication
- Audit and data protection: audit log, encrypted salary data, removing unused dependencies, personal data export and erasure
- Engineering quality: architecture tests, coverage threshold, PHPStan level 8, load tests, release automation, `/v1` versioning

**Product backlog** (milestone "Product backlog"): candidate work, to be split before it enters a sprint.
- Client applications for HR and for employees
- Multi-tenancy and billing
- Leave management, payroll localization with taxes and payslips, reports and exports, shift scheduling, webhooks
- Single sign-on and calendar integration
- Go-to-market: target customer, branding, user documentation, terms and privacy policy

Which of these matter depends on the customer. Defining the target customer is the first item in the product backlog, because payroll rules, compliance and pricing all follow from it.