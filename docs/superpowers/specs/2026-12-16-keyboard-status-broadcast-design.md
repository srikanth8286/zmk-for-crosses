# Keyboard status on the Tab5 - design

Approved by Sri on 16 Dec 2026.

## Intent

Sri wants to see the Crosses 36 state on the M5Stack Tab5 desk dashboard, whichever computer or phone the keyboard is typing into.
This week the left half dropped its link several times and Sri could not tell (battery, link, or the accidental bootloader key).
The Tab5 should show it at a glance.

## Goals

- Left and right battery %, charging.
- Active output: USB or Bluetooth (the Fn + Tab choice).
- Active Bluetooth profile (which device: laptop, phone).
- Current layer.
- Left half linked to the right half: a red warning as soon as it drops.
- Warning when a battery is at or below 20%.

## Non-goals

- WPM and modifiers on the tile (the data arrives; the tile can grow later).
- Any change to the left half's firmware.
- Changing keys or behaviour of the keyboard.

## Anti-goals

- Anything that makes the keyboard less reliable or noticeably shortens the right half's battery.
- Bluetooth or extra RAM use on the Tab5 itself (its internal RAM is tight; past crashes came from that).

## Constraints

- ZMK v0.3 (Zephyr 3.5), nice!nano v2, split with the right half as central (trackball, Studio over USB).
- The keyboard can only hold one host connection per profile, so status must go out as BLE advertisements (no connection).
- No reset button: flashing the right half needs its bootloader key, which was removed from the Fn layer on 16 Dec; add it back in ZMK Studio for the flash, then set it to None again.
- Tab5 data comes from the NAS AIPI adapter's `/tab5` route (see the Tab5 dashboard notes).

## Approaches

1. **Pi relay (chosen).** The Raspberry Pi 5 (raspi, 192.168.1.220, Bluetooth active) listens for the advertisements and posts status to the NAS adapter, which adds it to `/tab5`. No radio or RAM change on the Tab5.
2. Tab5 listens itself. Needs Bluetooth through esp-hosted to the C6 (likely new C6 firmware) and internal RAM it does not have. Rejected as the riskiest.
3. StickS3 listens. Always next to the keyboard, BLE built in, but adds to the StickS3 firmware and only works while it is on. Kept as the fallback if the Pi is out of range.

## Decided

- Keyboard side: add t-ogura's Prospector keyboard module (`CONFIG_ZMK_STATUS_ADVERTISEMENT=y`, supports ZMK 0.3) to `config/west.yml`, pinned to a release tag.
- Add two fields the module lacks, sent in a scan response so the 26-byte main packet stays as it is: active output (USB or BLE) and left-half link status. This needs our own fork or a small extra module.
- Right half only is flashed.
- After the first flash, measure the advertisement RSSI at the Pi from the desk; if it is weak or drops, switch the listener to the StickS3.
- Pi: a small service (Python, bleak) decodes the packets and POSTs to the adapter only on change or every 30 s.
- Adapter: stores the latest status and adds it to `/tab5`, with its age so a stale value shows as unknown.
- Tab5: one keyboard tile with L/R battery, USB/BT, profile, layer, and red warnings for a dropped left half or low battery.

## Left to the builder

- Exact advertisement interval settings (module defaults first, then check the right half's battery drain over a day).
- Profile-to-device names (profile 1 = laptop, 2 = phone) as a small mapping in the adapter.
- Tile placement and look, following the existing Tab5 dashboard style.
- How the adapter authenticates the Pi's POST (same device-key pattern as the other routes).
