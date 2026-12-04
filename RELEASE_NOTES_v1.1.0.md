# TableSalvage 1.1.0

**New**
- **Log explorer (Free)**: read a transaction log (`.ldf`, `.trn`) and see who changed what and when: a filterable grid of transactions with login SID, session, operation, tables and rows inserted, updated and deleted, structure changes (CREATE, ALTER and DROP with column details) and the before/after values of updated rows. Export to CSV. The README lists exactly what it can and cannot show.
- **Repair corrupt data file (Pro)**: checks every page of a damaged `.mdf`/`.ndf` (header, page and file id, slots, records, wiped pages found through the allocation map), then restores the tables that can still be read, skipping unreadable pages. Works when page 0 is damaged. SQL Server's page checksum is not verified, so rows on a garbled page can show wrong values; the restore log reports rows it had to leave out.

**Changed**
- Recovery menu split into clear options, each with a one-line "You need / You get" hint.
- Windows paths work in the Linux/WSL build.

**Free**: restore single tables from a `.bak`, Log explorer.
**Pro** (license certificate: pailogix@outlook.com): recover dropped tables and deleted rows, repair a corrupt data file.

**Download:** `TableSalvage.exe` (Windows 64-bit, no .NET install needed).
SHA-256: `53e282d06ada8e9c5c292c4007ef8fc46b1ca04baae52d89348b0a9977785074`

Windows may show a SmartScreen or Smart App Control warning because the exe is not code-signed yet. See the README, section *Install*.
