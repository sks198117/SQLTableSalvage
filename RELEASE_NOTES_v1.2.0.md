# TableSalvage 1.2.0

**New licensing: every feature is free.** The Free version now has all modules (restore tables, recover dropped tables, recover deleted rows, log explorer, repair corrupt data file). It reads files up to **500 MB** (`.bak`, `.mdf`, `.ndf`) and **250 MB** (`.ldf`, `.trn`); a bigger file is rejected with the message that it is not supported in the Free version. **Pro** (a license certificate: pailogix@outlook.com) removes the size limits. The limits apply to the command line tool too.

**New**
- **Help** (Help menu, and *Help for this page* on every page): a built-in guide with one page per feature. It opens in your browser and works offline.
- **Damaged or incomplete backups**: a cut-off, garbled or zeroed `.bak` is read as far as possible. A banner says what is wrong, tables with missing pages are shown in amber, and the readable rows are restored. Rows are never guessed.
- **Damaged or missing transaction log**: the Log explorer reads a damaged `.ldf` or a chain of `.trn` files as far as it can and warns exactly what is lost (damaged blocks, a missing virtual log file, a cut-off file, wiped records, gaps between log backups). Repair needs no log at all.
- **Undo script** (Log explorer): select transactions and save a T-SQL script that reverses them, newest first, in one transaction that rolls back if the data is no longer as the log says.
- **Large values on damaged pages**: damaged `varchar/varbinary(max)` values are written as NULL and counted in the log, or, with a new option, restored as far as they can be read.
- **Export to CSV**: restore any table to CSV files (UTF-8, RFC 4180, NULL as an empty cell, binary as hex) instead of loading it into SQL Server.
- **Lost catalog**: when SQL Server's system tables are damaged, Repair finds the tables by scanning the pages. Give a healthy copy or an older backup of the database to get the real table names and columns; without one the columns are guessed from the data (the log says how reliable each guess is).

**Fixed**
- The health check no longer calls unused pages that hold leftover bytes "damaged".

**Download:** `TableSalvage.exe` (Windows 64-bit, no .NET install needed).
SHA-256: `86b782fb260b0385106e801b2815f2b19af88ae76a2e4b5df967065c9f3cf2f3`

Windows may show a SmartScreen or Smart App Control warning because the exe is not code-signed yet. See the README, section *Install*.
