# 🐘 AWS PostgreSQL Lab – Database Install, Backup & Restore

In this lab, I learned how to install and manage a PostgreSQL database on AWS EC2 instances, create databases and tables, perform logical backups with `pg_dump`, restore databases onto another server, automate backups using Bash scripts and Cron jobs, and deeply understand how PostgreSQL actually works internally. 

---

# 📋 Lab Overview

## 🎯 Goal:

* Launch two EC2 instances (source + target database servers)
* Install and initialize PostgreSQL
* Understand PostgreSQL architecture and database engines
* Create databases, tables, and insert data
* Perform logical backups using `pg_dump`
* Upload backups to Amazon S3
* Restore backups onto another server
* Automate backups using Bash + Cron
* Understand IAM Roles, temporary credentials, and S3 access
* Learn where database data actually lives internally

---

# 📚 Learning Outcomes

By the end of this lab, I understood how to:

* Differentiate between a database engine and a DBMS
* Use PostgreSQL utilities like `psql`, `pg_dump`, and `createdb`
* Understand Linux shell vs PostgreSQL client layers
* Initialize a PostgreSQL database cluster correctly
* Manage PostgreSQL services with `systemctl`
* Create and restore logical SQL backups
* Use IAM Roles securely instead of hardcoded AWS keys
* Upload/download files using AWS CLI + S3
* Automate backups using Bash scripts and Cron jobs
* Understand PostgreSQL internal architecture at a first-principles level

---

# 🛠 Step-by-Step Journey

---

# Step 1: Understand Database Engines vs DBMS

## 💡 Key Concept

A **database engine** is the internal software responsible for:

* storing data
* retrieving data
* processing queries
* managing memory and disk operations

A **DBMS (Database Management System)** is the full product users interact with.

## 🧠 Example

| Layer               | Example                    |
| ------------------- | -------------------------- |
| Database Engine     | Internal PostgreSQL engine |
| DBMS                | PostgreSQL                 |
| Other DBMS Examples | MySQL, MongoDB             |

## 🧠 Mental Model

A DBMS is like the **entire car**.

The engine is just the **internal mechanism** making it move.



---

# Step 2: Understand PostgreSQL Utilities

## PostgreSQL Utilities Used

| Utility    | Purpose                        |
| ---------- | ------------------------------ |
| `psql`     | PostgreSQL command-line client |
| `pg_dump`  | Creates logical SQL backups    |
| `createdb` | Creates databases              |
| `AWS CLI`  | Uploads backups to S3          |

## 💡 Important Distinction

### Linux Shell

* Understands Linux commands

### `psql`

* Understands SQL commands

## ❌ Wrong

```bash
SELECT * FROM users;
```

(run directly in Linux shell)

## ✅ Correct

```bash
psql
SELECT * FROM users;
```



---

# Step 3: Launch Two EC2 Instances

Two EC2 servers were created:

| Server    | Purpose                    |
| --------- | -------------------------- |
| db-source | Original PostgreSQL server |
| db-target | Restore destination server |

Security group allowed:

* SSH (22)
* PostgreSQL (5432)

Both only from my IP.

## 💡 Key Networking Concept

| Layer    | Responsibility               |
| -------- | ---------------------------- |
| IP       | Routing between machines     |
| TCP Port | Specific application/service |

## 🧠 Mental Model

IP = apartment building address
Port = apartment number



---

# Step 4: Connect to EC2

```bash
chmod 400 labec2.pem
ssh -i "labec2.pem" ec2-user@<public-ip>
```

## 💡 What `chmod 400` Means

| Permission | Meaning    |
| ---------- | ---------- |
| 4          | Read       |
| 0          | No write   |
| 0          | No execute |

Only the owner can read the private key.



---

# Step 5: Install PostgreSQL

```bash
sudo yum install postgresql15-server -y
```

Installed PostgreSQL on both EC2 instances.



---

# Step 6: Initialize PostgreSQL

```bash
sudo postgresql-setup --initdb
```

## 💡 Critical Concept

Installing PostgreSQL ≠ usable database

You must initialize the database cluster first.

## 🧠 Mental Model

Installing PostgreSQL:

* buying IKEA furniture

`initdb`:

* actually assembling it

## What `initdb` Creates

