# Choose your installation path

Use a stable release for an installation. The wiki helps you find the correct guide; exact instructions remain in the repository so they can be reviewed with the corresponding application version.

| Destination | Start here |
| --- | --- |
| Windows 10 22H2 x64, build 19045 | [Step-by-step Windows installation](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_INSTALL.md) |
| Windows 11 x64 | [Step-by-step Windows installation](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_INSTALL.md) |
| Supported x86-64 Linux host or Linux VM | [Linux installation](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/INSTALL.md) |
| Existing data moving to a new computer | [Backups and migration](https://github.com/prsmith777/ALPR-Database-Community/wiki/Backups-and-migration) |

## Windows

Download the **Windows-x64-Setup.exe** asset from the [latest stable release](https://github.com/prsmith777/ALPR-Database-Community/releases/latest) on the computer or VM where ALPR will run. Setup provides fresh installation, verified backup import, retained-data recovery and in-place update options. It installs the required components and automatic services; Docker and WSL are not required.

The Windows guide explains the exact Setup choices, initial password, first login, local-network access, backups and future UI updates. For service, architecture or recovery details, use [Native Windows maintenance](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_NATIVE.md).

From v0.1.54, fresh installs and migrations let you select the application and database ports in Setup. If the original Docker application uses port 3000, choose an unused native application port such as 3001. Windows installs a separate PostgreSQL 17 cluster; it does not replace the original Docker database. Later application-port changes are available in **Settings → General → Windows connection ports**, with automatic restart and a link to the new address. Update Blue Iris's destination port after changing it. See the [Windows port and migration guidance](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_INSTALL.md).

From v0.1.55, the same General card also provides **Local PostgreSQL port**. Changing it coordinates PostgreSQL and ALPR restarts while keeping your browser address, Blue Iris URLs, credentials, records and images. The database remains local. Failed or interrupted changes restore the original configuration, and later updates, software rollback and retained-data reinstall preserve the selected port. Restart Windows once after updating from an older release if the control asks for activation.

From v0.1.56, Setup can export the original Docker database before creating a native installation. Choose **Move an existing ALPR database and images → Back up original Docker ALPR…**, then review the selected source and record count. For Docker on Linux, export on the source host and copy the verified folder to Windows. Follow the [migration guide](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/DOCKER_TO_WINDOWS_MIGRATION.md); the target must be empty and histories are not merged.

## Linux

Follow the [README quick start](https://github.com/prsmith777/ALPR-Database-Community#linux) and [Linux installation guide](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/INSTALL.md). The verified bootstrap installs supported prerequisites and runs the guided installer. Review the explicit [host compatibility matrix](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/COMPATIBILITY.md) first.

From v0.1.53, successful fresh Linux installations and activated migration targets set up the restricted Software Updates helper automatically on systemd hosts, including startup after reboot and a verified heartbeat. Matching existing helpers are preserved. If setup needs attention, ALPR stays installed and prints the manual recovery command. See [Linux browser updates](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/UPDATES.md#browser-update-page).

## After installation

Open **Help** in ALPR for the searchable User Guide and its downloadable PDF. **Settings → Release** identifies the running version. Configure cameras and integrations deliberately, and review **Settings → Software Updates** for later stable releases. The latest release also provides the standalone User Guide PDF.

For an older version, open its [release page](https://github.com/prsmith777/ALPR-Database-Community/releases), select the tag and use that tag's `docs` directory. Avoid applying instructions from moving `main` to an unrelated older installation.
