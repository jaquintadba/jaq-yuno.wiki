
Here’s how I resolve each aspect for MySQL and PostgreSQL:

# 1. Infrastructure as Code (IaC)
Using tools like Terraform or AWS CloudFormation to manage the database infrastructure.
> 
Example with Terraform:
> 
**see TS files into the CODE section**
- deploys an EC2 instance with MySQL client and Aurora RDS MySQL instance on AWS
      **create database mydatabase**

- and Glue process to ingest data from Aurora RDS MySQL in DynamoDB table using a bucket (in progress..)

Deploy the Database:
1. terraform init
1. terraform plan
1. terraform apply -auto-approve 

# 2. Maintenance
Routine Tasks:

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
Example:
> 
CLUSTER, VACUUM FULL 
CREATE INDEX, REINDEX
PARTITIONING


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
Apply patches to your PostgreSQL instance using automated scripts or managed database services that support automatic patching (e.g., AWS RDS).
Test patches in a staging environment before applying them to production.
Example: Manual Patching:

# Update the package repository
> sudo apt-get update

# Upgrade PostgreSQL to the latest patch version
> sudo apt-get install postgresql-14

# 5. Migrations
_Tools_: Use tools like **Flyway**, **Ora2Pg** or **Liquibase** to manage database schema changes or cloud-native solutions (e.g., AWS **DMS**).

### “pg_dump” and “pg_restore”
This method requires a complete downtime. 

### AWS Data Migration Service (DMS)
minimal or almost zero downtime migration
> 
Example:
> PG v9.6 (or higher)   to   Aurora PG v12.7 (or higher)

### “pg_logical” Extension
Minimal or zero downtime migration can be achieved
> 
Example:
> PG v9.6 (or higher)   to   Aurora PG v12.7 (or higher)

PostgreSQL Migration using “pg_logical”


# 6. Fixes
Identify issues through logs or monitoring systems and address them promptly.
Example: If a specific query is causing performance issues, analyze the execution plan and optimize it.
Example: Analyze and Optimize a Query:


EXPLAIN ANALYZE 
SELECT * 
FROM users 
WHERE email = 'example@example.com';

# 7. Ad-Hoc Custom Queries
Sometimes, you’ll need to run custom SQL queries for analysis, reporting, or troubleshooting.

### MySQL
-- database size
SELECT table_schema "Data Base Name",
CONCAT(ROUND(SUM(data_length) / (1024*1024*1024),2),'G') DATA,
CONCAT(ROUND(SUM(index_length)/ (1024*1024*1024),2),'G') INDEXES,
CONCAT(ROUND((sum(data_length)+sum(index_length))/(1024*1024*1024), 2),'G') 'TOTAL SIZE',
SUM(TABLE_ROWS) AS DBRows
FROM information_schema.TABLES
GROUP BY table_schema 
ORDER BY table_schema;

-- Find blocking activity
SELECT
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
select concat('CALL mysql.rds_kill( ',id,');') from information_schema.processlist where user='user' and DB='database';

### PostgreSQL
-- Find users who haven’t logged in within the last 6 months
SELECT id, name, email
FROM users
WHERE last_login < NOW() - INTERVAL '6 months';

-- kill sessions
SELECT procpid, current_query FROM pg_stat_activity;
SELECT pg_terminate_backend('10566');

-- Find blocking activity
SELECT bl.pid AS blocked_pid,
     a.usename AS blocked_user,
     a.query AS blocked_statement
FROM  pg_catalog.pg_locks bl
JOIN pg_catalog.pg_stat_activity a  ON a.pid = bl.pid
WHERE NOT bl.granted;

-- database size
SELECT oid, pg_database.datname, 
pg_size_pretty(pg_database_size(pg_database.datname)) AS size 
FROM pg_database;


# 8. Automation & Scripting
Use Bash, shell or Python(or other) scripts to automate routine tasks like backups, migrations, or maintenance jobs.
> 
Example with Linux shell script for Onprem and AWS database instances:
> 
**see these files xtrabackup_install_centos6.sh, mysql_wms_resync.sh into the CODE section**

# 9. Security & Compliance
Regularly update your PostgreSQL version to include the latest security patches.
Use encryption for data at rest and in transit.
Implement role-based access control (RBAC) and audit logs to comply with security standards.

# 10. Documentation
Document all procedures, including infrastructure setup, maintenance tasks, migration processes, and any custom scripts used.
By following these steps and using the right tools, you can effectively manage PostgreSQL instances with an automated, scalable, and secure approach.
