# PostgreSQL prerequisites for the THOR benign sampler

This is an opt-in runbook for the **source** DomainRadar database, not the
THOR loader's output database. It applies to an existing PostgreSQL data
directory as well as a fresh deployment. Do not put these steps in the
container's initialization directory or run them on container startup. If your
sampler already works, verify the existing configuration below; redeploying or
rebuilding its index is not necessary.

The sampler pages observations by `(last_seen, domain)` and looks up the
latest stored score for each domain. It only reads DomainRadar. A low score is
a selection criterion, not a confirmed benign label.

## 1. Provision a reader

As the database operator, connect to the DomainRadar database (called
`domainradar` in the examples). For a **new** dedicated role:

```sql
CREATE ROLE thor_benign_sampler NOLOGIN;
GRANT CONNECT ON DATABASE domainradar TO thor_benign_sampler;
GRANT USAGE ON SCHEMA public TO thor_benign_sampler;
GRANT SELECT (domain, last_seen) ON public.domains_input TO thor_benign_sampler;
GRANT SELECT (id, domain_name, aggregate_probability, last_update)
    ON public.domain TO thor_benign_sampler;
```

Do not grant role memberships, table-wide `SELECT`, or write privileges.
Check effective privileges too: a dedicated role still inherits grants to
`PUBLIC`. Set the password interactively via psql (`SET password_encryption =
'scram-sha-256';`, then `\password thor_benign_sampler`); store it through
the consuming deployment's secret management. Do not paste the password into
SQL, shell history, or this repository.

## 2. Restrict the connection

Use `SHOW hba_file;` in the running server to locate the active
[pg_hba.conf](https://www.postgresql.org/docs/16/auth-pg-hba-conf.html).
Make the change in the persistent configuration, not a container's writable
layer. Use the actual peer IP seen **by PostgreSQL** (the relay/NAT egress
address if applicable), not the client's address as seen by the relay. The
address here is from the documentation range and must be replaced:

```text
hostssl  domainradar  thor_benign_sampler  192.0.2.10/32  scram-sha-256
host     all          thor_benign_sampler  all            reject
```

Place the dedicated rules before any general matching TCP rules. Use the
`hostssl` form with a TLS-enabled database and server certificate
verification by the client (`sslmode=verify-full`). If the deployment has explicitly
approved a restricted private relay without PostgreSQL TLS, use
`hostnossl` for the first line instead and keep the peer restriction. SCRAM
authenticates the login; it does not encrypt query traffic. Do not expose this
listener through a broad firewall rule.

Check `pg_hba_file_rules` for parsing errors and ordering, reload with
`SELECT pg_reload_conf();`, then check the server logs and use a **new**
connection for validation. No database restart is needed.
Enable the dedicated role with `ALTER ROLE thor_benign_sampler LOGIN;`
only after the restriction and password are in place.

## 3. Check or build the keyset index

The sampler requires a valid, non-partial B-tree with leading keys
`(last_seen, domain)` on `public.domains_input`. Keep the existing unique
B-tree lookup of `public.domain.domain_name` in place for score lookup.

Inspect what is already present before creating an index:

```sql
SELECT indexrelid::regclass AS index_name, indisvalid, indisready,
       pg_get_indexdef(indexrelid) AS definition
FROM pg_index
WHERE indrelid IN ('public.domains_input'::regclass, 'public.domain'::regclass);
```

Only if no equivalent valid index exists, have the table owner run this as
a separate, operator-approved change, **outside a transaction block**:

```sql
CREATE INDEX CONCURRENTLY domains_input_thor_last_seen_domain_idx
    ON public.domains_input USING btree (last_seen, domain);
```

A [concurrent build](https://www.postgresql.org/docs/16/sql-createindex.html#SQL-CREATEINDEX-CONCURRENTLY)
allows normal writes but scans the table twice and uses disk, I/O and WAL.
Review available headroom and long-running transactions first; monitor
`pg_stat_progress_create_index` and database load. Recheck the definition
and both validity flags afterwards. An interrupted build can leave an invalid
index; inspect it and arrange cleanup/retry separately. Do not use
`IF NOT EXISTS` to mask an invalid or incompatible index with the same name.

## 4. Verify before enabling ingestion

- From the loader's actual network path, connect as the sampler and verify
  the expected role and peer with `SELECT current_user, inet_client_addr();`.
  Check the six column grants and absence of effective write grants using
  `has_column_privilege` and `has_table_privilege`, not by attempting a write
  against production.
- Run a bounded read-only sampler probe with statement timeout and inspect
  `EXPLAIN` for a representative page, including the score lookup. A
  successful `pg_isready` alone proves neither permissions nor the plan.
- If access needs to be withdrawn, stop the source and disable its dedicated
  login first; existing sessions are not terminated by `NOLOGIN`. Leave
  the index in place unless its removal is separately reviewed.
