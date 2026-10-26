# API Reference

Base path: `/api`. Requests and responses are JSON; send `Accept: application/json`. Protected routes need `Authorization: Bearer <token>`.

## Errors
Every error has the same shape:
```json
{ "message": "The given data was invalid.", "errors": { "email": ["The email has already been taken."] } }
```
`errors` appears only for validation failures.

| Status | Meaning |
| --- | --- |
| 400 | A filter, sort or include that is not allowed |
| 401 | No or invalid token, or wrong credentials |
| 403 | Missing permission, or the account is inactive or terminated |
| 404 | Resource not found (also for soft-deleted users) |
| 409 | A business rule blocks the action (deleting your own account, deleting a row that is still in use, a shift that overlaps another) |
| 422 | Validation failed |
| 500 | Unexpected error; the cause is hidden unless `APP_DEBUG` is on |

## Authentication

### `POST /auth/login`
Throttled to 10 attempts per minute.
```json
{ "login": "admin", "password": "password" }
```
`login` is a username or an email address (case-insensitive).
```json
{ "token": "eyJ0eXAi...", "token_type": "Bearer", "user": { "id": "...", "username": "admin" } }
```

### `POST /auth/logout`
Revokes the current token. Returns `204`.

### `GET /auth/me`
Returns the signed-in user as `{ "data": { ... } }`.

## Users

### The user resource
```json
{
  "data": {
    "id": "0f6c...",
    "name": { "first": "Sara", "middle": null, "last": "Hassan", "full": "Sara Hassan" },
    "username": "sara.hassan",
    "email": "sara@example.com",
    "phone": { "country_code": "+20", "number": "1098765432" },
    "status": "active",
    "is_remote": false,
    "is_freelance": false,
    "start_working_date": "2025-01-01",
    "end_working_date": null,
    "country_id": 1, "city_id": 1, "position_id": 1, "work_area_id": 1, "work_shift_id": 1,
    "roles": ["employee"]
  }
}
```
`roles`, `country`, `city`, `position`, `work_area` and `work_shift` are present only when requested with `include` (see below). Salary and password are never returned.

### `GET /users` (`users.view`)
| Parameter | Values |
| --- | --- |
| `filter[status]` | `active`, `inactive`, `terminated` |
| `filter[position_id]`, `filter[work_area_id]` | integer |
| `filter[is_remote]`, `filter[is_freelance]` | `true` or `false` |
| `filter[search]` | matches username, email or any part of the name |
| `sort` | `name`, `username`, `salary`, `start_working_date`, `created_at`; prefix with `-` for descending; default `-created_at` |
| `include` | comma list of `roles`, `country`, `city`, `position`, `workArea`, `workShift` |
| `page`, `per_page` | `per_page` is 1 to 100, default 15 |

The response is a paginated collection with `data`, `links` and `meta`.

### `GET /users/{id}` (`users.view`)
Optional `include` with the same relations.

### `POST /users` (`users.create`)
```json
{
  "name": { "first": "Sara", "last": "Hassan" },
  "username": "sara.hassan",
  "email": "sara@example.com",
  "phone": { "country_code": "+20", "number": "1098765432" },
  "country_id": 1, "city_id": 1, "position_id": 1, "work_area_id": 1, "work_shift_id": 1,
  "birth_date": "1996-05-10",
  "start_working_date": "2025-01-01",
  "salary": 2500,
  "role": "employee",
  "password": "a-strong-password"
}
```
Optional: `address`, `end_working_date`, `termination_reason`, `salary_currency` (`USD`, `EUR`, `JPY`, `EGP`), `is_freelance`, `is_remote`, `status`, `additional_info`. Returns `201`.

Username, email and phone must be unique. The organization ids must exist, the city must belong to the country, and the shift must belong to the work area.

### `PUT /users/{id}` (`users.update`)
Same body as create. The account may keep its own username, email and phone. `password` and `role` are optional: the password is only changed, and `password_changed_at` only stamped, when one is sent.

