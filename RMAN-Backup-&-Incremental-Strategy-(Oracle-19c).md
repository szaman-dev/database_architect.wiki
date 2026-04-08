# 📦 RMAN Backup & Incremental Strategy (Oracle 19c)

## 🎯 Objective
Configure and perform RMAN backups including Level 0, Level 1 incremental, compressed backup, tagged backup, monitoring, and deletion.

## 🧱 Environment Details
- Oracle Version: 19c  
- OS: Linux  
- User: oracle  
- Database: HORSE  
- Backup Location: /u01/app/oracle/fast_recovery_area  

## 🔄 Step 1: Set Environment
```bash
. oraenv
```
Select ORACLE_SID = HORSE  

## 🚀 Step 2: Start Database
```sql
sqlplus / as sysdba
startup;
```

## 📌 Step 3: Verify ARCHIVELOG Mode
```sql
archive log list;
```
Ensure:
- Archive Mode: Enabled  
- Automatic archival: ON  

## 💾 Step 4: Level 0 Backup (Base Backup)
```sql
rman target /
backup incremental level 0 database;
```
Full database backup (CDB + PDB) and base for incremental backups  

## 📊 Step 5: Verify Backup
```sql
list backup;
```
Displays backup sets, datafiles, and location  

## 🔁 Step 6: Level 1 Incremental Backup (Cumulative)
```sql
backup incremental level 1 cumulative database;
```
Backs up changes since last Level 0 and skips unchanged files  

## ⚡ Step 7: Compressed Backup
```sql
backup as compressed backupset incremental level 1 database;
```
Reduces storage usage but uses more CPU  

## 🏷️ Step 8: Tagged Backup
```sql
backup incremental level 1 database tag 'LEVEL_1';
```
Assigns custom tag for easy identification  

## 📈 Step 9: Monitor Backup
```sql
SELECT status,
       TO_CHAR(start_time,'dd-mm-yyyy hh24:mi:ss'),
       TO_CHAR(end_time,'dd-mm-yyyy hh24:mi:ss')
FROM v$rman_backup_job_details;
```
Check backup status and duration  

## 🗑️ Step 10: Delete Backup
```sql
delete backup tag 'LEVEL_1';
```
Deletes backup from disk and control file  

## 📌 Key Observations
- Level 0 = Base backup  
- Level 1 = Only changed blocks  
- RMAN skips unchanged files automatically  
- Compression reduces backup size significantly  
- TAG helps manage backups  
- Control file & SPFILE are automatically backed up  

## 🎯 Conclusion
This project demonstrates a complete RMAN backup lifecycle including full backup, incremental backup, compression, tagging, monitoring, and deletion. It reflects real-world Oracle DBA practices.

## 📸 Screenshots

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-27-33" src="https://github.com/user-attachments/assets/ec4e46c5-03b8-4f99-9731-31a938ae1690" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-27-58" src="https://github.com/user-attachments/assets/b944caa6-09f5-4618-91c6-ba1d739cdf1b" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-28-05" src="https://github.com/user-attachments/assets/74ecceb5-0540-4e26-9106-22abd61476d5" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-41-52" src="https://github.com/user-attachments/assets/d3be2366-89ce-4953-aa31-95a89fa0ec3a" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-43-42" src="https://github.com/user-attachments/assets/e14ab033-9ee3-4b89-bf1d-14e5aef2b18c" />


<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-46-27" src="https://github.com/user-attachments/assets/5c4d68aa-9e87-4e91-be83-d8db9caf91a4" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-53-55" src="https://github.com/user-attachments/assets/e3dd5761-e8ec-42c1-9d78-e5235c5bff58" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-56-19" src="https://github.com/user-attachments/assets/883c3446-3ab2-4149-8b74-5011e4e29193" />


<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-57-06" src="https://github.com/user-attachments/assets/adab6244-af79-43b8-a9b1-526792d55f39" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-57-19" src="https://github.com/user-attachments/assets/3731c6a4-3e3e-49f2-baad-cf9030d550c1" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-09 00-59-00" src="https://github.com/user-attachments/assets/17c2b5e5-05b6-46c5-95a3-b6c464101c5b" />








