# Installation Guide

## Important

OpenPhantom requires a **fresh installation** of *Star Wars Episode I: The Phantom Menace*.

If you already have an existing installation, the installer will detect it when you choose the installation location and give you the option to **delete the existing installation and start fresh**.

We recommend choosing the clean installation option when upgrading from an older OpenPhantom installation. Your saved games and settings are preserved and restored automatically.

You do not need to manually uninstall the game beforehand.

## Prerequisites

You need a legally obtained PC copy of *Star Wars Episode I: The Phantom Menace*.

Your copy can be provided as:

* An original game disc
* A mounted disc image / ISO

OpenPhantom does **not** include the original game data.

## Linux and the Steam Deck

OpenPhantom runs under Wine and Proton, including the Steam Deck. The installer runs there too, and converts the movies and menu artwork during installation exactly as it does on Windows, so every step below is the same one.

This is the configuration it was tested with, on a Steam Deck under Lutris and on a Linux Mint desktop. Other setups may well work; these are the parts that mattered.

Set this up first, then follow Step 1 below like everyone else. There is no separate Linux installer and no separate set of steps.

### Runner

**Lutris**, with **Proton GE 10-32**.

### Wine DLL overrides, and this one is not optional

`WINEDLLOVERRIDES` must contain:

```
dinput.dll=n,b
```

OpenPhantom's loader **is** `dinput.dll`. It takes that name and forwards every call it does not handle on to the real one. Without this override Wine loads its own built-in dinput instead, the loader is never loaded, and **none of the patches are applied**.

The game still starts, and it looks completely untouched, which is exactly what makes this worth checking first.

### Point the runner at the game, not the launcher

Set the executable to `WMAIN.EXE`, not `TPM.EXE`, which is the original 1999 launcher.

### Checking it worked

The patches write `engine_fixes.log` beside `WMAIN.EXE` every time the game starts. **No log at all means the loader never ran**, and the DLL override is the first thing to check.

On Linux the log also names the two settings the patches choose for themselves:

```
[fmv_player] the movie surface is a child of the game's window rather than a window of its own
[fmv_player] running under Wine, so libVLC's video output is 'gdi' rather than libVLC's own choice
```

Nothing needs configuring for those. Cutscene playback and the controller D-pad are adjusted automatically under Wine.

## Step 1: Install the Game

**This step is the same on Windows and on Linux.** There is one installer and it is used on both:
on Linux you run this same `.exe` inside your Wine prefix through your runner, rather than double
clicking it. Everything it does, including converting the movies and the menu artwork, happens on
both platforms.

Download the latest OpenPhantom release:

[latest release](https://github.com/OpenPhantom/OpenPhantom/releases/latest)

On the release page, download:

`OpenPhantom_Installer.exe`

<img width="908" height="392" alt="image" src="https://github.com/user-attachments/assets/8b1c9c55-5a16-47be-90f7-716e18081c9a" />

Mount your game disc or ISO, then run the OpenPhantom installer.

The installer can search your drives for the game automatically, or you can select your mounted disc or ISO manually.

### Existing Installations

If the installer finds an existing installation at the location you selected, it will ask how you want to proceed.

For the cleanest installation, choose:

**Delete it first, then install fresh**

The installer preserves your saved games and settings before removing the old installation and restores them after the new installation is created.

This ensures that your installation contains only the files required by the current OpenPhantom release.

### Select Components

On the **Select Components** page, choose which OpenPhantom components you want to install.

There are three main options:

* **Base Game Only** — installs the original game without OpenPhantom patches or enhancements.
* **Recommended Fixes** — installs the game with the fixes recommended for most players.
* **Everything** — installs the complete OpenPhantom experience, including all available fixes, enhancements, and optional extras.

The default option is **Everything**, which we recommend for the best experience.

You can also expand the component list and choose individual components yourself if you want more control over the installation.

Some fixes are required for the game to work correctly and cannot be disabled.

### FMV Movies

Choose the resolution you want the FMV movies to use.

You can also choose whether movies should:

* Preserve their aspect ratio with black bars
* Fill the entire screen

The installer converts the movies using the tools included with OpenPhantom. No additional downloads are required.

### HD Menus

Choose the resolution you want the menus to use.

OpenPhantom can generate larger versions of the game's original menu artwork from the files in your own game installation.

**Important:** The menu resolution is selected during installation.

If you later decide to play at a different resolution, remove the `menu_hd` folder from your OpenPhantom installation directory and run the installer again to generate the menus at the new resolution.

Ultrawide resolutions are supported.

Complete the installation once you have selected your desired options.

## Step 2: Configure In-Game Settings

Launch the game after installation using the desktop shortcut or `WMAIN.EXE` in the game's installation path. **On Linux, launch it through your runner**, which should already be pointing at `WMAIN.EXE`.

Then follow the [In Game Settings](https://github.com/OpenPhantom/OpenPhantom/wiki/In-Game-Settings) guide to configure:

* Display settings
* Resolution
* Controls
* Mouse look
* Gameplay options
* Other OpenPhantom settings

The installer can also configure some initial settings for you, including a starting resolution, frame-rate cap, and controller layout.

## Installation Notes

OpenPhantom is designed to work without an internet connection after you have downloaded the installer.

The installer contains the components it needs and does not download additional files during installation or afterwards.

Your original game files remain yours. OpenPhantom does not redistribute the original game data.

## Support

If you encounter a problem during installation or gameplay, please report it to the project.

For technical issues and bugs, please use the project's issue tracker so problems can be investigated and documented.

When reporting an issue, include as much useful information as possible, such as:

* Windows version, or on Linux your distribution, runner and Proton version
* Game version
* OpenPhantom version
* What you were doing when the problem occurred
* Any error messages
* Relevant log files

`engine_fixes.log`, beside `WMAIN.EXE`, is the most useful single file to attach. It records every patch that was applied or refused, and on Linux it also records the settings the patches chose for themselves.

For general help, discussion, and community support, join the OpenPhantom Discord:

https://discord.gg/73UbZN2y7x
