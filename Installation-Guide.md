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

OpenPhantom runs under Wine and Proton, including on the Steam Deck. The installer runs there too and converts the movies the same way it does on Windows, so the steps below apply to both.

This is what we tested on: a Steam Deck and a Linux Mint laptop both under lutris. Other setups will probably work too. These are the bits that matter.

Sort this out first, then carry on from Step 1. There is no separate Linux installer.

### Runner

**Lutris**, with **Proton GE**. Pick the version marked **latest (recommended)** in the runner
list. 10-32 used to be the one we tested with, but it no longer works.

### Wine DLL override (required)

`WINEDLLOVERRIDES` must contain:

```
dinput.dll=n,b
```

OpenPhantom's loader is `dinput.dll`. It sits in front of the real one and passes on anything it doesn't handle. Without the override Wine uses its own built-in dinput, the loader never loads, and **none of the patches are applied**.

The game still starts and looks completely stock, so if nothing seems patched, check that part first.

### Executable

Set the executable to `WMAIN.EXE`. `TPM.EXE` is the original 1999 launcher and you don't want that one.

### Controllers (including the Steam Deck's own)

OpenPhantom reads controllers through XInput. An Xbox pad is one already. Anything else, the Deck's
own sticks and buttons included, needs to be presented as one.

**Add the game to Steam as a non-Steam game and launch it from there.** Steam Input then gives the
game a controller layout, and the Deck's controls (or almost any pad you plug in) show up as an XInput
device. This is confirmed working on a Deck and it's the way we recommend.

**On Lutris, right click the game and add it to Steam.** Lutris writes the shortcut for you with the
runner, the prefix and the `WINEDLLOVERRIDES` above already attached. You can set the entry up by hand
too: point it at `WMAIN.EXE` and give it the same override.

Without this, a Deck in desktop mode looks odd: the pad is detected, but every input reads as zero,
because Steam's desktop layout has the sticks and buttons bound to the mouse and keyboard. Launching
from Steam replaces that layout and the controls start working.

The same route works on other Linux machines and on Windows, and so does anything else that presents
a pad as XInput, such as DS4Windows for a PlayStation controller.

If a pad does nothing, `engine_fixes.log` tells you which of three cases you're in: no controller, a
controller the patch can't see, or a controller that's connected but reporting nothing. The third one
is the desktop layout problem above.

### Window mode on the Deck

Two separate things here. Launching through Steam fixes the controller. Window mode needs **desktop
mode**, because a window needs a desktop to sit on and Gaming Mode is a fullscreen compositor without
one.

Launch from Steam while in desktop mode and you get both. In Gaming Mode, leave window mode at
fullscreen.

### Checking it worked

The patches write `engine_fixes.log` beside `WMAIN.EXE` every time the game starts. **No log at all means the loader never ran.** Check the DLL override first.

On Linux the log also shows two settings the patches pick on their own:

```
[fmv_player] the movie surface is a child of the game's window rather than a window of its own
[fmv_player] running under Wine, so libVLC's video output is 'gdi' rather than libVLC's own choice
```

You don't need to set those. Cutscene playback and the controller D-pad adjust themselves under Wine.

## Step 1: Install the Game

**This step is the same on Windows and Linux.** There's one installer. On Linux you run the same
`.exe` through your runner inside the Wine prefix instead of double clicking it. Everything it does,
movie conversion included, happens on both.

Download the latest OpenPhantom release:

