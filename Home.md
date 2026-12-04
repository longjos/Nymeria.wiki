# Nymeria

**A modern, multi-user APRS client built for the way operators actually work.**

Nymeria is a full-featured APRS client with a web-based UI, designed to replace the aging ecosystem of APRS desktop applications. It connects to radios via Direwolf, hardware TNCs, or directly to APRS-IS — and supports multiple simultaneous operators sharing a single station. Built with Go and Svelte, it runs as a single binary on Windows, Mac, Linux, and Raspberry Pi.

Named for the direwolf companion from ASOIAF, Nymeria is designed to work beautifully alongside [Dire Wolf](https://github.com/wb2osz/direwolf) — but stands on its own as a complete APRS client.

---

## Why Nymeria?

Every APRS client available today suffers from the same problems: UIs designed in the early 2000s, painful setup processes, poor cross-platform support, and zero multi-user capability. The options are:

- **YAAC** — Java Swing UI, actively maintained but looks and feels dated. Cross-platform via Java, which brings its own headaches. Single-user only.
- **APRSISCE/32** — Windows only. Steep learning curve. Single-user.
- **Xastir** — Powerful but complex. Linux-focused. UI from another era. Single-user.
- **PinPoint APRS** — Lightweight but limited feature set. Single-user.
- **aprs.fi app** — Mobile, great for monitoring, but not a full station client.

None of these support multiple operators sharing a station. None have a modern, responsive web UI. None can be deployed as a shared operational tool for emcomm or event support.

Nymeria fixes all of this.

---

## Core Design Principles

### Nymeria is an APRS client, not a Direwolf frontend

Direwolf is an excellent RF backend, and Nymeria works beautifully with it. But Direwolf is just one transport option. Nymeria connects to APRS-IS directly, speaks KISS to hardware TNCs, and can operate with no radio at all. This makes it useful to a much wider audience — from the operator with a full RF station to someone who just wants to monitor APRS traffic from a browser.

### Shared operational picture

One Nymeria instance, one radio, multiple operators. Every connected browser sees the same real-time map, the same stations, the same messages. This is the feature no other APRS client offers and the one that emcomm teams desperately need.

### Simple to deploy, powerful to use

A single binary with the UI embedded. Download it, run it, open a browser. No Java runtime, no dependency chains, no package managers. For advanced deployments, Docker Compose bundles Nymeria with Direwolf for a turnkey RF station.

### Handles the complexity so operators don't have to

APRS is a complicated protocol with decades of accumulated quirks. Nymeria abstracts that complexity behind a clean interface while still exposing full control for power users. A new ham can connect to APRS-IS and see stations on a map in under a minute. An experienced operator can configure custom objects, manage message retry behavior, and run full net control operations.

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                       Svelte UI                          │
│                                                          │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │   Map   │ │ Station  │ │ Messages │ │  Objects /   │  │
│  │(Leaflet)│ │  List /  │ │  / Chat  │ │ Annotations  │  │
│  │         │ │  Detail  │ │          │ │              │  │
│  └─────────┘ └──────────┘ └──────────┘ └─────────────┘  │
│  ┌──────────────────────────────────────────────────┐    │
│  │  Net Control Dashboard (Roster/Missions/Timeline) │    │
│  └──────────────────────────────────────────────────┘    │
│  Compiled to static assets, embedded in Go binary        │
└──────────────────┬───────────────────────────────────────┘
                   │
                   │ WebSocket (real-time feed)
                   │ REST API (config, queries, actions)
                   │
┌──────────────────┴───────────────────────────────────────┐
│                      Go Backend                          │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │ APRS Packet  │  │   Station    │  │   Message     │  │
│  │   Parser     │  │   Tracker    │  │   Engine      │  │
│  │              │  │              │  │               │  │
│  │ Decode all   │  │ Position,    │  │ Send/receive, │  │
│  │ APRS packet  │  │ track, icon, │  │ ack/retry,    │  │
│  │ types into   │  │ last heard,  │  │ conversation  │  │
│  │ structured   │  │ RF/IS source │  │ threading     │  │
│  │ data         │  │              │  │               │  │
│  └──────────────┘  └──────────────┘  └───────────────┘  │
│                                                          │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────┐  │
│  │   Object     │  │  Activity    │  │  Multi-User   │  │
│  │   Manager    │  │  Logger      │  │  Session Mgr  │  │
│  │              │  │              │  │               │  │
│  │ APRS objects,│  │ All actions  │  │ Roles, claim  │  │
│  │ items, local │  │ timestamped  │  │ system, user  │  │
│  │ annotations  │  │ and logged   │  │ presence      │  │
│  └──────────────┘  └──────────────┘  └───────────────┘  │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │           Net Control Manager                     │    │
│  │                                                   │    │
│  │  Net lifecycle, operator roster, missions,        │    │
│  │  roll call, timeline logging, NCS transfer        │    │
│  └──────────────────────────────────────────────────┘    │
│                                                          │
│  ┌──────────────────────────────────────────────────┐    │
│  │           Transport Layer (pluggable)             │    │
│  │                                                   │    │
│  │  ┌────────────┐ ┌────────────┐ ┌──────────────┐  │    │
│  │  │  KISS TCP  │ │  APRS-IS   │ │ Serial / BLE │  │    │
│  │  │            │ │  Direct    │ │    KISS       │  │    │
│  │  │ Connect to │ │ TCP socket │ │ Hardware TNC │  │    │
│  │  │ Direwolf   │ │ TNC2 text  │ │ Mobilinkd,   │  │    │
│  │  │ port 8001  │ │ format     │ │ Digirig, etc │  │    │
│  │  └─────┬──────┘ └─────┬──────┘ └──────┬───────┘  │    │
│  └────────┼──────────────┼───────────────┼──────────┘    │
└───────────┼──────────────┼───────────────┼───────────────┘
            │              │               │
       ┌────┴────┐    ┌───┴────┐     ┌────┴──────┐
       │Direwolf │    │APRS-IS │     │ Hardware  │
       │ (RF via │    │Servers │     │ TNC +     │
       │soundcard)│    │        │     │ Radio     │
       └─────────┘    └────────┘     └───────────┘
```

### Transport Layer

The transport layer is a Go interface. Each transport implements connect, disconnect, send frame, and receive frame. Multiple transports can be active simultaneously — for example, receiving on both RF (via Direwolf) and APRS-IS at the same time, with the backend handling deduplication.

```go
type Transport interface {
    Name() string
    Connect(ctx context.Context, cfg TransportConfig) error
    Disconnect() error
    Send(frame APRSFrame) error
    Receive() <-chan APRSFrame
    Status() TransportStatus
}
```

#### KISS TCP (Direwolf)

Connects to Direwolf's KISS TCP port (default 8001). Direwolf handles all DSP, modem, AX.25 framing, PTT control, and soundcard interfacing. Nymeria sends and receives raw KISS frames. This is the recommended path for soundcard-based RF setups.

**Settings → Transports → KISS TCP** discovers TNCs: a TCP probe of `localhost:8001`, plus mDNS DNS-SD for **`_kiss-tnc._tcp`** (Direwolf 1.7+ on Linux/macOS; instance names like `Dire Wolf on radiopi`). Windows Direwolf does not advertise; pick **This computer** if it is listening locally, or enter host/port manually. Persist is still `host` + `port`. Same Quiet / KISS heard chips as serial.

Direwolf also exposes an AGWPE interface (default port 8000) which provides higher-level features like monitoring decoded packets. KISS is preferred for Nymeria because it gives full control over the raw frames.

#### APRS-IS Direct

Connects directly to APRS-IS servers (typically `noam.aprs2.net:14580` or regional rotators) over a plain TCP socket. The protocol is straightforward: authenticate with callsign and passcode, set server-side filters, then send/receive TNC2-format text lines delimited by CR/LF.

This transport works with no radio hardware at all. It also supports the APRS-IS filter system for limiting the firehose to a geographic area, specific stations, or other criteria.

#### Serial KISS

Speaks KISS protocol directly to hardware TNCs over serial ports (USB-serial, RS-232, Bluetooth SPP). This supports Kenwood TH-D74/TH-D75 (built-in TNC in KISS), Mobilinkd TNC3/TNC4, Digirig, NinoTNC, and traditional hardware TNCs in KISS mode.

**Settings → Transports** enumerates serial ports on the **Nymeria host** (not the browser). Pick a friendly name (`TH-D74 (COM5)` on Windows, `/dev/serial/by-id/…` on Linux) instead of typing a path. Baud is a select of standard rates. Device profiles fill baud and show radio-specific help.

**Port open** only means the COM handle opened — KISS has no handshake. **Quiet** means no inbound KISS yet (radio not in KISS, wrong COM, or a silent frequency). **KISS heard** means at least one AX.25 frame was decoded. RX/TX on that card are Nymeria’s write/decode counts, not proof of PTT.

**Kenwood TH-D74 / TH-D75**

- Enter KISS with **[F][LIST]** until the display shows **KISS+1200** or **KISS+9600**. Do **not** send `KISS ON` / `RESTART` (that is D72/D710).
- **Menu 505** is the on-air 1200/9600 rate — not the USB serial baud. USB CDC usually ignores host baud; 9600 is fine. Bluetooth SPP commonly uses 115200.
- **Windows:** install Kenwood’s [USB CDC virtual COM driver](https://www.kenwood.com/i/products/info/amateur/thd74_vcp_e.html) **before** first plug-in — **not** Silicon Labs CP210x. Device Manager → Ports shows `TH-Dxx (COMxx)`. **Menu 980 Mass Storage removes the COM port.**
- Bluetooth pairing can create several COM ports; only one is the KISS SPP port (`Bluetooth-Incoming-Port` is not it).
- Linux: typically `/dev/ttyACM*` (`cdc_acm`); add the Nymeria user to `dialout` and log out. macOS: `/dev/cu.usbmodem*` (prefer `cu` over `tty`).

### Deployment Scenarios

| Scenario | Transports Active | Hardware Needed |
|---|---|---|
| Monitor only (no radio) | APRS-IS | Computer with internet |
| Full RF station (soundcard) | KISS TCP + APRS-IS | Computer + soundcard interface + radio |
| Hardware TNC portable | Serial KISS | Computer/Pi + Mobilinkd/Digirig + HT |
| Windows laptop + TH-D74 USB | Serial KISS | TH-D74/D75 in KISS, Kenwood USB CDC VCP, Settings port picker |
| Headless IGate on Pi | KISS TCP + APRS-IS | Pi + soundcard interface + radio |
| Emcomm field deployment | KISS TCP or Serial KISS | Pi/laptop + radio + WiFi AP |

---

## Multi-User Model

### Shared State

The Go backend is the single source of truth. It maintains:

- All heard stations and their current state (position, track, symbol, last heard, source)
- Active APRS objects and items
- Message conversations and their state (pending, acked, failed)
- Local annotations (map markers; point annotations can be promoted to APRS objects)
- Connected users and their roles
- Complete activity log

Every connected browser receives real-time updates via WebSocket. When any client takes an action (sends a message, places an object), it flows through the backend, which validates it, executes it, logs it, and broadcasts the result to all connected clients.

### Roles

Authentication uses an admin-approved invite flow designed for field use — no accounts, no passwords, no PINs. The first user to connect automatically becomes Admin. Subsequent users enter their display name and wait for an admin to approve their access request with a role assignment. Approval and denial happen in real-time via WebSocket — the requesting user's browser updates instantly. Returning users whose sessions expired within a configurable reconnect window (default 4 hours) are auto-approved at their previous role when they reconnect with their saved token.

This zero-friction model replaced PIN-based auth in early 2025, making Nymeria instantly deployable in the field with no pre-configuration required.

| Role | Map View | Annotations | APRS Objects | Messages | Config | Approve Users |
|---|---|---|---|---|---|---|
| **Observer** | ✓ | — | — | Read only | — | — |
| **Plotter** | ✓ | Create/edit | Create/edit | Read only | — | — |
| **Operator** | ✓ | Create/edit | Create/edit | Send/receive | — | — |
| **Admin** | ✓ | Create/edit | Create/edit | Send/receive | Full | ✓ |

All read-only API endpoints (stations, messages, annotations, etc.) require at least Observer-level authentication. The WebSocket connection requires a valid session token. Unauthenticated requests receive 401; pending (not yet approved) users receive 403.

### Message Claiming

When an inbound APRS message arrives, all operators see it. An operator "claims" a conversation thread to indicate they're handling it. Other operators can see the claim and the response being composed. This prevents duplicate replies from a shared station.

Claim status is immediately visible to all operators — the conversation list shows who has claimed each thread.

### Read State

Unread counts are shared, not per-operator. Each conversation carries a single read marker on the server; an inbound message counts as unread only while it is newer than that marker. Opening a thread advances the marker, which clears the badge for **every** connected browser at once.

This matches the claiming model: a shared station has one operational picture, so once anyone has read a message the net does not need to keep seeing it flagged. The marker is persisted, so the cleared state survives a page reload and a server restart, and it only ever moves forward — a late request from a second browser cannot resurrect already-read traffic.

### Annotations vs APRS Objects

This is a critical UX distinction:

- **Annotations** are local to Nymeria. They appear on every connected browser's map. Use them for internal coordination — shelter locations, road closures, staging areas, notes. Saving an annotation never keys the radio.
- **APRS Objects / Items** are transmitted over RF and/or APRS-IS. They appear on other stations' maps. The UI must make it unmistakably clear when an action will key up the radio.

**What can go over the air:** only **point** annotations can be promoted to an APRS Object (`POST /api/annotations/{id}/transmit`). The label is truncated to 9 characters and mapped to a category symbol. Line and area annotations stay on Nymeria maps.

APRS itself is a point protocol for named map entities:

- **Objects** (`;`) — named point, 9-character name, optional comment. This is what the annotation bridge transmits.
- **Items** (`)`) — named point, 3–9 character name. Nymeria can create items separately; annotations always become objects.
- **Area Objects** (APRS 1.01 Ch. 9) — a later encoding that can represent a circle, ellipse, triangle, box, or line via special comment fields. Nymeria does not implement this.
- **Multiline** (APRS 1.2) — a comment-field polyline extension, not widely supported. Nymeria does not implement this.

There is no standard APRS encoding for arbitrary GeoJSON lines or polygons. The annotation panel shows an **APRS** badge on point types (and on categories that allow a point) so operators can see at a glance what can be transmitted.

---

## APRS Protocol Support

### Packet Types

Nymeria parses and displays all standard APRS packet types:

- **Position reports** — lat/lon with symbol, with or without timestamp, with or without messaging capability
- **Compressed position** — Base91 encoded, more compact
- **Mic-E** — Position encoded in the destination address field (Kenwood, Yaesu radios)
- **Objects and Items** — Named entities placed on the map by other stations
- **Messages** — Addressed text messages with ack/rej mechanism
- **Bulletins and Announcements** — Broadcast text to all stations
- **Status reports** — Free-text status from stations
- **Weather reports** — Temperature, wind, rain, barometric pressure, humidity
- **Telemetry** — Analog/digital channel data with labels and coefficients
- **Queries and Responses** — ?APRS? and other standard queries
- **Direction Finding / DF** — Bearing and signal strength reports
- **Third-party traffic** — Packets forwarded from one network to another

### APRS Symbol Table

APRS uses a two-character symbol system: a table selector (`/` for primary, `\` for alternate) and a symbol character (printable ASCII). This yields ~188 base symbols, plus overlay characters (0-9, A-Z) that modify alternate table symbols. Nymeria currently uses color-coded Lucide icons for ~50 common primary and alternate table symbols, with a fallback for unrecognized codes.

### Map Features

- **Station position and tracks** — Current position and historical track with RF-heard vs APRS-IS-only visual distinction
- **Objects and Items** — Named points rendered on the map (APRS objects/items have no native line/area geometry)
- **Weather overlay** — Weather stations displayed with current conditions and staleness color coding
- **Direction finding overlay** — DF bearing lines with signal strength and triangulation
- **Dead reckoning** — Projection cones for moving stations showing estimated position with uncertainty
- **Roster-only map filter** — A **Roster only** toggle in the map overlay palette hides every station that is not checked into the active net, so a busy APRS map collapses to just the people working the event. The roster includes each operator's linked tracked devices, so an operator whose position arrives from their tracker stays visible. It overrides the station age filter rather than intersecting it — a checked-in operator who has gone quiet is exactly the station net control most needs to see. The toggle is disabled with a stated reason when no net is open or the roster has nothing on the map, so a persisted setting can never blank the map on a later day.
- **Call-sign labels** — Optional permanent labels beside station markers so operators can identify stations at a glance without clicking. Off by default to keep dense maps readable; toggled from the map overlay palette
- **Roster-only scope** — "Roster only" scopes the whole app, not just the map: the station list, the inline search, the search overlay and the command palette all show the same stations the map does, and each says how many it is hiding so a short list is never mistaken for a quiet net
- **Map viewport culling** — Above 200 stations the map only builds markers for what is on screen (plus half a viewport of margin), never culling the selection, a hovered track, an open label, or a station whose drawn track crosses the view. Chosen over clustering or canvas because it is the only one of the three the operator cannot see. Measured at 960 stations while panning at working zoom: marker DOM nodes 961 → 53, main-thread work 25.4s → 4.2s, CPU 62% → 24%
- **Net Control header** — Ending a net is separated from dismissing the panel. The status badge is the lifecycle control ("OPEN 1h 12m"), opening a menu that names the net, when it opened and who has it, with a single "End net…" row. The confirmation names the net on its button, says how many operators are still checked in and what becomes of them, notes that the roster, timeline and ICS-309 log are kept and exportable, and states that ending a net is final. The ✕ glyph no longer appears in the panel, so ✕ means dismiss and nothing else. Roll Call and Log Note carry visible text; exports and views sit behind an overflow menu, because a tooltip is not a label on a touch device
- **Mobile navigation** — The toolbar lives in the bottom sheet's peek row as a labelled horizontal rail, so it travels with the sheet and can no longer be covered by an open panel at any drag position. Every target is labelled in text and at least 44px
- **Course distance (Next Stop)** — Distance from your position to the next aid station measured **along the route line**, not as the crow flies. A pill on the map answers with no taps; long-press anywhere, or use a station's Distance button, to measure from somewhere else. Every answer is badged ROAD or DIRECT, with the badge colour repeated as the pill border, so a straight-line figure can never be read aloud as road miles. Expanding the pill gives your own mile marker, the next three stops, and how far off the line you are. Computed client-side, so it works with no cell service
- **Map HUD** — Every on-map control lives in one column down the map's left edge: a row of tools (zoom, follow-me, return to ops view, layers), then status chips (GPS fix, NWS link), then the next-stop readout, then — on a bike ride — the SAG dock, which takes the height that is left. The rows are in normal flow, so a chip appearing or the next-stop card expanding moves the dock down instead of landing on it, and the space between controls still pans the map. The layers panel opens in the browser's top layer beside the column, so nothing can cover it and the dock stays readable while layers change; on a phone it drops under its button and stops above the bottom sheet. "Click the map to place" hints drop below the column on phones so they are never hidden behind it. A pickup at a numbered rest stop is ranked by road miles in dispatch focus, and the candidate panel only says "No course loaded" when there is none
- **SAG dock actions** — On a bike ride the SAG dock beside the map is where driver radio calls are worked, without opening the SAG board. Every active leg shows one button naming the vehicle and its next state ("SAG 3 → On scene"); *Loaded…* and *Delivered…* open a short confirm prefilled with the usual answer (everyone aboard, bikes as expected, the planned dropoff), with per-rider and destination changes one tap away. Skips, rider outcomes (rode on, declined, not found, to medical) and release sit in a separate ⋯ menu and always confirm. Advances cannot be undone, so a committed button shows ✓ and locks for a moment, and a confirm never opens under the finger that opened it. A **Requests / Vehicles** switch lists every unit by name with seats, racks, position age (stale said in words) and each of its jobs with the same actions. Clicking a request zooms the map to its pickup, vehicle and dropoff, a vehicle zooms to its last fix, and **All SAG** fits every open pickup and unit, always clear of the dock, rail or phone sheet. Keyboard: Enter runs a leg's action, `o` opens its menu, `z` zooms, `Shift+Z` fits all, `v` switches view, `f` finds a unit by name
- **Mark sweep passed** — Picking the stop the sweep just passed is a list of large buttons (number, name, mile, state), not a dropdown, with the next stop preselected so the usual case is one tap. The commit button names the stop ("Sweep passed #3"). A search by stop name or number appears only when the stops do not fit on the screen, and narrowing to one stop selects it. Available from the desktop strip and from the phone's SituationBoard rail
- **Offline tile support** — Pre-cached OpenStreetMap tiles for field deployment with no internet. Rate-limited tile fetching for OSM policy compliance

---

## Activity Logging

Every action in Nymeria is logged with a timestamp, the user who initiated it (if multi-user), and the result. This includes:

- Packets received (decoded, with source transport)
- Packets transmitted
- Messages sent and received, with ack status
- Objects and annotations created, modified, deleted
- User connections and disconnections
- Transport connect/disconnect events
- Configuration changes

### ICS-309 Generation

The ICS-309 Communications Log is a standard FEMA/ICS form used during emergency activations. Nymeria generates ICS-309 forms automatically from its message traffic, covering the time period of an activation. Net session data auto-populates header fields. Export via print-to-PDF (Ctrl+P) or CSV download.

---

## Technology Stack

### Backend: Go

- Single compiled binary, cross-platform (Windows, Mac, Linux, ARM/Pi)
- Excellent concurrency model for managing multiple transports and WebSocket connections
- `embed` package bundles the compiled Svelte UI into the binary
- Serial port support via `go.bug.st/serial`
- Pure-Go SQLite via `modernc.org/sqlite` (no CGO required)

### Frontend: SvelteKit 5

- Compiled to static assets via adapter-static, embedded in the Go binary
- Reactive, minimal overhead — runs well on low-powered devices (Pi, tablets)
- WebSocket connection to backend for real-time updates
- Map rendering via Leaflet with OpenStreetMap tiles

### Data Storage

- In-memory primary store for real-time station state
- SQLite for persistent storage: activity logs, station data, message history, net control, annotations
- Single-file, zero-config, embedded — fits the single-binary philosophy

### Deployment Options

**Single binary (recommended for most users):**
```
$ ./nymeria --listen :8080
```

**Windows desktop app:** Download `Nymeria-desktop-windows-amd64.exe` from Releases — same server and UI in a native window with tray support (see [Desktop App (Windows)](#desktop-app-windows)).

**Docker Compose (full RF station with Direwolf):**

See `docker/` directory for production-ready `docker-compose.yml` with Direwolf, soundcard passthrough, and example configs. Works on amd64 and arm64.

---

## Desktop App (Windows)

The Windows desktop build wraps the same Nymeria server and embedded web UI in a native window using Wails v3 and WebView2. The full web UI — including live `/ws` updates — is served from `127.0.0.1` inside the process; the webview loads that local server rather than intercepting assets.

**Requirements:** Windows 10/11. The built-in window uses the WebView2 runtime (preinstalled on Windows 11 and most Windows 10 systems). If WebView2 is not installed, the app automatically falls back to **browser mode**: it keeps running in the system tray, serves the UI at its local address, and opens your default browser — the tray menu offers "Open in Browser" and launching the exe again re-opens the UI.

**Data location:** `%APPDATA%\Nymeria` — config (`nymeria.yaml`), database (`nymeria.db`), and map tiles (`tiles/`).

**LAN access:** Default listen is localhost-only. Set `server.listen: "0.0.0.0:8080"` in the config to let phones and laptops on the LAN open the UI in a browser.

**Tray behavior:** Closing the window hides the app to the system tray; choose Quit from the tray menu to stop the server.

Headless binaries and Docker remain fully supported and unchanged. A one-click installer is planned; the current release artifact is the standalone exe `Nymeria-desktop-windows-amd64.exe`.

---

## Configuration

YAML configuration file. Sensible defaults for everything — the minimal config is just your callsign. See `nymeria.example.yaml` for the full reference. On first launch with no config file, a setup wizard walks you through the basics.

---

## Releases

Binaries for Windows (desktop and console), Linux x86-64/ARM64 and macOS Intel/Apple Silicon are attached to every release, with SHA-256 checksums.

| Version | Title | Notes |
|---|---|---|
| [v0.13.1](https://github.com/longjos/Nymeria/releases/tag/v0.13.1) | Only What Is Actually Inside | "Affects (yours)" becomes a containment test, real provenance counts, visible statement polygons, alert detail rework |
| [v0.13.0](https://github.com/longjos/Nymeria/releases/tag/v0.13.0) | Weather That Knows Where Your Net Is | Live NWS watches/warnings/advisories scoped to the net footprint (**schema v24**), map camera persistence, mobile layout fixes |
| [v0.12.2](https://github.com/longjos/Nymeria/releases/tag/v0.12.2) | Backlog Clearance | Roster-only becomes an app scope, map viewport culling, net lifecycle integrity and NCS authorisation |
| [v0.12.1](https://github.com/longjos/Nymeria/releases/tag/v0.12.1) | Net Control Freeze Fix | Fixes a frozen UI when opening Net Control with checkpoints laid out; units now an app-level setting |
| [v0.12.0](https://github.com/longjos/Nymeria/releases/tag/v0.12.0) | How Far to the Next Rest Stop | Course distance, GPX waypoint classification, roster-only map filter |
| [v0.11.0](https://github.com/longjos/Nymeria/releases/tag/v0.11.0) | Real Mission Assignment and a Much Quieter Map | Mission assignment unified (**schema v23**), map render performance, call-sign labels |
| [v0.10.0](https://github.com/longjos/Nymeria/releases/tag/v0.10.0) | GPS From Your LTE Modem | ModemManager GPS source |
| [v0.9.0](https://github.com/longjos/Nymeria/releases/tag/v0.9.0) | Live GPS, Imported Sets and Spoken Locations | Live GPS, annotation batches (**schema v22**), what3words |
| [v0.8.0](https://github.com/longjos/Nymeria/releases/tag/v0.8.0) | Serial Port Picker and Direwolf Discovery | Serial port discovery, TNC profiles |

Schema migrations run automatically on first launch and are one-way — an upgraded database cannot be read by an older build, so back up `nymeria.db` before upgrading if you want a way back.

---

## Current Status

**Phases 1–4 are complete. Phase 5 is substantially complete.** Outbound AX.25 paths for messages and beacons/objects are configurable (standard presets or custom; default `WIDE1-1,WIDE2-1`) so RF / Direwolf stations are relayed instead of going `via TCPIP*` (#85). Settings → Transports discovers host serial ports and configures Kenwood TH-D74/D75 KISS (and other hardware TNCs) with a port picker, baud select, and device profiles — no more typing `/dev/ttyUSB0` on Windows. GPX import now also parses `<trk>`/`<rte>` track and route elements into route line annotations (not just `<wpt>` waypoints), joining multiple track segments into one line. GPX/KML imports, cross-net copies, and event templates now stamp created annotations with a shared batch id, so a whole imported set can be removed in one action with a 60-second undo (schema v22); annotations created before v22 remain ungrouped, since historical import boundaries can't be reconstructed. Clicking an annotation marker on the map now reliably reveals it in its panel — expanding a collapsed imported set and clearing any blocking filter first — instead of a brief flash that could point at nothing. Mission creation was redesigned around a single searchable location control backed by every net location, plus a one-click "choose on map" draft pin, so setting a mission's location no longer means hand-typing coordinates. That same location control now also resolves a what3words address (e.g. `///filled.count.soap`) heard over the radio — dropping a draggable draft pin and flying the map to it so the NCS can visually confirm before creating the mission — a feature that stays completely invisible until a free what3words API key is configured in Settings. Mission assignment is now a single concept: picking operators in the mission-create form assigns them for real — the same operator chips, status dots and unassign buttons that appear on the mission card afterwards — instead of the cosmetic "→ CALL" text it used to produce. Assignment lives entirely on the operator record (`NetCheckIn.MissionIDs`), so the situation board, dashboard incident feed, map assignment lines, roll call and auto-unassign-on-complete all see it; the vestigial `NetMission.AssignedTo` and `NetCheckIn.Assignment` fields are retired, with a schema v23 migration folding any existing `assigned_to` callsign into the matching operator (unmatched callsigns are left behind rather than failing the upgrade). Operators can also be attached or detached from whichever object the NCS is holding — `POST`/`DELETE /api/nets/{id}/missions/{mId}/operators/{ciId}` mirrors the existing check-in-scoped route — and the roster CSV export now carries a `missions` column of real mission titles in place of the always-empty `assignment` column. A browser performance pass fixed the main-thread saturation that showed up with a few hundred stations on the map: every inbound APRS packet used to rebuild the Leaflet icon and destroy/recreate the tooltip for *every* marker, not just the station that moved (measured at 84 ms of main-thread work per packet, 71% of a CPU core at 227 stations and a wedged tab at 2,000). Marker icons, tooltips and track polylines are now cached against a signature of their inputs and only rebuilt when that signature changes, station store writes are coalesced to one per animation frame instead of one per packet, and map layer work is skipped entirely while the tab is hidden. Measured result at matched traffic: 71% -> 10% of a core at ~250 stations, 28% at 960 stations, and hidden-tab CPU from ~103% to 0.4%. Interactive panning at high marker counts is improved but still bounded by browser paint of one DOM node per marker, which would need clustering or canvas rendering to go further. Course distance answers the question a rider actually asks: a Next Stop pill on the map shows the distance from the operator's GPS fix (or any long-pressed point, or a station's position) to the next aid station **along the course**, not as the crow flies — the distinction that matters when the answer is going out over the radio. It is measured client-side against the imported route line, so it works with no cell service, and the number is badged ROAD or DIRECT with matching border colour so the two can never be confused at arm's length. Expanding the pill shows the operator's own mile marker, the next three stops, and how far off the line they are. GPX import now also classifies waypoints: route planners emit a turn cue per instruction, and the real 48-mile course file carries 45 cues named "Left"/"Right"/"Straight" alongside 4 real stops, so cues are dropped at import and rest stops land as Aid annotations using the exporter's own `<type>`/`<cmt>` tags. Nymeria is a production-ready, multi-user APRS client with full RF station capability and comprehensive emergency communications features. It connects to APRS-IS, Direwolf via KISS TCP, and hardware TNCs via serial KISS — supporting simultaneous dual-transport operation with automatic deduplication.

