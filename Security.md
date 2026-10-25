# Security

The full policy is in [SECURITY.md](https://github.com/mahmoud-almalah/employee-manager-api/blob/develop/SECURITY.md). This page summarizes it.

## Reporting a vulnerability
Do not open a public issue or discussion. Use the repository's **Security** tab and choose **Report a vulnerability**; reports stay private between you and the maintainer.

## What protects the project

| Area | What is in place |
| --- | --- |
| Dependencies | Dependabot opens weekly update PRs for composer and GitHub Actions. CI runs `composer audit --locked` on every push and PR and once a week, so a newly published advisory shows up even when nobody pushes. |
| Secrets | GitHub secret scanning and push protection are on. `.env`, Passport keys and `auth.json` are git-ignored. |
| Branches | `master`, `staging` and `develop` accept changes only through pull requests with the `Lint, static analysis, tests` check green. Force pushes and deletion are blocked. |
| Tags | `v*` release tags cannot be moved or deleted. |
| CI | Workflows run with read-only repository permissions and cannot approve pull requests. |
| Authentication | Passport personal access tokens. The login route is limited to 10 attempts a minute. Logging out, deleting a user, or deactivating one revokes their tokens. |
| Authorization | Every protected route checks a role-based permission. See [Roles and Permissions](Roles-and-Permissions). |
| Errors | In production the API never returns exception messages; the body is a fixed shape. |

## Dependency history
The first audit of this project (October 2026) found 59 advisories in 16 packages, including a critical authentication bypass in Laravel's own `TokenGuard`. Every Laravel 11.x release was affected by at least one advisory, so the project moved to Laravel 12 and Passport 13. The app authenticates through Passport's guard, so the critical advisory was probably not reachable, but the upgrade cleared all of them. `composer audit` now reports none.

## Known limits
- Employees can list every colleague (`users.view`). Personal data is not in the user resource, but the final system should restrict it; this is a Sprint 3 task.
- The `.rnd` file (an OpenSSL random seed) was committed in the very first commit and removed later. It holds no credentials.
- Third-party GitHub Actions are referenced by version tag, not by commit hash; Dependabot keeps them current.
