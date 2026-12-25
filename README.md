# Hopaganda

<img src="images/hopaganda-logo.png" alt="Hopaganda logo" width="420">

Hopaganda puts short announcements and guest Wi-Fi details on battery-powered e-paper signs.

1. Type the message, or the guest network name and password, once.
2. A small **relay** on site draws the picture, with a QR code that phones can scan to join the Wi-Fi.
3. Each **display** picks up the new picture over Bluetooth Low Energy at its next check-in.

One relay and its displays work on their own: no cloud service, account or server. For many sites, the optional
**Politburo** service manages all relays and displays from one web page.

<p>
<img src="images/sign-wifi.png" alt="Sign with a guest network's name, password and QR code" width="32%">
<img src="images/sign-announcement.png" alt="Sign with an announcement about a fire drill" width="32%">
<img src="images/sign-information.png" alt="Sign with opening hours, lunch and reception" width="32%">
</p>

```mermaid
flowchart LR
    you(["You, in a web browser"]) -- "message or guest Wi-Fi" --> relay["Relay<br/>Wio-LR2021"]
    you -. "many sites" .-> pb["Politburo<br/>(optional)"]
    pb -- "MQTT + HTTPS" --> relay
    relay -- "BLE" --> d1["Display<br/>reTerminal E1002"]
    relay -- "BLE" --> d2["Display"]
    relay -. "LoRa, no network needed" .-> remote["Remote relay"]
    remote -- "BLE" --> d3["Display"]
    d1 -- "📱 scan the QR code" --> guest(["Guest joins Wi-Fi"])
```

**Current release: 2.4.0** · Rust on ESP-IDF and Linux · MIT licensed

## Hardware

Two ready-made boards from Seeed Studio, no soldering.

