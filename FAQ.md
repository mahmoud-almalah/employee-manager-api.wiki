# FAQ

**Why not plain Laravel (`app/Models`, controllers with queries)?**
The project is an experiment in applying Clean Architecture and DDD to a Laravel app. Controllers only talk to a command bus and a query bus, and dependencies point inward. See [ADR 0001](https://github.com/mahmoud-almalah/employee-manager-api/blob/develop/docs/adr/0001-layered-architecture.md).

**Why are Eloquent models inside the Domain layer?**
A framework-free domain would need a second mapping layer between entities and tables. For this system that cost is not worth it, so entities extend Eloquent. The trade-off is written down in ADR 0001.

**Why not use Laravel's own bus?**
`Illuminate\Bus\Dispatcher` is built around queued jobs. The project's buses are synchronous and map one message to one handler. See [ADR 0002](https://github.com/mahmoud-almalah/employee-manager-api/blob/develop/docs/adr/0002-command-query-bus.md).

**Why is the email stored as plain text but the name as JSON?**
The email has a unique index and is searched, so it must be a plain value. The name is read back in parts, so JSON suits it. See [ADR 0003](https://github.com/mahmoud-almalah/employee-manager-api/blob/develop/docs/adr/0003-value-objects-as-casts.md).

**How do I add a module?**
Follow "Adding a module" in the [architecture guide](https://github.com/mahmoud-almalah/employee-manager-api/blob/develop/docs/architecture.md). The User module is the reference.

**Why did a request return 400 instead of ignoring my filter?**
Only an allowlist of filters, sorts and includes is accepted, so a client cannot sort or filter on columns such as `password`. Anything else is a 400.

**Can I delete my own account?**
No. The API answers 409.

**Was this built with AI?**
Partly. The architecture and domain are the project owner's; the implementation was done with Claude Code as a pair programmer. The README's "How this was built" section and the notes in each ADR say where Claude contributed ideas.
