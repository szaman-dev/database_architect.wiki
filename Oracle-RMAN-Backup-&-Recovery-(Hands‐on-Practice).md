# RMAN Backup & Recovery Practice (My Hands-on)

## 🔹 Setup

I set the environment and started the database:

```bash
. oraenv
```

```sql
sqlplus / as sysdba
startup
```

---

## 🔹 Enabled Archivelog Mode

Initially database was not in archivelog mode.

Tried:

```sql
alter database archivelog;
```

Got error:

```
ORA-01126: database must be mounted
```

Then I fixed it:

```sql
shutdown immediate;
startup mount;
alter database archivelog;
alter database open;
```

---

## 🔹 Took Backup

```rman
backup database plus archivelog;
```

This created:

* Datafile backup
* Archivelog backup
* Controlfile autobackup

---

## 🔹 Simulated Failure

To test recovery, I deleted all files:

```bash
rm -rf /u01/app/oracle/oradata/JHILAM/*
```

After this database was completely down.

---

## 🔹 Controlfile Restore

Tried:

```rman
restore controlfile from autobackup;
```

Got error:

```
RMAN-06495: must specify DBID
```

Then I used DBID:

```rman
set dbid 719911120;
restore controlfile from autobackup;
```

Controlfile restored successfully.

---

## 🔹 Mount Database

```sql
alter database mount;
```

---

## 🔹 Restore Database

```rman
restore database;
```

Datafiles restored from backup.

---

## 🔹 Recovery Issue

While running:

```rman
recover database;
```

Got error:

```
RMAN-06054: missing archived log sequence 30
```

This means archivelog was missing.

---

## 🔹 Solution (Incomplete Recovery)

```rman
recover database until cancel;
```

Then:

```
CANCEL
```

---

## 🔹 Final Step

```rman
alter database open resetlogs;
```

Database opened successfully.

---

## 🔥 What I Learned

* Archivelog mode is required for recovery
* Controlfile restore needs DBID
* Missing archivelog → incomplete recovery
* RESETLOGS is mandatory after incomplete recovery

---

## ❌ Mistakes I Made

* Tried wrong commands in SQL*Plus (like `alertlog list`)
* Forgot DBID during controlfile restore
* Backup didn’t include all archivelogs

---

## 💡 Conclusion

This was a full disaster recovery simulation:

* Deleted database files
* Restored from backup
* Faced real errors
* Fixed them step by step

This gave me real confidence in RMAN recovery.

<img width="1838" height="1048" alt="Screenshot from 2026-03-27 22-09-29" src="https://github.com/user-attachments/assets/429da986-c21c-42be-b8fa-f9ad1efd24a4" />



