---
name: testing-android-device
description: Use for testing Android apps on real devices via adb.
---

# Android On-Device Testing

Verify app behavior on real hardware: install over wireless adb, drive the UI without touching it,
read device state, capture evidence.

## When to Use

- Testing of non-trivial Android app changes
- Reproducing issues that only show on real hardware
- Gathering evidence (screenshots, logcat, dumpsys) for a bug report

## Project specific guide

`<project-root>/.agent/guides/testing-android-device.md` is this project's memory for this skill:
device, install command, package and activity, screen markers, quirks. Read it before the first tap.
If it does not exist, create it from this skill's `references/project-guide.md`.

- Fill only what this project needs beyond this skill. Do not repeat content of this skill or
  `ui.py --help`.
- Replace every `<...>` in the template with the value and delete sections that do not apply.
- Add a dated line when a step costs a retry (e.g. a `NO CHANGE` or a timeout) and correct wrong
  entries instead of appending a second version.

## Workflow

1. If you have no assigned dev phone: ask the user for the hostname of the device to use
2. Connect and install
    - `adb connect "$(resolve-dns.sh --name <hostname>):5555"`
    - `adb -s <serial> install -r <apk>`
    - `adb -s <serial> reverse tcp:<port> tcp:<port>` when the app needs a host-side service
3. Check availability
    - Confirm `adb -s <serial> shell am get-current-user` gives exactly the intended numeric
      `TARGET_USER`. For dumps with `User ... (id=N, ...` headers, isolate that user's block:

      ```bash
      set -eo pipefail
      adb -s "$SERIAL" shell dumpsys trust |
        awk -v id="${TARGET_USER:?}" '/^[[:space:]]*User / {keep = $0 ~ ("\\(id=" id "[,)]"); n += keep}
          keep && /deviceLocked=/ {fields += split($0, parts, /deviceLocked=/) - 1; record = $0}
          END {if (n != 1 || fields != 1) exit 1; print record}' |
        sed --silent 's/.*\b\(deviceLocked=[01]\),.*/\1/p'
      adb -s "$SERIAL" shell dumpsys power | grep 'Display Power:'
      ```

    - Check both pipeline statuses and raw records. Stop on failure, unknown
      format, missing, duplicate or ambiguous state. Require exactly one `deviceLocked=0` and
      one `Display Power: state=ON`. If off, wake as below. If locked (`1`), ask the user to
      unlock. Repeat all availability checks after either action before continuing.
4. Launch and drive the UI, test and verify
    - `adb -s <serial> shell 'am force-stop <pkg> && am start -n <pkg>/<activity>'` for a clean
      start
    - `adb -s <serial> shell input keyevent 4` (back) to navigate.
    - Prefix UI commands with `scripts/ui.py --serial <serial>`. Assert every state change.
      No coordinate taps. Use `tap REGEX --expect NEW_MARKER`, `wait`/`gone` for external actions.
      `type` verifies visible text (masked fields: length only) before Enter.
      Assert the resulting screen after Enter too.
    - `find REGEX` (`--clickable` for icons), `type REGEX TEXT [--clear] [--enter]`, `dump` or
      `parse` a saved dump. See `--help` for flags.
    - If the build is debuggable, use the app's data file (`run-as <pkg>`) to confirm what the UI
      shows.
5. Clean up
    - Delete temp files on the phone.
    - Restore changed device state (see "Device state to change and restore" in
      `references/on-device-recipes.md`).
    - Close the app: `adb -s <serial> shell am force-stop <pkg>`
    - Turn screen off: `adb -s <serial> shell input keyevent 223`

Command recipes live in `references/on-device-recipes.md`. `sed --silent 's/^## //p'` on it lists
the sections.

## Wireless-ADB

Port `5555` is the default. Substitute the device's port where it differs. Android 11+ may need
`adb pair` first. When `adb connect` refuses, diagnose in this order and don't retry blindly:

1. `ping <ip>`: not reachable → device off or wrong IP (DHCP).
    - If it fails ask the user for the correct address or hostname
2. `timeout 2 bash -c 'echo > /dev/tcp/<ip>/5555'`: fails → port closed but ping OK
    - Ask the user if wireless ADB is off, pairing is needed or the port is different.

## Device problems and configuration

If any of these problems occur, these settings or actions may help. Ask the user before changing any
setting:

- Features fail silently because of missing runtime permissions:
    - Install with `-g` or grant explicitly with
      `adb -s <serial> shell pm grant <pkg> <permission>`.
- The screen sleeps mid-session
    - Check `adb -s <serial> shell settings get system screen_off_timeout`. If it is short ask the
      user for permission to raise it to 30 min. Never use `svc power stayon`.
    - Run `adb -s <serial> shell input keyevent KEYCODE_WAKEUP`, then repeat step 3 including
      both trust and power checks. Ask the user to unlock if needed.
- The soft keyboard hides the target
    - Check `adb -s <serial> shell dumpsys input_method | grep mInputShown` and dismiss the keyboard
      with `adb -s <serial> shell input keyevent 4`.
