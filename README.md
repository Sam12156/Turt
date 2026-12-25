<img src="assets/brand/turt-mark.svg" alt="" width="96" align="right">

# Turt

**Control your Turtle Beach headset on Windows and Linux, without Swarm II.**
A true parametric equaliser, a game and chat mix that needs no driver,
profiles that follow your games, and every setting the headset has, in one
quiet app.

[![Latest release](https://img.shields.io/github/v/release/lykosapps/Neap?label=release)](https://github.com/lykosapps/Neap/releases/latest)
[![Licence: GPL-3.0](https://img.shields.io/badge/licence-GPL--3.0-blue)](LICENSE)
![Windows and Linux](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-lightgrey)

Turt is a fork of [Neap](https://github.com/lykosapps/Neap) by lykosapps,
with a few additions of its own: a battery in the
notification area, automatic switching of Windows' sound devices, a frosted
glass mini panel with its own shortcut, and a Mode button that can skip
"off". Everything else is Neap's work, under the same licence.

**[Download the latest release](https://github.com/steeben/Turt/releases/latest)**
· Windows 10 version 2004 or later, 64-bit · Linux, 64-bit, on any desktop
with PulseAudio or PipeWire

![The Equaliser page in Parametric: the curve with nine bands, the headset's measured sound against a target, and the table of bands.](docs/screenshots/parametric.png)

> **Own another Turtle Beach headset? Help bring it to Turt and Neap.**
> The Stealth 600 Gen 3, 700 Gen 3, 500 and Atlas Air share the Stealth Pro II's
> platform. A ten-minute recording made in Turt is where support for them,
> and for other headsets that work with Swarm II, starts. Nothing else to install, and no technical
> knowledge needed. **[Here's how](docs/MAPPING.md).**

- **No Turtle Beach software.** No Swarm II in the background, no Waves
  driver, no admin rights, no reboot.
- **Windows and Linux,** the same app on both, Steam Deck included.
- **Private.** No account and no analytics. The only thing Turt sends
  anywhere is its update check, and you can turn that off.
- **Free and open source,** under the GPL.

## New from Neap 0.4 and 0.5

- **Atlas Air support,** on Windows and Linux.
- **Transparency on the Mode button, even with Turt closed.** On Windows,
  Turt can change the Stealth Pro II's own firmware so its Mode button steps
  through off, transparency and noise cancellation, and its light stays dark
  while it's disconnected. It backs up first, checks every change, and can
  put the factory firmware back.
- **A parametric equaliser for the Atlas Air,** the same one the Stealth
  Pro II has.
- **The mix on screen.** Turn the chat wheel in a game and a slim bar shows
  where the game and chat balance sits, without taking your mouse or
  keyboard.

The [changelog](CHANGELOG.md) has every release.

## What Turt adds to Neap

### The battery by the clock

The icon in the notification area can show the headset's battery: a battery
filled to the charge, the charge as a number, or a headset with either in its
corner. Choose it in **Settings → System tray icon**, or keep Turt's own icon.
It turns orange at 25% and red at 15%, the battery shows a bolt while
charging, and the headset styles show a faint, struck-through headset while
it's disconnected. Hovering over it still says the charge in words.

### Automatic device switch (Windows)

With **Automatic device switch** on, Windows makes the headset the default
speaker and microphone, for calls too, when it connects, and puts back the
devices used before when it's switched off or out of range. Settings can
name other devices to go back to instead. It's on by default.

### A frosted glass mini panel

A click on the icon by the clock opens the mini panel for mid-game: the mix,
and the controls chosen in **Settings → Controls in the mini panel**, from
microphone mute, noise control, Superhuman Hearing, spatial sound, the
equaliser preset and your profile.
In Turt it can be drawn as frosted glass, after the Frosty Glass taskbar
theme, with the desktop showing through it, blurred, under a tint. Settings
chooses between it and the standard look, and frosted glass is the default.
On Linux the glass is solid.

- **Its own shortcut.** Ctrl + Alt + M opens and closes it, by the clock on
  the screen whose taskbar holds it, and can be changed beside the mix's
  shortcuts.
- **It fades** up into place as it opens and away as it closes. With "Show
  animations in Windows" off, it appears and goes at once.
- **A theme of your choosing.** Settings can follow the system, or stay light
  or dark, and the mini panel follows it.

### Noise cancellation and transparency, without off

The headset's Mode button can step between noise cancellation and
transparency only, skipping off. Choose it on Controls. Like the usual
three-step cycle, it works while Turt is running.

## What it does

The screenshots below were taken in Neap, before the new name and logo.

### A game and chat mix, with nothing to install

Pick the apps that carry chat, such as Discord or Teams, and Turt turns them
against everything else. No virtual audio cable, driver or reboot, and it
works on the Xbox edition, where Swarm II's mix isn't officially supported.

![Home, with the headset's battery, the game and chat dial, and cards for the microphone, noise cancellation, the equaliser, Superhuman Hearing and spatial sound.](docs/screenshots/mix.png)

### Profiles that follow your games

### Transparency

Choose noise cancellation, transparency or off. The headset has no
transparency mode of its own; transparency is noise cancellation at zero,
which lets the room in. The Mode button steps through all three while Turt
is running, or between noise cancellation and transparency only.

![The Audio page, with noise cancellation on and how much of the room it blocks.](docs/screenshots/audio.png)

### An equaliser you can tune by ear

- **Parametric equaliser** for game audio: up to four adjustments, fitted to
  the headset's ten bands, with a plot of what you'll actually hear.
- **Test tone.** Find a frequency that stands out, then cut or boost it on
  the spot.
- **Try things freely.** Drag the points or use the keyboard, hold Compare
  to hear the headset flat, and undo any change.
- **Presets stored on the headset**, for game and microphone, so they also
  appear in the phone app and survive uninstalling everything.

![The parametric equaliser, with four adjustments and the test tone.](docs/screenshots/equaliser.png)

### Profiles for each game

Save your whole setup under a name, from noise cancellation to both equalisers.
Give a profile one or more games, and it comes on when one of them starts,
then goes back to your default when it closes. A call app such as Teams can
switch only while it's using the microphone, so its profile is on for calls.

![The Profiles page, with a default profile and a second profile for a game.](docs/screenshots/profiles.png)

### A mini panel for mid-game

See the headset's battery and whether the spare in the dock is charging,
set the brightness of both lights, and choose the audio format. The dock's
level is only reliable once the spare is full, so while it charges Turt says
so with a bolt instead of a number, and a battery just put in the headset
reads "Settling…" until its reading steadies.

![The mini panel, with the profile, the game and chat mix, tiles for the microphone, noise cancellation, spatial sound and Superhuman Hearing, and the equaliser preset.](docs/screenshots/mini.png)

### And the rest

- **The microphone follows the headset.** Muted by the boom arm or the mute
  button, it is muted on the PC too, and unmuted with it.
- **Louder than the headset's maximum.** A loudness boost on the Audio page
  raises the headset's own level, for when it is too quiet even at full
  volume.
- **Clear status.** Connected, no sound, off or out of range, each with
  what still works and the one thing to do.
- **Catches the wrong device.** When your system sends sound or the
  microphone somewhere the headset isn't listening, Turt names the right one.
- **Settings Swarm II's desktop app doesn't have:** wake on motion and voice
  prompt volume.
- **Every other setting** the headset has: microphone, noise gate,
  Superhuman Hearing, buttons and dial, lighting and power. On Windows
  also spatial sound and the audio format.
- **Runs from the notification area**, with the mix and chat wheel still
  working, and can start when you sign in. On a desktop with no
  notification area, such as GNOME without its extension, closing the
  window closes Turt.
- **Tells you when there's a newer version.** Turt asks GitHub once a day,
  and on Windows updating is one button in Settings; on Linux it opens the
  download page. It sends nothing from your computer or headset, only the
  request, which GitHub sees as any website does, and the check can be turned
  off.
- **Works from the keyboard and with screen readers**, in light, dark and
  high contrast themes.

## Feature map

What each headset gets, and where it works. **New** marks what arrived in
0.5.0.

1. From the [latest release](https://github.com/steeben/Turt/releases/latest),
   download `Turt-<version>-win-x64.zip`.
2. Unzip it to a folder of its own, such as `C:\Users\<you>\Apps\Turt`.
3. Run `Turt.exe`.
4. Close Swarm II and remove the Waves audio driver, as described in
   [Alongside Swarm II](#alongside-swarm-ii-windows).

### Sound

| Feature | Stealth Pro II | Atlas Air | Windows | Linux |
|---|:-:|:-:|:-:|:-:|
| Parametric equaliser | ✓ | ✓ **New** | ✓ | ✓ |
| Ten-band game equaliser, presets on the headset | ✓ | ✓ | ✓ | ✓ |
| Auto-EQ from a built-in measurement | ✓ | — ¹ | ✓ | ✓ |
| Pre-gain | ✓ | — | ✓ | ✓ |
| Noise cancellation and transparency | ✓ | — | ✓ | ✓ |
| Superhuman Hearing | ✓ | ✓ | ✓ | ✓ |
| Spatial sound (Windows Sonic, Dolby Atmos) | ✓ | ✓ | ✓ | — |
| Game and chat mix | ✓ | ✓ | ✓ | ✓ |
| The mix on screen | ✓ | ✓ | ✓ **New** | — |
| Keyboard shortcuts for the mix | ✓ | ✓ | ✓ | ✓ ² |

**To update,** choose **Update and restart** at the top of Turt's settings
when a newer version is out. Turt checks once a day and says so by
the clock. Settings are kept. To update by hand instead, or from 0.1.0,
close Turt from the notification area, replace the contents of its folder
with the new release, and run it again.

**To remove it,** turn off **Start when you sign in** in its settings if you
turned it on, close it from the notification area, and delete its folder
and `%LOCALAPPDATA%\Neap`, where it keeps its settings and log. The folder
keeps Neap's name, so settings carry over from Neap.

### The headset

```
Get-FileHash Turt-<version>-win-x64.zip
```

### The app

1. From the [latest release](https://github.com/steeben/Turt/releases/latest),
   download `Turt-<version>-x86_64.AppImage`.
2. Make it runnable: in a terminal, `chmod +x Turt-<version>-x86_64.AppImage`,
   or in your file manager tick **Allow executing as a program**. Then run it.
3. If Turt says it isn't allowed to use the headset, choose **Allow access**.
   Your system asks for your password once; the only thing it changes is a
   small rule file, `/etc/udev/rules.d/70-neap.rules`, that lets you use the
   headset. If there's no password prompt, Turt gives you the command to run
   yourself.

It is one file with everything inside it, and runs on any 64-bit distribution
whose desktop has PulseAudio or PipeWire. If it says it needs FUSE, install
`libfuse2` from your distribution, or run it as
`./Turt-<version>-x86_64.AppImage --appimage-extract-and-run`.

The download is not signed. Each release has a `.sha256` file beside it; check
it with `sha256sum -c Turt-<version>-x86_64.AppImage.sha256`.

**To update,** Turt tells you when a newer version is out and opens the
download page. Download the new file and use it in place of the old one.
Settings are kept. If you turned on **Start when you sign in**, run the new
file once and it points the sign-in entry at itself.

**To remove it,** turn off **Start when you sign in** in its settings if you
turned it on, close Turt, and delete the file and `~/.local/share/Neap`, where
it keeps its settings and log. If you allowed access, delete
`/etc/udev/rules.d/70-neap.rules` too.

| Headset | Windows | Linux |
|---|---|---|
| Stealth Pro II (Xbox) | ✓ | ✓ |
| Stealth Pro II (PlayStation) | ✓ | ✓ |
| Atlas Air | ✓, with two owners testing | ✓ |

Neap shows only what your headset has. Own another Turtle Beach headset
that works with Swarm II? A ten-minute recording made in Neap is how its
support starts, and it needs no technical knowledge.
**[Here's how](docs/MAPPING.md).**

## Install

1. **Keep Swarm II, for firmware updates and pairing.** Turt deliberately
   does neither.
2. **Make sure Swarm II isn't running in the background.** The two apps
   fight over the headset when both are open. In Swarm II: Settings (the
   cog, bottom left) → App Settings → turn off **Autostart Swarm II**, then
   close it, including from the notification area. Open it only for a
   firmware update, and close it again afterwards.
3. **Remove the Waves audio driver.** Turt's mix doesn't need it. In
   Windows Settings → Apps, uninstall **Turtle Beach Audio Driver** by Waves
   Audio Ltd, and don't reinstall it from Swarm II's driver menu.

1. Download `Neap-<version>-win-x64.zip` from the
   [latest release](https://github.com/lykosapps/Neap/releases/latest).
2. Unzip it to a folder of its own and run `Neap.exe`. The download isn't
   signed yet, so Windows warns the first time: choose **More info**, then
   **Run anyway**.
3. Remove Swarm II, or stop it starting, and remove the Waves audio driver;
   see [Alongside Swarm II](#alongside-swarm-ii-windows).

**To update,** choose **Update and restart** when Neap says a new version
is out. **To remove it,** delete its folder and `%LOCALAPPDATA%\Neap`.

Found a problem with something Turt adds? [Open an issue on
Turt](https://github.com/steeben/Turt/issues). In **Settings → Problems and
other headsets** you can record while it happens; its **Report on GitHub**
button still opens an issue on Neap, which is the right place for problems
Neap has too. Have another Turtle Beach headset that works with Swarm II?
[Help support it](docs/MAPPING.md).
For a security problem, see [SECURITY.md](SECURITY.md).

## For developers

- [CONTRIBUTING.md](CONTRIBUTING.md): building, testing, the probe, and the
  checks that need a headset
- [ARCHITECTURE.md](ARCHITECTURE.md): how the app is put together
- [FINDINGS.md](FINDINGS.md): the headset's protocol and behaviour, as
  measured
- [BACKLOG.md](BACKLOG.md): bugs, features and work still to do

### Building it

One app, drawn the same on both systems (Avalonia):

```
dotnet publish src/Neap.Desktop -c Release -r win-x64 -f net10.0-windows10.0.19041.0 --self-contained
dotnet publish src/Neap.Desktop -c Release -r linux-x64 -f net10.0 --self-contained
```

Run `Neap.Desktop.exe` (Windows) or `Neap.Desktop` (Linux) from the `publish`
folder. A release renames the Windows file `Turt.exe`, which the updater in
every installed copy looks for. You need the .NET 10 SDK to build, but not to
run the result. The Windows build can only be made on Windows; the Linux one
builds on either. To make the Linux AppImage from a Linux publish folder, see
`packaging/linux/build-appimage.sh`.

### The probe

`Neap.Probe` is a console harness that talks to the headset without a
UI, on Windows or Linux. It is how the protocol was worked out and it is still
the fastest way to see what the hardware is actually saying:

```
dotnet run --project src/Neap.Probe -c Release -- read
```

`devices`, `read`, `named`, `registry`, `presets`, `transmitters`, `json`,
`watch`, `diff`, `audio` and `route` are the ones worth knowing — `route`
says where Windows sends sound and takes the microphone from, for each of its
roles, and which of the headset's devices is carrying sound right now. The
ones that ask Windows about sound (`audio`, `route`, `hear`, `formats` and a
few more) run only on Windows; on Linux, `sound` asks the sound server in
their place, and most of the others run on both.

A few more matter when something is not behaving:

- `raw [seconds] [usage page]` prints every report as it arrives, decoded or
  not, and does not require the device to answer a command first. It listens
  for what the device pushes and asks for what it answers, and labels which
  path saw each report — a path that cannot see anything says so rather than
  going quiet. Usage page `000c` is where the volume wheel pushes its clicks;
  the chat wheel reports on the settings channel, through whichever
  transmitter is carrying the headset's controls.
- `who` asks every transmitter plugged in, separately, which one is carrying
  the headset's controls. With two plugged in, the answer is not always the
  one playing the sound.
- `hear <output>` plays a soft beep on one output every three seconds and
  prints each of the headset's microphones' levels, second by second. It is
  for what a default device cannot tell you: whether a device reaches the
  headset at all, and which microphone actually hears you.
- `decode <file.pcap>` reads a USBPcap recording of Swarm II driving the
  headset and prints every command and reply, naming the ones in the
  registry. This is how anything new gets learned — the registry was built
  by watching the vendor's app. Capture with `tools/capture.ps1`.

### Safety

Read-first. The client writes nothing unless it is made with writes allowed,
and even then it sends only settings in the confirmed registry, within their
confirmed ranges. The one write known to cause harm, a transmitter slot's
base address, is refused outright. Nothing touches the firmware update path,
which is signed and encrypted.

One warning worth repeating from the findings: a transmitter will answer
questions about a headset it can no longer reach, with stale values, and the
chip vendor's own firmware commands reach only the USB device you are plugged
into, never the headset behind it. Confirm which device answered before
trusting a result.

## Credits and licence

Turt is built on [Neap](https://github.com/lykosapps/Neap), written by
lykosapps: the protocol work, the mix, the equaliser, profiles and nearly
everything described above come from it. The source still uses Neap's
project names (`Neap.Desktop`, `Neap.Core` and so on) to stay close to it,
and changes here are offered back to Neap where they fit.

Copyright (C) 2026 lykosapps

This program is free software: you can redistribute it and/or modify it
under the terms of the GNU General Public License as published by the Free
Software Foundation, either version 3 of the License, or (at your option)
any later version. It is distributed in the hope that it will be useful, but
WITHOUT ANY WARRANTY; without even the implied warranty of MERCHANTABILITY or
FITNESS FOR A PARTICULAR PURPOSE. See [LICENSE](LICENSE) for the full text.

The third-party components it uses keep their own licences; see
[THIRD-PARTY-NOTICES.txt](THIRD-PARTY-NOTICES.txt).
