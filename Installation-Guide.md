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

The English and German releases are supported. The Italian one isn't; see [Known Issues](Known-Issues).

OpenPhantom does **not** include the original game data.

## Linux and the Steam Deck

OpenPhantom runs under Wine and Proton, including on the Steam Deck, and so does the multiplayer. The installer runs there too and converts the movies the same way it does on Windows, so the steps below apply to both.

This is what we tested on: a Steam Deck and a Linux Mint laptop, both with Lutris. Other setups will probably work too.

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

`OpenPhantom_Installer_Christmas_Beta.exe`

In a normal release the file is called `OpenPhantom_Installer.exe`. You don't need the other files on the page to play.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/f6d7b9ec-fde7-4c11-9f30-3667514d2d6b" />

Mount your game disc or ISO, then run the OpenPhantom installer.

The Christmas Beta isn't signed, so Windows may warn about an unknown publisher. Click **More info**, then **Run anyway**. The 2.0.1 installer is signed, and Windows can still warn about that one for a while, because the warning goes by how often a file has been downloaded.

The installer can search your drives for the game automatically, or you can select your mounted disc or ISO manually.

Setup speaks English and German, picked from your Windows display language.

### Existing Installations

If the installer finds an existing installation at the location you selected, it will ask how you want to proceed.

For the cleanest installation, choose:

**Delete it first, then install fresh**

The installer preserves your saved games and settings before removing the old installation and restores them after the new installation is created.

You end up with only the files the current release needs. That matters for the multiplayer: an old DLL left in the `mods` folder keeps you out of multiplayer sessions.

Let the installer lay down the new `engine_fixes.ini`. Only the new file switches the multiplayer on. Your previous `engine_fixes.ini` and `dxwrapper.ini` are kept beside the new ones with a `.previous` name, so you can copy anything you had changed back across by hand.

### Select Components

On the **Select Components** page, choose which OpenPhantom components you want to install.

Four options:

* **Full installation, everything** installs every fix, enhancement and optional extra, the multiplayer included.
* **The patched game, without the extras** installs the fixes and leaves out the extras, the multiplayer among them.
* **The original game only, without patches** installs the original game with no OpenPhantom patches at all.
* **Choose what to install** lets you pick components one at a time.

**Full installation, everything** is the default and the right choice for most people. It's the setup each release is tested as.

The Christmas set comes with both of the first two options.

Some fixes are required for the game to work correctly and cannot be disabled.

### Cutscene quality and shape

Choose the size the cutscenes are converted to. **Keep the original size** is recommended: the films never had more detail than that, and enlarging them only makes bigger files.

Then choose their shape:

* **Keep the original shape, with black bars at the sides** (recommended)
* **Fill the whole screen**, which stretches them a little wider

The installer converts the movies using the tools included with OpenPhantom. No additional downloads are required. You can change the shape later in `engine_fixes.ini`.

### Frame rate

Choose how many frames per second the game draws:

* **Automatic: my screen's rate, lower in a heavy scene** (recommended). The cap follows your screen and steps down to a half or a third of it when a scene can't hold the full rate.
* **My screen's rate exactly**
* **No limit**
* **Own limit**, a number you type

The automatic choice gives the smoothest picture, because frames line up with your screen's refresh. You can change this later in the dev menu, under **Frame rate**.

### Starting resolution

Choose the size you want the game to start at. **Fit this screen** is recommended and uses your screen's own resolution.

This only writes one setting. The menus scale to whatever resolution you play at, so you can change it later from the game's own options screen and the menus will follow.

Ultrawide resolutions are supported.

If you are installing over a copy made by an older version, the installer will offer to delete its `menu_hd` folder. It isn't needed any more, and if you keep it the menus stay stuck at the size it was made for.

Complete the installation once you have selected your desired options.

## Step 2: Starting the game

Launch the game using the desktop shortcut or `WMAIN.EXE` in the game's installation path. **On Linux, launch it through your runner**, which should already be pointing at `WMAIN.EXE`.

**The installer has already set up the things most people change first:** resolution, a frame rate cap and a controller layout. The game is playable straight away. The rest of this page is for when you want to tweak something.

**To play with friends**, press **M** on the main menu. The [Multiplayer Guide](Multiplayer-Guide) explains hosting and joining.

## Step 3: Settings, and where they live

Settings live in two places.

**The game's own menus are unchanged.** Resolution, sound, subtitles, difficulty and control bindings are where they always were.

**Everything OpenPhantom adds is in the dev menu**, an overlay you open while the game runs.

### Setting your resolution

This is in the game's own options screen, from the main menu or the pause menu.

<img width="864" alt="mainoptions" src="https://github.com/user-attachments/assets/30457a42-e97b-411d-91c4-1eac6611a5e9" />

