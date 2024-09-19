
Here’s how I resolve each aspect for MySQL and PostgreSQL:

# 1. Infrastructure as Code (IaC)
Using tools like Terraform or AWS CloudFormation to manage the database infrastructure.
> 
Example with Terraform:
> 
==> **see TS files into the CODE section**
- deploys an EC2 instance with MySQL client and Aurora RDS MySQL instance on AWS

- and Glue process to ingest data from Aurora RDS MySQL in DynamoDB table using a bucket  (PENDING...)

Deploy the Database:
1. terraform init
1. terraform plan
1. terraform apply -auto-approve 

# 2. Maintenance
## Routine Tasks:

## Backups: 
Automate regular backups using tools like pg_dump, mydumper or cloud-native solutions (e.g., AWS RDS snapshots).

### MySQL
mysqldump -uroot -p --single-transaction --triggers --routines --events > my-bck.dmp
mydumper -h endpoint.rds.amazonaws.com -P 3306 -u root -p -c -t 8 -l 18900 -r 100000 --regex '^('live_ar*')'  -G -v 3 -R -E -o /data_temp/live_ar_ene2024 > /home/jalvarezq/live_ar_ene2024-dump.log 2>&1

### PostgreSQL
**pg_dump** is a utility for backing up a PostgreSQL database. It makes consistent backups even if the database is being used concurrently.
> 
Example:
> pg_dump -h server.db.com -U postgres -p 5432 -d database-name -v -Fp -b -f "/Users/jalvarezq/pg_dump_backup_staging.dmp"

**pg_dumpall** is a utility for writing out (“dumping”) all PostgreSQL databases of a cluster into one script file. 
> 
Example:
> pg_dumpall -U postgres -p 5432 -h server.db.com --database=database-name --file="/home/jalvarezq/pg_dumpall_backup_prod.dmp"

**pg_basebackup** makes an exact copy of the database cluster's files, including the WAL files needed for point-in-time recovery.
> 
Example:
> pg_basebackup -D /target_dir -h master.example.com --checkpoint=fast --xlog-method=stream -R
> 
--Full backup
> pg_basebackup -P -v -Fp -D /var/lib/pgsql/10/backups --label=PG_FULL_DEV_01

**pgBackRest** is a reliable backup and restore solution for PostgreSQL that seamlessly scales up to the largest databases and workloads.
> 
Example:
> pgbackrest --stanza=pgbacksand --type=full --log-level-stderr=info backup

## Performance Tuning: 
Monitor slow queries and optimize them by adjusting indexes, query structure, or database parameters.
> 
Examples:

* CLUSTER, VACUUM FULL (requires an exclusive lock)
* CREATE INDEX, REINDEX
* PARTITIONING

-- Using 'pg_repack' extension to Rebuild, Reorganize Online tables in PostgreSQL databases with minimal locks
>
Example:
>
pg_repack -p 5432 -h host -d dbtest --elevel=INFO -e --jobs=6 

-- TUNING in large tables:
* Increasing autovacuum frequency in large PostgreSQL tables
* Partitions introduce a more efficient method to handle bloat

> ALTER TABLE novell.workload_cost SET (autovacuum_vacuum_scale_factor = 0.0);

> ALTER TABLE novell.workload_cost SET (autovacuum_vacuum_threshold = 1000);

> ALTER TABLE novell.workload_cost set (autovacuum_vacuum_cost_limit = 500);

> ALTER TABLE novell.workload_cost set (autovacuum_vacuum_cost_delay = 10);

# 3. Observability
Monitoring:

Use Grafana or Datadog to monitor **PostgreSQL** / **MySQL** metrics (e.g., CPU usage, memory, I/O, slow queries).

**pgbadger** tool (PostgreSQL log analyzer with fully detailed reports and graphs)
Set up pgbadger to visualize metrics such as connections, query execution times, and disk usage.
> 
Example:
> 
--scheduled in crontab
> 
Example:
> 55 23  *   *   *   /usr/bin/pgbadger -q find /pgdata/patroni_cluster_sandbox/percona_v12/data/log/ -mmin -5 -name "postgresql*.log" -o /pgbackup/pgbadger/pg_errors-`date +\%F`.html -l /pgbackup/pgbadger/pgbadger_incremental_file.dat

# 4. Patching
Apply patches to your PostgreSQL instance using automated scripts or managed database services (e.g., AWS RDS).
> 
Example: Manual Patching:
> sudo apt-get update

> sudo apt-get install postgresql-14

# 5. Migrations
_Tools_: Use tools like **Flyway**, **Ora2Pg** or **Liquibase** to manage database schema changes or cloud-native solutions (e.g., AWS **DMS**).

### “pg_dump” and “pg_restore”
This method requires a complete downtime. 

### AWS Data Migration Service (DMS)
Minimal or almost zero downtime migration
> 
Example:
> PG v9.6 (or higher)   to   Aurora PG v12.7 (or higher)

### “pglogical” Extension
Minimal or zero downtime migration can be achieved
> 
Example:
>
-- Modify the postgresql.conf file on both the source and target 

> wal_level = logical

> max_replication_slots = 4

> max_wal_senders = 4

> listen_addresses = '*'

> max_worker_processes = 10

> CREATE EXTENSION pglogical;

