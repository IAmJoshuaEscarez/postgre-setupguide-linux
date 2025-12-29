
# PostgreSQL + pgAdmin Setup on Ubuntu

This document summarizes the full installation and configuration steps for PostgreSQL and pgAdmin on Ubuntu, including troubleshooting and TCP connection setup.

## 1. Install PostgreSQL (APT)
```bash
sudo apt update
sudo apt install postgresql postgresql-contrib
````

## 2. Check PostgreSQL Cluster

```bash
pg_lsclusters
```

* Verify version, port, and status.
* By default, Ubuntu may assign **port 5433** if 5432 is unavailable.

## 3. Start PostgreSQL Cluster

```bash
sudo pg_ctlcluster 16 main start
```

* Replace `16` with your PostgreSQL version.

## 4. Set Password for `postgres` User

```bash
sudo -u postgres psql
```

Inside `psql`:

```sql
ALTER USER postgres WITH PASSWORD 'password';
\q
```

## 5. Enable TCP/IP Connections

* Edit PostgreSQL config:

```bash
sudo nano /etc/postgresql/16/main/postgresql.conf
```

* Ensure:

```
listen_addresses = '*'
port = 5433  # Use the port assigned or change to 5432
```

* Save and restart:

```bash
sudo pg_ctlcluster 16 main restart
```

## 6. Configure Authentication (`pg_hba.conf`)

```bash
sudo nano /etc/postgresql/16/main/pg_hba.conf
```

* Make sure the following rules exist for TCP/IP:

```
host    all     all     127.0.0.1/32    scram-sha-256
host    all     all     ::1/128         scram-sha-256
```

* Save and restart cluster:

```bash
sudo pg_ctlcluster 16 main restart
```

## 7. Test TCP Connection

```bash
psql -h localhost -U postgres -p 5433
```

* Enter the password you set (`password`).
* If successful → PostgreSQL is ready for pgAdmin or apps.

## 8. Install pgAdmin 4 (Official GUI)

```bash
sudo snap install pgadmin4
```

* Launch pgAdmin 4 from Applications.
* Set **Master Password** on first launch.
* Register server:

  * Host: `localhost`
  * Port: `5433`
  * Username: `postgres`
  * Password: `password`
* Test connection → should succeed.

## 9. Notes / Troubleshooting

* If `connection refused` → check `pg_lsclusters` for port and status.
* Snap PostgreSQL may conflict with APT PostgreSQL → remove Snap if installed:

```bash
sudo snap remove postgresql
```

* Always restart cluster after config changes:

```bash
sudo pg_ctlcluster <version> main restart
```

---

This setup ensures:

* TCP/IP connections work for pgAdmin or scripts
* Local and remote access via `localhost`
* Secure password authentication enabled