Multiple operators share a single station with admin-approved role-based access (no accounts, no passwords), message claiming for dispatch coordination, and real-time activity logging. The Net Control Dashboard provides complete net lifecycle management: operator roster with smart status tracking, mission assignment, roll call, timeline logging, NCS transfer, and an NCS command palette for single-keystroke high-tempo operations. Annotations provide unified geographic markup (14 categories, net-scoping, GPX/KML import, APRS object bridge), while the situation board surfaces actionable intelligence (missing/stale/emergency operators) without hunting through tabs.

Phase 5 advances include weather dashboard, telemetry graphing, moving object enhancements (direction arrows, dead reckoning, track highlighting), checkpoint progress tracking for linear events, direction finding overlay, packet inspector, first-run setup wizard, APRS-IS filter builder, hot-reload config, map overlay controls, station traffic categorization, and live GPS with an own-position marker and follow toggle. The UI is fully responsive (desktop + mobile) with a unified map-centric command-and-control interface.

### Changelog

- **2026-12-04** — Roster status, traffic and staleness words and colours come from one source (`rosterMeta.ts`); BRB reads "Standing by" everywhere, including the command bar; red is reserved for Missing, emergency and overdue; the palette's mission chips use the traffic colours and its Status menu no longer offers a fake "Checked out".
- **2026-12-04** — Roster ages, the Stale metric and the urgency sort now tick on a shared clock instead of waiting for a check-in change; clock-only re-sorts wait while focus is inside the roster; pin chips colour their age (10 / 20 / 30 min).

