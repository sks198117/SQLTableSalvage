# TableSalvage 1.3.0

**New: check your backups, and five new pages.** Most of this release is about knowing what you can restore before you need it, and about finding out what is wrong when something already failed.

**New**
- **Backup chain**: reads the headers of your `.bak` and `.trn` files and tells you, per database, whether a restore would work: a full backup to start from, differentials that belong to it, log backups without a gap. It prints the restore order as a T-SQL script, also up to a point in time (STOPAT), and says where a chain breaks. **Restore to SQL Server** (Pro) runs that order on a server as a new database with a name suffix, so nothing existing is replaced.
- **Full plus differential**: open a full backup together with its differential and the tables come out as they were when the differential finished.
- **Attach help**: why SQL Server refuses a data file (wrong version, damaged header or boot page, file in use, missing log), with an explanation of your error number.
- **Error log**: turns an ERRORLOG (or the whole Log folder) into a short list: damage, crashes and unclean restarts, failed backups, slow disk, deadlocks, failed logins, each with what to do.
- **Setup check**: tests `sqlcmd`, the connection, your rights, the folders and free space, and whether SQL Server can read your backup files.
- **Ransomware check**: sorts every page of a data file into intact, empty, damaged and encrypted-looking, shows a map of where the encrypted parts are, and points you to Repair for the intact part.
- **Help** is now a page in the left column with three separate cards: the guide, the contact address and the version. The built-in guide also opens correctly in the Windows browser when the app runs under WSL.

**Editions**
- The file-size limits are unchanged: `.bak`/`.mdf`/`.ndf` up to 500 MB and `.ldf`/`.trn` up to 250 MB in the Free version.
- Three actions are now **Pro**: writing the rescued tables out in Repair (the page check, health report and table list stay free), Restore to SQL Server in Backup chain (analysis and script stay free), and Excel and HTML report output (SQL Server load, script and CSV stay free). A Pro-only action stops with a message that says so; nothing is changed. Everything else is free. Pro license: pailogix@outlook.com.

**Command line**
- New: `salvage chain`, `salvage errorlog`, `salvage setup`, `salvage attach`, `salvage ransomware`.

**Download:** `TableSalvage.exe` (Windows 64-bit, no .NET install needed).
SHA-256: `8ad6fdebaf255f5c1308def1d886c1a36f2c537615cefa9d2f6ba73ed1f96522`

Windows may show a SmartScreen or Smart App Control warning because the exe is not code-signed yet. See the README, section *Install*.
