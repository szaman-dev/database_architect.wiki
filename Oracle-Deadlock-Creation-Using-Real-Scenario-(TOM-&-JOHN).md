# :pen:  Objective

To simulate a real-world deadlock using two users (TOM and JOHN) on the same table (t5), and analyze it using alert log and trace file.

# Table Structure
DESC tom.t5;

<img width="1284" height="222" alt="Screenshot from 2026-03-23 20-25-49" src="https://github.com/user-attachments/assets/7f7bf5f7-7f4d-4342-9e30-7136dd849860" />


###  Step 1: Open Two Sessions
* Session 1 → User: TOM
* Session 2 → User: JOHN

Step 2: Acquire Locks

👉 Session 1 (TOM)
UPDATE t5 SET sal = 10000000 WHERE name = 'rabi';

❗ Do NOT commit

➡️ Lock acquired on row: rabi

👉 Session 2 (JOHN)
UPDATE tom.t5 SET sal = 500000 WHERE name = 'raju';

❗ Do NOT commit

➡️ Lock acquired on row: raju

Step 3: Create Circular Wait
👉 Session 1 tries:
UPDATE t5 SET sal = 2000000 WHERE name = 'raju';

➡️ This session will WAIT (row locked by JOHN)

👉 Session 2 tries:
UPDATE tom.t5 SET sal = 30000 WHERE name = 'rabi';

💥 Deadlock occurs

Step 4: Error Output
ORA-00060: deadlock detected while waiting for resource

Oracle automatically terminates one of the statements.

<img width="1838" height="1048" alt="Screenshot from 2026-03-23 20-11-32" src="https://github.com/user-attachments/assets/e160000c-e6ea-40e0-8c90-f602795dc7c6" />


<img width="1838" height="1048" alt="Screenshot from 2026-03-23 20-11-44" src="https://github.com/user-attachments/assets/b1898ad9-ee8d-48e0-887c-d2bc355250d9" />


🔴 Step 5: Verify in Alert Log
grep "<txt>" log.xml | sed 's/<[^>]*>//g' | grep "ORA-00060"

Example Output:

ORA-00060: Deadlock detected...
Errors in file /u01/app/oracle/diag/rdbms/prod/prod/trace/prod_ora_18984.trc
🔴 Step 6: Analyze Trace File
cd /u01/app/oracle/diag/rdbms/prod/prod/trace/
ls -ltr *.trc

Open file:

less prod_ora_18984.trc

### 🔍 Inside Trace File

Look for:

* Deadlock graph
* Sessions involved
* SQL statements causing issue

# notes
Deadlock occurs when two sessions hold locks on resources and each waits for the other, creating a circular dependency. Oracle detects it automatically and resolves it by terminating one statement and logging ORA-00060.


