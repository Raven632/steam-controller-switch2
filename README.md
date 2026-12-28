# Steam Controller on Nintendo Switch 2

Play your Switch 2 with Valve's new Steam Controller, wirelessly from the couch. A small USB board at the
dock translates: you hold a Steam Controller, the console sees two ordinary Joy-Con 2.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/hero-dark.svg">
  <img src="docs/hero-light.svg" alt="The Steam Controller talks to its Puck by radio, the Puck sits in the board, a cable leads from the board to the dock, and the Switch 2 sees two Joy-Con 2">
</picture>

<p align="center">
  <b><a href="https://github.com/Raven632/steam-controller-switch2/raw/main/firmware/steam-controller-switch2-beta3.uf2">Download beta 3</a></b>
  &nbsp;·&nbsp; <a href="#install">How to install</a>
  &nbsp;·&nbsp; <a href="https://raven632.github.io/steam-controller-switch2/">Settings page</a>
  &nbsp;·&nbsp; <a href="README.ru.md">По-русски</a>
</p>

## What it does

- **Buttons, sticks, gyro and vibration.** Everything you need to play works right away.
- **A mouse.** The right trackpad moves the pointer like the mouse of a Joy-Con 2: in menus, in the shop and in
  games that support it. In Pro Controller mode it turns the camera.
- **Two modes.** The console sees a pair of Joy-Con 2 or a Switch Pro Controller. You switch on the controller itself.
- **Back buttons.** Give each of them any button of the console, or a gyro reset.
- **Tunes.** The controller plays a short one when it is ready, and warns you when the battery runs low.

## What you need

- **A Steam Controller of 2026** and the Puck from its box. The one from 2015 will not work.
- **A [Waveshare RP2350-USB-A](https://www.waveshare.com/wiki/RP2350-USB-A) board.** No soldering.
- **A USB cable from the board to the dock.** It has to carry data, not only power.

## Install

1. [Download the firmware](https://github.com/Raven632/steam-controller-switch2/raw/main/firmware/steam-controller-switch2-beta3.uf2).
2. Connect the board to a computer. Hold its BOOT button, press RESET, then let go of BOOT. A new drive appears.
3. Drag the file onto that drive. The board restarts by itself, and you are done.

Coming from an older version? Do the same, your settings stay.

## Your first game

1. On the console open System Settings, then Controllers & Accessories, and switch on *Nintendo Switch Pro
   Controller Wired Communication*. You only do this once.
2. Put the Puck into the board and connect the board to the dock.
3. Switch the controller on with the Steam button and press something. The light on the board turns blue, and
   you can play.

Buttons go **by their place**, not by their letter: the lower one says A on the Steam Controller and is B for the
console, just like on its own controllers. The Steam button is Home, and "..." takes a screenshot.

There are two combinations, and you hold both for a whole second:

| Hold | What happens |
|---|---|
| **L4**, then **...** | changes the mode: Joy-Con 2 or Pro Controller |
| **Steam** and **Y** | switches the controller off. The Steam button switches it on again |

### What the light on the board tells you

| Color | Meaning |
|---|---|
| blue | the console sees both Joy-Con 2 |
| green | the right trackpad works as a mouse |
| magenta | Pro Controller mode |
| cyan | the board waits for the console, or the console sleeps |
| white | the console has stopped answering, press any button |
| any color, slowly pulsing | the controller is off, press Steam |

## Make it yours

Connect the board to a computer, with the Puck in it, and open
**[the settings page](https://raven632.github.io/steam-controller-switch2/)** in Chrome or Edge. There is nothing to install.
The page only talks to the board and sends nothing to the internet, and your settings are kept in the board.

<p align="center"><img src="docs/settings.png" width="720" alt="The settings page: back buttons, what the console sees, switches and tunes"></p>

Choose what the back buttons do, switch off gyro, vibration or the right trackpad, and pick the tunes. The drawing
follows live what you press and how you hold the controller.

**Is your aim off to the side?** Put a gyro reset on one of the back buttons. A short press brings the aim back to
the center. Or hold the button while you find a better way to sit, and the aim stays where it was.

## If something does not work

| Problem | Try this |
|---|---|
| The console does not see the controller | Check that Wired Communication is on and that the cable carries data |
| The light stays dark | Use another port of the dock |
| The Joy-Con 2 drop out during a game | Press any button and wait five seconds. No luck? Pull the board out and plug it in again |
| No drive appears | Take out the Puck and the cable, hold BOOT and keep holding it while you connect the board. Or try another cable |

Still stuck? [Open an issue](https://github.com/Raven632/steam-controller-switch2/issues), and I will try to help.

## What is not there yet

This is a beta, made in spare time.

- **The controller cannot wake the console.** While it sleeps, the dock gives the board power but does not listen to it.
- **The pair of Joy-Con 2 has one long game behind it.** In beta 2 it could drop out during a game. Beta 3 corrects
  that and lasted over 40 minutes without a drop-out, but one game is too little for a promise.
- **Some things have only been tried at a computer:** changing the mode, switching off, the settings page and the
  gyro reset.

**Can Nintendo ban you for it?** I know of no such case, but I cannot promise anything. The board changes neither the
console nor the games, but it passes for a controller made by Nintendo, and Nintendo's rules neither allow nor
forbid that in so many words. Online games may have rules of their own about adapters.

Tried it? [Tell me](https://github.com/Raven632/steam-controller-switch2/issues) what worked and what did not. It really helps.

## For the curious

- [The detailed guide](https://github.com/Raven632/joypad-os/blob/steam-controller-switch2/docs/adapters/steam-controller-switch2.md):
  how it works, all buttons and lights, and how to build it yourself.
- [The source code](https://github.com/Raven632/joypad-os/tree/steam-controller-switch2). It stands on
  [Joypad OS](https://github.com/joypad-ai/joypad-os), with thanks to its authors. Apache License 2.0.
- [The checksum of the file](firmware/SHA256SUMS.txt) and [the licences of the libraries](firmware/LICENSES.txt). One
  of them, BTstack, may not be used commercially, so please do not sell boards with this firmware.

This project has nothing to do with Valve, Nintendo or the makers of Joypad OS.
