# Steam Controller on a Nintendo Switch 2

Firmware for a small USB board that lets you play a Nintendo Switch 2 wirelessly with Valve's Steam
Controller of 2026. The board sits in the dock, the controller's own Puck sits in the board.

[По-русски](README.ru.md)

The console sees either a **pair of Joy-Con 2**, with gyro, vibration and the right trackpad as a mouse,
or a **Switch Pro Controller**. Two buttons change between them. Everything else is set up on
[a page in the browser](https://raven632.github.io/steam-controller-switch2/).

**This is a beta by hobbyists.** Buttons, sticks, gyro, vibration and the mouse have been played on a real
Switch 2. The Pro Controller works well there. The pair of Joy-Con 2 has lasted one long game so far, see
below. The project has nothing to do with Valve, Nintendo or the makers of Joypad OS.

## What you need

- a Steam Controller of 2026 with its Puck (the controller of 2015 is a different one)
- a [Waveshare RP2350-USB-A](https://www.waveshare.com/wiki/RP2350-USB-A), no soldering
- a USB cable that carries data, from the board to the dock

## Install

1. Download [the firmware](https://github.com/Raven632/steam-controller-switch2/raw/main/firmware/steam-controller-switch2-beta3.uf2).
2. Connect the board to a PC. Hold BOOT, press RESET, let go of BOOT. A drive appears.
3. Copy the file to that drive. The board restarts by itself.

## Play

1. On the console: System Settings, Controllers & Accessories, switch on *Nintendo Switch Pro Controller
   Wired Communication*.
2. Put the Puck into the board and the board into the dock.
3. Switch the Steam Controller on and press a button.

The light on the board is blue when the console has both Joy-Con 2, and magenta as a Pro Controller.

Hold both buttons for a whole second:

| | |
|---|---|
| L4, then "..." | changes between Joy-Con 2 and Pro Controller |
| Steam and Y | switches the controller off. The Steam button switches it on again |

Coming from beta 2? Install beta 3 the same way, your settings stay. In beta 2 the pair of Joy-Con 2 could drop
out during a game. Beta 1 had more button combinations. They were easy to press by accident, so those switches
have moved to the settings page.

## Settings

Connect the board to a computer, with the Puck in it, and open
**[the settings page](https://raven632.github.io/steam-controller-switch2/)** in Chrome or Edge. There is nothing to install, and the page sends nothing
to the internet. The settings stay in the board.

![The settings page: back buttons, what the console sees, switches and tunes](docs/settings.png)

- **Back buttons.** Each one repeats a button of the console or resets the gyro.
- **Gyro reset.** Straight ahead is where the controller pointed when it was switched on. If the aim or the
  drawing on the page is turned aside, reset it. A short press brings the aim back to the center. Or hold the
  button, sit comfortably and let go: the aim stays where it was.
- **Gyro, vibration and right trackpad**, each on or off.
- **Tunes** for each mode, for switching off and for *Search for Controllers*.

It also shows live what you press, how you hold the controller and what the console gets out of it.

[Everything else: all buttons, the lights, what works where, building it yourself](https://github.com/Raven632/joypad-os/blob/steam-controller-switch2/docs/adapters/steam-controller-switch2.md)

## What does not work

- Waking the console. While it sleeps, the dock gives the board power but does not listen to it.
- With beta 2 the pair of Joy-Con 2 stopped in the middle of a game, and once after the console's own Joy-Con
  had been attached. Commands of the console could get lost, which beta 3 corrects, and one session of over 40
  minutes went without a drop-out. That is no proof yet. If it happens to you, press any button and wait five
  seconds: the pair should come back, which we could try at a PC only. If it does not, pull the board out and
  plug it in again. Please tell us in an issue.
- Changing modes, switching the controller off, the settings and the gyro reset have only been tried at a
  PC so far.

**Can Nintendo ban you for it?** We know of no such case, but nobody can promise it. The board leaves the console and
the games alone, but it passes for a controller made by Nintendo, and Nintendo's rules neither allow nor
forbid that in so many words. Online games may have rules of their own about adapters.

Tried it? Please open an issue and say what worked and what did not.

## Source and licence

The source is the branch [`steam-controller-switch2`](https://github.com/Raven632/joypad-os/tree/steam-controller-switch2)
of a fork of [Joypad OS](https://github.com/joypad-ai/joypad-os), Apache License 2.0. The file was built
with `JOYCON2_PAIR_SWAP` and `JOYCON2_PAIR_TUNES`. It also contains libraries with licences of their own,
all in [LICENSES.txt](firmware/LICENSES.txt). One of them, BTstack, may not be used commercially, so
please do not sell boards with this file.

Its SHA-256 is in [SHA256SUMS.txt](firmware/SHA256SUMS.txt).
