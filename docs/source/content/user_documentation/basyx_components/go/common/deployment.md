# Deployment and Versions

Use this page to keep BaSyx images, database initialization assets, and persistent PostgreSQL data aligned. Component setup pages contain runnable examples; this page defines the shared deployment contract behind them.

(version-scope)=
## Version Scope

Normal container examples in this documentation use the `latest` image tag. For BaSyx Go images, `latest` points to the latest stable BaSyx Go release. All component images published as part of that stable release, including the Configuration Service, receive the corresponding `latest` tag.

Use the same image tag for the Configuration Service and every database-backed BaSyx Go component that shares its database. The examples achieve this by using `latest` consistently. For reproducible deployments, use the same concrete release tag across those images. When immutable image selection is required, pin each image to the corresponding digest from that release.

The Configuration Service image contains the database schema and patch assets for its release. It initializes or migrates the database. Before accepting requests, runtime services require readable schema metadata whose recorded version exactly matches the version expected by that service and whose state is `clean`. They do not structurally inspect every database object. Normal setup does not require selecting an internal schema version separately.

Application releases, source revisions, Go toolchain requirements, database schema versions, and API or metamodel versions remain separate concepts. API and metamodel versions belong to individual component contracts; consult the component page and the running service's OpenAPI document rather than assuming one universal version.

## First Startup

BaSyx Go requires PostgreSQL 16 or newer. Upgrade PostgreSQL itself before running the Configuration Service when an existing deployment uses an older version.

A database-backed BaSyx deployment starts in this order:

1. Start PostgreSQL and wait until it is healthy.
2. Run the BaSyx Configuration Service using the same image tag as the runtime services and require successful completion.
3. Start the runtime services.

The Configuration Service is a one-shot job, so exit code `0` is the expected successful state. In Docker Compose, runtime services can express this ordering with `condition: service_completed_successfully`.

