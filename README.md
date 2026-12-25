# Steam Controller on a Nintendo Switch 2

Firmware for a small USB board that lets you play a Nintendo Switch 2 wirelessly with Valve's Steam
Controller of 2026. The board sits in the dock, the controller's own Puck sits in the board.

[По-русски](README.ru.md)

The console sees either a **pair of Joy-Con 2**, with gyro, vibration and the right trackpad as a mouse,
or a **Switch Pro Controller**. Two buttons change between them.

**This is a beta by hobbyists.** Buttons, sticks, gyro, vibration and the mouse have been played on a real
Switch 2 with earlier builds. This very file has been checked at a PC and not on a console yet. The
project has nothing to do with Valve, Nintendo or the makers of Joypad OS.

## What you need

- a Steam Controller of 2026 with its Puck (the controller of 2015 is a different one)
- a [Waveshare RP2350-USB-A](https://www.waveshare.com/wiki/RP2350-USB-A), no soldering
- a USB cable that carries data, from the board to the dock

## Install

1. Download [the firmware](https://github.com/Raven632/steam-controller-switch2/raw/main/firmware/steam-controller-switch2-beta1.uf2).
2. Connect the board to a PC. Hold BOOT, press RESET, let go of BOOT. A drive appears.
3. Copy the file to that drive. The board restarts by itself.

## Play

1. On the console: System Settings, Controllers & Accessories, switch on *Nintendo Switch Pro Controller
   Wired Communication*.
2. Put the Puck into the board and the board into the dock.
3. Switch the Steam Controller on and press a button.

The light on the board is blue when the console has both Joy-Con 2, and magenta as a Pro Controller.

| Hold | and press | |
|---|---|---|
| L4 | "..." | Joy-Con 2 or Pro Controller |
| R4 | "..." | gyro off and on |
| L5 | "..." | vibration off and on |
| R5 | "..." | right trackpad off and on |
| Steam | Y | switches the controller off |

[Everything else: all buttons, the lights, what works where, building it yourself](https://github.com/Raven632/joypad-os/blob/steam-controller-switch2/docs/adapters/steam-controller-switch2.md)

## What does not work

- Waking the console: not as a Pro Controller, and not known yet as a pair.
- Changing modes and switching the controller off have only been tried at a PC so far.

Tried it? Please open an issue and say what worked and what did not.

## Source and licence

The source is the branch [`steam-controller-switch2`](https://github.com/Raven632/joypad-os/tree/steam-controller-switch2)
of a fork of [Joypad OS](https://github.com/joypad-ai/joypad-os), Apache License 2.0. The file was built
with `JOYCON2_PAIR_SWAP` and `JOYCON2_PAIR_TUNES`. It also contains libraries with licences of their own,
all in [LICENSES.txt](firmware/LICENSES.txt). One of them, BTstack, may not be used commercially, so
please do not sell boards with this file.

Its SHA-256 is in [SHA256SUMS.txt](firmware/SHA256SUMS.txt).
