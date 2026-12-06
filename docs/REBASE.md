# Keeping the patch series on top of upstream Lineage

Our dual-A2DP changes are a linear patch series on `series/lineage-23.2`,
on top of LineageOS's `lineage-23.2` branch of `packages/modules/Bluetooth`.
`lineage-23.2` is the integration branch that builds pin; it only moves
forward. The branching rules are in `hamelinports/shared/ci`
(`docs/branching.md`).

## Automated (preferred)

The shared CI job `upstream-sync` (`hamelinports/shared/ci`,
`upstream.yaml`, mode `series`) runs on the shared CI's schedule:

1. Updates `upstream/lineage-23.2` to the LineageOS tip.
2. Rebases `series/lineage-23.2` onto it; on a clean rebase it
   force-pushes the series with lease.
3. Advances `lineage-23.2` with `scripts/sync-merge.sh`: a merge commit
   whose tree is exactly the series tip (parent 1 = previous
   `lineage-23.2`, parent 2 = series tip).
4. On a conflict it leaves every branch untouched and opens an issue
   in `hamelinports/shared/issues`.

## Manual

When the CI reports a conflict, or to rebase off-schedule:

```sh
cd packages/modules/Bluetooth
git fetch upstream lineage-23.2   # upstream = LineageOS
git rebase upstream/lineage-23.2 series/lineage-23.2
# fix conflicts per patch, git add, git rebase --continue
git range-diff @{u}...series/lineage-23.2   # attach to the MR/issue
git push --force-with-lease origin series/lineage-23.2
sync-merge.sh lineage-23.2 series/lineage-23.2 upstream/lineage-23.2
git push --no-follow-tags origin lineage-23.2
```

### Files that tend to conflict

1. `android/app/src/com/android/bluetooth/a2dp/A2dpService.java`
   (2 inserts near setActiveDevice and onStart).
2. `android/app/src/com/android/bluetooth/avrcp/AvrcpTargetService.java`
   (1 added method).
3. `android/app/src/com/android/bluetooth/avrcp/AvrcpVolumeManager.java`
   (1 added call at the bottom of storeVolumeForDevice).
4. `system/btif/src/btif_av.cc` (hook in BTA_AV_START_EVT handler).
5. `system/stack/avdt/avdt_scb.cc` (hook in the stream-switch branch).
6. `system/profile/avrcp/device.cc` (hook in HandleVolumeChanged for
   non-active peers).
7. `android/app/jni/com_android_bluetooth.h` and
   `android/app/jni/com_android_bluetooth_btservice_AdapterService.cpp`
   (dual-audio JNI registration).
8. `flags/a2dp.aconfig` (`a2dp_dup_active` flag declaration).
9. `system/btif/Android.bp` (`srcs:` list addition).

For each, keep OUR version and re-add the hook call in its natural
place in the refactored upstream code. All new files under
`system/btif/*_dual.{cc,h}` and
`android/app/src/com/android/bluetooth/dualaudio/` always apply
cleanly (no upstream equivalent).

## Testing after a rebase

1. `m com.android.bt` — must succeed.
2. Flash APEX or full OTA.
3. Quick smoke test:
   - `adb shell dumpsys bluetooth_manager | grep A2DP:` — devices listed.
   - Toggle master switch in the BluetoothDualAudio app.
   - Play audio, verify both sinks receive it.
   - `adb shell am broadcast -a org.lineageos.dualaudio.DUMP_STATE`
     (**from a platform-signed caller**, not adb shell, since
     BLUETOOTH_PRIVILEGED gating blocks shell) — state is logged.
4. For a full regression:
   - Forced codec mismatch (`SET_ACTIVE` + `SET_CODEC` helpers) →
     coerce-mode on → both peers play via SBC → verify.
   - Pause/resume on primary → secondary rejoins automatically.
   - Active device flip (Settings → Bluetooth → select different) →
     previous primary becomes secondary, new primary streams.

## Tags

`v1.0-dual-a2dp-shipped-on-x205` marks the state that flashed
successfully on SM-X205 (2026-04-21). Future
`v1.1-dual-a2dp-<event>` tags mark subsequent releases worth pinning.
