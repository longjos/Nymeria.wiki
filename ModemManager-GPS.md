# ModemManager GPS

Nymeria can read live position directly from the GNSS receiver built into an LTE/WWAN modem, via [ModemManager](https://www.freedesktop.org/wiki/Software/ModemManager/) on D-Bus. This is a third `gps.type` alongside `gpsd` and `nmea`, and it is **Linux only**.

> **Verified on hardware:** Panasonic Toughbook CF-20, Sierra Wireless **EM7355** (firmware `SWI9X15C_05.05`, driver `cdc_mbim`, ports `cdc-wdm0` (mbim) / `wwan0` (net), ModemManager plugin `sierra`), ModemManager **1.24.2**, Fedora **43**. Everything on this page that says "verified" or "confirmed" refers to this test.

## What it is / when to use it

Some laptops used for field operations — notably the Panasonic Toughbook CF-20 — ship with a Sierra Wireless **EM7455 or EM7355** (or similar) WWAN modem that has its own GNSS receiver, in addition to (or instead of) a dedicated GPS chip. Both are known-working with Nymeria's `modemmanager` source; this page applies to either — don't assume you have the wrong chip just because a command's output says EM7355 where you expected EM7455 or vice versa. ModemManager is the standard Linux daemon that manages these modems, and it exposes the modem's GPS fix over D-Bus once location reporting is enabled.

Use `type: modemmanager` when:
- Your host has an internal WWAN modem with GNSS capability (check with `mmcli -m <index> --location-status`, see below), and
- You don't have (or don't want to dedicate) a separate serial/USB GPS receiver.

**The CF-20 case, specifically:** this Toughbook variant can have *two* independent GPS sources, and they are not interchangeable:

| Hardware | Nymeria `gps.type` | Notes |
|---|---|---|
| Sierra EM7455 or EM7355 WWAN modem's internal GNSS | `modemmanager` | Exposed over D-Bus by ModemManager. Both modems are known-working. |
| Dedicated u-blox NEO-M8N GPS module | `nmea` (serial) | ModemManager never sees this device at all — it isn't a modem. |

If you configure `modemmanager` on a CF-20 that only has the NEO-M8N wired up (or vice versa), Nymeria will report "no modem found" or "no GPS capability" — that's expected, and it means you want the other `gps.type`, not that something is broken. Check which chip is actually connected before spending time chasing the wrong one.

## GPS works with no SIM installed — read this before assuming the modem is broken

**This is the single most important thing on this page.** A Sierra modem with no SIM installed sits in a state that *looks* completely broken, and isn't:

```
$ mmcli -m 2
  ---------------------------------
  Status   |            state: failed
           |     failed reason: sim-missing
           |      power state: low
  ---------------------------------
```

`state: failed`, `failed reason: sim-missing`, `power state: low` — on ModemManager 1.24.2 this modem still delivered a full GNSS fix (2D, 5 satellites, HDOP 1.9, ~9.5 m accuracy) once location gathering was enabled, updating at 1 Hz. **No SIM is required for GPS.** The cellular stack and the GNSS receiver are independent hardware inside the modem; ModemManager's `state`/`failed reason` fields describe the cellular *registration* state only, not whether location services work.

If you see this status output, do **not** conclude GPS is unavailable. It means: proceed with `--location-status` and the rest of this page exactly as documented below. Nymeria's own auto-discovery correctly finds and uses a modem in this state without any special configuration.

