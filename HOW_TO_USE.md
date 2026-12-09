# Continence Tracker v1.3.7 — How to use

## 1. Start a new pad (when none is active)

1. Weigh the actual dry pad before putting it on.
2. Open Continence Tracker and enter its dry weight in grams and select Day or Night.
3. Check the automatically populated start date and time; change them if necessary.
4. Select **Start Pad**. The active measurement is saved in this browser, even if you close the app.

## 2. Close the current pad, then start the next one

**First: complete the used pad.**

1. Remove the current pad and weigh it wet.
2. Open the app. The active pad’s saved dry weight is shown.
3. Check the removal date and time (defaults to now).
4. Enter the used pad’s wet weight and, optionally, a note about anything that happened while wearing it (for example, coughing, exercise, or unusual leakage). Tap **Close Pad**.
5. The completed measurement is saved immediately and appears in History under the removal date. The app immediately switches to **Start New Pad**, with no separate page or confirmation.

**Next: start the replacement pad.**

1. Weigh the new pad dry.
2. On the **Start New Pad** screen, check the Day/Night selection and start date/time.
3. Enter its actual dry weight and tap **Start Pad**.

You can leave the app after completing the old pad and return later to start another. You cannot accidentally overwrite the completed pad by abandoning the second step.

If you are not putting on another pad, simply stop after **Close Pad**. Use **Edit active pad** to correct the current pad’s dry weight, start time or period, or **Discard active pad**, then confirmation, to remove an unfinished entry.

Example: A pad weighs 18 g dry and 26 g wet. Complete it to record 8 g net. Then start a separate measurement for a replacement pad weighing 21 g dry. No preset pad weights are used.

## 3. Read your results

The 7-, 14-, and 28-cycle cards show **grams per 24 hours**, rounded to one decimal place for display (the calculation retains full precision), based on your most recent complete morning-to-morning measurement cycles. A cycle starts when you remove a Night pad and ends at the next Night pad removal on the following date. It includes the intervening daytime pad(s) plus the Night pad removed at the end. The app adds the measured leakage across the included cycles, divides by their **combined actual elapsed time**, then multiplies by 24. So a 26-hour cycle and a 22-hour cycle can be fairly combined without requiring fixed pad-change times. This is an average pad-captured leakage rate, not an exact calendar-day loss. Expand **Day / Night breakdown** below the main cards to see the sun and moon values. They show how much Day and Night measurements contribute to the same 24-hour equivalent; they are not individual standardized Day/Night leakage rates because actual wearing periods vary. If an included pad is unclassified, the Other amount accounts for it. The breakdown is collapsed by default.

Cycles are only included if the app can verify their timing: successive Night pad removals on consecutive dates, a plausible interval, all start and removal timestamps present, and no unexplained pad-free gap longer than 90 minutes. Normal 15-minute bathing intervals are allowed, but leakage without a pad cannot be captured. A cycle is added as soon as the ending Night pad is completed, even if it is still morning. The summary indicates how many usable cycles were found; older untimed historical measurements remain visible but cannot contribute to these averages.

History is still grouped by calendar **pad removal date** (not by measurement cycle), with the original daily totals. Expand History, then a date, to see the pads, notes, and edit controls. Active pads are not counted until closed.

If wet weight is less than dry weight, recheck the measurements. The app does not accept a negative net weight.

## 4. Enter or correct historical data

Expand **History**, then open **Add completed measurement manually**. Enter removal date, both actual weights, Day/Night if known, and any optional notes. Start date/time and removal time are optional. Save. For corrections select **Edit** beside a history entry, adjust the measurements or notes, then **Update measurement**. Notes can be added to older entries that did not originally have any. To delete, tap **Delete measurement**, then **Confirm delete**. Cancel edit to abandon unsaved changes.

## 5. Backup and restore

Open **Backup & data** and select **Export backup (JSON)**. Save the file in a secure folder (on iPhone, Files is one option). It contains all completed measurements (including any notes) and any active measurement. Export regularly and before upgrading, changing devices or clearing browser data. Each JSON backup has a filename with local date and time down to the second, such as `continence-tracker-backup-2026-11-21_143527.json`, so multiple backups on the same day normally have distinct names. This changes only the name, not the backup format or restore procedure.

To restore, select **Restore backup (JSON)**, choose the file, review the entry count, then select **Replace current data**. This replaces the entire current dataset. Export the destination's existing data first if you need to retain it. Version 1.0 and 1.1 backups can be imported. Existing measurements remain unclassified unless a period was already saved. Assign Day/Night through Edit if desired. Version 1.2.2 backups include Day/Night for completed and active measurements; older apps cannot read the new schema.

**Export history (CSV)** saves completed measurements for spreadsheet analysis; it includes the Day/Night period and Notes column and is not a restorable backup.

## 6. Using multiple devices

The app works in modern desktop and mobile browsers. The hosted app code is on GitHub Pages, but measurements are local to each browser/device. No automatic synchronization occurs. To move from local testing to the hosted app (even on the same device), export JSON from the local copy and restore into the hosted copy. Transfer backups between devices only when desired; do not upload backups to GitHub. Keep one primary data-entry device to avoid conflicting records.
