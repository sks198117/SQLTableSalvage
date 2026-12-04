# TableSalvage

**Recover SQL Server tables and deleted rows.**

TableSalvage gets data back out of SQL Server files without a restore of the whole database:

- **Restore tables from a `.bak`** - pick one or many tables from a backup file and load them into a server (or write a script). The database itself is never restored, so a 500 GB backup is no problem when you need one table.
- **Recover dropped or truncated tables** - bring back a table that was dropped or emptied, from the database's data file (`.mdf`/`.ndf`).
- **Recover deleted rows** - bring back rows removed with DELETE from the data file and its transaction log (`.ldf`), or from a full backup plus log backups (`.trn`), with the time and login of each DELETE.
- **Log explorer** - see what happened in a transaction log: who ran what, when, and on which table, and build a script that undoes a transaction.
- **Repair corrupt data file** - check every page of a damaged data file and rescue the tables that can still be read, even when the catalog or the log is lost.
- **Backup chain doctor** - check that your full, differential and log backups fit together, get the restore order as a script, and (Pro) restore the chain to a SQL Server, also to a point in time.
- **Why won't it attach?** - find out why SQL Server refuses a data file: wrong version, damaged header, file in use, missing log.
- **Error log analyzer** - turn a SQL Server ERRORLOG into a short list of what went wrong and what to do.
- **Setup check** - test that TableSalvage can reach your SQL Server and that the server can read your backup files.
- **Ransomware check** - see whether a data file was encrypted, where, and how much of it can still be read.

It is a Windows desktop app. Your backups and data files are only read, never changed: recovered data is written to new tables or to a script file.

> Contact for licenses and support: **pailogix@outlook.com**

## Screenshots
**Home** - start from a file, or pick the situation that matches yours.
![Home page](docs/images/home.png)

**Restore tables** - tick tables from a `.bak` and load them into a server, or write a script, CSV, Excel or HTML report.
![Restore tables](docs/images/restore.png)

**Backup chain** - check that backups fit together, get the restore order, and restore the chain.
![Backup chain](docs/images/backupchain.png)

**Ransomware check** - a map of which parts of a data file are intact and which look encrypted.
![Ransomware check](docs/images/ransomware.png)

**Setup check** - what works, and what to fix, before you restore.
![Setup check](docs/images/setupcheck.png)

## Editions

| | Free | Pro |
|---|:---:|:---:|
| Restore tables from a `.bak`, recover dropped tables, recover deleted rows, log explorer, procedures and views | yes | yes |
| Backup chain doctor (check, restore order, script), Why won't it attach?, Error log analyzer, Setup check, Ransomware check | yes | yes |
| Repair corrupt data file: page check, health report and the list of readable tables | yes | yes |
| Output as a SQL Server load, a `.sql` script or CSV files | yes | yes |
| **Repair: write the rescued tables out** | - | yes |
| **Backup chain: Restore to SQL Server** (also to a point in time) | - | yes |
| **Excel workbook and HTML report output** | - | yes |
| `.bak` and `.mdf` / `.ndf` files | up to 500 MB each | no size limit |
| `.ldf` and `.trn` files | up to 250 MB each | no size limit |

