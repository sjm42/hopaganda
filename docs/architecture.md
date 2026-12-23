# Architecture and deployment options

This is the overview. The authoritative design lives in
[hopaganda-proto/docs](https://github.com/sjm42/hopaganda-proto/tree/master/docs).

## The pieces

| Piece | Hardware | Job |
|---|---|---|
| **Relay** | Seeed Wio-LR2021 Dev Kit (ESP32-S3), always powered | Keeps the current content, draws pictures, serves the web page, waits for displays over BLE |
| **Display** | Seeed reTerminal E1002, 7.3" six-colour e-paper, battery | Sleeps on battery, checks in with its relay on a timer, stores and shows the picture |
| **Politburo** (optional) | A Debian host with an MQTT broker | Central management of many relays |

The relay does the heavy work, so displays stay simple and sleep most of the time:
- It turns text into pixels with the same renderer that produces previews on Linux.
- Only the finished, compressed picture crosses Bluetooth. A picture is typically 3–6 KB.
- Each display stores its picture in flash, so it can redraw it without the relay.

```mermaid
flowchart TB
    subgraph relay["Relay (Wio-LR2021)"]
        web["Web page + REST API"] --> store[("Content in flash")]
        mqtt["MQTT client (optional)"] --> store
        store --> render["Renderer<br/>(text → pixels → zlib)"]
        render --> ble["BLE peripheral"]
        oled["OLED: status"]
    end
    subgraph display["Display (reTerminal E1002)"]
        central["BLE central"] --> frames[("Two frame slots in flash")]
        frames --> panel["E-paper panel"]
        maint["Maintenance Wi-Fi + web page"]
    end
    ble <-. "encrypted, display-initiated" .-> central
```

## Deployment options

### Standalone: one relay, a few displays

```mermaid
flowchart LR
    admin(["Browser on the office network"]) --> relay["Relay"]
    script(["Script or home automation<br/>(REST or MQTT, optional)"]) -.-> relay
    ntp(["NTP server"]) -.-> relay
    relay -. BLE .-> d1["Display"] & d2["Display"] & d3["Display"]
```

- The relay joins your Wi-Fi as a client. For the first setup it opens its own access point.
- You edit content in its web page, or send it with `curl` or MQTT.
- Displays only ever talk BLE to their relay. They use Wi-Fi only in maintenance, when you ask for it with a button
  combination.
- The relay knows the time from NTP and hands it to displays at every check-in. Displays on maintenance Wi-Fi also use
  NTP directly.
- One relay is designed for up to 64 displays, typically about a dozen. Larger numbers are not yet measured.

### Managed: many relays, central control

```mermaid
flowchart LR
    integ(["Integrations<br/>e.g. nightly password rotation"]) --> pb["Politburo"]
    pb --> broker[("MQTT broker")]
    broker --> r1["Relay, site A"] & r2["Relay, site B"]
    r1 -. BLE .-> a1["Displays"]
    r2 -. BLE .-> b1["Displays"]
```

- Politburo publishes one default per relay through MQTT. All signs paired with that relay inherit its default.
- Relays connect outbound to the broker and to the device HTTPS service. HTTPS handles enrollment and automatic
  backup uploads. The broker carries managed content, settings and status.
- A managed relay that loses central connectivity serves its last cached settings and content. The green button
  still asks the relay to check in immediately. Managed edits and approvals remain central.
- The despot can review missing signs, delivery and firmware versions by site. Relay backups can be kept centrally
  for retrieval. The relay's own admin page performs the restore.
- [How it works, in diagrams](https://github.com/sjm42/hopaganda-politburo/blob/master/docs/flows.md) shows enrollment,
  pairing, firmware updates and backups step by step.

### Remote sites over LoRa

The Wio-LR2021 also has a LoRa radio. With it one relay, the bridge, serves up to 8 remote relays that have no network.
Content, settings, display approvals and backups travel over LoRa, encrypted, but never pictures or firmware. The two
relays are paired with a six-digit code. LoRa is off by default and needs a LoRa antenna on each relay.

## What happens when content changes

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
    D->>R: Hello: revision 7 is on the panel
```

1. You save a message. The relay validates it, gives it a new revision number and stores it before answering.
   Saving the same thing again changes nothing.
2. The next display to wake says `Hello`. The relay answers `Welcome` and includes the current time.
3. The display asks `Sync`. If its picture is already current, the relay says so and the display goes back to sleep:
   the whole visit takes under a second.
4. Otherwise the relay renders the picture if needed and offers it. The display fetches it in chunks, checks its
   SHA-256 fingerprint and stores it in its spare frame slot.
5. The display disconnects, then refreshes the panel, which takes about 30 s. Then it checks in once more to report
   which revision is actually on the glass. The relay's Displays tab shows that, so you see real delivery, not just
   "sent".

## Security in short

- **Pairing.** Pairing needs physical presence: the code appears only on the display's own panel. After pairing,
  the relay accepts only bonded displays, and the link is encrypted.
- **Admin access.** The web interfaces of the relay and of displays in maintenance are protected by an admin
  token, over plain HTTP. Use them on a trusted network.
- **Firmware updates.** Updates come from Politburo over HTTPS, over HTTP from a URL that you give, or, for displays,
  from their bound relay over the encrypted BLE link. Images are checked, but not signed.
- **Backups.** A relay backup contains secrets: the guest Wi-Fi password, the Wi-Fi networks it gives displays and
  the BLE bond keys of its displays. Store it privately. Restored on a replacement board, it takes over the old
  relay's identity, so displays carry on without pairing again.

## Updating firmware

- **Managed relays and displays:** upload the files to Politburo and assign them. Relays fetch them from there.
- **Relay:** paste an image URL into its Maintenance tab.
- **Display:** put it in maintenance (hold left + middle for 3 s), then do the same on its own web page.
- **Rollback:** both keep the previous version. They roll back automatically if a new image fails its self-check
  after restart.
- **Display over BLE through the relay:** give the relay a URL to the display's firmware package and tick *Offer to
  displays*. The relay keeps the package in flash; each display takes it at a check-in, installs it, restarts without
  redrawing and confirms it by reaching the relay again.
  [Design and measurements](https://github.com/sjm42/hopaganda-proto/blob/master/development/display-ota.md)
