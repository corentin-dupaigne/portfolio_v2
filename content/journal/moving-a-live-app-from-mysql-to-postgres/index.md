---
title: Moving a Live App from MySQL to Postgres in Two Minutes
date: 2026-12-23
tag: postgres kubernetes gitops
---

[Pomopensource](https://pomopensource.corentindupaigne.com) is a pomodoro timer I run on a single-node k3s cluster. It is a Laravel app, and until this morning its data lived in a MySQL pod with no automated backup outside the server. If the VPS died, about 4,600 accounts and 40,000 focus sessions died with it.

I wanted backups that run without me. [CloudNativePG](https://cloudnative-pg.io) (CNPG) does that for Postgres, so the plan became: move the app to Postgres, and lose nothing on the way.

The site was offline for about two minutes. Most of the work was making sure those two minutes would be boring.

## Why CloudNativePG

CNPG is a Kubernetes operator. I declare a Postgres cluster in YAML, commit it, Argo CD applies it, and the operator does the rest.

```yaml
apiVersion: postgresql.cnpg.io/v1
kind: Cluster
metadata:
  name: pomopensource-db
spec:
  instances: 1
  imageName: ghcr.io/cloudnative-pg/postgresql:17-standard-trixie
  storage:
    size: 8Gi
  plugins:
    - name: barman-cloud.cloudnative-pg.io
      enabled: true
      isWALArchiver: true
      parameters:
        barmanObjectName: b2
```

The `plugins` block is the part I came for. Postgres writes every change to a log, the WAL (write-ahead log), before touching the actual tables. The Barman plugin ships that log to S3-compatible storage, Backblaze B2 in my case, on top of a full backup every night. To restore, Postgres starts from a full backup and replays the log, so I am not limited to last night's state.

## The strategy: stop, copy, start

There are ways to migrate with no downtime at all, such as writing to both databases and comparing them for a while. For an app of this size, that is a lot of new code whose only purpose is to be deleted, and it can introduce bugs of its own.

I chose the simple version:

1. Stop the app, so nobody can write.
2. Copy everything.
3. Start the app on Postgres.

MySQL is only ever read. Until the app reopens, going back costs nothing. After that, going back means losing whatever users saved in the meantime, so everything that can be tested has to be tested before.

## Copying the data

I wrote the copy as a Laravel command rather than using a generic migration tool. The app's own migrations already create the right tables in Postgres, so only the rows have to move. The command:

- refuses to start if Postgres already has rows, or if the columns differ between the two databases
- copies 13 tables in batches of 500, keeping the IDs
- reads each batch back and compares every value with MySQL
- does all of it in one transaction, so Postgres ends up with everything or nothing

One step is easy to forget. Rows inserted with explicit IDs do not move Postgres's sequences, the counters that generate the next ID. Without a fix, the copy looks perfect and then the first sign-up fails, because it is given ID 1.

```sql
SELECT setval(
  pg_get_serial_sequence('users', 'id'),
  (SELECT max(id) FROM users)
);
```

It ran as a one-time Kubernetes Job, and the Helm chart refuses to render that Job unless the app has 0 replicas. I would rather have the chart enforce it than have to remember it.

## What differs between the two

The app's tests passed on Postgres without a change. What needed attention was mostly what they didn't cover.

**Upper and lower case.** With its default collations, MySQL considers `Me@x.com` and `me@x.com` equal. Postgres does not, so someone typing their email with a capital letter could no longer sign in. The app now lowercases it first.

**Decimal numbers.** Casting a float to a string in PHP keeps 14 significant digits by default. A value could lose its last digits between the two databases. The row-by-row comparison is there for exactly this kind of problem.

**Integer division.** `5 / 2` is `2.5` in MySQL and `2` in Postgres. No error, just a wrong number. This one mattered for my Grafana dashboard, which queries the database directly: 28 of its 44 queries had to be rewritten.

For the dashboard, reading the new SQL carefully was not enough. I loaded a production dump into both databases, ran every query on each through the same Grafana version over four time ranges, and compared the 176 results.

## Rehearsing

A backup is only proven once it has been restored. So before the switch, I loaded a copy of the real data into a temporary CNPG cluster, backed it up to B2, added one more row, and deleted the cluster. Then I rebuilt it from B2 alone. Every table was identical, and the row written *after* the backup was there too, which proves that the WAL archiving works.

I also ran the app on both databases and compared 783 responses (stats, calendars, projects, settings) for a sample of accounts. No difference.

## The switch

Everything goes through Git, so the switch was three pull requests prepared in advance: replicas to 0, run the copy, start on Postgres.

| Time (UTC) | Step |
|---|---|
| 09:05:33 | First pull request merged, the app stops |
| 09:05:56 | Final MySQL dump, sent to B2 |
| 09:06:39 | Copy finished, every row identical |
| 09:07:43 | App back online, on Postgres |

Within three minutes, six new focus sessions had been saved.

## What I missed

Then I switched the dashboard, and every single panel failed:

```plain
permission denied for database "pomopensource"
```

By default, Postgres lets any user connect to any database. The one CNPG had created did not, and only its owner could connect. My read-only `grafana` user had the right to read its columns, but not to open a connection. The fix was one line:

```sql
GRANT CONNECT ON DATABASE pomopensource TO grafana;
```

I had tested those 44 queries thoroughly, but against a plain Postgres container, not one created by CNPG. The queries were right and the environment was wrong. The restore rehearsal used a real CNPG cluster, and connecting as `grafana` there would have caught it.

## What I keep from it

- **Compare, don't inspect.** Running both versions on the same data and comparing the results finds the differences you didn't think of.
- **Rehearse on the real thing.** The only failure of the day came from the one place where my test setup was not the same as production.
- **Make the dangerous step impossible to get wrong.** One transaction, a refusal to run twice, a chart that won't render while the app is up.

MySQL is still there, unused, for two more weeks. Then I get to delete it.
