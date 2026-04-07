<html><head></head><body><h1>🔥 Oracle RMAN Active Duplication (Backup to Clone)</h1><h2>🎯 Objective</h2><p>To clone an Oracle database from <strong>JHILAM (Source)</strong> to <strong>HORSE (Target)</strong> using RMAN Active Duplication, starting from backup preparation to final verification.</p><hr><h1>🧱 Step 0: RMAN Backup (Source Database)</h1><h2>Purpose</h2><p>Before cloning, take a full backup with archivelogs for safety and recoverability.</p><h2>Command</h2><pre><code class="language-bash">rman target /
</code></pre><pre><code class="language-sql">run {
 allocate channel ch1 device type disk format '/u01/backup/jhilamdb_full_bkp_%u.bkp';
 allocate channel ch2 device type disk format '/u01/backup/jhilamdb_full_bkp_%u.bkp';

 backup database plus archivelog;

 release channel ch1;
 release channel ch2;
}
</code></pre><h2>Verification</h2><pre><code class="language-bash">ls -ltr /u01/backup/
</code></pre><p>✔ Backup pieces created successfully</p><hr><h1>🌐 Step 1: Network Setup</h1><h2>Check IP</h2><pre><code class="language-bash">ip a
</code></pre><h2>Test Connectivity</h2><pre><code class="language-bash">ping &lt;SOURCE_IP&gt;
</code></pre><p>✔ Ensure both VMs are reachable</p><hr><h1>⚙️ Step 2: Listener &amp; Firewall</h1><h2>Check Listener</h2><pre><code class="language-bash">lsnrctl status
</code></pre><h2>Stop Firewall (if needed)</h2><pre><code class="language-bash">systemctl stop firewalld
</code></pre><p>✔ Listener must be running on source</p><hr><h1>🔗 Step 3: TNS Configuration</h1><h2>Copy TNS File</h2><pre><code class="language-bash">scp oracle@SOURCE_IP:$ORACLE_HOME/network/admin/tnsnames.ora $ORACLE_HOME/network/admin/
</code></pre><h2>Test Connection</h2><pre><code class="language-bash">tnsping tns_jhilam
</code></pre><p>✔ Output should be OK</p><hr><h1>🔐 Step 4: SQLPLUS Connectivity Test</h1><pre><code class="language-bash">sqlplus sys/Welcome#123@tns_jhilam as sysdba
</code></pre><p>✔ Ensure remote DB connection works</p><hr><h1>❌ Step 5: Initial RMAN Errors (Learning)</h1><h2>Error 1: ORA-12514</h2><p>Cause: Wrong service name (tnsprod instead of tns_jhilam)</p><h2>Error 2: Syntax Error</h2><p>Cause: Incorrect quotes in RMAN command</p><h2>Error 3: ORA-01017</h2><p>Cause: Password mismatch</p><hr><h1>🔧 Step 6: Fix Password File Issue</h1><h2>Copy Password File from Source</h2><pre><code class="language-bash">scp $ORACLE_HOME/dbs/orapwjhilam oracle@TARGET_IP:$ORACLE_HOME/dbs/
</code></pre><h2>Rename</h2><pre><code class="language-bash">mv orapwjhilam orapwhorse
chmod 600 orapwhorse
</code></pre><p>✔ Password file must match source</p><hr><h1>🏗️ Step 7: Prepare Target Database</h1><h2>Set SID</h2><pre><code class="language-bash">export ORACLE_SID=horse
</code></pre><h2>Create Required Directories</h2><pre><code class="language-bash">mkdir -p /u01/app/oracle/oradata/HORSE
mkdir -p /u01/app/oracle/fast_recovery_area/HORSE
mkdir -p /u01/app/oracle/admin/HORSE/adump
</code></pre><hr><h1>🚀 Step 8: Start Auxiliary Instance</h1><pre><code class="language-bash">sqlplus / as sysdba
</code></pre><pre><code class="language-sql">startup nomount;
</code></pre><p>✔ Instance must be in NOMOUNT state</p><hr><h1>🔗 Step 9: RMAN Connection</h1><pre><code class="language-bash">rman target sys/Welcome#123@tns_jhilam auxiliary sys/Welcome#123
</code></pre><p>✔ Should connect to both:</p><ul><li><p>Target → JHILAM</p></li><li><p>Auxiliary → HORSE</p></li></ul><hr><h1>⚙️ Step 10: RMAN Duplicate Command</h1><pre><code class="language-sql">run {
 duplicate database to horse from active database
 spfile
 parameter_value_convert('jhilam','horse')
 set db_file_name_convert='/u01/app/oracle/oradata/jhilam/','/u01/app/oracle/oradata/horse/'
 set log_file_name_convert='/u01/app/oracle/oradata/jhilam/','/u01/app/oracle/oradata/horse/'
 set control_files='/u01/app/oracle/oradata/horse/control01.ctl','/u01/app/oracle/fast_recovery_area/horse/control02.ctl'
 set db_name='horse'
 NOFILENAMECHECK;
}
</code></pre><p>✔ RMAN will:</p><ul><li><p>Copy datafiles</p></li><li><p>Create control files</p></li><li><p>Recover database</p></li></ul><hr><h1>⚙️ Step 11: Duplication Process</h1><p>During execution:</p><ul><li><p>Datafiles restored</p></li><li><p>Memory scripts executed</p></li><li><p>Database opened with RESETLOGS</p></li></ul><hr><h1>🎉 Step 12: Final Verification</h1><pre><code class="language-bash">sqlplus / as sysdba
</code></pre><pre><code class="language-sql">select name, open_mode from v$database;
</code></pre><p>✔ Expected Output:</p><pre><code>HORSE   READ WRITE
</code></pre><hr><h1>🧠 Key Learnings</h1><ul><li><p>Backup is mandatory before cloning</p></li><li><p>TNS &amp; Listener must be correct</p></li><li><p>Password file must be copied (not recreated)</p></li><li><p>RMAN syntax must be accurate</p></li><li><p>Active Duplication requires network connectivity</p></li></ul><hr><h1>❌ Errors Faced &amp; Fix</h1>
Error | Cause | Fix
-- | -- | --
ORA-12514 | Wrong TNS | Correct service name
ORA-01017 | Password mismatch | Copy password file
RMAN Syntax Error | Wrong quotes | Fix syntax

