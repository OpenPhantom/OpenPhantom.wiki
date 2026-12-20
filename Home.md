# OpenPhantom

PC fixes, co-op multiplayer and modding tools for *Star Wars Episode I: The Phantom Menace* (1999).

OpenPhantom gets the original PC game running on Windows 10 and 11, and on Linux and the Steam Deck
through Proton, with a modern installer that works from your own CD. Up to four players can play the
campaign together. Alongside the fixes, OpenPhantom is building a new open source engine for the
game, with an editor for maps, models, dialogue and the game's content.

The project has two parts. The patches are the part you can use today: they modify the retail
executable in memory so the game you already own runs properly. The new engine is the long term
work.

**[Download the latest release](https://github.com/OpenPhantom/OpenPhantom/releases/latest)** and run
the installer. It installs the game from your own disc and applies the parts you tick. You need a
legally obtained copy of the game. OpenPhantom ships no game data of any kind.

The latest release is the **Christmas Beta**: 2.0.1 with snow, Santa hats, snowball grenades, candy
cane lightsabers and a sleigh to fly. All of it is off until you turn it on. The
[Installation Guide](Installation-Guide#festive) explains how.

## Where to go

* [Installation Guide](Installation-Guide) covers installing, Linux and the Steam Deck, controllers,
  and the settings in the dev menu
* [Multiplayer Guide](Multiplayer-Guide) explains hosting and joining a co-op game
* [Troubleshooting](Troubleshooting) covers the common problems and how to fix them
* [Known Issues](Known-Issues) covers problems already understood, with a workaround where one exists
* [Issues](Issues) is how to report something new
* [Currently Working On](Currently-Working-On-Spoilers) shows the editor in progress

## What the patches do

Nothing on disk is modified. Delete the files and the game is exactly as it shipped. Each feature is
one DLL, and deleting one removes that feature and leaves the rest working.

### Multiplayer

Co-op through the campaign for up to four players, on your own network or over the internet through
the project's relay. Press M on the main menu to host or join. No account, no
port forwarding and no other programs are needed.

### Display

Modern resolutions and aspect ratios, ultrawide included, in place of the shipped 640x480. The menus
and loading screens size themselves to whatever resolution you play at and follow a change while you
watch. A field of view you can set, corrected for your aspect ratio. The HUD and the subtitles scale
to the display instead of staying a fixed block of pixels.

The game can also run in a real window: bordered, resizable, or borderless at a size you choose.

### Frame rate

No longer locked to 30. Camera damping, animation timing and the simulation substeps are all
compensated, so a higher frame rate does not change how the game plays. The frame cap follows your
screen's refresh rate, and vertical sync is on, for an even picture.

### Input

Mouse look, sideways walking and an optional free look mode. Controllers are read directly through
XInput, with the right stick looking around, Start pausing and the triggers on the roll, instead of
the game's own joystick code, which never worked well.

### Sound and video

The music pauses when the window loses focus instead of carrying on in the background, and the SFX
volume you set is saved properly. Cutscenes play through a modern decoder, sized to the game's own
window.

### Rendering and stability

Fog that ends where the world stops being drawn, so a raised draw distance is not wasted. Blast
marks, scorch marks and blob shadows restored under Direct3D 9 translation, and the fades and
menus drawn correctly on Intel graphics. The save and load crash fixed, along with several original
faults that dropped characters through the floor.

### Conversations

Characters keep animating to the end of their line, a conversation is not closed or restarted
under you, and the camera is handed back when it ends.

### Extras

A dev menu holding the game's own 1999 cheat codes, this project's own, an entity spawner, level
selection, and every OpenPhantom setting on a row you can change while playing. Optional lightsaber
dismemberment and the Christmas set, both off until you turn them on.

## How it is configured

One file, `engine_fixes.ini`, beside the game executable. One section per feature and a comment above
every key. Keep the file the installer lays down: only the shipped file switches the multiplayer on.
Most of it also has a row in the dev menu, which writes your changes back to that file as you make
them.
