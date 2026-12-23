# Hardware

Hopaganda uses two off-the-shelf Seeed Studio boards. No soldering or extra parts are needed.

## Relay: Seeed Wio-LR2021 Dev Kit

[Product page](https://www.seeedstudio.com/Wio-LR2021-Dev-Kit-p-7040.html) ·
[Getting started wiki](https://wiki.seeedstudio.com/wio_lr2021_dev_kit_getting_started/) ·
[Factory firmware guide](https://wiki.seeedstudio.com/wio_lr2021_dev_kit_factory_firmware_user_guide/)

| | |
|---|---|
| Chip | ESP32-S3R8: dual-core 240 MHz, Wi-Fi and Bluetooth LE |
| Memory | 16 MB flash, 8 MB PSRAM |
| Used by Hopaganda | Wi-Fi, BLE, the 128 × 64 OLED for status, the USER button, the LED |
| Optional | The LR2021 LoRa radio, for remote sites. Off by default; turn it on only with a LoRa antenna attached. |
| Not used | The Media HAT with camera and audio |
| Power | USB-C, always on. The relay is the always-listening side of the BLE link. |
| Console | Native USB on the same USB-C port (`/dev/ttyACM*` on Linux) |

The kit comes with a Media HAT that Hopaganda does not need; you can leave it off. Keep the relay somewhere central:
BLE reaches through a wall or two, and every display must hear it.

## Display: Seeed reTerminal E1002

[Product page](https://www.seeedstudio.com/reTerminal-E1002-p-6533.html) ·
[Getting started wiki](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1002/) ·
[E10xx model comparison](https://wiki.seeedstudio.com/reterminal_e10xx_main_page/) ·
[reTerminal E Series brochure (PDF)](https://files.seeedstudio.com/wiki/reterminal_e10xx/res/reTerminal_E_Series_ePaper_Display.pdf)

| | |
|---|---|
| Chip | ESP32-S3 with 32 MB flash and 8 MB PSRAM |
| Panel | 7.3" E Ink Spectra 6, 800 × 480 |
| Colours | Six inks: white, black, red, yellow, blue, green. Every pixel is exactly one of them. Pixels cannot mix. Shades would need dithering, which Hopaganda does not use, so text stays crisp. |
| Refresh | Full refresh only, about 30 s, flashing throughout. Normal for this panel type. |
| Power | Built-in 2,000 mAh battery, charged over USB-C. An e-paper picture stays visible with no power at all. |
| Buttons | Left, middle and green (right). Plus a buzzer and an LED. |
| Console | USB-C through a CH340 serial bridge (`/dev/ttyUSB*` on Linux), 115200 baud |

### Later: reTerminal E1001

The monochrome sibling, the reTerminal E1001, is a possible later target. It has the same ESP32-S3 base, buttons and
battery, with a 7.5" black-and-white 800 × 480 panel that also supports grayscale and partial refresh. The renderer
already has mono and gray formats; a panel driver and its wake policy would be the work. **Not supported yet.**

[Product page](https://www.seeedstudio.com/reTerminal-E1001-p-6534.html) ·
[Getting started wiki](https://wiki.seeedstudio.com/getting_started_with_reterminal_e1001/) ·
[Datasheet (PDF)](https://files.seeedstudio.com/Bazaar/product_pdf/100073581.pdf)

### Buttons, in short

| Press | Does |
|---|---|
| Green | Check in with the relay now, or start pairing if unpaired |
| Green, hold 1.5 s | Redraw the stored picture |
| Middle | Diagnostics screen: versions, link, signal, time |
| Left + middle, hold 3 s | Maintenance: Wi-Fi and a web page, for updates and settings |
| Left + middle, hold 10 s, then green | Factory reset, which also forgets the relay |

## Before the first flash: back up the factory firmware

Flashing Hopaganda replaces the vendor firmware. Save a full image of each board first, outside any Git repository,
so it can be restored:

```sh
ls -l /dev/serial/by-id/
export ESPFLASH_PORT=/dev/serial/by-id/…        # the board you mean
espflash board-info --port "$ESPFLASH_PORT"     # check chip and flash size first
espflash read-flash --port "$ESPFLASH_PORT" --chip esp32s3 0x0 0x1000000 relay-factory.bin     # Wio-LR2021, 16 MB
espflash read-flash --port "$ESPFLASH_PORT" --chip esp32s3 0x0 0x2000000 display-factory.bin   # E1002, 32 MB
```

Reading the E1002's 32 MB takes about seven minutes. Keep the images private: they contain device-specific data.
Restore with `espflash write-bin 0x0 <file>`.

## Things that are good to know

- **Wi-Fi and BLE share one 2.4 GHz radio** on the ESP32-S3. The relay does both at once, and a busy web page can slow
  a check-in slightly.
- **Signal strength.** Each check-in records how well each side heard the other. Displays show it on their diagnostics
  screen, and the relay shows it in its console and Displays tab. As a rule of thumb, −60 dBm or better is strong
  and −80 dBm or worse is weak.
- **Battery life** has not been measured yet. Each check-in is about a second of radio. Each refresh is half a minute
  of panel power.
