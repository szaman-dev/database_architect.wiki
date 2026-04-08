# 📦 RMAN Backup Configuration to Custom Directory (/u02)

## 🎯 Objective

Configure Oracle RMAN to store database backups in a custom directory (`/u02/rman_backup`) instead of the default location.

---

## 🧱 Environment Details

* Oracle Version: 19c
* OS: Linux
* User: oracle

---

## 📁 Step 1: Create Backup Directory

```bash
mkdir -p /u02/rman_backup
```

---

## 🔐 Step 2: Set Proper Permissions

```bash
chown -R oracle:oinstall /u02/rman_backup
chmod -R 775 /u02/rman_backup
```

> ⚠️ Note: Root privileges are required to change ownership.

---

## 🔧 Step 3: Connect to RMAN

```bash
rman target /
```

---

## ⚙️ Step 4: Configure Permanent Backup Location

```sql
CONFIGURE CHANNEL DEVICE TYPE DISK 
FORMAT '/u02/rman_backup/db_%U.bkp';
```

---

## 🔍 Step 5: Verify Configuration

```sql
SHOW ALL;
```

Expected Output:

```
CONFIGURE CHANNEL DEVICE TYPE DISK FORMAT '/u02/rman_backup/db_%U.bkp';
```

---

## ⚠️ Step 6: Enable ARCHIVELOG Mode (Required for Online Backup)

```sql
SQL> shutdown immediate;
SQL> startup mount;
SQL> alter database archivelog;
SQL> alter database open;
```

Verify:

```sql
SQL> archive log list;
```

Expected:

```
Database log mode       Archive Mode
```

---

## 💾 Step 7: Take RMAN Backup

```sql
BACKUP DATABASE PLUS ARCHIVELOG;
```

---

## 📂 Step 8: Verify Backup Files in OS

```bash
ls -l /u02/rman_backup
```

Expected:

* Backup pieces (`db_*.bkp`)
* Archive log backups

---

## 🧠 Key Concepts

* `%U` → Generates unique backup file names
* ARCHIVELOG mode → Required for hot (online) backup
* `CONFIGURE CHANNEL` → Sets permanent backup location

---

## ❌ Common Errors

### 1. NOARCHIVELOG Mode Error

```
RMAN-06149: cannot BACKUP DATABASE in NOARCHIVELOG mode
```

✔ Solution: Enable ARCHIVELOG mode

---

### 2. Permission Denied Error

```
Operation not permitted
```

✔ Solution: Use root user to set ownership

---

### 3. Wrong RMAN Syntax

```
backup database with archivelog;
```

✔ Correct:

```
backup database plus archivelog;
```

---

## ✅ Final Outcome

* RMAN backup successfully stored in `/u02/rman_backup`
* Permanent configuration applied
* Database backed up using ARCHIVELOG mode

---

## 📸 Screenshots




<img width="1838" height="1048" alt="Screenshot from 2026-04-08 23-32-31" src="https://github.com/user-attachments/assets/7c7df7bd-8c2b-476a-84c0-13b4f9c58269" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-08 23-42-17" src="https://github.com/user-attachments/assets/fe4643b7-4129-4a92-aaaf-319c23b34d77" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-08 23-45-54" src="https://github.com/user-attachments/assets/2df2f55f-3de8-422e-a49e-8a08fa320503" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-08 23-46-24" src="https://github.com/user-attachments/assets/814efac3-6198-4556-ad4f-83d5eb224432" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-08 23-58-02" src="https://github.com/user-attachments/assets/d9845883-9ad9-4191-86d2-01d41a1a49e3" />


<img width="1838" height="1048" alt="Screenshot from 2026-04-08 23-59-31" src="https://github.com/user-attachments/assets/ca80ae35-90c5-48f0-955e-f816b5b9fd77" />


---
