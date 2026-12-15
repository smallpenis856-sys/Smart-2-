# Calendar events sync fix

## Base and output

- Base APK: `SmartLauncher-ProgressRing-Removed-signed.apk`
- Base SHA-256: `58fb55bbca0411ac7e830626d7a4b9cb9b18352bf83970b5060d4cae2e93cd81`
- Fixed APK: `SmartLauncher-CalendarSyncFix-signed.apk`
- Fixed SHA-256: `e39496be656239a05c0aace970a464cad157ee259fdf06afbb862ad9960509dd`

## Root cause

`SLAgendaStore.queryCalendarEvents()` contained two redundant instructions that directly instantiated the abstract `java.util.Calendar` class before immediately overwriting the register with `Calendar.getInstance()`:

```smali
new-instance v12, Ljava/util/Calendar;
invoke-static {}, Ljava/util/Calendar;->getInstance()Ljava/util/Calendar;
move-result-object v12
```

When a calendar row was processed, the invalid allocation raised an `InstantiationError`. The method's broad catch-all handler swallowed it and returned an empty/partial list, so Google Calendar instances were never added to the selected date's agenda.

## Fix

`0001-fix-calendar-events-sync.patch` removes only those two invalid `new-instance` instructions. The existing `Calendar.getInstance()` calls now safely create the calendars used to derive each instance's start/end date keys.

No UI, layout, resource, manifest, or unrelated application logic was changed. The existing `CalendarContract.Instances` query, selected-day time bounds, recurring-event expansion, and rendering code are retained.

## Verification

- Reassembled `classes4.dex` with Apktool 2.9.3 / smali 3.0.3.
- Disassembled the rebuilt DEX again: all 253 `smali_classes4` files match the patched source exactly; the only source diff is the two removed instructions.
- Compared uncompressed ZIP entries against the base APK: only `classes4.dex` and signing metadata differ.
- `AndroidManifest.xml`, `resources.arsc`, `classes.dex`, `classes2.dex`, and `classes3.dex` are byte-for-byte unchanged.
- All DEX headers, SHA-1 signatures, and Adler-32 checksums pass.
- Original 4-byte resource alignment and 16-KiB native-library alignment are preserved.
- Official `apksigner` and independent cryptographic checks pass for the JAR/v1 and APK Signature Scheme v2/v3 signatures.
- Signer certificate SHA-256: `d81b7d521f5653fa05b2599f36867f1d768a6425889fbc177eabc2f940f429eb`.

Runtime testing against a physical Android device's Google Calendar provider was not available in the build environment.

## Install note

The fixed APK is signed with a new local certificate. Back up launcher/agenda settings, uninstall the previous modified build, and then install the fixed APK. Grant **Calendar** permission when prompted (or use the existing **Allow Calendar Access** action).

---

# Refresh Calendar, Expense Tracker, and Interview UI removal

## Base and output

