# ALPR Database Community documentation

ALPR Database Community runs natively on Windows 10 22H2 x64 and Windows 11 x64, or with Docker Compose on supported x86-64 Linux hosts. The same application, database schema, authentication and recognition models are shared.

## Start here

- [Step-by-step Windows installation](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_INSTALL.md)
- [Linux installation](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/INSTALL.md)
- [Supported operating systems](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/COMPATIBILITY.md)
- [Docker on Windows or Linux → native Windows](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/DOCKER_TO_WINDOWS_MIGRATION.md)
- [Backups and Linux-to-Windows migration](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_NATIVE.md#cross-platform-import)
- [Linux migration](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/MIGRATION_GUIDE.md)
- [Latest stable release and installers](https://github.com/prsmith777/ALPR-Database-Community/releases/latest)
- [Community roadmap](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/COMMUNITY_PRODUCT_ROADMAP.md)

The searchable user guide and downloadable PDF are available under **Help** in ALPR. Use **Settings → Release** to identify your installed version and **Settings → Software Updates** for supported updates.

## Wiki navigation

- [Installation](https://github.com/prsmith777/ALPR-Database-Community/wiki/Installation)
- [Backups and migration](https://github.com/prsmith777/ALPR-Database-Community/wiki/Backups-and-migration)
- [Troubleshooting and FAQs](https://github.com/prsmith777/ALPR-Database-Community/wiki/Troubleshooting)

Detailed instructions are maintained in the versioned repository guides linked above. For an older installation, use the documentation at its release tag.

## Get help safely

Use [Discussions](https://github.com/prsmith777/ALPR-Database-Community/discussions) for setup questions and the [bug report form](https://github.com/prsmith777/ALPR-Database-Community/issues/new?template=bug_report.yml) for reproducible problems. Public reports must exclude passwords, API keys, real plates, camera images, private addresses and database contents. Report suspected vulnerabilities [privately](https://github.com/prsmith777/ALPR-Database-Community/security/advisories/new).

## Adjustable columns and compact Actions

From Community v0.1.58, drag a header divider in Recognition Feed or Plate Database to resize its column. Widths save automatically and separately for each table in this browser. Double-click a divider to reset one column, or use **Reset widths** for the full layout. Keyboard users can focus a divider and use Left/Right arrows, with Shift for larger steps.

Narrow text uses an ellipsis and shows the full value on hover. Minimum widths keep controls usable; wider tables scroll horizontally. **Actions** starts as a compact **⋯ menu** with full action names. Widen its column to restore the individual icons. See [User Guide 3.26](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.58/ALPR-Database-Community-User-Guide-3.26.pdf).

## Plate review and State/Country

From Community v0.1.57, use **Settings → General → Show State/Country column → Save Changes** to enable the optional column in Recognition Feed and Plate Database. It is off by default. Operators and administrators can enter a value manually or select **Previous entries**. Reads of the same effective plate share the value; OCR does not populate it.

Administrator corrections start with batch correction and recurring misread aliases enabled. Review the scope and preview affected reads before applying a batch. See [the current release guide](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.58/docs/COMMUNITY_PRODUCT_ROADMAP.md#plate-review-and-statecountry) and [User Guide](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.58/ALPR-Database-Community-User-Guide-3.26.pdf).