A file above the limit is not opened in the Free version, and a Pro-only action stops with a message that says so (nothing is changed). A Pro license is a small certificate file tied to one computer. See [Licensing](#licensing).

## Contents
[Install](#install) · [Quick start](#quick-start) · [Which option do I need?](#which-option-do-i-need) · [Restore tables](#restore-tables-from-a-bak) · [Recover tables](#recover-dropped-or-truncated-tables) · [Recover rows](#recover-deleted-rows) · [Log explorer](#log-explorer) · [Repair](#repair-corrupt-data-file) · [Backup chain](#backup-chain-doctor) · [Attach, error log, setup, ransomware](#more-checks) · [Limitations](#limitations) · [Licensing](#licensing) · [Support](#support) · [Performance](#performance) · [Roadmap](#roadmap)

## Install
**Windows**: download `TableSalvage.exe` from the **[Releases](../../releases)** page of this repository and run it. It is one file, and no .NET install is needed.

To check the download, compare its SHA-256 with the value in the release notes: `certutil -hashfile TableSalvage.exe SHA256`.

Windows may warn about it, because the exe is not code-signed:
- **SmartScreen** ("Windows protected your PC"): click *More info*, then *Run anyway*.
- **Smart App Control** (a Windows 11 feature that only runs signed or well-known apps) has no "allow this app" button. If it blocks the exe, you can turn it off in *Settings > Privacy & security > Windows Security > App & browser control > Smart App Control settings*. Whether to do that is your decision: it is an extra protection on top of Microsoft Defender, and once it is off, Windows does not offer to turn it back on without a reset. If you prefer to keep it on, run TableSalvage on a computer where it is off. Most servers do not use Smart App Control. A code-signed build is planned.

Only download TableSalvage from the official release page.

TableSalvage is currently published for Windows (64-bit) only.

**What you need**
- A SQL Server to restore *into* (any edition, including Express), and a login that can create tables and bulk-load into the target database (a new database also needs CREATE DATABASE). Writing a script file needs no server at all.
- Reading a `.bak`, `.mdf`, `.ldf` or `.trn` needs no server and no SQL Server installation.
- Tested with SQL Server 2025 (version 17) and with backups from it, including the new ZSTD compression. Other versions share the page format but have not been tested.

## Quick start
1. Start TableSalvage. The **Home** page shows the tasks, and the left column has one button per page, with **Help** at the bottom. Every page starts with two lines of help: **You need** (which file to give) and **You get** (what comes out).
2. **Restore a table:** *Restore* > *Browse...* > pick the `.bak` > *Open backup* > tick the tables > choose the target (SQL Server or script file) > *Restore ticked tables*.
3. **Recover a dropped table:** *Dropped tables* > pick the `.mdf` > *Scan for dropped tables* > tick the table > restore.
4. **Recover deleted rows:** *Deleted rows* > pick the `.mdf` (its `.ldf` is found automatically) > *Scan for deleted rows* > tick the entries > restore.
5. **See what happened in a log (free):** *Log explorer* > pick the `.ldf` > *Read log*.
6. **Check your backups (free):** *Backup chain* > *Folder...* > *Check chain*.

## Which option do I need?
| What happened | What to open | Read this |
|---|---|---|
| A table (or rows) in the *current* database is wrong, and you have a backup from before | **Restore tables** with that `.bak` | [Restore tables](#restore-tables-from-a-bak) |
| A table was dropped (DROP TABLE) or emptied (TRUNCATE TABLE) | **Recover dropped or truncated tables** with the `.mdf` | [Recover tables](#recover-dropped-or-truncated-tables) |
| Rows were deleted (DELETE), the database is still running | Stop writing to it if you can, then detach or copy the `.mdf` + `.ldf` and open them in **Recover deleted rows** | [Recover rows](#recover-deleted-rows) |
| Rows were deleted and you have a full backup and log backups | **Recover deleted rows** with `full.bak;log1.trn;log2.trn` in the path box | [Recover rows](#recover-deleted-rows) |
| You want to know who changed or deleted something, or what ran at night | **Log explorer** with the `.ldf` or the `.trn` files | [Log explorer](#log-explorer) |
| You want to know whether your backups would restore, in which order, and up to when | **Backup chain** with the folder of backups | [Backup chain](#backup-chain-doctor) |
| SQL Server will not attach a database file | **Attach help** with the `.mdf` | [More checks](#more-checks) |
| The server is unstable, or you want the story of an incident | **Error log** with the ERRORLOG folder | [More checks](#more-checks) |
| A restore into SQL Server fails or the server cannot see the backup | **Setup check** with the server name | [More checks](#more-checks) |
| Files were encrypted by ransomware | **Ransomware** with the `.mdf` (also `.mdf.locked`), then **Repair** | [More checks](#more-checks) |
| The data file is damaged (errors 823/824/825, `DBCC CHECKDB` fails, the database will not attach) | **Repair corrupt data file** with a copy of the `.mdf` | [Repair](#repair-corrupt-data-file) |

The sooner you act, the more there is to recover: SQL Server reuses space, so every minute of normal work can overwrite deleted data. See [When data cannot be recovered](#when-data-cannot-be-recovered).

## Restore tables from a `.bak`
Pick one or more backup files (a striped backup has several files), see the tables, tick the ones you want, choose a target and restore.

**Targets**
- **SQL Server instance.** SQL login connects directly. Windows login connects with integrated security on Windows (the same fast bulk-load path).
- **SQL script file (.sql):** `CREATE TABLE`, `INSERT` and constraint statements. Open it in SSMS and run it against any database. A script has no resume and no parallel loading.

**Options**
- *Recreate keys, indexes, defaults, checks and foreign keys* (after the data is loaded).
- *Table name suffix*, for example `_restored`, so a restored table never clashes with an existing one.
- *Tables at once* and *Streams per table*: parallel loading. More is faster while the disk, CPU and server keep up. 4 is a good default.
- *Fast open for large backups*: backups of 2 GB and more are opened without scanning them (see [Fast open](#fast-open-for-large-backups)).
- **Resume after a failure:** each table is marked `loading`, `loaded` or `done` in an extended property (`TableSalvage.State`). Running the same restore again skips finished tables, redoes half-loaded ones and only builds indexes for loaded ones.

**Supported**
- Full backups: plain, compressed (XPRESS and ZSTD), striped, and compressed and striped.
- Heaps and clustered tables, large values stored off-row (LOB).
- Primary keys, indexes, defaults, check constraints, foreign keys (all actions and flags), identity seed and increment.
- Partitioned tables (all partitions are read and the table is restored as one ordinary table, with a warning).
- Computed columns (persisted or not) that only use the table's own columns.
- `hierarchyid`, `geometry`, `geography`, and XML columns (typed XML is restored as untyped).
- A completeness check using PFS pages, with a warning when pages are missing.

## Recover dropped or truncated tables
*Dropped tables* (left column) reads the database's data file (`.mdf`, plus any `.ndf`, separated by `;`) directly. No SQL Server is needed to read it. Click *Scan for dropped tables*.
Each table that was dropped or truncated and still has its pages is listed as **(recovered)**: the columns come from the deleted catalog rows, and the pages are matched to the definition by trial decoding. It needs the pages not yet reused.
The restore options are the same as for a backup. Recovered tables get the suffix `_recovered` by default, so they never clash with existing tables. A dropped table is restored without its keys, indexes, defaults and constraints (those were deleted with it).
If the table still exists and only some rows are gone, use *Recover deleted rows* instead.

## Recover deleted rows
*Deleted rows* (left column) reads the data file (`.mdf`, plus any `.ndf`) directly, and the log: an `.ldf` next to the `.mdf` is found automatically. Click *Scan for deleted rows*. Several files are separated by `;`.
The restore options are the same as for a backup. Recovered tables get the suffix `_recovered` by default.

Only tables that have deleted rows are listed. Each entry says where its rows come from:

| Entry in the list | What it is | Needs |
|---|---|---|
| (deleted rows) | Rows deleted but still on the page as ghost records (SQL Server removes them seconds to minutes later) | Ghost cleanup not yet run |
| (deleted rows, from log) | Rows of committed DELETE transactions, read from the transaction log, with time, session and login of each delete | The `.ldf`, records not yet overwritten |
| (deleted rows, carved from pages) | Rows whose bytes are still in a page after the slot was removed. Accepted only when the bytes decode exactly with the table's columns; copies of live rows are removed | The data file only |

The same rows can appear under more than one entry (for example as ghost rows and in the log). Restore the entry you trust most, or restore several and compare. Entries are shown in amber.

**Full backup plus log backups.** Type `full.bak;log1.trn;log2.trn` in the path box. Plain and compressed log backups are read, put in log order and de-duplicated. Only ghost rows and the log are available there (no data file, so no dropped tables and no carving).

**Recovery model.** The scan reports the database's recovery model (SIMPLE, FULL or BULK_LOGGED) and what to expect from it. In FULL recovery the log keeps every delete until a log backup; in SIMPLE recovery the log is reused after each checkpoint, so recovery relies on ghost rows and carving.

**Who deleted it.** The log gives the time, session and login SID of each DELETE. After *Connect*, the SIDs are looked up on the server and shown as login names.

**Always check the result.** Recovered rows are candidates. Rows that match a live row are removed, but a row that was updated before it was deleted comes back in its last state only. Compare with what you know before you use it.

### When data cannot be recovered
Recovery reads what SQL Server has left behind. It cannot bring back what was overwritten. Expect no, or partial, recovery when:
- **The space was reused.** New rows, index rebuilds, shrinks, or a restore over the same files overwrite deleted pages and records. The longer the database ran after the delete, the less is left.
- **A page was emptied and freed.** When a DELETE empties a whole page, SQL Server frees it and, in the versions tested, fills it with `0x21` bytes. Those rows exist only in the log. Deleting a whole table with DELETE therefore leaves almost nothing in the data file.
- **The log has wrapped or was truncated.** The log is reused after a checkpoint (SIMPLE recovery) or a log backup (FULL/BULK_LOGGED). A busy database loses old records quickly. A log that was shrunk or rebuilt (for example by attaching a data file without its log) has none.
- **The delete was minimally logged.** Bulk operations in BULK_LOGGED or SIMPLE recovery (`TRUNCATE TABLE`, `DROP TABLE`, `SELECT INTO`, index rebuilds) log the page deallocation, not the rows. The rows can then only come from the data pages.
- **The table was altered afterwards.** Carving and log decoding use the table's current columns. Records written with an older column set (columns added, dropped or changed later) are skipped.
- **A dropped table lost its definition.** A dropped table needs its deleted catalog rows, which live in system pages and can be overwritten too. Its indexes, constraints and defaults are deleted with it and are not restored, only the data and the columns.
- **Large values were freed.** Text and `varbinary(max)` values live on separate pages that may have been freed or reused even when the row survives.
- **The file is encrypted (TDE), damaged beyond readable pages, or from a version with a different format.** Not supported.
- **What the log never contains.** The T-SQL text, host name and application name of a delete are not logged. Only the operation, objects, times, session id and login SID.

## Log explorer
*Log explorer* (left column) lists what happened in a transaction log, without SQL Server. It is read-only (nothing is restored) and free.

**You need** a `.ldf` log or `.trn` log backups. Add the `.mdf` (or a `.bak`) to the path box, separated by `;`, to see table names instead of object ids.
**You get** one row per transaction: when it started, how long it took, the login and session, the operation (`INSERT`, `UPDATE`, `DELETE`, `CREATE TABLE`, `DROPOBJ`, `TRUNCATE TABLE`, ...), the tables it touched, the rows inserted, updated and deleted, and whether it committed or was rolled back. Click a row for details. Click a column header to sort.

- **Filters:** a text filter (table, login or operation) and a type filter: data and structure changes (default), data changes only, structure changes only, rolled back only, or everything including SQL Server's own housekeeping.
- **Export CSV:** saves the rows that are shown.
- **Logins** show as the SID, and as a name when this computer can translate it (Windows only).
- **Times** are as the server recorded them.

### Log explorer: what it can and cannot show
**What it shows**
- Every transaction still in the log: start and end time, duration, session id, login (SID), operation name, committed or rolled back.
- Rows inserted, updated and deleted per table (table names need the `.mdf` or `.bak`; otherwise you see object ids).
- For structure changes: the objects created or removed (table, key, index constraint, procedure, ...) with their names. *Experimental: it depends on the catalog layout of your SQL Server version.*

- **Old and new values of UPDATEs** (*experimental*), for rows that were inserted inside the log you read: `City: 'Oslo' -> 'Bergen'`, with the row's first column as identifier. Shown in the details panel, and all of them in **Export value changes...** (one CSV line per changed column). It needs the `.mdf` or `.bak` that contains the table, so the columns can be read.

**What it does not show**
- The T-SQL text, the host name, the application name, or the IP address. The log never stores them.
- SELECT statements and logins/logouts. That needs SQL Server Audit or Extended Events, which have to be set up *before* the event.
- Bulk operations are logged as page changes, not row by row: `TRUNCATE`, `DROP`, `SELECT INTO`, index rebuilds and minimally logged bulk loads (BULK_LOGGED or SIMPLE recovery) show few or no row counts.
- **Table names come from the data file or backup you add.** A `.mdf` or `.bak` that is older than the log does not know tables created later; those show as "object N". Use the newest data file or backup you have.
- `TRUNCATE TABLE` is logged as page deallocation without the table's name, so the Tables column stays empty for it. `ALTER TABLE` names the table and the columns added or removed.
- Logins show as SIDs. A name appears only when this Windows computer can translate the SID; otherwise look the SID up on the server with `SELECT SUSER_SNAME(<sid>)`.

**Limits of the update values**
- A row that existed *before* the log starts has no known starting point, so its update shows "values not available", unless you also give a **full backup that is older than the log** (for example the last full backup before the log backups you read). The explorer then reads the page as it was in that backup and follows the log from there. A backup that is newer than the log is not used for this.
- Page splits are followed: the rows that move to the new page are read from the log's split record. If anything does not fit the old bytes recorded in the log (for example after a log gap or a damaged log), the row is reported as not available instead of being guessed.
- Only heap and clustered-index rows are followed (not index-only changes, and not updates logged as column-set changes).
- Very large transactions: the first 5,000 updated rows per transaction are followed.

**How far back it can look**
There is no fixed time limit. The log holds only what has not been reused yet:
| Recovery model | What stays in the log |
|---|---|
| FULL | Everything since the last *log backup*. Older history is in the `.trn` log backups: give all of them, and the explorer shows the whole chain. |
| BULK_LOGGED | The same, but bulk operations are not logged row by row. |
| SIMPLE | Only the part since the last checkpoint. Often minutes to hours, sometimes less. Log backups do not exist. |

In practice: a database in FULL recovery with regular log backups gives the best history (as far back as you kept the `.trn` files). A busy database in SIMPLE recovery, or one whose log was shrunk, truncated or recreated, may show almost nothing.

**State of the files**
- Works on a detached or copied `.ldf` or on a `.trn` log backup. Use a copy of a live file; SQL Server may keep writing to it.
- Encrypted (TDE) databases and encrypted log backups cannot be read.
- A damaged or partly overwritten log shows what could be read; records before the damage may be missing.
- Not a security audit: the log can be cleared or truncated by an administrator, so a missing entry does not prove nothing happened.

## Repair corrupt data file
*Repair* (left column) checks every page of a damaged data file and restores the tables that can still be read.

**You need** the damaged `.mdf` (add `.ndf` files separated by `;`). Work on a **copy**; the file is only read, never changed.
**You get** a page-by-page health report (sound, empty, damaged, suspect pages, with the first problems listed), and the list of tables that can still be read. Tick tables and restore them to SQL Server or to a `.sql` script, like any other restore (writing the tables out is a Pro action; the scan and the health report are free). Recovered tables get the suffix `_recovered`.

How it works:
- Every 8 KB page is checked for structure: header version and type, the page and file id in the header against where the page is, the slot count, the free-space pointers, the slot array and the length of each record.
- Damaged pages are replaced by empty pages, so the rest of the table is still read. The rows that were on a damaged page are lost.
- If the file header page (page 0) is damaged, the file is still opened, and the file id is taken from the first sound page.
- Each table is read stretch by stretch; a stretch that cannot be decoded is read page by page and the failing page is skipped.

What it cannot do:
- **SQL Server's page checksum is not verified.** A page whose bytes were changed but whose structure is still sound is not flagged in the health report; it shows up only if its rows cannot be decoded, or its values may be wrong. Run `DBCC CHECKDB` on a restored copy when you can. In a test with garbled pages, about 0.1% of the recovered rows had a changed value, and the restore log reports rows it had to leave out because a required column read as NULL. After a repair, **compare key columns with another copy or an older backup** if you have one: rows from a damaged page can show wrong values.
- If the system tables that describe the tables (the catalog) are damaged, table and column names are unknown and nothing can be restored from the file. Restore from a backup instead.
- Only the rows on readable pages come back. Keys, indexes and constraints are not restored. Large values (`varchar(max)` and so on) whose pages are damaged make the rows on the page that points to them unreadable.
- It does not repair the file itself, and it is no substitute for a backup.

## Backup chain doctor
*Backup chain* (left column) reads only the headers of your `.bak` and `.trn` files, so it is fast and needs no SQL Server. Pick the folder with your backups.
**You get** every backup with its type and log sequence numbers, a verdict per database (is there a full backup to start from, does each differential belong to a full backup, do the log backups follow each other without a gap), and a T-SQL script that restores them in the right order. Type a time, for example `2026-12-04 19:30:00`, to restore to a point in time (STOPAT). If a log backup is missing, the page says where the chain breaks and up to which time the database can still be restored.
**Restore to SQL Server** (Pro) runs the same order on a server, as a new database named with a suffix (default `_restored`), so an existing database is never replaced. SQL Server reads the backup files itself, so they must be in a Windows folder it can open. The command line does the same analysis: `salvage chain <folder> [--script] [--stopat "..."]`.
It does not open the data inside a backup, so it cannot tell whether a backup is damaged; use `RESTORE VERIFYONLY` or the Restore page for that.

## More checks
All free, all read-only, none needs SQL Server except the Setup check.
- **Attach help** - give the `.mdf` (and the `.ldf` if it is not next to it), optionally the error message. It checks that the file is a data file and not in use, which SQL Server version wrote it (a file goes to the same or a newer version, never an older one), the header and boot page checksums, and the log, and explains your error number.
- **Error log** - give the ERRORLOG file or the whole `Log` folder (older logs are read first, so a restart after a crash is recognised). It lists damage (errors 823/824/825, suspect databases), full log or disk, crashes and restarts without a clean shutdown, failed backups and the time of the last backup per database, slow I/O, deadlocks and many failed logins, each with a plain explanation.
- **Setup check** - enter the server name, optionally a backup file or folder. It checks `sqlcmd`, the connection, your rights (a restore needs sysadmin or dbcreator), where the server puts new files and the free space, and whether SQL Server can open your backup. Only queries and `RESTORE HEADERONLY` are sent.
- **Ransomware** - give the data file, also under the name ransomware gave it. Every page is sorted into intact, empty, damaged and encrypted-looking (random content), with a map of where the encrypted parts are and what pattern it follows (whole file, start or end only, or regular blocks). Then use **Repair** to read the tables from the intact pages. It cannot say which ransomware it was; free decryptors for some families are listed at nomoreransom.org.

## What is new in 1.3
- **Backup chain doctor** with a restore script, restore to a point in time, and **Restore to SQL Server** (Pro).
- **Full plus differential**: pick a full backup and its differential together, and the tables come out as they were when the differential finished.
- **Attach help, Error log, Setup check and Ransomware check** pages.
- **Help** is now a page in the left column with separate cards for the guide, the contact address and the version, and the guide opens correctly in the Windows browser when the app runs under WSL.
- **Editions**: the file-size limits stay. Writing the repaired tables out, Restore to SQL Server and Excel/HTML output are now Pro; everything else, including CSV and script output, is free.

## What is new in 1.2
- **Help**: a built-in guide, one page per feature, opened in your browser (also *Help for this page* on every page).
- **Damaged backups and logs** are read as far as possible, with a clear warning of what is lost; **Repair** needs no log.
- **Undo script** in the Log explorer: a T-SQL script that reverses selected transactions.
- **Large values on damaged pages**: NULL by default, or keep the part that can be read.
- **Export to CSV** from every restore page.
- **Lost catalog**: tables are found by scanning the pages; give another copy of the database to get the real names and columns.

The details of each are in the Help (the *Help* page in the left column).

## Limitations
Restore from a backup:
- Typed XML: the schema collection is not recreated.
- Computed columns that call user functions, and defaults that use sequences, are skipped with a warning.
- `MAX` and `xml` columns are made nullable on the target.
- User CLR types are restored as NULL.
- `char` and `varchar` assume code page 1252.
- Partitioned tables lose their partition function and scheme.
- TDE (encrypted) backups are not supported. A differential backup is read together with its full backup.
- The first open of a very large compressed backup with *Fast open* off decompresses everything once.
- Script file output has no resume, parallel tables or streams.
- Memory for the page index grows with the size of the backup. Multi-terabyte backups are not yet tested.

Recovery and the log explorer: see [When data cannot be recovered](#when-data-cannot-be-recovered) and [Log explorer](#log-explorer).

**No warranty.** TableSalvage is provided as it is. It never modifies your source files, but you are responsible for checking recovered data before relying on it, and for keeping backups.

## Licensing
Most features are free. The Free version reads backups and data files up to **500 MB** (`.bak`, `.mdf`, `.ndf`) and log files up to **250 MB** (`.ldf`, `.trn`); a bigger file is rejected with the message that it is not supported in the Free version. **Pro** removes the size limits and adds three actions: writing the repaired tables out, restoring a backup chain to a SQL Server, and Excel and HTML report output (see [Editions](#editions)). The limits apply to the app and to the command line tool alike.

A Pro license is a certificate file (`.tslic`) tied to one computer:

1. In the app, open the **Help** page in the left column and click *Edition and license* on the Version card (or click the FREE/PRO badge at the top right). It shows this computer's **hardware signature**, for example `3F9A1-C07B2-9D4E5-A1B60`.
2. Click *Email license request*, or copy the text and write to **pailogix@outlook.com**. A certificate works only on the computer it was issued for, and may have an expiry date.
3. You get a `.tslic` file back. In the same window click *Install certificate...* and pick it. The app checks the signature, the computer and the expiry date, and keeps a copy in `~/.tablesalvage/license.tslic` (on Windows `%USERPROFILE%\.tablesalvage\`).

The hardware signature is a hash of the operating system's machine id. It changes when the operating system is reinstalled; write to the same address for a new certificate.

## Fast open for large backups
Backups of 2 GB and more are opened without scanning them (the box *Fast open for large backups* is ticked by default). Every backup file stores each database file as one stretch with rising page ids. At open, TableSalvage reads one sample per 128 MB (an "anchor"); a page is then found by halving the stretch between two anchors, which takes a handful of block reads. Compressed files are entered at any position by searching for a block header and confirming it from the headers that follow. If a backup does not have this shape (database files interleaved, page ids not rising) the whole backup is scanned instead, and the log says why.
In this mode the page map is not complete: the page count is not shown and the completeness check samples allocation pages. Untick the box to force the full scan (it is cached afterwards).
Validated on a 14.8 GB compressed backup: it opens in 20-33 s, and the restored tables are identical to a full-scan restore.

## Performance
Test database of 10M clustered rows, 5M heap rows and 1,500 rows with ~1 MB large values, compressed backup, one laptop (SQL login):

| Streams per table | BigClustered load | BigHeap |
|---|---|---|
| 1 | 1:40 | 42 s |
| 4 | 37.6 s | 16.5 s |
| 8 | 26.8 s | 13.4 s |

More streams give diminishing returns once the CPU is busy decoding. The restored content was identical to a restore with SQL Server itself (row counts and column checksums).

## Roadmap
- For multi-terabyte backups: larger compressed block sizes, resume inside a single huge table, lower memory use of the page index.
- A code-signed Windows exe.

## Support
Questions, license requests and problem reports: **pailogix@outlook.com**, or open an issue in this repository.
When you report a problem, please include the TableSalvage version (*Help* page, Version card), the SQL Server version, the type of file you opened (`.bak`, `.mdf`, `.trn`...), and the text from the log in the window. Please do not send backups or data files that contain private data.

TableSalvage works offline. It does not collect or send any data; it only talks to the SQL Server you point it at.

## License
TableSalvage is free software for personal and commercial use under the terms in [LICENSE.txt](LICENSE.txt). Third-party components are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). The source code is not published.
