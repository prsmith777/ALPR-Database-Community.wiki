# Backups and migration

Keep an independent backup before moving an installation. A normal updater's recovery snapshot and a portable migration bundle serve different purposes.

## Choose the correct source backup

| Source | Tool |
| --- | --- |
| Native Windows Community | Windows Start → **ALPR Migration Backup** |
| Original or Community in Docker Desktop on Windows, from v0.1.56 | Windows Setup → **Move an existing ALPR database and images** → **Back up original Docker ALPR…**, or Windows Start → **ALPR Docker Migration Backup** |
| Original or Community in Docker on Linux, from a prepared v0.1.56+ checkout on the source host | `./alpr-community migrate export-docker` |
| Linux PostgreSQL outside Docker | [Advanced Linux portable backup](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_NATIVE.md#create-the-backup-on-linux) |

The native backup shortcut exports the native database. Installing an empty native application does not make that shortcut export an older Docker database.

## Move Docker on Windows or Linux to native Windows

Follow the [Docker-to-Windows migration guide](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/DOCKER_TO_WINDOWS_MIGRATION.md). Select the original application and its PostgreSQL container, review the source type and plate-read count, and pause Blue Iris ingestion and all other writers. Keep ingestion paused until the Windows import is verified.

The exporter briefly stops only the selected application, verifies the logical database dump plus images, settings and authentication, and restores the application's original running/stopped state. Source volumes and ports remain available. Copy the entire completed backup folder from Linux to Windows, including manifests.

In Windows Setup choose **Move an existing ALPR database and images** and select that folder. Native Windows uses its own PostgreSQL 17 cluster. Keep the old Docker ports and choose an unused native application port, such as 3001 if Docker uses 3000; normally use 5433 for the native database.

The target must be empty. Histories are not merged. If native Community already has new records, preserve a separate native backup and the Docker export; use a clean computer/VM for migration verification or plan replacement while retaining both datasets. Do not delete newer records to make an import fit.

Keep the original source and backup until sign-in, historical records, representative images, settings and a controlled new read are verified. Switch Blue Iris deliberately. If ingestion resumed on the old source after export, create a fresh export before cutover to include later reads. Never copy physical PostgreSQL cluster files between operating systems.

## Normal Windows updates

[Settings → Software Updates](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_INSTALL.md#update-an-existing-windows-installation) creates its recovery backup automatically. A manual migration export is not required for every update. Complete real-use checks and accept the update. [Rollback](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_NATIVE.md#native-maintenance) restores the earlier snapshot and discards newer writes.

## Move to Linux or maintain Linux

- [Guided Linux migration](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/MIGRATION_GUIDE.md).
- [Linux update and recovery runbook](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/UPDATES.md).

Backups contain private records, images, settings and authentication information. Store them securely; do not attach them to public issues or Discussions.