### `DELETE /users/{id}` (`users.delete`)
Soft deletes the user and revokes their tokens. Returns `204`. Deleting your own account returns `409`.

## Organization (Sprint 2)

Every resource below answers `{ "data": {...} }` for one row and `{ "data": [...], "links": {...}, "meta": {...} }` for a list (`page`, `per_page`, `sort` and the filters shown). `POST` returns `201`, `DELETE` returns `204`. Deleting a row that other rows still use returns `409`. Admins have every permission; HR, managers and employees follow [Roles and Permissions](Roles-and-Permissions).

### Countries (`countries.*`)
`GET /countries`, `POST /countries`, `GET|PUT|DELETE /countries/{id}`
```json
{ "name": "Egypt", "phone_code": "+20", "currency": "EGP" }
```
`phone_code` is `+` and 1 to 4 digits, `currency` is optional (`USD`, `EUR`, `JPY`, `EGP`), the name is unique. Filters: `filter[name]`, `filter[currency]`. Sorts: `name`, `phone_code`, `created_at`.

### Cities (`cities.*`)
`GET /cities`, `POST /cities`, `GET|PUT|DELETE /cities/{id}`
```json
{ "country_id": 1, "name": "Cairo", "code": "CAI", "coordinates": { "lat": 30.0444, "lng": 31.2357 }, "timezone": "Africa/Cairo" }
```
`coordinates` is optional but must be a complete pair (`lat` -90 to 90, `lng` -180 to 180); `timezone` must be a valid identifier. A city name is unique inside its country. Filters: `filter[country_id]`, `filter[name]`. `include=country`.

### Positions (`positions.*`)
`GET /positions`, `POST /positions`, `GET|PUT|DELETE /positions/{id}`
```json
{ "name": "Backend developer", "description": "Builds the API" }
```
The name is unique. Filter: `filter[name]`.

### Work areas (`work-areas.*`)
`GET /work-areas`, `POST /work-areas`, `GET|PUT|DELETE /work-areas/{id}`
```json
{
  "name": "Head office", "address": "1 Main St", "country_id": 1, "city_id": 1,
  "manager_id": "0f6c...", "phone": "+20 1012345678", "email": "office@example.com",
  "status": "open", "opening_hours": "09:00-17:00", "description": "Main branch"
}
```
`status` is `open` (default), `closed` or `under_maintenance`. The manager must be an active user and the city must belong to the country. Filters: `filter[city_id]`, `filter[country_id]`, `filter[status]`, `filter[name]`. `include=city,country,manager,shifts`. A work area that employees are assigned to cannot be deleted.

### Work shifts (`work-shifts.*`)
`GET|POST /work-areas/{id}/shifts`, `GET|PUT|DELETE /work-areas/{id}/shifts/{shift}`
```json
{ "name": "night", "start_time": "22:00", "end_time": "06:00", "description": "Night watch" }
```
`name` is `morning`, `afternoon` or `night`; times are `HH:MM`. An end time earlier than the start time means the shift runs past midnight (`is_overnight` is `true`); equal times are rejected. A shift that overlaps another shift of the same work area returns `409`, and a shift that employees are assigned to cannot be deleted. Filter: `filter[name]`.

### Supervisors (`supervisors.*`)
`GET /supervisors`, `POST /supervisors`, `GET|PUT|DELETE /supervisors/{id}` (uuid ids)
```json
{
  "name": "Omar Khaled", "email": "omar@example.com",
  "phone": { "country_code": "+20", "number": "1055555555" },
  "status": "active", "password": "a-strong-password", "profile_picture": "https://example.com/omar.png"
}
```
Email and phone are unique. The password is hashed, required on create, optional on update, and never returned. Filters: `filter[name]`, `filter[email]`, `filter[status]` (`active`, `inactive`).
