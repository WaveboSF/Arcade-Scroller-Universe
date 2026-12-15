# Arcade Scroller Universe

**A retro text scroller and screensaver for Windows, Linux and macOS.** Funny and wise
sayings glide across the screen in colour gradients, over the night sky: real
nebulae, galaxies and constellations of many peoples at their true places, or a
galaxy drawn anew, changing every minute or so.

**[Download Arcade Scroller Universe](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/tag/v2.1)**

![Arcade Scroller Universe: the Bubble Nebula and a scrolling saying](docs/images/arcade-scroller-universe.png)

| Platform | Download | Checksum |
|---|---|---|
| Windows 10/11, x64 | [Installer](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-windows-x64-setup.exe) | [SHA-256](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-windows-x64-setup.exe.sha256) |
| Windows 10/11, x64, portable | [ZIP](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-windows-x86_64.zip) | [SHA-256](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-windows-x86_64.zip.sha256) |
| Linux, x86-64, glibc 2.39+ | [Installer (.run)](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-linux-x86_64-Setup.run) | [SHA-256](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-linux-x86_64-Setup.run.sha256) |
| Linux, the same without installer | [Archive](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-linux-x86_64.tar.gz) | [SHA-256](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-linux-x86_64.tar.gz.sha256) |
| macOS 11+, Apple silicon and Intel | [Installer](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-macOS-universal-Setup.zip) | [SHA-256](https://github.com/WaveboSF/Arcade-Scroller-Universe/releases/download/v2.1/Arcade-Scroller-Universe-macOS-universal-Setup.zip.sha256) |

A single native program with no runtime to install (no Python, no .NET).

## What it does

- **Scrolling texts** with colour gradients (F2–F9), a wave, keypad motions
  (0–9: bottom / middle / top, calm / sine wave / raster bar) and an optional
  retro look with coarser resolution and scanlines.
- **The real sky** on two of three: more than 1,500 views at their true places
  and sizes, quiet enough for a dark room.
  - **Nebulae** (over 400) and more than 110 of their most famous **details**, close up: the
    Cosmic Cliffs, the Horsehead, the Elephant's Trunk, the Witch's Broom, the heart of
    Orion … in 129 shapes. All are drawn by formula, so no picture
    comes twice: natural colours, or the gold and teal of space telescopes.
  - **All 88 constellations, and about [160 figures of other peoples](docs/SKY.md)**:
    Chinese, Arabic, Babylonian, Māori, Hawaiian, Lakota, Ojibwe, Sámi and many more,
    with faint lines before the Milky Way; the Llama of the Inka and the Emu of
    Aboriginal Australia as dark clouds in it.
  - **Galaxies and star clusters** (about 700) with their neighbours (M31 with M32
    and M110, the Leo Triplet, Stephan's Quintet), the jets of M87 and Centaurus A,
    the Hubble and Webb deep fields.
  - The stars down to the fifth magnitude are the real ones, and now and then
    one of 146 real **pulsars** flashes, tiny, at its true place.
  ![Nine skies: the Cosmic Cliffs, the Llama of the Inka, the Jellyfish Nebula, the Helix Nebula, the Wintermaker of the Ojibwe, the Heart Nebula, the Ring Nebula, the Bubble, the Azure Dragon of China](docs/images/skies.png)
- **A new sky every 30 to 90 seconds**: real or one of 21 galaxy types inspired by
  NASA/ESA images (spirals, barred and whirlpool galaxies, the Sombrero, ring
  and polar-ring galaxies, mergers, globular clusters, deep fields, lensing
  clusters …), with around 10,000 stars in faint true colours (warm old cores,
  blue-white young arms), fading from one to the next.
- **Subtle space sights** on about every second invented sky: a pulsar, a black hole
  with its lensed disk, two black holes of different mass orbiting their
  common centre of mass, a white hole fed by a red or blue supergiant, a giant
  planet passing its brown dwarf, or the little red dots of the early universe.
- **Two text files** with 48 sayings each, about computers, coffee, wisdom of
  life and taking a break, and from scientists and astronomers: `Arcade Scroller.txt` (English, also holds the
  settings) and `Arcade Scroller_1.txt` (German). Add your own as
  `Arcade Scroller_2.txt` … `_9.txt`; F10 / F11 switch between them, F1 opens
  the built-in editor for texts and settings, and saved changes appear at once.
- **Your look, kept with one key**: set speed, font size and colours with the keys
  while it runs, then press **K**. From then on every start and every text file
  begins that way.
- **Remembers** the text, mode and look you chose last, also without K.
- **Screensaver** on Windows (`Arcade Scroller.scr`, with preview in the
  screensaver settings), on Linux Wayland desktops and on macOS (a module for
  System Settings).

## Install

### Windows 10/11

Run `Arcade-Scroller-Universe-windows-x64-setup.exe`. It installs for the current
user without administrator rights into `%LOCALAPPDATA%\Programs\Arcade Scroller`,
adds a Start menu entry and can set it up as your screensaver
(with the waiting time of your choice). Uninstall it from Windows' app list; this
gives your previous screensaver back.

The installer is not code-signed, so Windows SmartScreen may warn on a download:
choose **More info**, then **Run anyway**.

Prefer no installation? Unpack the portable ZIP, start `Arcade Scroller.exe`, and
double-click `install-screensaver.cmd` to use it as the screensaver
(`uninstall-screensaver.cmd` undoes it).

### Linux

Needs x86-64 with glibc 2.39 or newer (for example Ubuntu 24.04, Fedora 40);
the SDL libraries are included.

`Arcade-Scroller-Universe-linux-x86_64-Setup.run` installs the program for you
alone, without an administrator password: menu entry, desktop icon and, if you
like, the screensaver with the waiting time of your choice. A browser saves the
file without the right to run it, so allow that first, in its properties
(**Executable**) or in a terminal:

```bash
chmod +x Arcade-Scroller-Universe-linux-x86_64-Setup.run
./Arcade-Scroller-Universe-linux-x86_64-Setup.run
```

Run a newer one to update: your text files, your settings and other files of yours
in the folder stay. A right click on the menu entry offers **Change or uninstall**.
`--help` lists the options for use without a window.

Prefer no installation? Unpack the archive and start the program from its folder:

```bash
tar -xzf Arcade-Scroller-Universe-linux-x86_64.tar.gz
cd Arcade-Scroller-Universe-linux-x86_64
./start.sh
```

The screensaver works on Wayland compositors with `ext-idle-notify-v1` (KDE Plasma,
Sway, Hyprland). With the archive: `./install-screensaver.sh --minutes 5`; undo with
`./uninstall-screensaver.sh`. GNOME and X11 sessions are not supported for the
screensaver.

### macOS

Unpack `Arcade-Scroller-Universe-macOS-universal-Setup.zip` and open the setup. It
installs the app, and the screensaver if you like, for the current user; opened
again, it updates or uninstalls them. For macOS 11 or later, on Apple silicon and
Intel; tested on macOS 27 with Apple silicon.

The setup is not notarized by Apple, so macOS stops it once: confirm the message,
then choose **Open Anyway** under System Settings › Privacy & Security.

Choose the screensaver under System Settings › Wallpaper › Screen Saver… (up to
macOS 15: System Settings › Screen Saver); the waiting time is under Lock Screen.
Your text files are in `~/Library/Application Support/Arcade Scroller`.

## Keys

The program starts in fullscreen; `--windowed` opens a window. On-screen hints
are in German for now and fade out after ten seconds.

> **Press K to keep what you have set.** Change speed (Left / Right), font size
> (Up / Down) or colours (F2 – F9) until you like it, then press **K**: it becomes
> the standard for every start and every text file.

| Key | Action |
|---|---|
| **Move the mouse** | **Quit, in full screen and as the screensaver** (a click or the wheel too) |
| Esc / Ctrl+Q | Quit |
| Space | Pause |
| + / − (N) | Next / previous text |
| F10 / F11 | Previous / next text file |
| F1 / I | The built-in editor for texts and settings (Esc closes it) |
| 0 – 9 | Motion (like the numeric keypad) |
| F2 – F9 | File colours, six presets, random colours |
| M | Playback: single / in order / shuffled |
| Shift+M | Moving the mouse ends it: on / off |
| Left / Right | Speed (Shift ×5) |
| Up / Down | Font size |
| **K** | **Keep it: speed, font size, colours, wave … become the standard** |
| Page Up / Page Down | Retro resolution coarser / finer |
| Home / End | Scanlines on / off |
| C / Shift+C | Colour change faster / slower |
| W / Shift+W, A / D | Wave height, wave frequency |
| S / B | Stars / shadow on or off |
| R | Repeat the current text (on / off) |
| F12 | Back to the file's start state |

**Moving the mouse ends it**, the program in full screen and the screensaver alike,
unless you switch that off (Shift+M, the editor, or the text file). A window
(`--windowed`) does not mind the mouse.

**As a screensaver** the same keys steer it; Esc, Ctrl+Q or Ctrl+C end it, too. F1 opens the editor and ends the
screensaver, and so does switching to another window. On macOS the system ends a
screensaver on any key or mouse movement, whatever this setting says, so steer it in the app: it continues with what you last
chose there. On a MacBook the F keys usually need fn; I opens the editor too.

## Text files

Each file holds settings as `KEY=VALUE` lines (only the standard file needs
them; the others inherit them) followed by numbered text blocks:

```
@Text@1:"
There's no place like 127.0.0.1.
@Text@2:"
Rest is not idleness. — John Lubbock
```

Invalid values fall back to the defaults. The program changes your files only when
you ask it to: in the editor, and with K (the lines of the settings you changed).

## Sky data

Everything on screen is drawn by the program itself; it contains no photographs
or other images of the sky. The real sky comes from a catalogue of facts
(positions, sizes, brightness, names), compiled from the catalogues of bright
stars, galaxies, clusters, nebulae and pulsars at
[VizieR](https://vizier.cds.unistra.fr/) (CDS, Strasbourg), the
[SEDS Messier Database](http://www.messier.seds.org/), SIMBAD (CDS, Strasbourg),
the [NASA/IPAC Extragalactic Database](https://ned.ipac.caltech.edu/) (NED),
[Wolfgang Steinicke's Revised NGC/IC Catalogue](https://spider.seds.org/ngc/revngcic.cgi),
the Yale Bright Star Catalogue, the IAU star names and Wikipedia; a few single
values come from the ESA/Hubble and ESO websites and other public references.
The 88 constellations follow the
[IAU constellation charts](https://astro4edu.org/iau-constellation-diagrams/)
by the IAU and Sky & Telescope magazine (Roger Sinnott & Rick Fienberg),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), in simplified form; the
figures of other peoples were drawn from public sources, named one by one in
[docs/SKY.md](docs/SKY.md). Their stories belong to the peoples who
tell them; corrections are welcome.

The MIT License covers the program code; it claims no rights to these facts.
All sources and the credits they ask for are in [CREDITS.md](CREDITS.md).

Arcade Scroller Universe is an independent project. It is not affiliated with
or endorsed by NASA, ESA or any other organisation named here.

## Contributors

Arcade Scroller Universe is built and maintained by [S.F. / WaveboSF](https://github.com/WaveboSF),
with plenty of help from **Anthropic Claude** and [**OpenAI Codex**](https://github.com/codex).
These advanced coding tools are part of the daily toolbox—from turning ideas
into code to tracking down stubborn bugs, testing and writing the docs. The
maintainer sets the direction, decides what ships—and occasionally says,
“No, that’s not what I meant,” because otherwise we might end up in the wrong galaxy.

## License

Arcade Scroller Universe is released under the [MIT License](LICENSE). It includes SDL2,
SDL_ttf, FreeType, HarfBuzz and other libraries under their own licenses; see
[LICENSES](LICENSES/) and the `licenses` folder in each download.
