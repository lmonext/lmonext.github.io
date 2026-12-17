# Maintenance and backup

1. [Maintenance mode](#1-maintenance-mode)
2. [Creating a backup](#2-creating-a-backup)
3. [Managing backups](#3-managing-backups)
4. [Restoring](#4-restoring)

---

## 1. Maintenance mode

In the **Maintenance** tab you switch on **maintenance mode**. Visitors then see a maintenance page instead of the league pages. The admin area remains fully usable. The current state is shown directly above ("ACTIVE" or "INACTIVE").

Use maintenance mode, for example, during an update or a restore.

---

## 2. Creating a backup

In the **Backup** tab you back up the database. The archive ends up in the `store/` folder.

| Option | Meaning |
|---|---|
| **Backup type: Complete** | Structure and data of the tables |
| **Backup type: Data only** | only the contents |
| **File type** | Format of the backup (unavailable formats are marked) |
| **Table selection** | all or individual tables; with **Select all** and **Clear all selections** you toggle everything |

**Create backup** starts the backup. Uploaded **team logos** are automatically backed up as a separate ZIP in the same place. This requires the PHP extension `ZipArchive`. If it is missing, the database is still backed up, just not the logos.

> **Tip:** Create a backup before updates, before merging teams and before deleting leagues. Also download the file from the server via FTP and keep it somewhere else.

---

## 3. Managing backups

Under **Backup management** you set the **maximum number of backups**. If it is exceeded, LMOnext automatically deletes the oldest backup. `0` means unlimited.

You delete individual backups with **Delete backup** (after confirmation).

---

## 4. Restoring

In the **Restore** tab you select a backup and start the complete restore with **Start restore**.

> **Caution:** This **overwrites** the existing data. LMOnext asks for confirmation first. If needed, create a current backup first.

Good to know:

- If the backup was created with a different **table prefix**, LMOnext automatically rewrites it to the currently configured prefix and tells you.
- If **team logos** belong to the backup, they are restored as well.
- Files that were not created by LMOnext itself (for example an SQL export from phpMyAdmin) are usually recognized and rejected by LMOnext, because the `DROP TABLE IF EXISTS` statement is missing before the tables.
