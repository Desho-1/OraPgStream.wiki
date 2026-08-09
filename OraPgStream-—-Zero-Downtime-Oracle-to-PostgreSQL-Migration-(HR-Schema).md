<html>
<body>
<!--StartFragment--><html><head></head><body><h1>OraPgStream — Zero Downtime Oracle to PostgreSQL Migration</h1><h2>Home</h2><h3>🚀 Zero Downtime Migration: Oracle HR → PostgreSQL</h3><p>This project demonstrates a complete <strong>zero-downtime Oracle-to-PostgreSQL migration</strong> using:</p><ul><li><p><strong>Oracle 19c</strong> as the source database</p></li><li><p><strong>Ora2Pg</strong> for the initial migration</p></li><li><p><strong>OraPgStream</strong> for near-real-time Change Data Capture (CDC)</p></li><li><p><strong>PostgreSQL 16</strong> as the target database</p></li><li><p>A custom <strong>production workload simulator</strong> generating continuous DML activity</p></li></ul><p>The migration is performed while the source database continues to receive production-like transactions.</p><h3>The goal</h3><p>The objective of this demonstration is to show that an Oracle database can be migrated to PostgreSQL while application activity continues, using:</p><pre><code class="language-text">                    Initial Migration
Oracle 19c ──────────────────────────────► PostgreSQL 16
    │                                            ▲
    │                                            │
    │              Continuous CDC               │
    └──────────────► OraPgStream ─────────────┘
    │
    │
    ▼
Production Workload
150 Transactions / Second
</code></pre><p>The demonstration uses the Oracle <strong>HR schema</strong> and continuously generates:</p><ul><li><p>INSERT</p></li><li><p>UPDATE</p></li><li><p>DELETE</p></li></ul><p>operations against the source database during the migration.</p><hr><h1>Demonstration Scenario</h1><p>The migration follows this workflow:</p><pre><code class="language-text">1. Prepare Oracle HR schema
          │
          ▼
2. Prepare PostgreSQL 16
          │
          ▼
3. Start production workload simulator
          │
          ▼
4. Oracle continues receiving DML
          │
          ▼
5. Perform initial migration using Ora2Pg
          │
          ▼
6. Start OraPgStream
          │
          ▼
7. OraPgStream continuously applies changes
          │
          ▼
8. Monitor replication lag / SCN
          │
          ▼
9. Reach synchronization point
          │
          ▼
10. Perform application cutover
          │
          ▼
11. Validate Oracle vs PostgreSQL
</code></pre><hr><h1>What This Demonstrates</h1><p>This case study demonstrates:</p><ul><li><p>Initial Oracle-to-PostgreSQL migration</p></li><li><p>Continuous Oracle CDC</p></li><li><p>Near-real-time change replication</p></li><li><p>Replication while production-like DML continues</p></li><li><p>INSERT/UPDATE/DELETE replication</p></li><li><p>Transaction processing</p></li><li><p>CDC catch-up before cutover</p></li><li><p>Minimal migration downtime</p></li><li><p>Post-migration data validation</p></li></ul><p>The complete demonstration is designed to be reproducible so that other DBAs and engineers can test the process themselves.</p><hr><h1>Demo Environment</h1>

Component | Configuration
-- | --
Source Database | Oracle Restart
Oracle Version | 19c
Source Schema | HR
Target Database | PostgreSQL
PostgreSQL Version | 16
Initial Migration | Ora2Pg
CDC | OraPgStream
Workload | Python Production Workload Simulator
Workload Rate | 150 transactions/sec
DML Operations | INSERT / UPDATE / DELETE

<h1>FAQ</h1><h2>Is this a static migration?</h2><p>No.</p><p>The demonstration intentionally generates continuous DML activity against Oracle while the migration and CDC process are running.</p><hr><h2>What is used for the initial migration?</h2><p>Ora2Pg is used for the initial Oracle-to-PostgreSQL migration.</p><hr><h2>What is used for continuous replication?</h2><p>OraPgStream is used to capture and replicate ongoing Oracle changes to PostgreSQL.</p><hr><h2>What workload is used?</h2><p>A Python-based production workload simulator generates INSERT, UPDATE, and DELETE operations.</p><p>The demonstration targets approximately 150 transactions per second.</p><hr><h2>Does the workload stop during the migration?</h2><p>No.</p><p>The purpose of the demonstration is to keep the source database active while the migration is taking place.</p><hr><h2>What database versions are used?</h2><p>Source:</p><pre><code class="language-text">Oracle 19c
</code></pre><p>Target:</p><pre><code class="language-text">PostgreSQL 16
</code></pre><hr><h2>Which Oracle schema is used?</h2><p>The demonstration uses the Oracle HR schema:</p><pre><code class="language-text">REGIONS
COUNTRIES
LOCATIONS
DEPARTMENTS
JOBS
EMPLOYEES
JOB_HISTORY
</code></pre><hr><h2>Is the workload simulator included?</h2><p>Yes.</p><p>The workload simulator is included as part of the demonstration environment.</p><p>Execute the below to run the production simulator:</p><pre><code class="language-bash"> python3.8 DmlGenerator.py --tps 150
</code></pre><hr><h2>How do I install OraPgStream?</h2><p>Download:</p><pre><code class="language-text">OraPgStream.tar.gz
PgApply.tar.gz
install.sh
</code></pre><p>Then execute:</p><pre><code class="language-bash">bash install.sh
</code></pre><p>The installer requests the source database, target database, and migration schema and prepares the required configuration.</p><hr><h2>How can I reproduce the demonstration?</h2><p>Start with the [[OraPgStream Demo|https://www.linkedin.com/in/moustafa-hassan-ali]] and follow the documented sequence:</p><pre><code class="language-text">Installation
    ↓
Configuration
    ↓
Start workload
    ↓
Initial migration
    ↓
Start CDC
    ↓
Monitor replication
    ↓
Cutover
    ↓
Validation
</code></pre><hr><h1>Reproducibility</h1><p>The goal of this project is not simply to present a successful migration.</p><p>The goal is to make the migration <strong>reproducible</strong>.</p><p>Anyone evaluating the project should be able to:</p><ol><li><p>Prepare Oracle 19c.</p></li><li><p>Prepare PostgreSQL 16.</p></li><li><p>Install the project.</p></li><li><p>Configure the source and target.</p></li><li><p>Start the workload simulator.</p></li><li><p>Perform the initial migration.</p></li><li><p>Start OraPgStream.</p></li><li><p>Observe continuous replication.</p></li><li><p>Perform the cutover.</p></li><li><p>Run the validation process.</p></li><li><p>Compare the results with the documented case study.</p></li></ol><p>If you reproduce the demonstration, feedback and test results are welcome.</p><hr><h1>Conclusion</h1><p>This demonstration shows a complete Oracle-to-PostgreSQL migration workflow using Ora2Pg together with OraPgStream under continuous production-like workload.</p><p>The important part of the demonstration is that the source database is not static.</p><p>While the migration is running, Oracle continues receiving:</p><pre><code class="language-text">INSERT
UPDATE
DELETE
</code></pre><p>at approximately:</p><pre><code class="language-text">150 transactions per second
</code></pre><p>OraPgStream continuously captures and applies those changes to PostgreSQL until the target reaches the required synchronization point.</p><p>The final migration is then validated against the Oracle source before cutover.</p><p><strong>The complete source code, binaries, workload simulator, and installation resources are available in this repository.</strong></p></body></html><!--EndFragment-->
</body>
</html>