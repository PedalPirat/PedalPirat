# PedalPirat

Open smart bike platform: CAN FD along the frame, ANT+ and Bluetooth, GNSS, turn signals, brake light and electronic shifting in one system.

![The whole bike with all modules and cables](images/bike.jpg)

**Status:** the electronics of this revision are designed from scratch: 11 of the 13 boards are routed, the housings are drawn and everything is fitted into a 3D model of a real touring bike. Nothing of this revision has been ordered or built yet, and its firmware is not written. All pictures on this page are renderings.

## Vision

Build the ultimate smart bike by replacing closed ecosystems with an open, modular platform that:

- Supplies everything from one central battery, later charged by a hub dynamo (Forumslader)
- Mixes vendors freely (Shimano levers with SRAM AXS? Yes.)
- Adds safety features: turn signals, brake light, radar, AI cameras
- Automates shifting (Rohloff E-14, Di2, SRAM AXS)
- Fuses sensor data and logs everything
- Heats the handlebar tape, because why not

## What sits where

![The bike with labels: encoders, turn signals, electronics box, headlight, cable, crank sensor, dropper post, rear board, CAN junction, Rohloff E-14](images/bike-parts.jpg)

## Cockpit

![The handlebar with labels: encoders, phone, controllers, joystick, turn signal, Mecha Comet, GNSS, sensors, shift lever, electronics box](images/cockpit-parts.jpg)

![Cockpit seen by the rider](images/cockpit.jpg)

