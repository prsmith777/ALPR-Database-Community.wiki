# Backups and migration

Keep an independent backup before moving an installation. A normal updater's recovery snapshot and a portable migration bundle serve different purposes.

## Windows backup and updates

- [Create a portable Windows backup](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_NATIVE.md#create-the-backup-on-windows): use **ALPR Migration Backup** from Windows Start. Keep the entire verified output folder on a separate protected destination.
- [Update an existing Windows installation](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_INSTALL.md#update-an-existing-windows-installation): the normal UI update creates its recovery backup automatically. A manual migration export is not required for every update.
- [Windows maintenance and rollback](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_NATIVE.md#native-maintenance): complete real-use checks and accept the update. Rollback restores the earlier snapshot and discards newer writes.

## Move to Windows

- [Create the portable backup on Linux](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_NATIVE.md#create-the-backup-on-linux).
- [Import and cut over on Windows](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_NATIVE.md#restore-and-cut-over).

Copy the complete verified migration folder, including image files, settings/authentication where present, and manifests. A database dump alone is not the complete Setup bundle. Do not copy PostgreSQL physical data files between operating systems. Pause source ingestion for the move and retain the source until destination checks are accepted; Setup does not switch camera traffic.

## Move to Linux or maintain Linux

- [Guided Linux migration](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/MIGRATION_GUIDE.md).
- [Linux update and recovery runbook](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/UPDATES.md).

Backups contain private records, images, settings and authentication information. Store them securely; do not attach them to public issues or Discussions.
