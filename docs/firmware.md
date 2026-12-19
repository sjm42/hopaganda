# Building and installing the firmware

This guide gets one relay and one display running from source on Linux. The detailed references are in each firmware
repository: [relay bring-up](https://github.com/sjm42/hopaganda-relay/blob/master/docs/bring-up.md) and
[display bring-up](https://github.com/sjm42/hopaganda-display/blob/master/docs/bring-up.md).

Back up the factory firmware first; see [hardware](hardware.md#before-the-first-flash-back-up-the-factory-firmware).

## 1. Tools

| Tool | Install |
|---|---|
| Rust | [rustup](https://rustup.rs/), with the stable toolchain for Linux tests |
| ESP Rust toolchain (`esp`, for Xtensa) | `cargo install espup && espup install`, then `. ~/export-esp.sh` in each shell |
| `ldproxy` | `cargo install ldproxy` |
| `espflash` 4.x | `cargo install espflash` |
| Git, Python 3 with `venv` and `pip` | From your distribution. The ESP-IDF build uses them. |

The first build downloads ESP-IDF v6.1.1 and its compilers into the checkout's `.embuild/` directory. This takes a
while, and needs a few GB of disk.

## 2. Get the sources

The firmware builds the shared libraries from sibling directories, so clone everything side by side:

```sh
mkdir hopaganda-src && cd hopaganda-src
for repo in hopaganda-proto hopaganda-render hopaganda-relay hopaganda-display; do
    git clone https://github.com/sjm42/$repo.git
done
```

## 3. Optional: your own logo

The Guest Wi-Fi template can show a logo in its top-left corner, above the heading, when **Show logo** is ticked. The
heading below it is left-aligned unless you choose center or right next to it. The logo is compiled into the relay
firmware. The relay draws the pictures, so the display needs nothing.

- Put a PNG at `hopaganda-render/branding/company-logo.png`, or point the `HOPAGANDA_LOGO` environment variable at
  one.
- It is turned into black and white at half brightness and placed in a white 256 × 64 pixel box, flush left and
  centred vertically. A logo up to that size is never scaled; only a larger one is reduced. A simple, high-contrast
  mark works best.
- `branding/` is ignored by Git, so a private logo stays out of the repositories.
- If `branding/` did not exist before, run `cargo clean -p hopaganda-render` once in `hopaganda-relay`. Then rebuild
  and flash the relay.

Without a logo the template simply leaves the space out.

## 4. Find the serial ports

Plug in one board at a time and look for the new entry:

```sh
ls -l /dev/serial/by-id/
```

| Board | Shows up as |
|---|---|
| Wio-LR2021 relay | `usb-Espressif_USB_JTAG_serial_debug_unit_…` → `/dev/ttyACM*` |
| reTerminal E1002 | `usb-1a86_USB_Serial-…` (CH340) → `/dev/ttyUSB*` |

The E1002's CH340 has no serial number, so two connected displays cannot be told apart. Connect one at a time.

## 5. Flash the relay

```sh
cd hopaganda-relay
export ESPFLASH_PORT=/dev/serial/by-id/…   # the relay
./flash          # builds the release image and writes bootloader, partition table and app
./monitor        # serial console; Ctrl+C to leave
```

On the console, look for `Hopaganda 1.0.0`, 16 MB flash, 8 MB PSRAM and `Axum HTTP server listening on port 80`.

**First setup:**
1. With no Wi-Fi saved, the relay opens an access point named `Hopaganda-<last six digits of its ID>`. The OLED shows
   the access point's password.
2. Join that access point and open `http://10.42.42.1/`.
3. **Set an admin token first**, then add your Wi-Fi network and, optionally, an NTP server.
4. The relay restarts into your network and shows its address on the OLED.
5. Open the **Content** tab, pick a template, press **Preview** to check it, then **Save message**.

## 6. Flash the display

```sh
cd ../hopaganda-display
export ESPFLASH_PORT=/dev/serial/by-id/…   # the display
E1002_FIRST_FLASH=1 ./flash   # first time only: also clears leftover vendor data
./monitor
```

Later flashes are just `./flash`, which keeps the display's settings, pairing and stored picture.

**Pair it:**
1. Press the **green** button. The display shows `CODE 123 456`.
2. On the relay's **Displays** tab, type the code.
3. After a short beep the display reads *Paired*, fetches the current content and refreshes the panel.

From then on it checks in by itself.

**Maintenance** gives the display Wi-Fi and its own web page, for settings and updates:
- Hold **left + middle** for 3 s to enter it.
- Without a saved network, the display opens a `Hopaganda-D-…` access point. Its password is shown on the panel.
- Open `http://10.42.42.1/` there, set an admin token, then add your Wi-Fi. The panel's **Join** and **Open** QR
  codes do both steps from a phone.
- Leave with the left button, from the web page, or wait for the idle timeout.
- **Enter maintenance** on the relay's Displays tab asks a display to enter it at its next check-in; press green on
  the display to check in now. While it is in maintenance the list links to its page.

Settings shared by all displays (Wi-Fi networks, admin token, check-in intervals and more) are set once on the relay
under **Settings → Display defaults** and reach each display at its next check-in. A display's own value for a
setting wins; its page marks which values follow the relay. A display named on the relay shows that name on its
page.

## 7. Updates over the network

Build an update image, then serve it from any machine on your network:

```sh
./make_ota_image                       # in either repository: writes firmware-relay.bin or firmware-disp.bin
                                       # (the display also writes firmware-disp.hgfw, for updates through the relay)
mkdir -p /tmp/ota && cp firmware-*.bin firmware-*.hgfw /tmp/ota/
cd /tmp/ota && python3 -m http.server 8000
```

- **Relay:** paste `http://<your machine>:8000/firmware-relay.bin` into its **Maintenance** tab.
- **Display:** enter maintenance, open its web page, and do the same with `firmware-disp.bin`.

Both restart into the new version on trial. If it fails its self-check, they return to the previous version.

**Displays through the relay**, without visiting them: on the relay's **Displays** tab, set the package URL to
`http://<your machine>:8000/firmware-disp.hgfw` and tick **Update displays to this firmware**. The relay downloads it
into memory (again after each restart) and offers it at check-ins. A display takes only a newer version. While developing, also
tick **Force**: each display then takes any build other than the one it runs, so you need not raise `version` in the
display's `Cargo.toml`. A display takes each build once and never one that failed its trial. Leave Force off in normal
use. The tab shows a progress bar per display, and the relay console logs each
transfer. A close-range bench update transferred 1.33 MB in 213 s and the new image confirmed at its first
check-in. [Hardware evidence](https://github.com/sjm42/hopaganda-display/blob/master/docs/hardware-e1002.md#observed-on-hardware)

**Update the relay first** when both change, so that a display never meets an older relay than itself. A display can
always be updated from maintenance, even when it cannot reach its relay.

## Checks for developers

Each repository's README and `AGENTS.md` list its checks. In short:

```sh
cargo fmt --check
cargo clippy -- -D warnings                                              # firmware, for the ESP32-S3
cargo +stable test --target "$(rustc +stable --print host-tuple)"       # firmware logic on Linux
cargo test --workspace --all-features                                    # hopaganda-proto and hopaganda-render
```
