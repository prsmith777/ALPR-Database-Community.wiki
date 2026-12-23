# ALPR Database Community documentation

ALPR Database Community runs natively on Windows 10 22H2 x64 and Windows 11 x64, or with Docker Compose on supported x86-64 Linux hosts. The same application, database schema, authentication and recognition models are shared.

## Start here

- [Step-by-step Windows installation](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/WINDOWS_INSTALL.md)
- [Linux installation](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/INSTALL.md)
- [Blue Iris and Axis camera inputs](https://github.com/prsmith777/ALPR-Database-Community/blob/main/docs/CAMERA_INPUTS.md)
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

## Community 0.1.68

[Release 0.1.68](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.68) fixes update checks that could fail when signing in cleared expired sessions or background workers finished direction tasks. Accepted installations can update in **Settings → Software Updates**.

If Docker v0.1.66 or v0.1.67 is blocked on `user_sessions`, login limits, direction processing or Axis receipts, keep your backup and use the [v0.1.68 recovery instructions](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.68/docs/UPDATES.md#recovering-a-blocked-docker-update). Use this version even if you tried the v0.1.67 launcher. Finish acceptance and installation in the app.

[Windows recovery for v0.1.66](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.68/docs/WINDOWS_NATIVE.md#recovering-a-blocked-v0166-validation) · [User Guide 3.36](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.68/ALPR-Database-Community-User-Guide-3.36.pdf)

## Community 0.1.67

[Release 0.1.67](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.67) verifies expired Axis receipts against the rollback backup and removes an unused dependency flagged by the security scan. Accepted installations can update in **Settings → Software Updates**.

If v0.1.66 is blocked specifically on `camera_input_events`, keep your backup. Follow the [Docker recovery instructions](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.67/docs/UPDATES.md#if-v0166-reports-a-decrease-in-camera_input_events) or [Windows recovery instructions](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.67/docs/WINDOWS_NATIVE.md#recovering-a-blocked-v0166-validation), then finish the upgrade in the app.

[User Guide 3.35 (PDF)](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.67/ALPR-Database-Community-User-Guide-3.35.pdf) · [Preparing for 0.1.67](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.67/docs/UPDATES.md#preparing-for-v0167)

## Community 0.1.66

[Release 0.1.66](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.66) processes events from up to four Axis cameras at once and keeps each vehicle’s events in order. Check **Settings > Integrations > Camera Inputs** for the queue count, oldest wait and import delay. Existing inputs and queued events carry over. Allow time for the database to build indexes during the upgrade.

Read the [update guide](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.66/docs/UPDATES.md), [camera troubleshooting guide](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.66/docs/CAMERA_INPUTS.md) and [User Guide 3.34](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.66/ALPR-Database-Community-User-Guide-3.34.pdf).

## Community 0.1.64 and 0.1.65

[Release 0.1.64](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.64) adds cleanup previews and background processing for large storage inventories. [Release 0.1.65](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.65) adds in-app updates for bundled PostgreSQL on Windows. Check **Settings > Software Updates** after the app restarts and install the database patch if offered.

## Community 0.1.63

[Release 0.1.63](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.63) restores touch scrolling inside long Tags and Cameras dropdowns in mobile Recognition Feed search options. The filter panel keeps the background locked while dropdowns scroll, and its Close button stays accessible above the sticky header. Use **Settings > Software Updates**; no database migrations or manual SQL steps are added. See [the update guide](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.63/docs/UPDATES.md) and [User Guide 3.31](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.63/ALPR-Database-Community-User-Guide-3.31.pdf).

## Community 0.1.62

[Release 0.1.62](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.62) adds confirmed deletion of Axis and Blue Iris camera inputs while preserving saved plate history and images. Deleted inputs stop importing and their HTTP credentials and live MQTT subscriptions are retired. See [camera input setup](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.62/docs/CAMERA_INPUTS.md).

## Community 0.1.61

[Release 0.1.61](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.61) fixes oversized image IDs in read-only Home Assistant displays. Unavailable image IDs now return HTTP 404 without a database overflow error. Camera scope, expiration, revocation and read-only permissions remain enforced. Use **Settings > Software Updates**; this patch adds no SQL migrations. See [display setup](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.61/docs/HOME_ASSISTANT.md) and [User Guide 3.29](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.61/ALPR-Database-Community-User-Guide-3.29.pdf).

## Community 0.1.60

[Release 0.1.60](https://github.com/prsmith777/ALPR-Database-Community/releases/tag/v0.1.60) fixes tracked database upgrades, Blue Iris camera setup, and Home Assistant display access. Use the normal updater; no manual SQL or intermediate release is required. Completed migrations are not replayed, and Blue Iris v2 direction observations remain preserved and visible. See the [versioned update guide](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.60/docs/UPDATES.md).

Blue Iris setup can refresh camera inventory, bind an ALPR alias to its recording short ID, and select an image owner when several reads match. Home Assistant uses expiring, revocable read-only display links with a camera scope and exact parent origin. Create links under **Settings > Home Assistant**; the old IP bypass is retired. See [display setup](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.60/docs/HOME_ASSISTANT.md) and [User Guide 3.28](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.60/ALPR-Database-Community-User-Guide-3.28.pdf).

## Axis camera recognition

Community v0.1.59 adds **Settings > Integrations > Camera Inputs**. Choose Blue Iris or AXIS License Plate Verifier for each camera. Existing Blue Iris cameras appear automatically and continue using their existing alert actions.

Axis can send recognition, plate images and supported scene images through authenticated HTTP push, MQTT, or both. Configure the camera identity, external broker/topic, image storage, optional ROI, movement direction labels and immediate or finalized processing. Durable receipts support retry, transport deduplication and later corrections while preserving original observations and human review. Recognition remains independent of Blue Iris recording.

See [camera setup and compatibility](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.59/docs/CAMERA_INPUTS.md) and [User Guide 3.27](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.59/ALPR-Database-Community-User-Guide-3.27.pdf). Physical Axis camera and firmware validation remains outstanding.

## Adjustable columns and compact Actions

From Community v0.1.58, drag a header divider in Recognition Feed or Plate Database to resize its column. Widths save automatically and separately for each table in this browser. Double-click a divider to reset one column, or use **Reset widths** for the full layout. Keyboard users can focus a divider and use Left/Right arrows, with Shift for larger steps.

Narrow text uses an ellipsis and shows the full value on hover. Minimum widths keep controls usable; wider tables scroll horizontally. **Actions** starts as a compact **⋯ menu** with full action names. Widen its column to restore the individual icons. See [User Guide 3.26](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.58/ALPR-Database-Community-User-Guide-3.26.pdf).

## Plate review and State/Country

From Community v0.1.57, use **Settings → General → Show State/Country column → Save Changes** to enable the optional column in Recognition Feed and Plate Database. It is off by default. Operators and administrators can enter a value manually or select **Previous entries**. Reads of the same effective plate share the value; OCR does not populate it.

Administrator corrections start with batch correction and recurring misread aliases enabled. Review the scope and preview affected reads before applying a batch. See [the current release guide](https://github.com/prsmith777/ALPR-Database-Community/blob/v0.1.66/docs/COMMUNITY_PRODUCT_ROADMAP.md#plate-review-and-statecountry) and [User Guide 3.34](https://github.com/prsmith777/ALPR-Database-Community/releases/download/v0.1.66/ALPR-Database-Community-User-Guide-3.34.pdf).
