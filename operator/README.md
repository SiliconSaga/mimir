# DataService operator

Vends a **database inside an existing server** — not a server, and not a cluster.

An app declares one resource in its own namespace and gets back a database, an owning role, and a Secret:

```yaml
apiVersion: mimir.siliconsaga.org/v1alpha1
kind: DataService
metadata:
  name: forgejo
  namespace: forgejo
spec:
  engine: postgres
  placement: shared
  databaseName: forgejo
```

```console
$ kubectl get dsvc -n forgejo
NAME      ENGINE     PLACEMENT  DATABASE  SECRET               PHASE  AGE
forgejo   postgres   shared     forgejo   forgejo-dataservice  Ready  30s
```

The Secret carries `host`, `port`, `database`, `username`, `password` and a ready-assembled `uri`. Its name is reported in `status.secretName`, so consumers never guess — the same contract Strimzi's `KafkaUser` uses.

⚠️ **For MySQL, `uri` targets Go consumers specifically.** There is no standard MySQL URI. The `tls` parameter is `go-sql-driver/mysql`'s spelling; Connector/J calls it `sslMode`, Connector/Python takes `ssl_*` connection arguments and no URI parameter, and PHP's `mysqli` accepts no URI at all. A non-Go consumer that pastes the string will silently ignore the TLS instruction and then fail to connect to the TLS-required cluster. **Use the discrete keys** and configure TLS however your own client spells it — the URI is a convenience, not the contract.

## Why this exists

Every Mimir claim before this one provisioned a whole cluster: roughly four pods per consuming app, regardless of use. Three Postgres consumers meant three clusters and about twelve pods, for databases measuring 60–77m CPU at p95.

Nothing upstream closes the gap. Percona ships no per-database resource for any of its three engines. CloudNativePG's `Database` creates a database but not the owning role and no credential, and its roles live in an atomic array. `provider-sql` covers Postgres and MySQL but not MongoDB. The full landscape is in [`docs/plans/2026-08-17-vending-databases-not-clusters.md`](../docs/plans/2026-08-17-vending-databases-not-clusters.md); the design is [`2026-08-17-dataservice-vending-design.md`](../docs/plans/2026-08-17-dataservice-vending-design.md).

## Placement

| Value | Meaning |
|---|---|
| `shared` (default) | a database on the platform's shared cluster for that engine |
| `dedicated` | a cluster in the app's own namespace — the pre-existing behaviour |

`dedicated` is accepted by the API but not yet implemented here; it still runs through the `PostgreSQLInstance` claim. The value exists so an app's manifest does not change shape when it moves between the two.

## Version is a platform property

`spec.version` is **rejected** under `placement: shared`, not ignored.

A shared cluster runs one major version for every tenant, so honouring a per-request version there is impossible. Failing the request is honest; silently ignoring it is the dead-config failure mode that looks correct for months. An app that genuinely needs a different major version is telling you it needs `dedicated`, and the API says so.

The platform documents what it serves: **PostgreSQL 15** and **MySQL 8.0** (Percona XtraDB Cluster) today.

## Engines

`postgres`, `mysql`, `mongodb` — the three that share a model of *a named database with an owning identity and a credential*.

`postgres` and `mysql` have provisioners in this build. `mongodb` remains a valid enum value that reports cleanly rather than crashing, so adding it is implementing `engine.Provisioner` and registering it. The `DataService` API does not change.

**Kafka and Valkey are deliberately excluded.** Kafka vends topics — plural — plus a separate identity carrying ACLs over four resource types and bandwidth quotas; Strimzi's `KafkaTopic`/`KafkaUser` already model that properly. The Valkey operator models no per-tenant object at all, so there is nothing to hand out short of an instance. Forcing either through `databaseName` would lose expressiveness for nothing.

## Tenant isolation

The hazard is real in both engines, but it is **not the same hazard**, and porting one engine's fix to the other would miss it entirely.

