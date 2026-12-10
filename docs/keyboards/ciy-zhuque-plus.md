# CIY Zhuque+

A budget hot-swap TKL from the 2015–2016 era, sold by CIY under the TeamWolf
line as the Zhuque (朱雀, "Vermilion Bird"); the `+` is the 87-key TKL revision.
It was one of the first cheap boards to put real hot-swap sockets on the PCB:
the stock Outemu switches pull out with the included tool, and Cherry/Gateron
3-pin plate-mount switches drop in without soldering. The same PCB family was
sold as the X05 / X02S / X06S boards; later units were rebranded Hcman. The
PCB silkscreen reads `AK-X05(NKRO)` (model, n-key rollover) and `BT128
VER:1.1` (board code, hardware revision), and the product name printed on the
board is "Arbiter Mechanical Gaming Keyboard".

SMK support has not started. This document collects what has been verified
against the live device (`258a:1006`), as the basis for the port. The board to
model it on is the ciy-x77: same vendor, same platform, and the only other
sh68f89 board in the tree.

## Specs

- MCU: [SH68F89](../platforms/sh68f89.md), physical package LQFP64 (16 leads
  per side). Top marking reads `BYK800` / `NC1W9` / `1544` — an OEM part /
  lot / date marking rather than the bare part number, so it not reading
  "SH68F89" is expected.
- Layout: TKL, ANSI 87, no numpad
- Matrix: not yet reverse-engineered; the geometry follows the no-numpad layout
- Backlight: fixed white/blue/green LED zones rather than per-key RGB. Era
  reports put green on the number row, white on the function row and
  modifiers, and blue on the alphas and navigation cluster. Pin mapping not
  yet determined.
- Settings store: the stock firmware writes settings into code flash, not an
  off-chip chip. The port plan is the on-chip EEPROM-like block through the
  `flash` nvm module (see [SH68F89](../platforms/sh68f89.md)).
- Wireless: None
- USB: `258a:1006`

## SMK Supported Features

- [ ] Key Scan
- [ ] Lock LEDs
- [ ] Settings persistence

The backlight is zone-based, so there is no per-key RGB matrix to map; how SMK
should drive the zones is an open design question for the port.

## Stock flash layout

64 KiB of flash: firmware `0x0000`–`0xEFFF` (61440 B), stock ISP bootloader
`0xF000`–`0xFFFF` (4096 B), page size 2048 (30 firmware pages, 2 bootloader
pages). Everything non-zero in the app region sits in `0x0000`–`0x8860` — code,
vectors and USB/HID descriptor data — plus the `0xE800` marker page described
below. The rest of the app region is zeros.

The app is a plain image: the reset vector at `0x0000` is `LJMP 0x74C9`, the
app's own code, not a jump into the bootloader, and ISP entry is app-mediated
(see below) rather than a boot-ROM fallthrough. This matters when flashing:
the `_boot_flash` layout precondition fails on this board, so the first SMK
bootloader has to go in over ICP as `<board>_<layout>_full.hex`, written with
the `_full_flash` target (see [bootloader](../bootloader.md)).

## Getting the stock dump

