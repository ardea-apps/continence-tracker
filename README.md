# Continence Tracker v1.3.7

A standalone, mobile-friendly HTML application for tracking urinary leakage using individual dry and wet pad weights. No account, server, database, external library or network API is required.

## Features

- When no pad is active, the main screen shows **Start New Pad**. Enter the actual dry weight, select Day/Night, and select **Start Pad**.
- When a pad is active, the same area shows **Close Current Pad**. Enter the actual wet weight and select **Close Pad**.
- After closing, the completed entry is saved to History and the **Start New Pad** form appears immediately, with no intermediate confirmation or page navigation. The app remembers which state it is in when reopened.
- Add optional notes when closing a pad to record events or observations during that pad period. Notes are visible in History and can be edited later.
- Enter historical completed measurements manually, including optional notes; edit or delete them later.
- Edit or discard an active measurement.
- Day/Night classification, with a suggested opposite period for the next pad (editable).
- Collapsible History grouped by removal date; daily totals and expandable details.
- Daily calendar-date totals in History and 7-, 14-, and 28-cycle averages expressed in grams per 24 hours, with a separate collapsible Day/Night breakdown.
- JSON backup and restore, including completed measurement notes and active measurements; CSV export of completed measurements with a Notes column.
- Compatible with existing version 1.0 data and JSON backups.

## Calculations

Net weight = wet weight − dry weight, in grams. Each pad is weighed individually; no pad profiles or default weights are needed. All of a completed pad's net weight belongs to its removal date (including when use spans midnight). Daily totals sum all completed measurements for each removal date and remain visible in History. The main summary instead uses **completed morning-to-morning measurement cycles**. A cycle starts when a Night pad is removed and ends at the next Night pad removal on the following calendar date. It includes all pads removed strictly after the starting boundary and through the ending boundary, inclusive. For a window of up to the last 7, 14, or 28 valid cycles, the app sums all net pad-weight gains, divides by the total elapsed hours between cycle boundaries, and multiplies by 24. This produces a **24-hour-equivalent rate in grams per 24 hours**, not a precisely observed midnight-to-midnight loss. Day/Night components are calculated from the same cycles and elapsed time, so the components add to the total; they are not standardized Day or Night leakage rates. Unclassified entries remain included as Other. The latest completed cycle is eligible immediately after its closing Night pad is recorded, including if that happens today.

The app requires matching start/removal timestamps for every pad in a cycle, consecutive calendar dates for its Night boundaries, a plausible 16–32-hour boundary interval, and no unexplained gaps longer than 90 minutes or significant overlaps between recorded pads. Short pad-free intervals such as bathing are allowed; any leakage while not wearing a pad cannot be captured. Incomplete or irregular cycles are excluded from rolling summaries (but their measurements remain in History). Older entries without timestamps remain in History but cannot form verified cycles. Each primary card shows the number of complete cycles it could use, potentially fewer than its target; if there are no complete cycles it shows a dash. An edited or restored record may change which cycles qualify.  Pad-weight gain is a proxy for leakage and may include other moisture.

## Running and publishing

Open `index.html` in a modern browser for local testing. Browser storage for local files varies by browser. For consistent use, host the app on GitHub Pages.

1. Create the `continence-tracker` repository under `ardea-apps` (or use the existing repository).
2. Upload `index.html`, the icon assets, `README.md` and `HOW_TO_USE.md` to the repository root.
3. In Settings → Pages, deploy from the main branch, root folder.
4. Open the resulting Pages URL, or `https://ardea-apps.garcez.net/continence-tracker/` if that custom domain is configured.
5. Do not list this personal app on the public apps index if you prefer an unlisted link. An unlisted URL is not access control.

Works with modern desktop and mobile browsers. On iPhone, Safari's Share → Add to Home Screen can provide convenient access with the included Apple touch icon; verify storage and restore a backup if the home-screen app starts with empty data.

## Release v1.3.7 changes

The main average cards now show “cycles” on its own line below the 7/14/28 count, and their average values are formatted to one decimal place. Calculation precision and all stored values remain unchanged.

As introduced in v1.3.6, the three primary summary cards show only total leakage averages. Day and Night contributions have moved to a separate **Day / Night breakdown** section, collapsed by default. The underlying 24-hour-equivalent calculations, morning-to-morning cycle rules, History, measurement workflow, notes, storage format, JSON backup/restore, CSV export, and icon assets are unchanged.

## Backup filenames

JSON backups use a timestamped filename in local time, in the format `continence-tracker-backup-YYYY-MM-DD_HHMMSS.json` (for example, `continence-tracker-backup-2026-11-21_143527.json`). This allows multiple backups on the same day to have different names. The timestamp changes the filename only, not the backup contents or restore procedure. Older JSON backups remain supported. Backups are ordinary, unencrypted files; save them securely.

## Storage and privacy

All measurements are kept in browser localStorage under the existing key `continence-tracker-v1`. GitHub hosts code only. Each browser/device/origin maintains its own dataset. There is no automatic synchronization. Local file and hosted storage are separate. Clearing website data or browser storage may erase records. JSON/CSV files are not encrypted; keep them in a secure location and never commit personal data to GitHub. Other scripts on the same web origin may have access to browser storage; local storage is not a security boundary between apps on that origin.

## Upgrade from v1.0 or v1.1

Export a JSON backup before replacing the HTML. Version 1.3.6 reads the existing storage key and accepts backup schemas 1, 2 and 3. Existing completed and active measurements retain their weights, dates and timestamps; missing Day/Night classifications remain unclassified until edited. Old pad names are preserved where available. New backups use schema 3 to preserve the period field; older versions cannot read them. Rolling averages use the most recently completed and verifiable morning-to-morning cycles, including one ending today. Version 1.3.6 uses a single adaptive main screen: close the current pad first, then start a replacement. It also places this workflow above the averages. The existing storage key and schema version are unchanged; completed entries may now include an optional `notes` string.

When moving from a local file to the hosted app or between devices, export a backup from the source browser, open the destination app and restore it. Restore replaces the destination dataset, not merges it. Use one primary device to avoid conflicting records.

See [HOW_TO_USE.md](HOW_TO_USE.md) for the daily workflow.

## Release files

`continence-tracker-v1.3.7.html` and `index.html` are identical. Use the versioned file for archiving and `index.html` for deployment.
