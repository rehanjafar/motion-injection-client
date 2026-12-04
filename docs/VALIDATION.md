# Physical-device validation

The build results below are historical (October 22, 2026) and do not establish that the current checkout builds or works on a phone. Use the acceptance checklist below for the exact build you plan to use.

## Historical local checks

- Xcode 27.1: unsigned physical-iPhone Debug and Release builds succeeded.
- Version 0.1.1: unsigned physical-iPhone Release build and packaged background-mode declaration checked.
- Pure Swift journey/background-policy checks: 26 passed. Covers coordinate validation, spherical distances, dateline interpolation, initial/intermediate waits, segment speeds, destination hold, zero-length segments, invalid plans, and uncommitted versus acknowledged progress. Background-policy checks cover foreground access, authorized background execution, denied access, normal app-switch intervals, actual suspension, clock rollback and nonfinite elapsed time.

## Still required on the owner's iOS 26.5 iPhone

No physical device test has been performed for Mobile Ghost. Upstream compatibility statements are not a Mobile Ghost test result.

1. Sign/install and import the correct device pairing file; connect LocalDevVPN with Wi-Fi joined.
2. Verify developer image preparation and mounting.
3. Set a nearby location; confirm in Maps; restore and confirm the real position.
4. Start a short walking route; pause/resume; change speed; verify stop waits and arrival.
5. Allow location access, then switch to Maps during movement and confirm continued travel. Repeat with Always permission, with While Using permission, and after screen lock for 1, 5 and 15 minutes. No physical result is claimed yet.
   - Set a fixed position and repeat the same background/lock durations; verify it stays fixed.
   - Revoke location permission and confirm background movement pauses.
   - After an actual execution gap over three seconds, confirm the route requires Resume and does not jump ahead.
   - Force-quit separately; do not expect background refresh to survive.
6. Disable VPN: confirm a failed operation does not claim successful progress or restoration. Reconnect, retry and restore.
7. Quit during a fixed session, reopen and restore from the recovery record.
8. Arm a departure in the foreground, then separately test app switching and screen lock. Record whether it starts within the documented 60-second grace window. Confirm a missed departure stays missed and is not replayed after relaunch.
9. Check search, road routing and nearby bus stops with live providers.

Command acknowledgement does not prove another app's location. Check actual device behavior before relying on the app.
