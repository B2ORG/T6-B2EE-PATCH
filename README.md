# T6-B2EE-PATCH

Patch for speedrunning Black Ops II Zombies Easter Eggs. It times every main Easter Egg with automatic start, splits and stop, accurate to one game tick (50 ms), enforces legal settings, and sets up the state the category allows.

This patch supersedes the [T6EE timer](https://github.com/HuthTV/T6-EE-Timer).

# Info

B2EE is made and maintained by [Huth](https://github.com/HuthTV). Please report any issues you may encounter with the patch, so they can be fixed. The main channel for issues is their [Discord](https://discord.gg/e2TY6wsqAR).

Before reporting a problem, please make sure you're using the most recent B2EE version, and check the [FAQ section down below](#faq).

[Also check out the B2 website with useful tools and data](https://b2.wtf/)

# Categories

This patch is meant to be used during Easter Egg speedruns. Below you can see alternatives for other categories

| Category | Patch | Author | Link |
| --- | --- | --- | --- |
| Highrounds, No Powers, Round Speedruns | B2OP | Zi0 | [GitHub](https://github.com/B2ORG/T6-B2OP-PATCH) |
| First Room | B2FR | Zi0 | [GitHub](https://github.com/B2ORG/T6-B2FR-PATCH) |
| Song Speedruns | B2SONG | Zi0 | [GitHub](https://github.com/B2ORG/T6-B2SONG-PATCH) |

# Installation Competitive launcher (recommended)

1. Download the [competitive launcher](https://b2.wtf/tools/competitive-launcher) and use it to run the game.
2. Open Black Ops II in the launcher and press `INSTALL` next to B2EE.

<img width="1248" height="702" alt="image" src="https://github.com/user-attachments/assets/e610b3df-a408-412d-906b-2f14889d7820" />

# Manual installation

Download `B2EE.gsc` [from the most recent release](https://github.com/B2ORG/T6-B2EE-PATCH/releases/latest). Downloading raw code from the code section will not work!

Put it directly in your Plutonium scripts folder, so every map loads it. It is located here by default:

```
%LOCALAPPDATA%\Plutonium\storage\t6\scripts\zm
```

> [!TIP]
> You can press WIN + R on your keyboard and paste this string there to open the folder.

> [!WARNING]
> Run one B2 patch at a time. Remove other patches, Easter Egg scripts and plugins before playing.

## Coming from T6EE

- Delete `T6EE.gsc` from your scripts folders and `T6EE_Plugin.dll` from the `plugins` folder.
- To keep your restart and completion stats, copy `storage\t6\raw\scriptdata\T6EE\T6EE.stats` to `storage\t6\raw\scriptdata\B2EE` and rename it to `B2EE.stats`. This one file holds the stats of every map. If any of the folders are missing, create them.
- T6EE config cannot be moved. Set your fridge and other settings again.

# B2EE Features

| Feature | Notes |
| :--- | :--- |
| In-game timer | Starts, splits and stops on its own on every map |
| Super Easter Egg timing | Persistent timing throughout TranZit, Die Rise and Buried |
| Plutonium anticheat integration | See [Patch checksum](#patch-checksum) |
| Dvar monitor | Illegal values are fixed on map load and shown on screen if changed during a run. The rules are in `run_anticheat()` in [B2EE.gsc](https://github.com/B2ORG/T6-B2EE-PATCH/blob/main/B2EE.gsc) |
| Despawn FOV clamp | Zombie despawning uses the base game FOV range (65 to 90), whatever your `cg_fov` |
| Automatic Permaperks & Bank | On TranZit, Die Rise and Buried |
| Fridge weapon (configurable) | Per player, with a separate one for Super runs |
| Madeup scripts | TranZit, Die Rise and Buried Easter Eggs with fewer players than the game requires |
| Speedometer | Per player |
| Restart and completion stats | Disabled by default |

Things the category does not allow are left out on purpose: no first box, no box location, no Mob key placement, no character presets, no reconnect handling.

# LiveSplit

LiveSplit timing is done by the [T6ZM Autosplitter](https://github.com/HuthTV/T6-ZM-LiveSplit-Autosplitter). It is separate from the patch and works with or without it.

- Right-click LiveSplit and open `Edit Splits`
- Set the game name to `Call of Duty: Black Ops II Zombies` and press `Activate`
- Pick your category and splits under `Settings`
- Set `Compare Against` to `Game Time`

<img width="684" height="176" alt="image" src="https://github.com/user-attachments/assets/3ca718eb-fd7a-4f78-bede-13419b63e750" />

Some features only work when the autosplitter is added to the layout, such as the velocity, FPS and round time displays. Press `Activate` at least once first, so the autosplitter is downloaded. Then right-click LiveSplit, open `Edit Layout`, press `+` and pick `Control` > `T6ZM Autosplitter`.

Ready-made split files can be [downloaded here](https://github.com/HuthTV/T6-ZM-LiveSplit-Autosplitter#easter-egg).

# Patch checksum

Starting on Plutonium version R4516, the launcher is able to show checksum of each of the patches you have as well as the entire game memory. [Here is an article about what a checksum is](https://www.howtogeek.com/363735/what-is-a-checksum-and-why-should-you-care/). Every file has a different signature, and changing as much as a single character in the patch alters the signature.

![checksum example](https://cdn.b2.wtf/0b9e471c-83ea-4aa4-9db0-8c78c73c1d8e.jpg)

As you can see on the screenshot above, each of the GSC files you have loaded into the game is listed by the game. Occurance of this data is navigated by `cg_flashScriptHashes` DVAR (do not worry, the patch will set this DVAR for you automatically, no action required).

## Checksum example screenshot breakdown

Each line represents a different GSC file. At the beginning there are 2 checksums, the 2nd one in parenthesis (the highlighted one) is used for validation. Afterwards comes the file name (if the patch is not compiled) or `(raw (source))` if patch is compiled. In case of B2EE it'll be the latter. You may use tool [mentioned here](#how-can-i-use-checksums-to-validate-patch-in-my-own-or-someone-elses-game) to validate the file using that checksum.

> [!NOTE]
> Checksums on the screenshots are used for example purposes, they're not representative of currently valid GSC files, do not use those values for validation.

## Game memory checksum

These checksums are generated from the game memory and represent the factual state of your game. This is a combination of patches/mods you loaded and internal game stuff. Those can only be generated by the game and whether or not they'll be useful for checking legitimacy is to be seen. They are not part of this screenshot and are managed by a different DVAR `cg_drawChecksums` (also managed by the patch).

## How can i use checksums to validate patch in my own or someone elses game

The checksum of each new version is attached to the release. Zi0 has [created a tool](https://b2.wtf/gsc/hash) for checking them, type in the checksum and press `Check`. Alternatively, you can drag the file itself into the page to see its checksum.

# Chat commands and dvars

The patch can be interacted with using DVARs and game chat commands. Below is a table listing all the options.

| DVAR | Chat message | Chat aliases | Chat command for host only | Feature description |
| :---: | :---: | :---: | :--- | :--- |
| - | `help` | `commands` | No | List the commands, `help <command>` explains one |
| - | `speed` | - | No | Toggle your speedometer, `speed 0` or `speed 1` sets it |
| - | `fridge` | `!fr` | No | [Overriding fridge weapon](#overriding-fridge-weapon), see the [full fridge list](fridge_list.txt) |
| - | `perma` | `pp` | No | [Turning permaperks on or off](#permaperks) |
| - | `timer` | - | Yes | Toggle the in-game timer, restart to apply |
| - | `color` | - | Yes | [Customizing colors](#customizing-colors) |
| - | `stats` | - | Yes | Toggle restart and completion stats, restart to apply |
| - | `super` | - | Yes | Toggle [Super Easter Egg](#super-easter-egg) timing, restart to apply |
| - | `2emp` | - | Yes | Toggle the [2 EMP step](#2-emp-step) of Super runs |
| `EE_madeup` | `madeup` | - | Yes | Toggle the [madeup scripts](#madeup-scripts), restart to apply |
| - | `restore` | - | Yes | Reset settings to default. Keeps speedometers, fridges, permaperks, `super` and `2emp` |
| - | `restart` | `r` `fast_restart` | Yes | Restart the map |

> [!TIP]
> You can bind a restart to a key by putting `bind F2 say r` in the console.

For players who join, only the fridge weapon is saved. Their speedometer and permaperks go back to default when the host closes the game.

Settings and stats are saved in the following directory, as `B2EE.cfg` and `B2EE.stats`

```
%LOCALAPPDATA%\Plutonium\storage\t6\raw\scriptdata\B2EE
```

# Overriding fridge weapon

Each player can set their own fridge weapon on TranZit, Die Rise and Buried. It is saved per map and applied on restart.

**[Full fridge list](fridge_list.txt)** with every possible weapon, put one after `fridge` in chat. The [weapon table](fridge_list.md) shows the same by weapon name.

Example for normal weapon:

```
fridge mtar
```

Example for upgraded weapon:

```
fridge +mtar
```

Example for upgraded weapon with custom attachment:

```
fridge +mtar+reflex
```

If you don't set one, the fridge holds the following weapon

| Map | Weapon |
| :--- | :--- |
| TranZit | Upgraded RPG |
| Die Rise | SVU-AS |
| Buried solo | Upgraded MTAR with MMS |
| Buried coop | MP5 |
| Super | SVU-AS |

> [!NOTE]
> With `super` enabled, the command sets a separate weapon that is placed when TranZit starts. It can be a Die Rise or Buried weapon that TranZit does not have.

# HUD

| HUD element | Chat message | Default |
| --- | --- | --- |
| Timer and splits | `timer` | Enabled |
| Speedometer | `speed` | Enabled |
| Restart and completion stats | `stats` | Disabled |

# Super Easter Egg

With `super` enabled, the time carries over from TranZit to Die Rise and Buried. Starting TranZit starts a new run.

## 2 EMP step

In solo Super runs, Richtofen's lamp post step on TranZit needs 2 EMPs instead of 4. It is enabled by default and requires the [madeup scripts](#madeup-scripts). `2 EMP` in the text at spawn shows that it is active. Type `2emp` to toggle it.

# Permaperks

On TranZit, Die Rise and Buried the patch awards every player with all permaperks except Insta Kill, and a full bank. During a Super run they are awarded on TranZit only, with the exception of Flopper on Buried.

Each player can turn their own permaperks on or off. It is set per map, with a separate set for `super`, and applied on restart.

- To see your permaperks type `perma` in chat
- To turn one on or off type `perma <name>`, or set it with `perma <name> 1` and `perma <name> 0`
- To set all of them type `perma all 1` or `perma all 0`
- To revert to default type `perma reset`

| Name | Shorthand | Permaperk |
| :--- | :--- | :--- |
| `jugg` | `jug` | Juggernog |
| `revive` | `qr` | Quick Revive |
| `board` | - | Reinforced boards |
| `headshot` | `hs` | Headshot damage |
| `cashback` | `cash` | Perk cash back |
| `insta` | `ik` | Insta Kill |
| `carp` | - | Carpenter |
| `flopper` | `phd` | Flopper |
| `perks` | `lose` | Keeping perks |
| `pistol` | - | Pistol points |
| `double` | `dp` | Double points |
| `sniper` | `snipe` | Sniper points |
| `box` | - | Box weapon |
| `nube` | `noob` | Ray Gun from the Olympia wall buy |

Example:

```
perma jugg 0
```

# Madeup scripts

Some TranZit, Die Rise and Buried Easter Eggs need more players than a solo or small coop game has. The patch includes "madeup" code that lets fewer players finish them, emulating [Hadi77KSA's any-player EE scripts](https://github.com/Hadi77KSA/Plutonium-T6-Any-Player-EE-Scripts). Type `madeup` to toggle it.

# Customizing colors

- To check current colors type `color` in chat
- To set a color with values from 0 to 255 type `color <slot> <r> <g> <b>`, a fourth value sets the transparency
- To set a color with a hex code type `color <slot> #rrggbb`
- To revert to default type `color reset`, or `color <slot> reset` for a single one
- To switch between one set for every map and a set per map type `color map`

| Slot | Element |
| :--- | :--- |
| `split` `splitdone` | Split name, running and done |
| `time` `timedone` | Split time, running and done |
| `speedlow` `speedmid` `speedhigh` | Speedometer, slow to fast |

Example:

```
color time #00ff88
```

# FAQ

1) I put the patch in the right folder but it does not work

- Make sure you downloaded `B2EE.gsc` [from releases](https://github.com/B2ORG/T6-B2EE-PATCH/releases/latest) (do not download the zip file called Source code, it contains raw code that is not going to work). Read [Installation](#manual-installation) above.

2) Is there anything i need to worry about regarding legitimacy of my game while using this patch?

- If this is the only patch you're running, it makes sure your game follows the established rules. Do not use it for categories it's not meant for, alternatives are linked in the [Categories](#categories) section.

3) It says DVAR CHANGED on my screen

- A dvar was set to a value that is not allowed during the run. Restarting the map sets it back to a legal value.

4) What is a DVAR

- DVAR is a variable that player can (usually) modify from the game console. In order to set a DVAR, press `~` button, then type in dvar name, and value you want to assign to it, like so

```
com_maxfps 250
```

5) How do i use LiveSplit with this patch

- The patch does not connect to LiveSplit. Use the separate autosplitter, see [LiveSplit](#livesplit).

6) My stats are not counting

- Stats are only counted while they are enabled. Type `stats` as host and restart.

# Contributions

If you'd like to contribute to the code, please fork this repository, apply changes / fixes and open a pull request. If the change is in line with rules and the purpose of this patch, it'll be merged and included in the next release.

Following things are required:

- [Python](https://www.python.org/downloads/windows/) 3.12 or newer
- [gsc-tool](https://github.com/xensik/gsc-tool/releases) 1.4.0 or newer, in the patch main directory or on the system PATH

The patch is built on [T6-B2CORE](https://github.com/B2ORG/T6-B2CORE), which is included as a submodule, so clone with submodules

```
git clone --recurse-submodules https://github.com/B2ORG/T6-B2EE-PATCH.git
```

After applying desired changes, run `python compile.py` in the patch main directory. The compiled script is put in `compiled\t6`.
