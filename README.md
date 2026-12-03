# TableSalvage

**Recover SQL Server tables and deleted rows.**

TableSalvage gets data back out of SQL Server files without a restore of the whole database:

- **Restore tables from a `.bak`** - pick one or many tables from a backup file and load them into a server (or write a script). The database itself is never restored, so a 500 GB backup is no problem when you need one table.
- **Recover deleted data** - bring back dropped and truncated tables and deleted rows from a detached data file (`.mdf`/`.ndf`), its transaction log (`.ldf`), or a full backup plus log backups (`.trn`).

It is a Windows desktop app. Your backups and data files are only read, never changed: recovered data is written to new tables or to a script file.

> Contact for licenses and support: **pailogix@outlook.com**

## Editions

| | Free | Pro |
|---|:---:|:---:|
| Restore tables straight from a `.bak` (plain, compressed, striped) | yes | yes |
| Recover deleted data (dropped tables, deleted rows, log, log backups) | - | yes |
| Repair corrupt data file | - | planned |

A Pro license is a small certificate file tied to one computer. See [Licensing](#licensing).

## Contents
[Install](#install) · [Quick start](#quick-start) · [Which option do I need?](#which-option-do-i-need) · [Restore tables](#restore-tables-from-a-bak) · [Recover deleted data](#recover-deleted-data-pro) · [Limitations](#limitations) · [Licensing](#licensing) · [Support](#support) · [Performance](#performance) · [Roadmap](#roadmap)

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
1. Start TableSalvage. The **dashboard** shows what you can do.
2. **Restore a table:** *Restore tables* > *Browse...* > pick the `.bak` > *Open backup* > tick the tables > choose the target (SQL Server or script file) > *Restore ticked tables*.
3. **Recover deleted data (Pro):** *Recovery > Recover deleted data* > pick the `.mdf` (and its `.ldf` if it is not next to it) > *Scan data file* > tick what you want > restore.

## Which option do I need?
| What happened | What to open | Read this |
|---|---|---|
| A table (or rows) in the *current* database is wrong, and you have a backup from before | **Restore tables** with that `.bak` | [Restore tables](#restore-tables-from-a-bak) |
| Rows were deleted, the database is still running | Stop writing to it if you can, then detach or copy the `.mdf` + `.ldf` and open them in **Recover deleted data** | [Recover deleted data](#recover-deleted-data-pro) |
| Rows were deleted and you have a full backup and log backups | **Recover deleted data** with `full.bak;log1.trn;log2.trn` in the path box | [Recover deleted data](#recover-deleted-data-pro) |
| A table was dropped or truncated | **Recover deleted data** with the `.mdf` | [Recover deleted data](#recover-deleted-data-pro) |
| The data file is damaged | Planned: *Repair corrupt data file* | [Roadmap](#roadmap) |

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

## Recover deleted data (Pro)
*Recovery > Recover deleted data* reads a detached `.mdf`/`.ndf` directly (no SQL Server needed). An `.ldf` next to it is found automatically. Several `.ndf` files or log files are separated by `;`.
The restore options are the same as for a backup. Recovered tables get the suffix `_recovered` by default.

Each entry in the list says where its rows come from. **Recovered entries are shown in amber, and the live table of the same name is shown in black: tick the amber one.**

| Entry in the list | What it is | Needs |
|---|---|---|
| (recovered) | A table that was dropped, or the old pages of a truncated table. Columns come from the deleted catalog rows; pages are matched to the definition by trial decoding | The pages not yet reused |
| (deleted rows) | Rows deleted but still on the page as ghost records (SQL Server removes them seconds to minutes later) | Ghost cleanup not yet run |
| (deleted rows, from log) | Rows of committed DELETE transactions, read from the transaction log, with time, session and login of each delete | The `.ldf`, records not yet overwritten |
| (deleted rows, carved from pages) | Rows whose bytes are still in a page after the slot was removed. Accepted only when the bytes decode exactly with the table's columns; copies of live rows are removed | The data file only |
| (rows as they are now) | The table as it is in the file today | - |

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

## Limitations
Restore from a backup:
- Typed XML: the schema collection is not recreated.
- Computed columns that call user functions, and defaults that use sequences, are skipped with a warning.
- `MAX` and `xml` columns are made nullable on the target.
- User CLR types are restored as NULL.
- `char` and `varchar` assume code page 1252.
- Partitioned tables lose their partition function and scheme.
- Differential backups and TDE backups are not supported.
- The first open of a very large compressed backup with *Fast open* off decompresses everything once.
- Script file output has no resume, parallel tables or streams.
- Memory for the page index grows with the size of the backup. Multi-terabyte backups are not yet tested.

Recovery: see [When data cannot be recovered](#when-data-cannot-be-recovered).

**No warranty.** TableSalvage is provided as it is. It never modifies your source files, but you are responsible for checking recovered data before relying on it, and for keeping backups.

## Licensing
Restore tables is free. The recovery modules need a **Pro license**: a certificate file (`.tslic`) tied to one computer.

1. In the app, open *Help > Edition and license* (or click the FREE/PRO badge). It shows this computer's **hardware signature**, for example `3F9A1-C07B2-9D4E5-A1B60`.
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
- **Repair corrupt data file:** rescue the readable data from a data file with damaged pages (Pro).
- For multi-terabyte backups: larger compressed block sizes, resume inside a single huge table, lower memory use of the page index.
- A code-signed Windows exe.

## Support
Questions, license requests and problem reports: **pailogix@outlook.com**, or open an issue in this repository.
When you report a problem, please include the TableSalvage version (*Help > About*), the SQL Server version, the type of file you opened (`.bak`, `.mdf`, `.trn`...), and the text from the log in the window. Please do not send backups or data files that contain private data.

TableSalvage works offline. It does not collect or send any data; it only talks to the SQL Server you point it at.

## License
TableSalvage is free software for personal and commercial use under the terms in [LICENSE.txt](LICENSE.txt). Third-party components are listed in [THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt). The source code is not published.
