<html><head></head><body><h1>Oracle Backup and Recovery (RMAN)</h1><h2>📌 Introduction</h2><p>Backup and Recovery are essential for database safety.</p><ul><li><p><strong>Backup</strong> → Copy of database</p></li><li><p><strong>Recovery</strong> → Restore after failure</p></li></ul><hr><h2>📂 Types of Backup</h2><h3>1. Physical Backup</h3><ul><li><p>Block-level backup of database files</p></li><li><p>Includes:</p><ul><li><p>Datafiles</p></li><li><p>Control file</p></li><li><p>SPFILE</p></li><li><p>Archive logs</p></li></ul></li></ul><h4>🔹 Cold Backup (Offline)</h4><ul><li><p>Database is shutdown</p></li><li><p>Consistent backup</p></li></ul><h4>🔹 Hot Backup (Online)</h4><ul><li><p>Database is running</p></li><li><p>Requires ARCHIVELOG mode</p></li><li><p>Taken using RMAN</p></li></ul><hr><h3>2. Logical Backup</h3><ul><li><p>Export data as SQL</p></li><li><p>Tools: <code>EXP</code>, <code>EXPDP</code></p></li></ul><hr><h2>🛠 RMAN (Recovery Manager)</h2><p>Oracle tool for backup &amp; recovery.</p><h3>Start RMAN:</h3><pre><code>rman target /
</code></pre><hr><h2>📦 What to Backup</h2><h3>✅ Required:</h3><ul><li><p>Datafiles</p></li><li><p>Control file</p></li><li><p>SPFILE</p></li><li><p>Archive logs</p></li></ul><h3>❌ Not Required:</h3><ul><li><p>Tempfiles</p></li><li><p>Redo logs</p></li></ul><hr><h2>📊 Database Size</h2><pre><code>SELECT SUM(bytes)/1024/1024/1024 AS size_gb FROM dba_data_files;
</code></pre><hr><h2>🔄 Backup Types</h2><h3>🔹 Full Backup</h3><ul><li><p>Entire database</p></li></ul><h3>🔹 Incremental Backup</h3><ul><li><p>Only changed blocks</p></li></ul><hr><h2>📈 Incremental Levels</h2><h3>Level 0</h3><ul><li><p>Base backup (same as full)</p></li></ul><pre><code>BACKUP INCREMENTAL LEVEL 0 DATABASE;
</code></pre><hr><h3>Level 1</h3><h4>Differential</h4><ul><li><p>Changes since last backup</p></li></ul><pre><code>BACKUP INCREMENTAL LEVEL 1 DATABASE;
</code></pre><h4>Cumulative</h4><ul><li><p>Changes since last Level 0</p></li></ul><pre><code>BACKUP INCREMENTAL LEVEL 1 CUMULATIVE DATABASE;
</code></pre><hr><h2>⚖️ Differential vs Cumulative</h2><h3>Differential</h3><ul><li><p>Smaller backups</p></li><li><p>Faster</p></li></ul><h3>Cumulative</h3><ul><li><p>Larger backups</p></li><li><p>Faster recovery</p></li></ul><hr><h2>🔐 ARCHIVELOG Mode</h2><pre><code>ARCHIVE LOG LIST;
</code></pre><p>Enable:</p><pre><code>SHUTDOWN IMMEDIATE;
STARTUP MOUNT;
ALTER DATABASE ARCHIVELOG;
ALTER DATABASE OPEN;
</code></pre><hr><h2>⚙️ RMAN Commands</h2><h3>Full Backup</h3><pre><code>BACKUP DATABASE;
</code></pre><h3>Backup with Archive Logs</h3><pre><code>BACKUP DATABASE PLUS ARCHIVELOG;
</code></pre><h3>List Backup</h3><pre><code>LIST BACKUP;
</code></pre><h3>Crosscheck</h3><pre><code>CROSSCHECK BACKUP;
</code></pre><h3>Delete Expired</h3><pre><code>DELETE EXPIRED BACKUP;
</code></pre><hr><h2>🧾 EXPIRED vs OBSOLETE</h2>
Term | Meaning
-- | --
EXPIRED | File missing
OBSOLETE | Not needed

<hr><h2>📍 Backup Location (FRA)</h2><p>Default:</p><pre><code>/u01/app/oracle/fast_recovery_area
</code></pre><hr><h2>📁 Datafile Backup</h2><pre><code>SELECT file#, name FROM v$datafile;
BACKUP DATAFILE 7;
</code></pre><hr><h2>🔧 Recovery Steps</h2><pre><code>ALTER TABLESPACE users OFFLINE;
RESTORE DATAFILE 7;
RECOVER DATAFILE 7;
ALTER TABLESPACE users ONLINE;
</code></pre><hr><h2>🔄 Restore vs Recover</h2><ul><li><p><strong>Restore</strong> → Copy backup files</p></li><li><p><strong>Recover</strong> → Apply redo logs</p></li></ul><hr><h2>📅 Weekly Strategy</h2><pre><code>Sunday → Level 0
Mon–Sat → Level 1
</code></pre><hr><h2>✅ Best Practices</h2><ul><li><p>Enable ARCHIVELOG</p></li><li><p>Use RMAN</p></li><li><p>Monitor backups</p></li><li><p>Test recovery</p></li></ul><hr><h2>🎯 Summary</h2><ul><li><p>RMAN = main backup tool</p></li><li><p>Incremental saves time</p></li><li><p>Archive logs are critical</p></li><li><p>Always test recovery</p></li></ul><hr></body></html>