* data directories
* system catalogs
* WAL structures
* authentication configs
* PostgreSQL internal metadata

Without this:

* PostgreSQL service cannot start



---

# Step 7: Start and Enable PostgreSQL

```bash
sudo systemctl start postgresql
sudo systemctl enable postgresql
```

Check status:

```bash
sudo systemctl status postgresql
```

## 💡 Key Difference

| Command | Purpose                     |
| ------- | --------------------------- |
| start   | Start now                   |
| enable  | Start automatically on boot |



---

# Step 8: Understand PostgreSQL Users

Switch to PostgreSQL Linux user:

```bash
sudo -i -u postgres
```

## 💡 Important

The PostgreSQL service runs as its own dedicated Linux user:

* `postgres`

NOT as root.

## Why?

Security isolation.

If PostgreSQL becomes compromised:

* attacker should NOT gain full root access.

## 🧠 Principle

Least privilege.



---

# Step 9: Open PostgreSQL CLI

```bash
psql
```

## ❌ Initial Error

```bash
FATAL: role "root" does not exist
```

## Why?

`psql` tries to authenticate using the current Linux username.

After switching to:

```bash
sudo -i -u postgres
```

the connection worked successfully.



---

# Step 10: Create Database & Tables

## Create Database

```sql
CREATE DATABASE company;
```

## Switch Database

```sql
\c company
```

## Create Table

```sql
CREATE TABLE employees (
    id SERIAL PRIMARY KEY,
    name TEXT,
    role TEXT
);
```

## 💡 Key Concepts

| Concept     | Meaning              |
| ----------- | -------------------- |
| SERIAL      | Auto-increment IDs   |
| PRIMARY KEY | Unique + non-null    |
| TEXT        | Flexible string type |

## 🧠 Why Primary Keys Matter

Two employees can share the same name.

Primary keys uniquely identify rows.



---

# Step 11: Insert Data

```sql
INSERT INTO employees (name, role)
VALUES
('Ali', 'Engineer'),
('Sarah', 'Manager'),
('John', 'Analyst');
```

## Validate

```sql
SELECT * FROM employees;
```

## 💡 Important

The `id` column auto-generated values because of:

```sql
SERIAL
```

NOT because of:

```sql
PRIMARY KEY
```



---

# Step 12: Create Logical Backup

```bash
pg_dump company > company_backup.sql
```

## 💡 Key Concept

This creates a **logical backup**:

* SQL instructions
* NOT raw database files

## 🧠 Mental Model

Logical backup:

* blueprint + instructions

Raw DB files:

* random engine parts from a running car

## Why Logical Dumps Are Safer

Raw PostgreSQL files depend on:

* storage engine state
* WAL consistency
* exact PostgreSQL versions
* filesystem synchronization

Logical dumps are portable.



---

# Step 13: Understand IAM Roles

Initially:

```bash
aws s3 ls
```

returned:

```bash
Unable to locate credentials
```

## 💡 Important Discovery

Being on EC2 does NOT automatically authenticate AWS CLI.

You need:

* AWS credentials
  OR
* IAM Role

---

# Step 14: Create IAM Role for EC2

Created:

* EC2 IAM Role
* Attached `AmazonS3FullAccess` policy

Attached role to:

* db-source
* db-target

## 💡 Critical Concept

IAM Role:

* identity with permissions

Temporary credentials are automatically retrieved from:

* EC2 Metadata Service

## 🧠 Why Safer Than Access Keys?

| IAM Role           | Hardcoded Keys      |
| ------------------ | ------------------- |
| Temporary          | Long-term           |
| Auto-rotated       | Static              |
| Lower blast radius | Dangerous if leaked |



---

# Step 15: Create S3 Bucket

Created bucket:

```text
postgresqlforbackup
```

## 💡 Important

S3 bucket names are:

* globally unique
* lowercase
* DNS compatible

## Why?

Buckets become part of URLs:

```text
https://bucket-name.s3.amazonaws.com
```



---

# Step 16: Upload Backup to S3

```bash
aws s3 cp company_backup.sql s3://postgresqlforbackup/
```

## 💡 Important

The object is automatically created during upload.

You do NOT manually create S3 objects first.



---

# Step 17: Download Backup on Target Server

