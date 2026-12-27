# Knead: downloads

**Knead is CAD built for 3D printing, for Mac and Windows.** Point at a face, edge or corner and drag it, or type the size in millimeters. Push and pull any face, hollow, revolve, sweep and blend shapes. Holes that fit, real screw threads, words, pictures and color, a parts library, and STL, 3MF and STEP export. It is early software, and free to use.

This page holds the downloads and their release notes. (The app's source code is not public.)

## Download the newest version
| Your computer | Download |
|---|---|
| **Mac**, Intel or Apple chip (one file for both), with a recent macOS | **[Knead.dmg](https://github.com/warcraftpuppy-afk/knead-releases/releases/latest/download/Knead.dmg)** |
| **Windows** 10 or 11, 64-bit (ARM PCs too) | **[Knead-Setup.exe](https://github.com/warcraftpuppy-afk/knead-releases/releases/latest/download/Knead-Setup.exe)** |

What is new: **[the latest release notes](https://github.com/warcraftpuppy-afk/knead-releases/releases/latest)** (all versions are under [Releases](https://github.com/warcraftpuppy-afk/knead-releases/releases)).

## Install on a Mac
1. Open `Knead.dmg` and drag **Knead** onto **Applications**.
2. Open Knead. macOS says it cannot verify the app, because Knead is not yet signed with a paid Apple certificate. Click **Done** (not "Move to Trash").
3. Open **System Settings ▸ Privacy & Security**, scroll to "Knead was blocked", click **Open Anyway** and enter your password. After that it opens like any other app.

## Install on Windows
1. Open `Knead-Setup.exe`.
2. Windows says "Windows protected your PC", because Knead is not yet signed with a Windows certificate. Click **More info**, then **Run anyway**.
3. It installs for you only (no administrator password needed). Open **Knead** from the Start menu.

## The first time you open it
A card says **Activate Knead**. Type your name (your email too, if you like) and press **Activate**. It needs the internet that one time only. **Not now** works too: a copy that is never activated looks faded after 14 days and becomes read-only after 90, and your models always open and export.

## Updates
Knead looks for a new version a little after it opens, downloads it in the background and offers **Restart to update**. You do not need to come back here.

## Using Claude with Knead (optional)
In Knead, open **Settings ▸ Claude**, press **Install in Claude Desktop**, then turn on **Let Claude work in Knead**. Claude shows every change as a preview that you Apply or turn down. After an update whose release notes say so, press **Install in Claude Desktop** again.

## Privacy
Knead sends nothing about how you use it. When you activate (once), your name, your email if you give one, an anonymous install id and your computer type go to its maker. Knead also looks for updates, which is a plain request to GitHub. Your models never leave your computer.

## Open source inside Knead
Knead uses facilities provided by the **Open CASCADE Technology** software (GNU LGPL 2.1 with the OpenCASCADE exception), and other open-source libraries. Each release from 0.7.1 carries the full list with every license (`THIRD_PARTY_NOTICES.md`), also inside the app under **Settings ▸ About & updates ▸ Licenses**.

The complete source of the geometry engine, with how to build it, is attached to each release, and is also here:
- [engine 1.2.1-knead.1](https://github.com/warcraftpuppy-afk/replicad/releases/download/knead-engine-1.2.1-1/Knead-engine-source-1.2.1-knead.1.tar.gz), our build with face editing added (Knead 0.8.0 and later)
- [engine 1.2.1](https://github.com/warcraftpuppy-afk/replicad/releases/download/engine-1.2.1/Knead-engine-source-1.2.1.tar.gz) (Knead 0.7.1)
- [engine 1.1.0](https://github.com/warcraftpuppy-afk/replicad/releases/download/engine-1.1.0/Knead-engine-source-1.1.0.tar.gz) (Knead up to 0.7.0)

From 0.7.1 you can replace the engine with your own build: the notices say how.

## License
Free to use. Your models are yours. © 2026 Always Answerable LLC. The full wording is in the `LICENSE` file inside the app.
