# OpenPhantom

PC fixes and modding tools for *Star Wars Episode I: The Phantom Menace* (1999).

OpenPhantom gets the original PC game running on Windows 10 and 11, and on Linux and the Steam Deck
through Proton, with a modern installer that works from your own CD. Alongside the fixes it reverse
engineers the game's engine into documented, maintainable source code, with tools for modding and
editing.

The project has two parts. The patches are the part you can use today: they modify the retail
executable in memory so the game you already own runs properly. The reconstructed engine is the long
term work.

**[Download the latest release](https://github.com/OpenPhantom/OpenPhantom/releases/latest)** and run
the installer. It installs the game from your own disc and applies the parts you tick. You need a
legally obtained copy of the game. OpenPhantom ships no game data of any kind.

## Where to go

* [Installation Guide](Installation-Guide) is the whole player document: installing, Linux and the
  Steam Deck, controllers, and every setting in the OpenPhantom menu
* [Known Issues](Known-Issues) covers problems already understood, with a workaround where one exists
* [Issues](Issues) is how to report something new
* [Currently Working On](Currently-Working-On-Spoilers) is the modding tools, with spoilers

## What the patches do

Nothing on disk is modified. Delete the files and the game is exactly as it shipped. Each feature is
one DLL, and deleting one removes that feature and leaves the rest working.

### Display

Modern resolutions and aspect ratios, ultrawide included, in place of the shipped 640x480. The menus
and loading screens size themselves to whatever resolution you play at and follow a change while you
watch. A field of view you can set, corrected for your aspect ratio. The HUD and the subtitles scale
to the display instead of staying a fixed block of pixels.

The game can also run in a real window: bordered, resizable, or borderless at a size you choose.

### Frame rate

No longer locked to 30. Camera damping, animation timing and the simulation substeps are all
compensated, so a higher frame rate does not change how the game plays.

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
marks, scorch marks and blob shadows restored under Direct3D 9 translation. The save and load crash
fixed, along with several original faults that dropped characters through the floor.

### Extras

A developer menu holding the game's own 1999 cheat codes, this project's own, and every OpenPhantom
setting on a row you can change while playing. Optional lightsaber dismemberment, off until you turn
it on.

## How it is configured

One file, `engine_fixes.ini`, beside the game executable. One section per feature and a comment above
every key. The file is optional, since every setting has the same default in the code. Most of it
also has a row in the developer menu, which writes your changes back to that file as you make them.