| Relay: Wio-LR2021 Dev Kit | Display: reTerminal E1002 |
|---|---|
| <img src="images/wio-lr2021-dev-kit.jpg" alt="Wio-LR2021 Dev Kit with its Media HAT" width="400"> | <img src="images/reterminal-e1002.jpg" alt="reTerminal E1002 with its factory screen" width="400"> |
| ESP32-S3 with Wi-Fi, BLE, LoRa and a small OLED. USB-C power. The Media HAT on the right is not needed. | ESP32-S3 with a 7.3" six-colour e-paper panel, battery and three buttons. |
| [Product page](https://www.seeedstudio.com/Wio-LR2021-Dev-Kit-p-7040.html) · [Wiki](https://wiki.seeedstudio.com/wio_lr2021_dev_kit_getting_started/) | [Product page](https://www.seeedstudio.com/reTerminal-E1002-p-6533.html) · [Wiki](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1002/) |

Relays that talk over LoRa also need a LoRa antenna each. [More about the hardware](docs/hardware.md)

<sub>Photos: Seeed Studio, [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/), scaled down.
[Picture credits](images/README.md)</sub>

## What it looks like

| The relay's own page | Politburo |
|---|---|
| <img src="images/relay-content.png" alt="Relay page: guest Wi-Fi form with a preview of the sign" width="400"> | <img src="images/politburo-fleet.png" alt="Politburo's Fleet page with four relays on two sites" width="400"> |
| Fill in the form and see the exact picture. | All relays by site, and what their signs show. Names are made up. |

## Features

### The whole system

- **Write once, show everywhere.** Five templates, an exact preview, and a QR code that joins guests to the Wi-Fi.
- **Grows with you.** One relay alone, many relays under Politburo, or remote relays over LoRa where there is no
  network.
- **Works offline.** Displays keep their picture without power or relay. Relays keep serving the last content and
  settings when the network or Politburo is away.
- **Paired by code.** Displays and LoRa relays show a six-digit code that you type in. Nothing joins by itself.
- **Encrypted links.** BLE with bonded pairing, TLS to Politburo with a pinned certificate, and encrypted LoRa.
- **Updates over the air.** For relays and displays, checked by SHA-256 and rolled back if the new version fails.
- **Real delivery status.** You see what is on each panel, not just what was sent.

### Relay

- **Web page and REST API** for content, displays, settings and maintenance. MQTT input is optional.
- **Draws the pictures itself** and serves up to 64 displays, four at a time.
- **Looks after its displays:** gives them content, time, settings, names and firmware.
- **Easy to set up:** its own access point for the first visit, several Wi-Fi networks in order of priority,
  WPA-Enterprise, fixed addresses, and time zones by name.
- **Full backup and restore,** also onto replacement hardware, without pairing the displays again.
- **LoRa, off by default:** a bridge serves up to 8 remote relays with content, settings, display approvals and backups.
  BOOT measures the signal in both directions.
- **OLED** for status, pairing codes, LoRa signal and update progress.

### Display

- **Six-colour 7.3" e-paper,** 800 × 480. It redraws only when something changed, and once a night to keep the panel
  healthy.
- **Sleeps on battery** and checks in about every 30 minutes. **On USB it stays awake** and checks in every one to three
  minutes. Both are adjustable.
- **Two checked picture slots in flash,** so a broken transfer never harms the picture it has.
- **Reports its state:** charge, charging, since when it runs on battery, signal both ways, firmware and what it shows.
- **Three buttons:** check in now, redraw, diagnostics, maintenance, factory reset.
- **Maintenance mode** with temporary Wi-Fi and a web page, reached by scanning two QR codes.
- **Gets settings and firmware from its relay.** Interrupted updates resume, and a low battery postpones them.

### Politburo

- **One approval** enrolls a relay with its displays and the remote relays behind it.
- **Pair displays from the browser:** type the code from the sign, and it is paired, named and approved.
- **Content library** with versions and previews. Each relay gets one default for all its displays.
- **Central settings** for relays and displays, checked before they are sent.
- **Fleet page by site:** who is online, what is delivered, firmware, battery and missing signs. It updates itself.
- **Firmware rollout:** assign a version or follow the latest. A bridge is updated before its remote relays, which fetch
  theirs over a **Service Wi-Fi**, such as a phone's hotspot.
- **Automatic relay backups,** kept for 30 days by default.
- **Revoke a lost relay** at once.

### Libraries and tools

- **One renderer** for relay, preview and Linux, with identical pixels: bold, italic, colours, centring, and Latin,
  Greek and Cyrillic text.
- **Documented protocol** with test vectors, as a `no_std` Rust library.
- **`hopg-cli`** encodes and publishes content, packs display firmware and moves relay storage.

### Not yet

- The monochrome reTerminal E1001 is recognised but not driven.
- Firmware images are checked but not signed.
- The web pages of relays and displays use plain HTTP with an admin token. Use them on a trusted network.
- All displays of a relay show the same content.
- Battery life has not been measured.

## Status

| Part | Version | Runs on |
|---|---|---|
| [Relay firmware](https://github.com/sjm42/hopaganda-relay) | 2.4.0 | Seeed Wio-LR2021 Dev Kit |
| [Display firmware](https://github.com/sjm42/hopaganda-display) | 2.2.0 | Seeed reTerminal E1002 |
| [Politburo](https://github.com/sjm42/hopaganda-politburo) | 2.4.0 | Debian with the RMQTT broker |
| [Protocol](https://github.com/sjm42/hopaganda-proto) | 2.4.0 | Relay, display, Linux |
| [Renderer](https://github.com/sjm42/hopaganda-render) | 1.3.1 | Relay, display, Linux |

In use at small scale: a few relays, one of them over LoRa, and a few displays. Not yet tested with many displays per
relay. When updating, go in this order: Politburo, relays (a bridge before its remote relays), displays.

## Read more

| Document | For |
|---|---|
| [Architecture and deployment options](docs/architecture.md) | How the pieces fit, standalone and managed, what travels where |
| [How it works, in diagrams](https://github.com/sjm42/hopaganda-politburo/blob/master/docs/flows.md) | Pairing, enrollment, LoRa, content, firmware updates and backups, step by step |
| [Hardware](docs/hardware.md) | The boards to buy, what is used on them, backups before flashing |
| [Building and installing the firmware](docs/firmware.md) | Toolchain, building, first USB flash, setup, pairing, updates |
| [Installing Politburo](https://github.com/sjm42/hopaganda-politburo/blob/master/docs/install-debian.md) and [operating it](https://github.com/sjm42/hopaganda-politburo/blob/master/docs/operator.md) | Central management |

## Repositories

Clone them side by side; the builds use the libraries by relative path.

| Repository | What it holds |
|---|---|
| **hopaganda** (this one) | Introduction and guides |
| [hopaganda-relay](https://github.com/sjm42/hopaganda-relay) | Relay firmware: web page, storage, rendering, BLE, LoRa |
| [hopaganda-display](https://github.com/sjm42/hopaganda-display) | Display firmware: sleep, BLE check-in, panel driver, maintenance page |
| [hopaganda-politburo](https://github.com/sjm42/hopaganda-politburo) | Central management service |
| [hopaganda-render](https://github.com/sjm42/hopaganda-render) | Layout, fonts, QR codes and Linux previews |
| [hopaganda-proto](https://github.com/sjm42/hopaganda-proto) | Message formats, the BLE link contract, `hopg-cli`, design documents and milestones |

[MIT license](LICENSE), except for the [hardware photos](images/README.md)