Left the phone, right the [Mecha Comet](https://mecha.so/comet), a Linux handheld that becomes the bike computer. The electronics box hangs below them, between the bars.

![Left and right handlebar controller](images/controllers.jpg)

Two handlebar controllers (shown side by side), each with its own MCU, a 0.85" display, five keys, a haptic motor and two brake inputs. The left one has a joystick, the right one reads the shift lever.

| Turn signal in the grip end | Crank angle sensor | CAN junction |
|---|---|---|
| ![Round turn signal](images/turn-signal.jpg) | ![Coil ring at the bottom bracket](images/crank-sensor.jpg) | ![Open junction box](images/can-junction.jpg) |
| 20 addressable LEDs around one button, sealed with a clear cap | Inductive: a PCB coil ring around the bottom bracket, a metal target on the crank. The picture shows the first draft; it is being redrawn for the Renesas RAA2P3500 | One cable in, branches to the rear, the crank and the dropper post |

## Boards

![All boards at the same scale](images/boards.jpg)

| Board | Main parts | Job |
|---|---|---|
| `dk-main`, `dk-plugs` | Nordic nRF54LM20 DK, TI TCAN4550, TPS2121, ST STUSB4500 | Central unit: ANT+, Bluetooth, CAN FD, 12 V from a USB-C power bank, headlight switch, bell |
| `pp-comet` | u-blox MAX-F10S (L1/L5), Bosch BHI385, Nordic nRF54LM20 module, NXP TJA1052i | Module for the Mecha Comet: position, motion and air sensors, isolated CAN. Placed, not routed yet |
| `pp-control` (2x) | ST STM32G0B1, NXP TJA1044, TI DRV2605L, Vishay VEML7700 | Handlebar controller |
| `pp-joystick`, `pp-encoder` (2x), `pp-junction` (2x) | Semtech SX1509B | Joystick pod, rotary encoder in the bar ends |
| `pp-lights` (2x) | Addressable LEDs | Turn signal and front light in the grip ends |
| `pp-crank`, `pp-coil` | ST STM32G0B1, Renesas RAA2P3500 | Crank angle and cadence, so that the hub shifts at the right moment. `pp-coil` is being redrawn |
| `pp-rear` | ST STM32G0B1 with two CAN controllers | Turn signals, brake light, radar, wheel speed, Rohloff E-14 |
| `pp-split`, `pp-dropper` | TI buck converter | CAN junction, supply for a RockShox Reverb AXS |

![Module for the Mecha Comet with GNSS receiver and antenna](images/comet-module.jpg)

The Comet module: GNSS antenna and receiver on the left, the socket for the Bosch sensor board in the middle, the Nordic radio module at the bottom right.

## System architecture

```mermaid
graph TD
    PB[USB-C power bank<br/>12 V 3 A] --> HUB
    FL[Forumslader, hub dynamo<br/>later] -.-> HUB

    subgraph Handlebar
        HUB[Central unit<br/>nRF54LM20 DK + dk-main + dk-plugs]
        COMET[Mecha Comet<br/>Linux bike computer]
        PPC[pp-comet<br/>GNSS, motion, air]
        CL[Left controller<br/>display, keys, joystick]
        CR[Right controller<br/>display, keys, shift lever]
        LIGHT[Headlight]
    end

    HUB <-->|USB| COMET
    COMET --- PPC
    HUB <-->|CAN FD| PPC
    HUB <-->|CAN FD + 12 V| CL
    HUB <-->|CAN FD + 12 V| CR
    HUB --> LIGHT
    CL --- EL[Encoder + turn signal left]
    CR --- ER[Encoder + turn signal right]

    HUB <-->|CAN FD + 12 V| SPLIT[pp-split]
    SPLIT --- CRANK[pp-crank + pp-coil<br/>crank angle]
    SPLIT --- DROP[pp-dropper<br/>12 V for the Reverb AXS]
    SPLIT --- REAR[pp-rear<br/>lights, radar, wheel speed]
    SPLIT --- E14[Rohloff E-14]

    HUB -.->|ANT+| ANT[Power meter, heart rate,<br/>radar, tire pressure, shifters]
    HUB -.->|Bluetooth| PHONE[Phone app, sensors]
```

CAN FD runs at 500 kbit/s and 2 Mbit/s. One 6-wire cable carries 12 V, ground and CAN; every CAN plug on the central unit has its own fuse.

## Software

- **RTOS:** Zephyr with the nRF Connect SDK and sdk-ant
- **Bike computer:** fork of [pizero_bikecomputer](https://github.com/hishizuka/pizero_bikecomputer) on the Mecha Comet
- **PCB:** KiCad 10

## Repositories

| Repository | Content |
|---|---|
| [pp-shift-bridge](https://github.com/PedalPirat/pp-shift-bridge) | Standalone bridge from ANT+ shifters to Rohloff E-14 and Pinion Smart.Shift |
| [pp-Mecha_bikecomputer](https://github.com/PedalPirat/pp-Mecha_bikecomputer) | Bike computer for the Mecha Comet |
| [Forumslader-Companion](https://github.com/PedalPirat/Forumslader-Companion) | Garmin Connect IQ app for the Forumslader (fork) |
| [openant](https://github.com/PedalPirat/openant) | Python ANT+ library for tests (fork) |
| [comet-Navigator](https://github.com/PedalPirat/comet-Navigator), [Spyglas](https://github.com/PedalPirat/Spyglas), [Cog-HandleWarmer](https://github.com/PedalPirat/Cog-HandleWarmer) | Earlier ideas: Comet extension, AI cameras, heated bar tape |

Hardware, firmware, CAN, Bluetooth and ANT+ specifications and the phone app are in repositories that are not public yet.

## Roadmap

| Phase | Focus | Status |
|---|---|---|
| 1 | Electronics, housings and cables of the whole bike | In progress |
| 2 | First boards, CAN backbone, turn signals, ANT+ | Next |
| 3 | GNSS, motion sensor, bike computer, crank angle | Planned |
| 4 | Rohloff shifting, SRAM AXS, dropper post, automatic shifting | Planned |
| 5 | AI camera, heated grips | Later |

## More

- Working drawing with all modules: [ppHWNew.drawio](ppHWNew.drawio) (open with [draw.io](https://app.diagrams.net)); the [first concept](PedalPiratController.drawio.png) as a picture
- Background: [ANT+](https://www.thisisant.com), [CAN](https://www.csselectronics.com/pages/can-bus-simple-intro-tutorial), [Zephyr](https://github.com/zephyrproject-rtos/zephyr)
- Questions or ideas: open an [issue](https://github.com/PedalPirat/PedalPirat/issues)

## License

To be decided.