[latest release](https://github.com/OpenPhantom/OpenPhantom/releases/latest)

On the release page, download:

`OpenPhantom_Installer.exe`

<img width="907" height="406" alt="image" src="https://github.com/user-attachments/assets/cda8a45b-0b12-407e-8e57-2526ec9a80fc" />

Mount your game disc or ISO, then run the OpenPhantom installer.

The installer can search your drives for the game automatically, or you can select your mounted disc or ISO manually.

### Existing Installations

If the installer finds an existing installation at the location you selected, it will ask how you want to proceed.

For the cleanest installation, choose:

**Delete it first, then install fresh**

The installer preserves your saved games and settings before removing the old installation and restores them after the new installation is created.

You end up with only the files the current release needs.

### Select Components

On the **Select Components** page, choose which OpenPhantom components you want to install.

Three options:

* **Base Game Only** installs the original game with no OpenPhantom patches at all.
* **Recommended Fixes** installs the game with the fixes suited to most players.
* **Everything** installs every fix, enhancement and optional extra.

**Everything** is the default and the right choice for most people.

You can also expand the list and pick components individually.

Some fixes are required for the game to work correctly and cannot be disabled.

### FMV Movies

Choose the resolution you want the FMV movies to use.

You can also choose whether movies should:

* Preserve their aspect ratio with black bars
* Fill the entire screen

The installer converts the movies using the tools included with OpenPhantom. No additional downloads are required.

### Starting resolution

Choose the size you want the game to start at.

This only writes one setting. The menus scale to whatever resolution you play at, so you can change it later from the game's own options screen or the OpenPhantom menu and the menus will follow.

Ultrawide resolutions are supported.

If you are installing over a copy made by an older version, the installer will offer to delete its `menu_hd` folder. It isn't needed any more, and if you keep it the menus stay stuck at the size it was made for.

Complete the installation once you have selected your desired options.

## Step 2: Starting the game

Launch the game using the desktop shortcut or `WMAIN.EXE` in the game's installation path. **On Linux, launch it through your runner**, which should already be pointing at `WMAIN.EXE`.

**The installer has already set up the things most people change first:** resolution, a frame rate cap and a controller layout. The game is playable straight away. The rest of this page is for when you want to tweak something.

## Step 3: Settings, and where they live

Settings live in two places.

**The game's own menus are unchanged.** Resolution, sound, subtitles, difficulty and control bindings are where they always were.

**Everything OpenPhantom adds is in the OpenPhantom menu**, an overlay you open while the game runs.

Earlier versions added four extra widgets to the game's own screens. Those are off by default now, so the screens look like they did in 1999. Every one of those settings has a row in the OpenPhantom menu instead, and there's a switch to put them back on the game's screens if you prefer.

### Setting your resolution

This is in the game's own options screen, from the main menu or the pause menu.

<img width="864" alt="mainoptions" src="https://github.com/user-attachments/assets/30457a42-e97b-411d-91c4-1eac6611a5e9" />

Click **Options**.

<img width="864" alt="generalmain" src="https://github.com/user-attachments/assets/2dddac65-96b2-43aa-9324-35bc02d092f0" />

Click **General** to reach the display settings.


<img width="864" alt="image" src="https://github.com/user-attachments/assets/e6fff021-9767-4403-880b-4e84096710a1" />

The list shows every display mode your graphics card supports. Pick one and click apply. It takes effect straight away.

The menus resize to match. There's nothing to regenerate and no need to reinstall after changing resolution.

### Opening the OpenPhantom menu

Press **F6**, or the key directly below Escape.

That's the backtick on a UK or US keyboard and the caret on a German one. Some layouts don't have it at all, so F6 works as well.

**On a Steam Deck, F6 through the virtual keyboard is the easy way in.**

You can bind it to anything you like from the **Key that opens this menu** row at the bottom of OpenPhantom Utilities.

The menu has two tabs. **OpenPhantom** holds the settings and cheats this project adds. **Original cheats** holds the game's own 1999 codes, eleven toggles and sixteen one-shot effects, which you no longer have to type in.

### OpenPhantom Utilities

The settings group. Rows with a range next to the name are sliders; the track is on the line underneath and the picture updates as you drag.

| Row | What it does |
|---|---|
| **Draw distance** | How far the world is drawn, 1.0 to 2.5 |
| **Draw distance follows the frame rate** | Backs the distance off in a heavy scene and gives it back when the scene clears. At the default distance it does nothing |
| **Keep the draw distance** | Pins it at exactly what you set. Careful with this one: it also turns off a guard against memory corruption |
| **No fog** | Removes the distance fog entirely |
| **Lightsaber dismemberment** | Severs the limb the blade actually hit, on the killing blow. Off by default because it changes how the game plays. Takes effect within about a second |
| **Fog thickness** | Where the fog band ends, 0.25 to 1.0. Lower is nearer and thicker |
| **Fog follows the draw distance** | Keeps the two in step |
| **Field of view** | Aspect correct, and it takes effect as you drag |
| **Free look** | Mouse look. Off by default since it's a different control scheme |
| **Strafe** | Walking sideways, independent of where you are looking |
| **Camera follows you** | The camera follows the direction you face. Turns free look on because it needs it |
| **Steer a jump in the air** | Optional control of a jump after it has left the ground. Needs free look |
| **Mouse speed** | Mouse sensitivity |
| **Show extra menu options** | Puts the field of view, free look, strafe and mouse speed back onto the game's own screens. Takes effect the next time you start the game |
| **Subtitle size** | 0.50 to 3.0. Subtitles already scale with your resolution; this adjusts that size |
| **Dev menu size** | The size of this menu itself, 0.33 to 4.0 |
| **Key that opens this menu** | Bind it to whatever you like |

**Free look and Strafe together** give you something close to a modern third person control scheme: the mouse looks around on its own and you can move sideways without turning. Both work on keyboard and controller, and either one works alone.

With either on, you can steer a lightsaber swing while it's happening. Hold left or right, or push the stick, and the character turns through the swing. Before 1.4.3 a swing went wherever you were facing when you pressed attack and that was that.

### Window mode

New in 1.4.3, with its own group in the menu. The game can run in a proper window instead of taking
over the display.

| Row | What it does |
|---|---|
| **Fullscreen (restart to take effect)** | The shape the game shipped with |
| **Borderless, the whole monitor** | No frame, at the true size of the monitor it is on |
| **In a window, fixed size** | A caption and a border, at the size below |
| **In a window you can resize** | The same, with a maximise button and edges you can drag |
| **Borderless, at the size below** | No frame, at a size you choose |
| **Window size** | A list of the modes your display reports, with `auto` at the top. `auto` means the size the game is already rendering, and a fresh install starts there. Choosing a size from the list sets the game's own resolution to match, so the picture is one pixel for one pixel |
| **Key that frees the mouse** | Scroll Lock by default. Press it to reach the title bar, press it again to give the pointer back |
| **Alt + this swaps window and screen** | Enter by default |
| **Stretch the picture to the window** | Turned on for you when you pick a window mode here |

Two things catch people out.

**Leave "Stretch the picture to the window" on.** The menu sets it for you. Without it the game
creates an exclusive fullscreen device, so asking for a smaller picture changes your actual display
resolution instead of giving you a window.

**Your monitor's full resolution won't fit in a framed window.** The title bar and border need room,
so on a 3840x2160 screen a bordered window maxes out a bit under that. Pick the next size down or use
a borderless mode.

On Linux this needs a desktop. It works in the Steam Deck's desktop mode (confirmed) but not in
Gaming Mode, which has no desktop for a window to sit on. Leave it at fullscreen in Gaming Mode.

### OpenPhantom Cheats

Nine of them: unlimited ammunition, unlimited health, invincible NPCs, one-shot NPCs, giant player, tiny player, no clip, jump boost with a multiplier you can type, and a free camera.

The free camera needs a teleport key bound first; the row above it is where you set that. No clip and free camera can't both be on since they both move the player.

### Your changes are saved

Every row writes to `engine_fixes.ini` next to `WMAIN.EXE`, so settings stick between sessions.

You can edit that file by hand if you prefer. One section per component, a comment above every key. The file is optional; a missing key just means the default.

A greyed out row is one where the patch couldn't find its hook in your executable. It's greyed on purpose: better a row that says it's unavailable than one that ticks and does nothing.

## Installation Notes

Once you have the installer, nothing needs an internet connection.

Everything it installs is inside the installer itself.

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

`engine_fixes.log`, next to `WMAIN.EXE`, is the most useful file to attach. It lists every patch that was applied or refused, and its first line says which version you're running.

For general help, discussion, and community support, join the OpenPhantom Discord:

https://discord.gg/73UbZN2y7x