The stock bootloader allows ISP reads of its own region, so a complete stock
backup is possible over USB alone, with
[sinowisp](https://github.com/karstx/sinowisp):

```sh
sinowisp read --format bin -s full -p sh68f89 --vendor_id 0x258a --product_id 0x1006 \
    --firmware_size 61440 --bootloader_size 4096 --page_size 2048 ciy-zhuque-plus_stock_full.bin
```

Drop `-s full` and `--bootloader_size` to read the firmware section alone. PID
`0x1006` is not in sinowisp's device list, so pass the platform manually. A
copy of the captured dump is kept on the `stock-dumps` branch rather than in
the source tree; regenerate it with the command above if it is ever lost — it
is the way back to stock without a programmer.

On Linux, a udev rule avoids sudo for sinowisp:

```
# SinoWealth ISP keyboard: app (258a:1006) + ISP bootloader (0603:1020/1021)
SUBSYSTEM=="usb", ATTRS{idVendor}=="258a", ATTRS{idProduct}=="1006", MODE="0666"
SUBSYSTEM=="usb", ATTRS{idVendor}=="0603", ATTRS{idProduct}=="1020|1021", MODE="0666"
```

## ISP on this board

Entry is app-mediated: a SetFeature report `[05][75][00×4]` to app interface 1,
after which the device re-enumerates as `0603:1020`. Commands are report 5,
six bytes: enable `0x55`, init_read `0x52`, init_write `0x57`, erase `0x45`,
reboot `0x5a`. Page transfers are report 6, 2050 bytes: read `0x72`, write
`0x77`, with the page address in report bytes 2–3, LE16.

There is no wire scramble on this board's stock bootloader — unlike the
ciy-x77's +0x5E page offset.

## The 0xE800 marker page

The stock bootloader rewrites a small fixed marker at `0xE800`–`0xE80F` on
every ISP-mode entry. It is scratch space, not settings or calibration, and
the app firmware never references the range. Under SMK it sits inside the app
region and stays erased; ignore `0xE800`–`0xE80F` when comparing dumps.

## ICP: needed only for the first SMK bootloader install

The stock bootloader refuses writes to its own region (0xF000+), and SMK's does
too (`src/boot/isp.c`: `if (addr >= BOOT_BASE) return;`), so USB/ISP can only
reach the app region and the first SMK bootloader must go in over ICP. The
safety net is the stock dump above: because the stock bootloader allows ISP
reads of its own region, the way back exists without any ICP work.

Install options (see [bootloader](../bootloader.md) and the README):

- Arduino Nano or Leonardo +
  [sinodude-serial](https://github.com/karstx/sinodude/tree/main/firmware)
  wired to the board: `meson configure build -Dicp_port=/dev/ttyUSB0`, then
  build `<board>_<layout>_full_flash`. Needs `icp_part: 'sh68f89'` in the
  board's meson.build (same as ciy-x77) and `sinodude` on PATH.
- SinoLink dongle: `-Dicp_programmer=sinolink`.
- ProWriter + SinoLink with `<board>_<layout>_full.hex`.

### Hookup hardware

Whichever Arduino drives the ICP, the connection to the board is the same six
wires: TDI, TDO, TMS, TCK, GND and switched target VCC — exactly the six-pin
ICP interface of the SH88F89/SH88F6162 (datasheet §8.3.2). Three things worth
knowing:

- **No level shifting.** The 328P and the 32U4 are both 5 V TTL parts, the
  same level the target ICP runs at, so the signals connect straight through.
  It is not a voltage problem.
- **Target power is switched by the programmer.** Entering ICP mode is a
  power-cycle under the programmer's control, so target VCC comes from the
  programmer's 5 V through a P-MOSFET (IRF9540/IRFU9024 class) with a 10 k
  gate pull-up; the circuit, the wiring diagrams and the ICP entry sequence
  are in the [sinodude firmware
  README](https://github.com/karstx/sinodude/tree/main/firmware). Never power
  the board from USB while the programmer is connected, and check the board's
  supply rating against the datasheet first.
- **The Leonardo's host link needs no extra hardware.** It has no
  UART-to-USB bridge, so sinodude-serial implements it as USB CDC
  (`/dev/ttyACM0`, used with `sinodude --port` like any other port). Its ICP
  pins differ from the Nano's because PD5 is not bonded out; the pin map is
  in the same README.

### ICP pins on the MCU

The four ICP signals live on port 2 and take the pins over when the
programmer drives the entry waveform; their default function is plain P2 I/O
(datasheet Table 8.30). They are also multiplexed with the on-chip op-amp
inputs (Table 8.30, priority 2). Package pin numbers depend on the
variant — the datasheet's ordering codes are SH88F6162S/064SR (LQFP64) and
SH88F6162U/048UR (TQFP48). This board is LQFP64 (16 leads per side), so use
the LQFP64 column:

| ICP signal             | MCU pin | LQFP64 pin | TQFP48 pin |
|------------------------|---------|------------|------------|
| TCK — clock            | P2.1    | 24         | 19         |
| TDI — data to target   | P2.2    | 25         | 20         |
| TMS — mode select      | P2.3    | 26         | 21         |
| TDO — data from target | P2.4    | 27         | 22         |
| GND                    | —       | 20         | 16         |
| VDD                    | —       | 21         | 17         |
| VDDR — leave unconnected | —     | 22         | 18         |

VDDR is the 3.3 V regulator output that feeds the USB module (datasheet §4
pin description); it is not part of the ICP interface.

The pin data is from the SH88F6161/SH88F6162 datasheet V2.2 (§4–5, Table
8.30, §12) — the same revision the platform doc cites for the register map,
kept in this repo at
[datasheets/SH88F6162_V2.2.pdf](../datasheets/SH88F6162_V2.2.pdf). A Chinese
V1.0 copy agrees on the pin assignments; the two revisions differ only in the
§8.3.2 jumper list (V2.2: five jumpers, GND common; V1.0: six including GND),
and the bring-up rules below follow V2.2.

### Bringing the board up for ICP

The datasheet (§8.3.2) says the programming timing is sensitive: five
jumpers — VDD and the four signal lines, GND left common — isolate the
programming pins from the application circuit while programming. On this
board that
means two rules: power the board only from the programmer's switched VCC
(never USB at the same time), and before wiring, check what the P2.1–P2.4
traces go to on the PCB — if the matrix or the backlight zones drive them,
that circuitry loads the ICP lines. Which functions own P2.1–P2.4 here is
part of the matrix reverse-engineering in the plan below.

```mermaid
flowchart TD
    PRG["Arduino programmer (sinodude-serial)"]
    RAIL["Board 5V rail"]
    subgraph PCB ["Zhuque+ PCB"]
        PADS["P2.1-P2.4, VCC, GND test points (locations TBD)"]
        MCU["SH68F89"]
    end
    PRG -->|"TDI, TMS, TCK, TDO — 5 V TTL"| PADS
    PRG -->|"GND"| PADS
    PRG -->|"POWER, switched via P-MOSFET stage"| RAIL
    PADS --> MCU
    RAIL --> MCU
```

### Bench hookup

The MCU is LQFP64 — 16 leads per side, counted on the board — so the LQFP64
pin numbers above are the ones to reach.

On the chip, pin 1 is the dot at the bottom-left corner and numbering runs
counter-clockwise, so the ICP group sits on the right edge at mid-height,
with the power pins just below the four signals. Reach the pins by soldering
thin wire to the gull-wing leads, or by following a trace to a via; grabber
clips bridge neighbouring pins too easily. That is six wires to the
programmer, plus the gate line for the power stage (the Leonardo pin map is
in the sinodude firmware README).

Before first power-on, meter-check for a VDD-GND short and bridged pins, and
repeat the isolation check above on whatever the P2.1–P2.4 traces touch.
What is still open is where those six points physically land on this PCB.
Afterwards `sinowisp write` updates the app over USB like before, and the
SMK bootloader adds the boot-chord ISP entry.

## Board support plan

1. Model on ciy-x77 ([docs](ciy-x77.md)): same vendor and platform. New board
   dir `ciy-zhuque-plus`: VID `0x258a`, PID `0x1006`, `platform: sh68f89`,
   `icp_part: 'sh68f89'`; pick a boot chord.
2. Reverse-engineer matrix scan, LED/zones, main loop and USB handling from
   the stock dump. Byte-pattern scans give false positives in 8051 code
   (operands look like opcodes), so confirm hits by disassembling; dense
   regions can lose disassembler sync, fall back to raw bytes.
3. NVM: the on-chip EEPROM-like block through the `flash` nvm module. The
   stock settings path writes code flash, and ciy-x77's external 24Cxx does
   not apply here.
4. Test the full ISP round-trip on the stock bootloader (`sinowisp write` a
   benign image, read back, diff) before any ICP work.