On an empty database, the Configuration Service creates the BaSyx base schema and applies its registered patches. That is **initialization**. Running it against a database that already contains BaSyx data can be an **upgrade** and requires the release-specific migration precautions described under [Existing Databases](#existing-databases). Startup ordering alone does not make an in-use database safe to migrate.

(persistent-state)=
## Persistent State

Database-backed BaSyx state belongs to PostgreSQL, not to the application containers. Use durable PostgreSQL storage and include PostgreSQL Large Objects in backup and migration procedures. Removing a Compose volume, replacing a Kubernetes volume, or declaring a new volume does not migrate the existing database; restore or migrate the data explicitly before directing BaSyx services to new storage.

## Existing Databases

Do not treat an existing database like an empty first-start database. Before changing BaSyx releases or applying a newer schema, stop database writers and take a tested backup. Run the matching Configuration Service and start the runtime services only after it exits successfully. Registered patches are upgrades, not reverse migrations; restore a compatible backup to roll back. See [Configuration Service operational considerations](../configuration_service/operations) for schema-state, compatibility, and migration-failure guidance.

Use [Configuration Service usage](../configuration_service/usage) for the initializer's flags and registered-patch behavior. Keep the selected runtime release, Configuration Service, and source SQL assets aligned.

BaSyx Go 1.1.6 expects database schema `v1.2.4`, 1.1.7 expects `v1.2.5`, and 1.1.8 expects `v1.2.6`. Each service checks the exact version at startup, so services of two of these releases cannot be started against the same database. Upgrades between them are not compatible with rolling updates.

### Upgrading to 1.1.8

BaSyx Go 1.1.8 expects database schema `v1.2.6`. Its patch adds the nullable column `claim_id` to `event_outbox`. Outbox workers of 1.1.8 use it to mark which worker may finish a delivery. Existing rows keep their retry schedule and start without a claim.

This upgrade is not compatible with rolling updates. 1.1.7 services do not start once the schema is `v1.2.6`, and 1.1.8 services do not start before it. Upgrade in this order:

1. Review access rules before upgrading; see [Policy Review for 1.1.8](security.md#policy-review-for-118). The standalone AAS, Submodel, and Concept Description Repositories now serve `GET /serialization`. Without ABAC, each of them exports every AAS and Submodel whose identifier the caller knows and every Concept Description they reference, so enable ABAC on Repositories that callers can reach or block `/serialization` at the ingress; see [Environment Import and Export](security.md#environment-import-and-export).
2. Stop all BaSyx services that share the database. In Kubernetes, scale every BaSyx deployment to zero.
3. Take a restorable backup of the database.
4. Run the 1.1.8 Configuration Service and wait until it exits successfully.
5. If you use the [`amqpoutbox` command](eventing.md#recover-pending-amqp-deliveries), build it from the 1.1.8 source and grant its database role the columns listed there. The command first ships with 1.1.8. A binary built from an earlier `main` revision does not respect claims and must be rebuilt.
6. Start the 1.1.8 services.

The patch needs a brief exclusive lock on `event_outbox` and waits at most five seconds to acquire it. If it cannot get the lock, it fails and leaves the schema state `dirty`. Stop the transactions that hold the table and run the Configuration Service again. Rollback after a successful upgrade requires restoring the backup.

From 1.1.6, the 1.1.8 Configuration Service applies `v1.2.5` and `v1.2.6` in one run, each in its own transaction. Follow the steps above, and also read [Upgrading to 1.1.7](#upgrading-to-117) to size the maintenance window and handle stopped patches. If the `v1.2.6` patch fails, the schema stays at `v1.2.5` with state `dirty`, and a second run applies only `v1.2.6`.

BaSyx Go 1.1.8 adds `general.delegation` to choose the `Authorization` header of delegated Operation calls. Without it, services keep forwarding the caller's header; see [Delegated Call Authentication](../submodel_repository/operations.md#delegated-call-authentication).

`GET /serialization` without `Accept`, or with `*/*`, now returns `application/aas+zip` instead of `application/aasx+xml`. The package content is unchanged. Clients that check the response `Content-Type` or need the old type should send `Accept: application/aasx+xml`; see [Export Selected Data](../aas_environment/usage.md#export-selected-data).

### Upgrading to 1.1.7

BaSyx Go 1.1.7 expects database schema `v1.2.5`. Its patch changes the `last_update`, `min_interval`, and `max_interval` columns of `basic_event_element` from `TIMESTAMPTZ` and `INTERVAL` to text, so BasicEventElement `lastUpdate`, `minInterval`, and `maxInterval` are returned as submitted.

This upgrade is not compatible with rolling updates. The patch rewrites `basic_event_element` under an exclusive lock in one transaction, and 1.1.7 services do not start before the schema is `v1.2.5`. Upgrade in this order:

1. Stop all BaSyx services that share the database. In Kubernetes, scale every BaSyx deployment to zero.
2. Take a restorable backup of the database.
3. Run the 1.1.7 Configuration Service and wait until it exits successfully.
4. Start the 1.1.7 services.

The patch waits at most five seconds for the lock and then runs without a statement timeout. Rehearse it on a copy of the database when the table is large. Existing intervals are rewritten as `xs:duration` in normalized form, for example `PT90M` becomes `PT1H30M`, and a negative interval gets one leading minus sign. Existing timestamps are written in UTC with a `+00:00` offset. A legacy interval with mixed signs or an infinite interval stops the patch with `BASYXCFG-DURATION-CONFLICT`, the row ID, and the column. Correct that value and run the Configuration Service again. A custom view that uses one of the three columns also stops the patch, because PostgreSQL does not change the type of a column a view depends on. A stopped patch leaves the schema `dirty` at `v1.2.4`. Precision that the legacy columns already discarded cannot be restored. See the [database developer notes](https://github.com/eclipse-basyx/basyx-go-components/blob/v1.1.8/docu/developer/database/README.md#v125-basiceventelement-attribute-migration).

From 1.1.7 on, the Configuration Service marks the schema `dirty` before it starts a patch. A patch that is interrupted, for example by a lost database connection or a stopped container, leaves the previous version marked `dirty`, and services refuse to start until a later run succeeds; see [Dirty Schema State](../configuration_service/operations.md#dirty-schema-state).

### Upgrading to 1.1.6

BaSyx Go 1.1.6 expects database schema `v1.2.4`. Its patch copies the `xs:time`, `xs:date`, and `xs:dateTime` values of Properties and Range bounds from legacy typed columns into the text columns and then drops nine legacy columns of `property_element` and `range_element` in the same transaction.

This upgrade is not compatible with rolling updates. Services of an earlier release fail on Submodel Element reads and writes once the columns are dropped, and 1.1.6 services do not start before the schema is `v1.2.4`. Upgrade in this order:

1. Stop all BaSyx services that share the database. In Kubernetes, scale every BaSyx deployment to zero.
2. Take a restorable backup of the database.
3. Run the 1.1.6 Configuration Service and wait until it exits successfully.
4. Start the 1.1.6 services.

The patch holds exclusive locks on `property_element` and `range_element` for the whole backfill and waits at most five seconds to acquire them. Rehearse the upgrade on a copy of the database to size the maintenance window. Review custom queries, views, indexes, and constraints that use the legacy columns; a view that depends on them stops the patch. The patch also stops if a value has conflicting stored representations and reports the first affected row ID. A failed patch rolls back its changes and leaves the schema state `dirty`; see [Dirty Schema State](../configuration_service/operations.md#dirty-schema-state). Rollback after a successful upgrade requires restoring the backup.

After the upgrade, values stored by earlier versions are returned as follows. `xs:time` and `xs:date` values keep their previous text. `xs:dateTime` values are returned in UTC with a `+00:00` offset; deployments whose PostgreSQL session time zone was not UTC previously returned them with that offset. Offsets and sub-microsecond precision that earlier versions already discarded cannot be restored. Values written by 1.1.6 are returned as submitted; see [ValueOnly Types and Validation](representations.md#valueonly-types-and-validation). The [database developer notes](https://github.com/eclipse-basyx/basyx-go-components/blob/v1.1.8/docu/developer/database/README.md#v124-temporal-value-migration) contain queries that list all conflicting rows.

Version 1.1.6 also changes how query conditions and ABAC rules evaluate dates, times, numbers, hex values, and string operators. Review access rules before upgrading; see [Policy Review for 1.1.6](security.md#policy-review-for-116).
