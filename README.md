# BragiEQ

A system-wide EQ for Windows. It EQs everything your PC plays (games, music, video) through [Equalizer APO](https://sourceforge.net/projects/equalizerapo/), so it adds no latency, and the EQ keeps working when BragiEQ is closed.

- **Four EQs that add up:**
  - Parametric: drag points on the graph, mouse wheel for width.
  - Graphic: 10 or 32 faders.
  - AutoEq: corrections for about 8,800 headphones.
  - Crossfeed: for headphones.
- **Gain** with a clip warning, and a power button to compare with the original sound.
- **Setups per output:** headphones and speakers each keep their own. BragiEQ follows the output Windows uses. Changes are saved by themselves.
- **Background mode:** can run in the tray only, without a taskbar icon.

This repo only holds the downloads.

## Download

**[Latest release](../../releases/latest)**: download `BragiEQ-<version>-win-x64.zip`, unzip it, and run `BragiEQ.exe`. Nothing else to install: it runs on Windows 10 and 11, 64-bit.

## Updating from BellaEQ

BragiEQ is the new name of BellaEQ. Download it, run `BragiEQ.exe`, then delete `BellaEQ.exe`. Your setups and Equalizer APO settings move over by themselves.

## Setup (once)

1. Install [Equalizer APO](https://sourceforge.net/projects/equalizerapo/). At the end of its install, the Configurator asks which devices to use: tick your headphones or speakers, then restart the PC.
2. Start `BragiEQ.exe`. It isn't signed, so Windows may say "Windows protected your PC": click **More info**, then **Run anyway**.
3. Click **Turn on** in the orange banner. Your own Equalizer APO `config.txt` is saved first, and **⋯ → Restore my old Equalizer APO config** puts it back.

Players in "exclusive mode" (an option in Tidal, foobar2000, …) bypass Windows' audio, so no EQ reaches them.

## Uninstall

**⋯ → Restore my old Equalizer APO config**, then delete `BragiEQ.exe`. The settings are in `%APPDATA%\BragiEQ`.
