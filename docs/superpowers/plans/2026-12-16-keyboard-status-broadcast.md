# Keyboard Status on the Tab5 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Show the Crosses 36's battery, output, profile, layer and left-half link on the Tab5, whichever host the keyboard types into.

**Architecture:** The right half broadcasts a non-connectable BLE advertisement (t-ogura's Prospector keyboard module, forked to fill two spare status bits). A small Python service on the Raspberry Pi 5 decodes it and POSTs the latest status to the NAS AIPI adapter, which adds a `keyboard` object to `/tab5`. The Tab5 draws one tile from it.

**Tech Stack:** ZMK v0.3 (Zephyr 3.5) + prospector-zmk-module v2.2.3 fork; Python 3 + bleak on Pi OS (systemd); adapter.py (stdlib http.server) on the NAS; Tab5 ESP-IDF 5.4.2 + LVGL.

**Spec:** `docs/superpowers/specs/2026-12-16-keyboard-status-broadcast-design.md`

**Change from the spec:** the spec put the two extra fields in a scan response. The module's status byte has two reserved bits (6, 7), so they go there instead: same packet, no scan response, smaller fork.

## Global Constraints

- ZMK stays on `v0.3`; only the right half (`crosses_right`) gets the module. The left half's firmware does not change.
- Module pinned to the fork's branch based on tag `v2.2.3`.
- No reset button: flashing the right half needs its bootloader key, added back in ZMK Studio (Fn layer, bottom-right key) for the flash and set to None again right after.
- Advertisement manufacturer data: company `0xFFFF`, then protocol id `AB CD`. In bleak, `manufacturer_data[0xFFFF]` starts at `AB CD` (the README's offset minus 2).
- Status flags (README offset 9, bleak index 7): bit0 caps word, bit1 charging, bit2 USB connected, bit3 USB HID ready, bit4 BLE connected, bit5 BLE bonded, **bit6 output is BLE (0 = USB)**, **bit7 left half linked**.
- Right battery = central battery (bleak index 3). Left battery = first peripheral battery (bleak index 10).
- Profile names: profile 0 = "Laptop", 1 = "Phone", others "Profile N+1".
- Pi POSTs only on change or every 30 s. Adapter marks status stale after 90 s without a POST.
- Low battery warning at 20% or below.
- Pi service: `raspi` (ssh alias, user sboga, 192.168.1.220). Adapter: `~/Documents/AIPI/adapter.py`, live copy on the NAS at `/volume1/docker/xiaozhi/adapter/`, auth via `X-Device-Key` (`_device_ok`).

## Review Focus

- Left half off or out of range: left battery reads 0 and bit7 is 0; the tile must say "Left half not linked", not "Left 0%".
- Keyboard asleep or off (no packets): after 90 s the tile shows "Keyboard not seen", never the last values as if live.
- Other Prospector or random `0xFFFF` advertisers nearby: decoder accepts only `AB CD` packets whose keyboard id matches `KEYBOARD_ID` once learned.
- Pi restarted or Bluetooth adapter reset: the service reconnects to the scanner on its own (systemd `Restart=always`).
- Both USB and Bluetooth connected: the tile shows the output from bit6, not "USB" just because USB is plugged in.

---

### Task 1: Fork the module and set the two spare bits

**Files:**
- Fork: `t-ogura/prospector-zmk-module` -> `srikanth8286/prospector-zmk-module`, branch `crosses-flags` from tag `v2.2.3`
- Modify: `src/status_advertisement.c` (where the status flags byte is built, around the `zmk_usb_is_hid_ready()` checks, lines ~685-700 at v2.2.3)

**Interfaces:**
- Produces: status flags bit6 = `zmk_endpoints_selected().transport == ZMK_TRANSPORT_BLE`; bit7 = `prospector_split_fully_connected()` (constant true on non-split builds, as in the module).

- [ ] **Step 1:** Create the fork and branch (`gh repo fork t-ogura/prospector-zmk-module --clone`, `git checkout -b crosses-flags v2.2.3`). Push with the srikanth8286 token (the active gh account is a different user).
- [ ] **Step 2:** Set bit6 and bit7 as above when building the flags byte. Re-evaluate them on `zmk_endpoint_changed` and on the module's existing split status event, so a change triggers the module's burst, like a profile change does.
- [ ] **Step 3:** Commit `feat: report active output (bit6) and split link (bit7) in status flags` and push.

Verification of this task happens in Task 2's CI build and Task 3's decoder run.

### Task 2: Add the module to the keyboard config and build

**Files:**
- Modify: `config/west.yml` (add remote `srikanth8286` and project `prospector-zmk-module`, revision `crosses-flags`, path `modules/prospector-zmk-module`)
- Modify: `config/boards/shields/crosses/crosses_right.conf` (add `CONFIG_ZMK_STATUS_ADVERTISEMENT=y`)

- [ ] **Step 1:** Make both edits. `CONFIG_ZMK_SPLIT_BLE_CENTRAL_BATTERY_LEVEL_FETCHING=y` is already in `config/crosses.conf`.
- [ ] **Step 2:** Commit `Broadcast keyboard status (Prospector module, right half)` and push.
- [ ] **Step 3:** Wait for the GitHub build. Expected: `build.yml` success with `crosses_right-nice_nano_v2-zmk.uf2`; the left uf2 is byte-identical in behaviour (no module there).
- [ ] **Step 4:** Flash the right half: Sri sets Fn + bottom-right to Bootloader in ZMK Studio and saves; with the right half on USB, press it; copy `crosses_right-nice_nano_v2-zmk.uf2` to the NICENANO drive; after reboot set the key back to None in Studio and save.
- [ ] **Step 5:** Check the keyboard still works on USB and Bluetooth, left half linked, trackball moves, Studio connects.

### Task 3: Decoder, range check and Pi service

**Files:**
- Create: `~/Documents/AIPI/kbstatus/kbstatus.py` (decode + scan + post)
- Create: `~/Documents/AIPI/kbstatus/test_kbstatus.py`
- Create: `~/Documents/AIPI/kbstatus/kbstatus.service` (systemd unit for the Pi)

**Interfaces:**
- Produces: `decode(payload: bytes) -> dict | None` with keys `right`, `left`, `charging`, `usb`, `ble`, `output` (`"usb"`/`"ble"`), `linked`, `profile`, `layer`, `caps_word`, `wpm`, `kb_id`. Returns None unless `payload[:2] == b"\xab\xcd"` and `len(payload) >= 24`.
- Produces: POST `http://<NAS>:<adapter port>/keyboard` with JSON `decode()` output plus `rssi`, header `X-Device-Key`.

- [ ] **Step 1: Write the failing tests** in `test_kbstatus.py`:
  - `test_decode_basic`: payload `ab cd 22 5a 02 01 01 58 01 01 52 00 00` + 11 zero bytes -> `right == 90`, `layer == 2`, `profile == 1`, `ble is True`, `output == "ble"`, `linked is False`, `left == 82`.
  - `test_decode_usb_output_and_linked`: flags `0x8c` -> `usb is True`, `output == "usb"`, `linked is True`.
  - `test_decode_rejects_other_protocol`: payload starting `12 34` -> None; 10-byte payload -> None.
  - `test_should_post`: `should_post(prev, cur, last_post_t, now)` is True on any field change except `rssi`/`wpm`, True after 30 s, else False.
- [ ] **Step 2:** Run `uv run --with pytest pytest test_kbstatus.py -q`. Expected: FAIL (no module).
- [ ] **Step 3:** Implement `decode()` and `should_post()` in `kbstatus.py`, plus `main()` using `BleakScanner(detection_callback=...)` that keeps the first matching `kb_id` (or `KEYBOARD_ID` env) and POSTs via `urllib.request`. Env: `ADAPTER_URL`, `DEVICE_KEY`, `KEYBOARD_ID`. `--print` flag prints each decoded packet with RSSI instead of posting.
- [ ] **Step 4:** Run the tests. Expected: 4 passed.
- [ ] **Step 5: Range check.** Copy to the Pi (`scp -r kbstatus raspi:~/kbstatus`), run `uv run --with bleak python kbstatus.py --print` for 2 minutes while Sri types. Expected: a packet at least every 2 s while typing, RSSI better than -85 dBm. If not, stop and switch the listener to the StickS3 (spec fallback) before going on.
- [ ] **Step 6:** Install `kbstatus.service` on the Pi (`Restart=always`, env file `~/kbstatus/env` with mode 600), `systemctl --user enable --now kbstatus` (or system unit if user lingering is off). Check `systemctl status` is active after a Pi Bluetooth restart (`sudo systemctl restart bluetooth`).
- [ ] **Step 7:** Commit in the AIPI folder if it is a git repo; otherwise keep a dated backup copy like the other adapter files.

### Task 4: Adapter route and `/tab5` field

**Files:**
- Modify: `~/Documents/AIPI/adapter.py` (new POST `/keyboard` in `do_POST`, new `keyboard_now()` used in `tab5()`)
- Create: `~/Documents/AIPI/test_adapter_keyboard.py`

**Interfaces:**
- Consumes: Task 3's POST body.
- Produces: `/tab5` gains `"keyboard": {"seen": bool, "age": int, "right": int, "left": int, "linked": bool, "charging": bool, "output": "usb"|"ble", "profile": int, "profile_name": str, "layer": int, "low": bool}`; `seen` is False (other fields omitted) when no POST for 90 s.

- [ ] **Step 1: Write the failing tests** for `keyboard_now(state, now)`:
  - fresh state (age 10 s) -> `seen True`, `profile_name == "Phone"` for profile 1, `low False` at 90/82.
  - left 15 -> `low True`; left 0 with `linked False` -> `low False` (an unlinked half is not a low battery).
  - age 91 s -> `{"seen": False, "age": 91}`.
- [ ] **Step 2:** Run `uv run --with pytest pytest test_adapter_keyboard.py -q`. Expected: FAIL.
- [ ] **Step 3:** Implement `keyboard_now()`, the `/keyboard` POST (device key via `_device_ok`, store body + receive time in memory), and add `"keyboard": keyboard_now(...)` to `tab5()`'s return dict.
- [ ] **Step 4:** Run the tests. Expected: 3 passed. Then `python3 -m py_compile adapter.py`.
- [ ] **Step 5:** Deploy: back up the NAS copy as `adapter.py.bak-<date>-keyboard`, copy over ssh, `sudo -n /usr/local/bin/docker restart aipi-adapter`. Check `curl -H "X-Device-Key: …" http://<NAS>/tab5 | jq .keyboard` shows `seen: true` within 30 s.

### Task 5: Tab5 keyboard tile

**Files:**
- Modify: the live Tab5 firmware repo (`~/Documents/AIPI/tab5-checkin`, branch `layout`, owned by the Tab5 sessions): `main/net.c` (parse `keyboard`), `main/ui.c` (tile), `main/app.h` (state struct).

**Interfaces:**
- Consumes: Task 4's `keyboard` object.

- [ ] **Step 1:** Hand this task to the Tab5 session with the JSON contract above, or do it here only if Sri says so (other sessions are mid-work on that branch).
- [ ] **Step 2:** Tile content: "L 82% · R 90%", "USB" or "BT · Phone", layer name (Base/Nav/Fn/Mouse/Scroll for 0-4). Red line "Left half not linked" when `linked` is false; red battery when `low`; grey "Keyboard not seen" when `seen` is false.
- [ ] **Step 3:** Build and OTA (`./ota.sh`); check with `/snap` that each state renders: normal, left unlinked (switch the left half off), stale (switch both off for 2 min).

### Task 6: End-to-end check

- [ ] Switch the left half off: within ~10 s the Tab5 shows "Left half not linked".
- [ ] Fn + Tab while plugged in: the tile flips USB <-> BT.
- [ ] Switch the profile with Fn + N / Fn + M: the tile shows Laptop / Phone.
- [ ] Next day: the right half's battery drop over 24 h is within a few % of the day before (no big extra drain).