- Base APK: `SmartLauncher-CalendarSyncFix-signed.apk`
- Base SHA-256: `e39496be656239a05c0aace970a464cad157ee259fdf06afbb862ad9960509dd`
- Output APK: `SmartLauncher-Refresh-Expenses-Interviews-Removed-signed.apk`
- Output size: `23,673,721` bytes
- Output SHA-256: `2a125c687aac92b15c5dbb550f17b9f4aa56814bd8a163152c33a395e7fd37ec`
- Reproducible source diff: `0002-remove-refresh-expenses-interviews.patch` (apply with `patch -p1` to the base APK's Apktool `-r` decode)

## Changes

- Removed **Refresh Calendar**. When Calendar permission is already granted, the utility footer is not created or added. When permission is missing, the existing **Allow Calendar Access** action remains available. The Calendar event query, selected-date display, and automatic `ContentObserver` refresh are unchanged.
- Removed the complete agenda **Expenses** section: daily/monthly PKR totals, CSV share action, add/edit/log rows and dialogs, its preference toggle, and its section dividers.
- Removed the complete agenda **Interviews** section and its dedicated controls: All/Day filter, message/template manager, CSV import/paste flow, add/edit/follow-up row actions, empty state, and related activity-result handler.
- Removed **Interview Features** from Mod Settings, including the Interviews/WA Business and pre-interview alert toggles, Search WA dialer toggle, default country-code dialog, and WA template manager. The Mod Settings summary now shows only the retained animation-speed status.
- Removed the trailing task-list divider that existed only to separate the deleted sections, and collapsed the duplicate Mod Settings divider left by the deleted Interview section.
- Deleted 56 dedicated, now-unreachable listener/UI classes and their unused accessors/state. Existing stored preferences and legacy backup JSON fields were not wiped or migrated, avoiding destructive data changes. Tasks, Countdown, Prayer, Smart Search behavior, backup handling, and the earlier Progress Ring and Calendar sync fixes are retained.

## Verification

- Reassembled `classes4.dex` with Apktool 2.9.3 / smali 3.0.3; `classes4.dex` now contains 197 classes (`235,656` bytes).
- Disassembled the rebuilt DEX again: all 197 `smali_classes4` files match the patched source byte-for-byte. Replaying the patch on a clean base decode reproduces the same tree.
- Static reference audit found no references to removed classes, methods, accessors, or UI entry points. Androguard successfully parsed all four DEX files.
- Compared all 1,465 non-signature ZIP entries against the base APK: only `classes4.dex` content differs. `AndroidManifest.xml`, `resources.arsc`, `classes.dex`, `classes2.dex`, `classes3.dex`, resources, assets, and native libraries are byte-for-byte unchanged.
- ZIP CRCs, DEX header size, SHA-1 signature, Adler-32 checksum, original 4-byte stored-entry alignment, and 16-KiB native-library alignment pass.
- Official `apksigner` verifies JAR/v1, APK Signature Scheme v2, and v3 (`--min-sdk-version 23`). Independent CMS/manifest-digest and v2/v3 content-digest/signature checks also pass.
- Signer certificate SHA-256: `e1105483dbc49032633ba8f711569fc3e1f570ba5e83b5ccecbf66cef99e792e`.

Runtime UI testing on a physical Android device was not available in the build environment.

## Install note

This APK uses a new local signing certificate (`e1105483…9e792e`). Back up launcher/agenda settings, uninstall the previous modified APK, and then install this APK. If Calendar permission is not already granted, use **Allow Calendar Access** or Android's app permission settings.

---

# Clean agenda grid and fully visible time labels

## Base and output

- Base APK: `SmartLauncher-Refresh-Expenses-Interviews-Removed-signed.apk`
- Base SHA-256: `2a125c687aac92b15c5dbb550f17b9f4aa56814bd8a163152c33a395e7fd37ec`
- Output APK: `SmartLauncher-CleanGrid-FullTime-signed.apk`
- Output size: `23,673,759` bytes
- Output SHA-256: `acdb7adb071baf2729823e636b2d1e3b72c1f6032f8e1648a9f69324864eaa8e`
- Reproducible source diff: `0003-clean-grid-and-full-time.patch` (apply with `patch -p1` to the base APK's Apktool `-r` decode)

## Changes

Only `SLAgendaGrid.smali` was changed:

- Removed all hard-coded agenda grid lines: four vertical header separators, four vertical schedule-column separators, and the horizontal line beneath the weekday header. The unused divider/separator methods were deleted as well. Five equal-weight day columns and all event/task cards remain intact.
- Reduced event/task time text from `12sp` to `9sp` and removed its end-ellipsis truncation. On Android 8.0+ (`SDK_INT >= 26`), uniform single-line auto-sizing from `6sp` to `9sp` shrinks longer time ranges as needed so the full time remains visible. Older supported releases retain the smaller `9sp` single-line label without ellipsis.
- Event titles, completion controls, click handlers, colors, Calendar sync, and all previous feature removals are unchanged.

## Verification

- Rebuilt and disassembled `classes4.dex`: all 197 smali files match the patched source byte-for-byte; only `SLAgendaGrid.build()` and `makeBlock()` changed, plus the two deleted line-drawing methods.
- Replaying `0003-clean-grid-and-full-time.patch` on a clean base decode reproduces the exact final source.
- Compared all 1,463 non-signature entries directly between the signed base and signed output: only `classes4.dex` content differs. Manifest, resources, assets, native libraries, and `classes.dex`/`classes2.dex`/`classes3.dex` are byte-identical.
- `classes4.dex` is `235,440` bytes; header size, SHA-1 signature, Adler-32 checksum, Androguard parsing, ZIP CRCs, stored-entry alignment, and native-library alignment pass.
- Official `apksigner` and independent cryptographic verification pass for JAR/v1, v2, and v3.
- Signer certificate SHA-256 remains `e1105483dbc49032633ba8f711569fc3e1f570ba5e83b5ccecbf66cef99e792e`, identical to the immediate base APK.

Runtime UI testing on a physical Android device was not available in the build environment.

## Install note

Because this build reuses the immediate base APK's signing identity, it can be installed directly as an update over `SmartLauncher-Refresh-Expenses-Interviews-Removed-signed.apk`. If upgrading from an older build with a different certificate, back up settings, uninstall that build first, and then install this APK.