### What Works Today

#### Phase 1 — Core Client
- **Unified map-centric UI** — Single-page command-and-control interface with the map always visible. Desktop: floating toolbar + slide-in right panel (380px). Mobile: floating action buttons + draggable bottom sheet with peek/half/full snap points and velocity-based flick gestures
- **Station detail panel** — Tabbed view (Info / Messages / Track) slides in when clicking a station marker or selecting from the list. Info shows position, speed, course, altitude, symbol, source. Messages tab has inline compose with 67-char APRS limit. Track tab shows coordinate history
- **Inline search** — Desktop: search input in toolbar with dropdown results. Mobile: full-screen search overlay with auto-focus. Both filter stations by callsign or comment text, select to fly-to on map
- **Message to unknown stations** — Can compose and send messages to any callsign, even ones not yet heard. The detail view gracefully degrades to a compose-only interface with "Not yet heard" indicator
- **Connection status indicator** — Live WebSocket state (Connected/Disconnected/Reconnecting) shown as a pill with animated dot. Desktop: bottom-left. Mobile: in bottom sheet peek bar
- **APRS-IS connectivity** — TCP connection with passcode authentication, server-side filtering, automatic reconnect with exponential backoff (1s to 5min cap)
- **Full packet parsing** — All standard APRS types: position (compressed/uncompressed), Mic-E, messages, objects, items, weather, status, telemetry, third-party, queries. APRS 1.2 extensions: !DAO! precision, frequency-in-comment, microwave band prefixes, supersonic speed, AutoAnswer convention, weather radiation/voltage/flood fields
- **Station tracking** — In-memory tracker with position history, deduplication (FNV64a hash, 30s window), geographic bounding box queries, prefix search, 80-minute stale timeout with background sweep
- **Messaging** — Full state machine (pending/sent/acked/rejected/failed), retry with exponential backoff (30s initial, 2x, 5min cap, 7 retries), auto-ack inbound, conversation threading, bulletin support, dedup. Configurable New-N AX.25 path for messages and acks (presets: Direct, Fill-in, Mobile, Fixed, Rural, Mountain, Internet, or custom; default `WIDE1-1,WIDE2-1` — #85). Deprecated RELAY/WIDE/TRACE and WIDE3+ paths are rejected. The live path is shown next to every Send / Transmit control, and message/bulletin compose can override it per transmission
- **Unread tracking** — Each conversation carries a persistent read marker, so the unread badge clears when an operator actually reads the thread and survives reload and restart. New traffic on an already-read thread re-raises the badge. Read state is shared: clearing it on one browser clears it on every connected browser via WebSocket
- **Real-time WebSocket feed** — Station and message events broadcast to all connected browsers via coder/websocket
- **REST API** — Stations (with bounds/search), messages (per-callsign), transports, health, config, beacon, objects, items
- **APRS symbols** — Color-coded circular icon system covering ~50 common primary/alternate table symbols with fallback for unknown codes
- **SQLite persistence** — WAL mode, version-based migrations, CRUD for stations, track points, messages, and activity log
- **YAML config** — Validation (callsign, SSID 0-15, lat/lon bounds, listen address, transport configs, digipeater paths), environment variable overrides (NYMERIA_LISTEN, NYMERIA_CALLSIGN, NYMERIA_DB_PATH, NYMERIA_LOG_LEVEL), documented example file
- **Single binary** — `make build` produces a single `./nymeria` binary with the SvelteKit UI embedded via `go:embed`

#### Phase 2 — RF Integration
- **KISS protocol codec** — Full KISS framing (encode/decode/escape/unescape) and streaming frame reader for byte-level KISS protocol handling
- **AX.25 codec** — Encode/decode AX.25 frames (address encoding with callsign left-shift, SSID byte, H-bit for has-been-digipeated, control/PID fields). Bidirectional conversion between APRSFrame and binary AX.25 format
- **KISS TCP transport** — Connect to Direwolf (or any KISS-over-TCP TNC) on configurable host:port (default localhost:8001). Settings discovers `localhost:8001` and LAN Direwolf via `_kiss-tnc._tcp` mDNS; manual host/port remains. Automatic reconnection with exponential backoff, KISS frame reading via stream reader, AX.25 encode/decode for send/receive
- **Serial KISS transport** — Connect to hardware TNCs (Kenwood TH-D74/D75, Mobilinkd, Digirig, NinoTNC) over serial ports. Cross-platform via go.bug.st/serial. Settings port picker enumerates host COM/`tty` devices with USB product/VID labels, standard baud select, and TNC profiles. USB disconnect detection with automatic reconnection. Status chips distinguish **Port open** (OS handle only) from **Quiet** (no KISS yet) vs **KISS heard** (decoded inbound frame); RX/TX counts update after send. KISS has no ping — inbound frames are the only liveness signal
- **Dual transport operation** — RF and APRS-IS active simultaneously. Packet deduplication across transports using source callsign + payload hash with configurable time window (default 30s). Per-transport packet statistics (RX/TX counts)
- **Per-transport station sources** — Each station tracks the full set of transports it was heard on (persisted across restarts, schema v20 migrates legacy data). Station roster filter chips let you isolate Internet-only vs RF-only stations. Transports accept an optional custom `name` in config (e.g. "HA2 BT TNC") used in the roster chips, transport panel, and settings. Contributed by @emuehlstein (#73)
- **Send routing** — Send to all connected transports, or target specific transport by ID via `SendVia()`. Per-transport TX stats tracking
- **Position beaconing** — Configurable fixed-interval beaconing (default 10 minutes). Standard APRS uncompressed position reports with callsign, symbol, and comment. Manual "beacon now" trigger via REST API (`POST /api/beacon`). Automatic suppression when no transports connected. Beacon and object/item frames share a configurable AX.25 path (same presets as messages, independently settable)
- **APRS objects and items** — Create, modify, and kill APRS objects (9-char name) and items (3-9 char name). Automatic retransmission at configurable interval. Kill frame transmission (3x over 30 seconds). REST API for CRUD operations (`/api/objects`, `/api/items`). Object/item payloads formatted per APRS spec with timestamps and position
- **Transport status monitoring UI** — Real-time transport panel showing all configured transports with connection state (green/red/yellow indicators), packet counts (RX/TX), last activity time, and error messages. WebSocket-driven live updates. Integrated into toolbar with radio icon button
- **Docker Compose deployment** — Production-ready `docker-compose.yml` bundling Nymeria with Direwolf. Soundcard passthrough for RF operation. Volume mounts for config and persistent data. Example configs for both Direwolf and Nymeria. Healthcheck endpoint. Works on amd64 and arm64 (Raspberry Pi 4)

#### Phase 3 — Multi-User
- **Admin-approved invite flow** — No accounts or passwords. First user auto-becomes Admin. Subsequent users enter a display name and wait for admin approval with role selection. Real-time WebSocket delivery of approval/denial events. Returning users auto-reconnect at their previous role within a configurable reconnect window (default 4 hours). In-memory sessions with crypto/rand tokens, configurable inactivity timeout with background sweep. All read endpoints require authenticated approved session; WebSocket requires token auth via query parameter
- **4-tier role system** — Observer (read-only map/stations/messages), Plotter (+ annotation create/edit/delete), Operator (+ message send, object/item CRUD, beaconing, conversation claiming), Admin (+ user management, role promotion). Role enforcement via chi middleware on all API endpoints
- **User presence** — Connected users listed in `/api/users` (tokens stripped). User menu in toolbar shows current user initial, name, role, and disconnect button. Real-time user list available to all connected browsers
- **Message claiming / dispatch queue** — Operators claim conversation threads to indicate they're handling a reply. Claim status visible to all operators as a tag in the conversation list. Claim/release buttons with one-click operation. Prevents duplicate replies from shared stations during emcomm operations
- **Local annotations** — Map markers (point, line, area) with GeoJSON geometry, labels, and styling. Stored in SQLite, synced across all connected browsers via WebSocket. Full CRUD API with plotter-level access control. Type validation ensures geometry matches annotation type. Saving is always local; only point annotations can later be promoted to APRS objects
- **Activity logging** — All user actions timestamped and attributed: session start/end, messages sent, objects created/killed, annotations created/deleted, beacon sends, transport events, config changes. Queryable with filters (time range, user, action type, pagination). CSV export for offline analysis. Real-time activity feed via WebSocket
- **Auth-aware frontend** — 3-state login overlay (request form → waiting for approval → denied with retry), session store with status-derived permissions (`isApproved`, `isPending`, `isDenied`, `canPlot`, `canOperate`, `canAdmin`), pending access request badge on settings icon, PendingApprovals admin component for real-time approve/deny with role picker, user menu component, role-gated UI elements. WebSocket connects immediately after login (even while pending) for real-time approval delivery. Data stores only initialize after approval. Activity panel with live updates and CSV export button

#### Phase 4 — Emcomm (Complete)
- **Net Control Dashboard** — Full Net Control Station (NCS) management panel integrated into the existing side panel / bottom sheet UI. Create, open, and close formal APRS nets with name, type (tactical/training/skywarn/traffic/emergency/custom), frequency, mission brief, and notes. SQLite-persisted with schema v4 migration (5 new tables, 10 indexes). Net summary generated on close with duration, check-in count, traffic handled, and missions completed
- **Operator roster** — Quick-add bar with callsign + traffic shortcut (R/P/W/E for routine/priority/welfare/emergency). Auto-populates operator position and details from APRS tracker data (tries exact match, root callsign, then prefix search). 7 operator statuses: available, assigned, enroute, on-scene, BRB, missing, released. Smart sort prioritizes urgency: missing → emergency → stale (>20min) → available → working → released. Roster search deduplication (typing an already checked-in callsign highlights their card instead of creating a duplicate). Fly-to button per operator for quick map navigation. Source-aware check-ins: APRS-detected stations tagged as "aprs", manually entered as "voice" with VOX badge
	- **Command palette** — The quick-add bar doubles as a full command palette for high-tempo NCS operations. Every action that previously required multi-click navigation through cards and menus can now be typed in a single command. Context-sensitive autocomplete after each token (Tab to complete, arrow keys to navigate suggestions). Color-coded mode indicator badge shows what action will execute before you press Enter. Toast confirmation on every action. Command history via Up/Down arrows (session-persisted, last 20). Escape clears. Fully backward-compatible — unrecognized input falls back to the original check-in behavior. Commands:
		- **Check-in:** `KD7BBC` (no traffic), `KD7BBC R` (routine), `KD7BBC E medical` (emergency, medical category)
		- **Status change:** `KD7BBC assigned`, `KD7BBC enroute`, `KD7BBC onscene`, `KD7BBC brb`, `KD7BBC missing` (only works for already-checked-in operators)
		- **Checkout:** `KD7BBC out`
		- **Note:** `KD7BBC note has medical supplies, ETA 10 min` (or shorthand: `KD7BBC n ...`)
		- **Mission create:** `mission Search Grid Alpha`
		- **Mission assign:** `KD7BBC assign Search Grid Alpha` (fuzzy matches active mission titles)
		- **Location update:** `KD7BBC loc Checkpoint 3` (matches net annotation names) or `KD7BBC loc 35.1234 -89.4567` (raw coordinates)
- **Mission management** — Full mission CRUD with title, description, priority (routine/priority/welfare/emergency), status (open/active/complete), location text, and lat/lon map coordinates. Mission-operator FK assignment supporting multiple operators per mission. Assign operators from roster cards or from mission cards (bidirectional). Priority-sorted mission list with color-coded left edge bars. Assigned operator chips with status-colored dots on mission cards. Elapsed time display. Filter chips (All/Active/Done) for mission tab. Smart sort: emergency > priority > welfare > routine, then active > open > complete
- **Timeline auto-logging** — Every net action automatically generates a timestamped event: net open/close, check-in/out, status changes, assignments, mission updates, roll calls, NCS transfers. Filterable by event type (chips) and by operator callsign (search input). Chronological feed with emoji icons
- **Roll call** — One-click roll call initiation logged to timeline. Per-operator roll call response recording with missed-count tracking. Auto-mark Missing after 2 consecutive missed roll calls (MissedRollCallThreshold = 2). Operators with missed roll calls shown with warning badge
- **NCS transfer** — Hand off net control to another operator with full attribution in timeline
- **Fuzzy operator search** — Substring match on callsign (not just prefix), so "YFA" finds "KG4YFA". Debounced 200ms auto-complete in quick-add bar. Non-APRS operators supported via manual entry
- **Operations view** — Save current map center/zoom as an operational viewport, then one-click return to it. Useful for maintaining a consistent area of operations view during net management
- **CSV roster export** — One-click download of operator roster as CSV from the roster tab header. Includes callsign, tactical call, operator name, status, traffic, source, location, assignment, check-in/out times, last heard, and missed roll calls
- **Net map overlays** — Status-colored halos on operator markers (green/blue/yellow/purple/orange/red/gray matching 7 operator statuses). Voice-only operators shown with square markers instead of circles. Mission flag markers color-coded by priority (green=routine, amber=priority, orange=welfare, red=emergency). Dashed blue assignment lines connecting operators to their mission locations. Staleness fade (opacity 0.4) on operators not heard for >20 minutes. Click operator halo → opens Net Control panel. Click mission flag → opens Net Control panel
- **Real-time sync** — All net control state (net, check-ins, missions, timeline) broadcast via WebSocket. 7 event types for instant multi-browser synchronization. Toolbar badge shows active net with operator count
- **REST API** — 20 endpoints under `/api/nets/` for full net lifecycle management including mission assignment/unassignment and CSV roster export. GET endpoints available to all authenticated users, write endpoints gated to Operator role
- **Tactical callsign aliases** — Global tactical callsign table mapping APRS callsigns to role/location identifiers (e.g., W4ABC-9 → "SHELTER-1"). Three assignment methods: pre-configured in YAML config, assigned via UI by Plotter+ users, or auto-detected from incoming APRS TACTICAL messages (`:TACTICAL :call=name;call2=name2`). Aliases persist in SQLite independently of net sessions. Displayed as primary label across all views — map marker tooltips, station cards, station detail headers, and search results. Station detail provides inline edit (pencil icon) for Plotter+ role. All search interfaces (station list, activity rail, mobile search overlay) match against both callsign and tactical alias. When a station checks into a net and has a global alias, the net check-in's tactical call is auto-populated. Real-time sync via `tactical_set` / `tactical_removed` WebSocket events. REST API: GET/PUT/DELETE `/api/tactical/{callsign}`
- **Mission-aware annotations** — Annotations extended with 8 categories (incident, resource, checkpoint, hazard, route, boundary, assignment, general), category-specific lifecycle statuses, and 4 priority levels (routine, priority, urgent, emergency). Category-geometry validation (e.g., incidents are points, routes are lines, boundaries are areas). Terminal status auto-sets resolvedAt. Filter by category, status, priority, and operation. Schema v7 migration adds all new columns with backward-compatible defaults
- **Annotation templates** — 15 builtin templates across 3 packs: Event (Aid Station, SAG Vehicle, Course Route, Incident Report, Start/Finish), SAR (Last Known Point, Search Sector, Clue, Base Camp, Hasty Search Route), Disaster (Shelter, Damage Assessment, Road Closure, Distribution Point, Evacuation Route). Template picker auto-fills category, type, priority, and default color
- **Operations** — Named groupings of annotations for distinct events/exercises. CRUD with archive support — archiving an operation expires all linked annotations. Schema v8 migration adds operations table. Operations remain a manual, soft-archive grouping and are independent of import sets.
- **Annotation ↔ mission bridge** — Bidirectional status sync between annotations and net control missions with loop guard to prevent infinite recursion. Promote annotations to missions, link missions to map annotations. Mission status changes auto-update linked annotation status and vice versa. Unlink API to detach
- **Multi-mission UX enhancements** — Auto-unassign operators when a mission is completed (skips released operators, reverts status to available if no remaining missions, logs timeline events per operator). Link existing annotations to missions during mission creation via toggleable chip picker. Mission cards display linked annotation chips with category icons and individual unlink buttons. Annotation panel shows individual mission chips (priority color dot + title) with per-mission unlink and "Add to mission" picker for linking to open/active missions. Replaces previous aggregate "N missions / Unlink all" display with granular per-mission controls
- **Mission creation location picker** — Redesigned mission creation form around a single location control: a combobox pre-populated with every net location (no typing required), searchable, with keyboard navigation (arrows/Home/End/Enter/Esc) and a screen-reader-announced live region. **Choose on map** drops a draggable draft pin — one click commits it (no confirm step), dragging re-emits the position, and the chip reads the nearest net location's name with a "near ·" qualifier when a point annotation is within 100m, or "Dropped pin" with raw coordinates otherwise. Selecting a net location auto-links its annotation to the mission and clearing the location un-links it. A typed name with no match becomes a coordinate-less location string via a `Use "…"` row; a **Coordinates** disclosure accepts manual lat/lon with range validation. Priority is now an always-visible 4-chip radiogroup; description and annotation-linking move behind a **Details & links** disclosure so the default form is four controls tall. Desktop map-pick dims the trigger to a pulsing "Picking on map… Esc to cancel" state; mobile collapses the bottom sheet to `peek` during picking and restores its prior level on commit or cancel. Toasts report link failures separately from a successful create (`Mission created — N annotation link(s) failed`) so a partial failure never looks like data loss
- **what3words mission location input** — The location combobox also accepts a what3words address heard over the radio (`///filled.count.soap` or bare `filled.count.soap`, any case) — the **online** geocode option, requiring a free API key. Typing one shows live autosuggest rows focused on the map center or the net's annotation centroid so corrections stay local; resolving (Enter, or picking a suggestion) sets a distinct `w3w` location source, drops a draggable draft pin, and flies the map there so the NCS can visually confirm before creating the mission — the chip shows a "Confirm on map" state until acknowledged. The words are never silently replaced by a nearby annotation's label (only appended as a "near ·" qualifier), since they're what gets read back on air. Any mission location with coordinates — regardless of how it was set — lazily reveals its own `///three.words` (client-cached, copy-to-clipboard) so the NCS can pass a pin to a field team, alongside the offline formats below; a mission created from a resolved address shows the 3wa on its card. Backend proxy (`internal/geocode/w3w`) wraps the public what3words v3 API with a 24h forward/reverse and 5min autosuggest in-memory cache — the API key never reaches the browser. Configured via `what3words.api_key` (or `NYMERIA_W3W_API_KEY` env override), `what3words.base_url` (defaults to the public API; overridable for testing/mocking), `what3words.results`, and cache TTLs in `nymeria.yaml`; live-editable in Settings → what3words (masked input, blank-preserves-existing-key like the session PIN, a `Remove key` button, env-managed keys shown read-only). Requires a free what3words API key from accounts.what3words.com — until one is configured, the entire feature is invisible except for a one-line hint pointing to Settings if a user types something that looks like a 3wa
- **Offline geocode mission location input (Plus Codes / MGRS)** — The same location combobox also resolves two coordinate formats entirely client-side, with no server call and no network dependency, so they keep working when what3words can't be reached: **Open Location Code / Plus Codes** (`8FVC9G8F+6X`, or a short code like `9G8F+6X` recovered against a reference point — map center, else the net's annotation centroid, else the operator's own live GPS fix — via the `open-location-code` npm package) and **MGRS/USNG** grid references (`16S EG 12345 67890` or `16SEG1234567890`, any precision from 1km down to 1m, tolerant of spacing and case, via the `mgrs` npm package). Detection is precedence-ordered (what3words → Plus Code → MGRS) and deliberately conservative — ordinary location names (`CP-1`, `Mile 22.5`, `18T Trailhead`) never misfire, since a false match would silently teleport the draft pin. A resolved code drops the same draggable draft pin and flies the map exactly like a what3words resolve, entering the same "Confirm on map" gate before it can be used, and is stored with a "near ·" qualifier the same way. A short Plus Code with no reference point available, or a code too coarse to place a usable pin, shows an inline error instead of silently resolving somewhere wrong. Any chosen mission location with coordinates — regardless of source — reveals all three formats in a compact reverse row (Plus Code shortened relative to the map view when possible with the full code on hover, MGRS at 10m precision, and the `///three.word` address when what3words is configured), each independently copyable, with whichever format matches the current selection suppressed so it isn't restated
- **Net-scoped annotations / location management** — Annotations extended with net association (`netId`), compact labels (`shortName`), and sort ordering (`sortOrder`). 6 new event-oriented categories: aid station, staging area, shelter, parking, start, finish — each with planned/active/closed lifecycle. Net-scoped annotations auto-transition to terminal status when their net closes. GPX/KML waypoint import creates net-scoped annotations from standard geo files. GPX `<trk>` and `<rte>` elements import as route line annotations, joining multiple track segments into a single line. Copy annotations between nets for recurring events. Event templates (Bike Event, Marathon, Field Day, etc.) bulk-create themed annotation sets. Location Manager tab in Net Control panel provides full CRUD, drag-to-reorder, place-on-map, and fly-to. Net location annotations render as labeled color-coded pins on the map with dashed route line connecting sorted waypoints. Schema v16 migration consolidated the former location preset system into annotations — single unified geographic markup system. GPX/KML imports, cross-net copies, and event templates stamp every created annotation with a shared import-set id and label, so a whole set is removable in one action (with a 60-second undo) instead of one item at a time. Imported sets render as collapsible groups in the annotation panel and as a highlight/remove strip in the Location Manager, leaving the net's location ordering freely editable. Mission-linked items are kept by default unless explicitly included; live APRS objects block removal until an Operator stops transmission. Schema v22 adds `batch_id`/`batch_label` to annotations.
- **Map-click reveals the annotation in its panel** — Clicking a marker (including one inside a collapsed imported set) now expands the containing group if needed, clears any active category/batch filter that would otherwise hide the row, scrolls it into view, and holds a visible highlight — instead of the previous brief flash that silently did nothing when the row wasn't rendered. A toast notes when a filter had to be cleared to show the annotation. Shared "reveal and hold" sequencer (`web/src/lib/annotationFocus.ts`) drives both the Annotation panel and the Location Manager identically: poll up to ~500ms for the row to render, scroll (respecting reduced-motion), focus it, re-settle once a mobile sheet animation finishes, then hold the highlight before fading it out.
- **APRS Object bridge** — Promote point annotations to RF-transmitted APRS objects. Category-to-symbol mapping (incident→emergency, resource→cross, checkpoint→digipeater, etc.). Object name truncated to 9 chars per APRS spec. Transmit/stop API with pulsing TX indicator in UI. Activity logging for transmit events. Annotation panel shows an **APRS** badge on point geometry and on categories that allow a point; line/area types are labeled **Local**. Route and boundary categories cannot be transmitted (line-only and area-only).
- **Check out and back in from the roster** — Each active card has a **Check out** button on its action bar (with an 8 s **Undo** in the toast). A checked-out card stays in the roster, dimmed, showing "Checked out 13:02" and a **Check back in** button. Checking back in makes a new check-in that keeps the station's tactical call, operator name and category (so a Tailgate match on the tactical call comes back by itself); the old check-in stays checked out for the net history and ICS-309. A station shows once in the roster however many times it checked out, and its old row disappears once it is back. REST: POST `/api/nets/{id}/checkin/{ciId}/recheckin` (Operator+; 201 new check-in, 409 still checked in or already back). The card's action bar now wraps instead of clipping, and its ⋯ menu opens above the card so it is never cut off.
- **Roster ages stay current** — "Last heard" ages on roster cards and pin chips, the **Stale** metric and filter, the urgency sort, the situation board's attention list and the agency dashboard's "no recent contact" counts now follow a shared 30-second clock instead of only updating when a check-in changes, so a quiet station's age brightens from grey to full-weight text at 10 min, turns amber (stale) at 20 min and red OVERDUE at 30 min on its own. The 10 / 20 / 30 min thresholds live in one place (`web/src/lib/staleness.ts`). The clock pauses while the tab is hidden and catches up the moment it is shown again; the dashboard's course rail uses the same clock so its ages and the resource stale counts agree. A station crossing 20 min moves up the roster on the next tick, except while keyboard focus is inside the roster: then the order is held (ages and counts still update) so the card being worked on never jumps away or loses focus, and the deferred moves happen as soon as focus leaves the roster. Checked-out cards drop their age.
- **One vocabulary and colour code for roster status and traffic** — Every status, traffic and staleness word, glyph and colour shown in Net Control comes from one module, `web/src/lib/rosterMeta.ts`, backed by `--status-*` / `--traffic-*` tokens in `app.css`; the roster cards, pin strip, metrics bar, command bar, command palette, operator picker, mission picker and annotation panel all read it. Status words: Available, Assigned, En route, On scene, **Standing by** (stored as `brb`; the command bar still accepts `brb`), Missing, Checked out — the command bar's mode badge, success toast ("K4FIX → Standing by") and callsign autocomplete use the same words. Colours carry one meaning each: **red** only for Missing, emergency traffic and overdue (30+ min); **amber** for Standing by, priority traffic and stale (20–30 min); **green** for Available only; **blue** for the three working states (told apart by the word); **muted grey** for checked out, routine / no traffic and neutral tags. The brand accent is no longer a data colour: the selected metric filter is a neutral raised chip with a light outline, and the command-bar mode badge is neutral. Words on a status or traffic fill are black (AA on every fill; white failed on most). A mission's priority uses the traffic colours everywhere, including the command palette's mission chips, and the palette's Status menu lists the six settable statuses — checking out stays its own action. The map keeps its own marker hues.
- **Pinned key stations** — Persistent chip strip above the roster for NCS quick-access to critical operators (medical lead, sweep, SAG coordinator). Each chip shows status color dot, callsign, tactical call, and last-heard age with staleness coloring. Click to scroll to operator card, drag to reorder. Pin/unpin via operator card overflow menu or command palette (P key shortcut). Maximum 8 pinned stations per net. Stale chips (>20min) get amber border, missing/emergency chips pulse red. Auto-unpin on checkout. Persisted per-net in SQLite (schema v17), synced via WebSocket. Mobile: horizontal scrollable chip strip. REST API: POST/DELETE `/api/nets/{id}/pin/{callsign}`, PUT `/api/nets/{id}/pins` for reorder
- **Situation board** — Consolidated attention view highlighting items needing NCS action: missing operators, stale check-ins (>20min), emergency/welfare traffic, active missions with assigned operators, missed roll calls. Surfaces actionable intelligence without requiring NCS to hunt through tabs. Auto-updates in real-time via WebSocket. Always visible as the first panel when a net is active
- **Agency summary dashboard** — Multi-net overview for served agencies showing aggregate statistics across all nets: total operators checked in, active missions, emergency/welfare traffic count, and per-net breakdowns. Designed for EOC/ICP displays where agency leadership needs operational awareness without drill-down detail. Public read-only endpoint (no auth required) for display screens
- **ICS-309 Communications Log** — Automatic ICS-309 form generation from APRS message traffic. Backend builds structured report from message engine data filtered by time range. Net session auto-populates header fields (incident name, operational period, NCS callsign). Full-page print-optimized layout via `@media print` CSS — users print to PDF with Ctrl+P. CSV export with ICS-309 metadata header block. Accessible from Net Control panel header (document icon button). Editable header fields (incident name, date range, operator name, station ID) with live table refresh. REST API: GET `/api/ics309` (JSON), GET `/api/ics309/export` (CSV download) with `netId`, `from`, `to`, `incidentName`, `operatorName`, `stationId` query parameters
- **Offline map tile caching** — File-based tile cache with Go proxy endpoint (`GET /tiles/{z}/{x}/{y}`). Map loads tiles through local server instead of directly from OSM. Cache miss → fetch from upstream, save to disk, return. Rate-limited to 2 req/sec for OSM tile usage policy compliance. Pre-cache UI in Transport panel: collapsible "Offline Tiles" section with cache stats (tile count, disk usage), zoom range selector (min/max), tile count estimator, and "Cache View" button with real-time WebSocket progress bar. Configurable via `tile_cache` YAML section (enabled by default, customizable data dir, tile URL, max zoom). Critical for field deployments with limited or no internet connectivity

#### Phase 5 — Advanced (In Progress)
- **Weather station dashboard** — Weather data parsed from APRS weather packets and displayed in station detail panel. Dedicated weather panel with historical charts (temperature, wind, pressure, humidity, rain). Weather map overlay showing current conditions at weather station locations with staleness color coding (fresh/amber/stale). Weather readings persisted in SQLite with configurable retention and purge. Metric/imperial units are set once at the top of Settings and govern distance, speed and temperature together
- **Telemetry display & graphing** — PARM/UNIT/EQNS/BITS metadata parsing from APRS telemetry definition packets. Telemetry data panel with multi-channel analog/digital charts. Equation coefficients applied for calibrated values. Telemetry readings persisted in SQLite with purge support
- **Moving object enhancements** — TrackPoint extended with speed/course per point (SQLite v18 schema). Direction arrows on moving station markers — small rotated SVG triangle indicating heading, visible when speed > 1 km/h. Track highlighting on hover (thicker, solid, brighter polyline) with persistent highlight for selected station. Dead reckoning projection cone for moving stations 1–15 minutes after last report — semi-transparent polygon widens from ±5° to ±30° uncertainty with linearly decaying opacity, updated every 30 seconds client-side. Station detail track tab shows speed and course per track point
- **Unified map-centric UI** — Single-page command-and-control interface with the map always visible. Desktop: floating toolbar + slide-in right panel (380px). Mobile: floating action buttons + draggable bottom sheet with peek/half/full snap points and velocity-based flick gestures
- **Checkpoint & event progress tracking** — For linear events (bike rides, parades, convoys), tracks where the front and back of the event are. Checkpoint annotations get sequence metadata, passage recording (label, direction, time), and progress computation. Route progress bar in the situation board shows checkpoint dots color-coded by status with tracked elements (lead, sweep, etc.) positioned along the route. Command palette supports `cpN label` syntax for rapid passage logging. LocationManager auto-assigns sequence numbers and provides inline checkpoint meta editing. Passages recorded as timeline events for full history. Real-time WebSocket updates for all checkpoint state changes
- **Direction finding overlay** — Parse and display DF reports (bearing + signal strength) from APRS packets. Visual bearing lines on map with signal quality indicators. Multiple DF reports triangulate to show probable transmitter location. Supports both Course/Speed/Bearing format and DF-specific packet types
- **Packet inspector** — Raw packet view and protocol inspector for debugging and learning. See decoded packet structure, hexdump of binary frames, parse tree for complex formats. Filter by packet type, callsign, or content. Export capability for offline analysis. Critical tool for troubleshooting APRS issues in the field
- **First-run setup wizard** — On initial launch with no config file, presents a guided setup flow: enter callsign, choose APRS-IS or RF mode, configure transport settings, test connection. Generates nymeria.yaml automatically. Reduces barrier to entry for new users from "read config docs" to "answer 3 questions"
- **APRS-IS filter builder** — Visual rule editor for constructing APRS-IS server-side filters. Point-and-click to add range circles, prefix filters, budlist, object filters, etc. Shows live preview of generated filter string. Validates before saving. Makes the complex APRS-IS filter syntax accessible to operators unfamiliar with the raw text format
- **Hot-reload config** — Config file changes detected and applied without service restart. Watches nymeria.yaml for modifications, validates changes, applies to running instance. Transport reconnections handled gracefully. Critical for field deployments where restarting would drop net state
- **Map overlay palette** — Toggle controls for map display options: station age filtering (show all / last hour / last 6h / last 24h), track display on/off, dead reckoning cone on/off, call-sign labels on/off, roster-only filtering, weather overlay on/off, net control overlays (operator halos, mission flags, assignment lines). Persistent per-user preference. Reduces visual clutter for focused operational views
- **Station categories & traffic controls** — Operators categorized by traffic priority (routine/priority/welfare/emergency) with color-coded badges and smart sorting in roster views. Compact card layout option for high-density displays. Quick-filter chips to show only specific traffic types. Surfaces high-priority traffic instantly during activations
- **Live GPS — host position source** — `internal/gps` package tracks the host machine's own position from gpsd (recommended on Linux/RPi), direct NMEA-0183 (serial or TCP), or ModemManager (GNSS inside an LTE modem, e.g. the Sierra EM7455 in a Panasonic CF-20 Toughbook — Linux only; see the [ModemManager GPS](ModemManager-GPS) wiki page), with automatic reconnect/backoff and no-fix/stale detection. Own-position marker on the map (pulsing dot + heading cone when moving, dimmed when stale, hidden entirely with no fix) with a follow toggle that pans the map to the live fix and auto-disengages on manual drag/zoom. Compact status pill shows fix quality (2D/3D), satellite count, HDOP/accuracy, and fix age. Beacons use the live fix (course/speed included) when fresher than the configured staleness window, falling back to the static station lat/lon otherwise — byte-identical beacon behavior when GPS is disabled. Finishes the previously dormant smart-beaconing feature: speed-based fast/slow beacon rate plus a turn-angle trigger, config-only for now (no Settings UI yet). REST `GET /api/gps`, WebSocket `own_position` frames, Settings → GPS section for source configuration (gpsd / NMEA / Modem)
- **Course distance along a route** — Answers the question a rider asks on course: how much further to the next rest stop. A chainage engine projects any point onto the imported route line, accumulates distance along it, and resolves which stop is *ahead* using travel bearing rather than proximity. Runs entirely in the browser against annotation geometry already loaded, so it needs no network. Verified against a real 3,801-point, 47-mile course: stop chainages 13.206 / 24.099 / 35.400 / 47.253 mi, matching an independent calculation to three decimals
- **GPX waypoint classification** — Route planners emit one waypoint per turn instruction, so a course file typically carries dozens of cues named "Left", "Right" and "Straight" among the handful of stops that matter — and an imported cue is worse than no data, because "next stop: Left, 0.3 mi" sounds like an answer. Import now reads the exporter's own `<type>` and `<cmt>` tags: rest stops become **Aid** annotations, the finish becomes **Finish**, and turn cues are dropped. Unrecognised vocabularies still import as general — a stop you can recategorise beats a stop that vanished. Applies to new imports; re-import an existing course to reclassify it
- **Windows desktop app (Wails v3 shell)** — Cross-compiled GUI executable (`Nymeria-desktop-windows-amd64.exe`) that runs the same embedded server and UI in a native WebView2 window with system tray support
- **NWS Alerts** (`internal/wxalert`) — Live NWS watches, warnings, advisories and statements scoped to the net's own footprint (route + roster/tracked positions + own GPS, with a configurable buffer). Polygon alerts draw on the map hatched/dashed by tier under the route and every marker; zone-only alerts (85% of the real feed) draw the cached NWS zone outline when available, or fall back to highlighting the affected route span and points with an explicit "NWS did not publish a polygon" note when it isn't. Notification tiers — full-screen INTERRUPT banner (NCS-editable event allowlist, seeded with Tornado Warning/Flash Flood Emergency/Severe Thunderstorm Warning/etc.), toast, rail/FAB badge, panel-only — with a hard floor that always surfaces an Extreme-severity, Immediate-urgency in-footprint alert as at least a toast, whatever the allowlist says. NCS **Ack for net** clears the interrupt banner for every operator at once (not per-station proof of receipt) so NCS can decide what to do with the information. NCS can relay an alert off the net to RF-only stations via a pinned Situation Board note, an APRS BLN0 bulletin, and/or per-roster messages — the UI is explicit everywhere that RF-only stations only receive alerts this way. Second tab (Stations | NWS Alerts) inside the existing Weather panel; the pre-existing per-station reading min/max highlighting is relabelled "Reading thresholds" so "alert" means exactly one thing in the app. Net Control gets a header chip for an active in-footprint warning, a Weather section on the Situation Board, a roster stripe/glyph for affected stations, a timeline filter, and a per-net watch-area editor (buffer, extra zones, interrupt allowlist). Agency dashboard shows a read-only banner for the same case. NWS API only for v1 — no APRS/WXSVR RF ingest
- **Bike ride mode** (`internal/netprofile`, `internal/ride`, `internal/course`) — A per-net profile for volunteer comms on charity bicycle events, not a separate build: a net carries `profile: bike-ride` and the UI, vocabulary and panels follow it, so one binary runs a SAR net and a ride net the same day. Nets default to `general` and behave exactly as before. **SAG dispatch** models a transport job rather than a task — a request holds one slot per rider, a leg is one vehicle dispatch, and a leg loads and delivers a *subset* of slots, so partial pickup (a van takes two of three riders) and a second pickup after a rest stop are ordinary paths through the model instead of special cases. Vehicles are roster check-ins categorised `sag`, with seat and bike-rack capacity tracked against their committed legs. Seats and racks deliberately differ: exceeding **seats** is refused outright, because a seatbelt count is a legal limit, while exceeding **racks** asks first, because a bike can ride in the bed of a truck — and the two refusals are worded and coloured differently so neither becomes a reflex click. Whether the bike travels is its own axis from what happens to the rider (`with_rider` / `none` / `left_behind` / `other_vehicle`), set by the driver **at load time**, which is when that is actually known; only `with_rider` consumes a rack, and a bike left behind is logged as the property question it is. The board leads with what is blocked on the operator — how many riders are waiting with no vehicle coming — rather than a flat list sorted by time. **Course closure** is staffed shutoff points with a wall-clock time and a reroute destination: firing one moves the riders behind it to *unsupported*, which is what lets end-of-day reconciliation terminate rather than waiting forever on people who drove home. A rest stop **cannot close until sweep has passed it** — enforced server-side, with an NCS override that requires a written reason — because the course collapses from the back forward, one station at a time, not all at once. **Rider accounting is edge-based**: stations report a lead and a trailing rider, and individuals enter the record only as exceptions (SAG'd, injured, DNF). There is no rider roster and no bib-keyed table; a bib is a nullable label on an exception, matching how 3,000-rider events are actually run. Also: supply requests with the batching prompt and elapsed-time tracking, medical notifications in the scripted radio field order with ambulance on-scene and departure logged separately, shift handoff with pending-reply carry-over, and ICS 211 / 214-RS / 214-SAG exports. The five-tier priority ladder, shutoff times, route distances and rest stop names are per-net data, since they differ between the agencies we run comms for. A persistent **ride status strip** sits below the map — a course rail carrying lead, sweep, stops and armed shutoffs, above eight tiles whose set changes by ride phase and viewport width. Positions are route-relative ("mi 31.4 · 31 to go"), because that is the number that goes out over the radio. **SAG runs on the map too**: pickups, dropoffs and support vehicles draw as three distinct silhouettes, and clicking a pickup enters *dispatch focus* — everything else dims and candidate vehicles rank by **route** distance rather than crow-flies, since a van two miles away across a ridge is not two minutes away. Every distance carries its direction ("4.2 mi ahead" / "1.8 mi back"), because a bare number that silently means *backwards up a course full of oncoming riders* is the mistake the feature exists to prevent. Each vehicle carries its load at rest — seats and racks as separate bars — so "can it take them" is answered without a click. Most pickups arrive as "mile 34" with no coordinate, so the pin is derived by projecting the mileage onto the imported course; notably that direction is exact, while the reverse is not, so a mileage pin is more trustworthy than a GPS one on an out-and-back. A vehicle whose position could be two places on the course shows **no** distance at all rather than guessing, a stale fix is drawn inside a drift halo sized by how long it has been quiet, and anything that cannot be placed is listed above everything else in the dock instead of quietly vanishing — with a *Place on map* action that repairs the missing coordinate by clicking the map. The ride panels share one typographic scale — a single label size, one tracking value, one 44px header band — so a title does not shift when the dock and the candidate panel swap into the same slot, and every board row is the same height whichever sub-tab is showing. The SAG, supply and medical composers open as native modal `<dialog>`s in the top layer, which is what keeps a dialog's title and its commit buttons on screen inside a transformed side panel or bottom sheet. The strip's **course rail** is laid out as four lanes — lead, course, sweep, and a readout you can read on the air ("▾ LEAD mi 35.4 · 6m ▴ SWEEP mi 13.2 · 22m spread 22.2 mi") — on one axis that spans the whole course line, and the line itself shows what is swept, where riders are, and what is not yet reached. **Roster members near the course are drawn on it** as a mile, in their category colour, with age shown by shape; anyone within 150 m of a numbered stop is counted on that stop instead, close members merge into a count badge that lists them, and anyone more than 400 m from the line is counted rather than silently hidden. On a road the course uses twice, a member is shown at both possible miles until a moving heading or their last position tells them apart — never at one confident wrong mile. Lead and sweep come only from what was reported (passages, sweep reports, and stops marked sweep-passed), newest first; a sweep van's GPS never moves the sweep marker. Rest stops are placed on the leg their sequence number implies, from their live annotation, so a moved or re-statused stop updates at once. The same rail — same scale, same roster, same reported lead and sweep — appears in the SituationBoard (the phone's only rail) and on the agency dashboard, with stop names and weather brackets at panel size

#### Tailgate Integration (In Progress — epic #122)
Nymeria is becoming a client of a Tailgate field PBX: it pairs with one Tailgate node, mirrors its live state (roles, phone presence, calls) and asks it to place calls. Wire contract: `tailgate-app-v1` (Tailgate commit ca66b76, which supersedes bebb90f and 843e779; every change since bebb90f is additive). Storage, the state mirror, the pairing, signing and pinned-TLS protocol core, and the signed client with its live stream are in; a stored link starts streaming when Nymeria boots. The admin settings API (pair, unlink, transport switch, Check now), the admin Settings section, the map's link pill, linking a net to the Tailgate event on air, matching Tailgate roles to net stations, phone status chips, click-to-call, degraded mode (one line above lists when Tailgate can't be trusted) the APRS message fallback when a station's phone is down, and net-log entries for Tailgate calls and role hand-offs are in.

- **Schema v31/v32 — Tailgate link storage** (#126, partial) — Nymeria's app identity (Ed25519 seed), the single link row (peer key, pinned TLS certificate, link key, scopes, plain-transport switches, outbound seq and stop reason), net ↔ Tailgate event links (many nets may link to one event), role ↔ station associations (unique per net and role), remembered phones keyed by callsign, and a call-log claim table. v32 adds where Tailgate's own web UI is (discovery's `web_port` and `web_path`, both empty for a link paired with an older Tailgate). Outbound seq is incremented atomically and can be raised for the signed 409 "stale seq" resync.
- **Live state mirror** (`internal/tailgate`) — Applies Tailgate's `hello` (full snapshot) and every stream topic: `node`, `event`, full `roles`/`calls`/`phones`, `presence` upserts, `link` (scope and plain-switch changes are persisted) and `callfrom`. A scope word Nymeria doesn't know (`[a-z][a-z_]{0,31}`), in the snapshot's `link.scopes` or a `link` frame, is ignored rather than refused, so a newer Tailgate's scopes never drop the stream; only the scopes Nymeria knows are shown and stored. `link` is always in the snapshot and `hello` at ca66b76, but its absence is still tolerated. After a restart the mirror stays empty until the first `hello`, so stale chips are never shown. Malformed frames are rejected and the stream reconnects.
- **Link liveness** — On Tailgate's ping interval: no frame for 3 × ping → *reconnecting*; for 10 × ping (at least 10 s) → *down*. Any in-sequence frame returns the link to *ok*, including a stream that stalls and then resumes on the same connection. *Revoked* (unsigned 410) and *stopped* (certificate pin mismatch) are sticky; a *signed* 410 unlinks (below); a pin mismatch never falls back to another transport.
- **Browser sync** — `GET /api/tailgate/state` (Observer+) returns the whole mirror; `tailgate_*` WebSocket messages (`link`, `snapshot`, `roles`, `presence`, `calls`, `phones`, `net_link`, `associations`) keep every browser current. Call progress (`tailgate_callfrom`) goes only to the user who dialled. The event bridge is bounded and non-blocking: a slow consumer gets a full resync snapshot (also flushed on a quiet link) and APRS processing never waits on Tailgate. The browser refetches the mirror on every WebSocket reconnect and replays any deltas that arrive while the fetch is in flight.
- **Protocol vectors** — Tailgate's pairing, signing and role-status vectors are vendored in `internal/tailgate/testdata/` (from Tailgate ca66b76: real response bodies ending in a newline, the snapshot's `link`, a 426 that uses up its seq and answers its own plain-port request, a 426 body naming both plain switches, and a role-status case for an unknown node start time) and tested against. The same `role_status_cases.json` is vendored for the browser's status tests.
- **Net cleanup and link updates** — Deleting a net also removes its Tailgate event link and role matches. A change to the stored link that keeps the same peer (name, scopes, plain switches, stop reason) is pushed to browsers as `tailgate_link` without emptying the mirror.
- **Pairing client** (#123, partial) — Client side of `tailgate-app-v1` pairing: discovery (`/.well-known/tailgate`, refusing a node without app links as an old Tailgate), the hello round (Argon2id code key, X25519 ephemeral exchange, committed facts, Tailgate's signature checked) and the confirm round (both MACs and signatures, final facts must keep the same key and TLS pin), then the link key and the 6-digit check number via HKDF. The confirm body is built once, so a retry after a dropped connection, a 429 (after `Retry-After`) or a 5xx is byte-identical and keeps the same check number; any answer Tailgate acted on (wrong code, code closed, apps full, bad facts) ends the pairing. Pairing never follows redirects and never sends cookies or signed headers. Tailgate's two successful pairing answers are the bare JSON with no trailing newline (error answers end in one); Nymeria hashes exactly the bytes it received, so it pairs either way. A wrong code's `tries_left` (0 = used up) drives the "Wrong code (2 tries left)" copy; the sentence is read only for an older Tailgate without it. Unknown but well-formed scope words in Tailgate's facts are ignored; a malformed scope string still fails the pairing. Nymeria's own name in its facts is printable ASCII (it falls back to `NYMERIA` otherwise). The confirm round sends Nymeria's facts as the exact bytes committed in hello, so install names containing `&`, `<` or `>` pair correctly, and the plain-transport choice stored with the link is the one committed in hello. The Tailgate address an admin types (host, host:port, IPv4/IPv6, or a pasted `http://` URL) is validated without ever panicking on unusual input. Secrets (K, shared secret, PRK and the code's byte copy) are zeroed when a pairing ends; Go strings holding the normalised code cannot be zeroed, which is acceptable because the code is single-use. The admin endpoints below drive it, and the Settings section below is its UI.
- **Signing** — Request MACs over the canonical method/target/seq/body form, signed-response verification, stream frame MACs, and the seq rules (requests strictly increasing; stream frames exactly last + 1, otherwise reconnect). Verified against Tailgate's `sign_vectors.json`.
- **Signed client and live stream** (#126) — Every request after pairing is signed with the link key and a persisted, strictly increasing seq (reserved before sending, so it is never reused even if Nymeria dies mid-request); every answer's MAC is verified and an unverifiable answer is never acted on or shown. Each request reads its base URL and plain/TLS choice together, so a transport change mid-request can't split them. The client handles the contract's automatic retries: a signed 409 "stale seq" raises the seq and retries once; a signed 426 on the plain port moves the link to TLS (storing both plain switches exactly as the 426's `host_allows_plain` and `app_allows_plain` report them; an older Tailgate's 426 without them means Tailgate's switch is off) and retries once with a fresh seq, since the 426 used up the old one. A **signed** 410 that verifies is authentic (Tailgate removed the link while checking that request): Nymeria forgets its side as an unlink does (identity, net links and matches are kept), stops asking, logs it, and Settings says "Tailgate removed this link, so Nymeria forgot it. Pair again to use Tailgate." A signed 410 that doesn't verify is dropped like any bad answer. Unsigned answers are limited to warnings: 401 (client fault), 410 (*revoked*, nothing deleted, slow 30 s retry) and 429 (wait `Retry-After`, capped at 2 minutes because it may be forged). The SSE stream (`/api/v1/app/stream`, ping 1 s on TLS, 5 s on plain) verifies every frame's MAC and seq; a bad frame, a gap or 3 × ping of silence closes it, and the service reconnects with backoff (1, 2, 5, 10 s) for a fresh `hello`. Stream, ticker and requests run in their own goroutines with timeouts, so APRS processing never waits on Tailgate. The service also has dial (role numbers only, a fresh `ref` per call), unlink (best-effort signed `/app/unlink`, then the local link row is deleted; identity, net links and matches are kept) and the plain-transport switch, ready for the admin and call endpoints to wire.
- **Call progress routing** — Progress for a call Nymeria placed (`ringing_caller`, `caller_answered`, `bridged`, `no_answer`, `failed`) goes only to the user who clicked Call. Tailgate doesn't replay progress on a new stream, so a call placed on a stream that then dropped is reported as *lost track of* ("Lost track of the call to SAG 2 (Tailgate reconnected)"). That is only about the progress display: Tailgate keeps the dial going without the stream, so the tray never says the call failed, offers no retry that would ring a second call, and picks the call up again if a later progress frame for it arrives; a call placed while the stream was reconnecting belongs to the next stream and keeps its progress. A call reported as lost stays tracked for a few minutes, so if it really went out on the new stream (Tailgate had already closed the old one) its ringing and bridged progress still reaches the dialler. A failed call's reason is one of `busy`, `unreachable`, `pbx_down` or `internal`; any reason a newer Tailgate sends that Nymeria doesn't know is shown as `internal`. If a dial's answer is lost (timeout, unreachable) the call may still have been placed, so its progress is still routed; only a verified error answer means nothing was dialled.
- **Contract error handling (bebb90f, ca66b76)** (#126, partial) — A 409 is treated as a stale seq (resync and retry once) only when it names no field, so a dial's busy 409 (`field: "from"`) is shown as Tailgate's sentence and never retried. A 413, signed or unsigned, is reported as "request too large" rather than a bad signature; during pairing a 400 on `facts` ends the pairing with Tailgate's sentence. Dial errors keep Tailgate's status, field and sentence for the UI. A refused dial `ref` may be sent again and is dialled for real. Retrying a dial with the same `ref` after a lost answer is safe: if Tailgate answers the retry 429 because the first request is still being answered (`field: "ref"`), the first dial stays tracked and its progress still reaches the dialler. Since ca66b76 the dial's three 429s are told apart by `field`: `ref` (that request is still being answered), `from` (a dial from that phone, by any app, is still in progress until its final progress frame) and none (6 dials a minute per link).
- **Encrypted transport** (#124, partial) — New links are pinned TLS by default: the certificate is accepted only if its SPKI SHA-256 matches the pin from pairing, and a mismatch stops the link instead of falling back. Plain HTTP is used only when both Nymeria's and Tailgate's switches allow it. Nymeria's switch is `PUT /api/settings/tailgate/transport` (below); Settings shows it as the lock line ("🔒 Encrypted · certificate 7C2E-91AB" or "🔓 Plain HTTP").
- **Admin settings API** (#123, #124, backend) — Admin-only endpoints under `/api/settings/tailgate`; every answer is camelCase JSON and none carries the link key, identity seed, K or the code (tests walk every response, WebSocket message and log line of the flow to prove it).
  - `GET /api/settings/tailgate` — the stored link merged with the live link state: name, address, base URL, node key fingerprint, scopes, check number, who paired it and when, transport (encrypted, certificate pin, Nymeria's and Tailgate's plain switches, and the "Tailgate keeps this link encrypted…" notice when only Nymeria allows plain), the linked event, and a warning when the link is revoked or stopped for a changed certificate, or (while not linked) when Tailgate removed the link.
  - `POST /api/settings/tailgate/preview` `{address, code, usePlain}` — discovery plus pairing round 1. Returns a `previewId`, the 6-digit check number (`"849 423"`) to compare with Tailgate's screen, the peer (name, prefix, version, fingerprint, certificate pin), scopes and how the link would run. When the looked-up node has the stored link's name or address but a different key, `keyChanged` warns "TG-RIDE has a new key (was 1FAE-2AD7). Pair again only if you expected that."; when it is a different Tailgate, `replaces` names the Tailgate whose link will be replaced. Nothing is stored. Previews live in memory for 110 s, at most 4 (the oldest is dropped), and their secrets are wiped on expiry, eviction, use and shutdown.
  - `POST /api/settings/tailgate/preview/{id}/confirm` — pairing round 2: stores the link (replacing any earlier one), records who paired it and starts streaming. A preview is single-use; after a failure Tailgate didn't act on (unreachable, rate limited, or a Tailgate 5xx, reported as `tailgate_error` "Tailgate had a problem: … Try again.") it can be confirmed again while it lasts. Pairing a different Tailgate tells the old one (best-effort signed unlink in the background) so it doesn't keep a dead app link in one of its 4 slots. Net links and role matches from the old Tailgate are kept.
  - `DELETE /api/settings/tailgate` — best-effort signed unlink within 3 s, then always forgets the link locally; `tailgateTold` says whether Tailgate confirmed. Not being linked is not an error.
  - `POST /api/settings/tailgate/check` — "Check now": one timed signed snapshot request (`rttMs`). The round trip is also measured each time the live stream opens, so a linked view shows one without Check now; it is cleared when the link is reset, removed or replaced, so a new link never shows the old link's round trip. A link stopped for a changed certificate starts again once the pin matches; a link that isn't streaming reconnects at once.
  - `PUT /api/settings/tailgate/transport` `{usePlain}` — Nymeria's plain-HTTP switch, sent to Tailgate as the signed `/api/v1/app/transport`. If Tailgate keeps the link encrypted the answer carries that notice; it is not an error.
  - Failures use the exact 02-ui.md copy with a stable `code` (and `field` where it applies): wrong code with tries left, code expired or used, can't reach the address, old Tailgate without app links, bad address, certificate changed, encrypted only, revoked, removed (a signed 410), rate limited, request too large, answer didn't check out.
- **Settings section and link pill** (#125, #124) — Settings has an admin-only, collapsible **Tailgate** section after Server (badge *Live* while linked).
  - *Not linked:* after Tailgate removed the link (a signed 410), a warning line says so above the form. Tailgate's address, the pairing code as three four-digit boxes (typing advances, Backspace goes back, pasting all 12 digits fills the three boxes), Nymeria's plain-HTTP switch with its ⓘ note, then **Look up**.
  - *Preview:* the node's name and key fingerprint, the 6-digit check number shown large and read out digit by digit for screen readers, what the link may do, the lock line and a countdown. **Pair** or **Cancel**; Escape cancels from anywhere while the preview is open. Errors appear under the field they belong to (address or code) or at the top of the form, with `role="alert"`. A failure Tailgate didn't act on keeps the preview so Pair can be pressed again.
  - *Linked:* the state, the Tailgate's name, the round trip (shown only while the link is healthy) and "as of" time, then the event on air and the lock line. **Change…** opens the plain-HTTP switch with Tailgate's notice. Below that: what the link is allowed to do, **Check now**, and **Unlink…** with an inline confirm. Success lines ("Linked to TG-RIDE.", "Tailgate answered in 12 ms.") disappear once the link starts reconnecting, goes down, is revoked or is stopped, so they never contradict the headline. "Unlinked here, Tailgate couldn't be told" is shown as a warning.
  - *Revoked or stopped:* if Tailgate no longer knows the link, the contract's warning is shown with **Remove** and **Pair again**. If Tailgate's certificate changed, its copy is shown with **Check now** and **Pair again**.
  - *Link pill:* a pill on the map HUD next to the NWS pill. It shows only when the link is in trouble: amber `☎ TAILGATE 8s` while reconnecting, a red outline `☎ TAILGATE DOWN 4m` when down, and `☎ TAILGATE STOPPED` when revoked or stopped. It never shows on a healthy link or when Nymeria isn't linked. There are no toasts. Its accessible name is a full sentence ("Tailgate link down: last heard 4 minutes ago."). Admins can click it to open Settings at the Tailgate section.
- **Checked against a real Tailgate** (#123, #124, #126, backend) — Pairing, the check number, pinned TLS, the `hello` snapshot, plain/TLS switches from both sides, the 426 move to TLS, dial answers (503 "The phone system is offline: use the radio net.", 400 on `from`, 403), Check now, signed unlink and a Tailgate-side delete all behave per the contract against a live Tailgate (apps-link bebb90f). Ringing, call progress and real presence changes still need a Tailgate with a running PBX. When Tailgate forgets the link (unsigned 410) the server log says so once, with the retry interval; the slow retries stay quiet, and when Tailgate knows the link again the next `hello` logs "tailgate: link answered again". A developer-only live test (`NYMERIA_TAILGATE_LIVE_DB=<path to nymeria.db> go test ./internal/tailgate -run Live`) works on a copy of that database (the real one's seq is untouched) and is skipped when Tailgate's PBX is up, so it never places a real call.
- **Link a net to the Tailgate event** (#127) — A net is linked to the event Tailgate has on air; many nets may link to one event. Phone status and calls only apply to a net linked to the event that is on air.
  - `GET /api/nets/{id}/tailgate` (Observer+) — the net's event link, the event on air, the link state, the Tailgate board URL (`http://<host>:<web_port><web_path>` from Tailgate's discovery, kept with the link at pairing; the API port and `/` for an older Tailgate or a value Nymeria can't use), and (only for a net linked to the on-air event) its role matches and the on-air roles not yet matched.
  - `PUT /api/nets/{id}/tailgate` `{eventId}` (Operator+) — links the net to the event on air; a different or off-air event is refused (409 `not_on_air`, or `unlinked` when Nymeria isn't paired). `DELETE` unlinks the net and keeps its matches for re-linking. Both broadcast `tailgate_net_link` to every browser.
  - *Banner* above the net's tabs, so it reads above the roster on every tab: "☎ Tailgate is on air with SPRING RIDE (day 1 of 2)." with **Link this net** / **Not now**; "☎ SPRING RIDE isn't on air in Tailgate. Phone status and calls are off." with **Unlink this net**; and "☎ Tailgate is now on air with FALL RIDE, not SPRING RIDE." with **Link to FALL RIDE** / **Keep SPRING RIDE**. Not now and Keep are remembered per net, in this browser, for that on-air event and only while the net's link is unchanged, so a new event (or a new link) brings the banner back. The sentence is one polite status region that is re-announced only when its meaning changes. Observers and Plotters see the sentence without the buttons.
  - *Header chip* for a net linked to the on-air event: `☎ SPRING RIDE · 11/13 matched ▾`. It never squeezes the net name: when the header is too narrow it moves to its own line under the name. It is a menu button (arrow keys, Home/End, Enter or Space, Escape returns to the chip) with **Open Tailgate board** and **Unlink this net** (Operator+, with a confirm dialog). With no action to offer (an Observer and no board URL) it is a plain status chip instead of an empty menu. When an action removes the control that had focus, focus moves to the banner's next action or the net header, never to the page body.
  - The chip's menu also has **Match stations…** (below), and linking a net shows "Net linked to SPRING RIDE. 3 suggested matches: review them." with a **Review** action that opens the match sheet.
  - **New suggested matches stand out.** When a station checks in (or a Tailgate role changes hands) and Nymeria can suggest a new match, the event chip gets a blue ring, an "N new" badge and one short pulse (none under reduced motion), its menu shows "Match stations… N new", and screen readers hear it once. Nothing is matched automatically; the badge clears once the match sheet has listed those suggestions (remembered per net in the browser). Kind-only hints never raise the badge.
- **Match Tailgate roles to net stations** (#128) — Each Tailgate role of the on-air event can be matched to one station of a linked net, so its phone status and Call button can appear beside that station.
  - *What a match points at:* the seat, not the person. A check-in with a tactical call is matched by that call, normalised (`Sag-2`, `SAG2` and `SAG 2` are the same; a parenthesised note is dropped), so a check-out and a new check-in under the same tactical call keep the match. A checkpoint or aid stop can be a target too, and may take several roles. A check-in with no tactical call can only be matched by its id; that match is flagged "ends at check-out". One role goes to at most one target, and a check-in or tactical seat takes at most one role. The database enforces this inside the save, so two operators confirming at once can't both match one seat. Outside-line roles (a county dispatch number) are phone lines, so they are never offered for matching and don't count in the chip's "N/M matched".
  - *Suggestions, never automatic:* from strongest to weakest, the role holder's callsign is the base call of exactly one check-in (SSIDs and tracked stations count; club trackers that share a base call are skipped), the role name equals a tactical call, a rest-stop number equals a checkpoint's sequence or label, or the role's kind fits exactly one check-in's category ("kind only", shown with ⚠ and left unticked). Nothing is matched until an operator confirms.
  - `GET /api/nets/{id}/tailgate/suggestions` and `PUT /api/nets/{id}/tailgate/associations` `{add, remove}` (Operator+; Observers and Plotters get 403). Role number and name come from Nymeria's mirror, never the browser. A PUT is all or nothing; removes run first, so a role can be re-targeted in one call. Conflicts answer 409 `role_matched` ("SAG 2 is already matched in this net.") or `target_matched` ("W4ABC-9 is already matched to SAG 2."); an outside line answers 422 `not_matchable`. Adds need the net linked to the on-air event; removes always work. An add with `undo: true` restores a match that was just unlinked even if its seat is vacant now. Every change broadcasts `tailgate_associations`.
  - *Match sheet:* a dialog (a bottom sheet on a phone) with four sections. **Suggested**: checkboxes, Enter confirms, and the footer's **Confirm N** button stays in reach while the list scrolls. **Matched**: each row has **Unlink**, which shows "Unlinked LEAD from KN4AAA." with **Undo** inside the sheet for 10 s, and focus moves to Undo. If the sheet is closed before then, the rest of the 10 s moves to a toast. A role that has gone from the Tailgate event is struck through, with **Remove**. **Not matched in Tailgate**: a combobox per role with type-ahead over tactical calls, checkpoints and check-ins (arrow keys, Enter picks, Escape closes the list first, then the sheet). A pick saves at once, and focus moves to the next role's picker. **Not matched in this net**: the stations no role points at, for information. Results are announced in a polite live region inside the sheet. While Tailgate isn't heard or the event is off air, the sheet is read-only and existing matches stay listed.
- **Phone status chips** (#129) — A matched station shows its Tailgate role's phone status beside it. The status is Tailgate's own (a faithful port of its role-status rules, tested against every vendored `role_status_cases.json` fixture), so Nymeria and the Tailgate board always say the same word.
  - *The chip:* glyph + word + colour, never colour alone. **DOWN 4m** is a red *outline* with ☎✕ (never filled red: in ride mode a filled red is one tier); **Not up 6m** is ☎! on amber; **Needs someone** (a vacant role) is amber text and outline; **On call**, **Ringing** and **Outside** are plain text with a solid or dashed frame; **Ready** is green ☎✓. **Unknown**, **Not heard**, **No phone** and **Off** are muted italic and never look like Ready. Every pair passes WCAG AA on the surface colour (tested from `app.css`). Each chip's accessible name is a full sentence ("Tailgate phone for SAG 2, 1012: Ready, as of 13:05") and chips never announce changes.
  - *Where it shows:* the net roster (with a separate "Phone: Rosa Diaz (KF4XYZ)" line when Tailgate's holder differs from the check-in; the Nymeria tactical alias is untouched), the station detail row, map tooltips, the course stop rows and rail (accessible names and the members popover), SAG dock vehicles, the agency summary line ("Phones: 9 ready · 1 on call · 1 DOWN") and command palette results. A check-in that holds several roles shows the most severe one, so a DOWN is never hidden behind a Ready.
  - *Map badges:* problem-only discs (DOWN, Not up, On call) at a station marker's corner or a voice check-in's pin, from zoom 12 and up, behind the **Phone problems (Tailgate)** layer toggle. They are decorative (`aria-hidden`, never clickable); the same fact is in the roster and station detail. Stations drawn as a SAG chit get no badge. The map only rebuilds markers and halos when a tooltip's phone text actually changes, not on every Tailgate frame.
  - *When chips show:* only while Nymeria is linked and has heard Tailgate, and the net is linked to the event on air. An unlinked net, an off-air event, a revoked or stopped link or an unmatched station shows no chip at all (not "Unknown"). While the link is down, or Tailgate's phone system is offline, chips stay in place as muted **☎ ?** with the reason in their accessible name ("Tailgate not heard since 13:05"); there are no toasts.
  - Course stop rows show roles matched to the checkpoint itself; a role matched to a check-in standing at the stop shows on that check-in.
- **Click-to-call** (#130) — An Operator or Admin can ask Tailgate to ring their own phone and then connect it to a matched station's Tailgate role. Only role numbers are dialled. Observers and Plotters see the chips but no Call button (the endpoint answers 403).
  - `POST /api/nets/{id}/tailgate/call` `{associationId, myPhone}` (Operator+) — role number and name come from Nymeria's mirror, never the browser. Checks run before anything is sent: the net must be linked to the event on air (409 `not_on_air`), the match must still exist (404 `not_found`), the role must still be in the event (409 `role_gone`) and `myPhone` must be an enabled Tailgate phone (400 `bad_from`). Each click gets a fresh `ref`, so a refused call is never reused. The answer is 202 `{ref, ringTimeout}`. Tailgate's refusals use the 02-ui.md copy with a stable `code`: `busy` (409), `unreachable_phone` (422), `scope` (403), `rate_limited` (429 with no `field`, with the wait), `from_in_flight` (429 `field: "from"`: "A call from your phone 2101 is still in progress: try again when it ends."), `ref_pending` (429 `field: "ref"`: "Tailgate is still answering this call request: wait a moment before trying again."), `pbx_down` (503), `dial_failed` (502) and `link_down`, `revoked` (unsigned 410), `cert_changed`, `unlinked` (including a signed 410: "Tailgate removed this link. Ask an admin to pair again."). The caller's name goes to Tailgate as `by.name` under the ca66b76 rule (1–64 printable Unicode characters, so "José Núñez" is kept): controls, zero-width characters and invalid UTF-8 are dropped and any whitespace, NBSP included, becomes one ASCII space between words. A dial that gets no answer within 10 s answers 504 `dial_unknown` ("Tailgate didn't answer in time. If your phone rings, pick up; otherwise use the radio.") with the `ref`: the call may still go through, and its progress still reaches the dialler. A timeout while still connecting sent nothing, so it answers 503 `link_down` instead.
  - `GET|PUT /api/users/me/phone` `{extension}` (Operator+) — "my phone", remembered per operator call sign (the session's call sign, or a login name that is a call sign; the SSID is dropped). `""` forgets it. A session without a call sign can't remember a phone (422 `no_callsign`, "Sign in with your callsign to remember a phone.").
  - *Call buttons:* **☎ Call** beside the phone chip in the net roster's action bar, the station detail and course stop rows, a **☎ Call SAG 2** item in the SAG dock's ⋯ menu, and **D Call** in the command palette. When Tailgate can't take calls (link down, no dial permission, phone system offline) the button stays in place, disabled, with the reason in its name and tooltip. Any Call is inert for 1.5 s after a click, whichever control asked, so a double click never opens the confirm twice.
  - *Confirm:* nothing rings until the operator confirms. A popover by the button on desktop, a bottom sheet on a phone. It names who will be rung ("SAG 2 · 1012 · Rosa Diaz", with "rings its backup …" when the role is DOWN or vacant) and the operator's phone. A remembered phone that can ring shows as one line ("You 2101 · Change"); otherwise **Which phone are you at?** lists Tailgate's phones with the best guesses first, and **Remember this phone** is on by default. **Ring my phone** stays disabled until the remembered phone has loaded. If a call is already being tracked, it asks to end tracking first (that never hangs up a call). Escape or Cancel closes it and focus returns to the button.
  - *Call tray:* one strip, bottom-left over the map, for one call at a time: "Asking Tailgate to ring your phone 2101…", "Ringing your phone 2101… pick up the handset" with the ring countdown, "Connecting you to SAG 2 · 1012…", "Ringing SAG 2 · 1012…", "On call with SAG 2 · 1012 (Rosa Diaz)" with the call timer, then "Call ended · 2:10", which fades after 5 s. Failures say what to do (**Try again** or **Change phone** where it helps). Screen readers hear each state change once from a polite live region; timers are never announced. A call is followed whichever order Tailgate sends its call list and progress in; a call that is bridged but never appears in Tailgate's call list stops being tracked after 15 s, so the tray can't stay "Ringing…" forever. It is not a toast: a call outlives one.
  - *My Tailgate phone:* the user menu has **My Tailgate phone: 2101** (keyboard and mouse) to set or forget it.
  - *Checked against:* the fake Tailgate in Go tests (dial, every refusal, progress only to the dialler) and the live Tailgate's 503 `pbx_down`. Ringing and connecting still need a Tailgate with a running PBX.
- **Degraded mode** (#131) — When Tailgate can't be trusted for phone status, Nymeria says so once instead of showing stale chips. There are no toasts.
  - *The line:* one muted line above the net roster, the course stop list and the SAG dock (first in the dock body): "Phone status unknown: Tailgate not heard since 13:02" (link down), "Phone status unknown: connecting to Tailgate…" (after a restart), "Phone status unknown: Tailgate is back, catching up…" (the link is live again but no fresh snapshot has arrived) and "Tailgate's phone system is offline: use the radio net". *Reconnecting* is not degraded (chips keep their last state with their as-of); unlinked, revoked and stopped remove chips and Call altogether. Only the first line on screen is a polite live region, and it is re-announced only when its meaning changes.
  - *Chips and Call:* while degraded, every phone chip collapses to a muted **☎ ?** (rows keep their layout) with the reason in its accessible name, including when the phone system is offline. Call stays in place, disabled, with the reason ("Tailgate unreachable: use the radio") as its name and tooltip; palette **D** stays dimmed with `aria-disabled`. While catching up, calls still work.
  - *Coming back:* after the link goes down, roles, presence or a link that says ok again don't restore chips. A `hello` snapshot, or the server's mirror fetched over REST while the link is live, does. A live link without a `hello` triggers that fetch, and if it fails the next live frame tries again.
  - *APRS never waits:* tests boot Nymeria against a Tailgate that hangs at boot, one that hangs mid-stream, and one whose stream stays open but goes silent (ok → reconnecting → down). In each, APRS ingest, the roster and messaging answer in under a second and shutdown takes under 3 s. A dial to a hung Tailgate ends within the request timeout while the rest of the server keeps answering.
- **APRS message fallback** (#134) — When a matched station's phone chip says **DOWN** (including *Number off*) or **No phone**, the radio side is one click away. The Call button stays (Tailgate rings the role's backup).
  - *Where:* the call confirm (popover or bottom sheet) offers **Send APRS message to W4ABC-9**, and the net roster's action bar shows **✉ W4ABC-9** next to Call, with the target call visible at every width (no tooltip needed on touch screens) and the full sentence as its accessible name.
  - *Who gets it:* the check-in's first tracked station, else the check-in's own call sign. It opens that conversation pre-addressed with the compose box focused. If the conversation is closed before the compose box appears, the focus request is dropped, so a later visit to that station never steals the keyboard.
  - *When it doesn't show:* for Observers and Plotters (they get no Call either), for checkpoint matches and vacant seats (no station to message), and while chips are degraded (**☎ ?**: link or phone system down), because the phone's real state isn't known then; the degraded line already says to use the radio net. Station detail and course stop rows reach it through the call confirm.
- **Net log and ICS-309** (#133) — Calls placed through Tailgate and Tailgate role hand-offs are written to the net log. The lines carry role names and numbers and people's names only: no phone extension, bib number or medical detail.
  - *Calls:* a call placed from Nymeria is logged once, when it ends, as a timeline line in the dialler's net ("Maria called REST 7 1027 via Tailgate, 2 min") and as an activity entry that the ICS-309 report and CSV export show as a "Tailgate phone" row carrying Tailgate's call id ("(Tailgate call b-9)"), so it can be found in Tailgate's own log. Only answered calls are logged: a dial that ended `no_answer` or `failed`, or one that bridged but the role never picked up, is not a call. The start is Tailgate's own `started_at` (mapped to Nymeria's clock through the snapshot's `as_of`, so a clock difference between the two machines doesn't matter). The end is the last time the call was known to be listed: if the link was down when the call ended, the outage is not counted as call time.
  - *Once only:* duplicate frames and reconnects never log a call twice. The once-only key is Tailgate's call id together with the Tailgate node's name and start time and the call's start, so a Tailgate restart that reuses call ids (`b-1` again) still logs the new calls. If writing the entry fails (for example the database is busy), the claim is released so a later attempt can log it.
  - *Hand-offs:* when Tailgate reports a new holder on a role that is matched in an open net linked to the event, that net's timeline gets "SAG 3 1013: Pat Rios → Omar Haddad (Tailgate)". Hand-offs are not traffic, so they are not ICS-309 rows. The same person moving to another phone is not a hand-off.
  - *Known gaps:* a call that is in progress when Nymeria restarts is not logged (the calls being watched are kept in memory), and hand-offs that happen while Nymeria is not running are not logged (the first snapshot after a start has nothing to compare with). The log entries travel on the same bounded, never-blocking event queue as the browser updates; if the server falls more than 256 events behind, one entry can be lost.

> **Protect `nymeria.db`: it holds the Tailgate link key.** Anyone with a copy of the database can act as this Nymeria install towards the paired Tailgate. Back it up and store it like a credential; the link key is never returned by any API or written to a log.

### Running Nymeria

```bash
# Build
make build

# Run with defaults (listens on :8080)
./nymeria

# Run with config file
./nymeria --config nymeria.yaml --listen :9090

# Show version
./nymeria --version
```

---

## References

### APRS Protocol

- [APRS Protocol Specification 1.0.1 (APRS101.PDF)](https://www.aprs.org/doc/APRS101.PDF)
- [APRS 1.2 Draft Specification](https://github.com/wb2osz/aprsspec)
- [APRS-IS Connecting Specification](http://www.aprs-is.net/connecting.aspx)
- [APRS-IS Filter Specification](http://www.aprs-is.net/javAPRSFilter.aspx)
- [APRS Symbol Table](http://www.aprs.org/symbols.html)

### Related Projects

- [Dire Wolf](https://github.com/wb2osz/direwolf) — Software TNC / modem
- [Mobilinkd TNC](http://www.mobilinkd.com/) — Bluetooth hardware TNC

---

## Contributing

Contributions are welcome. Areas where help is especially appreciated:

- **APRS symbol art** — SVG icon set for the full APRS symbol table
- **Emcomm operators** — Real-world field deployment testing and feedback
- **Frontend developers** — Svelte + Leaflet map integration
- **Go developers** — Backend, transport layer, serial support

See the [GitHub issues](https://github.com/longjos/Nymeria/issues) for current work items.

---

## License

MIT