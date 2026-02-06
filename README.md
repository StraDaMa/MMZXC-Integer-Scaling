# MMZXC Integer Scaling

This repo hosts the **MMZXC Integer Scaling** mod for **Mega Man Zero/ZX Legacy Collection**, plus its issue tracker and releases.

[![Release](https://img.shields.io/github/v/release/StraDaMa/MMZXC-Integer-Scaling)](https://github.com/StraDaMa/MMZXC-Integer-Scaling/releases/latest)


## About
In **Mega Man Zero/ZX Legacy Collection** all Screen Layouts for **Mega Man ZX / Mega Man ZX Advent** do not scale with perfectly squared pixels, except if the display resolution is 1366x768. This mod replaces Screen Layouts 1-5 with layouts that only scale the game screens by integer numbers (such as x1, x2, x3, etc), for perfectly scaled pixels.

## Features
 - Replaces Screen Layouts 1-5 for Mega Man ZX / Mega Man ZX Advent with integer scaled versions.

## Example
  <img src="https://i.imgur.com/LEASOgo.gif"></img>
  <img src="https://i.imgur.com/TfhT6DK.gif"></img>
  <img src="https://i.imgur.com/lw2K3WD.gif"></img>

## Installing
1. Install **MZZXLC Mod Loader**  
   Download and install [**MZZXLC Mod Loader** from the latest releases page](https://github.com/StraDaMa/MZZXLC-Mod-Loader/releases/latest)
1. **Locate game folder**  
  In Steam, right-click **Mega Man Zero/ZX Legacy Collection** → *Manage* → *Browse Local Files*.  
   If there’s no `mods` folder, create one.
1. **Copy the mod**  
  Download the latest  [**MMZXC Integer Scaling** release](https://github.com/StraDaMa/MMZXC-Integer-Scaling/releases/latest), unzip, and place the `MMZXC Integer Scaling` folder into your `mods` directory.

## Usage & Verification
1. Launch the game after installing **MZZXLC Mod Loader**.
1. Check the box next to **MMZXC Integer Scaling**.
1. When the game window opens, if `show_console` is set to `true` in the `modloader.toml`, the console window should show:
```txt
Loading Mod DLL: mods\MMZXC Integer Scaling\MMZXC Integer Scaling.dll
```