<hr><h1>🎯 Final Result</h1><p>✔ Successfully cloned database<br>✔ Source: JHILAM<br>✔ Target: HORSE<br>✔ Status: OPEN (READ WRITE)</p><hr><h1>📸 Screenshots</h1><p>(All screenshots added below in sequence)</p><hr></body></html>

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 17-58-02" src="https://github.com/user-attachments/assets/5e212eee-e2f1-4b1e-8e4b-3fe4980a8bba" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 17-58-02 (Copy 2)" src="https://github.com/user-attachments/assets/851efc34-a17d-45d3-8c11-982d7cb57410" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 17-58-02 (Copy 3)" src="https://github.com/user-attachments/assets/106800c9-d80b-4a1b-8102-dfdeec2af898" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 17-58-02 (Copy)" src="https://github.com/user-attachments/assets/2ea68e0d-4bfb-4d76-9a53-3e7bf8f8288b" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-34-38" src="https://github.com/user-attachments/assets/dc3b623b-be4c-4877-8894-af7b74cb2f8a" />


<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-34-38 (Copy)" src="https://github.com/user-attachments/assets/a39e6a15-0aae-420f-8c46-15a6fc3dca62" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-37-23" src="https://github.com/user-attachments/assets/8f7d0052-6ae4-484d-b118-4b74a04323b6" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-37-23 (Copy)" src="https://github.com/user-attachments/assets/e77ce41d-c0d5-4143-821d-0940e3863556" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-37-59" src="https://github.com/user-attachments/assets/9bf2c11c-2127-4b71-91b9-c2270d2e1ac0" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-37-59 (Copy)" src="https://github.com/user-attachments/assets/6345fdec-7710-4035-9c35-e21a06ff9e35" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-47-52" src="https://github.com/user-attachments/assets/3775a943-9039-4af0-b940-a2123fdfd1c0" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-47-52 (Copy)" src="https://github.com/user-attachments/assets/e76443ba-8b60-4b82-acc4-3ed4da04abb5" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-49-04" src="https://github.com/user-attachments/assets/1275c68c-97d0-486f-b770-25cd939ccfe9" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-49-04 (Copy)" src="https://github.com/user-attachments/assets/efa7ef8c-cb0e-41fd-b933-606bfc0b50a5" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-06 19-49-27" src="https://github.com/user-attachments/assets/58f55b69-aa23-4c6c-b604-d399a0b101f9" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 14-55-20" src="https://github.com/user-attachments/assets/d3ee83a6-9429-41c6-9cd0-c8268790f731" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 15-15-14" src="https://github.com/user-attachments/assets/1fd81258-c2f8-4190-8322-aa9f2aa7d203" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 15-15-14 (Copy)" src="https://github.com/user-attachments/assets/1a7c03e4-d5a9-4fc4-8329-9ae32722f7e9" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-02-20" src="https://github.com/user-attachments/assets/017c5a15-773b-40b0-bffd-ab2ff678b8c8" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-02-20 (Copy)" src="https://github.com/user-attachments/assets/d3079bc8-d000-459b-a36e-9ebd3c1f72d6" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-09-58" src="https://github.com/user-attachments/assets/7b2ef10c-d477-45a8-b404-eab5ceadf6ac" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-09-58 (Copy)" src="https://github.com/user-attachments/assets/508f497c-2188-4729-82e7-30a559012708" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-15-54" src="https://github.com/user-attachments/assets/e1572922-2007-4abc-831f-8e8dfa0cd94d" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-15-54 (Copy)" src="https://github.com/user-attachments/assets/7f78a23b-d048-4efa-8f0b-390ca08a0ad9" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-31-08" src="https://github.com/user-attachments/assets/5468025d-6eb4-4a1b-9ea9-748bc4a9f75b" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-31-08 (Copy)" src="https://github.com/user-attachments/assets/0f4b000e-ab3c-408d-8e5b-e14b193e41e9" />
<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-45-19" src="https://github.com/user-attachments/assets/2c0db044-def2-4cca-bcdd-2135d8c1a35e" />
<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-45-19 (Copy)" src="https://github.com/user-attachments/assets/f68dbe06-4765-4749-b0f6-cfe3f3e09250" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-54-36" src="https://github.com/user-attachments/assets/9bb62263-ee1f-4135-a9cc-2369b1338cbb" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-54-36 (Copy)" src="https://github.com/user-attachments/assets/196860f3-fd88-4632-853e-14c0cadeabd9" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-59-37" src="https://github.com/user-attachments/assets/27eca1df-2fbe-4ea1-8c0a-0786d47222d7" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 17-59-37 (Copy)" src="https://github.com/user-attachments/assets/4752a427-5919-4fdd-948b-0bf3eaf21d84" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-09-28" src="https://github.com/user-attachments/assets/28fd7123-ed0f-4dc9-a2e5-c05975a97d9a" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-09-28 (Copy)" src="https://github.com/user-attachments/assets/ef9ae3a1-48df-4472-9cf5-f04a624912b3" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-19-03" src="https://github.com/user-attachments/assets/14f27779-b7b5-4132-a983-e231fa9a3e46" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-19-03 (Copy)" src="https://github.com/user-attachments/assets/4e29c8f5-2f0e-42f2-b17a-68a7d78f5a21" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-31-24" src="https://github.com/user-attachments/assets/53a16183-500c-411f-88d0-af5c098316dc" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-31-24 (Copy)" src="https://github.com/user-attachments/assets/28c78b2c-a74a-4e54-af80-8f133ca48c8d" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-31-54" src="https://github.com/user-attachments/assets/87c14a51-3841-48ea-908f-4c72da1da21b" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-31-54 (Copy)" src="https://github.com/user-attachments/assets/02bd7656-7d61-4889-a9d6-2396c7b4e9fa" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-32-29" src="https://github.com/user-attachments/assets/b19cf678-6d41-4556-aa33-b0e9d75da2fb" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-32-29 (Copy)" src="https://github.com/user-attachments/assets/e08b1c17-5109-42f4-8597-e8e00a5c93d7" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-33-02" src="https://github.com/user-attachments/assets/765d1888-c250-4765-b0a0-a900e862c833" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-33-02 (Copy)" src="https://github.com/user-attachments/assets/740539b3-65a0-4eb2-9beb-5d9ed3814aa2" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-35-08" src="https://github.com/user-attachments/assets/5e351176-dda0-4acf-ba80-516bb2ff091f" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-35-08 (Copy)" src="https://github.com/user-attachments/assets/47527611-dfe8-40fe-b69b-37b42fe176ed" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-41-25" src="https://github.com/user-attachments/assets/503859ac-7f10-4450-a5f9-efcaf97cae47" />

<img width="1838" height="1048" alt="Screenshot from 2026-04-07 19-41-25 (Copy)" src="https://github.com/user-attachments/assets/9f596202-2197-4ef0-87d6-d88fbb299caf" />