(Older ModemManager — below 1.24 — historically required a valid, unlocked SIM before the Location interface would activate at all, even for standalone GPS with no cellular involved; see the Troubleshooting section below if you're on an older version and see "no modem found" instead of the status above.)

## You cannot run gpsd and this at the same time

ModemManager takes exclusive control of the modem's NMEA serial port once GPS is enabled. There is a `gps-unmanaged` mode in the ModemManager protocol that would let another process (like gpsd) read the same port concurrently, but it is **not available on Sierra/QMI modems** (the EM7455 included) — the driver never advertises that capability. On this hardware, ModemManager and gpsd are mutually exclusive for the same GPS chip: pick one. If you need gpsd for other reasons, use a separate GPS receiver for it.

## Verify with mmcli before configuring Nymeria

Install ModemManager's CLI tool (`mmcli`, package `modemmanager` or `modemmanager-utils` depending on distro) and confirm the hardware works **before** touching Nymeria's config — this isolates hardware/permission problems from Nymeria problems.

The examples below use `-m 0`, but **the modem index is whatever `mmcli -L` prints for your hardware — it is not always 0.** On the CF-20 test unit it was `/org/freedesktop/ModemManager1/Modem/2` (index 2), with modems 0 and 1 being other devices `mmcli` enumerated first. Substitute your own index throughout, or better: leave Nymeria's `device` config blank (see "Nymeria config" below) and skip caring about the index at all — that's the recommended setting.

```bash
mmcli --version
mmcli -L                                  # list modems; note the index, e.g. /Modem/0 — yours may differ, e.g. /Modem/2
sudo mmcli -m 0 --enable                  # modem must be enabled before location works
mmcli -m 0 --location-status              # look for "gps-raw, gps-nmea" in the capabilities
sudo mmcli -m 0 --location-enable-gps-raw --location-enable-gps-nmea
sudo mmcli -m 0 --location-set-gps-refresh-rate=1
mmcli -m 0 --location-get                 # should start returning NMEA sentences / lat-lon
```

Nymeria performs all of these steps itself once configured (enumerate, enable both GPS sources, set the refresh rate, subscribe to updates) — the `mmcli` run above is only to prove the modem and permissions are working before you rely on the app to tell you why they aren't.

Note the last two steps above: the modem's own factory-default GPS refresh rate is far slower than the 30-second figure the ModemManager docs might lead you to expect — see "Position updates only every 30 seconds (or slower)" under Troubleshooting. Setting it explicitly (`--location-set-gps-refresh-rate=1`, or letting Nymeria do it) is essential, not optional.

Expect **30–90 seconds** for the first fix after `--enable` (cold-start Time To First Fix). Indoors, expect no fix at all — GNSS needs sky view.

## The polkit rule

By default, enabling GPS reporting on a modem (`Setup`) requires the `org.freedesktop.ModemManager1.Device.Control` polkit action, and reading location requires `org.freedesktop.ModemManager1.Location`. polkit's shipped default policy is `allow_active=auth_self_keep, allow_inactive=no` — a headless/session-less service account has no session to authenticate with, so it gets a hard D-Bus "not authorized" error, not a password prompt.

Both of these action IDs are confirmed correct on real hardware: Nymeria hit the actual denial for each one (no rule installed, `Setup` failing for lack of `Device.Control`; location reads failing for lack of `Location`) before the polkit rule below was added, which is how they were identified in the first place — this isn't a guess from the ModemManager source, it's what the daemon actually asked for.

Grant the user Nymeria runs as both actions with a polkit rule:

```javascript
// /etc/polkit-1/rules.d/50-nymeria-modemmanager.rules
polkit.addRule(function(action, subject) {
    if ((action.id == "org.freedesktop.ModemManager1.Location" ||
         action.id == "org.freedesktop.ModemManager1.Device.Control") &&
        subject.user == "nymeria") {
        return polkit.Result.YES;
    }
});
```

Replace `"nymeria"` with the actual user Nymeria runs as. Restart `polkit` (or just let it pick up the new rule file — most versions watch the directory) and re-run the `mmcli` commands above as that user to confirm.

**Be aware of what you're granting.** There is no GPS-only polkit action — `Device.Control` also covers modem Enable/Disable, Reset, FactoryReset, SetPowerState, SIM PIN entry, and raw AT command execution (`Modem.Command`). Granting it to the Nymeria user means that account can fully control the modem, not just read its GPS. If that's too broad for your environment, the hardened alternative is a one-shot root-run helper (a small script or systemd unit) that performs `Setup` once at boot; after that, property reads for `Location` are unauthenticated (see "What Nymeria does on connect" below), so Nymeria itself only ever needs the narrower `Location` action, or nothing further at all if `Setup` was already run for it.

## Nymeria config

```yaml
gps:
  enabled: true
  type: modemmanager      # gpsd | nmea | modemmanager
  device: ""              # "" = first GPS-capable modem | "0" | a full D-Bus object path
                           # e.g. /org/freedesktop/ModemManager1/Modem/0
  min_interval: 1s         # also becomes ModemManager's GpsRefreshRate (seconds, min 1, max 30)
  stale_after: 30s
  use_for_beacon: true
  # host, port, and baud are ignored for modemmanager
```

`device` is optional, and **leaving it blank is the recommended setting**: Nymeria then auto-selects the first GPS-capable modem it finds, so you never have to know or hardcode an index that can shift across reboots or differ between machines (the CF-20 test unit's modem was index 2, not 0 — auto-discovery found it correctly with `device: ""`). Only set `device` explicitly if you have more than one GPS-capable modem and need to pin Nymeria to a specific one; use the modem's index (the trailing number from `mmcli -L`, e.g. `"0"`) or the full D-Bus object path.

## Troubleshooting

Roughly in order of how often each one actually bites:

**Modem stuck in FCC lock / low power mode.** Since ModemManager 1.18.4, FCC unlock procedures are not run automatically. A Sierra modem that has never been unlocked will refuse `--enable` and never expose GPS. Fix:

```bash
sudo ln -sft /etc/ModemManager/fcc-unlock.d /usr/share/ModemManager/fcc-unlock.available.d/*
sudo systemctl restart ModemManager
```

Then retry `mmcli -m 0 --enable`.

**`mmcli -m 0 --location-status` shows `capabilities: none`.** Either your ModemManager is older than 1.10 (GPS location support requires at least that), or the modem's USB composition is MBIM-only rather than QMI — check `lsusb` / the modem's configuration switch. Not something Nymeria can work around.

**"Modem is not enabled yet."** Run `sudo mmcli -m 0 --enable` first — ModemManager will not report location for a disabled modem. Nymeria surfaces this as `modemmanager: modem is not enabled — run "sudo mmcli -m 0 --enable" ...`.

**`modemmanager: not authorized to enable GPS — add a polkit rule granting this user org.freedesktop.ModemManager1.Device.Control and .Location, or run Nymeria as root (see the ModemManager GPS wiki page)`** — this is the polkit denial from the section above, quoted here verbatim so it's easy to find by searching the log. Add the rule, or run Nymeria as root (not recommended for anything else).

**No fix after enabling.** Cold-start TTFF is 30–90 seconds — give it time. Indoors, GNSS may never acquire; move near a window or outside. Also check the physical GPS antenna pigtail on the WWAN card — on laptops with the modem retrofitted or the antenna re-routed, it's frequently left disconnected since it's a separate connector from the cellular antennas.

**Position updates only every 30 seconds (or much slower).** 30 seconds is the ceiling Nymeria's own `SetGpsRefreshRate` call will request (see `min_interval` above); it is not necessarily what the modem starts at. **Verified on the CF-20's Sierra EM7355: the modem's own factory-default GPS refresh rate is 3600 seconds (one hour)**, not 30 — so if refresh rate is never set at all, you can wait a very long time for what looks like a hung GPS. Nymeria sets it from `min_interval` automatically on every connect (1s if `min_interval <= 1s`, which is the normal setting — see `refreshRateSeconds` in the code), so this should self-correct immediately; if it doesn't, check the logs for a `SetGpsRefreshRate failed` warning (non-fatal, but means you're stuck at whatever rate the modem already had — potentially the 3600s default).

**A SIM-less modem never exports the Location interface (older ModemManager only).** On ModemManager versions older than 1.24, the Location interface historically required a valid, unlocked SIM before any of its features — including plain standalone GPS with no cellular involved — would activate. If you're below 1.24 and have no SIM installed, Nymeria will sit in a retry loop reporting "no modem found" with no way to distinguish that from a hardware problem. Run `mmcli --version` to check, and insert a SIM (even an inactive one) if you're on an older version. **On MM 1.24+ this does not apply** — see "GPS works with no SIM installed" near the top of this page; a modem sitting in `state: failed` / `sim-missing` is normal and GPS still works.

## What Nymeria does on connect

For reference, so this isn't a black box: on each (re)connect, Nymeria enumerates modems over ModemManager's D-Bus ObjectManager, picks the first GPS-capable modem (or the one named by `device`), ORs `gps-nmea` and `gps-raw` into whatever GPS sources are already enabled for that modem (never disabling another client's sources), sets the GPS refresh rate from `min_interval`, subscribes to `PropertiesChanged` on the `Location` property (with a periodic property read as a backstop/liveness check — not just relying on signals, since a cold GNSS start can take 30–90s with nothing to report), and restores the modem's previous GPS source mask on clean shutdown.
