# Roles and Permissions

Authorization uses [spatie/laravel-permission](https://spatie.be/docs/laravel-permission). Permissions are named `<resource>.<action>` and live on the `api` guard. The whole matrix is defined in one place, `database/seeders/RolesAndPermissionsSeeder.php`; running the seeder again re-syncs every role, so a permission removed from the matrix is removed from the role.

Routes are protected with `permission:<name>,api`. Only the user permissions are enforced so far; the rest are seeded now and enforced as each module ships.

## Roles

| Role | Intent |
| --- | --- |
| `admin` | Everything, including deleting accounts |
| `hr` | People, payroll and employment records |
| `manager` | Their team's shifts, expenses and meetings; can request a termination |
| `employee` | Check in, see their meetings, notifications and the directory |

## Matrix

`view`, `create`, `update` and `delete` are the four standard actions per resource.

| Resource | admin | hr | manager | employee |
| --- | --- | --- | --- | --- |
| users | all four | view, create, update | view | view |
| positions | all four | all four | view | |
| countries, cities, supervisors | all four | view | | |
| work-areas | all four | view | view | |
| work-shifts | all four | view | all four | |
| holidays | all four | all four | view | view |
| attendance | all four | view, create, update | view | view |
| salary-increments, payments, insurances | all four | all four | | |
| expenses | all four | view | all four | |
| meetings | all four | view, create | all four | view |
| notifications | all four | view, create, update | view, update | view, update |
| terminations | all four | view, create, update | view, create | |

Extra permissions:

| Permission | admin | hr | manager | employee |
| --- | --- | --- | --- | --- |
| `attendance.check` (check in and out) | yes | yes | yes | yes |
| `meetings.respond` | yes | yes | yes | yes |
| `salaries.view` | yes | yes | | |
| `payroll.generate` | yes | yes | | |
| `terminations.approve` | yes | yes | | |

## Known gap
Employees hold `users.view`, so they can list every colleague. Salary and password are never in the user resource, but the final system should limit personal data to the person themselves. That is part of the Sprint 3 authorization-policies task.
