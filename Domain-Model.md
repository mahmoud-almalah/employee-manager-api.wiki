# Domain Model

The tables come from the original migrations. **Implemented** means the entity has an API today; the rest arrive in the sprint shown on the [Roadmap](Roadmap).

```mermaid
erDiagram
    COUNTRY ||--o{ CITY : has
    COUNTRY ||--o{ USER : "lives in"
    CITY ||--o{ USER : "lives in"
    POSITION ||--o{ USER : holds
    WORK_AREA ||--o{ WORK_SHIFT : defines
    WORK_AREA ||--o{ USER : "works at"
    WORK_SHIFT ||--o{ USER : "works"
    USER ||--o{ WORK_AREA : manages
    USER ||--o{ ATTENDANCE_RECORD : logs
    USER ||--o{ PAYMENT : receives
    USER ||--o{ SALARY_INCREMENT : gets
    USER ||--o{ EMPLOYEE_INSURANCE : "is covered by"
    USER ||--o{ EMPLOYEE_TERMINATION : "may have"
    WORK_AREA ||--o{ WORK_AREA_EXPENSE : incurs
    MEETING ||--o{ MEETING_ATTENDEE : invites
```

## Entities

| Entity | Purpose | Sprint |
| --- | --- | --- |
| User | An employee account: identity, contact, employment dates, salary, status | 1 (implemented) |
| Country, City | Reference data for where people live and where work areas are | 2 (implemented) |
| Position | A job title | 2 (implemented) |
| Work area | A branch with a manager, status (`open`, `closed`, `under_maintenance`) and opening hours | 2 (implemented) |
| Work shift | Morning, afternoon or night hours of a work area; may run past midnight, may not overlap another shift of the same area | 2 (implemented) |
| Supervisor | An external reviewer with their own table and password (status `active` or `inactive`) | 2 (implemented) |
| Official holiday | A holiday, optionally recurring | 3 |
| Attendance record | One employee, one day: status, check in and out, hours, overtime | 3 |
| Salary increment | A raise with previous and new salary and the HR user who made it | 3 |
| Payment | A salary, bonus or deduction paid to an employee | 3 |
| Work area expense | A cost incurred by a work area | 3 |
| Meeting, attendee, request | Scheduling, invitations and RSVPs, and requests to meet | 4 |
| Notification, scheduled notification | One-off and recurring messages | 4 |
| Employee insurance | A policy with validity dates and status | 4 |
| Employee termination | A request, approval or rejection that ends employment | 4 |

## User value objects

| Field | Value object | Stored as |
| --- | --- | --- |
| `name` | `NameObject` | JSON `{"first","middle","last"}` |
| `email` | `EmailObject` | lowercase address |
| `phone_number` | `PhoneObject` | `+20 1012345678` |

Status is the `UserStatus` enum (`active`, `inactive`, `terminated`). Salary currency is `CurrencyEnum` (`USD`, `EUR`, `JPY`, `EGP`). Users are soft deleted. See [ADR 0003](https://github.com/mahmoud-almalah/employee-manager-api/blob/develop/docs/adr/0003-value-objects-as-casts.md).
