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

OpenPhantom runs under Wine and Proton, including the Steam Deck. The installer runs there too, and converts the movies during installation exactly as it does on Windows, so every step below is the same one.

This is the configuration it was tested with, on a Steam Deck under Lutris and on a Linux Mint desktop. Other setups may well work; these are the parts that mattered.

Set this up first, then follow Step 1 below like everyone else. There is no separate Linux installer and no separate set of steps.

### Runner

**Lutris**, with **Proton GE**, whichever release is current: the version list marks it
**latest (recommended)**, and that is the one to pick. A fixed older build, 10-32, was the tested
one for a while and no longer works.

### Wine DLL overrides, and this one is not optional

`WINEDLLOVERRIDES` must contain:

```
dinput.dll=n,b
```

OpenPhantom's loader **is** `dinput.dll`. It takes that name and forwards every call it does not handle on to the real one. Without this override Wine loads its own built-in dinput instead, the loader is never loaded, and **none of the patches are applied**.

The game still starts, and it looks completely untouched, so check this before anything else.

### Point the runner at the game, not the launcher

Set the executable to `WMAIN.EXE`, not `TPM.EXE`, which is the original 1999 launcher.

### Controllers, and the Steam Deck's own controls

OpenPhantom reads controllers through XInput. An Xbox pad already is one. Anything else has to be
presented as one, and that includes the Steam Deck's own sticks and buttons.

**Add the game to Steam as a non-Steam game and launch it from there.** Steam Input then hands the
game its own controller layout, and the Deck's controls, or almost any pad you plug in, arrive as an
XInput device. This is the arrangement confirmed working on a Deck, and it is the recommended one.

**On Lutris, right click the game and add it to Steam.** Lutris writes the shortcut for you, with
the runner, the prefix and the `WINEDLLOVERRIDES` above already attached, so there is nothing to set
up by hand. Setting the entry up yourself works too: point it at `WMAIN.EXE` and give it the same
override.

Without it, a Deck in desktop mode looks stranger than a missing controller. The device is there and
the patch can read it; every field simply comes back as zero, because Steam's desktop layout has the
sticks and buttons bound to the mouse and the keyboard rather than to the game. Launching from Steam
replaces that layout and the controls start arriving.

On other Linux machines and on Windows the same route works, and so does anything else that presents
a pad as XInput, such as DS4Windows for a PlayStation controller.

`engine_fixes.log` tells the three cases apart if a pad does nothing: no controller at all, a
controller the patch cannot see, and a controller that is connected and reporting nothing. The third
is the desktop-layout case above.

### Window mode on the Deck comes from desktop mode

These two get treated as one thing, and they are separate. Launching through Steam fixes the
controller. The window comes from **desktop mode**: a window needs a desktop to sit on, and Gaming
Mode is a fullscreen compositor without one.

Launch from Steam while in desktop mode and you get both. In Gaming Mode, leave window mode at
fullscreen.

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
clicking it. Everything it does, including converting the movies, happens on both platforms.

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

**Everything** is the default, and the right choice unless you have a reason to trim it.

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

This writes one setting and nothing else. The menus size themselves to whatever resolution you are playing at, so there is no artwork to prepare and no size to commit to: change the resolution later, in the game's own options screen or from the developer menu, and the menus follow.

Ultrawide resolutions are supported.

If you are installing over a copy made by an older version, the installer will offer to delete its `menu_hd` folder. That folder is no longer needed, and keeping it holds the menus at the one size it was made for.

Complete the installation once you have selected your desired options.

## Step 2: Starting the game

Launch the game using the desktop shortcut or `WMAIN.EXE` in the game's installation path. **On Linux, launch it through your runner**, which should already be pointing at `WMAIN.EXE`.

**The installer has already set the things most people change first**, including your resolution, a frame rate cap and a controller layout, so the game is playable straight away. The rest of this page is only needed if you want to adjust something.

## Step 3: Settings, and where they live

There are two places settings live, and the split is deliberate.

**The game's own menus are the ones it shipped with.** Resolution, sound, subtitles, difficulty and the control bindings are all where they always were.

**Everything OpenPhantom adds is in the OpenPhantom menu**, an overlay you open while the game runs.

Earlier versions of OpenPhantom added four extra widgets to the game's own screens. They are gone by default, and those screens now look exactly as they did in 1999. Nothing was lost: every one of those settings has a row in the OpenPhantom menu instead, and a single switch there puts them all back if you prefer them where they were.

### Setting your resolution

This is on the game's own options screen, and it has not moved. You can reach it from the main menu or by pausing during play.

<img width="864" alt="mainoptions" src="https://github.com/user-attachments/assets/30457a42-e97b-411d-91c4-1eac6611a5e9" />

Click **Options**.

<img width="864" alt="generalmain" src="https://github.com/user-attachments/assets/2dddac65-96b2-43aa-9324-35bc02d092f0" />

Click **General** to reach the display settings.


<img width="864" alt="image" src="https://github.com/user-attachments/assets/e6fff021-9767-4403-880b-4e84096710a1" />