**PostgreSQL** lets any role connect to any database by default. Without intervention, a shared cluster is shared *data*. Every reconcile therefore runs `REVOKE CONNECT ON DATABASE … FROM PUBLIC` alongside the grant to the owning role. `tests/e2e/dataservice-isolation` asserts it end to end, and insists on the *right* failure — a wrong hostname also fails, and would otherwise look like a pass.

**MySQL** has the opposite default: no `PUBLIC`, and a user with no grant reaches nothing. There is nothing to revoke. Its hazard is in the `GRANT` itself — **the database part is a `LIKE` pattern, not an identifier**. So `GRANT ALL ON app_one.*` also grants on `appXone`, including databases that do not exist yet and may later belong to someone else. Nothing errors and nothing logs; the extra privilege simply appears when a matching database is created.

Underscores are not an edge case here — `DerivePhysicalName` joins namespace and name with one, so nearly every derived name is exposed. The provisioner escapes `_`, `%` and `\` in the grant's database part, and `TestMySQLGrantWildcardDoesNotLeak` proves it with a **negative control**: it first grants the *unescaped* form and asserts the leak really happens on this server, so the escaped assertion cannot pass vacuously.

## Naming and ownership

Two DataServices must never end up sharing one physical database. On a per-app cluster the object's name was unique enough because the cluster was; on a shared cluster nothing else disambiguates.

**When `spec.databaseName` is unset the name is derived from namespace *and* name** — `team-a/app` becomes `team_a_app`. Kubernetes names are DNS labels, so hyphens and dots become underscores and a leading digit gets a prefix. Long names are truncated with a hash of the *full* input, because plain truncation would reintroduce the collision the derivation exists to prevent.

An explicit `spec.databaseName` is still honoured, so that path is protected differently: **every provisioned database carries an ownership marker**, written as a `COMMENT ON DATABASE` of `mimir-dataservice:<namespace>/<name>`. Before touching anything, `Ensure` reads it back.

- Marker matches → proceed.
- Marker belongs to another DataService, or is absent because the database was made by hand → **refuse**, and report `Conflict`.

Refusing is the only safe answer. Adopting would hand one tenant another's data; dropping would destroy data the operator never created. It needs a person.

The ownership check runs **before any mutation**, and the order is load-bearing: an earlier version set the role password first and only then discovered the database was not ours, which broke a working tenant on the way to reporting the conflict.

**On MySQL the marker cannot live in the tenant's database.** `GRANT ALL ON <db>.*` reaches every table there, so a tenant could repoint its own record: `Ensure` would then refuse, and worse, `Drop` would return nil without deleting anything. The register lives in the operator's own `mimir_dataservice` schema instead, and any name the operator stores server-side is refused as a tenant name (`TestRefusesServerOwnedNames`). Claims on it are conditional upserts with a read-back, because MySQL reports zero affected rows both when an update was rejected and when it wrote an identical value.

The derivation rule generalises: any consolidation breaks identity that topology used to scope, not just Postgres. Falling back to `metadata.name` alone once made two DataServices named `app` in different namespaces share one physical database.

## Extensions

`spec.extensions` is an **allowlist**, not free text. `CREATE EXTENSION` runs with administrative rights, and on a shared cluster that is a privilege boundary — several contrib extensions can read the filesystem or run code as the server user, reaching every other tenant.

Allowed: `btree_gin`, `btree_gist`, `citext`, `hstore`, `intarray`, `ltree`, `pg_stat_statements`, `pg_trgm`, `pgcrypto`, `unaccent`, `uuid-ossp`, `vector`.

Anything else is rejected with the list in the error. Adding to it is a deliberate review, in `allowedExtensions`.

## Deleting a DataService

The finalizer drops the database, and is **held if the drop fails** — an unreachable cluster leaves the object deleting rather than releasing. Releasing automatically would orphan the tenant's data on the shared cluster, where it then blocks the next request for that name with a conflict nobody can explain.

**An empty `status.provisionedDatabase` does not mean nothing was provisioned.** `Ensure` mutates the server in several steps and records the name only after they succeed, so a partial failure leaves real objects behind an empty status. Deletion falls back to the derived name, which is safe because `Drop` is owner-guarded. A completion marker written after the work doesn't record the work.

To delete anyway, accepting the orphan:

```bash
kubectl annotate dsvc <name> mimir.siliconsaga.org/force-delete=true
```

## Configuration

Shared clusters are supplied by environment rather than discovered, so the operator has no opinion about how they are deployed:

| Variable | Default | Notes |
|---|---|---|
| `MIMIR_POSTGRES_HOST` | required | what **consumers** connect to (the pooler) |
| `MIMIR_POSTGRES_PORT` | `5432` | |
| `MIMIR_POSTGRES_ADMIN_HOST` | `=HOST` | where **DDL** runs — the primary |
| `MIMIR_POSTGRES_ADMIN_PORT` | `=PORT` | |
| `MIMIR_POSTGRES_ADMIN_SECRET` | required | `namespace/name` |
| `MIMIR_POSTGRES_ADMIN_USER` | — | literal name; wins over `ADMIN_USER_KEY` when set |
| `MIMIR_POSTGRES_ADMIN_USER_KEY` | `user` | |
| `MIMIR_POSTGRES_ADMIN_PASSWORD_KEY` | `password` | |
| `MIMIR_POSTGRES_ADMIN_DATABASE` | `postgres` | |
| `MIMIR_POSTGRES_TLS` | `true` | Percona serves `hostssl` only |
| `MIMIR_POSTGRES_POOLER_AUTH_ROLE` | `_crunchypgbouncer` | role the pooler authenticates as; `""` disables the bootstrap |

**Vended databases must admit the pooler's own role, or the published URI cannot connect.** pgBouncer does not verify passwords itself: it connects as `POOLER_AUTH_ROLE` into the database the client named and runs an `auth_query` there. A database this operator creates revokes `CONNECT` from `PUBLIC` — that revoke is what makes the shared cluster multi-tenant — and the revoke catches the pooler's role too. Granting it back is the whole fix on a Percona cluster.

The `pgbouncer.get_auth()` lookup that query calls is usually **already there**: Percona's PostgreSQL operator installs it into `template1`, so every database `CREATE DATABASE` makes inherits the schema, the function and its grants. A function owned by a **superuser** is left exactly as found — theirs is stricter than ours, refusing to return a verifier for a superuser, a replication role, or the pooler itself, and it sits on the client login path where churn is not free. A fallback is written only when none exists, or when an unprivileged role created one — which on a database the *tenant* owns means the tenant — in which case it is dropped rather than replaced.

Preserving the definition is not the same as preserving its exposure. `EXECUTE` defaults to `PUBLIC` on a new function, and this one returns the password verifier of **every login role on the cluster**, so `PUBLIC` is revoked from both the schema and the function on every pass regardless of who owns them. Narrowing who may call it leaves the authentication policy in the body untouched. Provisioning then asserts `PUBLIC` genuinely cannot reach it and refuses to publish the database otherwise — a revoke that silently did not apply is indistinguishable from one that did.

That fallback is `SECURITY DEFINER` living in a database the tenant owns, so it is created with `SET search_path = pg_catalog` and fully qualified references — without that, a tenant could shadow `pg_catalog` and have it run with admin rights. Its parameter is named `username`, matching Percona's: `CREATE OR REPLACE` cannot rename a parameter, so a different name makes the two definitions mutually unwritable and wedges provisioning permanently.

The bootstrap checks whether `POOLER_AUTH_ROLE` exists and does nothing when it does not, so pointing this operator at a server with no such pooler is a no-op.

**Pooler access requires an admin role that can read `pg_authid`, which in practice means `SUPERUSER`.** The lookup function runs as the admin role, and `pg_authid` is superuser-only — `pg_read_all_data` does not cover it. A `CREATEROLE` admin can create the function and have every call fail at client login, so provisioning calls the lookup and checks the pooler role's `USAGE` and `EXECUTE` before reporting `Ready`. If you want to run with a non-superuser admin, set `MIMIR_POSTGRES_POOLER_AUTH_ROLE=""` and point `MIMIR_POSTGRES_HOST` at the primary instead of the pooler.

The failure mode this fixes was silent: pgBouncer reports the failed lookup to the client as `permission denied for database "x"`, which is exactly what a correctly refused cross-tenant attempt looks like.

`ADMIN_USER` is available for every engine, not just MySQL — Postgres simply does not need it, because Percona's Secret already carries a `user` key.

The pattern is `MIMIR_<ENGINE>_*`, so MySQL takes the same variables with different defaults — but **its admin credential is shaped differently**, and that is worth reading before wiring it:

| Variable | Default | Notes |
|---|---|---|
| `MIMIR_MYSQL_HOST` | required | HAProxy; admin traffic can share it |
| `MIMIR_MYSQL_PORT` | `3306` | |
| `MIMIR_MYSQL_ADMIN_SECRET` | required | `namespace/name` |
| `MIMIR_MYSQL_ADMIN_USER` | — | **give it literally**, e.g. `root` |
| `MIMIR_MYSQL_ADMIN_PASSWORD_KEY` | `root` | the PXC convention |
| `MIMIR_MYSQL_ADMIN_DATABASE` | `mysql` | |
| `MIMIR_MYSQL_TLS` | `true` | PXC serves TLS by default |

**Why `ADMIN_USER` exists at all.** Percona's Postgres operator publishes `<cluster>-pguser-<user>` carrying `user` and `password`, so a key lookup finds both. Percona's XtraDB operator publishes `<cluster>-secrets` whose **keys are the usernames** — `root`, `monitor`, `xtrabackup` — with the passwords as values. No key holds the string `root`, so no value of `ADMIN_USER_KEY` can resolve it. `ADMIN_USER` takes the name literally and wins over the key; the password still comes from the Secret, which is the part that must never be config.

**Admin and consumer endpoints must differ when a pooler is in front.** `CREATE DATABASE` cannot run inside a transaction block, and a pooler in transaction mode wraps every statement in one — so admin traffic goes to the primary while consumers get the pooler. Pointing both at the pooler produces a confusing failure deep inside a reconcile.

An engine with no `HOST` set is simply not configured, and `shared` requests for it report `ClusterNotFound` rather than crashing the operator.

## Deployment

Two ArgoCD Applications, both registered in `argocd/kustomization.yaml`; `mimir-shared-clusters` is generated by an ApplicationSet (`argocd/apps/shared-clusters.yaml`) that picks the overlay from the cluster identity:

| Application | Path | Prune |
|---|---|---|
| `mimir-dataservice-operator` | `operator/config` | yes |
| `mimir-shared-clusters` | `shared/overlays/<environment>` | **no** |

They are split so that pruning the operator can never reach a database. Under `prune: true`, deleting or renaming a file in `shared/` would delete a running cluster — and after consolidation that is not one app's data, it is every tenant's. `selfHeal` stays on for both, since correcting drift on an existing cluster is safe. The cost: anything an overlay stops rendering stays live until you prune it by hand.

The operator reads Secrets uncached (`Client.Cache.DisableFor`), which is what lets its ClusterRole drop `list`/`watch` on Secrets. Re-enabling the cache needs that RBAC back.

## Developing

```bash
go build ./...
go test ./...