Click **Options**.

<img width="864" alt="generalmain" src="https://github.com/user-attachments/assets/2dddac65-96b2-43aa-9324-35bc02d092f0" />

Click **General** to reach the display settings.


<img width="864" alt="image" src="https://github.com/user-attachments/assets/e6fff021-9767-4403-880b-4e84096710a1" />

The list shows every display mode your graphics card supports. Pick one and click apply. It takes effect straight away.

The menus resize to match. There's nothing to regenerate and no need to reinstall after changing resolution.

### Opening the dev menu

Press **F6**, or the key directly below Escape. On a controller, press **View**.

The key below Escape is the backtick on a UK or US keyboard and the caret on a German one. Some layouts don't have it at all, so F6 works as well.

**On a Steam Deck, F6 through the virtual keyboard is the easy way in.**

You can bind it to anything you like from the **Key that opens this menu** row under the **Menus** heading.

The menu has two tabs. **Original** holds the game's own 1999 cheat codes, eleven toggles and sixteen one-shot effects, which you no longer have to type in. **OpenPhantom** holds everything this project adds, under thirteen headings:

| Heading | What's under it |
|---|---|
| **Cheats** | The ten OpenPhantom cheats |
| **Festive** | The Christmas set, new in the Christmas Beta |
| **Free camera** | The free camera, its teleport key and how to fly it |
| **Entity spawner** | Place any character in the game with the mouse, and choose whether it stands, follows, attacks you or fights for you |
| **Appearance** | Who your character looks like |
| **Level selection** | Skip to the next level, and the level a new game starts at |
| **Engine** | Draw distance, fog, field of view and subtitle size |
| **Controls** | Free look, strafe and the rest of the control scheme, and the mouse speed |
| **Multiplayer** | The key that opens the chat, and two buttons for when you're stuck in a session |
| **Window** | Playing in a window |
| **Frame rate** | The frame cap |
| **Menus** | The size of the dev menu, the key that opens it, and whether these settings also appear on the game's own screens |
| **Dismemberment** | Lightsaber dismemberment |

A search box at the top finds a row by name.

### Festive

The Christmas set. All of it is off at first. Press **Turn everything festive ON** at the top, or switch on the parts you like:

| Row | What it does |
|---|---|
| **Snow** | Falling snow, and snow on the ground. The sliders under it set the number of flakes, their size, how fast they fall and how white the ground is |
| **Footprints in the snow** | You leave footprints where there's snow on the ground |
| **Snow settles** | Each level starts bare and turns white over about 90 seconds. The big button leaves this one alone |
| **Santa hats** | Hats on characters, droids and animals, with sliders for the size, the fold and the bobble |
| **Snowball grenades** | Grenades, thermal detonators and Gungan energy balls become snowballs. They hurt as much as before |
| **Candy cane lightsabers** | Red stripes, or each blade's own colour |
| **Presents for pickups** | Health, shields and weapons are wrapped up |
| **Red and green blaster bolts** | The bolts take turns |
| **Jingle bells** | Bells when you swing your lightsaber or pick something up |
| **Snowmen** | Snowmen out in the open, in the levels that have snow |
| **Vehicles as Santa sleighs** | The game's vehicles look like sleighs |
| **A sleigh to fly** | A sleigh of your own, parked next to you. Single player only |

It doesn't snow on the Trade Federation ship, in the final level or in Otoh Gunga.

Flying the sleigh:

| | Controller | Keyboard |
|---|---|---|
| Get in, or land | Y | B |
| Turn, climb and dive | Left stick | The keys you walk with |
| Go, and hold for faster | Right trigger | The run key |
| Slow down, and hold to stop | Left trigger | The jump key |

### Engine

Rows with a range next to the name are sliders; the track is on the line underneath and the picture updates as you drag.

| Row | What it does |
|---|---|
| **Draw distance** | How far the world is drawn, 1.0 to 2.5 |
| **Draw distance follows the frame rate** | Backs the distance off in a heavy scene and gives it back when the scene clears. At the default distance it does nothing |
| **Keep the draw distance** | Pins it at exactly what you set. Careful with this one: it also turns off a guard against memory corruption |
| **Field of view** | Aspect correct, and it takes effect as you drag |
| **Subtitle size** | 0.50 to 3.0. Subtitles already scale with your resolution; this adjusts that size |
| **No fog** | Removes the distance fog entirely |
| **Fog thickness** | Where the fog band ends, 0.25 to 1.0. Lower is nearer and thicker |
| **Fog follows the draw distance** | Keeps the two in step |

### Controls

