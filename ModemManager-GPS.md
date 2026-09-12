# ModemManager GPS

Nymeria can read live position directly from the GNSS receiver built into an LTE/WWAN modem, via [ModemManager](https://www.freedesktop.org/wiki/Software/ModemManager/) on D-Bus. This is a third `gps.type` alongside `gpsd` and `nmea`, and it is **Linux only**.

## What it is / when to use it

Some laptops used for field operations — notably the Panasonic Toughbook CF-20 — ship with a Sierra Wireless EM7455 (or similar) WWAN modem that has its own GNSS receiver, in addition to (or instead of) a dedicated GPS chip. ModemManager is the standard Linux daemon that manages these modems, and it exposes the modem's GPS fix over D-Bus once location reporting is enabled.

Use `type: modemmanager` when:
- Your host has an internal WWAN modem with GNSS capability (check with `mmcli -m 0 --location-status`, see below), and
- You don't have (or don't want to dedicate) a separate serial/USB GPS receiver.

**The CF-20 case, specifically:** this Toughbook variant can have *two* independent GPS sources, and they are not interchangeable:

| Hardware | Nymeria `gps.type` | Notes |
|---|---|---|
| Sierra EM7455 WWAN modem's internal GNSS | `modemmanager` | Exposed over D-Bus by ModemManager. |
| Dedicated u-blox NEO-M8N GPS module | `nmea` (serial) | ModemManager never sees this device at all — it isn't a modem. |

If you configure `modemmanager` on a CF-20 that only has the NEO-M8N wired up (or vice versa), Nymeria will report "no modem found" or "no GPS capability" — that's expected, and it means you want the other `gps.type`, not that something is broken. Check which chip is actually connected before spending time chasing the wrong one.

## You cannot run gpsd and this at the same time

ModemManager takes exclusive control of the modem's NMEA serial port once GPS is enabled. There is a `gps-unmanaged` mode in the ModemManager protocol that would let another process (like gpsd) read the same port concurrently, but it is **not available on Sierra/QMI modems** (the EM7455 included) — the driver never advertises that capability. On this hardware, ModemManager and gpsd are mutually exclusive for the same GPS chip: pick one. If you need gpsd for other reasons, use a separate GPS receiver for it.

## Verify with mmcli before configuring Nymeria

Install ModemManager's CLI tool (`mmcli`, package `modemmanager` or `modemmanager-utils` depending on distro) and confirm the hardware works **before** touching Nymeria's config — this isolates hardware/permission problems from Nymeria problems.

```bash
mmcli --version
mmcli -L                                  # list modems; note the index, e.g. /Modem/0
sudo mmcli -m 0 --enable                  # modem must be enabled before location works
mmcli -m 0 --location-status              # look for "gps-raw, gps-nmea" in the capabilities
sudo mmcli -m 0 --location-enable-gps-raw --location-enable-gps-nmea
sudo mmcli -m 0 --location-set-gps-refresh-rate=1
mmcli -m 0 --location-get                 # should start returning NMEA sentences / lat-lon
```

Nymeria performs all of these steps itself once configured (enumerate, enable both GPS sources, set the refresh rate, subscribe to updates) — the `mmcli` run above is only to prove the modem and permissions are working before you rely on the app to tell you why they aren't.

Expect **30–90 seconds** for the first fix after `--enable` (cold-start Time To First Fix). Indoors, expect no fix at all — GNSS needs sky view.

## The polkit rule

By default, enabling GPS reporting on a modem (`Setup`) requires the `org.freedesktop.ModemManager1.Device.Control` polkit action, and reading location requires `org.freedesktop.ModemManager1.Location`. polkit's shipped default policy is `allow_active=auth_self_keep, allow_inactive=no` — a headless/session-less service account has no session to authenticate with, so it gets a hard D-Bus "not authorized" error, not a password prompt.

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

`device` is optional. Leave it blank to let Nymeria pick the first GPS-capable modem it finds. If you have more than one modem, set it to the modem's index (the trailing number from `mmcli -L`, e.g. `"0"`) or the full D-Bus object path.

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

**Position updates only every 30 seconds.** That's ModemManager's factory-default `GpsRefreshRate`. Nymeria sets it from `min_interval` automatically on connect, so this should self-correct; if it doesn't, check the logs for a `SetGpsRefreshRate failed` warning (non-fatal, but means you're stuck at the 30s default).

**A SIM-less modem never exports the Location interface.** On ModemManager versions older than 1.24, the Location interface historically required a valid, unlocked SIM before any of its features — including plain standalone GPS with no cellular involved — would activate. MM 1.24 relaxed this so GPS works with the modem in a "failed" state (no SIM). If you're below 1.24 and have no SIM installed, Nymeria will sit in a retry loop reporting "no modem found" with no way to distinguish that from a hardware problem. Run `mmcli --version` to check, and insert a SIM (even an inactive one) if you're on an older version.

## What Nymeria does on connect

For reference, so this isn't a black box: on each (re)connect, Nymeria enumerates modems over ModemManager's D-Bus ObjectManager, picks the first GPS-capable modem (or the one named by `device`), ORs `gps-nmea` and `gps-raw` into whatever GPS sources are already enabled for that modem (never disabling another client's sources), sets the GPS refresh rate from `min_interval`, subscribes to `PropertiesChanged` on the `Location` property (with a periodic property read as a backstop/liveness check — not just relying on signals, since a cold GNSS start can take 30–90s with nothing to report), and restores the modem's previous GPS source mask on clean shutdown.
