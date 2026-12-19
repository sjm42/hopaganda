# Hopaganda

<img src="images/hopaganda-logo.png" alt="Hopaganda logo" width="420">

Hopaganda puts short announcements and guest Wi-Fi details on battery-powered e-paper signs.

1. Type the message, or the guest network name and password, once into a small **relay** on your network.
2. The relay draws the picture itself, including a QR code that phones can scan to join the Wi-Fi.
3. Each **display** picks up the new picture over Bluetooth Low Energy the next time it wakes.

No cloud service, account or server is needed.

```mermaid
flowchart LR
    you(["You, in a web browser"]) -- "message or guest Wi-Fi" --> relay["Relay<br/>Wio-LR2021"]
    relay -. "BLE, when the display wakes" .-> d1["Display<br/>reTerminal E1002"]
    relay -.-> d2["Display"]
    relay -.-> d3["Display"]
    d1 -- "📱 scan the QR code" --> guest(["Guest joins Wi-Fi"])
```

All firmware is written in Rust on ESP-IDF, and everything is MIT licensed.

## What it looks like in use

- **Write once, show everywhere.** The relay's web page has five templates:
  - plain text;
  - announcement;
  - guest Wi-Fi with a QR code;
  - text with a QR code;
  - an information list.

  Markup gives headings, **bold**, *italic*, centred lines and the panel's colours. **Preview** shows the exact
  pixels before you send anything.
- **Signs sleep.** A display wakes on a timer: every 30 minutes on battery, every minute on USB, both adjustable. It
  asks the relay whether anything changed, and redraws only when it did. A full colour refresh takes about half a
  minute.
- **Works offline.** If the relay is away, displays keep showing their last picture. They catch up when it is back.
- **Pairing with a code.** A new display shows a six-digit code, which you type into the relay's Displays tab. From
  then on the two talk only to each other, encrypted.

```mermaid
sequenceDiagram
    participant B as Browser
    participant R as Relay
    participant D as Display
    B->>R: Save message
    R-->>B: Saved (revision 7)
    Note over D: asleep…
    D->>R: Hello (wakes on timer)
    R-->>D: Welcome + current time
    D->>R: Sync
    R-->>D: Offer revision 7
    D->>R: Fetch chunks
    R-->>D: Compressed picture
    Note over D: disconnects, refreshes the panel
    D->>R: Next Hello reports revision 7 applied
```

## Status

| Part | State |
|---|---|
| Relay firmware | 1.2: web editor, rendering, BLE pairing and delivery, OTA over HTTP, display settings and names, full backups |
| Display firmware | 1.1: panel, sleep, pairing, delivery, maintenance web page, OTA over HTTP, updates and settings through the relay over BLE |
| Rendering and protocol libraries | 1.2, tested on Linux and on the devices |
| **Politburo** central management | Design and implementation plan. The first managed release is unassigned. |
| Private LoRa link between sites | Later. Design only. |

Everything runs on one relay and two displays on the developer's bench. It is not yet tested with many displays, on
battery for long periods, or with sleep current measured.

### Politburo

Politburo is the planned optional Rust service for a Debian host and MQTT broker. The first pilot gives each
manually commissioned relay one default for all of its locally paired signs. Operators can follow delivery to
each sign. A relay admin can edit locally during an outage, and the central default returns when the relay
reconciles with Politburo.
[Pilot and implementation plan](https://github.com/sjm42/hopaganda-politburo/blob/master/docs/implementation-plan.md)

## Read more

| Document | For |
|---|---|
| [Architecture and deployment options](docs/architecture.md) | How the pieces fit, standalone vs. managed, what travels where |
| [Hardware](docs/hardware.md) | The boards to buy, what is used on them, backups before flashing |
| [Building and installing the firmware](docs/firmware.md) | Toolchain, building, first USB flash, setup, pairing, updates |

## Repositories

Clone them side by side; the firmware builds use the libraries by relative path.

| Repository | What it holds |
|---|---|
| **hopaganda** (this one) | Introduction and guides |
| [hopaganda-relay](https://github.com/sjm42/hopaganda-relay) | Relay firmware: web editor, storage, rendering, BLE peripheral |
| [hopaganda-display](https://github.com/sjm42/hopaganda-display) | Display firmware: sleep, BLE check-in, panel driver, maintenance page |
| [hopaganda-render](https://github.com/sjm42/hopaganda-render) | Layout, fonts, QR codes and Linux previews, shared by both |
| [hopaganda-proto](https://github.com/sjm42/hopaganda-proto) | Message formats, the BLE link contract, the `hopg-cli` tool, design documents and milestones |
| [hopaganda-politburo](https://github.com/sjm42/hopaganda-politburo) | Central management service (TODO, design only) |

[MIT license](LICENSE)