Reboot in AWS console or by CLI:
> aws rds reboot-db-instance \
    --db-instance-identifier instance \
    --region aws-region

-- on source
> SELECT pg_create_logical_replication_slot('my_slot', 'pgoutput');

-- on target
> CREATE SUBSCRIPTION my_subscription
CONNECTION 'host=source_server_ip dbname=your_db user=replication_user password=password'
PUBLICATION my_publication
WITH (create_slot = false, enabled = true);

-- on source
> CREATE PUBLICATION my_publication FOR TABLE table1, table2;

> SELECT * FROM tab1;
INSERT INTO tab1 VALUES (100, 'cluster 1 and test in 2', 100);
SELECT pglogical.replication_set_add_all_tables('default', ARRAY['public']);
t

Monitoring logical replication lag
> SELECT * FROM pg_stat_subscription;

> SELECT * FROM pg_replication_slots;

> SELECT pid, usename, application_name, client_addr, state, sync_state,
       pg_wal_lsn_diff(sent_lsn, write_lsn) as write_lag,
       pg_wal_lsn_diff(sent_lsn, flush_lsn) as flush_lag, 
       pg_wal_lsn_diff(sent_lsn, replay_lsn) as replay_lag, 
       pg_wal_lsn_diff(sent_lsn, replay_lsn) as total_lag 
  FROM pg_stat_replication 
 WHERE usename='replication_user';


# 6. Fixes
Identify issues from logs or monitoring with DataDog (or similar tools).
>
examples:

> Using Amazon RDS Performance Insights for database performance tuning and monitoring

> sql> EXPLAIN ANALYZE SELECT * FROM users WHERE email = 'jaquintadba@gmail.com';

> $ ps -fea | grep postgres

> $ top -o mem

> $ ps aux --sort -pmem |more

> $ tail -100f /var/log/syslog

> $ tail -f /var/log/mysql/mysql.log

# 7. Ad-Hoc Custom Queries
Custom SQL queries are used for analysis, reporting, or troubleshooting. Here some useful queries:

### MySQL
-- database size
> SELECT table_schema "Data Base Name",
CONCAT(ROUND(SUM(data_length) / (1024*1024*1024),2),'G') DATA,
CONCAT(ROUND(SUM(index_length)/ (1024*1024*1024),2),'G') INDEXES,
CONCAT(ROUND((sum(data_length)+sum(index_length))/(1024*1024*1024), 2),'G') 'TOTAL SIZE',
SUM(TABLE_ROWS) AS DBRows
FROM information_schema.TABLES
GROUP BY table_schema 
ORDER BY table_schema;

-- Find blocking activity
> SELECT
  r.trx_id waiting_trx_id,
  r.trx_mysql_thread_id waiting_thread,
  r.trx_query waiting_query,
  b.trx_id blocking_trx_id,
  b.trx_mysql_thread_id blocking_thread,
  b.trx_query blocking_query
FROM       performance_schema.data_lock_waits w
INNER JOIN information_schema.innodb_trx b
  ON b.trx_id = w.blocking_engine_transaction_id
INNER JOIN information_schema.innodb_trx r
  ON r.trx_id = w.requesting_engine_transaction_id;

-- kill sessions by user and database
> select concat('CALL mysql.rds_kill( ',id,');') from information_schema.processlist where user='user' and DB='database';

### PostgreSQL
-- Find users who haven’t logged in within the last 6 months
> SELECT id, name, email
FROM users
WHERE last_login < NOW() - INTERVAL '6 months';

-- kill sessions
> SELECT procpid, current_query FROM pg_stat_activity;
SELECT pg_terminate_backend('10566');

-- Find blocking activity
> SELECT bl.pid AS blocked_pid,
     a.usename AS blocked_user,
     a.query AS blocked_statement
FROM  pg_catalog.pg_locks bl
JOIN pg_catalog.pg_stat_activity a  ON a.pid = bl.pid
WHERE NOT bl.granted;

-- database size
> SELECT oid, pg_database.datname, 
pg_size_pretty(pg_database_size(pg_database.datname)) AS size 
FROM pg_database;


# 8. Automation & Scripting
Use Bash, shell or Python(or other) scripts to automate routine tasks like backups, migrations, or maintenance jobs.
> 
Example with Linux shell script for Onprem and AWS database instances:
> 
==>  **see the following files into the CODE section**
>
_xtrabackup_install_centos6.sh_
>
Automatic Percona xtraBackup setup utility on servers with CentOs v6
>
_mysql_wms_resync.sh _
>
Check and fix the replication instance every 1min (from Aurora RDS MySQL to GCP MariaDB on VM)
>
_cloud-inventory.sh_
>
Automatic AWS/GCP Inventory (extract information from Cloud provider and build CSV files and upload into a bucket)
>

# 9. Security & Compliance
* Regularly update database instances with the latest security patches.
* Use encryption for data at rest and in transit.
* Implement role-based access control and audit logs to comply with security standards.
* Compliance with industry standards (PCI, GDPR, HIPAA).

# 10. Documentation
Document all procedures, including infrastructure setup, maintenance tasks, migration processes, and any custom scripts used.
>
Examples:
* Confluence application (or similar tools)
* In files with comments into the code and controlled/versioned in a repository (e.g., Github/GitLab)