The list shows every display mode your graphics adapter supports. Choose one and click the apply button; it takes effect immediately.

The menus follow whatever you choose here. They lay themselves out again at the new size while you watch, so there is nothing to regenerate and no reason to reinstall after changing resolution.

### Opening the OpenPhantom menu

Press **F6**, or the key directly below Escape.

That key is the backtick on a British or American keyboard and the caret on a German one. On several layouts it is not there at all, so F6 opens the panel too.

**On a Steam Deck, F6 through the virtual keyboard is the easy way in.**

You can bind it to anything you like from the **Key that opens this menu** row at the bottom of OpenPhantom Utilities.

The menu has two tabs. **OpenPhantom** holds the settings and cheats this project adds. **Original cheats** holds the game's own 1999 codes, eleven toggles and sixteen one-shot effects, which you no longer have to type in.

### OpenPhantom Utilities

The settings group, and where the game's own extra options went. Rows with a range beside their name are sliders: the track sits on its own line underneath, and the picture follows as you drag.

| Row | What it does |
|---|---|
| **Draw distance** | How far the world is drawn, 1.0 to 2.5 |
| **Draw distance follows the frame rate** | Backs the distance off in a heavy scene and gives it back when the scene clears. At the default distance it does nothing |
| **Keep the draw distance** | Pins it at exactly what you set. Read the row before leaving this on: one of the things it turns off is a guard against memory corruption |
| **No fog** | Removes the distance fog entirely |
| **Lightsaber dismemberment** | Severs the limb the blade actually hit, on the killing blow. Off by default, since it changes how the game plays rather than repairing it. Takes effect within about a second |
| **Fog thickness** | Where the fog band ends, 0.25 to 1.0. Lower is nearer and thicker |
| **Fog follows the draw distance** | Keeps the two coupled, so raising one is not wasted |
| **Field of view** | Aspect correct, and it takes effect as you drag |
| **Free look** | Mouse look. Off by default: it is a different control scheme, not a repair |
| **Strafe** | Walking sideways, independent of where you are looking |
| **Camera follows you** | An optional camera that follows the direction you are facing. Turns free look on, since it needs it |
| **Steer a jump in the air** | Optional control of a jump after it has left the ground. Needs free look |
| **Mouse speed** | Mouse sensitivity |
| **Show extra menu options** | Puts the field of view, free look, strafe and mouse speed back onto the game's own screens. Takes effect the next time you start the game |
| **Subtitle size** | 0.50 to 3.0. Subtitles already scale with your resolution; this adjusts that size |
| **Dev menu size** | The size of this menu itself, 0.33 to 4.0 |
| **Key that opens this menu** | Bind it to whatever you like |

**Free look and Strafe together** give a control scheme close to a modern shooter: the mouse looks around independently, and you move sideways without turning. They work on keyboard and on a controller. Either can be used on its own.

With either of them on, a lightsaber swing can be aimed while it runs. Hold left or right, or push the stick, and the character turns through the swing with the blade following. Before 1.4.3 a swing left along whatever direction you were facing when you pressed attack and nothing moved it after that.

### Window mode

New in 1.4.3, and its own group in the menu. The game can run in a real window rather than filling
the display.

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
builds an exclusive fullscreen device, so asking for a smaller picture sets your real display
resolution smaller instead of giving you a window.

**Your monitor's own resolution will not fit inside a framed window.** A caption and a border need
room, so on a 3840x2160 screen a bordered window tops out a little under that. Pick the next size
down, or use one of the borderless modes.

On Linux this needs a desktop for the window to sit on. It works in a Steam Deck's desktop mode,
confirmed there, and not in Gaming Mode, which is a fullscreen compositor with no desktop. Leave
window mode at fullscreen in Gaming Mode.

### OpenPhantom Cheats

Nine of them: unlimited ammunition, unlimited health, invincible NPCs, one-shot NPCs, giant player, tiny player, no clip, jump boost with a multiplier you can type, and a free camera.

The free camera needs a teleport key bound first, and the row directly above it is where you bind it. No clip and the free camera cannot both be on, since both move the player.

### Everything you change is saved for you

Every row writes to `engine_fixes.ini`, beside `WMAIN.EXE`, so your settings survive restarting the game.

You can edit that file by hand instead if you prefer. It has one section per component and a comment above every key explaining what it does. The file is optional: every setting has the same default in the code, so a missing key simply means the default.

A row that is greyed out and cannot be clicked is one whose engine site did not resolve on your executable. That is deliberate rather than a fault: a row that ticked and did nothing would be worse than one that says plainly it is not available.

## Installation Notes

Once you have the installer, nothing needs an internet connection.

Everything it puts on your machine is carried inside it, during installation and afterwards.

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

`engine_fixes.log`, beside `WMAIN.EXE`, is the most useful single file to attach. It records every patch that was applied or refused, and on Linux it also records the settings the patches chose for themselves. Its first line names the version you are running.

For general help, discussion, and community support, join the OpenPhantom Discord:

https://discord.gg/73UbZN2y7x
