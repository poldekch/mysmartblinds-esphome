# Factory reset, pairing and calibration procedures

Step-by-step procedures for first-generation `SmartBlind_DFU` motors, worked
out from the official Android app (2.4.5, 2.6.1, 3.0.2) and its built-in help
texts. The byte-level details are in [PROTOCOL.md](PROTOCOL.md); this document
is about *what to do, in which order, and what to expect*.

**Status:** none of these procedures have been run end to end with this
package yet. Each step is marked like in PROTOCOL.md:

- **verified**: seen on a motor.
- **app**: taken from the app's code or its help texts.
- **guess**: inferred; check it on a test motor first.

Try everything on a spare or broken motor first. A motor whose Bluetooth side
still works is ideal: reset, pairing and the calibration commands can all be
tested even if its motor or gearbox is weak, as long as you expect the moves
to be small.

## Contents

1. [Before you start](#1-before-you-start)
2. [Tools](#2-tools)
3. [Factory reset](#3-factory-reset)
4. [Pairing and retrieving the key](#4-pairing-and-retrieving-the-key)
5. [Calibration](#5-calibration)
6. [Clearing leftovers from the app](#6-clearing-leftovers-from-the-app)
7. [Suggested test plan](#7-suggested-test-plan)
8. [Open questions](#8-open-questions)

## 1. Before you start

Write down, for every motor you are going to reset:

- **The current key** (`blind_key` in your config). Once the motor is reset,
  the old key may stop working and you can only get a new one by pairing.
- **Versions** (the **Versions** sensor). Calibration over Bluetooth needs
  protocol version 3 or higher (byte 7 of `1404`). All motors seen so far
  report protocol 3 (verified).
- **Calibration check** result (the hidden **Check calibration** button), so
  you can compare before and after.
- **Battery.** The app refuses to calibrate on a low battery (app: "The
  battery level is too low to calibrate."). Charge it, or keep USB plugged in.

The app expects the blind and kit to be fully installed, with "the slats
fully lowered" (app help text), before pairing and calibration. Calibration
needs the slats free to rotate end to end.

## 2. Tools

You can do every step in two ways.

### A phone app such as nRF Connect (no code needed)

nRF Connect (Nordic, free, Android and iOS) can scan, show advertisement
data, connect, read, write and enable indications on any characteristic.
That is enough for every procedure below, and it is the quickest way to
experiment on a test motor.

- **Stop the ESP first.** The motor accepts one connection at a time. The
  package only connects for a few seconds per refresh, but to be safe,
  disable the blind in ESPHome or power the ESP off while you use the phone.
- **The characteristic UUIDs** all follow
  `0000xxxx-1212-efde-1600-785feabcd123`; nRF Connect shows them as "Unknown
  characteristic" with the full UUID, so look at the `xxxx` part.
- **Write values as hex bytes** ("Byte array" in nRF Connect), e.g.
  `0A1B2C3D4E5F01`.
- **Enable indications** on `1402` and `1407` (the triple-arrow icon) before
  sending commands, so you see the answers.
- **Keep-alive.** The app writes `42 00` to `1407` every 5.5 s while it holds a
  connection (app). If the motor drops your connection while you are idle,
  write `42 00` now and then.

### This package

The package already has the read-only pieces:

- **Read pairing key** button and **Pairing key read** sensor (`1409` read).
- **Check calibration** button and **Calibration check** sensor (calibration
  GET commands).
- **Status flags**, **Key accepted**, **Paired**, **Calibrated** sensors
  (`1402`).

It does **not** yet have factory reset, calibration moves or schedule
clearing. Those can be added once the procedures below are confirmed on a
test motor (see [section 7](#7-suggested-test-plan)).

## 3. Factory reset

A factory reset clears the motor's pairing and its calibration (app). The app
says: "A factory reset clears the blind's calibration. Schedules saved in the
app stay with the room, but you will need to recalibrate the blind after
resetting." That the motor's own schedule, room settings and clock are wiped
too is a guess, but one blind reported a cleared clock after a reset
(verified, see PROTOCOL.md).

There are two ways.

### 3a. Manual reset with the wand (app help text)

The app's help screen, word for word apart from formatting. The app
recommends it "when a blind is unresponsive, was previously paired to another
phone, or you want to clear its calibration":

1. Turn off the power switch on the blind's battery pack.
2. Hold the pull cord (the tilt wand).
3. While continuing to hold the pull cord, turn the power switch back on.
4. Keep holding the pull cord until the LED glows green for about 5 seconds
   and then begins flashing.
5. Release the pull cord. The LED will flash rapidly several times, then the
   reset is complete.

This works without the key, so it is the way back from any state.

### 3b. Reset over Bluetooth (app)

Only possible while unlocked, i.e. with the correct key.

1. Connect and write the key (6 bytes + `01`) to `1409`.
2. Wait for `1402` to show `IsPasskeyValid` (`0x80000000`).
3. Read `1402` (4 bytes, little-endian).
4. OR in `ResetFlash` (`0x00004000`) and write the 4 bytes back to `1402`.
   For example, a status of `0xA0110000` becomes `0xA0114000`, written as
   `00 40 11 A0`.
5. The motor disconnects (the app waits for the disconnect and then forgets
   the key).

There is also `ResetPasskey` (`0x00002000`), which the app never uses. Its
name suggests it wipes only the pairing and keeps the calibration (guess).
That could be useful for re-pairing a motor without recalibrating, but it is
untested.

### What to expect afterwards

- **Position** may read `255` until the motor is paired and calibrated
  again (guess, from the `255` seen before a key is accepted).
- **Status**: `IsCalibrated` and `IsTimeValid` clear (app, and verified for
  the clock). Whether `IsPaired` clears is still open: one blind that was
  believed to be reset still reported paired and refused to show its key
  ([section 8](#8-open-questions)).
- **Sensors** may read zeros until the clock is set again (verified on one
  blind). The package sets the clock on its first connection.

## 4. Pairing and retrieving the key

The motor creates its own passkey; the app only reads and stores it (app).
The cloud copy was just a backup. A motor gives its key away only while it is
not paired, and possibly only while it is in the "pulled" state.

### How the app does it (app)

1. **Put the blind in pairing mode.** The app's add-blind screen says: "Pull
   once on the tilt wand/cord of the blind you'd like to pair to." The motor
   then advertises the "pulled" state: byte 6 of its service data under the
   16-bit UUID `0x0ADD` becomes `0x01` (`0x80` = paired, `0x00` = not paired).
   The app only offers blinds in that state.
2. **Connect** and enable indications on `1409`, `1404`, `1402` and `1407`.
3. **Read `1409`.** It returns 7 bytes; the first 6 are the key.
4. **Clear calibration:** write `64 00` to `1407`. The app does this on every
   new pairing, so a newly paired blind always needs calibrating.
5. **Unlock:** write the 6 key bytes followed by `01` to `1409`.
6. **Check `1402`:** `IsPasskeyValid` (`0x80000000`) means the key works.
   `IsPasskeyInvalid` (`0x40000000`) means it was refused.
7. **Calibrate** ([section 5](#5-calibration)). The app asks "Would you like
   to calibrate it now or later?"; the blind is not usable until it is.

If pairing takes long, the app shows "The blind is taking a long time to
pair. Would you like to wait?", so the motor may need some seconds.

### With nRF Connect

1. Factory reset the motor (section 3) if it is paired.
2. Pull the wand once.
3. In the scanner, open the motor's advertisement and check the service data
   for `0x0ADD`: byte 6 (the seventh byte) should be `01`.
4. Connect, read `1409` and note the 7 bytes. The first 6 are the key, e.g.
   `0A 1B 2C 3D 4E 5F xx` → `blind_key: "0a1b2c3d4e5f"`.
   If it reads `FF FF FF FF FF FF FF`, the motor is still paired (verified
   on a paired motor): reset it or pull the wand again.
5. Write `64 00` to `1407`, then the 6 key bytes + `01` to `1409`.
6. Read `1402`: bit 31 set and, after a moment, bit 29 (`IsPaired`) set.
7. Disconnect, put the key in your config, flash, and calibrate.

### With this package

1. Factory reset the motor (section 3).
2. Enable the hidden **Read pairing key** button and **Pairing key read**
   sensor in Home Assistant.
3. Pull the wand once, then press **Read pairing key** and trigger a
   connection straight away (e.g. a refresh or a small move).
4. On that connection the package reads `1409` *before* writing its key and
   shows the first 6 bytes in **Pairing key read**, already formatted for
   `blind_key`.
5. Copy that into `blind_key`, flash, and check **Key accepted** and
   **Paired**.

Limits of the current package:

- On the same connection it still writes the old `blind_key`. On a reset
  motor that key is probably refused (`IsPasskeyInvalid`), which is
  harmless, but it means the motor is not unlocked in that session (guess).
- It does not send the CLEAR (`64 00`) the app sends, so calibrate anyway
  after pairing.
- It does not log the advertisement byte, so it can't tell you whether the
  motor is in the "pulled" state. nRF Connect can.

## 5. Calibration

Calibration teaches the motor its three slat positions. All commands go to
`1407` after unlocking, and the answers come back as indications on `1407`,
so enable indications on `1407` first. Every answer is 20 bytes padded with
`FF` (verified for GET).

The points:

| Point | Byte | Position | Slats |
|---|---|---|---|
| direction | `00` | — | `00` normal, `01` reversed |
| TOP | `01` | `200` | closed, room edge up ("slats facing up") |
| MIDDLE | `02` | `100` | open, slats level |
| BOTTOM | `03` | `0` | closed, room edge down ("slats facing down") |

The commands (app; GET verified):

| What | Write to `1407` | Answer |
|---|---|---|
| CLEAR all points | `64 00` | ACK `01 .. 64` |
| GET direction | `60 01 00` | `60 02 00 <dir>` |
| GET point | `60 01 <point>` | `60 02 <point> <0 or 1>` (1 = calibrated) |
| SET direction | `61 02 00 <dir>` | `61 .. 00` |
| SET point calibrated | `61 02 <point> 01` | `61 .. <point>` |
| MOVE TO point | `63 01 <point>` | ACK `01 .. 63` |
| JOG | `62 01 <speed>` | none |

- **Retries.** The app resends a command every 250 ms, up to 4 times, until
  it gets an answer (app).
- **NACK.** An answer starting `00` is a refusal; the reason codes are in
  PROTOCOL.md (e.g. `10` passkey invalid).
- **JOG speed** is a signed byte, about −95 to +95 (`A1` to `5F`); the sign
  gives the direction. The app sends it every 200 ms while the slider is held
  and skips values within ±5 of zero. One write therefore probably moves the
  motor only a short burst (guess). Which sign tilts towards TOP is not known
  yet: try a small value like `62 01 14` (+20) and watch.

### The procedure (the app's screen order)

1. **Start.** Write `64 00` (CLEAR). Expect the ACK.
2. **Direction.** Write `60 01 00` (GET direction). The app shows a "Reverse
   direction" switch; to change it, write `61 02 00 01` (reversed) or
   `61 02 00 00` (normal). Only needed if the blind moves the wrong way.
3. **TOP.**
   1. `63 01 01`: the motor moves to where it thinks TOP is.
   2. `60 01 01`: GET TOP (expect `0` after a CLEAR).
   3. Jog with `62 01 <speed>` until the blind is "fully closed with the
      slats facing up" (app text).
   4. `61 02 01 01`: save TOP.
4. **BOTTOM.**
   1. `63 01 03`, then `60 01 03`.
   2. Jog until "fully closed with the slats facing down".
   3. `61 02 03 01`: save BOTTOM.
5. **MIDDLE.**
   1. `63 01 02`, then `60 01 02`.
   2. The app says "Your blinds should be fully open with the slats centered.
      If they are not, use the slider to make adjustments." Jog if needed.
   3. `61 02 02 01`: save MIDDLE.
6. **Check.** Press **Check calibration** (or send the four GETs). A
   calibrated motor answers direction `0`, then `1 / 1 / 1` (verified), and
   `1402` shows `IsCalibrated` (`0x00010000`).
7. **Test.** Move to `0`, `100` and `200` from Home Assistant and check the
   slats.

That SET saves the motor's *current* position as that point is a guess
based on the app's screens (move, jog, then save); there is no position
value in the SET command.

### Fixing one point without a full calibration (guess)

The app always starts with CLEAR, but the commands work per point. On a blind
whose ends have drifted it may be enough to MOVE TO the bad point, jog, and
SET it again, without the CLEAR. Try it on a test motor first; if it doesn't
take, do the full procedure.

### Legacy calibration

Only for protocol versions below 3, which none of the motors seen so far
have: set `Calibrate` (`0x04`) in `1402`, jog with `F0`/`F1` on `1403`, and
save with `F2` (down), `F3` (up) and `F4` (flat) on `1403`. Never write these
bytes to `1403` on a protocol 3 motor.

## 6. Clearing leftovers from the app

The app stored three kinds of settings **in the motor**. They keep working
with no phone around, and they can interfere with Home Assistant control.

| Leftover | Where | Symptom | What to do |
|---|---|---|---|
| Schedule events | `1501` | the blind moves by itself at set times, or at sunrise/sunset | read it; clear it (below) or factory reset |
| Energy savings ("too hot") | `1603` | the blind closes when it is warm | already overwritten by this package on every boot, disabled unless **Too-hot mode** is on |
| Smart open/close positions | `1603` | the wand goes to unexpected positions (guess) | already overwritten by this package with the Open/Close positions |
| Location and DST rules | `1502` | only used by sun-tracking events | harmless once the schedule is empty |

### Reading the schedule (app format)

Read `1501` while unlocked:

- bytes 0–3: when it was last written (seconds since 2001-01-01)
- then 4-byte events until the first `FF FF FF FF`

`FF FF FF FF` straight after the timestamp means the schedule is empty.
Decode each event as a little-endian u32: bits 31–24 position, bit 23
enabled, bits 22–16 days (bit 16 = Sunday), bit 15 sun tracking, bits 10–0
minute of the day. Example: `68 01 FF C8` → `0xC8FF0168`: position 200,
enabled, every day, 06:00 (minute 360).

### Clearing the schedule (guess)

Write `1501` with a fresh timestamp followed by `FF FF FF FF`. The app's own
end marker is `FF FF FF FF`, and the app checks a write by reading `1501`
back and comparing the first 4 bytes, so do the same. If this doesn't take,
a factory reset should clear it (guess).

## 7. Suggested test plan

Use a motor whose Bluetooth side works but which isn't needed (here: Kitchen,
whose motor doesn't move, and Office, whose motor is weak). Record the log
for each step.

1. **Read only, with the current key:** versions, Check calibration, read
   `1501` (nRF Connect) to see whether old app schedules are still there.
2. **Clear the schedule** (section 6) and read it back.
3. **Factory reset over Bluetooth** (section 3b). Note the status flags and
   position afterwards. Then try the old key: is it refused?
4. **Pairing:** pull the wand, check the advertisement byte, read `1409`.
   Does the new key differ from the old one? Unlock with it.
5. **Manual reset** (section 3a) on the other test motor, then pairing again.
6. **Calibration commands:** CLEAR, GET, MOVE TO, a few small JOGs in each
   direction (note which sign goes towards TOP), SET. On a motor that barely
   moves this still shows whether each command is accepted.
7. **ResetPasskey** (`0x2000`) on a calibrated motor, if you want to know
   whether it keeps the calibration.

Once these are confirmed, the package can get:

- a **Pair** button that reads the key, unlocks with it in the same session
  and shows it for the config,
- **Calibration** controls in Home Assistant (start, jog up/down, save
  point, reverse),
- **Read schedule** / **Clear schedule** buttons,
- a guarded **Factory reset** button.

## 8. Open questions

- **Does a factory reset change the key?** One blind (Kitchen) was believed
  to be reset but still accepted its old key, reported `IsPaired`, and read
  `FF` from `1409`. Either that reset never happened, or the key and the
  paired state survive a reset. Step 3 of the test plan answers this.
- **What exactly is "pulled"?** The app says "pull once on the tilt wand";
  how long the state lasts is unknown.
- **Does an unpaired but not "pulled" motor give its key?** Unknown.
- **JOG direction and step size.** Unknown, see section 5.
- **Does SET store the current position?** Probably, see section 5.
- **What does ResetPasskey keep?** Unknown.