| Row | What it does |
|---|---|
| **Enhanced controller mode** | One click switches on the four rows below that a controller player wants: free look, strafe, the follow camera and steering a jump |
| **Free look** | Mouse look. Off by default since it's a different control scheme |
| **Strafe** | Walking sideways, independent of where you are looking |
| **Camera follows you** | The camera follows the direction you face. Turns free look on because it needs it |
| **Steer a jump in the air** | Control of a jump after it has left the ground |
| **Mouse speed** | Mouse sensitivity |

**Free look and Strafe together** give you something close to a modern third person control scheme: the mouse looks around on its own and you can move sideways without turning. Both work on keyboard and controller, and either one works alone.

With either on, you can steer a lightsaber swing while it's happening. Hold left or right, or push the stick, and the character turns through the swing.

### Window

The game can run in a proper window instead of taking over the display.

| Row | What it does |
|---|---|
| **Fullscreen (restart to take effect)** | The shape the game shipped with |
| **Borderless, the whole monitor** | No frame, at the true size of the monitor it is on |
| **In a window, fixed size** | A caption and a border, at the size below |
| **In a window you can resize** | The same, with a maximise button and edges you can drag |
| **Borderless, at the size below** | No frame, at a size you choose |
| **Window size** | A list of the modes your display reports, with `auto` at the top. `auto` means the size the game is already rendering, and a fresh install starts there. Choosing a size from the list sets the game's own resolution to match, so the picture is one pixel for one pixel |
| **Stretch the picture to the window** | Fills the window with the picture when the two sizes differ |
| **Key that frees the mouse** | Scroll Lock by default. Press it to reach the title bar, press it again to give the pointer back |
| **Alt + this swaps window and screen** | Enter by default |

In 2.0.0 and 2.0.1 the two keys need a small fix before they work. The Christmas Beta has it built in. See [Known Issues](Known-Issues).

**Your monitor's full resolution won't fit in a framed window.** The title bar and border need room,
so on a 3840x2160 screen a bordered window maxes out a bit under that. Pick the next size down or use
a borderless mode.

On Linux this needs a desktop. It works in the Steam Deck's desktop mode (confirmed) but not in
Gaming Mode, which has no desktop for a window to sit on. Leave it at fullscreen in Gaming Mode.

### Frame rate

| Row | What it does |
|---|---|
| **Match the screen** | The cap follows your screen's refresh rate. Leave this on for the smoothest picture |
| **Fraction of the screen's rate** | `auto` steps down to a half or a third when a scene can't hold the full rate; you can also pin one |
| **Frame rate limit** | A number of your own, used while Match the screen is off. 0 means no limit |

### Cheats and the other headings

**Cheats** holds ten: unlimited ammunition, unlimited health, invincible NPCs, one-shot NPCs, giant player, tiny player, no clip, super run, jump boost with a multiplier you can type, and the free camera.

The free camera has its own heading with its teleport key, which has to be bound first. No clip and the free camera can't both be on since they both move the player.

**Level selection** can set the level a new game starts at. A saved game always loads into the level it was made in, so a modded level has to be reached this way, from a new game.

**Dismemberment** severs the limb the blade actually hit, on the killing blow. It's off by default because it changes how the game plays, and it takes effect within about a second.

### In a multiplayer session

The host's draw distance, fog and dismemberment setting apply to everyone in the session. On those rows you see the host's value, and your own settings come back when the session ends. Rows a session takes over read `session`.

The festive parts are up to each player. You only see them if you turn them on yourself.

### Your changes are saved

Every row writes to `engine_fixes.ini` next to `WMAIN.EXE`, so settings stick between sessions.

You can edit that file by hand if you prefer. One section per component, a comment above every key. Keep the file the installer laid down: only the shipped file switches the multiplayer on.

A greyed out row isn't available. Usually the patch couldn't find its place in your copy of the game.

## Installation Notes

The installation needs no internet connection. Everything it installs is inside the installer itself.

The game only goes online for the multiplayer.

Your original game files remain yours. OpenPhantom does not redistribute the original game data.

## Support

If something doesn't work, look at [Troubleshooting](Troubleshooting) first.

If you encounter a problem during installation or gameplay, please report it to the project.

For technical issues and bugs, please use the project's issue tracker so problems can be investigated and documented.

When reporting an issue, include as much useful information as possible, such as:

* Windows version, or on Linux your distribution, runner and Proton version
* Game version
* OpenPhantom version
* What you were doing when the problem occurred
* Any error messages
* Relevant log files

`engine_fixes.log`, next to `WMAIN.EXE`, is the most useful file to attach. It lists every patch that was applied or refused, and its first line says which version you're running. For a multiplayer problem, attach the log from every PC that took part.

For general help, discussion, and community support, join the OpenPhantom Discord:

https://discord.gg/73UbZN2y7x
