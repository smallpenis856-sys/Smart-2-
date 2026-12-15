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
