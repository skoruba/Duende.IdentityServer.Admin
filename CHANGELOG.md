# Changelog

## [3.3.2] - 2026-12-16

### Upgrading

- New EF migration `ConfigurationRuleFixDescriptions` (SQL Server, PostgreSQL) updates the fix descriptions of the built-in configuration rules. It changes a row only while it holds the old default text, under any Id, so a fix description edited in the Admin UI stays as it is
- A project created from the template keeps the migrations in its own `Admin.EntityFramework.SqlServer` and `Admin.EntityFramework.PostgreSQL` projects: copy `ConfigurationRuleFixDescriptions`, its `Designer` file and the model snapshot from a project created from the 3.3.2 template and adjust the namespace. The seeded rules are part of the model, so without the migration EF Core reports pending model changes and `DatabaseMigrationsConfiguration:ApplyDatabaseMigrations` stops the start of the Admin API
- Update the .NET runtime of the hosts to 10.0.16 as well: what belongs to the ASP.NET Core shared framework is fixed by the runtime, not by the NuGet packages. The Docker images are built from `mcr.microsoft.com/dotnet/aspnet:10.0` and pick it up when they are built again

### Security

- ASP.NET Core and EF Core 10.0.16, the packages of the .NET security release of 2026-12-10. It fixes two denial of service advisories for ASP.NET Core Identity: costly Unicode normalization that needs no sign-in ([GHSA-fq9x-gv3c-8fxr](https://github.com/advisories/GHSA-fq9x-gv3c-8fxr), high) and the processing of passkey attestations and assertions ([GHSA-47j5-f64q-w7xc](https://github.com/advisories/GHSA-47j5-f64q-w7xc), moderate)
- `Microsoft.Bcl.Cryptography` resolves to 10.0.16 instead of the vulnerable 10.0.2: a denial of service when crafted JSON or CBOR input is validated ([GHSA-jhxf-6qff-p2jg](https://github.com/advisories/GHSA-jhxf-6qff-p2jg), high). Duende IdentityServer 8.0.11 asks for 10.0.2 through `Microsoft.IdentityModel.Tokens`, so `Admin.EntityFramework` and `Admin.EntityFramework.Admin.Storage` name 10.0.16 explicitly
- Admin UI: `react-router-dom` 7.18.8 instead of 7.18.2, which has six advisories for React Router, among them a ReDoS in the route matching ([GHSA-x8j4-g9rr-8j87](https://github.com/advisories/GHSA-x8j4-g9rr-8j87)) and an open redirect in `redirect()` ([GHSA-7m2v-44vx-v55w](https://github.com/advisories/GHSA-7m2v-44vx-v55w))
- Build tooling of the Admin UI and of the STS, none of which is in what the browser gets: `vite` 6.4.6 (remote code execution on a development server that is exposed to the network), `cross-spawn`, `minimatch`, `semver` and `glob`

### Changed

- The grant types of a client (`Advanced` / `Grant Types`) offer `implicit` and `password` again, with a `Deprecated` mark in the available and in the selected list; the available list has the deprecated ones last. A client that has one of them shows it under its name and it can be removed and added back. `Select All` leaves the deprecated ones out, so they are only added one by one

### Fixed

- The fix descriptions of 15 built-in configuration rules lead to the tabs the Admin UI has: `Advanced` / `Authorization` / `PKCE` for missing PKCE, the `Secrets` tab for expiring secrets, `Advanced` / `Tokens` / `Access Token`, `Refresh Token` and `Identity Token` for the lifetimes and the FAPI signing algorithms, the `Scopes` tab of a client and of an API resource, and the `Basics` tab of API scopes, API resources and identity resources. The refresh token rule names the field it checks, `Absolute Refresh Token Lifetime`

## [3.3.1] - 2026-11-21

### Upgrading

- Duende IdentityServer 8.0.11 changes the behavior of the STS in three places. With `ServerSideSessionsConfiguration:Enabled` (`true` in the shipped `appsettings.json`), a user who signs in on a browser that still carries the session of another user is signed out and has to sign in a second time. The introspection endpoint returns 401 to public clients and to clients with the implicit grant only; an application that relied on it needs a confidential client. The end session endpoint ignores an `id_token_hint` that is not an ID token or has no `sub` claim and shows the sign-out prompt
- An STS extended with `AddMutualTlsSecretValidators()`, an own `IServerSideTicketStore`, an own DPoP proof or client assertion validation, or SAML has more to check in the [IdentityServer 8.0.11 release notes](https://github.com/DuendeSoftware/products/releases/tag/is-8.0.11). The STS of this repository and of the template uses none of them
- Update the .NET runtime of the hosts to 10.0.15 as well: what belongs to the ASP.NET Core shared framework is fixed by the runtime, not by the NuGet packages. The Docker images are built from `mcr.microsoft.com/dotnet/aspnet:10.0` and pick it up when they are built again

### Security

- Duende IdentityServer 8.0.11 instead of 8.0.10, which has the advisories Duende published on 2026-11-16: a DPoP proof key confusion that allows leaked DPoP refresh and access tokens to be used ([GHSA-qqfr-626g-64rp](https://github.com/DuendeSoftware/products/security/advisories/GHSA-qqfr-626g-64rp), critical), session fixation with server-side sessions ([GHSA-4xw7-58r7-8h6h](https://github.com/DuendeSoftware/products/security/advisories/GHSA-4xw7-58r7-8h6h)), insufficient validation of `id_token_hint` ([GHSA-478v-p4g7-f7g4](https://github.com/DuendeSoftware/products/security/advisories/GHSA-478v-p4g7-f7g4)), a bypass of the mTLS client authentication with a self-signed certificate ([GHSA-mv65-jhg4-3qh6](https://github.com/DuendeSoftware/products/security/advisories/GHSA-mv65-jhg4-3qh6)) and four advisories for SAML ([GHSA-wcc6-7mjx-g6j5](https://github.com/DuendeSoftware/products/security/advisories/GHSA-wcc6-7mjx-g6j5), [GHSA-hmrv-xfgm-wgh2](https://github.com/DuendeSoftware/products/security/advisories/GHSA-hmrv-xfgm-wgh2), [GHSA-6xhh-5qhq-m9vf](https://github.com/DuendeSoftware/products/security/advisories/GHSA-6xhh-5qhq-m9vf), [GHSA-hhqg-4hp5-4v5h](https://github.com/DuendeSoftware/products/security/advisories/GHSA-hhqg-4hp5-4v5h))
- ASP.NET Core and EF Core 10.0.15, the packages of the .NET security release of 2026-11-10

### Added

- The health status on the dashboard opens a list of what the health checks watch: IdentityServer and the databases, each with a short description and its status, the failing ones first. A database that fails names the check that does not pass - the connection or the table query - with the name it has in `/health`. A check added by the host is listed under its own name

### Changed

- The projects referencing `Microsoft.Data.SqlClient` no longer name `System.Security.Cryptography.Pkcs` explicitly: `Microsoft.EntityFrameworkCore.SqlServer` 10.0.15 asks for 10.0.13 itself, so the package resolves to 10.0.13 or newer, none of which has a known vulnerability
- NuGet packages updated within their major versions: `Npgsql.EntityFrameworkCore.PostgreSQL` 10.0.4, `Serilog.Sinks.MSSqlServer` 10.0.1, NSwag 14.8.0 (the generated TypeScript client differs in its header only) and the test tooling

### Fixed

- The Admin UI image of a project created from the template with `--dockersupport true` can be built: since 3.0.0 its `Dockerfile` copied projects the template ships as NuGet packages, so `docker-compose build` failed on it. The build no longer needs Node.js either

## [3.3.0] - 2026-11-15

### Upgrading

- New EF migration `ConfigurationRuleKeys` (SQL Server, PostgreSQL) changes `ConfigurationRules.RuleType` from a number to the key of the rule (`MissingPkce`, ...). A number the migration does not know - a custom rule stored under a value such as `1000` - becomes the text `"1000"`. No rule can be registered under it, because a custom key needs a namespace, so the list marks the row *Not registered* and validation skips it. Register the rule under a namespaced key and rename the row, which keeps its configuration, severity and texts: `UPDATE [ConfigurationRules] SET [RuleType] = 'Skoruba.MyRule' WHERE [RuleType] = '1000'` (SQL Server) or `UPDATE "ConfigurationRules" SET "RuleType" = 'Skoruba.MyRule' WHERE "RuleType" = '1000'` (PostgreSQL). The key is unique: if `SeedConfiguration:ApplyConfigurationRulesSeed` has already added a row for the new key, delete that row first. Alternatively delete the old row and create the rule again in the Admin UI
- Apply `ConfigurationRuleKeys` before the Admin API of this version starts. The Admin API does it itself with `DatabaseMigrationsConfiguration:ApplyDatabaseMigrations`; where the migrations are applied outside the application, a start against the old column ends with an `InvalidCastException` (`Unable to cast object of type 'System.Int32' to type 'System.String'` on SQL Server, `Reading as 'System.String' is not supported for fields having DataTypeName 'integer'` on PostgreSQL)
- A project created from the template keeps the migrations in its own `Admin.EntityFramework.SqlServer` and `Admin.EntityFramework.PostgreSQL` projects: copy `ConfigurationRuleKeys`, its `Designer` file and the model snapshot from a project created from the 3.3.0 template and adjust the namespace. A migration generated with `dotnet ef migrations add` changes the column and the seeded rows only, so a rule that was deleted and created again in the Admin UI keeps its number as the key and ends up *Not registered*
- The Admin UI needs the Admin API TypeScript client regenerated for this version: `ConfigurationRuleDto.ruleType` is a string and the `ConfigurationRuleType` enum is gone
- Error Logs: the settings are new and optional, a missing one keeps the behavior of the previous version. The STS writes into the `Log` table only once `ConnectionStrings:AdminLogDbConnection` is added to its configuration; the Admin API deletes nothing until `DatabaseLogConfiguration:RetentionDays` is set; the Admin UI shows the (then empty) page unless `AdminConfiguration:BasicConfiguration:ErrorLogsEnabled` is `false`. The `appsettings.json` shipped with the STS - the one in the Docker image - has `AdminLogDbConnection` with the LocalDB value of the other connection strings: a deployment that keeps the shipped file and sets the connection strings through the environment passes `ConnectionStrings__AdminLogDbConnection` to the STS as well, or switches the writing off with `DatabaseLogConfiguration__Enabled=false`. Until then the page stays empty and the STS reports every failed write on its standard error output. If your STS or Admin API `serilog.json` still has the `MSSqlServer` sink from the previous versions, remove it before you add `AdminLogDbConnection` to the STS - the STS writes into the table itself now, and both would write every event twice

### Security

- `System.Security.Cryptography.Xml` and `System.Security.Cryptography.Pkcs` resolve to 10.0.14 instead of the vulnerable 10.0.12 and 9.0.x (CVE-2026-84008, CVE-2026-70162 and three advisories for `Cryptography.Xml`). `Microsoft.Data.SqlClient` asks only for `Pkcs` 9.x, so the projects referencing it name `Pkcs` 10.0.14 explicitly
- NuGet packages updated within their major versions: ASP.NET Core and EF Core 10.0.14, Duende IdentityServer 8.0.10, Duende.AccessTokenManagement 4.3.0, Microsoft.Identity.Web 4.18.0, Azure SDK and the test tooling

### Added

- Custom configuration rules ([#340](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/340)): derive from `ConfigurationRuleBase<TConfiguration>`, register with `services.AddConfigurationRule<TRule>()` or `AddConfigurationRulesFromAssemblyContaining<T>()`, and the rule is offered under *Configuration Rules*, where it is created like a built-in one. No migration involved. A rule may take constructor dependencies, scoped ones included; a rule that cannot be registered - a key without a namespace, a duplicate key - stops the host from starting
- The README shows a custom rule and its registration in `Startup` of the Admin API host; the host itself registers only the built-in rules
- `SeedConfiguration:ApplyConfigurationRulesSeed` (default `true`) creates a disabled row for every registered rule that has none on startup, so a rule added in code is in the list right after the deployment; existing rows are never changed. A built-in rule deleted in an earlier version comes back as a disabled row. Instances starting at the same time do not fail on the rows another instance saved first
- *Configuration Rules* has a search and filters: the search goes through the name, the description, the key and the parameter values of a rule, the buttons filter by resource type and by enabled or disabled rules. They are kept in the URL
- A stored rule no registered rule describes is marked *Not registered* in the list, which shows it muted, named after its key and without a description; validation skips it. It can be disabled or deleted; it can be enabled and its settings edited once the rule is registered again. While such a rule is enabled, a note next to the filters says how many enabled rules are not registered, and the row carries the same warning icon. The list offers the delete button only for such a rule; a registered rule is disabled instead (the API still deletes any rule)
- *Used By* for API scopes and identity resources: a button in the list shows how many clients allow the scope and opens a dialog, the detail has a tab of the same name. Both list the clients that allow the scope and, for an API scope, the API resources that include it. Served by `GET /api/ApiScopes/{id}/Clients`, `GET /api/ApiScopes/{id}/ApiResources`, `GET /api/IdentityResources/{id}/Clients` and `GET /api/Clients/GetClientCountsByScopes?scopes=...` (one grouped query for the whole page of the list)
- Error Logs ([#317](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/317)): **Monitoring → Error Logs** lists the warnings and errors of the STS with a search that ignores case on both providers, filters by level and by a time range to the minute (kept in the URL), shows the exception and the properties of each event, and deletes the events older than a picked day, which starts at midnight in the time zone of the browser like the times in the list. `GET /api/Logs/ErrorLog` (`searchText`, `levels`, `from` inclusive, `to` exclusive) and `DELETE /api/Logs/ErrorLog`
- The STS writes its log events into the `Log` table of `AdminLogDbConnection` on SQL Server and PostgreSQL (new `Serilog.Sinks.Postgresql.Alternative`). `DatabaseLogConfiguration:Enabled` (default `true`) and `DatabaseLogConfiguration:MinimumLevel` (default `Warning`) of the STS control it. A write that fails - an unreachable database, a missing table - does not stop the STS and is reported on its standard error output
- `DatabaseLogConfiguration:RetentionDays` of the Admin API deletes the older log events on startup and once a day (default `0`, off)
- `AdminConfiguration:BasicConfiguration:ErrorLogsEnabled` of the Admin UI (default `true`) hides the page, its menu entry and the command palette item
- Health endpoints `/health/live` and `/health/ready` on the STS and the Admin API ([#345](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/345), [discussion #344](https://github.com/skoruba/Duende.IdentityServer.Admin/discussions/344)). `/health/live` runs no checks and is meant for the liveness probe, so a database outage no longer restarts every instance; `/health/ready` runs the checks tagged `ready` (`HealthCheckEndpoints.ReadyTag`) for the readiness probe. `/health` is unchanged. The STS has a new `SigningKeys` check that loads its signing keys, so a new instance is ready only once it can issue tokens

### Changed

- Rule metadata lives in the rule classes; `ConfigurationRuleMetadataProvider` and `ConfigurationRuleValidatorFactory` read from the new `IConfigurationRuleRegistry`
- Configuration rules and the *Rule Type* list are ordered by resource type and name
- The email of a user is optional in the Admin API and the Admin UI: `UserDto.Email` drops `[Required]` (keeps `[EmailAddress]`), and `IdentityOptions:User:RequireUniqueEmail` decides whether a user without an email can be saved. With the default `true` the API still returns 400 for it. The new `GET /api/Users/Options` returns the setting, and the user form marks and validates the email by it; against an Admin API without the endpoint the email stays required. The TypeScript client types `IdentityUserDto.email` as `string | undefined`
- Admin UI dependencies updated for `npm audit`: `zod` 4, `@hookform/resolvers` 7, `react-hook-form` 7.91, `vite` 6.4.5; `minimatch` is overridden to 11 for the lint tooling. The unused `i18next-http-backend` is removed. STS: `rimraf` 6.1.4
- `serilog.json` of the STS and the Admin API no longer configure the `MSSqlServer` sink: its connection string pointed to LocalDB, and nothing was written outside Windows or on PostgreSQL
- `ILogRepository.DeleteLogsOlderThanAsync` deletes the events older than the given instant; it used to cut the instant to the start of its day

### Fixed

- A rule with parameters whose fix description was cleared is no longer skipped by the validation
- A number parameter only accepts a whole number: a fraction or a value out of the int range was saved and left the rule on its default configuration
- The *Enabled* switch does not validate the configuration of the rule again
- The rule form saves a number parameter with only a minimum or only a maximum; it failed with "Number must be less than or equal to null"
- Saving a client without changes keeps an empty or missing *Client Claims Prefix*; it was saved as the default `client_` ([#334](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/334))
- Saving a client without changes no longer resets *Protocol Type* to `oidc` and *Non Editable* to `false`
- Updating a client, an API resource, an API scope, an identity resource or an identity provider keeps the stored `Created` (and `LastAccessed`, `NonEditable` where the API does not carry them); `Updated` is set by the server
- Saving a user without changes keeps the stored *Lockout End* including seconds
- The first click on the delete button of a claim or a property right after leaving another field is no longer lost
- An enabled stored rule that no registered rule describes no longer logs an error with a stack trace on every validation; it is skipped quietly, as the list already marks it *Not registered*
- The arrows of the date pickers switch the month again (secrets, user lockout, audit and error logs); the month caption covered them since `react-day-picker` 10; the pickers open on the month of the selected date ([#335](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/335), thanks @simontherry in [#336](https://github.com/skoruba/Duende.IdentityServer.Admin/pull/336))
- Deleting a configuration rule is confirmed in the Admin UI dialog instead of the browser's `confirm`
- The user lists no longer fail on a user without an email; the avatar takes the initials of the user name ([#333](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/333))

### Breaking Changes

- The `ConfigurationRuleType` enum is replaced by string keys (`ConfigurationRuleKeys`): `ConfigurationRule.RuleType`, `ConfigurationRuleDto.RuleType`, `IConfigurationRuleValidatorFactory.Create`, `IConfigurationRuleMetadataProvider.GetMetadata` and `IConfigurationRulesRepository.RuleTypeExistsAsync` take a string. Code that replaced the factory or the metadata provider to add rules registers them with `AddConfigurationRule` instead
- `POST /api/ConfigurationRules` with a key no registered rule has returns 409
- `PUT /api/ConfigurationRules/{id}` with a `ruleType` other than the stored one returns 409 instead of saving the other fields and keeping the stored key; the configuration is validated against the stored rule. A rule no registered rule describes returns 409 as well
- `POST` and `PUT /api/ConfigurationRules` with a fraction for a number parameter return 409
- `PATCH /api/ConfigurationRules/{id}/toggle` that would enable a rule no registered rule describes returns 409
- Forks of the Admin UI move to `zod` 4 and `@hookform/resolvers` 7: `invalid_type_error` and `required_error` become `error`, `ZodError.errors` becomes `issues`, and a form whose schema has `.default()` or `.transform()` is typed `useForm<z.input<…>, unknown, z.output<…>>`
- `IClientRepository` and `IClientService` have `GetClientsByScopeAsync` and `GetClientCountsByScopesAsync`, `IApiResourceRepository` and `IApiResourceService` have `GetApiResourcesByScopeAsync`; a custom implementation of these interfaces has to add them. `ApiScopesController` takes `IClientService` and `IApiResourceService`, `IdentityResourcesController` takes `IClientService`
- `LogsController` takes `ILogService` next to `IAuditLogService`
- `ILogRepository` and `ILogService` have a `GetLogsAsync` overload with levels and a time range; a custom implementation of these interfaces has to add it

## [3.2.0] - 2026-10-03

### Upgrading

- New EF migration `AddAuditLogCreatedIndex` (SQL Server, PostgreSQL) adds the index `IX_AuditLog_Created`. On a large `AuditLog` table, create it ahead of the upgrade (e.g. `CREATE INDEX IX_AuditLog_Created ON AuditLog (Created) WITH (ONLINE = ON)`); the migration skips an existing index
- Forks of the Admin UI need React 19 and `react-day-picker` 10, see Breaking Changes below

### Security

- Duende IdentityServer 8.0.9 fixes insufficient validation of pushed authorization requests ([GHSA-mxv6-xwqj-ww2p](https://github.com/DuendeSoftware/products/security/advisories/GHSA-mxv6-xwqj-ww2p), high): a pushed request is now bound to the client that authenticated. No new EF migrations

### Added

- `AdminConfiguration:BasicConfiguration:IdentityManagementEnabled` (default `true`) hides user and role management in the Admin UI for deployments that keep users outside ASP.NET Core Identity ([#314](https://github.com/skoruba/Duende.IdentityServer.Admin/discussions/314)). UI only; the Admin API keeps its identity endpoints
- Docker image `skoruba/duende-identityserver-admin-with-api` running the Admin UI and the Admin API in one container (`deploy/admin-with-api`), for platforms that charge per container. 1 GB RAM recommended
- `Dashboard/GetDashboardAuditLogStatistics` serves the dashboard audit chart separately from the counters; the window is capped by `DashboardConfiguration:AuditLogStatisticsMaxDays` (default `365`)

### Fixed

- Dashboard timed out on a large `AuditLog` table ([#322](https://github.com/skoruba/Duende.IdentityServer.Admin/discussions/322)): the counters and the audit chart now load independently and the statistics use one indexed query
- Admin UI did not load under a path prefix behind a reverse proxy ([#321](https://github.com/skoruba/Duende.IdentityServer.Admin/discussions/321))
- Logout returned 403 *Invalid CSRF token* under a base path ([#323](https://github.com/skoruba/Duende.IdentityServer.Admin/discussions/323))
- Dashboard showed *Unhealthy* for up to 90 seconds after a single failed health check
- *Integration* tab generated `https://localhost:44310` as the authority instead of the configured IdentityServer
- `docker-compose.yml` seeded the Admin UI client with `/signin-oidc` as the front-channel logout URI instead of `/signout-oidc`
- Admin UI Docker build failed with `EBADENGINE` (it no longer upgrades to `npm@latest`)
- First load of the Admin UI shows one loading screen instead of four different spinners
- Command palette: *Add New Client* renamed to *New client*

### Changed

- Admin UI runs on **React 19**, together with Radix UI, `react-day-picker` 10 and `date-fns` 4
- Configuration rules list shows readable names, descriptions and checked values instead of type identifiers
- Generated code uses `https://your-api.example` as the API placeholder (was `https://localhost:5001`) and warns until it is set
- Admin UI uses `@skoruba/duende.identityserver.admin.api.client` 3.2.0

### Breaking Changes

- Forks of the Admin UI need React 19 typings: `import type { JSX } from "react"`, `useRef` with an initial value, `React.ComponentRef` instead of `React.ElementRef`
- Forks of the `Calendar` component need the `react-day-picker` 10 API (renamed `classNames` keys, a single `Chevron` instead of `IconLeft`/`IconRight`)

## [3.1.0] - 2026-09-19

Moves the solution to **Duende IdentityServer 8** and adds the **Integration** tab, which generates .NET 10 code for a configured client. Upgrading from 3.0.0 is a package and migration step, not a rewrite.

### Upgrading

- Duende IdentityServer 8 brings EF migrations for the configuration and persisted grant stores. Back up the database before applying them. They also create the SAML tables; managing SAML service providers from the Admin UI is not part of this release
- PostgreSQL only: identity migration `IdentitySchemaUpdate` changes `UserLogins.LoginProvider`, `UserLogins.ProviderKey`, `UserTokens.LoginProvider` and `UserTokens.Name` from `text` to `character varying(450)`; it stops if an existing value is longer
- Admin configuration store migration `AddNamingScopeAndFapiRules` seeds seven new configuration rules (Ids 17–23, disabled); a user-created rule occupying one of those Ids is moved to a new Id
- Building the Admin UI requires Node.js 22.12 or newer

### Added

- **Dashboard** with a service health status bar, configuration issues by severity, resource counts, an audit trend with anomaly threshold, and recent configuration changes with detail
- **Command palette** (Ctrl+K / ⌘K) for navigation and search across clients, users, API resources and API scopes
- **Integration tab** on the client detail: generates NuGet packages, `appsettings.json`, `dotnet user-secrets` commands and `Program.cs` for the authorization code and client credentials flows, including `private_key_jwt` and a DPoP proof key
- **JWK client secrets**, validated in the UI and the API (private key material, JWK Sets and symmetric keys are rejected), with in-browser key pair generation (PS256, ES256, RS256, ES384, ES512); the private key never leaves the browser
- STS accepts `private_key_jwt` client authentication
- Optional **FAPI 2.0** profile in the STS (`Fapi2SecurityProfile:Enabled`): PS256/ES256 only, 10-second clock skew, strict client assertion audience
- **Capability-driven client form**: tabs irrelevant to the client's grant types are hidden; *Show all settings* brings them back
- Seven configuration rules: `ClientNameMustStartWith`, `ClientNameMustNotContain`, `ClientIdMustStartWith`, `ClientIdMustNotContain`, `ClientScopeMustExist` ([#176](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/176)), and the FAPI rules `ClientSigningAlgorithmsMustBeFapiCompliant` and `ApiResourceSigningAlgorithmsMustBeFapiCompliant` (disabled by default)
- Wizard *High security* client type preselects a JWK secret and sets the DPoP clock skew to 30 seconds
- API endpoints `Info/GetEnvironment`, `Info/GetHealth` and `Dashboard/GetRecentAuditChanges`, tuned by the optional `DashboardConfiguration` section (`RecentAuditChangesDefaultCount`, `RecentAuditChangesMaxCount`, `RecentAuditChangesScanLimit`, `SystemHealthCacheSeconds`)
- Linkable filters: `?type=` on configuration issues, `?event=` and `?created=` on the audit log
- Vitest unit tests for the Admin UI (`npm test`), more Playwright and integration tests

### Changed

- Updated to Duende IdentityServer 8.0.8
- Configuration issues are cached in the Admin UI for two minutes and refreshed on save; the navigation and dashboard counts reuse the same list
- Secret audit events (`ClientSecretAdded`, `ClientSecretDeleted`, `ApiSecretAdded`, `ApiSecretDeleted`) carry the owning resource name
- Only `SharedSecret` is hashed and masked; switching the secret type clears the value
- Client wizard takes a single redirect URI
- Identity resources are left out of the scope picker for clients without a user flow
- Copy and other local actions confirm in place instead of with a toast
- Updated npm dependencies (`react-router-dom` 7.18.2, `postcss` 8.5.25, Vitest 5); `npm audit` is clean
- *API* is capitalized throughout the Admin UI

### Fixed

- **Device flow consent is no longer remembered** ([RFC 8628](https://www.rfc-editor.org/rfc/rfc8628)), also enforced server-side
- **Wizard created public clients that required a client secret**
- Configuration issues timed out for clients with many redirect URIs ([#67](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/67))
- Audit timestamps were sent without a UTC offset, so times were shifted by the time zone difference
- Secret audit entries lost their owning resource (owner id `0` when deleted by id)
- `LoginWithRecoveryCode`, `ForgetTwoFactorClient` and server-side session deletion now validate the anti-forgery token
- `delegation` grant returned 500 instead of `invalid_grant` for a token without `sub`
- `*MustStartWith` rules compared culture-sensitively (on a Czech host `chat-client` did not start with `c`)
- Configuration rule array parameters accept non-empty strings only
- Signing keys list showed the same keys on its first two pages
- Wizard lost the secret value when going back, and shifted the secret expiration by a day on each pass
- Navigation requested the issue summary before the session was confirmed and redirected to *unauthorized* during login
- System status headline hid an unhealthy database behind a degraded IdentityServer
- Generated C# string literals escape non-ASCII characters and line breaks
- Key pair dialog asks before dropping an unapplied key and discards a generation that was closed
- Corrected the interaction denial method in `AccountController`
- Smaller UI fixes: mobile monitoring badge count, unreachable *Other Settings* panel, a removed scope disappearing from the dual list, filters kept in the URL, Safari cancelling downloads, ⌘K on Apple keyboards, *Integration* tab with blocked `localStorage`, accessibility labels, clients without a name in configuration issues

### Breaking Changes

- `GrantTypes` in the Admin UI client is replaced by `GrantTypeIds`
- Forks of the client edit tabs need the `SettingsTabs` component
- Forks of the wizard steps need updating for the single redirect URI
- `IAuditLogRepository`, `IAuditLogService` and `IDashboardService` gain a method for recent audit changes
- The secret event constructors take the owning resource name; `InfoController` takes `IWebHostEnvironment`

## [3.0.0] - 2026-07-15

### Added

- New React + TypeScript Admin UI with a modern SPA architecture, client creation wizard, monitoring dashboard, configuration rules, dark mode support, and improved client/resource management UX
- Passkey (WebAuthn) authentication support in STS Identity, including registration, rename, removal, localization, configuration, and SQL Server/PostgreSQL migrations
- New Mapperly-based identity data mapping pipeline with customization extension points
- Expanded test coverage across Playwright UI flows, Admin API integration tests, STS integration tests, repository validation, and audit event security scenarios

### Changed

- Updated the solution to .NET 10 and Duende IdentityServer 7.4.7
- Replaced AutoMapper with Mapperly across Admin BusinessLogic, Identity BusinessLogic, and Admin UI API mappers
- Migrated Admin UI Client from `react-query` v3 to `@tanstack/react-query` v5
- Migrated STS UI styling from Bootstrap/Gulp to Tailwind-based tooling
- Improved build, versioning, package publishing, and release automation scripts
- Updated solution/template/frontend package version references to `3.0.0`

### Fixed

- Hardened audit event payload sanitization to avoid persisting sensitive values such as client secrets, API secrets, client property values, pairwise subject salts, identity provider property values, persisted grant data/session identifiers, and identity user security fields
- Fixed Admin UI behavior when API sessions expire or return unauthorized/forbidden responses
- Fixed Admin UI data-grid delete actions and unsaved-changes confirmation flows that could leave the page blocked
- Fixed tabbed client form validation visibility and optional numeric field handling
- Prevented invalid configuration where `ApiScope` and `IdentityResource` share the same name
- Fixed client claims update tracking issues and improved mapper null handling/runtime diagnostics
- Resolved npm audit issues in Admin UI Client and STS Identity dependencies

### Breaking Changes

- New `AdminConfigurationDbContext` for monitoring/configuration rules requires new EF migrations
- Passkey support adds a new Identity persistence schema (`AddUserPasskeys`) for SQL Server/PostgreSQL
- Solution structure and NuGet package layout were reorganized with new Admin, Admin.Storage, and UI SPA projects
- MySQL support was removed because the Pomelo.MySql package is not available for .NET 10
- AutoMapper dependency was removed; custom mapping extensions must use the new Mapperly customization interfaces

---

## [3.0.0-rc4]

### Fixed

- Fixed Admin UI data-grid delete actions leaving the page blocked after confirming deletion from the row action menu
- Corrected shared modal/dropdown state handling to properly release pointer interaction after dialog close
- Added Playwright regression coverage for the delete-from-grid interaction flow

---

## [3.0.0-rc3]

### Changed

- Improved Admin UI authentication and authorization UX by separating `401 Unauthorized` and `403 Forbidden` flows
- Updated the default seeded Admin UI client (`skoruba_identity_admin_v3`) to use `RequireConsent = false`
- Added focused Playwright regression coverage for the new auth and form-validation behaviors

### Fixed

- Fixed Admin UI behavior when API sessions expire or become invalid, preventing confusing partially authenticated states
- Fixed dashboard and configuration-issue loading/error states to avoid misleading empty content and layout glitches
- Fixed tabbed client form validation visibility by adding a summary for hidden-tab errors and friendlier numeric validation messages
- Resolved npm audit issues in `Skoruba.Duende.IdentityServer.STS.Identity`

---

## [3.0.0-rc2]

This release candidate focuses on stabilization before the final `3.0.0` release.

The main highlight of this release is a significant improvement in test coverage. We added new Playwright UI integration tests, extended API integration tests, and added more STS integration tests to better verify the full Admin UI, API, and IdentityServer integration scenarios.

This release also includes stricter validation and clearer error handling for user and role claim updates, improved API feedback, updated documentation, and version updates across the solution.

If no critical issues are reported, this release candidate is intended to be promoted to the final `3.0.0` release after a short stabilization period.

---

## [3.0.0-preview.24]

### Changed

- Updated solution/template/frontend package version references to `3.0.0-preview.24`

### Fixed

- Prevented invalid configuration where `ApiScope` and `IdentityResource` share the same name by extending repository `CanInsert` validation across both entity types
- Added repository unit tests for cross-entity name collision checks between API scopes and identity resources
- Improved optional numeric field handling in Admin UI Client (`FormRow` number mode) so clearing a value keeps it nullable instead of immediately restoring the previous number
- Updated client and configuration-rule form schemas to correctly accept nullable optional numeric values for advanced settings and rule parameters

---

## [3.0.0-preview.23]

### Added

- Passkey (WebAuthn) authentication support in STS Identity (register, rename, and remove passkeys)
- New STS passkey pages, localization resources, and client-side helpers
- User passkey persistence model (`UserIdentityPasskey`) with SQL Server and PostgreSQL migrations
- New Mapperly-based identity data mapping pipeline with customization extension points

### Changed

- Replaced AutoMapper with Mapperly across Admin BusinessLogic, Identity BusinessLogic, and Admin UI API mappers ([#287](https://github.com/skoruba/Duende.IdentityServer.Admin/pull/287))
- Updated package references across the solution (including Duende IdentityServer 7.4.7, EF Core/ASP.NET Core 10.0.7, NSwag 14.7.1) ([#288](https://github.com/skoruba/Duende.IdentityServer.Admin/pull/288))
- Migrated Admin UI Client from `react-query` v3 to `@tanstack/react-query` v5
- Upgraded frontend linting/tooling to ESLint v10 and refreshed related TypeScript dependencies
- Updated v3 template and documentation references to `3.0.0-preview.23`

### Fixed

- Duplicate type mapping configuration for `UserLoginInfo -> TUserProviderDto` ([#271](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/271))
- Client retrieval generating overly complex SQL query ([#265](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/265))
- Admin UI dark-mode background rendering for audit log JSON data ([#284](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/284))
- Client claims update flow now avoids reusing existing claim IDs in update graphs (prevents EF tracking/concurrency conflicts)
- Improved mapper null handling and runtime error messages for dynamic instance creation
- Resolved npm audit vulnerabilities in `Admin.UI.Client` dependencies (`i18next-http-backend`, `uuid`)

### Breaking Changes

- Added passkey persistence schema for Identity (`AddUserPasskeys`) – apply new EF migrations for SQL Server/PostgreSQL
- AutoMapper dependency removed from mapper projects; custom mapping extensions should use the new Mapperly customization interfaces

---

## [3.0.0-preview.21]

### Added

- New React + TypeScript Admin UI with modern design
- Client creation wizard with step-by-step flow
- Monitoring dashboard with configuration rules engine
- Configuration issues tracking and alerts
- 15+ built-in configuration rules (PKCE, implicit grant, secret expiration, HTTPS enforcement, etc.)
- Configuration rules metadata provider with severity levels
- Tailwind CSS + shadcn/ui design system
- Dark mode support with semantic color tokens
- Enhanced TreeView for client summary
- Filtering system for configuration issues
- New Admin UI host (SPA served by .NET)
- Migrated STS UI from Bootstrap to Tailwind CSS with modern tooling (replaced Gulp)
- Pushed Authorization Requests (PAR) template option
- Code-splitting for improved frontend performance
- Forwarded headers configuration for reverse proxy scenarios

### Changed

- Updated to .NET 10
- Updated Duende IdentityServer to 7.4.5
- Updated solution structure for new frontend architecture
- Major UX improvements for client and resource management
- Improved form layouts and compact designs
- Enhanced navigation and user experience

### Breaking Changes

- **New AdminConfigurationDbContext** for monitoring feature – requires new EF migrations to be applied
- Solution structure reorganized with new projects (Admin.Storage, UI.Spa)
- NuGet package structure updated (new Admin and Admin.Storage packages)

---

## [2.6.0] – 2024-11-12

### Changed

- Updated to .NET 9
- Updated Duende IdentityServer to 7.2.1

---

## [2.5.0] – 2024-08-20

### Fixed

- Error when deleting users from the Admin UI ([#214](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/214))

---

## [2.4.0] – 2024-07-15

### Fixed

- Client update failing due to duplicate ClientId validation ([#227](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/227))
- Docker Compose nginx targeting wrong port ([#222](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/222))
- Method CanInsert..Property of controllers always returning true ([#235](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/235))

### Changed

- Migrated to new Azure Key Vault API ([#224](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/224))
- Replaced deprecated Microsoft.Extensions.Configuration.AzureKeyVault package ([#234](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/234))
- Updated all NuGet packages (including CVE-2024-39694 fix) ([#236](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/236))
- Updated Duende IdentityServer to 7.0.7

---

## [2.3.0] – 2024-05-10

### Changed

- Updated Duende IdentityServer to 7.0.5
- Updated all NuGet packages to latest versions

### Fixed

- Dashboard endpoint for Identity data retrieval

---

## [2.2.2] – 2024-03-25

### Added

- New Admin UI API project shipped as NuGet package
- Dashboard API endpoint
- TypeScript client generation for Admin API ([#215](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/215))

### Fixed

- Dockerfiles for multi-platform builds (linux/amd64, linux/arm64) ([#194](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/194))
- NSwag TypeScript definition dayjs import issues

---

## [2.1.0] – 2024-01-18

### Added

- Role users pagination ([#169](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/169))
- Secure secret generation with `secret_` prefix ([#153](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/153))
- Validation/list endpoints for clients, API resources, and scopes ([#213](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/213))

### Changed

- Increased client name prominence ([#154](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/154))
- Named arguments in IdentityServer health checks ([#201](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/201))
- Identity table names configurable via appsettings ([#196](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/196))

### Fixed

- UserLoginSuccessEvent not raised for 2FA/recovery login ([#202](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/202))

---

## [2.0.0] – 2023-11-20

### Changed

- Updated to .NET 8 ([#180](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/180))
- Updated to Duende IdentityServer v7 ([#181](https://github.com/skoruba/Duende.IdentityServer.Admin/issues/181))

---

## [1.2.0] – 2023-02-15

### Added

- Dynamic Identity Providers support

### Changed

- Updated to Duende IdentityServer 6.2.1

---

## [1.1.0] – 2022-11-08

### Changed

- Updated to .NET 6
- Updated to Duende IdentityServer v6

---

## [1.0.0] – 2021-11-15

### Added

- Initial Admin UI for Duende IdentityServer
- ASP.NET Core Identity management
- Client, API and Identity resource management
- Audit logging via skoruba/AuditLogging
- Docker support with nginx-proxy
- Health checks for databases and IdentityServer
- Multiple database providers (SQL Server, PostgreSQL)
- External authentication providers (GitHub, Azure AD)
- Two-Factor Authentication (2FA)
- User registration and password reset
- Email support (SendGrid, SMTP)
- Azure Key Vault integration
- Localization support (multiple languages)
- Serilog logging with multiple sinks
- Swagger API documentation
- Project templates via dotnet CLI

### Security

- Added support for loading signing key from Azure Key Vault ([#533](https://github.com/skoruba/IdentityServer4.Admin/issues/533))
- Data Protection keys in Azure Key Vault ([#715](https://github.com/skoruba/IdentityServer4.Admin/pull/715))

---

## Historical Notes

For history before the Duende rebranding, see the IdentityServer4.Admin repository history at:  
https://github.com/skoruba/IdentityServer4.Admin