# regenerate after changing api/v1alpha1
controller-gen object paths=./api/v1alpha1/...
controller-gen crd:generateEmbeddedObjectMeta=false paths=./api/v1alpha1/... output:crd:artifacts:config=config/crd
controller-gen rbac:roleName=mimir-dataservice paths=./internal/controller/... output:rbac:artifacts:config=config/rbac
```

Written against controller-runtime directly rather than scaffolded with the kubebuilder CLI, which is awkward on Windows. The layout is the same one kubebuilder produces; `controller-gen` does the generation and works fine.

Generated output is **committed**, because ArgoCD applies `config/` directly and has no generation step. CI regenerates and diffs, so a hand-edited CRD that no longer matches the Go types fails the build rather than reaching the cluster.

**Build connection config structurally.** Use `url.UserPassword` or the driver's config struct (`mysql.NewConfig()`), never string concatenation: `url.QueryEscape` on URI userinfo turns a space into `+`, and pgx reports a colon in a raw password as an "invalid port".

**Integration suites** (`internal/engine/*_integration_test.go`):

- Reach the clusters through temporary NodePort Services, not `kubectl port-forward`. socat tears the whole forward down when any single stream resets, and per-connection suites trigger that.
- Tests written against bare `postgres:15` encode assumptions Percona breaks (the pgbouncer schema arrives from `template1`), so they detect which server they're on.
- Before trusting a counter-based assertion, prove the counter can move. `performance_schema` `statement/sql/*` counters miss prepared statements, which land under `com/Prepare`/`com/Execute`, so `statement/sql/insert: 0` is vacuous. `TestMySQLDDLBudgetCountersAreLive` is the control.

GitHub Actions `permissions:` accepts no `${{ }}` expressions; one fails the workflow silently with zero jobs.

## Building and releasing

`.github/workflows/operator.yml` builds `ghcr.io/siliconsaga/mimir-dataservice` on any push to `main` touching `operator/**`. Pull requests run the tests but publish nothing.

Three tags are pushed: the commit SHA, the contents of `VERSION`, and `latest`. **The SHA tag is the immutable one.** Pre-1.0 the version tag is republished in place whenever the operator changes, so it identifies a line of development rather than a fixed artifact — pin a SHA when a rollback has to be exact.

`config/deploy/operator.yaml` pins the `VERSION` tag, and CI fails if the two disagree. Releasing is therefore one commit that bumps both: the workflow publishes the new tag, ArgoCD sees the changed manifest, and the rollout happens because the *manifest* moved rather than because a tag quietly did.

```bash
docker build -t ghcr.io/siliconsaga/mimir-dataservice:dev .   # local check
```

The runtime image is `distroless/static:nonroot` — no shell, no package manager. `kubectl exec` into it will not work, which is intentional; diagnose from logs, events and `status.conditions`.

## Known gaps

- `placement: dedicated` is not implemented here.
- MongoDB has no provisioner.
- **Both shared clusters are single instances.** The PXC node runs alone under `allowUnsafeConfigurations`, and Postgres runs one replica — each a single point of failure for every tenant on it. Both write backups to GCS (Postgres `repo2`, MySQL nightly; see `docs/offsite-backups.md`), which narrows the data-loss exposure but does not close it: neither has been proven by a restore drill yet, and MySQL has no point-in-time recovery, so restoring it loses up to a day of writes (Postgres archives WAL continuously). Raising `pxc.size` to 3 and Postgres to 2 replicas with a PodDisruptionBudget are prerequisites before anything load-bearing depends on them.
- **The Percona Postgres operator is on 2.8, which carries K8SPG-1113.** With `trackLatestRestorableTime` on, it re-stamps every backup CR each minute and execs into the primary per CR, which pinned the shared primary near its CPU limit. Two separate mitigations are in `shared/postgres-cluster.yaml`: the flag is off, which stops the loop, and retention is tight, which caps what any full sweep over the backup CRs costs. 3.1 fixes the re-stamping; turn the flag back on only after upgrading, and check the primary's CPU when you do.
- Admin connections are encrypted but **do not verify server identity** — `sslmode=require` for Postgres, `tls=skip-verify` for MySQL — because the operator does not carry the clusters' internal CA.
- **MySQL user names cap at 32 characters** while database names get 63, so a long database gets a truncated-plus-hashed account name and `Credentials.Username` stops matching the database name. Consumers read it from the Secret, so this is invisible to them, but it surprises anyone reading the server by hand.
