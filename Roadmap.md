# Roadmap

Work is tracked on the [project board](https://github.com/users/mahmoud-almalah/projects/5) with one milestone per sprint. Each sprint ends with a release (`develop`, then `staging`, then `master`), a tag, and a review and retrospective in [docs/agile](https://github.com/mahmoud-almalah/employee-manager-api/tree/develop/docs/agile).

| Sprint | Theme | Scope | State |
| --- | --- | --- | --- |
| 1 | Foundation | Repo governance and CI, architecture fixes, error handling, Passport authentication, roles and permissions, the User module | Delivered as [v0.1.0](https://github.com/mahmoud-almalah/employee-manager-api/releases/tag/v0.1.0) |
| 2 | Organization | Countries, cities, positions, work areas, shifts, supervisors, wiring them into the user | Delivered as [v0.2.0](https://github.com/mahmoud-almalah/employee-manager-api/releases/tag/v0.2.0) (see the [Sprint 2 review](https://github.com/mahmoud-almalah/employee-manager-api/blob/master/docs/agile/sprint-2.md)) |
| 3 | Attendance and payroll | Holidays, attendance calculator, check in and out, leave, monthly report, salary increments, payments, payroll generation, expenses, authorization policies | Planned |
| 4 | Engagement and lifecycle | Meetings with clash detection, attendees and requests, notifications and the scheduler, insurance, the termination workflow, API docs, release 1.0 | Planned |

## How a task moves
Backlog, Todo, In Progress, In Review, Done. A task is picked from the current sprint, gets a `feature/<issue>-<slug>` branch, and ends as a squash-merged pull request once CI is green. See [CONTRIBUTING](https://github.com/mahmoud-almalah/employee-manager-api/blob/develop/CONTRIBUTING.md) for the Definition of Ready and Done.

## Ideas
Have a suggestion for a later sprint? Open an Idea in [Discussions](https://github.com/mahmoud-almalah/employee-manager-api/discussions/categories/ideas).
