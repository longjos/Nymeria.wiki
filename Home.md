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

APRS is a complicated protocol with decades of accumulated quirks. Nymeria should abstract that complexity behind a clean interface while still exposing full control for power users. A new ham should be able to connect to APRS-IS and see stations on a map in under a minute. An experienced operator should be able to configure digipeater paths, craft custom objects, and manage message retry behavior.

---

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│                       Svelte UI                          │
│                                                          │
│  ┌─────────┐ ┌──────────┐ ┌──────────┐ ┌─────────────┐  │
│  │   Map   │ │ Station  │ │ Messages │ │  Objects /   │  │
│  │ (Leaflet│ │  List /  │ │  / Chat  │ │ Annotations  │  │
│  │ MapLibre)│ │  Detail  │ │          │ │              │  │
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

Direwolf also exposes an AGWPE interface (default port 8000) which provides higher-level features like monitoring decoded packets. KISS is preferred for Nymeria because it gives full control over the raw frames.

#### APRS-IS Direct

Connects directly to APRS-IS servers (typically `noam.aprs2.net:14580` or regional rotators) over a plain TCP socket. The protocol is straightforward: authenticate with callsign and passcode, set server-side filters, then send/receive TNC2-format text lines delimited by CR/LF.

This transport works with no radio hardware at all. It also supports the APRS-IS filter system for limiting the firehose to a geographic area, specific stations, or other criteria.

APRS-IS also supports WebSocket connections, which could enable a future browser-only mode where the Svelte UI connects to APRS-IS directly without the Go backend — but this is a stretch goal.

#### Serial / Bluetooth KISS

Speaks KISS protocol directly to hardware TNCs over serial ports (USB-serial, RS-232) or Bluetooth serial (SPP). This supports devices like the Mobilinkd TNC3/TNC4, Digirig, NinoTNC, and traditional hardware TNCs in KISS mode.

