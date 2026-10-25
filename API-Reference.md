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
| 409 | A business rule blocks the action (for example deleting your own account) |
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
    "roles": ["employee"]
  }
}
```
`roles` is present only with `include=roles`. Salary and password are never returned.

### `GET /users` (`users.view`)
| Parameter | Values |
| --- | --- |
| `filter[status]` | `active`, `inactive`, `terminated` |
| `filter[position_id]`, `filter[work_area_id]` | integer |
| `filter[is_remote]`, `filter[is_freelance]` | `true` or `false` |
| `filter[search]` | matches username, email or any part of the name |
| `sort` | `name`, `username`, `salary`, `start_working_date`, `created_at`; prefix with `-` for descending; default `-created_at` |
| `include` | `roles` |
| `page`, `per_page` | `per_page` is 1 to 100, default 15 |

The response is a paginated collection with `data`, `links` and `meta`.

### `GET /users/{id}` (`users.view`)
Optional `include=roles`.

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

Username, email and phone must be unique. The organization ids must exist; until Sprint 2 ships the organization endpoints, those rows are created directly in the database.

### `PUT /users/{id}` (`users.update`)
Same body as create. The account may keep its own username, email and phone. `password` and `role` are optional: the password is only changed, and `password_changed_at` only stamped, when one is sent.

### `DELETE /users/{id}` (`users.delete`)
Soft deletes the user and revokes their tokens. Returns `204`. Deleting your own account returns `409`.