```bash
aws s3 cp s3://postgresqlforbackup/company_backup.sql .
```

## ❌ Initial Error

```bash
404 HeadObject operation
```

## Cause

Bucket name typo.



---

# Step 18: Restore Database

## Create Empty DB

```bash
createdb company
```

## Restore

```bash
psql company < company_backup.sql
```

## 💡 Key Concept

Restore process:

* executes SQL instructions
* rebuilds database logically

NOT copying raw DB files.



---

# Step 19: Validate Restore

```sql
SELECT * FROM employees;
```

Successfully restored:

* Ali
* Sarah
* John

with all roles intact.



---

# Step 20: Automate Backups with Bash

Created script:

```bash
vi backup.sh
```

## Script

```bash
#!/bin/bash

pg_dump company > company_$(date +%F).sql
```

## 💡 Important Concepts

### Shebang

```bash
#!/bin/bash
```

Defines interpreter.

### `$(...)`

Command substitution.

### `%F`

Date format:

```text
YYYY-MM-DD
```



---

# Step 21: Make Script Executable

```bash
chmod +x backup.sh
```

Run:

```bash
./backup.sh
```

Generated:

```text
company_2026-05-06.sql
```

## 💡 Why `./`?

Linux does NOT search the current directory automatically for executables.



---

# Step 22: Configure Cron Job

Installed cron:

```bash
sudo yum install cronie -y
```

Enable/start:

```bash
sudo systemctl enable crond
sudo systemctl start crond
```

Edit cron:

```bash
crontab -e
```

Schedule backup daily at 2AM:

```bash
0 2 * * * /home/ec2-user/backup.sh
```

## 🧠 Cron Format

| Position | Meaning      |
| -------- | ------------ |
| 1        | Minute       |
| 2        | Hour         |
| 3        | Day of Month |
| 4        | Month        |
| 5        | Day of Week  |

## Verify

```bash
crontab -l
```



---

# Step 23: Understand Linux Users & File Access

## 💡 Important

Different Linux users:

* have separate home directories
* separate shell environments
* separate file ownership

## Root User

Can typically access:

* all user files
* system files
* service directories

## 🧠 Principle

Linux permissions isolate users by default.



---

# Step 24: Key Failure Scenarios

## What Happens If Port 5432 Is Closed?

* PostgreSQL still runs locally
* Remote clients cannot connect

---

## What Happens If Backup File Is Corrupted?

* Restore may fail
* Must restore from a valid backup

---

## What Happens If Restore Partially Fails?

Possible causes:

* incomplete backup
* interrupted restore
* incompatible SQL
* broken dependencies

---

## Where Does PostgreSQL Data Actually Live?

Inside:

* PostgreSQL data directories
* on the server filesystem

Managed internally by:

* PostgreSQL engine



---

# ✅ Key Commands Summary

| Task                | Command                              |
| ------------------- | ------------------------------------ |
| Install PostgreSQL  | `yum install postgresql15-server -y` |
| Initialize DB       | `postgresql-setup --initdb`          |
| Start PostgreSQL    | `systemctl start postgresql`         |
| Enable PostgreSQL   | `systemctl enable postgresql`        |
| Open PostgreSQL CLI | `psql`                               |
| Create DB           | `createdb company`                   |
| Create backup       | `pg_dump company > backup.sql`       |
| Restore backup      | `psql company < backup.sql`          |
| Upload to S3        | `aws s3 cp file s3://bucket/`        |
| Download from S3    | `aws s3 cp s3://bucket/file .`       |
| Make executable     | `chmod +x script.sh`                 |
| Run script          | `./script.sh`                        |
| Edit cron           | `crontab -e`                         |
| View cron jobs      | `crontab -l`                         |

---

# 💡 Notes / Tips

* Installing PostgreSQL is NOT enough — you must initialize it
* `psql` is just a client, not the database engine
* Logical dumps are safer and more portable than raw DB file copies
* IAM Roles are safer than hardcoded AWS keys
* EC2 does NOT automatically authenticate AWS CLI
* S3 buckets are globally unique because they become DNS names
* Cron jobs are user-specific schedules
* Linux users have isolated environments by default
* Root can typically access everything on the machine
* PostgreSQL service running ≠ network access working
* Always clean up AWS resources after labs to avoid unnecessary costs
