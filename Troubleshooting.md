# Troubleshooting

Start with `engine_fixes.log`, next to `WMAIN.EXE`. Every patch writes what it found and what it
did, and the first line names the version. Most of the answers below come from reading it.

## The game looks completely unpatched

**There is no `engine_fixes.log` at all.** The loader never ran.

* **On Linux**, `WINEDLLOVERRIDES` must contain `dinput.dll=n,b`. Without it Wine uses its own
  dinput and none of the patches load. See the [Installation Guide](Installation-Guide).
* **Start `WMAIN.EXE`, not `TPM.EXE`.** `TPM.EXE` is the original 1999 launcher.
* **Another mod replaced `dinput.dll`.** OpenPhantom's loader is `dinput.dll`. If a graphics wrapper
  or ASI loader wants that name, rename OpenPhantom's to `dinput_orig.dll` before installing it and
  both keep working.

## "Could not initialize graphics hardware", or a black screen

Open `engine_fixes.ini` and check that `ForceWidth` and `ForceHeight` under `[enhanced_resolution]`
are both `0`. A fixed size there that your screen can't show stops the game from starting. With `0`
the game uses the resolution you chose in the installer or in the game's own options.

If you copied your settings from another PC, this is the first thing to check.

## The menus are small or stuck in the middle of the screen

You are probably using an `engine_fixes.ini` from an older version. The shipped values are
`MenuScale=0` (automatic) and `MenuKeepsResolution=1`. Reinstall and keep the new file, or
set those two by hand. If an old `menu_hd` folder is in the game folder, delete it.

## Pressing M does nothing, or there is no multiplayer

* **Your `engine_fixes.ini` is from an older version.** Only the shipped file switches the
  multiplayer on. Reinstall with **Delete it first, then install fresh** and let it lay down the
  new file.
* **You installed without the multiplayer.** It's part of **Full installation, everything**, and
  **The patched game, without the extras** leaves it out.

For hosting and joining, see the [Multiplayer Guide](Multiplayer-Guide).

## "Hosting blocked by" or "Refused by the host:"

The lobby names a file. Either a DLL in your `mods` folder isn't part of this release, or one of your
files differs from the host's. Remove the extra DLL, or reinstall the latest release. Every player
needs the same release, so the Christmas Beta and the normal 2.0.1 can't play together.

## My controller does nothing

OpenPhantom reads controllers through XInput. An Xbox pad works as it is. For anything else,
including a Steam Deck's own controls, add the game to Steam as a non-Steam game and launch it from
Steam. The log tells you whether no controller was found, whether one was found that the patch
can't see, or whether one is connected and sending nothing. The last one is Steam's desktop layout
on a Deck. The [Installation Guide](Installation-Guide) has the details.

## The picture judders even though the frame rate looks steady

Leave **Match the screen** on in the dev menu, under **Frame rate**. A frame cap that doesn't divide
into your screen's refresh rate repeats some frames and not others, which looks like judder while
the counter reads steady. Vertical sync is on by default in `dxwrapper.ini` (`EnableVSync = 1`);
keep it on.

## Scroll Lock and Alt+Enter do nothing

The Christmas Beta fixes this. In 2.0.0 and 2.0.1 the two keys need a small change in the settings
file. See [Known Issues](Known-Issues).

## I installed the Christmas Beta and nothing looks different

Everything festive is off at first. In a level, open the dev menu with **F6**, go to the
**OpenPhantom** tab, open **Festive** and press **Turn everything festive ON**. It doesn't snow in
levels that are all indoors, or in Otoh Gunga.

## The 3D sound option is missing

The 3D sound option needs Microsoft's Visual C++ runtime for 32-bit programs (x86), which the
installer doesn't bring. Install it from Microsoft and the option comes back.

## Windows warns about the installer

The Christmas Beta isn't signed, so Windows may warn about an unknown publisher. Make sure your
download came from our [releases page](https://github.com/OpenPhantom/OpenPhantom/releases), then
click **More info** and **Run anyway**.

The installers for 2.0.0 and 2.0.1 are signed. SmartScreen can still warn about those until enough
people have downloaded them.

## The installation fails part way through

Extract the download to a folder first and run the installer from there, never from inside a zip.
Accept the administrator prompt; it's needed for the registry entries the game reads.

## Still stuck?

Report it on the [Issues](Issues) page with `engine_fixes.log` attached. For a multiplayer problem,
attach the log from every PC that took part. You can also ask on the
[Discord](https://discord.gg/73UbZN2y7x).