BLE KISS support (per the [OH7LZB BLE-KISS spec](https://github.com/hessu/aprs-specs/blob/master/BLE-KISS-API.md)) is a future goal, primarily useful if Nymeria ever runs on mobile platforms.

This transport allows Nymeria to operate as a complete APRS client without Direwolf.

### Deployment Scenarios

| Scenario | Transports Active | Hardware Needed |
|---|---|---|
| Monitor only (no radio) | APRS-IS | Computer with internet |
| Full RF station (soundcard) | KISS TCP + APRS-IS | Computer + soundcard interface + radio |
| Hardware TNC portable | Serial KISS | Computer/Pi + Mobilinkd/Digirig + HT |
| Headless IGate on Pi | KISS TCP + APRS-IS | Pi + soundcard interface + radio |
| Emcomm field deployment | KISS TCP or Serial KISS | Pi/laptop + radio + WiFi AP |

---

## Multi-User Model

### Shared State

The Go backend is the single source of truth. It maintains:

- All heard stations and their current state (position, track, symbol, last heard, source)
- Active APRS objects and items
- Message conversations and their state (pending, acked, failed)
- Local annotations (map markers that don't transmit)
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

The UI should make claim status immediately visible — think dispatch board, not email inbox.

### Annotations vs APRS Objects

This is a critical UX distinction:

- **Annotations** are local to Nymeria. They appear on every connected browser's map but are never transmitted over APRS. Use these for internal coordination — shelter locations, road closures, staging areas, notes.
- **APRS Objects** are transmitted over RF and/or APRS-IS. They appear on other stations' maps. The UI must make it unmistakably clear when an action will key up the radio.

Both annotations and APRS objects support points, lines, and areas on the map.

---

## APRS Protocol Support

### Packet Types

Nymeria must parse and display all standard APRS packet types:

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

APRS uses a two-character symbol system: a table selector (`/` for primary, `\` for alternate) and a symbol character (printable ASCII). This yields ~188 base symbols, plus overlay characters (0-9, A-Z) that modify alternate table symbols.

The existing symbol bitmap sets are from the 1990s. Nymeria should ship with a clean, modern, high-DPI icon set — ideally SVG — covering the full symbol table. This is a significant differentiator and a standalone contribution to the APRS community.

### Map Features

- **Station position and tracks** — Show current position and historical track. Distinguish RF-heard from APRS-IS-only stations visually.
- **Objects and Items** — Points, lines, areas, circles, DF bearings. All rendered on the map with proper APRS symbology.
- **Weather overlay** — Weather stations displayed with current conditions.
- **Range rings and coverage** — Useful for planning digipeater and IGate coverage.
- **Offline tile support** — Pre-cached OpenStreetMap tiles for field deployment with no internet. Critical for emcomm.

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

The ICS-309 Communications Log is a standard FEMA/ICS form used during emergency activations. Every served agency expects one. Most operators fill these out by hand, and they're always incomplete.

Nymeria can generate ICS-309 forms automatically from its activity log, covering the time period of an activation. This alone would make it invaluable to ARES/RACES groups. Export as PDF or CSV.

---

## Technology Stack

### Backend: Go

- Single compiled binary, cross-platform (Windows, Mac, Linux, ARM/Pi)
- Excellent concurrency model for managing multiple transports and WebSocket connections
- `embed` package to bundle the compiled Svelte UI into the binary
- Strong serial port libraries for hardware TNC support
- Existing Go APRS libraries (`github.com/ebarkie/aprs`) as a starting point for KISS and APRS-IS, though a more comprehensive parser will likely be needed

### Frontend: Svelte

- Compiled to static assets, embedded in the Go binary
- Reactive, minimal overhead — important for running on low-powered devices (Pi, tablets)
- WebSocket connection to backend for real-time updates
- Map rendering via Leaflet or MapLibre GL with OpenStreetMap tiles

### Data Storage

- In-memory primary store for real-time station state
- SQLite for persistent storage: activity logs, configuration, cached station data, message history
- SQLite is single-file, zero-config, embedded — fits the single-binary philosophy

### Deployment Options

**Single binary (recommended for most users):**
```
$ ./nymeria
Nymeria v0.1.0 listening on http://localhost:8080
```

**Docker Compose (full RF station with Direwolf):**
```yaml
services:
  direwolf:
    image: nymeria/direwolf
    devices:
      - /dev/snd:/dev/snd
    volumes:
      - ./direwolf.conf:/etc/direwolf.conf
    ports:
      - "8001:8001"
    restart: unless-stopped

  nymeria:
    image: nymeria/nymeria
    ports:
      - "8080:8080"
    volumes:
      - ./nymeria.yaml:/etc/nymeria.yaml
      - nymeria-data:/data
    depends_on:
      - direwolf
    restart: unless-stopped

volumes:
  nymeria-data:
```

**Headless mode (no UI, IGate/digi only):**
```
$ ./nymeria --headless --config nymeria.yaml
```

---

## Configuration

YAML configuration file. Sensible defaults for everything — the minimal config is just your callsign.

```yaml
# Minimal config
station:
  callsign: N0CALL-5
  lat: 35.9285
  lon: -84.3110
  symbol: "/-"  # House
  # Pre-configured tactical aliases (optional)
  tactical_aliases:
    W4ABC-9: SHELTER-1
    N5XYZ: NET-CTRL
    KD0ABC-5: EOC

# Transports
transports:
  aprs_is:
    enabled: true
    server: noam.aprs2.net:14580
    filter: "r/35.93/-84.31/100"  # 100km radius

  kiss_tcp:
    enabled: false
    host: localhost
    port: 8001

  serial_kiss:
    enabled: false
    port: /dev/ttyUSB0
    baud: 9600

# Server
server:
  listen: ":8080"
  # reconnect_window: 4h  # How long expired sessions allow auto-reconnection

# Beaconing
beacon:
  enabled: true
  interval: 600  # seconds
  comment: "Nymeria APRS Client"

# Logging
logging:
  database: nymeria.db
  retention: 30d
```

---

## Current Status

**Phases 1–4 are complete. Phase 5 is substantially complete.** Nymeria is a production-ready, multi-user APRS client with full RF station capability and comprehensive emergency communications features. It connects to APRS-IS, Direwolf via KISS TCP, and hardware TNCs via serial KISS — supporting simultaneous dual-transport operation with automatic deduplication.

Multiple operators share a single station with admin-approved role-based access (no accounts, no passwords), message claiming for dispatch coordination, and real-time activity logging. The Net Control Dashboard provides complete net lifecycle management: operator roster with smart status tracking, mission assignment, roll call, timeline logging, NCS transfer, and an NCS command palette for single-keystroke high-tempo operations. Annotations provide unified geographic markup (14 categories, net-scoping, GPX/KML import, APRS object bridge), while the situation board surfaces actionable intelligence (missing/stale/emergency operators) without hunting through tabs.

Phase 5 advances include weather dashboard, telemetry graphing, moving object enhancements (direction arrows, dead reckoning, track highlighting), checkpoint progress tracking for linear events, direction finding overlay, packet inspector, first-run setup wizard, APRS-IS filter builder, hot-reload config, map overlay controls, and station traffic categorization. The UI is fully responsive (desktop + mobile) with a unified map-centric command-and-control interface.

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
- **Messaging** — Full state machine (pending/sent/acked/rejected/failed), retry with exponential backoff (30s initial, 2x, 5min cap, 7 retries), auto-ack inbound, conversation threading, bulletin support, dedup
- **Real-time WebSocket feed** — Station and message events broadcast to all connected browsers via nhooyr.io/websocket
- **REST API** — Stations (with bounds/search), messages (per-callsign), transports, health, config, beacon, objects, items
- **APRS symbols** — Color-coded circular icon system covering ~50 common primary/alternate table symbols with fallback for unknown codes
- **SQLite persistence** — WAL mode, version-based migrations, CRUD for stations, track points, messages, and activity log
- **YAML config** — Validation (callsign, SSID 0-15, lat/lon bounds, listen address, transport configs), environment variable overrides (NYMERIA_LISTEN, NYMERIA_CALLSIGN, NYMERIA_DB_PATH, NYMERIA_LOG_LEVEL), documented example file
- **Single binary** — `make build` produces a single `./nymeria` binary with the SvelteKit UI embedded via `go:embed`

#### Phase 2 — RF Integration
- **KISS protocol codec** — Full KISS framing (encode/decode/escape/unescape) and streaming frame reader for byte-level KISS protocol handling
- **AX.25 codec** — Encode/decode AX.25 frames (address encoding with callsign left-shift, SSID byte, H-bit for has-been-digipeated, control/PID fields). Bidirectional conversion between APRSFrame and binary AX.25 format
- **KISS TCP transport** — Connect to Direwolf (or any KISS-over-TCP TNC) on configurable host:port (default localhost:8001). Automatic reconnection with exponential backoff, KISS frame reading via stream reader, AX.25 encode/decode for send/receive
- **Serial KISS transport** — Connect to hardware TNCs (Mobilinkd, Digirig, NinoTNC) over serial ports. Cross-platform via go.bug.st/serial. Configurable device path and baud rate. USB disconnect detection with automatic reconnection
- **Dual transport operation** — RF and APRS-IS active simultaneously. Packet deduplication across transports using source callsign + payload hash with configurable time window (default 30s). First-heard transport tagged as primary source. Per-transport packet statistics (RX/TX counts)
- **Send routing** — Send to all connected transports, or target specific transport by ID via `SendVia()`. Per-transport TX stats tracking
- **Position beaconing** — Configurable fixed-interval beaconing (default 10 minutes). Standard APRS uncompressed position reports with callsign, symbol, and comment. Manual "beacon now" trigger via REST API (`POST /api/beacon`). Automatic suppression when no transports connected
- **APRS objects and items** — Create, modify, and kill APRS objects (9-char name) and items (3-9 char name). Automatic retransmission at configurable interval. Kill frame transmission (3x over 30 seconds). REST API for CRUD operations (`/api/objects`, `/api/items`). Object/item payloads formatted per APRS spec with timestamps and position
- **Transport status monitoring UI** — Real-time transport panel showing all configured transports with connection state (green/red/yellow indicators), packet counts (RX/TX), last activity time, and error messages. WebSocket-driven live updates. Integrated into toolbar with radio icon button
- **Docker Compose deployment** — Production-ready `docker-compose.yml` bundling Nymeria with Direwolf. Soundcard passthrough for RF operation. Volume mounts for config and persistent data. Example configs for both Direwolf and Nymeria. Healthcheck endpoint. Works on amd64 and arm64 (Raspberry Pi 4)

#### Phase 3 — Multi-User
- **Admin-approved invite flow** — No accounts or passwords. First user auto-becomes Admin. Subsequent users enter a display name and wait for admin approval with role selection. Real-time WebSocket delivery of approval/denial events. Returning users auto-reconnect at their previous role within a configurable reconnect window (default 4 hours). In-memory sessions with crypto/rand tokens, configurable inactivity timeout with background sweep. All read endpoints require authenticated approved session; WebSocket requires token auth via query parameter
- **4-tier role system** — Observer (read-only map/stations/messages), Plotter (+ annotation create/edit/delete), Operator (+ message send, object/item CRUD, beaconing, conversation claiming), Admin (+ user management, role promotion). Role enforcement via chi middleware on all API endpoints
- **User presence** — Connected users listed in `/api/users` (tokens stripped). User menu in toolbar shows current user initial, name, role, and disconnect button. Real-time user list available to all connected browsers
- **Message claiming / dispatch queue** — Operators claim conversation threads to indicate they're handling a reply. Claim status visible to all operators as a tag in the conversation list. Claim/release buttons with one-click operation. Prevents duplicate replies from shared stations during emcomm operations
- **Local annotations** — Non-transmitting map markers (point, line, area) with GeoJSON geometry, labels, and styling. Stored in SQLite, synced across all connected browsers via WebSocket. Full CRUD API with plotter-level access control. Type validation ensures geometry matches annotation type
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
- **Operations** — Named groupings of annotations for distinct events/exercises. CRUD with archive support — archiving an operation expires all linked annotations. Schema v8 migration adds operations table. Operation filter on annotation list
- **Annotation ↔ mission bridge** — Bidirectional status sync between annotations and net control missions with loop guard to prevent infinite recursion. Promote annotations to missions, link missions to map annotations. Mission status changes auto-update linked annotation status and vice versa. Unlink API to detach
- **Multi-mission UX enhancements** — Auto-unassign operators when a mission is completed (skips released operators, reverts status to available if no remaining missions, logs timeline events per operator). Link existing annotations to missions during mission creation via toggleable chip picker. Mission cards display linked annotation chips with category icons and individual unlink buttons. Annotation panel shows individual mission chips (priority color dot + title) with per-mission unlink and "Add to mission" picker for linking to open/active missions. Replaces previous aggregate "N missions / Unlink all" display with granular per-mission controls
- **Net-scoped annotations / location management** — Annotations extended with net association (`netId`), compact labels (`shortName`), and sort ordering (`sortOrder`). 6 new event-oriented categories: aid station, staging area, shelter, parking, start, finish — each with planned/active/closed lifecycle. Net-scoped annotations auto-transition to terminal status when their net closes. GPX/KML waypoint import creates net-scoped annotations from standard geo files. Copy annotations between nets for recurring events. Event templates (Bike Event, Marathon, Field Day, etc.) bulk-create themed annotation sets. Location Manager tab in Net Control panel provides full CRUD, drag-to-reorder, place-on-map, and fly-to. Net location annotations render as labeled color-coded pins on the map with dashed route line connecting sorted waypoints. Schema v16 migration consolidated the former location preset system into annotations — single unified geographic markup system
- **APRS Object bridge** — Promote point annotations to RF-transmitted APRS objects. Category-to-symbol mapping (incident→emergency, resource→cross, checkpoint→digipeater, etc.). Object name truncated to 9 chars per APRS spec. Transmit/stop API with pulsing TX indicator in UI. Activity logging for transmit events
- **Pinned key stations** — Persistent chip strip above the roster for NCS quick-access to critical operators (medical lead, sweep, SAG coordinator). Each chip shows status color dot, callsign, tactical call, and last-heard age with staleness coloring. Click to scroll to operator card, drag to reorder. Pin/unpin via operator card overflow menu or command palette (P key shortcut). Maximum 8 pinned stations per net. Stale chips (>20min) get amber border, missing/emergency chips pulse red. Auto-unpin on checkout. Persisted per-net in SQLite (schema v17), synced via WebSocket. Mobile: horizontal scrollable chip strip. REST API: POST/DELETE `/api/nets/{id}/pin/{callsign}`, PUT `/api/nets/{id}/pins` for reorder
- **Situation board** — Consolidated attention view highlighting items needing NCS action: missing operators, stale check-ins (>20min), emergency/welfare traffic, active missions with assigned operators, missed roll calls. Surfaces actionable intelligence without requiring NCS to hunt through tabs. Auto-updates in real-time via WebSocket. Always visible as the first panel when a net is active
- **Agency summary dashboard** — Multi-net overview for served agencies showing aggregate statistics across all nets: total operators checked in, active missions, emergency/welfare traffic count, and per-net breakdowns. Designed for EOC/ICP displays where agency leadership needs operational awareness without drill-down detail. Public read-only endpoint (no auth required) for display screens
- **ICS-309 Communications Log** — Automatic ICS-309 form generation from APRS message traffic. Backend builds structured report from message engine data filtered by time range. Net session auto-populates header fields (incident name, operational period, NCS callsign). Full-page print-optimized layout via `@media print` CSS — users print to PDF with Ctrl+P. CSV export with ICS-309 metadata header block. Accessible from Net Control panel header (document icon button). Editable header fields (incident name, date range, operator name, station ID) with live table refresh. REST API: GET `/api/ics309` (JSON), GET `/api/ics309/export` (CSV download) with `netId`, `from`, `to`, `incidentName`, `operatorName`, `stationId` query parameters
- **Offline map tile caching** — File-based tile cache with Go proxy endpoint (`GET /tiles/{z}/{x}/{y}`). Map loads tiles through local server instead of directly from OSM. Cache miss → fetch from upstream, save to disk, return. Rate-limited to 2 req/sec for OSM tile usage policy compliance. Pre-cache UI in Transport panel: collapsible "Offline Tiles" section with cache stats (tile count, disk usage), zoom range selector (min/max), tile count estimator, and "Cache View" button with real-time WebSocket progress bar. Configurable via `tile_cache` YAML section (enabled by default, customizable data dir, tile URL, max zoom). Critical for field deployments with limited or no internet connectivity

#### Phase 5 — Advanced (In Progress)
- **Weather station dashboard** — Weather data parsed from APRS weather packets and displayed in station detail panel. Dedicated weather panel with historical charts (temperature, wind, pressure, humidity, rain). Weather map overlay showing current conditions at weather station locations with staleness color coding (fresh/amber/stale). Weather readings persisted in SQLite with configurable retention and purge. Metric/imperial unit toggle
- **Telemetry display & graphing** — PARM/UNIT/EQNS/BITS metadata parsing from APRS telemetry definition packets. Telemetry data panel with multi-channel analog/digital charts. Equation coefficients applied for calibrated values. Telemetry readings persisted in SQLite with purge support
- **Moving object enhancements** — TrackPoint extended with speed/course per point (SQLite v18 schema). Direction arrows on moving station markers — small rotated SVG triangle indicating heading, visible when speed > 1 km/h. Track highlighting on hover (thicker, solid, brighter polyline) with persistent highlight for selected station. Dead reckoning projection cone for moving stations 1–15 minutes after last report — semi-transparent polygon widens from ±5° to ±30° uncertainty with linearly decaying opacity, updated every 30 seconds client-side. Station detail track tab shows speed and course per track point
- **Unified map-centric UI** — Single-page command-and-control interface with the map always visible. Desktop: floating toolbar + slide-in right panel (380px). Mobile: floating action buttons + draggable bottom sheet with peek/half/full snap points and velocity-based flick gestures
- **Checkpoint & event progress tracking** — For linear events (bike rides, parades, convoys), tracks where the front and back of the event are. Checkpoint annotations get sequence metadata, passage recording (label, direction, time), and progress computation. Route progress bar in the situation board shows checkpoint dots color-coded by status with tracked elements (lead, sweep, etc.) positioned along the route. Command palette supports `cpN label` syntax for rapid passage logging. LocationManager auto-assigns sequence numbers and provides inline checkpoint meta editing. Passages recorded as timeline events for full history. Real-time WebSocket updates for all checkpoint state changes
- **Direction finding overlay** — Parse and display DF reports (bearing + signal strength) from APRS packets. Visual bearing lines on map with signal quality indicators. Multiple DF reports triangulate to show probable transmitter location. Supports both Course/Speed/Bearing format and DF-specific packet types
- **Packet inspector** — Raw packet view and protocol inspector for debugging and learning. See decoded packet structure, hexdump of binary frames, parse tree for complex formats. Filter by packet type, callsign, or content. Export capability for offline analysis. Critical tool for troubleshooting APRS issues in the field
- **First-run setup wizard** — On initial launch with no config file, presents a guided setup flow: enter callsign, choose APRS-IS or RF mode, configure transport settings, test connection. Generates nymeria.yaml automatically. Reduces barrier to entry for new users from "read config docs" to "answer 3 questions"
- **APRS-IS filter builder** — Visual rule editor for constructing APRS-IS server-side filters. Point-and-click to add range circles, prefix filters, budlist, object filters, etc. Shows live preview of generated filter string. Validates before saving. Makes the complex APRS-IS filter syntax accessible to operators unfamiliar with the raw text format
- **Hot-reload config** — Config file changes detected and applied without service restart. Watches nymeria.yaml for modifications, validates changes, applies to running instance. Transport reconnections handled gracefully. Critical for field deployments where restarting would drop net state
- **Map overlay palette** — Toggle controls for map display options: station age filtering (show all / last hour / last 6h / last 24h), track display on/off, dead reckoning cone on/off, weather overlay on/off, net control overlays (operator halos, mission flags, assignment lines). Persistent per-user preference. Reduces visual clutter for focused operational views
- **Station categories & traffic controls** — Operators categorized by traffic priority (routine/priority/welfare/emergency) with color-coded badges and smart sorting in roster views. Compact card layout option for high-density displays. Quick-filter chips to show only specific traffic types. Surfaces high-priority traffic instantly during activations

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

## Development Roadmap

### Phase 1 — Core Client (Useful Immediately) :white_check_mark:

The goal is a working APRS client that anyone can download and use in minutes with no radio hardware.

- [x] Go project structure with transport interface
- [x] APRS-IS transport (connect, authenticate, filter, send/receive)
- [x] APRS packet parser (position, Mic-E, compressed, messages, objects, weather, status)
- [x] Station tracker (in-memory store, deduplication, track history)
- [x] Message engine (send, receive, ack/retry state machine)
- [x] REST API and WebSocket feed
- [x] Svelte UI: map with station positions and tracks
- [x] Svelte UI: station list and detail panel
- [x] Svelte UI: message compose and conversation view
- [x] APRS symbol icon set (modern SVG, full table coverage)
- [x] Single binary build with embedded UI
- [x] YAML configuration
- [x] SQLite activity log

### Phase 2 — RF Integration :white_check_mark:

Full RF station capability via Direwolf and hardware TNCs.

- [x] KISS TCP transport (Direwolf)
- [x] Serial KISS transport (hardware TNCs)
- [x] Beaconing (own position, smart beaconing)
- [x] Object and item creation and transmission
- [x] Dual transport operation (RF + APRS-IS simultaneously, dedup)
- [x] Docker Compose deployment with Direwolf
- [x] Transport status monitoring in UI

### Phase 3 — Multi-User :white_check_mark:

Shared operational picture for emcomm and event support.

- [x] Multi-user session management (admin-approved invite flow)
- [x] Role system (Observer, Plotter, Operator, Admin)
- [x] User presence indicators
- [x] Message claiming / dispatch queue
- [x] Admin-approved access requests with real-time WebSocket approval/denial
- [x] Local annotations (non-transmitting map markers)
- [x] Shared annotation sync across all browsers
- [x] Activity log with user attribution

### Phase 4 — Emcomm Features :white_check_mark:

Features specifically for emergency communications deployments.

- [x] ICS-309 Communications Log generation (print-to-PDF/CSV)
- [x] Offline map tile caching / pre-loading
- [x] ~~Headless mode for IGate/digi deployments~~ (wontfix — Direwolf serves this role)
- [x] Tactical callsign support (global alias table, config/UI/APRS assignment, net auto-populate)
- [x] Bulletin board display
- [x] Net check-in tracking (Net Control Dashboard)
- [x] Mission-aware annotations (categories, statuses, priorities, operations)
- [x] Annotation templates (15 builtin across event/SAR/disaster packs)
- [x] Annotation ↔ mission bridge (bidirectional status sync)
- [x] APRS Object bridge (transmit annotations as RF objects)
- [x] Pinned key stations (persistent chip strip for quick NCS access to critical operators)
- [x] NCS command palette (single-input command interface for high-tempo net operations — status, notes, missions, locations, checkout)
- [x] Situation board (consolidated attention view for NCS — missing/stale/emergency operators at a glance)
- [x] Agency summary dashboard (multi-net aggregate view for served agencies and EOC displays)
- [x] First-run setup wizard (guided config generation for zero-friction onboarding)
- [x] APRS-IS filter builder (visual rule editor for complex server-side filter syntax)
- [x] Hot-reload config changes (apply nymeria.yaml edits without restart)
- [x] Map overlay controls (station age filter, track/DR/weather toggles, persistent preferences)
- [x] Station categories & traffic controls (priority-based operator sorting and filtering)

### Phase 5 — Advanced / Future

- [x] Weather station dashboard
- [x] Telemetry display and graphing
- [x] Moving object enhancements (direction arrows, track highlighting, dead reckoning)
- [x] Checkpoint & event progress tracking (linear event lead/sweep tracking)
- [x] DF / direction finding overlay (bearing lines, triangulation, signal strength)
- [x] Raw packet view / protocol inspector (decode, hexdump, parse tree, export)
- [x] Mobile-optimized responsive UI
- [ ] BLE KISS transport
- [ ] TAK/ATAK CoT bridge
- [ ] Plugin / extension system
- [ ] Map layer controls (terrain, topo, satellite imagery)

---

## Prior Art and References

### APRS Protocol

- [APRS Protocol Specification 1.0.1 (APRS101.PDF)](https://www.aprs.org/doc/APRS101.PDF)
- [APRS 1.2 Draft Specification](https://github.com/wb2osz/aprsspec)
- [Understanding APRS Packets](https://github.com/wb2osz/aprsspec)
- [APRS-IS Connecting Specification](http://www.aprs-is.net/connecting.aspx)
- [APRS-IS Filter Specification](http://www.aprs-is.net/javAPRSFilter.aspx)
- [APRS Symbol Table](http://www.aprs.org/symbols.html)

### Interfaces

- [KISS Protocol](https://en.wikipedia.org/wiki/KISS_(TNC))
- [BLE-KISS Specification (OH7LZB)](https://github.com/hessu/aprs-specs/blob/master/BLE-KISS-API.md)
- [Dire Wolf](https://github.com/wb2osz/direwolf) — Software TNC / modem
- [Mobilinkd TNC](http://www.mobilinkd.com/) — Bluetooth hardware TNC

### Existing Go Libraries

- [github.com/ebarkie/aprs](https://pkg.go.dev/github.com/ebarkie/aprs) — APRS frame parsing, KISS, APRS-IS send/receive

### Existing APRS Clients (reference)

- [YAAC](https://www.ka2ddo.org/ka2ddo/YAAC.html) — Java, cross-platform, most actively maintained
- [APRSISCE/32](http://aprsisce.wikidot.com/) — Windows, full featured
- [Xastir](https://xastir.org/) — Linux, powerful but complex
- [PinPoint APRS](https://pinpointaprs.com/) — Lightweight, cross-platform
- [aprs.fi](https://aprs.fi) — Web and iOS, monitoring focused

---

## Contributing

This project is in the design and early development phase. If you're interested in contributing — especially in these areas — please reach out:

- **APRS protocol expertise** — Help ensure comprehensive packet parsing
- **Modern APRS symbol art** — SVG icon set for the full APRS symbol table
- **Emcomm operators** — Real-world requirements for field deployment
- **Frontend developers** — Svelte + map integration
- **Go developers** — Backend, transport layer, serial/BLE support

---

## License

TBD — Considering MIT or Apache 2.0 for maximum adoption in the ham radio community.